c# Part 3 — Infrastructure as Code with Terraform (AWS, `plan` only)

Step-by-step log of describing the project's AWS infrastructure in Terraform. Everything here is run with `terraform plan` only — **nothing is applied**, so nothing is created in AWS and nothing costs money.

**DevOps roadmap**

| # | Stage | Status |
|---|---|---|
| 1–3b | Docker, docker-compose, PostgreSQL | ✅ Done ([01-docker.md](01-docker.md)) |
| 4 | GitHub Actions CI | ✅ Done ([02-ci.md](02-ci.md)) |
| 5 | Kubernetes on minikube | ⏳ Planned |
| 9 | **Terraform for AWS, `plan` only** | 🔨 In progress (this doc) |

All Terraform code lives in [`terraform/`](../terraform/).

---

## Goal

Describe the AWS infrastructure the app would need (starting with an S3 bucket for property photos) as code, so it can be reviewed, versioned in Git, and recreated identically — without clicking around the AWS console.

## Key concepts

| Term | Simple meaning |
|---|---|
| **Infrastructure as Code (IaC)** | Writing your servers, buckets and networks in files instead of clicking in a console. The files are the source of truth, reviewed and versioned like app code. |
| **Declarative** | You describe the *end result* ("one bucket named X"), not the steps. Terraform works out how to get there. |
| **Provider** | A plugin that teaches Terraform how to talk to one platform (AWS, Azure, GitHub…). Downloaded by `terraform init`. |
| **Resource** | One thing Terraform manages, e.g. `aws_s3_bucket`. |
| **State** (`terraform.tfstate`) | Terraform's memory of what it has created. `plan` compares *config* vs *state* vs *real AWS*. Can contain secrets → never committed. |
| **Plan** | A dry run: "here's what I *would* create / change / destroy". Changes nothing. |
| **Apply** | Actually makes the changes. **Not used in this project yet.** |
| **Lock file** (`.terraform.lock.hcl`) | Records the exact provider version chosen, so every `init` gets the same one. Like `package-lock.json`. Committed. |
| **Working directory / root module** | The folder you run Terraform from. Terraform reads *every* `.tf` file in that folder (and only that folder). |

---

## Step 0 — Laptop and AWS setup

**Tools** (Windows 11, Git Bash):

```bash
terraform -version            # Terraform v1.14.3
aws --version                 # aws-cli/2.42.5
git --version
```

**AWS account:**
- Created an IAM user (`terraform-user`) with access keys. Never use the root account for daily work: root can do everything, including closing the account, and can't be restricted.
- `aws configure` → saved the access key, secret key and default region (`ap-south-1`, Mumbai) in `~/.aws/`.
- Set a billing alarm (₹500) as a safety net.

**Verify who the CLI is logged in as:**

```bash
aws sts get-caller-identity
```

```json
{
    "UserId": "<USER_ID>",
    "Account": "<ACCOUNT_ID>",
    "Arn": "arn:aws:iam::<ACCOUNT_ID>:user/terraform-user"
}
```

The ARN must end in `user/<name>`. If it ends in `:root`, you're using root credentials — stop and switch.

> **Never paste your real account ID, ARNs, access keys, `plan` output with IDs, or state files into this public repo.** Replace them with `<ACCOUNT_ID>` etc.

**`.gitignore` additions** (made before writing any Terraform):

```gitignore
.terraform/          # downloaded provider plugins (~500 MB)
*.tfstate            # state: can contain secrets and account details
*.tfstate.*          # state backups
*.tfvars             # variable values, often secrets
*.tfplan             # saved plans contain resolved values
```

`.terraform.lock.hcl` is deliberately **not** ignored.

**Repo moved out of OneDrive.** The repo was in `~/OneDrive/Desktop/lab/`. OneDrive syncs every file, including `.git`, `node_modules` and `.terraform/`, which fills the disk and the OneDrive quota, and it can lock files while Git or Terraform write them. Re-cloned to `~/lab/vacation-rental-channel-manager` and copied over the untracked `k8s/` folder and `.env` files.

