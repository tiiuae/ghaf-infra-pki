# Ghaf Infrastructure PKI and HSM Operations

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. Infrastructure Architecture](#2-infrastructure-architecture)
- [3. Certificate Authorities and Trust Hierarchy](#3-certificate-authorities-and-trust-hierarchy)
- [4. Public Certificate Repository](#4-public-certificate-repository)
- [5. Creating a New CA](#5-creating-a-new-ca)
- [6. Certificate Extension and OpenSSL Configuration Files](#6-certificate-extension-and-openssl-configuration-files)
- [7. Certificate Publication and Verification](#7-certificate-publication-and-verification)
- [8. Key Lifecycle and Rotation](#8-key-lifecycle-and-rotation)
- [9. Operational Validation and Troubleshooting](#9-operational-validation-and-troubleshooting)
- [10. Operational Practices and Responsibilities](#10-operational-practices-and-responsibilities)
- [11. Repository References](#11-repository-references)

## 1. Introduction

The Ghaf infrastructure uses a dedicated Public Key Infrastructure (PKI) and
Hardware Security Modules (HSMs) to protect the cryptographic keys used for
signing software artifacts. The primary purpose of this infrastructure is to
ensure that software produced by the Ghaf CI/CD pipelines can be authenticated
and verified. It provides two distinct types of signing: SLSA-related artifact
signing, which helps establish the authenticity and integrity of build
artifacts and their provenance, and UEFI Secure Boot signing, which allows
target devices to verify executable components during the boot process.

The infrastructure is designed to keep private signing keys inside dedicated
hardware, separate signing responsibilities, and make public verification
certificates available to the systems that need them. This document describes
the architecture, certificate hierarchy, creation and distribution of
certificates, and operational procedures for managing signing keys throughout
their lifetime. It is intended for developers, infrastructure maintainers, and
technical management. Familiarity with basic CI/CD concepts is assumed, but
detailed knowledge of cryptography is not required.

## 2. Infrastructure Architecture

### 2.1 HSMs and signing gateways

The production signing infrastructure follows a **2+2 arrangement**,
consisting of two Nitrokey NetHSM appliances and two YubiHSM 2 devices,
distributed across two signing gateways. Each gateway provides access to one
NetHSM and one locally connected YubiHSM 2. The gateways provide a controlled
interface between the CI/CD infrastructure and the hardware devices holding
the signing keys.

The two HSM types have separate responsibilities:

- **Nitrokey NetHSM** provides keys for signing build artifacts, provenance documents, and other SLSA-related data.
- **YubiHSM 2** provides the keys used for UEFI Secure Boot signing.

The current `ghaf-infra` configuration identifies the production gateways as
`nethsm-gateway` in Tampere and `uae-nethsm-gateway` in the UAE. A third
gateway, `nethsm-gateway-dev`, exists in Tampere for separate development or
laboratory use and is not included in the normal production gateway selection.
This distribution provides resilience against individual gateway or HSM
failures. However, the gateways should not be considered interchangeable
simply because they contain equivalent types of hardware. Signing succeeds
only when the selected device contains the required key, and the resulting
signature must be verifiable using the corresponding trusted public
certificate.

### 2.2 Network access and PKCS#11

The HSMs are not directly exposed to the general CI/CD network. Instead, CI
controllers communicate with the HSM gateways using the PKCS#11 interface
provided by the `pkcs11-proxy` service. PKCS#11 is a standard interface for
accessing cryptographic devices. It allows software to request operations such
as signing or key generation without requiring direct access to private key
material.

Each production gateway exposes a PKCS#11 proxy service on TCP port 2345
through the Nebula overlay network. Nebula provides the private network
connectivity between CI controllers and gateway hosts. The proxy connection is
additionally protected using TLS with a pre-shared key. On the gateway,
p11-kit presents the NetHSM and YubiHSM as PKCS#11 tokens, named `NetHSM` and
`YubiHSM`, respectively.

From the perspective of a signing application, selecting a key generally
involves specifying a token and a key object label. For example:

`pkcs11:token=NetHSM;object=GhafInfraSignProv-prod`

This identifies the provenance signing key for the production environment. The
actual private key remains on the HSM; the calling application receives the
result of the signing operation rather than the private key. The Jenkins
infrastructure uses `select-pkcs11-node` to find an available gateway
containing the requested key. The standard configuration prefers Tampere for
Hetzner-based CI and UAE for the UAE controller, with the other production
gateway available as a fallback. Selection is performed for each signing step.
A failure during an already-started signing operation is not automatically
retried on another gateway.

The gateway configuration and selection logic are maintained in
[ghaf-infra/hosts/nethsm-gateway/nethsm.nix](https://github.com/tiiuae/ghaf-infra/blob/main/hosts/nethsm-gateway/nethsm.nix)
and
[ghaf-infra/hosts/hetzci/signing.nix](https://github.com/tiiuae/ghaf-infra/blob/main/hosts/hetzci/signing.nix).

## 3. Certificate Authorities and Trust Hierarchy

### 3.1 Understanding certificates and Certificate Authorities

Every asymmetric cryptographic key pair consists of a private key and a
corresponding public key. The private key is used for signing, while the
public key allows other systems to verify that signature. A public key alone
does not provide information about who owns it, what it is intended to be used
for, or whether it should be trusted.

An X.509 certificate addresses this problem by associating a public key with
an identity, a validity period, and information describing its intended usage.
The certificate is digitally signed by a Certificate Authority (CA), which
establishes a relationship between the certificate and an already trusted
authority. The purpose of a CA is therefore to establish and maintain trust in
the identities represented by the certificates it issues. A PKI consists not
only of certificates and cryptographic keys, but also of the policies,
procedures, and systems used to create, distribute, validate, renew, and
retire them.

Ghaf uses a hierarchical PKI consisting of root certificates, intermediate
certificates, and leaf certificates.

### 3.2 Root Certificate Authority

The **Root CA** is the highest authority within a certificate hierarchy. Its
certificate is normally self-signed, meaning that it is signed using its own
private key. A root certificate becomes trusted because it is explicitly
installed or configured as a trust anchor by the systems performing
verification. The Root CA is responsible for issuing certificates to
Intermediate CAs. It should not normally be used for signing build artifacts
or other operational data.

The root private key is the most sensitive key in the hierarchy. If it is
compromised, the trustworthiness of all certificates issued under that root
may be affected. Access to the root private key should therefore be restricted
to CA administration and certificate issuance. Where supported by the HSM
configuration, routine CI signing credentials should not have access to CA
signing operations.

### 3.3 Intermediate Certificate Authorities

An **Intermediate CA** is authorized by the Root CA to issue certificates within a
particular part of the certificate hierarchy. Intermediate CAs make it
possible to separate responsibilities, environments, and operational signing
identities without requiring the Root CA to participate in every certificate
issuance. For example, Ghaf uses separate Intermediate CAs for its
development, debug, production, and release environments.

If an intermediate private key is compromised, the affected intermediate and
its subordinate certificates can be replaced without necessarily replacing the
entire Root CA. This containment depends on verification systems enforcing the
correct trust policies and rejecting the compromised intermediate.
Intermediate CA keys should be used for certificate issuance rather than
routine artifact signing.

### 3.4 Leaf certificates

A **leaf certificate** represents an operational signing identity. In Ghaf, leaf
certificates are associated with keys used to sign disk images, provenance
documents, OTA manifests, container-related artifacts, and release-policy
attestations. Unlike CA certificates, leaf certificates are not intended to
issue additional certificates. Their purpose is to authenticate specific
signing operations.

Leaf keys are typically used much more frequently than root and intermediate
keys. They are also more directly exposed to operational systems such as CI
pipelines. For this reason, leaf certificates should generally have shorter
lifetimes, and their associated private keys should be rotated more
frequently. When a leaf key is replaced, the Root CA and Intermediate CA can
normally remain unchanged. A new certificate can be issued under the existing
hierarchy.

### 3.5 Certificate validation and application trust

A certificate chain describes the relationship between a leaf certificate, its
issuing Intermediate CA, and the Root CA. Traditional certificate validation
checks the signatures in this chain, certificate validity periods, applicable
extensions, and the configured trust anchor. However, a valid certificate
chain does not automatically mean that the certificate is authorized for every
application.

For example, a valid development signing certificate should not be accepted as
evidence that an artifact was produced by the release environment. The
verification system must enforce the intended signing identity and its
permitted purpose. Some Ghaf verification tools use explicitly trusted public
certificates to verify artifact signatures directly. This differs from full
X.509 certificate-chain validation. In particular, certificate expiration and
revocation are not necessarily enforced by a direct public-key signature
verification operation.

The team should ensure that verification tools implement the intended trust
policy and do not rely on certificate properties that the tools themselves do
not check.

### 3.6 Multi-environment Certificate Authorities (MCA)

The Ghaf infrastructure uses a **Multi-environment CA**, abbreviated as MCA,
to separate signing identities belonging to different CI environments. The
relevant environments are `dev`, `prod`, `dbg`, and `release`. Within an MCA
hierarchy, a common Root CA is used together with separate Intermediate CAs
and signing keys for each environment.

Conceptually, the structure is:

```text
Root CA
 |
 +-- Intermediate CA (dev)
 |    +-- Binary signing key
 |    +-- Provenance signing key
 |
 +-- Intermediate CA (prod)
 |    +-- Binary signing key
 |    +-- Provenance signing key
 |
 +-- Intermediate CA (dbg)
 |    +-- Binary signing key
 |    +-- Provenance signing key
 |
 +-- Intermediate CA (release)
      +-- Binary signing key
      +-- Provenance signing key
```


Additional signing keys may exist under each environment, including keys for
Cosign and OTA-related operations. This separation ensures that development
and debug signing identities are distinct from those used for production and
official releases. A signature made with a development key should not be
accepted as a release signature, even though both certificates originate from
the same root. That distinction must be enforced by the verification policy,
not only by the certificate hierarchy.

The MCA naming convention appears in the certificate directories, including
`slsa/nethsm-tampere-mca` and `slsa/nethsm-uae-mca`. Each location has its own
certificate hierarchy and signing keys. Although keys at different locations
may use matching PKCS#11 object labels for operational compatibility, they are
not the same cryptographic keys. The release environment also uses a dedicated
`GhafInfraSignReleasePolicy` signing identity for release-policy attestations.

### 3.7 Recommended certificate lifetimes

The lifetime of a certificate should reflect the purpose of its associated
key, the consequences of compromise, the frequency of use, and the operational
complexity involved in replacing it. Root CA certificates typically have
relatively long validity periods because replacing a root requires updating
the trust anchors of all affected verification systems. Intermediate
certificates have shorter lifetimes because they can be replaced under an
existing root without necessarily changing the root of trust.

Operational leaf certificates should have considerably shorter lifetimes
because their private keys are used more frequently.

The following certificate lifetimes are recommended as the baseline for Ghaf's
conventional, long-lived PKI:

| Certificate type | Recommended validity | Lifecycle review |
|---|---:|---|
| Root CA | 20 years | Annually |
| Intermediate CA | 10 years | Annually |
| SLSA binary signing | 1 year | Quarterly |
| SLSA provenance signing | 1 year | Quarterly |
| Cosign signing | 1 year | Quarterly |
| Release-policy signing | 1 year | Quarterly |
| OTA signing | 1–3 years, depending on device trust distribution | Quarterly |
| UEFI Platform Key (PK) | 10 years | Annually |
| UEFI Key Exchange Key (KEK) | 10 years | Annually |
| UEFI db signing certificate | 10 years for compatibility with the current provisioning model | Annually |

These values are Ghaf-specific recommendations based on the existing
infrastructure and its operational requirements. They are not universal
certificate lifetime requirements. The relatively long UEFI certificate
validity periods reflect the operational complexity of distributing new trust
material to physical devices. They should not be interpreted as a
recommendation to use every associated private key continuously for ten years.
OTA signing keys may have similar constraints if their public verification
keys are embedded in deployed systems.

Long-lived certificates and keys require periodic review even when their
expiration dates are several years away. When issuing certificates, the
validity of subordinate certificates should remain within the remaining
validity period of their issuing CA. For example, a new ten-year Intermediate
CA certificate should not be issued under a Root CA that expires in two years.

### 3.8 Certificate expiration, renewal, and key rotation

Certificate expiration and private key expiration are related but distinct
concepts. An X.509 certificate contains `notBefore` and `notAfter` fields that
define its validity period. Once the certificate has expired, conventional
certificate validation will reject it when validating against the current
time. The underlying private key does not automatically stop functioning when
its certificate expires. An HSM may continue to perform signing operations
using that key unless access to it is explicitly restricted.

**Certificate renewal** means issuing a new certificate. This can be done using
either the existing key pair or a newly generated key pair. **Key rotation** means
replacing the actual cryptographic key pair. For conventional Ghaf operational
signing keys, renewal should normally include generating a new key pair rather
than extending the lifetime of the existing private key.

Simply issuing a new certificate for an old private key does not reduce the
risks associated with prolonged use of that key. The recommended certificate
validity periods should therefore be combined with explicit key rotation and
retirement procedures.

### 3.9 Future direction: ephemeral keys and short-lived certificates

The current Ghaf PKI primarily relies on signing keys that are generated in
advance, stored in HSMs, and associated with relatively long-lived
certificates. This requires the team to maintain a certificate inventory,
monitor expiration dates, distribute verification certificates, and
periodically rotate signing keys. An alternative approach is being explored in
the [ephemeral certificate implementation proposal in
ci-yubi](https://github.com/tiiuae/ci-yubi/tree/main/ephemeral-certs). Instead
of maintaining a permanent leaf signing key for each signing purpose, the
proposal generates a temporary key pair inside the NetHSM for an individual
artifact signing operation. The Root CA and Intermediate CA remain long-lived,
HSM-backed authorities.

**Certificate issuance and artifact signing**

The prototype consists of a [CA provisioning
script](https://github.com/tiiuae/ci-yubi/blob/main/ephemeral-certs/ca/create-test-ca.sh),
a [signing
script](https://github.com/tiiuae/ci-yubi/blob/main/ephemeral-certs/sign-artifact.sh),
and a [verification
script](https://github.com/tiiuae/ci-yubi/blob/main/ephemeral-certs/verify_artifact.sh).
The signing script generates an elliptic-curve P-256 key pair inside the
NetHSM through PKCS#11. It creates a certificate signing request (CSR) for the
temporary public key, and the existing Intermediate CA signs the request to
produce a short-lived X.509 leaf certificate. The prototype sets the
certificate validity to begin one minute before issuance and end ten minutes
afterwards, allowing a small margin for clock differences. The temporary
private key is then used to sign the artifact without leaving the HSM.

The script submits a timestamp request covering the resulting signature to an
RFC 3161 Time Stamping Authority (TSA). The TSA returns a digitally signed
timestamp response that provides independent evidence that the signature
existed at the recorded time. The prototype uses FreeTSA by default, with a
configurable TSA endpoint. After signing and obtaining the timestamp response,
the temporary private key is deleted. The script also attempts to remove the
temporary public-key object and intermediate files during cleanup. The
permanent CA keys remain on the HSM and can issue certificates for subsequent
signing operations.

The material required for later verification consists of the artifact, its
signature (`.sig`), the timestamp response (`.sig.tsr`), and the ephemeral
leaf certificate. The verifier also needs independently trusted CA
certificates for the signing hierarchy and the TSA.

**Verification after certificate expiration**

A short-lived certificate is expected to expire shortly after the artifact has
been signed. This must not prevent legitimate artifacts from being verified
months or years later. The proposed verification procedure checks that the
ephemeral certificate chains to a pinned trust anchor at the time recorded in
the timestamp response, verifies the artifact signature using the leaf public
key, and cryptographically verifies the timestamp response against the trusted
TSA certificate or CA bundle. It also checks that the timestamp falls within
the validity period of the leaf certificate.

The timestamp establishes that the signature existed by the recorded time; it
does not establish the exact moment when the private key performed the signing
operation. All verification checks must succeed before the artifact is
accepted. For the MCA model, verification should additionally enforce the
expected CI environment and signing purpose. Pinning the appropriate
environment-specific Intermediate CA is one possible way to preserve the
separation between development, debug, production, and release signing
identities. The current prototype provisions a single root and intermediate
and does not yet implement this environment-specific authorization policy.

**Impact on PKI operations**

With ephemeral signing, there is no need to publish each newly issued leaf
certificate in `ghaf-infra-pki` or perform annual rotations of the individual
temporary signing keys. The leaf certificate travels with the signed artifact
and its verification metadata, while the PKI repository continues to
distribute the independently trusted CA material.

Temporary signing keys are intended to exist only for the duration of a
signing operation, so the rollback and private key retention policy for
conventional signing keys does not apply to them. Historical verification
instead depends on retaining the public leaf certificate, signature, timestamp
evidence, and applicable certificate chains.

The operational focus shifts towards protecting the CA keys, controlling
certificate issuance, ensuring reliable timestamping, enforcing verification
policies, and managing the lifetimes of the long-lived trust anchors. HSMs
remain central to the proposed architecture: both the CA private keys and the
temporary artifact signing keys are held inside the HSM.

**Implementation status and remaining work**

The scripts in `ci-yubi/ephemeral-certs` demonstrate the proposed signing and
verification workflow. They should be treated as a prototype rather than an
established production signing procedure. Before integration into Ghaf CI, the
implementation needs to address concurrent signing operations and reliable
cleanup of temporary HSM objects. The current signing script uses a fixed test
key label and does not report cleanup failures from its exit handler, so
unique object identifiers and a mechanism for detecting and removing abandoned
keys are recommended.

The certificate profile and verification checks also need to be aligned.
Although the directory contains a `leaf.ext` profile with the `codeSigning`
extended key usage, the current signing script does not apply that profile
when issuing the leaf certificate. The verifier attempts to check the extended
key usage, but its shell condition should be revised to ensure that missing or
incorrect extensions always cause verification to fail. The P-256 key
generation should also be reflected accurately in the certificate subject,
which currently refers to ED25519. Intermediate-only trust anchoring should be
tested explicitly, including the OpenSSL partial-chain behavior required for a
non-self-signed trust anchor.

**Separation of key provisioning and signing responsibilities**

The creation and issuance of ephemeral signing identities should be separated
from their use. A dedicated, trusted key provisioning actor should be
responsible for generating temporary key pairs inside the NetHSM, authorizing
and issuing their certificates, and managing their retirement. The signing
actor should only be permitted to use the specific temporary private key
allocated to its authorized signing operation, without having access to CA
private keys or unrestricted key-generation and certificate-issuance
capabilities.

Allowing the signer to create its own keys and obtain certificates without
independent authorization weakens the security benefits of the ephemeral
signing model. A compromised signer could repeatedly obtain new signing
identities, effectively extending its ability to produce trusted signatures
despite the short certificate validity periods. Short-lived certificates limit
the lifetime of an individual identity, but do not by themselves limit the
ability to acquire another one.

This separation should be enforced through distinct service identities, HSM
permissions, and certificate-issuance policies, rather than relying solely on
separate scripts. The provisioning actor should independently authorize each
request against the expected CI environment and signing purpose, grant
narrowly scoped access to the temporary signing key, and ensure that access is
withdrawn and the key is deleted when the operation completes or its
authorized lifetime ends. Certificate issuance and key usage should be
auditable.

The current prototype performs key generation, certificate issuance, artifact
signing, and cleanup within the same script. Separation of these
responsibilities is therefore a requirement for the proposed production
implementation, not a feature already provided by the prototype. The
production implementation should define who may request certificates, which
Intermediate CA may issue them, how the CI environment and signing purpose are
authorized, how the timestamp response is validated before publication, and
how the resulting verification material is stored with artifacts. The current
scripts do not implement a separate authenticated workload-identity issuance
service.

The proposal concerns artifact signing. Its application to provenance,
release-policy attestations, or other SLSA-related signatures should be
determined during integration. UEFI Secure Boot and OTA mechanisms that depend
on pre-enrolled or embedded public keys have different trust models and should
continue to use their existing lifecycle procedures unless a compatible
replacement is designed. Until the ephemeral signing infrastructure is
integrated and its verification policies are operational, the conventional key
lifecycle and rotation procedures described in this document remain
applicable.

## 4. Public Certificate Repository

### 4.1 Purpose of ghaf-infra-pki

The [ghaf-infra-pki repository](https://github.com/tiiuae/ghaf-infra-pki)
serves as the distribution point for public certificates used by the Ghaf
infrastructure.

**The repository contains public cryptographic material only. Private signing keys must never be committed to it.**

The most relevant directories are:

`slsa/nethsm-tampere-mca/` — public certificates and verification bundles for
the Tampere NetHSM multi-environment CA.

`slsa/nethsm-uae-mca/` — equivalent public certificate material for the UAE
NetHSM hierarchy.

`yubi-uefi/` — certificates and enrollment-related files for UEFI Secure Boot.

The repository also contains older or alternative certificate sets, including
`slsa/nethsm-tampere/` and `yubi-slsa/`. The `README.md` and `flake.nix`
currently document the Tampere MCA in greater detail than the UAE MCA. Both
regional certificate sets should be considered when configuring verification
systems.

### 4.2 Nix flake distribution

The repository is implemented as a Nix flake, allowing other Nix-based
projects to consume the public certificates as reproducible dependencies. The
flake exposes certificate packages such as `slsa-pki` and `yubi-uefi-pki`. It
also provides library helpers for referring to commonly used certificates and
bundles.

For example, the SLSA package can be built with:

```bash
nix build .#slsa-pki
```


The UEFI certificate package is available through:

```bash
nix build .#yubi-uefi-pki
```


The `slsa-pki` package includes the SLSA certificate directory structure,
including the regional MCA directories. The `nethsmTampereMca` library helper
provides convenient paths to environment-specific certificates and bundles.
The repository's own `flake.lock` pins the dependencies used to build its
outputs. The consuming project, such as `ghaf-infra`, pins the revision of
`ghaf-infra-pki` in its own flake lock file. This separation is important.
Verification certificates can be distributed independently of the signed
binaries, and the consuming system can pin a specific set of trusted
certificates rather than downloading them dynamically from the same location
as the artifacts.

### 4.3 Verification bundles

An MCA directory contains individual certificates and environment-specific
bundles, such as `bundle-dev.pem`, `bundle-prod.pem`, and
`bundle-release.pem`. A bundle groups the public certificate material required
for verification in a particular environment. Verification tools should use
the appropriate environment-specific trust material wherever possible.
Trusting all available CA certificates indiscriminately would weaken the
intended separation between CI environments.

The operational verification tools in `ghaf-infra` use certificate directories
from the PKI flake, including both Tampere and UAE NetHSM certificates. When a
signature is checked, the verifier selects candidate public certificates using
information about the signing key and validates the signature. Verification
therefore does not require the HSM to be online. This also means that
certificate distribution is a critical part of signing-key management. A newly
generated key is not operationally useful unless the corresponding public
certificate is available to all relevant verifiers.

## 5. Creating a New CA

### 5.1 General procedure

CA creation is usually required when provisioning a new HSM, creating a new
NetHSM namespace, or preparing a replacement set of signing keys. The CA
creation scripts are maintained in the [ci-yubi
repository](https://github.com/tiiuae/ci-yubi/tree/main/ca/script).

Two principal scripts are provided:

- `create-test-ca.sh`, for creating selected parts of a certificate hierarchy.
- `create-test-ca-all-envs.sh`, for generating a complete multi-environment hierarchy.

Despite the `test` naming, these scripts contain the key-generation logic used
for HSM-backed certificate creation. Their current defaults include
test-oriented certificate subjects and must be reviewed before production
provisioning. Before running either script, the execution environment must
have the correct PKCS#11 module, OpenSSL PKCS#11 provider configuration, HSM
credentials, and access to the intended HSM. For a NetHSM, the correct
namespace must also be configured. This is particularly important because the
scripts operate on whichever HSM and namespace the PKCS#11 provider currently
exposes.

When using a module that exposes multiple tokens, the operator must also
ensure that key generation takes place on the intended token. Setting
`TOKEN_LABEL` alone does not guarantee this, since the current key-generation
commands do not explicitly select the token by that label. The scripts are
**not idempotent**. Running them again may attempt to create objects with
existing labels or generate a new hierarchy that does not match the previously
published certificates. CA generation should therefore be treated as an
explicit provisioning operation, not as a routine deployment command.

### 5.2 Creating a complete MCA

The `create-test-ca-all-envs.sh` script is intended to create the full
certificate hierarchy for the supported CI environments. It first invokes
`create-test-ca.sh --create-root`, generating one common Root CA key and
certificate. It then creates the Intermediate CAs and signing certificates for
`dev`, `prod`, `dbg`, and `release`.

For each environment, it requests intermediate, SLSA, Cosign, OTA, and UEFI
certificate creation.

A typical invocation from a correctly configured HSM environment is:

```bash
cd ci-yubi/ca/script

export P11MODULE=/path/to/pkcs11-module.so
export TOKEN_LABEL=NetHSM
export OUTDIR=/path/to/new-pki-output

./create-test-ca-all-envs.sh
```


This is an illustrative invocation, not a complete production provisioning
command. The correct module, namespace, credentials, subject names, key
labels, and intended outputs must be confirmed before execution. Running the
script generates key pairs inside the selected HSM and creates
certificate-signing requests (CSRs) and X.509 certificates in the output
directory. By default, the script produces a common root and
environment-specific files such as `intermediate-ca-prod.pem`,
`GhafInfraSignECP256-prod.pem`, and `GhafInfraSignProv-prod.pem`.

The dedicated `GhafInfraSignReleasePolicy` key is not created by this script
and requires a separate provisioning step. The generated certificate files are
local outputs. The script does not automatically publish them to
`ghaf-infra-pki`, create all required verification bundles, update the
consuming flake lock files, or change Jenkins signing configuration. These
actions are separate operational steps.

### 5.3 Creating selected certificates

The lower-level `create-test-ca.sh` script supports the following command-line
options:

| Option | Function |
|---|---|
| `--create-root` | Create the Root CA |
| `--create-intermediate` | Create an Intermediate CA |
| `--create-slsa` | Create binary and provenance signing keys and certificates |
| `--create-cosign` | Create a Cosign signing key and certificate |
| `--create-ota` | Create an OTA signing key and certificate |
| `--create-uefi` | Create UEFI PK, KEK and db keys and certificates |
| `--env NAME` | Apply an environment suffix to generated names and subjects |
| `--help` | Display command usage |

To create only the common Root CA:

```bash
./create-test-ca.sh --create-root
```


To create the development Intermediate CA and SLSA signing certificates:

```bash
./create-test-ca.sh \
  --create-intermediate \
  --create-slsa \
  --env dev
```


To create a Cosign key and certificate while reusing an existing intermediate
CA:

```bash
./create-test-ca.sh \
  --create-cosign \
  --env dev
```


When an existing root or intermediate is reused, the corresponding certificate
file must be present in the configured output directory, and the associated
private key must be accessible through PKCS#11 using the expected object
label. When no component-selection option is given, the script selects all
non-root signing components. When `--create-root` is used by itself, it
creates only the root. The `--env` option appends the specified environment to
non-root object labels, output basenames, and certificate subjects. If
`--create-root` is also specified, the suffix is applied to the newly created
root.

For the standard MCA flow, the root is generated once without an environment
suffix.

### 5.4 Configuration through environment variables

The script accepts several environment variables that control its behavior.

`P11MODULE` is mandatory and specifies the PKCS#11 module path. For CA
creation, a direct HSM-specific module is preferable to a module exposing
multiple HSMs.

`TOKEN_LABEL` identifies the PKCS#11 token used in generated key URIs and
defaults to `NetHSM`.

`OUTDIR` determines where CSRs and public certificates are written. It
defaults to `pki-out`.

Variables such as `ROOT_LABEL`, `INT_LABEL`, `LEAF_BIN_LABEL`, and
`LEAF_PROV_LABEL` control the names of key objects inside the HSM. Similar
variables exist for Cosign, OTA, and UEFI keys. Certificate subjects are
configurable through variables such as `ROOT_SUBJ` and `INT_SUBJ`.

Certificate validity periods are controlled using the following variables:

| Variable | Default |
|---|---:|
| `ROOT_DAYS` | 7300 days |
| `INT_DAYS` | 3650 days |
| `LEAF_DAYS` | 365 days |
| `UEFI_DAYS` | 3650 days |

These correspond approximately to 20 years for root certificates, 10 years for
intermediates, one year for regular leaf certificates, and 10 years for UEFI
certificates. These are creation defaults, not automatic renewal policies. The
`ROOT_EXT`, `INT_EXT`, and `LEAF_EXT` variables allow alternative certificate
extension files to be selected.

`UEFI_CONF` specifies the directory containing UEFI-specific configuration
files, while `UEFI_KEY_TYPE` controls the algorithm and size of the generated
UEFI keys. Its default is `rsa:2048`.

For a new environment or rotation, the configuration should be reviewed as a
whole. In particular, changing an object label without updating the
corresponding consuming configuration may result in a key that exists on the
HSM but cannot be selected by CI.

## 6. Certificate Extension and OpenSSL Configuration Files

The `ci-yubi/ca/script` directory includes several configuration files
controlling the certificates that are created. These files are important
because a certificate contains more than a public key. Its extensions describe
whether the key belongs to a Certificate Authority, whether it can sign other
certificates, and what cryptographic purposes it is intended to serve.

### 6.1 Root CA extensions

The `root.ext` file contains:

```ini
basicConstraints = critical, CA:TRUE
keyUsage = critical, keyCertSign, cRLSign
```


`basicConstraints` declares that the certificate belongs to a Certificate
Authority.

The value `CA:TRUE` permits the key to act as a certificate issuer, subject to
the applicable certificate-chain rules. The `keyUsage` setting restricts the
certificate to CA-related operations. `keyCertSign` permits signing other
certificates, while `cRLSign` permits signing certificate revocation lists.
The `critical` flag means certificate-validation software is expected to
understand and enforce the extension.

The presence of `cRLSign` does not mean that a certificate revocation service
is automatically implemented.

### 6.2 Intermediate CA extensions

The `intermediate.ext` file uses similar settings, but includes:

```ini
basicConstraints = critical, CA:TRUE, pathlen:0
```


The `pathlen:0` restriction means that no additional non-self-issued
Intermediate CA certificates may appear below this intermediate in a valid
certification path. This is appropriate for the current hierarchy, where
Intermediate CAs issue operational leaf certificates rather than additional
subordinate CAs. The file also specifies `subjectKeyIdentifier` and
`authorityKeyIdentifier`. These extensions help verification software
associate a certificate with the correct issuer and signing key.

### 6.3 Leaf certificate extensions

The `leaf.ext` file specifies:

```ini
basicConstraints = critical, CA:FALSE
keyUsage = critical, digitalSignature
extendedKeyUsage = codeSigning
```


Here, `CA:FALSE` indicates that the certificate is not a CA and cannot be used
to issue subordinate certificates. The `digitalSignature` usage permits
signing operations, while `codeSigning` identifies the certificate as intended
for software-signing applications. These restrictions help prevent operational
signing keys from being accepted as certificate authorities by compliant
certificate-validation software.

They do not automatically restrict the operations permitted on the underlying
private key by the HSM. HSM-level permissions must be configured separately.

### 6.4 UEFI configuration files

The `conf/` directory contains configuration files for generating UEFI
certificates:

`create_PK_cert.ini`, `create_KEK_cert.ini`, and `create_DB_cert.ini` define
certificate-request settings and subject defaults.

`sign_KEK_csr.ini` and `sign_DB_csr.ini` define the extensions applied when
signing the KEK and db certificate requests.

Typical subject fields include the country (`C`), locality (`L`), organization
(`O`), organizational unit (`OU`), and common name (`CN`). The
certificate-generation script also passes an explicit `-subj` argument to
OpenSSL. Consequently, changing the distinguished-name entries in the `.ini`
files alone may not change the final certificate subject. The corresponding
script environment variables must also be reviewed.

For UEFI Secure Boot, the PK, KEK, and db have different firmware
responsibilities:

**PK (Platform Key)** establishes ownership of the Secure Boot configuration
and authorizes changes to key-enrollment policy.

**KEK (Key Exchange Key)** authorizes authenticated changes to the firmware
signature databases.

**db (allowed signature database)** contains certificates or hashes that
firmware accepts when validating EFI binaries.

The CA relationships represented in X.509 certificates should not be confused
with the firmware's Secure Boot authorization rules. A firmware's acceptance
of an EFI binary depends on the enrolled Secure Boot databases and applicable
revocation state. The generated UEFI certificates are therefore only one part
of a complete Secure Boot provisioning process.

## 7. Certificate Publication and Verification

After creating a new certificate hierarchy, the generated certificates must be
reviewed and published. Before publication, an operator should verify that
each certificate has the intended subject, issuer, validity period, public
key, and X.509 extensions.

The contents of an individual certificate can be inspected with:

```bash
openssl x509 -in certificate.pem -noout -text
```


Its identity, validity period, and SHA-256 fingerprint can be displayed using:

```bash
openssl x509 -in certificate.pem \
  -noout -subject -issuer -dates \
  -fingerprint -sha256
```


The generated leaf certificates must also form valid certificate chains.

For example, an environment-specific chain can be inspected with:

```bash
openssl verify \
  -CAfile pki-out/root-ca.pem \
  -untrusted pki-out/intermediate-ca-dev.pem \
  pki-out/GhafInfraSignECP256-dev.pem
```


This checks the certificate chain but does not prove that the private key on
the HSM is usable or that the certificate corresponds to the intended PKCS#11
object. A real signing and verification test is also required. The approved
public certificates should then be added to the appropriate location in
`ghaf-infra-pki`. The repository should contain the certificates and
verification bundles required by consumers, with a clear distinction between
regions, environments, and key generations.

After the new certificates have been published, the affected consumers must
update their pinned `ghaf-infra-pki` dependency. Signing and verification
should be tested independently. Successful signature generation only proves
that a key is usable through the HSM. It does not prove that Jenkins
consumers, test agents, or release-verification tools trust the corresponding
public certificate. For UEFI signing, validation must also include a Secure
Boot test on representative target hardware.

## 8. Key Lifecycle and Rotation

### 8.1 Why keys must be rotated

Signing keys and certificates have finite operational lifetimes. Rotation may
be required because a certificate is approaching expiration, a key or
algorithm no longer meets security requirements, an HSM is being replaced, or
the scheduled operational lifetime of a private key has been reached. Rotation
must also be performed when private key compromise is suspected or confirmed.

Routine rotation and compromise recovery are different processes. Routine
rotation can normally be planned as a controlled transition between old and
new signing identities. The old identity may remain trusted temporarily so
that previously signed artifacts continue to verify. A compromised key,
however, cannot be treated as trustworthy simply because its certificate has
not expired. Recovery may require revocation or removal from trust policies,
re-signing affected artifacts, updating Secure Boot databases, and
investigating potentially affected releases.

The certificate expiration date should be considered a final deadline rather
than the intended rotation date. Rotations should be scheduled sufficiently
early to permit testing, deployment, and rollback.

### 8.2 Recommended rotation schedule

Until ephemeral signing identities are introduced, the following operational
key rotation schedule should be adopted for the Ghaf infrastructure:

| Key type | Recommended rotation interval |
|---|---|
| Root CA | Planned replacement within certificate lifetime, or earlier when required |
| Intermediate CA | At least every 5 years |
| SLSA binary signing | Annually |
| SLSA provenance signing | Annually |
| Cosign signing | Annually |
| Release-policy signing | Annually |
| OTA signing | Every 1–3 years, coordinated with deployed verification keys |
| UEFI db signing | Every 2–3 years, subject to device trust management |
| UEFI PK and KEK | Planned replacement within certificate lifetime, coordinated with device lifecycle |

Root and Intermediate CA keys should additionally be reviewed annually to
ensure that their cryptographic algorithms, protection mechanisms, access
permissions, and remaining lifetimes are still appropriate. For annually
rotated signing keys, preparation should begin at least 60 days before
certificate expiration. The new signing identity should preferably become
operational at least 30 days before the old certificate expires. For Root CAs
and Intermediate CAs, replacement planning should begin at least one year
before certificate expiration.

UEFI and OTA signing-key rotation must also account for the ability to update
public verification keys on deployed devices. If the recommended rotation
interval cannot be met, the exception should be documented together with the
reason, associated risk, and proposed migration plan. Any suspected compromise
overrides the normal rotation schedule and requires immediate action.

### 8.3 Double-namespace rotation for NetHSM

For NetHSM, the recommended approach is to maintain two independent
namespaces, allowing a new key hierarchy to be prepared without disturbing the
currently active one. For example, the active namespace might be called
`ghafsign-blue`, while a replacement hierarchy is prepared in
`ghafsign-green`. Each namespace contains its own CA keys and operational
signing keys.

The same logical key labels can be reused across namespaces because the
namespace itself separates the underlying objects. The recommended process is
to prepare the inactive namespace, generate its CA hierarchy, validate the
resulting certificates, and publish the new verification material before
switching production signing traffic. This allows the old namespace to remain
operational while the replacement is being prepared.

In the existing gateway implementation, the NetHSM PKCS#11 configuration is
generated from `hosts/nethsm-gateway/nethsm.nix`. The configured operator
username identifies the namespace, using the NetHSM convention
`namespace~username`. Switching namespaces therefore requires updating the
relevant PKCS#11 configuration and credentials on the gateway, followed by
controlled service activation and verification. The new namespace becomes
active for production signing when the gateway's PKCS#11 provider is
configured to access it.

The change must be coordinated with certificate publication. If the gateway
begins signing with new keys before consumers trust their certificates, the
resulting signatures may fail verification. During the transition,
verification systems may need to recognize both old and new public
certificates. This is particularly important for historical artifacts, which
must continue to be verifiable after the signing keys used to create them have
been retired.

The existing verification configuration primarily identifies keys using
PKCS#11 token and object labels. If both key generations reuse the same
labels, certificate publication must allow the verifier to distinguish or try
the appropriate certificates. Overwriting an existing certificate file without
preserving access to its previous generation is not sufficient. The
verification tooling and configured certificate directories must support the
required transition. The two production gateways should be rotated separately,
keeping a known-working signing path available whenever possible.

It is not necessary to replace an entire CA hierarchy whenever an individual
operational signing key is rotated. Where appropriate, new leaf keys can be
created under an existing Intermediate CA. Full namespace replacement is
particularly useful when rotating an entire signing-key set, replacing CA
keys, or preparing a clean hierarchy for a new operational period.

### 8.4 Rotation on YubiHSM 2

YubiHSM 2 does not provide the same NetHSM namespace mechanism. A similar
operational separation can be achieved by using distinct key-object naming
prefixes for successive key generations.

For example:

```text
uefi-ghaf-v1-pk
uefi-ghaf-v1-kek
uefi-ghaf-v1-db

uefi-ghaf-v2-pk
uefi-ghaf-v2-kek
uefi-ghaf-v2-db
```


Both generations can exist simultaneously on the same YubiHSM, assuming
sufficient object capacity and compatible access permissions. This permits the
replacement keys to be prepared and tested before the old keys are retired.
The naming convention should be used consistently for related keys and
certificates. Where stronger access separation is required, YubiHSM domains
and authentication-key permissions should also be considered. Naming prefixes
alone do not provide access-control isolation.

Unlike NetHSM namespace rotation, switching YubiHSM keys generally requires
updating the PKCS#11 key selection, such as the object URI in
`hosts/hetzci/signing.nix`, unless an additional gateway-side routing or alias
mechanism is implemented. The current `create-test-ca.sh` defaults to
different UEFI labels, so its outputs and the production Jenkins configuration
must be explicitly aligned.

### 8.5 UEFI Secure Boot rotation: production and test laboratory

UEFI Secure Boot rotation differs from SLSA signing-key rotation because the
verification certificates are enrolled in the firmware of physical devices.
Changing the signing key on a YubiHSM does not automatically update any target
device. The appropriate rotation procedure depends on how Secure Boot is
managed on the affected devices.

**Production devices**

In a conventional production Secure Boot deployment, changes to the firmware
trust configuration are controlled through the PK and KEK hierarchy. When
rotating the db signing key, devices should first be prepared to trust the new
signing certificate, typically while retaining the old certificate for
compatibility during the transition. Only after the updated trust
configuration has been successfully deployed and tested should production
signing switch to the new key.

Rotation of PK or KEK requires additional care because these keys control the
authorization of subsequent changes to the Secure Boot configuration.
Production Secure Boot rotations should therefore include a documented
enrollment plan, a recovery procedure, and verification on representative
hardware before broad deployment.

**Ghaf test laboratory**

The Ghaf test laboratory follows a different operational model. Testers
normally manage Secure Boot trust directly on the devices by updating the
certificate enrolled in the `db` signature database. In this setup, a change
to the UEFI signing key does not normally require replacing PK or KEK, or
performing a managed PK/KEK-based migration. When a new db signing key is
introduced, the corresponding public certificate must be made available to the
testers and enrolled directly on the affected test devices.

The devices can then be used to verify and boot artifacts signed with the
replacement key. If a test device is still configured to trust only the
previous db certificate, artifacts signed with the new key may fail to boot
until its trust configuration is updated. The main operational requirement in
the test laboratory is therefore coordination between the infrastructure
maintainers performing the key rotation and the testers responsible for the
devices.

The production enrollment precautions described above apply to managed
production deployments, rather than routine laboratory testing where direct
firmware trust management is available. In both cases, a successful signing
operation should be followed by an actual Secure Boot validation on the target
hardware.

### 8.6 Private key retention and retirement policy

Retaining an old private signing key is different from retaining its public
certificate. The private key is required to create new signatures. It is not
required to verify signatures that have already been created. As a result,
there is generally no reason to retain retired private signing keys
indefinitely.

The following policy should be adopted for routine Ghaf signing-key rotations.

**Transition period**

After the replacement signing identity has been activated and validated, the
previous private signing key should be retained for a maximum of 30 days as a
rollback option. During this period, the old key should be removed from normal
CI signing selection. Access to it should be restricted to explicitly
authorized maintenance or rollback operations. The rollback period must not
extend beyond the old key's approved operational lifetime or certificate
expiration.

**Permanent retirement**

At the end of the rollback period, the previous private signing key should be
permanently deleted from the HSM, provided that the replacement has been
validated and no authorized operational dependency remains. Any recoverable
backup copies of retired private keys should also be removed or rendered
unrecoverable in accordance with the HSM backup and recovery process. For
NetHSM namespace-based rotation, the inactive namespace can be cleared after
its contents are no longer required. The namespace can then be reused for
preparing the next generation of signing keys.

Before clearing a namespace, the operator must verify that no still-required
CA or operational keys remain in it.

**Exceptions for CA, UEFI, and OTA keys**

The standard 30-day rollback period applies primarily to replaced operational
artifact-signing keys. CA private keys, UEFI PK and KEK keys, and certain OTA
signing keys may have additional dependencies. For example, an existing KEK
may still be required to authorize trust updates on deployed devices. An
Intermediate CA may still be required to issue certificates for operational
keys that have not yet been migrated.

Such keys may be retained beyond the standard rollback period only when a
specific operational requirement has been identified. The exception should
document the reason for retention, permitted uses, responsible owner, and
planned retirement date. The requirement should be reviewed at least every 90
days until the key is retired.

**Compromised keys**

The normal rollback period does not apply to a suspected or confirmed
compromised key. Its use for signing must stop immediately. Access must be
restricted, the incident investigated, and affected trust configurations
updated. Any preservation of compromised private key material for
investigation must take place under controlled incident-response procedures,
not as part of normal operational signing.

### 8.7 Public certificate retention policy

Public certificates have different retention requirements from private keys. A
public certificate does not enable someone to create signatures using the
corresponding private key. Keeping historical public certificates is therefore
generally necessary for maintaining the verifiability of previously released
artifacts. The recommended Ghaf policy is to retain public certificates, their
certificate chains, fingerprints, and associated lifecycle records
indefinitely.

The storage requirements for public certificates are negligible compared with
the value of preserving historical verification capability. However, retention
does not mean that all historical certificates should remain authorized for
signing new artifacts.

The PKI repository should distinguish between:

- Active certificates associated with current signing keys.
- Staged certificates prepared for an upcoming rotation.
- Retired certificates retained for historical verification.
- Compromised or revoked certificates retained for audit and incident investigation.

Retired certificates should remain available through an explicit archive or
historical verification mechanism, rather than being included indefinitely in
unrestricted active trust configurations. Historical verification should use
an appropriate trust policy and, where available, trustworthy evidence of when
the original signature was created. The certificate repository's Git history
provides a useful record of previous certificate generations, but Git history
alone should not be considered a complete historical verification solution.

The relevant certificates and verification policies must remain accessible to
the tools responsible for validating archived releases.

### 8.8 Certificate revocation and trust removal

A certificate may need to be withdrawn before its expiration date, for example
because of a suspected private key compromise or incorrect certificate
issuance. Traditional PKI implementations commonly use Certificate Revocation
Lists (CRLs) or online certificate-status services to communicate this
information. The certificate-generation configuration used by Ghaf includes
extensions permitting CA keys to sign CRLs. However, this does not establish
an operational revocation mechanism by itself.

For the current Ghaf PKI, an effective response may require updating
explicitly trusted certificate sets, verification policies, and consuming
flake revisions. The team should not assume that publishing a revocation list
will cause all existing Ghaf verification tools to reject a certificate. Where
verification tools operate directly on trusted public keys, the affected
certificates or key identities must be explicitly rejected by the applicable
trust configuration.

For UEFI Secure Boot, removing a compromised signing identity from the
accepted trust database, or applying an appropriate revocation mechanism
through `dbx`, may also be necessary on affected devices. The response must
account for already-published artifacts and systems that continue to use an
older pinned trust configuration.

### 8.9 Rotation records

Every key rotation should produce an auditable record. The record should
include the HSM and namespace involved, old and new PKCS#11 object labels,
certificate fingerprints, affected environments, activation date, verification
results, rollback deadline, and final private key deletion date. Any
exceptions to the normal retirement policy should also be recorded.

This information allows future maintainers to determine which keys were
operational at a particular point in time and which certificates correspond to
historical artifacts.

## 9. Operational Validation and Troubleshooting

### 9.1 Identifying the failing component

The most important distinction when troubleshooting signing failures is
whether the problem is related to connectivity, key selection, signing, or
verification. A gateway may be reachable while its HSM is unavailable. An HSM
may be available while the requested key is missing. Signing may succeed while
downstream verification fails because a public certificate is missing or
outdated. The first diagnostic step is therefore to determine which layer is
failing.

The gateway's `pkcs11-daemon` service provides the remote PKCS#11 interface.
The associated NetHSM and YubiHSM services and configuration determine whether
the devices and objects are accessible.

### 9.2 Testing from the CI environment

When investigating a signing problem, it is recommended to connect directly
over SSH to the Jenkins controller of the affected build environment. For
example, when investigating production signing, connect to the production
Jenkins host. When investigating release signing, use the release Jenkins
host. Testing from the affected environment is important because network
connectivity, deployed configuration, credentials, PKCS#11 modules, and
available signing identities may differ between environments.

The signing problem should first be reproduced independently of the Jenkins
pipeline, using the relevant command-line tools and the same PKCS#11
configuration as the affected service. The operator should confirm that the
intended gateway is reachable, that the PKCS#11 token is visible, and that the
required key object can be accessed. Once access has been established, a small
test file can be signed using the required key. The resulting signature should
then be verified using the corresponding public certificate from
`ghaf-infra-pki`.

This separates HSM and PKCS#11 problems from issues related to the Jenkins
pipeline itself. When diagnosing a particular gateway, the test should
explicitly target that gateway rather than allowing automatic selection of an
alternative endpoint. Otherwise, a successful test through the fallback
gateway may conceal a problem with the intended gateway. The test should use
the credentials and permissions applicable to the affected signing operation.
A successful test using administrative credentials does not necessarily
demonstrate that the CI service can perform the same operation.

### 9.3 Common causes of signing failures

If a newly created key is not visible, verify the HSM connection, selected
namespace or token, PKCS#11 object label, permissions, and provider
configuration before attempting to regenerate it. If signature verification
fails, check the exact certificate used, the signed artifact, the signing-key
identifier, the certificate chain where applicable, and the consumer's pinned
PKI package. If certificate rotation has recently taken place, verify that
both the signing and verification environments have received compatible
configurations.

For UEFI signing, additionally confirm that the target device trusts the
certificate corresponding to the signing key. Regenerating keys should never
be the first troubleshooting step.

### 9.4 Gateway maintenance

During maintenance, signing should be drained or otherwise coordinated so that
active signing requests are not interrupted unexpectedly. The production
gateways should be maintained separately whenever possible. Before taking a
gateway offline, the operator should confirm that the alternative signing path
is available and that its signing keys and corresponding certificates are
operational.

After maintenance, connectivity, key access, and actual signing operations
should be tested before considering the gateway fully operational. A
successful network connectivity check alone is not sufficient.

## 10. Operational Practices and Responsibilities

### 10.1 Ownership and change management

The PKI should be maintained as a security-critical infrastructure component
rather than as an incidental part of the CI/CD configuration. Changes to CA
hierarchies, signing identities, or firmware trust material should receive
appropriate review and testing before deployment. Private key material and HSM
credentials must remain protected. The public PKI repository is suitable for
distributing certificates, but not for storing plaintext secrets.

Where practical, key creation, certificate approval, certificate publication,
and production activation should be distinguishable steps. This makes changes
easier to review and reduces the likelihood that an accidental command
immediately affects production signing. The team should assign responsibility
for PKI maintenance, including certificate expiration monitoring, planned
rotations, HSM administration, and incident response. These responsibilities
should belong to an identified operational role or team rather than depending
on a particular individual.

### 10.2 Certificate and key inventory

The team should maintain an up-to-date inventory of HSMs, namespaces, PKCS#11
key labels, certificate fingerprints, expiration dates, gateway assignments,
and consuming services.

For each operational signing identity, the inventory should identify:

- Its purpose and associated CI environment.
- Its HSM, namespace, token, and object label.
- Its public certificate and issuing CA.
- Its certificate validity period and planned rotation date.
- Its lifecycle status and responsible owner.
- Its activation, retirement, and deletion dates, where applicable.

The inventory should not contain passwords, PINs, private keys, or other
confidential authentication material.

### 10.3 Certificate expiration monitoring

Certificate expiration monitoring should be automated wherever possible. The
public certificates available in `ghaf-infra-pki` provide a suitable basis for
implementing expiration checks without requiring access to the HSMs.

The following notification thresholds are recommended for operational leaf
certificates:

| Remaining validity | Expected action |
|---|---|
| 90 days | Confirm rotation schedule and ownership |
| 60 days | Begin preparation of replacement keys and certificates |
| 30 days | Activate and validate the replacement signing identity |
| 7 days | Escalate as a critical operational risk if still active |
| Expired | Remove from active signing use |

Root and Intermediate CA certificates should additionally be monitored against
the one-year replacement planning threshold. Monitoring should distinguish
active certificates from archived or retired certificates. Expiration of a
historical certificate should not generate an operational alert unless a
current dependency still relies on it.

### 10.4 HSM maintenance and disaster recovery

Routine HSM maintenance should include connectivity and signing checks,
controlled configuration deployment, and verification that the alternative
production gateway remains usable. HSM backup and disaster recovery procedures
must be documented separately and tested. Hardware redundancy alone does not
guarantee recoverability from device loss, misconfiguration, or key
compromise.

Backups containing private key material must be protected using the security
mechanisms supported by the respective HSM. The backup lifecycle must also be
consistent with the key retirement policy. A deleted private key should not
remain indefinitely recoverable from historical backups without a documented
operational requirement. The most important operational principle is that **a
signing-key change is not complete until every affected verifier trusts the
intended new identity and no longer relies on unintended old signing
authority.**

## 11. Repository References

The source of truth for current implementation details is distributed across
three repositories. [ghaf-infra-pki](https://github.com/tiiuae/ghaf-infra-pki)
contains public certificates, verification bundles, and Nix flake packaging.
[ghaf-infra](https://github.com/tiiuae/ghaf-infra) contains the gateway and
Jenkins configurations, PKCS#11 routing, and artifact verification
integration. Its [NetHSM
documentation](https://github.com/tiiuae/ghaf-infra/blob/main/docs/nethsm.md)
provides further information on signing behavior.

[ci-yubi](https://github.com/tiiuae/ci-yubi) contains the CA creation scripts
and supporting certificate-generation configuration. Certificate generation
should be reviewed together with the live signing configuration, rather than
considering any one repository independently.

Additional technical references:

- [Nitrokey NetHSM administration documentation](https://docs.nitrokey.com/nethsm/administration)
- [UEFI Secure Boot key creation and management guidance](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/windows-secure-boot-key-creation-and-management-guidance)
- [NIST SP 800-57 Part 1: Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
- [Sigstore Fulcio Certificate Authority](https://docs.sigstore.dev/certificate_authority/overview/)
- [Sigstore timestamp verification](https://docs.sigstore.dev/cosign/verifying/timestamps/)
