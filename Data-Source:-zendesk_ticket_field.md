## Data Source: zendesk_ticket_field

The zendesk ticket field data source allows read only access for any ticket field.
Its primary use case is intended to allow for clients to specify system fields in
their terraform configuration.

## Example Usage
The following is an example of a form that specifies the system fields `assignee` and `group`
as ticket fields.
```hcl
data "zendesk_ticket_field" "assignee" {
  id = "24263796"
}

data "zendesk_ticket_field" "group" {
  id = "24263786"
}

resource "zendesk_ticket_form" "example_form" {
  name = "example form"
  ticket_field_ids = [
    "${data.zendesk_ticket_field.group.id}",
    "${data.zendesk_ticket_field.assignee.id}",
    // other ticket fields.
  ]
}
```

## Argument Reference
- `id` -  the id of the ticket field in zendesk. you can find these listed in the
admin console. See: "[Managing Ticket Fields](https://support.zendesk.com/hc/en-us/articles/115007688207-Managing-ticket-fields)."

## Attributes Reference
TODO