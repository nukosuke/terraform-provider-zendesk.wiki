**Looking for user document? It's available on [Terraform registry](https://registry.terraform.io/providers/nukosuke/zendesk/latest/docs).**

----------

# Development
- [Terraform Registry Document](https://www.terraform.io/registry/providers/publishing)

### Generate `docs/`

```shell
go generate ./...
```

This command executes [`tfplugindocs`](https://github.com/hashicorp/terraform-plugin-docs) and renders markdown files from schema  `Description` and resources in `examples/`. 