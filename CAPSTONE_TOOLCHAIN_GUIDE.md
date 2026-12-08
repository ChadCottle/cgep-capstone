# CGEP Capstone Toolchain & Architecture Guide

Every tool in this capstone handles one specific handoff in an automated **"compliance-as-code" assembly line**—from provisioning cloud infrastructure to proving to an auditor that it hasn't been tampered with.

---

## How They Work Together in 10 Seconds

```text
1. Terraform       ──► Previews infrastructure changes (tfplan.json)
2. Conftest + Rego ──► Evaluates plan via OPA and approves or blocks the PR
3. GitHub Actions  ──► Authenticates via OIDC, applies Terraform, packages .tar.gz bundle
4. Cosign/Sigstore ──► Cryptographically signs bundle and logs proof publicly
5. S3 Object Lock  ──► Stores the signed bundle in immutable (WORM) storage
6. OSCAL + Trestle ──► Maps SOC 2 controls to real AWS ARNs & S3 evidence links
```

---

## Layer 1: Infrastructure as Code (The Workload & Vault)

* **Terraform:** Builds and modifies your AWS infrastructure using declarative `.tf` files. In this project, it deploys the starter telehealth app *and* wraps your security hardening (KMS keys, CloudTrail, S3 Object Lock) around it.
* **AWS S3 Object Lock:** Turns a standard S3 bucket into a Write-Once-Read-Many (WORM) evidence vault. Once your pipeline uploads an audit bundle, Object Lock prevents anyone from modifying or deleting it until the retention period expires.

---

## Layer 2: Policy as Code (The Automated Gatekeeper)

* **OPA (Open Policy Agent):** The open-source policy engine that evaluates structured data (like a JSON Terraform plan) and decides whether it passes or violates your rules.
* **Rego:** The specialized query language used to write rules for OPA. Your `policies/*.rego` files inspect Terraform's planned changes and trigger a `deny` message if a SOC 2 control (like KMS encryption) is missing.
* **Conftest:** A command-line tool built on top of OPA that makes testing configuration files easy. In your pipeline, Conftest feeds your `tfplan.json` into your Rego policies and **fails closed** (returns a non-zero exit code to block the pull request) if any rule is violated.
* **Where Trivy Fits In:** In real-world DevSecOps, **Trivy** is an all-in-one security scanner used to find container vulnerabilities, secrets, and out-of-the-box IaC misconfigurations (and it actually uses OPA/Rego under the hood for custom checks). While some teams run Trivy alongside Conftest for generic CIS benchmark scans, **Conftest + custom Rego** is the primary gatekeeper graded in this capstone because it tests your specific SOC 2 control mappings.

---

## Layer 3: CI/CD & Chain of Custody (The Automation & Proof)

* **GitHub Actions:** Your CI/CD automation runner (`.github/workflows/grc-gate.yml`). It orchestrates the five sequential steps (`Plan -> Policy Check -> Apply -> Sign -> Upload`) every time a pull request is opened or merged.
* **GitHub OIDC (OpenID Connect):** A passwordless authentication bridge. Instead of storing risky, long-lived AWS secret keys in GitHub, OIDC lets GitHub Actions request temporary, short-lived AWS credentials (and signing identities) per workflow run.
* **Cosign & Sigstore:** Cryptographic signing tools that prove your evidence bundle is authentic. **Cosign** uses your GitHub OIDC identity to sign your `.tar.gz` evidence archive without managing private keys, and **Sigstore** records that signature in a public, tamper-evident transparency log so auditors can verify *who* generated the evidence and *when*.

---

## Layer 4: Machine-Readable GRC (The Auditor's Map)

* **OSCAL (Open Security Controls Assessment Language):** A NIST-developed standard that replaces static Word/Excel compliance spreadsheets with structured JSON. Your `component-definition.json` links your **SOC 2 Trust Services Criteria** directly to your real AWS resource ARNs and the signed evidence bundles sitting in your S3 vault.
* **Compliance Trestle (`trestle`):** An open-source CLI tool maintained by IBM/Red Hat for managing and validating OSCAL files. You run `trestle` to verify that your OSCAL JSON has valid syntax, real UUIDs, and zero broken schema references before submitting.

---

## Quick Reference Summary

| Layer | Tool(s) | Primary Role in Capstone |
| :--- | :--- | :--- |
| **Layer 1** | Terraform, AWS S3 Object Lock | Provisions starter workload, CMK, CloudTrail, hardening, and immutable vault |
| **Layer 2** | OPA, Rego, Conftest *(+ Trivy context)* | Evaluates `tfplan.json` against SOC 2 rules and fails closed on violations |
| **Layer 3** | GitHub Actions, OIDC, Cosign, Sigstore | Runs CI/CD pipeline, signs `.tar.gz` bundles keyless, and uploads to S3 |
| **Layer 4** | OSCAL, Compliance Trestle | Links SOC 2 controls to real AWS ARNs and signed evidence URIs |
