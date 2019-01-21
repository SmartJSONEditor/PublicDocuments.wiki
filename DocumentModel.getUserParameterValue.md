## DocumentModel. getUserParameterValue(parameterName)
### Parameters
| # | Type | Description |
| --- | --- | --- |
| 1 | String | Custom or already defined parameter name |

### Return Value

Any, Function will return any previously stored value or null value.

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
        var storedValue = DocumentModel.getUserParameterValue("cachedTextValue");
        return inputValue;
    };
}

function sjeClass() {
    return new ValueTransformer();
}

```