---

## Step 1 — First resource: an S3 bucket

### 1.1 Create the folder

```bash
cd ~/lab/vacation-rental-channel-manager
mkdir terraform
cd terraform
```

Terraform code gets its own folder so it never mixes with app code, and so `terraform` commands only read these files.

### 1.2 `terraform/versions.tf`

```hcl
terraform {
  required_version = ">= 1.14"          # refuse to run on an older Terraform

  required_providers {
    aws = {
      source  = "hashicorp/aws"         # where to download the provider from (the Terraform Registry)
      version = "~> 6.0"                # any 6.x version, never 7.0 (a major version can break things)
    }
  }
}
```

- `~> 6.0` is the **pessimistic constraint**: allows `6.1`, `6.74`, but not `7.0`.
- Pinning versions means the same code behaves the same on every machine and in CI.

### 1.3 `terraform/provider.tf`

```hcl
provider "aws" {
  region = "ap-south-1"                 # Mumbai: closest region, lowest latency from Bengaluru

  default_tags {                        # tags added automatically to EVERY resource this provider creates
    tags = {
      project   = "vrcm"
      managedby = "terraform"
    }
  }
}
```

- No access keys in the file. The provider reads the credentials `aws configure` saved in `~/.aws/`. **Keys never go in `.tf` files** — they'd end up in Git.
- `default_tags` lets you find (and bill) everything belonging to this project, and shows anyone looking in the console that it's managed by Terraform, so they shouldn't edit it by hand.

### 1.4 `terraform/main.tf`

```hcl
resource "aws_s3_bucket" "uploads" {     # type = aws_s3_bucket, local name = uploads
  bucket = "vrcm-uploads-2026"   # real name in AWS; must be globally unique
}
```

- **Resource type** (`aws_s3_bucket`) comes from the provider.
- **Local name** (`uploads`) is only used inside Terraform: other code refers to it as `aws_s3_bucket.uploads`.
- **S3 bucket names are global** across every AWS account in the world. `plan` doesn't check this; a taken name only fails at `apply`. A short name like `vrcm-uploads-2026` has a higher chance of being taken — adding something unique (e.g. your handle) is safer before ever applying.

### 1.5 Run it

```bash
terraform init        # download the AWS provider into .terraform/, create .terraform.lock.hcl
terraform fmt         # auto-format the files (prints names of files it changed)
terraform validate    # check syntax and references, without contacting AWS
terraform plan        # log in to AWS, compare, print what WOULD change
```

| Command | Talks to AWS? | Changes anything? |
|---|---|---|
| `init` | No (talks to the Terraform Registry) | Creates `.terraform/` and the lock file locally |
| `fmt` | No | Rewrites spacing in your `.tf` files |
| `validate` | No | No |
| `plan` | **Yes** (read-only) | No |
| `apply` | Yes | **Yes — creates real resources. Not used.** |

### 1.6 Verify

`terraform init` ended with:

```
Terraform has been successfully initialized!
```

and created `.terraform.lock.hcl` pinning `hashicorp/aws` at **6.74.0**.

`terraform plan` (real output, trimmed):

```
  # aws_s3_bucket.uploads will be created
  + resource "aws_s3_bucket" "uploads" {
      + arn                         = (known after apply)
      + bucket                      = "vrcm-uploads-2026"
      + force_destroy               = false
      + id                          = (known after apply)
      + region                      = "ap-south-1"
      + tags_all                    = {
          + "managedby" = "terraform"
          + "project"   = "vrcm"
        }
      ...
    }

Plan: 1 to add, 0 to change, 0 to destroy.

Note: You didn't use the -out option to save this plan, so Terraform can't guarantee to take exactly these
actions if you run "terraform apply" now.
```

