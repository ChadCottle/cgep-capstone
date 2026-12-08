# CGEP Capstone Build Roadmap

This roadmap merges **`07_01_capstone_brief.md`**, **`07_02_capstone_companion.md`**, and **`GAPS.md`** into one big-picture blueprint so you can see where you are, what each layer does, and how everything connects at the finish line.

---

## The Big Picture: How Your 4 Layers Connect

Think of your capstone as an automated assembly line where every piece feeds the next:

```text
[ Developer Opens PR ]
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│ LAYER 3: GitHub Actions Pipeline (.github/workflows/)       │
│  1. Terraform Plan  ──►  2. Conftest Policy Check           │
└───────────────────────────────┬─────────────────────────────┘
                                │
                 ┌──────────────┴──────────────┐
                 ▼ (Fails Gate)                ▼ (Passes Gate & Merges)
         [ Red PR Blocked ]           ┌────────────────────────┐
          (Graded Evidence)           │ 3. Terraform Apply     │
                                      │    (Layer 1 Infra)     │
                                      └───────────┬────────────┘
                                                  │
                                                  ▼
                                      ┌────────────────────────┐
                                      │ 4. Cosign Keyless Sign │
                                      │    (GitHub OIDC)       │
                                      └───────────┬────────────┘
                                                  │
                                                  ▼
                                      ┌────────────────────────┐
                                      │ 5. Upload to S3 Vault  │
                                      │    (Object Lock ON)    │
                                      └───────────┬────────────┘
                                                  │
                                                  ▼
                                      ┌────────────────────────┐
                                      │ LAYER 4: OSCAL JSON    │
                                      │ Links real AWS ARNs &  │
                                      │ S3 Evidence Bundle URI │
                                      └────────────────────────┘
```

---

## Your Build Roadmap (Mapped to Your Guidance Docs)

### Phase 0 & 1: Foundation & Design *(COMPLETE)*
*Sources: `07_01_capstone_brief.md` ("Step zero" & "Week 1") · `07_02_capstone_companion.md` ("Decision 1" & "A worked repo layout")*

* **Fork & Verify:** Fork `cgep-app-starter`, run `make deploy` & `make test` to verify the baseline Patient Intake API.
* **Primary Framework:** Declare **SOC 2 Type II** as your primary framework.
* **Scaffold Repo:** Create the directory layout (`terraform/`, `policies/`, `scripts/`, `.github/workflows/`, `oscal/`) and commit initial `WRITEUP.md`.

---

### Phase 2: Close the Gaps (Layer 1 Terraform + Layer 2 OPA Policies) *(IN PROGRESS)*
*Sources: `GAPS.md` ("The Gaps") · `07_01_capstone_brief.md` ("Layer 1" & "Layer 2")*

You must write **at least 5 Rego policies** catching real gaps from `GAPS.md` (with `_test.rego` unit tests and `SOC 2` control IDs in the deny message).

| Status | Gap ID | Target Resource | What We Fix (Layer 1) & Block (Layer 2) | SOC 2 Control |
| :--- | :--- | :--- | :--- | :--- |
| **[x] Done** | **GAP-01** | `aws_s3_bucket.uploads` | Enforce SSE-KMS with your Customer Managed Key (`kms.tf` + `hardening.tf`) | **CC6.1** |
| **Next** | **GAP-02** | `aws_dynamodb_table.intake` | Encrypt DynamoDB table using your Customer Managed Key | **CC6.1** |
| **Up Next** | **GAP-03** | `aws_s3_bucket.uploads` | Add S3 bucket policy denying non-TLS (`aws:SecureTransport == false`) | **CC6.7** |
| **Up Next** | **GAP-04** | `aws_s3_bucket.uploads` | Enable S3 bucket versioning so PHI overwrites are recoverable | **A1.2** |
| **Up Next** | **GAP-07** | `aws_iam_role_policy.lambda_inline` | Replace wildcard `dynamodb:*` & `s3:*` with least-privilege actions | **CC6.3** |
| *(Optional)* | **GAP-05** | `aws_lambda_function.intake` | Move Lambda inside the starter's existing VPC | **CC6.6** |
| *(Optional)* | **GAP-06** | `aws_lambda_function.intake` | Add reserved concurrency, DLQ, and X-Ray tracing | **CC7.2** |
| *(Optional)* | **GAP-08** | `aws_apigatewayv2_stage.default` | Add API Gateway access logging, throttling, and WAF | **CC7.2** |

---

### Phase 3: Governance Infrastructure (Remaining Layer 1)
*Sources: `07_01_capstone_brief.md` ("Layer 1: Terraform baseline") · `07_02_capstone_companion.md` ("Layer 1" & "A worked repo layout")*

* **`terraform/evidence-vault.tf`:** Create an S3 bucket with **Object Lock** (`GOVERNANCE` or `COMPLIANCE` mode), versioning, and CMK encryption to store your signed CI/CD evidence bundles.
* **`terraform/cloudtrail.tf`:** Create a multi-region CloudTrail with log-file validation writing management events to a dedicated logging bucket.
* **`terraform/oidc-trust.tf`:** Configure GitHub OIDC IAM trust so GitHub Actions can deploy to AWS without long-lived static access keys.

---

### Phase 4: Automated Pipeline & PR Proof (Layer 3)
*Sources: `07_01_capstone_brief.md` ("Layer 3: GitHub Actions pipeline") · `07_02_capstone_companion.md` ("Layer 3" & "How the grader verifies")*

* **`.github/workflows/grc-gate.yml`:** Wire the 5 sequential steps:
  1. **Plan** Terraform
  2. **Policy Check** with Conftest
  3. **Apply** (on merge to `main`)
  4. **Sign** evidence bundle with Cosign (keyless OIDC)
  5. **Upload** signed `.tar.gz` bundle to S3 Object Lock vault
* **Produce 2 Graded Pull Requests:**
  1. **One Red PR:** Intentionally introduce a gap violation and watch Conftest block the merge.
  2. **One Green PR:** Pass the policy check, merge to `main`, and verify the pipeline automatically signs and uploads the evidence bundle.

---

### Phase 5: OSCAL & Final Verification (Layer 4)
*Sources: `07_01_capstone_brief.md` ("Layer 4: OSCAL component" & "Submission checklist") · `07_02_capstone_companion.md` ("Layer 4" & "The finish line")*

* **`oscal/components/<your-component>.json` & `oscal/profiles/`:** Map your SOC 2 controls to your actual Terraform resources/ARNs and link directly to the real signed `.tar.gz` bundle in your S3 vault. Validate with `trestle`.
* **Final `WRITEUP.md` & `README.md`:** Document your architectural trade-offs (Object Lock mode, single vs. multi-account, gaps addressed vs. deferred) and include grader verification steps.
* **Run `scripts/verify-evidence.sh`:** Confirm Cosign signature, SHA-256 hash, and S3 Object Lock retention all return **`CHAIN INTACT`**.
