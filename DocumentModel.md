# DocumentModel Class

DocumentModel class represents a global application context accessed as "DocumentModel" global variable in script context. DocumentModel let you use Swift JSON Editor application internal **helper functions to**

- Retrieve Project Nodes
- Use helper functions for encoding, logging, timestamp etc.

```Javascript
this.transform = function (inputValue, jsonValue, arrayIndex, parameters, info) {
    var value = DocumentModel.randomValueDatabase("country");
    DocumentModel.log(value);
    return value
}
```

## Logging Functions
| Function | Description |
| --- |  --- |
| **[log](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.log)**  | Use to print log information about provided objects, prints to console. |
| **[error](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.error)**  | Opens console window and prints passed error text. |

## Value Transformer Parameter Handling
| Function | Description |
| --- |  --- |
| **[getUserParameterValue](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.getUserParameterValue)**  | Retrive custom stored parameter value |
| **[setUserParameterValue](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.setUserParameterValue)**  | Store custom parameter value |
| **[removeUserParameterValue](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.removeUserParameterValue)**  | Clean up and remove user stored parameter value |


## Value Transformers Helper functions
| Function | Description |
| --- |  --- |
| **[randomValueDatabase](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.randomValueDatabase)**  | Retrive randomized value of different type such random country, name etc. |

## Hashing & Encoding
| Function | Description |
| --- |  --- |
| **[base64Encode](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.base64Encode)**  | Encode text in base64 format |
| **[base64Decode](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.base64Decode)**  | Decode string from base64 encoded string |
| **[urlEncode](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.urlEncode)**  | URL encode string value |
| **[urlDecode](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.urlDecode)**  | URL decode string value |