| What I see | What it means |
|---|---|
| `+` | Will be created. (`~` = change in place, `-` = destroy, `-/+` = destroy and recreate.) |
| `(known after apply)` | Values like `arn` and `id` only exist once AWS actually creates the bucket. Terraform can't know them in advance. |
| `region = "ap-south-1"` | Came from `provider.tf`. |
| `tags_all` | The provider's `default_tags`, merged in automatically even though `main.tf` never mentions tags. |
| `force_destroy = false` | Terraform will refuse to delete the bucket while it still has files in it. Safe default. |
| "didn't use the `-out` option" | `terraform plan -out=tfplan` saves the plan so `apply tfplan` does exactly that and nothing else. Used in CI/CD so what was reviewed is what gets applied. Saved plan files are gitignored. |

### 1.7 Bugs I hit

| Symptom | Cause | Fix |
|---|---|---|
| `aws: [ERROR] ... Found invalid choice 'get-caller-identitycd'` | Typo: `cd` was stuck to the end of the command. | Re-run `aws sts get-caller-identity` on its own line. |
| `terraform init` → "Terraform initialized in an empty directory! The directory has no Terraform configuration files." | Ran it from the repo root, not from `terraform/`. The `.tf` files had also first been created in the repo root and then moved. | `cd terraform` first. **Always run Terraform from the folder that contains the `.tf` files.** |
| `Error: Unclosed configuration block` on `provider.tf` line 1 | The paste was cut off, so the closing `}` of the `provider` block was missing. | Rewrote the file. Check every `{` has a matching `}`. `init` validates the config before downloading anything. |
| `terraform plan` → "No changes. Your infrastructure matches the configuration." | `main.tf` was empty (0 bytes; confirmed on GitHub after pushing). Pasted in VS Code but never saved. With nothing in the config and nothing in state, there's nothing to do. | Write the file and save it (tab shows ✕, not ●). **"No changes" is not proof of success — check `plan` shows the resource count you expect.** |
| Couldn't delete the old OneDrive copy: `Device or resource busy` | A terminal window was still `cd`'d inside it, and OneDrive held a lock. Windows won't delete a folder a process is "standing in". | `cd` out of it, close other terminals/VS Code; if still locked, restart and delete first thing, or find the holder in `resmon` → Associated Handles. |

### 1.8 Commit

```bash
cd ~/lab/vacation-rental-channel-manager
git status                   # must NOT list .terraform/ or any .tfstate file
git add terraform/
git commit -m "Terraform step 1: AWS provider + S3 bucket (plan only)"
git push
```

Committed: `versions.tf`, `provider.tf`, `main.tf`, `.terraform.lock.hcl`.
Not committed (gitignored): `.terraform/`, any state.

---

## Step 2 — Make the bucket safe

A bare S3 bucket is how companies leak data. Three protections: block public access, versioning, and encryption at rest.

