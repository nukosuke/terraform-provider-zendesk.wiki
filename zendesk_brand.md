Provides a brand resource.

## Example Usage

```tf
resource "zendesk_brand" "T-800" {
  name               = "T-800"
  active             = true
  has_help_center    = true
  subdomain          = "d3v-terraform-provider-t800"
  logo_attachment_id = ${zendesk_attachment.street.id}
}
```

## Argument Reference
TODO