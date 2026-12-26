# AWS IRSA & OIDC — Complete Authorization Workflow

> **IRSA = IAM Roles for Service Accounts.**
> A way for Kubernetes pods on Amazon EKS to get **temporary AWS credentials** using an **OIDC identity token**, without storing any long-lived AWS access keys.

*Study notes built from the "IRSA OIDC" document. Diagrams are written in [Mermaid](https://mermaid.js.org/) and render natively on GitHub. All account IDs, issuer URLs, key IDs and timestamps are **illustrative examples**.*

---

## Table of Contents

1. [TL;DR — the 30-second version](#1-tldr--the-30-second-version)
2. [The three mechanisms: AuthN, Federation, AuthZ](#2-the-three-mechanisms-authn-federation-authz)
3. [Example environment used throughout](#3-example-environment-used-throughout)
4. [Big-picture architecture](#4-big-picture-architecture)
5. [Key components (glossary)](#5-key-components-glossary)
6. [What is federation?](#6-what-is-federation)
7. [Anatomy of the OIDC token (JWT)](#7-anatomy-of-the-oidc-token-jwt)
8. [Phase 0 — One-time setup](#8-phase-0--one-time-setup)
9. [Phase 1 — How and when the pod gets the token](#9-phase-1--how-and-when-the-pod-gets-the-token)
10. [Phase 2 — AWS SDK calls STS](#10-phase-2--aws-sdk-calls-sts)
11. [Phase 3 — How STS validates the JWT (JWKS + claims)](#11-phase-3--how-sts-validates-the-jwt-jwks--claims)
12. [Phase 4 — Trust policy evaluation](#12-phase-4--trust-policy-evaluation)
13. [Phase 5 — Temporary credentials issued](#13-phase-5--temporary-credentials-issued)
14. [Phase 6 — IAM authorizes the S3 request](#14-phase-6--iam-authorizes-the-s3-request)
15. [Trust policy vs permissions policy](#15-trust-policy-vs-permissions-policy)
16. [Complete end-to-end sequence diagram](#16-complete-end-to-end-sequence-diagram)
17. [Who does what? (responsibility matrix)](#17-who-does-what-responsibility-matrix)
18. [Hands-on verification commands](#18-hands-on-verification-commands)
19. [Security considerations](#19-security-considerations)
20. [Troubleshooting cheat sheet](#20-troubleshooting-cheat-sheet-supplementary)
21. [Revision flashcards](#21-revision-flashcards)
22. [Key takeaways](#22-key-takeaways)

---

## 1. TL;DR — the 30-second version

```text
Pod starts ──► gets a signed JWT (OIDC token) from Kubernetes
           ──► AWS SDK sends JWT + Role ARN to AWS STS
           ──► STS verifies signature (JWKS) + claims (iss, aud, sub, exp)
           ──► STS checks the IAM role TRUST policy
           ──► STS returns TEMPORARY credentials
           ──► Pod calls S3 with those credentials
           ──► IAM checks the role's PERMISSIONS policy ──► allow / deny
```

| Question | Answer |
|---|---|
| Who proves *which service account* the pod uses? | **Kubernetes** (OIDC token) |
| Who decides *if that identity may assume the role*? | **AWS STS + IAM trust policy** |
| Who decides *what the role can do* (e.g. read S3)? | **IAM permissions policy** |
| Does the OIDC token itself grant S3 access? | **No.** It only establishes identity. |

---

## 2. The three mechanisms: AuthN, Federation, AuthZ

IRSA combines three separate mechanisms. Keeping them apart is the key to understanding everything else.

| # | Mechanism | Who performs it | What happens |
|---|---|---|---|
| 1 | **Authentication** | Kubernetes (EKS OIDC issuer) | Issues a signed OIDC identity token for the pod's ServiceAccount |
| 2 | **Federation & role assumption** | AWS STS + IAM trust policy | Validates the token, checks the trust policy, issues temporary credentials |
| 3 | **Authorization** | AWS IAM (role permissions policy) | Evaluates every AWS API call (e.g. S3) against the role's permissions |

```mermaid
flowchart LR
    subgraph K8S["Kubernetes (EKS)"]
        A["1. AUTHENTICATION<br/>Issue OIDC token<br/>'I am production/s3-reader'"]
    end
    subgraph AWSSTS["AWS STS + IAM trust"]
        B["2. FEDERATION<br/>Validate token and<br/>check trust policy<br/>'May you assume this role?'"]
    end
    subgraph AWSIAM["AWS IAM permissions"]
        C["3. AUTHORIZATION<br/>Evaluate role permissions<br/>'May this role read S3?'"]
    end
    A --> B --> C
```

> **The most important concept:** *OIDC does not authorize the pod to access AWS services directly.* It only proves identity, so AWS can decide whether to hand out IAM role credentials.

---

## 3. Example environment used throughout

| Component | Example value |
|---|---|
| AWS account | `123456789012` |
| AWS Region | `us-east-1` |
| EKS cluster | `production-eks` |
| Kubernetes namespace | `production` |
| Kubernetes ServiceAccount | `s3-reader` |
| IAM role | `EKS-S3-ReadOnly` |
| Target AWS service | Amazon S3 (bucket `production-data`) |
| OIDC issuer URL | `https://oidc.eks.us-east-1.amazonaws.com/id/EXAMPLE` |
| IAM OIDC provider ARN | `arn:aws:iam::123456789012:oidc-provider/oidc.eks.us-east-1.amazonaws.com/id/EXAMPLE` |

---

## 4. Big-picture architecture

Reference image from the source document (place `irsa-oidc-workflow.png` in the same folder as this file for it to display):

![EKS_IRSA_OIDC_FLOW](https://raw.githubusercontent.com/Harish-0930/Devops/main/Kubernetes/pictures/Designer.png
)

The same picture as a diagram:

```mermaid
flowchart LR
    subgraph EKS["Kubernetes - Amazon EKS"]
        API["Kubernetes API Server<br/>(issues OIDC token)"]
        subgraph POD["Pod (uses ServiceAccount s3-reader)"]
            TOK["Projected token<br/>(OIDC JWT)"]
            SDK["AWS SDK"]
        end
        SA["ServiceAccount s3-reader<br/>annotated with IAM role ARN"]
    end

    subgraph AWS["AWS Account"]
        OIDC["IAM OIDC Identity Provider<br/>(trusts EKS OIDC issuer)"]
        STS["AWS STS<br/>AssumeRoleWithWebIdentity"]
        ROLE["IAM Role EKS-S3-ReadOnly<br/>trust policy + permissions policy"]
        S3[("Amazon S3<br/>production-data")]
    end

    SA -. "pod uses" .-> POD
    API -- "1 - signed JWT mounted into pod" --> TOK
    SDK -- "2 - JWT + Role ARN" --> STS
    STS <-- "3 - validate issuer and keys" --> OIDC
    STS <-- "4 - check trust policy" --> ROLE
    STS -- "4 - temporary credentials" --> SDK
    SDK -- "5 - S3 API call" --> S3
    ROLE -. "6 - permissions evaluated" .-> S3
```

### Step-by-step summary (matches the numbers above)

| Step | Event | Detail |
|---|---|---|
| **1** | Kubernetes issues an OIDC token | Pod receives a **projected service account token**, signed by the EKS cluster's OIDC issuer |
| **2** | Pod requests AWS credentials | AWS SDK reads the token + role ARN and calls **STS `AssumeRoleWithWebIdentity`** |
| **3** | AWS verifies the token | STS checks signature (via JWKS) and claims against the **IAM OIDC provider** and the role's **trust policy** |
| **4** | AWS authorizes role assumption | If the trust policy conditions are satisfied, STS issues **temporary credentials** |
| **5** | Pod accesses S3 | SDK uses the temporary credentials to call S3 |
| **6** | IAM evaluates permissions | Role's permissions policies (and SCPs, resource policies, etc.) **allow or deny** the request |

---

## 5. Key components (glossary)

| Component | Role in IRSA |
|---|---|
| **Kubernetes API server** | Issues a short-lived, signed OIDC token for the pod's service account |
| **ServiceAccount** | Kubernetes identity for the pod; annotated with the IAM role ARN |
| **EKS pod identity webhook** | Mutates the pod spec at creation: adds the token volume and AWS env vars |
| **kubelet** | Requests the token via the TokenRequest API, mounts it, and refreshes it before expiry |
| **Pod** | Runs the application and AWS SDK that uses the token |
| **IAM OIDC identity provider** | IAM resource that **trusts the EKS OIDC issuer** |
| **AWS STS** | Validates the token and issues temporary credentials |
| **IAM role** | Has a **trust policy** (who can assume) and **permissions policy** (what they can do) |
| **JWKS endpoint** | Publishes the issuer's **public** signing keys |
| **Amazon S3** | The example target service |

---

## 6. What is federation?

**Identity federation** = establishing trust between **two independent identity systems**.

| System | Manages |
|---|---|
| **Kubernetes** | The pod's ServiceAccount identity |
| **AWS IAM** | Permissions to AWS resources |

Instead of creating an IAM user with permanent access keys for every Kubernetes app, AWS **trusts identities issued by the EKS OIDC provider**. This is called **web identity federation**.

```mermaid
flowchart LR
    K["Kubernetes<br/>(identity system A)<br/>'Who is this pod?'"]
    T{{"Trust relationship<br/>IAM OIDC provider +<br/>role trust policy"}}
    I["AWS IAM<br/>(identity system B)<br/>'What may it access?'"]
    K -- "OIDC token" --> T --> I
```

**Benefit:** workloads obtain **temporary** credentials; **no long-lived AWS access keys** are stored anywhere.

---

## 7. Anatomy of the OIDC token (JWT)

A JWT has three dot-separated parts:

```text
Header . Payload . Signature
```

```mermaid
flowchart LR
    H["HEADER<br/>alg, kid, typ"] --- P["PAYLOAD<br/>iss, aud, sub, exp, iat,<br/>kubernetes.io"] --- S["SIGNATURE<br/>signed with the issuer's<br/>PRIVATE key"]
```

### 7.1 Decoded header (illustrative)

```json
{
  "alg": "RS256",
  "kid": "example-signing-key-id",
  "typ": "JWT"
}
```

`kid` tells AWS **which public key** in the JWKS to use for verification.

### 7.2 Decoded payload (illustrative)

```json
{
  "aud": ["sts.amazonaws.com"],
  "exp": 1790000000,
  "iat": 1789996400,
  "iss": "https://oidc.eks.us-east-1.amazonaws.com/id/EXAMPLE",
  "sub": "system:serviceaccount:production:s3-reader",
  "kubernetes.io": {
    "namespace": "production",
    "serviceaccount": {
      "name": "s3-reader",
      "uid": "example-service-account-uid"
    },
    "pod": {
      "name": "s3-reader-pod",
      "uid": "example-pod-uid"
    }
  }
}
```

### 7.3 Claim reference

| Claim | Full name | Meaning in IRSA | Example |
|---|---|---|---|
| `iss` | Issuer | The EKS OIDC issuer that created the token | `https://oidc.eks.us-east-1.amazonaws.com/id/EXAMPLE` |
| `aud` | Audience | Intended recipient of the token | `sts.amazonaws.com` |
| `sub` | Subject | The Kubernetes ServiceAccount | `system:serviceaccount:production:s3-reader` |
| `exp` | Expiration | When the token expires | Unix timestamp |
| `iat` | Issued at | When the token was issued | Unix timestamp |
| `kubernetes.io` | K8s-specific info | Namespace, ServiceAccount, pod details | — |

### 7.4 Understanding `aud` (Audience)

- In standard IRSA configurations: `aud = sts.amazonaws.com`
- Means: *"this token is intended for AWS STS."*
- AWS checks that the audience is acceptable for the configured OIDC provider and trust policy.

### 7.5 Understanding `sub` (Subject)

```text
system:serviceaccount:production:s3-reader
└───────┬───────────┘ └───┬────┘ └───┬────┘
   fixed prefix        namespace   ServiceAccount name
```

| Part | Meaning |
|---|---|
| `system:serviceaccount` | Kubernetes service account subject format |
| `production` | Kubernetes **namespace** |
| `s3-reader` | **ServiceAccount name** |

The IAM trust policy uses this claim to **restrict role assumption to one specific ServiceAccount**.

### 7.6 What the token does **not** contain

| ❌ Not in the token | Where it comes from instead |
|---|---|
| The IAM role ARN | The `AWS_ROLE_ARN` environment variable |
| The role's permissions | The IAM role's permissions policy |
| AWS credentials | Issued later by STS |

> The token carries the OIDC issuer (`iss`) and the ServiceAccount identity (`sub`, plus namespace/name in `kubernetes.io`). It does not carry IAM permissions or normally the role ARN.*

---

## 8. Phase 0 — One-time setup

Before any pod can use IRSA, these pieces must exist. (Setup specifics are summarized from the document's example configuration.)

```mermaid
flowchart TD
    A["EKS cluster has an OIDC issuer URL<br/>https://oidc.eks.us-east-1.amazonaws.com/id/EXAMPLE"]
    B["Register an IAM OIDC identity provider<br/>for that issuer in the AWS account"]
    C["Create IAM role EKS-S3-ReadOnly"]
    D["Attach TRUST policy<br/>Principal.Federated = OIDC provider ARN<br/>Conditions on aud and sub"]
    E["Attach PERMISSIONS policy<br/>s3:ListBucket, s3:GetObject"]
    F["Create Kubernetes ServiceAccount s3-reader<br/>annotated with eks.amazonaws.com/role-arn"]
    G["Deploy pod that uses serviceAccountName s3-reader"]
    A --> B --> C --> D --> E --> F --> G
```

### 8.1 ServiceAccount annotated with the role ARN

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: s3-reader
  namespace: production
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/EKS-S3-ReadOnly
```

This annotation is how the EKS webhook knows **which role ARN to inject** into the pod.

---

## 9. Phase 1 — How and when the pod gets the token

> **Question:** *How does the pod receive the token, and when?*
> **Answer:** Automatically, **at pod creation / startup**. The pod does **not** call AWS to get this token. It is normally already in the container when the application starts.

```mermaid
sequenceDiagram
    autonumber
    participant U as User / Deployment
    participant API as Kubernetes API Server
    participant WH as EKS Pod Identity Webhook
    participant KL as kubelet
    participant POD as Pod (container)

    U->>API: Create pod (serviceAccountName = s3-reader)
    API->>WH: Admission review of pod spec
    WH-->>API: Mutated spec adds projected token volume,<br/>AWS_ROLE_ARN and AWS_WEB_IDENTITY_TOKEN_FILE
    API->>KL: Schedule pod on node
    KL->>API: TokenRequest API (request SA token)
    API-->>KL: Signed JWT (signed with API server private key)
    KL->>POD: Mount token via projected volume
    Note over POD: Token available at<br/>/var/run/secrets/eks.amazonaws.com/serviceaccount/token
    loop Before token expiry
        KL->>API: Refresh token
        KL->>POD: Update mounted token file
    end
```

### 9.1 What the webhook injects

| Injected item | Value (example) |
|---|---|
| Projected service account token volume | mounted into the container |
| `AWS_ROLE_ARN` | `arn:aws:iam::123456789012:role/EKS-S3-ReadOnly` |
| `AWS_WEB_IDENTITY_TOKEN_FILE` | `/var/run/secrets/eks.amazonaws.com/serviceaccount/token` |

### 9.2 The five things that happen at pod start

1. The **EKS pod identity webhook** configures the pod for IRSA.
2. The **kubelet** requests a projected ServiceAccount token using the **TokenRequest API**.
3. The **Kubernetes API server** creates a JWT containing the ServiceAccount identity.
4. The API server **signs** the JWT with its **private signing key**.
5. The kubelet **mounts** the token into the pod.

> **Remember:** the kubelet also **refreshes** the projected token before it expires.

---

## 10. Phase 2 — AWS SDK calls STS

When the application needs AWS credentials (e.g. to read an S3 object), the SDK's **credential provider chain** selects the **web identity credentials provider** and does this automatically:

```mermaid
flowchart LR
    A["App calls<br/>S3 GetObject"] --> B["AWS SDK credential<br/>provider chain"]
    B --> C["Reads AWS_ROLE_ARN"]
    B --> D["Reads JWT from<br/>AWS_WEB_IDENTITY_TOKEN_FILE"]
    C --> E["Calls STS<br/>AssumeRoleWithWebIdentity"]
    D --> E
```

**Conceptual STS request:**

```text
AssumeRoleWithWebIdentity
  RoleArn:          arn:aws:iam::123456789012:role/EKS-S3-ReadOnly
  WebIdentityToken: eyJhbGciOiJSUzI1NiIs...
  RoleSessionName:  <session name>
```

| Request field | Source |
|---|---|
| Role ARN | `AWS_ROLE_ARN` env var (set by the webhook) |
| Web identity token | File at `AWS_WEB_IDENTITY_TOKEN_FILE` |
| Role session name | Provided by the SDK |

> At this point the pod has **not yet** received any AWS credentials.

---

## 11. Phase 3 — How STS validates the JWT (JWKS + claims)

This is the heart of the workflow.

### 11.1 What is JWKS?

A **JSON Web Key Set** is a collection of **public** cryptographic keys published by an identity provider.

| Item | URL (illustrative) |
|---|---|
| OIDC discovery document | `https://oidc.eks.us-east-1.amazonaws.com/id/EXAMPLE/.well-known/openid-configuration` |
| JWKS endpoint (given by `jwks_uri` in the discovery doc) | `https://oidc.eks.us-east-1.amazonaws.com/id/EXAMPLE/keys` |

Simplified JWKS response:

```json
{
  "keys": [
    {
      "kty": "RSA",
      "kid": "example-signing-key-id",
      "use": "sig",
      "alg": "RS256",
      "n": "example-rsa-modulus",
      "e": "AQAB"
    }
  ]
}
```

*(The modulus is illustrative — not a usable key.)*

### 11.2 Private key signs, public key verifies

```mermaid
flowchart LR
    subgraph ISSUER["Kubernetes / EKS OIDC issuer"]
        PRIV["PRIVATE signing key<br/>(never leaves the issuer)"]
        PUB["PUBLIC key<br/>published at the JWKS endpoint"]
    end
    PRIV -- "Signature = Sign(private key,<br/>header + '.' + payload)" --> JWT["JWT<br/>header.payload.signature"]
    JWT --> STS["AWS STS"]
    PUB -- "fetched or cached" --> STS
    STS --> V{"Verify(public key,<br/>signed data, signature)"}
    V -- "valid" --> OK["Token authentic and unmodified"]
    V -- "invalid" --> NO["Reject"]
```

```text
Signature          = Sign(private key, encoded header + "." + encoded payload)
Signature check    = Verify(public key, signed data, signature)
```

**If verification succeeds, AWS knows:**
- The JWT was signed by the private key matching the trusted public key.
- The signed header and payload were **not modified**.

> **AWS never needs the private key** to verify the token.

### 11.3 Why a pod cannot forge another identity

If someone edits the payload:

```text
sub = system:serviceaccount:production:s3-reader
  ↓ tampered to
sub = system:serviceaccount:production:admin
```

…the original signature **no longer validates**. Hence **a pod cannot simply modify its JWT to impersonate another ServiceAccount.**

### 11.4 Key rotation

EKS **rotates** its OIDC signing keys periodically and **retains public keys for a period** so that existing tokens can still be validated. The `kid` in the JWT header lets AWS pick the right key.

### 11.5 The five checks STS performs

| # | Check | What AWS verifies | Example |
|---|---|---|---|
| **1** | **Issuer (`iss`)** | Token issuer corresponds to a trusted IAM OIDC provider | `https://oidc.eks.us-east-1.amazonaws.com/id/EXAMPLE` |
| **2** | **Signature** | JWT signed by the issuer's key (verified using JWKS public key chosen by `kid`) | RS256 signature valid |
| **3** | **Audience (`aud`)** | Token is intended for AWS STS | `sts.amazonaws.com` |
| **4** | **Subject (`sub`)** | Evaluated through the role trust policy conditions | `system:serviceaccount:production:s3-reader` |
| **5** | **Validity** | Token not expired and other validity requirements met | `exp` in the future |

### 11.6 Validation decision flow

```mermaid
flowchart TD
    START["STS receives<br/>AssumeRoleWithWebIdentity<br/>RoleArn + JWT"] --> ISS{"Does iss match a registered<br/>IAM OIDC provider?"}
    ISS -- "No" --> F1["DENY<br/>Provider not found / not trusted"]
    ISS -- "Yes" --> KEY["Obtain JWKS public keys<br/>(fetch or cache) and select by kid"]
    KEY --> SIG{"Signature valid?"}
    SIG -- "No" --> F2["DENY<br/>Token forged or modified"]
    SIG -- "Yes" --> AUD{"aud acceptable<br/>(sts.amazonaws.com)?"}
    AUD -- "No" --> F3["DENY<br/>Wrong audience"]
    AUD -- "Yes" --> EXP{"Token not expired<br/>and otherwise valid?"}
    EXP -- "No" --> F4["DENY<br/>Expired token"]
    EXP -- "Yes" --> TRUST{"Role TRUST policy allows<br/>this federated principal,<br/>action and conditions (aud, sub)?"}
    TRUST -- "No" --> F5["DENY<br/>Not authorized to assume role"]
    TRUST -- "Yes" --> OK["ISSUE temporary credentials<br/>AccessKeyId, SecretAccessKey,<br/>SessionToken, Expiration"]
```

> **A valid signature alone is NOT sufficient** to assume an IAM role. The trust policy must also allow it.

---

## 12. Phase 4 — Trust policy evaluation

After the token is authenticated, AWS asks: *"Is **this** identity allowed to assume **this** role?"*

### 12.1 Example trust policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/oidc.eks.us-east-1.amazonaws.com/id/EXAMPLE"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.us-east-1.amazonaws.com/id/EXAMPLE:aud": "sts.amazonaws.com",
          "oidc.eks.us-east-1.amazonaws.com/id/EXAMPLE:sub": "system:serviceaccount:production:s3-reader"
        }
      }
    }
  ]
}
```

### 12.2 Reading the policy

| Part | Meaning |
|---|---|
| **A. `Principal.Federated`** | Identifies the trusted **IAM OIDC provider**; must correspond to the token's issuer |
| **B. `Action`** | `sts:AssumeRoleWithWebIdentity` permits the federated identity to assume the role via the web identity operation (subject to conditions) |
| **C. `Condition` → `aud`** | Token audience must equal `sts.amazonaws.com` |
| **C. `Condition` → `sub`** | Token subject must equal `system:serviceaccount:production:s3-reader` |

In plain English the policy says:
1. Trust tokens from **this specific OIDC provider**.
2. Accept tokens intended for **`sts.amazonaws.com`**.
3. Allow **only** the `production/s3-reader` ServiceAccount to assume this role.

> This is **authorization to assume the role** — *not* authorization to access S3.

### 12.3 Matching examples

| Token `sub` | Trust policy result |
|---|---|
| `system:serviceaccount:production:s3-reader` | ✅ **Matches** |
| `system:serviceaccount:production:admin` | ❌ Does not match (different ServiceAccount name) |
| `system:serviceaccount:development:s3-reader` | ❌ Does not match (different namespace) |

---

## 13. Phase 5 — Temporary credentials issued

If the token is valid **and** the trust policy allows it, STS returns:

| Field | Purpose |
|---|---|
| `AccessKeyId` | Temporary access key ID |
| `SecretAccessKey` | Temporary secret key |
| `SessionToken` | Session token that must accompany the keys |
| `Expiration` | When the credentials expire |

The AWS SDK:
- Uses them to **sign** all subsequent AWS API requests.
- Handles **credential refresh** when necessary.

---

## 14. Phase 6 — IAM authorizes the S3 request

Only now does **authorization to access S3** happen.

### 14.1 Example permissions policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::production-data"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::production-data/*"
    }
  ]
}
```

This permits **listing the bucket** and **reading its objects**, assuming no other applicable policy denies the operations.

### 14.2 Request evaluation

```mermaid
flowchart LR
    REQ["Pod calls S3<br/>GetObject / ListBucket<br/>signed with temp credentials"] --> IAM{"IAM evaluates<br/>role permissions policy<br/>+ other applicable policies"}
    IAM -- "Allowed and no explicit deny" --> OK["S3 returns data"]
    IAM -- "Not allowed or explicitly denied" --> DENY["AccessDenied"]
```

*Other applicable policies* mentioned in the source image include **SCPs** and **resource policies**.

---

## 15. Trust policy vs permissions policy

They answer **two different questions**:

| Policy | Question answered | Checked when |
|---|---|---|
| **IAM role trust policy** | **Who** is allowed to assume this IAM role? | At `AssumeRoleWithWebIdentity` (STS) |
| **IAM role permissions policy** | **What** AWS actions can this role perform? | At every AWS API call (e.g. S3) |

### Failure scenarios

| Scenario | Result |
|---|---|
| Wrong `sub` claim, but role *has* S3 permissions | ❌ **Cannot assume the role** (trust policy fails) |
| Correct `sub`, but permissions policy lacks `s3:GetObject` | ✅ Can assume the role, ❌ **cannot read S3 objects** |
| Correct `sub` **and** permissions allow `s3:GetObject` | ✅ Can assume the role and ✅ read objects |

```mermaid
flowchart TD
    A["Pod tries to read S3"] --> B{"Trust policy<br/>allows this ServiceAccount?"}
    B -- "No" --> X["Cannot assume role<br/>(no credentials issued)"]
    B -- "Yes" --> C["Gets temporary credentials"]
    C --> D{"Permissions policy<br/>allows s3:GetObject?"}
    D -- "No" --> Y["S3 AccessDenied"]
    D -- "Yes" --> Z["S3 object returned"]
```

---

## 16. Complete end-to-end sequence diagram

```mermaid
sequenceDiagram
    autonumber
    participant POD as Pod (AWS SDK)
    participant K8S as Kubernetes API Server
    participant STS as AWS STS
    participant OIDC as IAM OIDC Provider and JWKS
    participant ROLE as IAM Role (EKS-S3-ReadOnly)
    participant S3 as Amazon S3

    rect rgb(230, 240, 255)
    Note over POD,K8S: Phase 1 - Token issuance (at pod start, no AWS call)
    POD->>K8S: (via kubelet) TokenRequest API
    K8S-->>POD: Signed OIDC JWT mounted as projected volume
    end

    rect rgb(255, 245, 225)
    Note over POD,STS: Phase 2 - Credential request
    POD->>STS: AssumeRoleWithWebIdentity (Role ARN + JWT)
    end

    rect rgb(235, 255, 235)
    Note over STS,ROLE: Phase 3 and 4 - Validation and trust check
    STS->>OIDC: Match iss to registered provider
    STS->>OIDC: Get JWKS public key (by kid)
    OIDC-->>STS: Public key
    STS->>STS: Verify signature, aud, exp
    STS->>ROLE: Evaluate trust policy (Federated, aud, sub)
    ROLE-->>STS: Trust policy allows
    end

    STS-->>POD: Temporary credentials (AccessKeyId, SecretAccessKey, SessionToken, Expiration)

    rect rgb(255, 235, 235)
    Note over POD,S3: Phase 6 - Resource access and authorization
    POD->>S3: S3 API call (e.g. ListBucket / GetObject) signed with temp credentials
    S3->>ROLE: IAM evaluates permissions policy (plus SCPs, resource policies)
    ROLE-->>S3: Allow / Deny
    S3-->>POD: Data or AccessDenied
    end
```

---

## 17. Who does what? (responsibility matrix)

| Stage | Component | Responsibility |
|---|---|---|
| 1 | **Kubernetes API server** | Issues a signed service account token containing `iss`, `aud`, `sub` |
| 2 | **AWS SDK** | Sends the token and IAM role ARN to AWS STS |
| 3 | **AWS STS** | Verifies the token and checks the IAM role trust policy |
| 4 | **AWS IAM** | Evaluates permissions when the workload accesses AWS services |

### Security mechanism summary: JWKS vs trust policy

| Security mechanism | What it verifies |
|---|---|
| OIDC issuer (`iss`) | **Which identity provider** issued the token |
| JWKS public key | Whether the JWT **signature is authentic** |
| JWT expiration (`exp`) | Whether the token is **still valid** |
| Audience (`aud`) | Whether the token is **intended for AWS STS** |
| Subject (`sub`) | **Which Kubernetes ServiceAccount** the token identifies |
| IAM trust policy | Whether that identity **can assume the IAM role** |
| IAM permissions policy | **What AWS operations** the assumed role can perform |

> **The key distinction:** Kubernetes proves *which ServiceAccount the pod is using*. AWS decides *whether that identity can assume a particular IAM role*. The role's permissions then determine *which AWS resources the pod can access*.

---

## 18. Hands-on verification commands

### 18.1 Check the EKS OIDC issuer

```bash
aws eks describe-cluster \
  --name production-eks \
  --region us-east-1 \
  --query "cluster.identity.oidc.issuer" \
  --output text
```

### 18.2 Check the IAM role trust policy

```bash
aws iam get-role \
  --role-name EKS-S3-ReadOnly \
  --query "Role.AssumeRolePolicyDocument"
```

### 18.3 Check the ServiceAccount annotation

```bash
kubectl get serviceaccount s3-reader \
  -n production \
  -o yaml
```

### 18.4 Check the injected environment variables in the pod

```bash
kubectl exec -n production s3-reader-pod -- printenv AWS_ROLE_ARN AWS_WEB_IDENTITY_TOKEN_FILE
```

### 18.5 Decode the JWT payload inside the pod (requires Python in the container)

```bash
kubectl exec -n production s3-reader-pod -- python3 -c '
import os, json, base64
p = os.environ["AWS_WEB_IDENTITY_TOKEN_FILE"]
token = open(p).read().strip()
payload = token.split(".")[1]
payload += "=" * (-len(payload) % 4)
print(json.dumps(json.loads(base64.urlsafe_b64decode(payload)), indent=2))
'
```

> ⚠️ **Decoding a JWT does not verify its signature.** This command is only for *inspecting* claims. It prints the payload only and does not expose the full token.

### 18.6 Confirm the assumed identity inside the pod

```bash
kubectl exec -n production s3-reader-pod -- \
  aws sts get-caller-identity
```

Requires the AWS CLI in the container and working credentials. A successful response should identify the **assumed IAM role**.

---

## 19. Security considerations

| Point | Explanation |
|---|---|
| **No long-lived keys** | Credentials are temporary; nothing permanent is stored in the pod |
| **Tamper-proof identity** | JWT is signed; changing `sub` invalidates the signature |
| **Least privilege via `sub`** | Trust policy pins the role to one namespace/ServiceAccount pair |
| **Two-layer control** | Trust policy (who) + permissions policy (what) are independent |
| **Not a hard isolation boundary** | **IRSA is not a hard isolation boundary between containers sharing the same node.** Protecting node credentials and Kubernetes access remains important |
| **Don't leak tokens** | When inspecting, decode only the payload; avoid printing the whole token |

---

## 20. Troubleshooting cheat sheet (supplementary)

> ℹ️ Verify exact error text against current AWS documentation.*

| Symptom | Likely failing stage | What to check |
|---|---|---|
| Error saying no OpenID Connect provider found | Phase 3, step 1 (`iss`) | IAM OIDC provider registered for the cluster issuer URL? |
| `AssumeRoleWithWebIdentity` not authorized / AccessDenied from STS | Phase 4 (trust policy) | `Principal.Federated` ARN, `aud`, and `sub` (namespace + ServiceAccount name) match exactly? |
| Invalid identity token / expired token | Phase 3 (signature / `exp`) | Token file present and refreshed? Clock skew? |
| Pod has no `AWS_ROLE_ARN` / token file | Phase 1 (webhook) | ServiceAccount annotated **before** the pod was created? Pod uses the right `serviceAccountName`? |
| Can assume role but S3 returns AccessDenied | Phase 6 (permissions) | Role permissions policy, bucket policy, SCPs, explicit denies |
| SDK uses the node role instead of the IRSA role | Credential chain | Confirm env vars exist; run `aws sts get-caller-identity` in the pod |

---

## 21. Revision flashcards

<details>
<summary><b>Q1. What does OIDC do in IRSA?</b></summary>

Establishes the **identity** of the Kubernetes workload (the ServiceAccount). It does **not** grant AWS permissions.
</details>

<details>
<summary><b>Q2. What does AWS STS do?</b></summary>

Exchanges the Kubernetes-issued identity token for **temporary AWS credentials** using `AssumeRoleWithWebIdentity`, after validating the token and trust policy.
</details>

<details>
<summary><b>Q3. What does IAM do?</b></summary>

Determines **which AWS resources** the role/workload can access (permissions policy evaluation).
</details>

<details>
<summary><b>Q4. When and how does the pod get its token?</b></summary>

At pod start: the webhook mutates the spec, the kubelet calls the **TokenRequest API**, the API server returns a signed JWT, and the kubelet mounts it as a projected volume. The pod does **not** call AWS for it. The kubelet refreshes it before expiry.
</details>

<details>
<summary><b>Q5. Which environment variables does the webhook inject?</b></summary>

`AWS_ROLE_ARN` and `AWS_WEB_IDENTITY_TOKEN_FILE` (plus the projected token volume).
</details>

<details>
<summary><b>Q6. Does the token contain the IAM role ARN?</b></summary>

No. The role ARN is supplied separately via `AWS_ROLE_ARN`. The token contains `iss`, `aud`, `sub`, `exp`, `iat`, and `kubernetes.io` details.
</details>

<details>
<summary><b>Q7. What are <code>aud</code> and <code>sub</code>?</b></summary>

`aud` = intended recipient (`sts.amazonaws.com`). `sub` = Kubernetes ServiceAccount identity (`system:serviceaccount:<namespace>:<name>`).
</details>

<details>
<summary><b>Q8. What is JWKS and why is it needed?</b></summary>

A set of the issuer's **public** keys. STS uses the key matching the JWT's `kid` to verify the signature, proving the token is authentic and unmodified.
</details>

<details>
<summary><b>Q9. Why can't a pod change its <code>sub</code> to impersonate another ServiceAccount?</b></summary>

The signature covers header + payload. Any change breaks verification against the public key.
</details>

<details>
<summary><b>Q10. Is a valid signature enough to assume the role?</b></summary>

No. The **IAM trust policy** must also allow the federated principal, action, and conditions (`aud`, `sub`).
</details>

<details>
<summary><b>Q11. Trust policy vs permissions policy?</b></summary>

Trust = **who can assume** the role. Permissions = **what the role can do** once assumed.
</details>

<details>
<summary><b>Q12. What does STS return on success?</b></summary>

`AccessKeyId`, `SecretAccessKey`, `SessionToken`, and `Expiration`.
</details>

<details>
<summary><b>Q13. Is IRSA a hard isolation boundary between containers on the same node?</b></summary>

No. Node credentials and Kubernetes access must still be protected.
</details>

---

## 22. Key takeaways

- 🔐 **OIDC (authentication):** establishes the identity of the Kubernetes workload (the ServiceAccount).
- 🔁 **STS + federation:** exchanges the OIDC token for temporary credentials via `AssumeRoleWithWebIdentity`.
- ✅ **IAM (authorization):** the role's permissions policy determines what AWS actions (e.g. S3 access) are allowed.
- 🎯 **`aud`:** the intended recipient of the token (usually `sts.amazonaws.com`).
- 👤 **`sub`:** the Kubernetes ServiceAccount (`system:serviceaccount:<namespace>:<name>`).
- 🤝 **Federation:** trust between Kubernetes (issuer) and AWS IAM to use an external identity (OIDC) for AWS access.
- 🔑 **JWKS** proves *the token is authentic*; the **trust policy** decides *whether that identity can assume the role*; the **permissions policy** decides *what the role can do*.

### One-line memory hook

> **K8s proves WHO → STS checks MAY-ASSUME → IAM decides WHAT.**

---

*Source: "IRSA OIDC" study document (including its embedded end-to-end workflow diagram). All identifiers are illustrative examples.*