In AWS provider v4+, each bucket setting is **its own resource** linked to the bucket, instead of blocks inside `aws_s3_bucket`. (Old tutorials put `versioning { }` inside the bucket — that's deprecated.)

### 2.1 Add to `terraform/main.tf`

```hcl
# 1. Block ALL public access: nobody on the internet can read the bucket,
#    even if someone later adds a public policy or ACL by mistake
resource "aws_s3_bucket_public_access_block" "uploads" {
  bucket                  = aws_s3_bucket.uploads.id   # reference: <type>.<local name>.<attribute> — NO quotes
  block_public_acls       = true   # reject requests that try to add a public ACL
  ignore_public_acls      = true   # ignore public ACLs that already exist
  block_public_policy     = true   # reject bucket policies that grant public access
  restrict_public_buckets = true   # even if a public policy exists, only AWS services and the owner can use it
}

# 2. Versioning: keep old copies when a file is overwritten or deleted, so mistakes can be undone
resource "aws_s3_bucket_versioning" "uploads" {
  bucket = aws_s3_bucket.uploads.id
  versioning_configuration {
    status = "Enabled"
  }
}

# 3. Encryption at rest: every file is encrypted on AWS's disks
resource "aws_s3_bucket_server_side_encryption_configuration" "uploads" {
  bucket = aws_s3_bucket.uploads.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"   # S3-managed keys (free). Switch to aws:kms with my own key later
    }
  }
}
```

### 2.2 The key idea: references

`aws_s3_bucket.uploads.id` is a **reference**, not a hard-coded name:

1. **Order.** Terraform sees that these three need the bucket's `id`, so it creates the bucket first. This is the **dependency graph** — built automatically from references; no manual ordering.
2. **One source of truth.** Rename the bucket and all three follow.

> **Quotes = fixed text. No quotes = a reference to something else in Terraform.**
> `"aws_s3_bucket.uploads.id"` is just a string — as if a bucket were literally named that.

### 2.3 Run it

```bash
terraform fmt        # also lines up the = signs inside each block
terraform validate
terraform plan
```

### 2.4 Verify

```
  # aws_s3_bucket_public_access_block.uploads will be created
  + resource "aws_s3_bucket_public_access_block" "uploads" {
      + block_public_acls       = true
      + block_public_policy     = true
      + bucket                  = (known after apply)
      + ignore_public_acls      = true
      + restrict_public_buckets = true
      ...
    }

  # aws_s3_bucket_server_side_encryption_configuration.uploads will be created
      + sse_algorithm     = "AES256"

  # aws_s3_bucket_versioning.uploads will be created
      + status     = "Enabled"

Plan: 4 to add, 0 to change, 0 to destroy.
```

**What proves it's correct (not just that it ran):**

| Check | Why |
|---|---|
| `bucket = (known after apply)` on all three settings resources | They reference the real bucket. A literal string here means quotes around the reference. |
| All four `block_*` / `restrict_*` = `true` | One `false` leaves a way to make the bucket public. |
| `Plan: 4 to add` | Bucket + 3 settings. **But a correct count doesn't prove correct values** — the buggy version also said 4. |

Also checked on disk, not just in the editor:

```bash
grep -n "bucket" main.tf
```

### 2.5 Bugs I hit

| Symptom | Cause | Fix |
|---|---|---|
| Plan showed `bucket = "aws_s3_bucket.uploads.id"` (literal text) instead of `(known after apply)` | The reference was wrapped in quotes, making it a plain string. No dependency on the bucket, and `apply` would try to protect a non-existent bucket called "aws_s3_bucket.uploads.id" — leaving the real one **unprotected**. | Remove the quotes. |
| Plan showed `block_public_policy = false` | Typed `false`. | Set to `true`. |
| `validate` and `fmt`: `Error: Argument or block definition required` on `main.tf` line 27, pointing at `}` | A stray extra `}` left over from pasting the new blocks. | Delete it. Every `{` needs exactly one `}`. `fmt` refuses to run on invalid syntax, so fix errors first, then format. |
| Re-ran `plan` after "fixing" — identical buggy output | The edit was never saved to disk (VS Code tab showed ●). Terraform only reads what's on disk. | Save, or rewrite the file from the terminal with `cat > main.tf <<'EOF' ... EOF`, then confirm with `grep` before running `plan`. |
| `grep -n "bucket ="` didn't show the public access block's `bucket` line | `terraform fmt` aligns the `=` signs, so it became `bucket                  =` (many spaces). Not a bug. | Search more loosely: `grep -n "bucket" main.tf`. |

**Biggest lesson of this step:** `validate` passed and `plan` ran with the right count, yet the config was **insecure**. Only reading the plan line by line caught it. That's why teams require plan review in PRs.

### 2.6 Commit

```bash
git add terraform/main.tf
git commit -m "Terraform step 2: block public access, versioning, encryption on S3 bucket"
git push
```

---

## Next steps

- Switch bucket encryption from `AES256` to KMS with a customer-managed key
- Variables and outputs (`variables.tf`, `outputs.tf`) instead of hard-coded names
- Remote state design (S3 backend + locking) — documented, not applied
- VPC → ECR → RDS → EKS, all `plan` only
- Run `terraform fmt -check` / `validate` / `plan` in GitHub Actions
- Lock file for CI: `terraform providers lock -platform=linux_amd64 -platform=windows_amd64` so Linux runners and this Windows laptop agree on provider hashes

---

## Interview Q&A

**What is Terraform, and why use it instead of the AWS console?**
A tool for Infrastructure as Code. I describe the infrastructure in files, and Terraform makes AWS match them. Compared with clicking in the console, it's repeatable (same result every time, in any account), reviewable (changes go through Git and PRs), and documents itself.

**Declarative vs imperative?**
Declarative means I describe the end state ("one bucket called X") and the tool works out the steps. Imperative means I write the steps ("create bucket, then set tags"). Terraform is declarative: if the bucket already exists, `plan` shows no change instead of trying to create it again.

**What does each command do: `init`, `fmt`, `validate`, `plan`, `apply`?**
`init` downloads providers and sets up the backend. `fmt` formats code. `validate` checks syntax without AWS. `plan` compares config with state and real infrastructure and shows the changes, read-only. `apply` makes them.

**What is the state file, and why is it never committed?**
It's Terraform's record of what it manages: resource IDs, attributes, and sometimes secrets like DB passwords in plain text. Committing it would leak those, and two people with different copies would overwrite each other. In a team it lives in a remote backend (S3) with locking.

**What's the lock file for, and do you commit it?**
`.terraform.lock.hcl` records the exact provider version and its checksums, so every `init` installs the same version. Yes, it's committed — same idea as `package-lock.json`. The `.terraform/` folder (the downloaded plugin) is not.

**What does `~> 6.0` mean?**
Any 6.x version, but not 7.0. It allows bug-fix and feature updates but blocks a major version that could break the code.

**Where do the AWS credentials come from? They're not in your code.**
The AWS provider reads them from the standard places: environment variables, or `~/.aws/credentials` set by `aws configure`. Keys never go in `.tf` files because they'd be committed. In CI I'd use OIDC so GitHub gets short-lived credentials, with no stored keys at all.

**Why an IAM user and not root?**
Root has unlimited power and can't be restricted. An IAM user's permissions can be limited, and its keys can be rotated or deleted without risking the account.

**What do `default_tags` do?**
They're added to every resource that provider creates. Useful for cost tracking per project, and for showing that a resource is managed by Terraform so nobody edits it by hand.

**In a plan, what do `+`, `~`, `-` and `-/+` mean?**
Create, update in place, destroy, and destroy-then-recreate (replace). `-/+` is the one to read carefully, because replacing a database means losing its data.

**`plan` said "No changes" but you expected a resource. What do you check?**
That I'm in the right directory, and that the files actually contain the resource and are saved. That's exactly what happened to me: `main.tf` was empty because it wasn't saved in the editor. "No changes" only means config and reality agree — including when the config is empty.

**Why do S3 bucket names fail at apply but not at plan?**
Bucket names are global across all AWS accounts. `plan` only compares my config with my state; it doesn't ask AWS whether someone else owns the name. That only fails when `apply` tries to create it.

**How did you secure the S3 bucket?**
Three things: a public access block with all four settings on, so nothing can make it public even by mistake; versioning, so an overwrite or delete can be undone; and default encryption at rest (AES256 now, a KMS customer-managed key next). Each is a separate resource linked to the bucket.

**What do the four public access block settings do?**
`block_public_acls` rejects new public ACLs, `ignore_public_acls` neutralises existing ones, `block_public_policy` rejects public bucket policies, and `restrict_public_buckets` limits access even if a public policy already exists. Two cover ACLs, two cover policies; all four on means the bucket can't be made public.

**Why are versioning and encryption separate resources instead of blocks inside `aws_s3_bucket`?**
Since AWS provider v4, each S3 setting is its own resource. Smaller resources are easier to change independently, and a change to one setting doesn't touch the bucket itself. The old inline blocks are deprecated.

**How does Terraform know to create the bucket before its settings?**
From references. `bucket = aws_s3_bucket.uploads.id` tells Terraform these resources need the bucket's ID, so it builds a dependency graph and creates the bucket first. Resources with no dependency between them are created in parallel. `depends_on` exists for hidden dependencies Terraform can't see, but references are preferred.

**What's the difference between `"aws_s3_bucket.uploads.id"` and `aws_s3_bucket.uploads.id`?**
With quotes it's a fixed string; without, it's a reference. I hit exactly this: the plan showed the literal text instead of `(known after apply)`, which meant no dependency and the protection would have targeted a non-existent bucket.

**`validate` passed and `plan` ran. How can the config still be wrong?**
`validate` only checks syntax and types; `plan` only shows what will happen. Neither knows that `false` or a quoted string was a mistake. In my case the plan still said `4 to add` while the bucket would have been left public-capable and unprotected. You have to read the values, not just the count.

**What is `plan -out` for?**
It saves the exact plan to a file, so `apply <file>` does only what was reviewed, even if the code or AWS changed in between. CI/CD pipelines plan with `-out`, a human reviews, and the same file is applied.

---

## Redo drill

Work in a scratch folder (`mkdir ~/tf-drill && cd ~/tf-drill`), and don't open this doc until you're done. **Never run `apply`.**

**1. Rebuild from blank (target: under 15 minutes)**
- [ ] `versions.tf` with a Terraform version and AWS provider constraint
- [ ] `provider.tf` with region `ap-south-1` and `default_tags`
- [ ] `main.tf` with one `aws_s3_bucket`
- [ ] `terraform init` → lock file created
- [ ] `terraform fmt` → `terraform validate` → `terraform plan` shows `1 to add`
- [ ] Add public access block, versioning and encryption, all referencing the bucket
- [ ] `plan` shows `4 to add`, every `bucket = (known after apply)`, all four `block_*` = `true`
- [ ] Compare with `terraform/` in the repo and note what you missed

**2. Break it on purpose — predict first, then run and check**

| Break | Predict what happens | What actually happens |
|---|---|---|
| Delete the last `}` in `provider.tf`, run `init` | | |
| Run `terraform plan` from the parent folder | | |
| Empty `main.tf`, run `plan` | | |
| Change the version constraint to `"~> 99.0"`, run `init -upgrade` | | |
| Mess up the indentation in `main.tf`, run `fmt` | | |
| Write `aws_s3_buckets` (extra `s`) as the resource type, run `validate` | | |
| Change `region` to `"mumbai"`, run `plan` | | |
| Rename `default_tags` keys, run `plan` — what changes in `tags_all`? | | |
| Temporarily rename `~/.aws/credentials`, run `plan` (rename it back after!) | | |
| Put quotes around `aws_s3_bucket.uploads.id` in the versioning resource — what does its `bucket` line show? | | |
| Remove the `bucket =` line from the encryption resource, run `validate` | | |
| Put the versioning block back *inside* `aws_s3_bucket` the old way, run `validate` | | |
| Change `sse_algorithm` to `"AES128"`, run `validate`, then `plan` | | |

**3. Explain out loud (2 minutes, no notes)**
What happens, step by step, between typing `terraform plan` and seeing `Plan: 4 to add`: which files are read, what `init` prepared, where the credentials come from, what is compared with what, and how Terraform decides the bucket comes before its settings. Then explain how the bucket is secured. Then answer three Q&A questions above at random.

Clean up: `cd ~ && rm -rf ~/tf-drill`.
