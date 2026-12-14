# Terraform

Infrastructure for the Case Services & Finance dashboards. Layout mirrors
`ustc-payment-portal` so that anyone who works on the backend can read it.

```text
terraform/
  bootstrap/            # State bucket. Run once per account, by a human.
  modules/iam/          # GitHub Actions OIDC roles.
  environments/dev/     # One root per account.
  environments/stg/
  environments/prod/
```

## Accounts

| Environment | Account | State bucket | Domain |
| --- | --- | --- | --- |
| dev | 723609007960 | `ustc-payment-portal-dashboard-terraform-state-dev` | `dev-dashboard.payments.ustaxcourt.gov` |
| stg | 747103385969 | `ustc-payment-portal-dashboard-terraform-state-stg` | `stg-dashboard.payments.ustaxcourt.gov` |
| prod | 802939326821 | `ustc-payment-portal-dashboard-terraform-state-prod` | `dashboard.payments.ustaxcourt.gov` |

Every root pins `allowed_account_ids` on its AWS provider, so a plan or apply
against the wrong account errors out before the provider makes a single API
call.

## First-time setup, per account

Bootstrap creates the state bucket that every other root depends on, so it runs
with local state and must be applied by a human with SSO credentials — CI cannot
do it, because the role CI would assume does not exist yet.

Export `AWS_PROFILE` for the whole session rather than prefixing individual
commands — `terraform init` needs credentials too, because it reaches the S3
backend.

```bash
export AWS_PROFILE=ent-apps-payment-portal-workloads-dev
aws sso login                       # opens a browser
aws sts get-caller-identity         # expect Account 723609007960

cd terraform/bootstrap
terraform init
terraform apply -var-file=dev.tfvars
```

Repeat with `stg.tfvars` / `prod.tfvars` against the matching profile. Do not
commit the local `terraform.tfstate` bootstrap produces; the bucket it creates is
the only durable artifact, and re-running is idempotent.

Then apply the environment root to create the CI roles:

```bash
cd ../environments/dev
terraform init -backend-config=backend.hcl
terraform plan                      # review before applying
terraform apply
```

If `init` fails with "No valid credential sources found", `AWS_PROFILE` is not
set in the shell — the S3 backend needs it at init time, not just at apply time.
Re-run with `-reconfigure` after fixing it.

Take `read_only_role_arn` and `deploy_role_arn` from the outputs and set them as
GitHub repository secrets:

| Secret | Value |
| --- | --- |
| `DEV_AWS_READ_ONLY_ROLE_ARN` | dev `read_only_role_arn` |
| `STG_AWS_READ_ONLY_ROLE_ARN` | stg `read_only_role_arn` |
| `PROD_AWS_READ_ONLY_ROLE_ARN` | prod `read_only_role_arn` |

Until those secrets exist, `terraform-plan.yml` runs format and validate and
skips the plan step with a notice rather than failing.

## Day-to-day

```bash
export AWS_PROFILE=ent-apps-payment-portal-workloads-dev
terraform fmt -recursive          # CI enforces this
cd environments/dev
terraform init -backend-config=backend.hcl
terraform plan
```

## Hosting

Amplify hosts the dashboard. `modules/amplify` creates the app, its service role,
the production branch, and the domain association; `aws_amplify_domain_association`
requests the ACM certificate and writes both the validation record and the ALIAS
into that environment's hosted zone. That only works because each account owns the
zone for its own hostname, reached by NS delegation from `payments.ustaxcourt.gov`
in the prod account.

Connecting the repo is a manual step, once per account: Amplify holds the GitHub
credential, not Terraform. Create the app in the Amplify console with the repository
attached, then `terraform import module.amplify.aws_amplify_app.this <app-id>`. An
app created without a repository is a manual-deploy app and can never be connected
to Git afterwards.

Treat `aws_amplify_app` as unreplaceable. Terraform cannot recreate the repo
connection, so any plan showing `must be replaced` on it needs investigating rather
than applying — `enable_performance_mode` is one attribute known to force it.

## State

| Environment | Bootstrap | CI roles | Zone + delegation | Amplify + domain |
| --- | --- | --- | --- | --- |
| dev | done | done | done | done |
| stg | done | done | done | done |
| prod | done | done | done | done |

All three environments are fully applied, confirmed 2026-08-03 by
`terraform state list` in each account plus `dig` against each hostname. Every
hostname delegates to its own account's zone and resolves.

Re-confirmed 2026-11-09 on AWS provider 6.72.0 and Terraform 1.17.0: `terraform plan`
reports "No changes" for `bootstrap` and the environment root in all three accounts.
On 2026-10-22, stg and prod reached that state only after applying the PAY-331 (SSM policy,
`NEXTAUTH_URL`) and PAY-385 (SSR compute role and its API invoke policy) changes
that had been merged to `main` but never applied there.

The root modules and CI pin Terraform to exactly `1.17.2`, and the AWS provider to
exactly `6.74.0`, while HashiCorp investigates a CI security incident (HCSEC-2026-64).
See `docs/dependency-caveats.md`. The shared modules keep `~> 1.17.0`.

The 1.17 minimum is for security, not features: 1.17.0 is built with
Go 1.26.10, which stops trusting certificates from a set of compromised eMudhra
intermediate CAs ([CVE-2026-111943](https://github.com/hashicorp/terraform/releases/tag/v1.17.0)).
That covers every TLS connection the CLI makes, including the provider registry
and the S3 backend. Don't relax `required_version` below 1.17.0.

"Done" above covers the infrastructure only. As of 2026-10-14, stg and prod have
never completed an Amplify build: every `main` job in both apps has failed. The
`/amplify/shared/<app-id>/` SSM parameters that `amplify.yml` reads (the Entra ID,
secret and issuer, and `NEXTAUTH_SECRET`) do not exist in stg, and stg/prod have
no Entra app registration yet. `PAYMENT_PORTAL_API_URL` is set on the stg app
only. Bringing stg and prod up needs its own ticket.

The NS records producing that delegation live in `ustc-payment-portal`, not
here, so this repo's state cannot show them — check with
`dig +short NS <hostname>` rather than by reading a plan.

Don't trust this table; re-derive it. `terraform state list` prints exactly what
an environment manages, and it is cheap and read-only. This table was wrong for
some time before anyone checked.

Creating the Amplify app in the console and importing it, as in the setup above,
is a first-time step and has been done for all three accounts. It only matters
again if an app is ever destroyed.

Preview branches are dev-only. Staging and production pass no
`preview_branch_patterns`, so they build their production branch alone.

The deployer role is still scoped to state access plus reads. Its write permissions
are written alongside the resources they grant access to, not guessed at in advance,
so applies are run by a human until that is settled.
