## 1. Issue Explanation

Issue Link: https://github.com/device-management-toolkit/rpc-go/issues/1083

For AMT 19+ activation, users often rely on `--skip-amt-cert-check` to get through TLS setup. This bypasses ODCA certificate verification logic that should be enforced in normal secure flows.

This is needed beacause the Intel AMT ODCA certificate is used as an Intel AMT TLS Server certificate for mutual TLS provisioning, assuring that the configuration software is communicating with authentic Intel AMT firmware.

Goal: make activation succeed securely by default without requiring `-n` or `--skip-amt-cert-check` in standard environments.

## 2. Current Behavior (Available Today)
- CLI has `--skip-amt-cert-check` and propagates it into activation context.
- TLS config is built in `internal/certs/lmsTls.go` via `GetTLSConfig`.
- In pre-provisioning mode (`mode == 0`), during TLS handshake to AMT/LMS, the callback invokes:
  - `VerifyCertificates`
  - `VerifyLeafCertificate`
  - `VerifyROMODCACertificate`
  - `VerifyFullChain`
- So the certificate checks are performed client-side by rpc-go (edge node process), as part of the TLS connection setup to AMT/LMS.
- Root pool for chain validation is loaded from embedded cert store (`internal/certs/trustedstore/*.cer`) using `LoadRootCAPool`.

## 3. Gaps (Needs To Be Implemented)
- Trust pool strategy should include OS trust store (today it is embedded-first only in this path).
    - A "trust pool" is the list of root CA certificates that rpc-go treats as trusted anchors.
    - Today, this list mostly comes from certs embedded inside the binary (`internal/certs/trustedstore/*.cer`).
    - If a customer already installed the ODCA Root CA into the host OS trust store, rpc-go should be able to use it.
    - Without OS trust integration, activation may fail unless the embedded cert set matches that environment or users fall back to insecure skip flags.
  - How to implement?:
    - Build a combined trust pool: `embedded roots + OS roots`.
    - Validate the AMT chain against the combined pool so normal enterprise setups work without bypass flags.

- Optional managed CA input path (for enterprises).
    - A "managed CA input path" is a supported way to provide CA certs at runtime, for example a CLI/config input like `--amt-ca-file /path/odca-root.pem`.
  - Why this is a gap:
  - How to implement?
    - Allow optional CA bundle input from config/CLI.
    - Add these certs to the trust pool during validation.

## 4. Sequence Diagram: Current Flow vs Target

```mermaid
sequenceDiagram
    autonumber
    participant U as User/CLI
    participant C as internal/cli
    participant A as activate/local
    participant T as GetTLSConfig
    participant H as TLS Handshake
    participant V as VerifyPeerCertificate
    participant VC as VerifyCertificates
    participant L as VerifyLeafCertificate
    participant R as VerifyROMODCACertificate
    participant F as VerifyFullChain
    participant E as Embedded Roots (existing)
    participant B as BuildTrustPool (new)
    participant O as OS Trust Store (new)
    participant CF as Optional CA File (new optional)

    U->>C: rpc activate
    C->>A: SkipAMTCertCheck=false
    A->>T: GetTLSConfig(mode=0, amtCertInfo, false)
    T-->>A: tls.Config(callback enabled)
    A->>H: Open TLS to LMS/AMT
    H->>V: Peer cert chain
    V->>VC: VerifyCertificates(rawCerts,...)
    VC->>L: Leaf CN/hash checks (existing)
    L-->>VC: pass/fail
    VC->>R: ROM ODCA CN/OU checks (existing)
    R-->>VC: pass/fail

    Note over VC,F: Existing chain verification call remains
    VC->>F: VerifyFullChain(parsedCerts)

    Note over F,E: Current: embedded roots only
    F->>E: LoadRootCAPool()
    E-->>F: Root pool

    Note over F,B: Implement: replace/extend root loading with combined pool
    F->>B: BuildTrustPool() (new)
    B->>E: Load embedded roots
    B->>O: Merge OS roots
    opt enterprise override
      B->>CF: Add CA file roots
    end
    B-->>F: Combined trust pool

    F-->>VC: Valid chain or actionable trust error
    VC-->>V: success/failure
    V-->>H: handshake continue/fail
```

## 5. Implementation Tasks for #1083

### 5.1 Design and Contracts
- [ ] Define trust-source policy for AMT 19+ default activation.
- [ ] Decide precedence: embedded + OS + optional file.
- [ ] Define error taxonomy/messages for trust failures.

### 5.2 Code Changes
- [ ] Add `BuildTrustPool` abstraction in `internal/certs`.
- [ ] Load and merge embedded root certs (existing source).
- [ ] Load and merge OS trusted roots (new source).
- [ ] Optionally support user-provided CA file roots.
- [ ] Update `VerifyFullChain` to use combined trust pool.
- [ ] Keep `VerifyLeafCertificate` and `VerifyROMODCACertificate` as supplemental checks.
- [ ] Add CLI/config/env input for enterprise CA bundle (--amt-ca-file, AMT_CA_FILE) and thread into TLS validation path
- [ ] Keep skip flags functional as explicit insecure override.

### 5.3 Tests
- [ ] Unit test: valid chain with embedded roots passes.
- [ ] Unit test: valid chain with OS roots passes.
- [ ] Unit test: untrusted chain fails closed.
- [ ] Unit test: malformed/expired cert fails with clear error.
- [ ] Command/integration test: activation works without skip flags in trusted setup.
- [ ] Command/integration test: `--skip-amt-cert-check` still bypasses verification when explicitly used.

