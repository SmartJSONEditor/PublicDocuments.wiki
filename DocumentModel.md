# DocumentModel Class

DocumentModel class represents a global application context accessed as "DocumentModel" global variable in script context. DocumentModel let you use Swift JSON Editor application internal **helper functions to**

- Retrieve Project Nodes
- Retrieve API defined method,url, headers, url parameters or variables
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

## Hashing & Encoding
| Function | Description |
| --- |  --- |
| **[base64Encode](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.base64Encode)**  | Encode text in base64 format |
| **[base64Decode](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.base64Decode)**  | Decode string from base64 encoded string |
| **[urlEncode](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.urlEncode)**  | URL encode string value |
| **[urlDecode](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.urlDecode)**  | URL decode string value |
| **[getHash](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.getHash)**  | Get hash value  such md2, md5, sha1, sha512 etc |
| **[getHMACHash](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.getHMACHash)** | Get key encrypted hash value such HMAC-MD5, HMAC-SHA1, HMAC-SHA256, HMAC-SHA512 etc |
| **[getNonce](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.getNonce)** | Get random nonce string |
| **[getUUID](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.getUUID)** | Get random UUID string value |

## Project Inspection
| Function | Description |
| --- |  --- |
| **[getProjectIdList](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.getProjectIdList)**  | Retrive project ID Array that is used as a identification parameter in other functions. |
| **[getWebViewURLString](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.getWebViewURLString)**  | Retrive project ID identified response webView full URL string |
| **[getWebViewURLParameters](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.getWebViewURLParameters)**  | Retrive project ID identified response webView URL parameter |
| **[getResponseString](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.getResponseString)**  | Retrive project ID identified response string (JSON encoded text, simple text or html text) |





## Helper functions
| Function | Description |
| --- |  --- |
| **[randomValueDatabase](https://github.com/SmartJSONEditor/PublicDocuments/wiki/DocumentModel.randomValueDatabase)**  | Retrive randomized value of different type such random country, name etc. |
