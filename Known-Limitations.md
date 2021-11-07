# OCAPI
Not everything possible in the Business Manager is possible through the OCAPI, and the SystemObjectDefinitions API is no different.

## Custom Objects
Currently, the API makes it very hard to figure out what Custom Objects there are. For now, only System Objects are supported.

_Custom Objects will be added soon!_

## Attribute
### value_definitions
The attribute types that support multiple values like **Enum of Integers** or **Enum of Strings** can only be fetched but not written as documented [here](https://documentation.b2c.commercecloud.salesforce.com/DOC1/topic/com.demandware.dochelp/OCAPI/current/data/Documents/ObjectAttributeDefinition.html#id1123666000).

### default_value
The default value can only be set with an update. When initially creating an attribute, this can not be set. This is similar behavior to the Business Manager.

The fix is strange but simple. Just execute the push command twice. 

(This only applies to multi-value attributes, which are not fully supported anyway.)

## Attribute Groups
### attribute_definitions
Even though it is possible to get all Attribute Group Attribute Definitions (well, that is a mouthful) in the Attribute Group GET call, you can not push them back in a PUT/PATCH call. A custom implementation has been done to send separate API calls per attribute that you have configured/fetched to be assigned.