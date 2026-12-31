# 6 Terraform tricks that save you from a bad day: the full list

From the reel "6 Terraform tricks". Free. All six were run on Terraform 1.17.3 on 31 Dec 2026 with a small local test project. Names and IDs below are examples.

| # | The problem | The trick | Careful |
|---|---|---|---|
| 1 | You renamed a resource and the plan wants to destroy it | A `moved` block (below) | Terraform 1.1 or newer. Leave the block in shared modules: removing it can break other users |
| 2 | The apply did something the plan did not show | `terraform plan -out=safe.tfplan`, then `terraform apply safe.tfplan` | The plan file can hold secrets: do not commit it. If the state changed since, Terraform refuses the old plan |
| 3 | Someone changed the cloud by hand | `terraform plan -refresh-only` | It only shows the difference. `terraform apply -refresh-only` accepts it into your state |
| 4 | A server exists, but Terraform does not know it | An `import` block (below), then `terraform plan -generate-config-out=new.tf` | Terraform 1.5 or newer. Writing the code is still marked experimental: read it before you use it. The output file must not exist yet |
| 5 | You are not sure what a formula gives | `terraform console`, then type `cidrsubnet("10.0.0.0/16", 8, 3)` | Answer: `"10.0.3.0/24"`. It locks the state while open, so close it with `exit` |
| 6 | Messy code and small mistakes | `terraform fmt -recursive`, then `terraform validate` | Run `terraform init` first in a new folder, or `validate` fails. It checks your code, not the cloud. It cannot tell you if a name is already taken |

## The two blocks to copy

```hcl
moved {
  from = aws_instance.web
  to   = aws_instance.app
}
```

```hcl
import {
  to = aws_instance.old
  id = "i-0abc123"
}
```

## Try trick 1 safely, with no cloud account

1. In an empty folder, make `main.tf`:

   ```hcl
   resource "terraform_data" "web" {
     input = "v1"
   }
   ```

2. Run `terraform init`, then `terraform apply`.
3. Rename `web` to `app` in the file and run `terraform plan`. It says: 1 to add, 0 to change, 1 to destroy.
4. Add a `moved` block from `terraform_data.web` to `terraform_data.app` and plan again. Now it says: 0 to add, 0 to change, 0 to destroy.

## Learn more (official sources only)

- Moved blocks: https://developer.hashicorp.com/terraform/language/modules/develop/refactoring
- Plan options: https://developer.hashicorp.com/terraform/cli/commands/plan
- Import and generated code: https://developer.hashicorp.com/terraform/language/import/generating-configuration
- Console: https://developer.hashicorp.com/terraform/cli/commands/console

Follow @thedeployailab on Instagram and The Deploy Lab on YouTube.
