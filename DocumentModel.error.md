### Parameters
| # | Type | Description |
| --- | --- | --- |
| 1 | Any | Any console log printable object, String, Number, Object, Array, ProjectNode, JsonNode |

### Return Value

None, Function will print object information into open console window. In contrast to log, error function will actively open console window if it is not displayed yet.

#### Example
```Javascript
var ValueTransformer = function () {
    this.displayName = "Token Transformer";
    this.shortDescription = "Testing Log Function";
    this.isEditingDisabled = false;
    this.infoUrl = "https://github.com/SmartJSONEditor/PublicDocuments/wiki/Token-Value-Transformer";
    
    this.parameters = function (config) {
		
	if (config == null) {
	    return [];
	}
	// Construct your parameters
        return [];
    };
    
    this.transform = function (inputValue, parameters, userInfo) {
        if (inputValue == "") {
            DocumentModel.error("no input value");
        }
        return inputValue;
    };
}

function sjeClass() {
    return new ValueTransformer();
}

```