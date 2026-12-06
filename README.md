# terraform.infra.azure.learning.EntraID-

A learning project that uses Terraform and the `azuread` provider to manage
Microsoft Entra ID (Azure AD) users and groups from a CSV file.

## What it does

1. Looks up the tenant's initial domain (`*.onmicrosoft.com`).
2. Reads `users.csv` and creates one Entra ID user per row.
3. Creates three security groups and fills them with users based on each
   user's `department` and `job_title`.

## Files

| File | Purpose |
|------|---------|
| [provider.tf](provider.tf) | Terraform `>= 1.9.0`; `hashicorp/azuread` provider pinned to `2.41.0`. |
| [main.tf](main.tf) | `azuread_domains` data source, CSV decoding, and the `azuread_user.users` resource. |
| [group.tf](group.tf) | Security groups and membership rules. |
| [variables.tf](variables.tf) | Input variables (see below). |
| [output.tf](output.tf) | Outputs `domain` and `username`. |
| [users.csv](users.csv) | Source data for users. |
| `terraform.tfvars` | Local variable values (git-ignored). |
| `.terraform.lock.hcl` | Provider version lock. |

## Users (`users.csv`)

Columns: `first_name,last_name,department,job_title`

```csv
first_name,last_name,department,job_title
Michael,Scott,Education,Manager
Jim,Halpert,Education,Engineer
Pam,Beesly,Education,Engineer
```

To add a user, append a row and run `terraform apply`.
Rows are keyed by `first_name`, so first names must be unique.

For each row the user is created with:

| Attribute | Rule | Example (Michael Scott) |
|-----------|------|-------------------------|
| `user_principal_name` | first initial + lowercase last name + `@` + initial domain | `mscott@<tenant>.onmicrosoft.com` |
| `display_name` | `first_name last_name` | `Michael Scott` |
| `password` | lowercase last name + first initial + length of first name + `!` | `scottm7!` |
| `force_password_change` | always `true` | |
| `department`, `job_title` | copied from the CSV | |

> **Warning:** the initial password is derived from the user's name, so it is
> predictable. This is acceptable for a throwaway lab tenant only. Do not use
> this pattern for real accounts. Passwords also end up in Terraform state.

## Groups (`group.tf`)

| Group display name | Terraform resource | Members |
|--------------------|--------------------|---------|
| Education Department | `azuread_group.engineering` | users with `department == "Education"` |
| Education - Managers | `azuread_group.managers` | users with `job_title == "Manager"` |
| Education - Engineers | `azuread_group.engineers` | users with `job_title == "Engineer"` |

All groups are security-enabled. Membership is managed with
`azuread_group_member`, one resource instance per user.

Note: the first group's resource name is `engineering`, but its display name
is "Education Department". Renaming the resource would need a `moved` block
to avoid recreating the group.

## Variables

| Variable | Type | Default | Notes |
|----------|------|---------|-------|
| `environment` | string | `staging` | `terraform.tfvars` sets it to `demo`. |
| `allowed_locations` | list(string) | `["East US","West Europe","Southeast Asia"]` | Currently unused. |
| `storage_account_name` | string | `storageaccountname` | Currently unused. |
| `create_storage_account` | bool | `true` | Currently unused. |

Only `environment` is set in `terraform.tfvars`, and no resource references any
of these variables yet. They are left over from earlier exercises.

## Outputs

| Output | Description |
|--------|-------------|
| `domain` | The tenant's initial domain name. |
| `username` | List of `"First Last"` names from the CSV. |

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) `>= 1.9.0`
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
- An Entra ID tenant where your account can create users and groups
  (for example the *User Administrator* and *Groups Administrator* roles)

## Usage

```bash
az login                # the azuread provider uses your Azure CLI session
terraform init
terraform plan
terraform apply
```

To remove everything this project created:

```bash
terraform destroy
```

## State

State is stored locally in `terraform.tfstate`. The file is git-ignored
because it contains user passwords in plain text. For anything beyond a lab,
move to a remote backend (for example an Azure Storage account) with access
controls.

## License

See [LICENSE](LICENSE).
