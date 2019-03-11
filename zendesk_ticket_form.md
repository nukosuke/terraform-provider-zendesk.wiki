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

- `name` - (Required) Name of the ticket form.
- `raw_name` - (Optional) Raw name of the ticket form. `name` is used if this field is empty.
- `display_name` - (Optional) Display name of the ticket form. `name` is used if this field is empty.
- `position` - (Optional) Position of the ticket form. Computed count is used if this field is empty.
- `active` - (Optional) Whether the ticket form is active. Default value is `true`.
- `end_user_visible` - (Optional) Whether end user can see the ticket form on the portal. Default value is `true`.
- `default` - (Optional) Whether the ticket form is selected by default on the portal. Default value is `true`.
- `ticket_field_ids` - (Required) ID list of ticket fields which are included in the ticket form.
- `in_all_brands` - (Optional) Whether the ticket form is available for all brands. Default value is `true`.