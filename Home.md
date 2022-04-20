**This is old wiki. latest version is available on [Terraform registry](https://registry.terraform.io/providers/nukosuke/zendesk/latest/docs).**

----------

# Zendesk Provider

## Example Usage

```tf
# Configure the Zendesk Provider
variable "ZENDESK_ACCOUNT" { type = string }
variable "ZENDESK_EMAIL"   { type = string }
variable "ZENDESK_TOKEN"   { type = string }

provider "zendesk" {
  account = var.ZENDESK_ACCOUNT
  email   = var.ZENDESK_EMAIL
  token   = var.ZENDESK_TOKEN
}

# Create a ticket field
resource "zendesk_ticket_field" "checkbox-field" {
  title = "Checkbox Field"
  type = "checkbox"
}
```

## Authentication
These credentials must be given to Zendesk provider.

- Account name
- Email address
- API token

## Argument Reference
The following arguments are supported in the Zendesk `provider` block:

- `account` - (Required) Account name of your Zendesk instance.
- `email` - (Required) Email address of agent user who have permission to access the API.
- `token` - (Required) [API token](https://developer.zendesk.com/rest_api/docs/support/introduction#api-token) for your Zendesk instance.