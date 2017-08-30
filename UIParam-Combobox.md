# Combobox UI Parameter

Combobox parameter allows to save and return string values from user defined or pre defined list of values.

```javascript
this.parameters = function () {

    var defaultValue = [
        { displayName: "Value 1", value: "Value_1" },
        { displayName: "Value 2", value: "Value_2" },
        { displayName: "Value 3", value: "Value_3" },
        { displayName: "Value 4", value: "Value_4" }
    ]
	
    var comboboxUIParameter = { 
        name: "myComboboxParam",
	type: "Combobox", 
	displayName: "Combobox Parameter",
	description: "Select from pre defined string values", 
	defaultValue: defaultValue
    };

    return [popupUIParameter];
}
    
this.environments = function (parameters, info) {
    // Popup parameter returns selected item value. If not user selected yet, returns item[0] by default.
    var comboboxParameterValue = parameters.myComboboxParam; // String
    DocumentModel.log(comboboxParameterValue);
};

```

All UI parameters are Javascript Objects. 

### name (*Required)
Name property identifies the parameter name and also returns the value in functions that receives the parameters input. Access the value using the parameters.name property.

### type (*Required)
Popup, set the type as "Popup"

### displayName
Interface display name.

### description
Interface detail text

### defaultValue
Array of objects with defined structure: **[** { **displayName**: "DisplayName", **value**: "String Value" } ...**]**