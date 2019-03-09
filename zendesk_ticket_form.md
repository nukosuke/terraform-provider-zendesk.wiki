Provides a ticket form resource.

## Example Usage

```tf
resource "zendesk_ticket_form" "form-1" {
  name = "Form 1"
  ticket_field_ids = [
    "${zendesk_ticket_field.checkbox-field.id}",
    "${zendesk_ticket_field.date-field.id}",
    "${zendesk_ticket_field.decimal-field.id}",
    "${zendesk_ticket_field.integer-field.id}",
  ]
}
```

## Argument Reference
The following arguments are supported:

TODO