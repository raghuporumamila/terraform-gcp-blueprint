To implement a production-grade CI/CD pipeline for Terraform on GCP using **GitHub Actions**, you need to shift from using long-lived "Service Account Keys" to a more secure method called **Workload Identity Federation (WIF)**.

WIF allows GitHub to "impersonate" a GCP service account for a short time using a trust relationship, rather than storing a permanent secret key in GitHub.

### 1. The Secure Architecture

In this setup, GitHub Actions generates a temporary token (OIDC) which it presents to GCP. GCP verifies that the request is coming from your specific GitHub repository and branch, then grants a temporary access token.

---

### 2. The GitHub Actions Workflow

Create a file at `.github/workflows/terraform.yml`. This workflow will run `terraform plan` on Pull Requests and `terraform apply` when you merge to the `main` branch.

```yaml
name: 'Terraform CI/CD'

on:
  push:
    branches: [ "main" ]
  pull_request:

permissions:
  contents: read
  id-token: write # Required for Workload Identity Federation

jobs:
  terraform:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      # 1. Authenticate to GCP using WIF
      - id: 'auth'
        name: 'Authenticate to Google Cloud'
        uses: 'google-github-actions/auth@v2'
        with:
          workload_identity_provider: 'projects/123456789/locations/global/workloadIdentityPools/my-pool/providers/my-provider'
          service_account: 'terraform-sa@your-project-id.iam.gserviceaccount.com'

      # 2. Setup Terraform CLI
      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3

      # 3. Initialize (downloads providers and connects to GCS backend)
      - name: Terraform Init
        run: terraform init

      # 4. Plan (Runs on every PR)
      - name: Terraform Plan
        run: terraform plan -input=false

      # 5. Apply (Only runs on push to main)
      - name: Terraform Apply
        if: github.ref == 'refs/heads/main' && github.event_name == 'push'
        run: terraform apply -auto-approve -input=false

```

---

### 3. Best Practices for GitHub + Terraform

* **State Locking:** Ensure your `backend.tf` is configured to use a GCS bucket. GCP will handle the state locking automatically so that two GitHub runs don't conflict.
* **PR Comments:** You can use actions like `hashicorp/setup-terraform`'s built-in features to post the output of your `terraform plan` as a comment directly on the Pull Request. This allows for easy peer review.
* **Environment Protection:** In GitHub Settings, create a "Production" environment and require an **Approval** before the `terraform apply` job can run. This adds a "human-in-the-loop" safety check.

### 4. Comparison: GitHub Actions vs. Cloud Build

| Feature | GitHub Actions | Cloud Build |
| --- | --- | --- |
| **Location** | Lives where your code is. | Lives inside GCP. |
| **Auth** | Requires Workload Identity (WIF). | Native access to GCP service accounts. |
| **Marketplace** | Massive library of community actions. | Specialized for GCP-native workflows. |
| **Cost** | Free tier available for public/private. | Pay-per-minute (with a daily free tier). |

---

[Terraform with GitHub Actions and GCP Workload Identity Federation](https://www.youtube.com/watch?v=DMwl9WcSAL8)

This video is helpful because it specifically walks through the complex setup of Workload Identity Federation, which is the "missing link" needed to make GitHub Actions and GCP talk to each other securely without using static keys.
