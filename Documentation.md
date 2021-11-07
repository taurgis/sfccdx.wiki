On this page, you will find some explanations for working with certain parts of the system.

# JSON Files
This CLI mainly works with JSON files, which are the saved JSON responses of the OCAPI.

## Attribute Definition

_The official documentation can be found here: [Info Center](https://documentation.b2c.commercecloud.salesforce.com/DOC1/topic/com.demandware.dochelp/OCAPI/current/data/Documents/ObjectAttributeDefinition.html#id1123666000)_

These files are stored within your project at `<project root>/data/meta/system-objecttype-extensions/`

<details>
  <summary>JSON Example</summary>

```json
{
    "display_name": {
        "default": "A new attribute"
    },
    "externally_defined": false,
    "externally_managed": false,
    "field_length": 1000,
    "id": "changeMe",
    "key": false,
    "localizable": false,
    "mandatory": false,
    "min_length": 0,
    "multi_value_type": false,
    "order_required": false,
    "searchable": false,
    "site_specific": false,
    "value_type": "string",
    "visible": false
}
```

</details>
