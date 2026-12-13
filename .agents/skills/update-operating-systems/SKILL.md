---
name: update-operating-systems
description: Load this skill when adding new OS versions to build/operating-systems.json, when a user asks for the latest operating systems, new AMI versions, or a filter update for this AWS AMI project.
---

# Update operating-systems.json

`build/operating-systems.json` defines, per AWS owner ID, an array of OS
versions. Each version's `filter` is used by `build/src/index.tt2` as a
**JavaScript regex, automatically anchored with `^`**, matched against the AMI
`name`, together with the `owner`. So a filter only needs to match the
beginning of the AMI name.

## Step 1 — Query the AWS EC2 API for current AMIs

Do **not** use the local `build/ami.db` — it may be stale. Query the public
AWS API the same way `build/build.sh` does, in region `us-east-1`. This needs
the AWS CLI with valid credentials (`aws sts get-caller-identity` to check; if
SSO has expired, ask the user to run `aws sso login`).

Fetch all current AMIs of the project's owners once, save them to a temp file
and reuse it for every later step:

```bash
aws ec2 describe-images \
  --owners 013907871322 099720109477 125523088429 136693071363 137112412989 \
           309956199498 628277914472 647457786197 764336703387 782442783595 \
           792107900819 801119661308 \
  --region us-east-1 \
  --filters Name=state,Values=available \
  --output json > /tmp/aws-amis.json

jq -r '.Images | length' /tmp/aws-amis.json   # sanity check
```

Then list, per owner, the AMI names that **no existing filter matches**:

```bash
owner=099720109477   # example: Ubuntu
jq -r --arg o "$owner" '.Images[] | select(.OwnerId==$o) | .Name' /tmp/aws-amis.json \
  | sort -u \
  | grep -Ev -f <(jq -r --arg o "$owner" '.[] | select(.owner==$o) | .versions[].filter' operating-systems.json)
```

Repeat for every owner in `operating-systems.json`. The `grep -E` regex
dialect is close enough for these filters.

Ignore noise: test/nightly/beta builds, EKS/Kubernetes-specific images,
`images-testing` dailies, kernel-variant duplicates of an existing filter,
SUSE `sapcal`/`ecs`/`chost`/`sle-micro` side products, marketplace bundles,
and deprecated/old point releases that were deliberately left out.

| Owner ID      | Operating system     |
|---------------|----------------------|
| 013907871322  | SUSE                 |
| 099720109477  | Ubuntu / Ubuntu Pro  |
| 125523088429  | Fedora / CentOS Stream |
| 136693071363  | Debian               |
| 137112412989  | Amazon Linux         |
| 309956199498  | Red Hat Enterprise Linux |
| 628277914472  | Apple macOS          |
| 647457786197  | Arch Linux           |
| 764336703387  | AlmaLinux            |
| 782442783595  | FreeBSD              |
| 792107900819  | Rocky Linux          |
| 801119661308  | Microsoft Windows Server |

## Step 2 — Verify it is a current release

For each candidate, confirm with a web search of the OS release page that it
is a real, current stable release. The API also returns every AMI still
marked available, including long-EOL ones — do not add versions that are
end-of-life or pre-release, unless the user asked for them.

## Step 3 — Craft the filter

Follow the existing pattern style for each OS (escape regex metacharacters,
`\.` for literal dots, `[0-9]*` for variable build numbers):

| OS          | Filter pattern |
|-------------|----------------|
| Ubuntu      | `ubuntu/images/hvm-ssd-gp3/ubuntu-{codename}-{version}` |
| Ubuntu Min. | `ubuntu-minimal/images/hvm-ssd-gp3/ubuntu-{codename}-{version}` |
| RHEL        | `RHEL-{version}` and `RHEL_HA-{version}` |
| Rocky       | `Rocky-{major}-EC2-Base-{version}` / `-LVM-` |
| AlmaLinux   | `AlmaLinux OS {version}` |
| Fedora      | `Fedora-Cloud-Base-AmazonEC2\.[a-z0-9_]*-{version}` |
| CoreOS      | `fedora-coreos-{version}` |
| SUSE        | `suse-sles-{version}-v[0-9]*-hvm` |
| Windows     | `TPM-Windows_Server-{version}-English-{edition}-Base` |
| Debian      | `debian-{version}-` |
| FreeBSD     | `FreeBSD-{major}-{version}` |

Copy the exact prefix from a real AMI name in the API response, not from this
table — publishers occasionally change the naming scheme (e.g. `hvm-ssd` vs
`hvm-ssd-gp3`).

## Step 4 — Edit the JSON

- Append new versions at the **end** of the owner's `versions` array, in
  version order.
- `name`: lowercase, hyphen-separated, no dots (e.g. `ubuntu-25-10`,
  `ubuntu-25-10-minimal`, `rhel-10-1-ha`).
- `description`: human-readable, e.g. `Ubuntu 25.10 (Questing)`.
- Valid JSON, no trailing commas. Check for duplicates first.

## Step 5 — Validate and verify against the API

```bash
# 1. JSON is valid
jq -e '.' operating-systems.json > /dev/null && echo "OK"

# 2. Every new filter matches at least one current AMI from the API
#    (prints nothing when all match). Do NOT use @tsv here — it escapes
#    backslashes and breaks filters containing `\.` — use interpolation.
jq -r '.[] | .owner as $o | .versions[] | "\($o)\t\(.name)\t\(.filter)"' operating-systems.json \
  | while IFS=$'\t' read -r o n f; do
      c=$(jq -r --arg o "$o" '.Images[] | select(.OwnerId==$o) | .Name' /tmp/aws-amis.json \
            | sort -u | grep -cE "^$f")
      [ "$c" -eq 0 ] && echo "NO MATCH: $n ($f)"
    done

# 3. Filter-rot check: no previously working filter went stale (same loop)

# 4. Review
git diff operating-systems.json
```

## Testing the website

Optional, needs Perl modules (JSON::XS, Template, Plack):

```bash
cd build && perl web.pl && plackup --host 127.0.0.1 --port 8080
```

A full rebuild (`bash build.sh`) re-downloads all AMI data into `ami.db` via
the same API queries.
