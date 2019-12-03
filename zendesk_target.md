Provides a target resource. Targets are pointers to cloud-based applications and services such as Twitter and Twilio, as well as to HTTP and email addresses. More information can be found here: https://developer.zendesk.com/rest_api/docs/support/targets

## Example Usage

```tf
resource "zendesk_target" "email-target" {
  title = "target :: email :: john.doe@example.com"
  type = "email_target"

  email = "john.doe@example.com"
  subject = "New ticket created"
}
```

## Argument Reference
TODO