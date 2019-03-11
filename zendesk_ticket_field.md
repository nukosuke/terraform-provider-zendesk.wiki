Provides a ticket field resource.

## Example Usage

```tf
resource "zendesk_ticket_field" "checkbox-field" {
  title = "Checkbox Field"
  type = "checkbox"
}
```

## Argument Reference
The following arguments are supported:

- `type` - (Required) Type of the ticket field. Available types are `checkbox`, `date`, `decimal`, `integer`, `regexp`, `tagger`, `text` and `textarea`.
- `title` - (Required) Title of the ticket field.
- `raw_title` - (Optional) Raw title of the ticket field. `title` is used if this field is empty.
- `description` - (Optional) Description of the ticket field. Default value is empty string(`""`).
- `raw_description` - (Optional) Raw description of the ticket field. `description` is used if this field is empty.
- `position` - (Optional) Position of the ticket field. Positions `0` to `7` are reserved for system fields. So, the number must be at least `8`. Computed value is used if this field is empty.
- `active` - (Optional) Whether the ticket field is active. Default value is `true`.
- `required` - (Optional) Whether the ticket field is mandatory.
- `collapsed_for_agents` - (Optional) If this field should be shown to agents by default or be hidden alongside infrequently used fields. Classic interface only.
- `regexp_for_validation` - (Optional) Regular expression field only. The validation pattern for a field value to be deemed valid.
- `title_in_portal` - (Optional) The title of the ticket field is mandatory when it's visible to end users.
- `raw_title_in_portal` - (Optional) The dynamic content placeholder, if present, or the "title_in_portal" value, if not.
- `visible_in_portal` - (Optional) Whether this field is available to end users.
- `editable_in_portal ` - (Optional) Whether this field is editable by end users.
- `required_in_portal` - (Optional) If it's required for this field to have a value when updated by end users.
- `tag` - (Optional) A tag value to set for checkbox fields when checked.
- `custom_field_option` - (Optional) Required and presented for a ticket field of type `tagger`.
- `sub_type_id` - (Optional) `priority` and `status` fields only, inaccessible to all other field types. Defaults to 0. A `priority` sub type of 1 removes the `Low` and `Urgent` options. A `status` sub type of 1 adds the `On-Hold` option.
- `agent_description` - (Optional) A description of the ticket field that only agents can see.