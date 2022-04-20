**Looking for user document? It's available on [Terraform registry](https://registry.terraform.io/providers/nukosuke/zendesk/latest/docs).**

----------

# Development
- [Terraform Registry Document](https://www.terraform.io/registry/providers/publishing)
- [HashiCorp Tutorial](https://learn.hashicorp.com/collections/terraform/providers)
- [hashicorp/terraform-provider-scaffolding](https://github.com/hashicorp/terraform-provider-scaffolding)

### Generate `docs/`

```shell
go generate ./...
```

This command executes [`tfplugindocs`](https://github.com/hashicorp/terraform-plugin-docs) and renders markdown files from schema  `Description` and resources in `examples/`. 

### GPG key for Terraform Registry
- `4C66560CA65E79CE` (last 16 chars of key id) will be expired at 2023/04/19