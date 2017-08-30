# Segments UI Parameter

Segments parameter toggles between single item enabled state. Segments only allows single item being enabled. Segments are displayed horizontally and suits well for short options count. (For longer list options use Popup / Options control)

```javascript
this.parameters = function () {

    var defaultValue = [
        { displayName: "Prepend", enabled: 0 },
        { displayName: "Replace", enabled: 1 },
        { displayName: "Append", enabled: 0 }
    ];
		
    var segmentsUIParameter = { 
        name: "mySegmentsParam",
	type: "Segments", 
	displayName: "Segments Parameter",
	description: "Select output method", 
	defaultValue: defaultValue
    };

    return [segmentsUIParameter];
}
    
this.environments = function (parameters, info) {

    // Segments returns Array of objects. Inspect the enabled property.
    if (parameters.mySegmentsParam[0].enabled == 1) { return "Item[0] enabled"; };
    if (parameters.mySegmentsParam[1].enabled == 1) { return "Item[1] enabled"; };
    if (parameters.mySegmentsParam[2].enabled == 1) { return "Item[2] enabled"; };
    DocumentModel.log(parameters.mySegmentsParam);
};

```

All UI parameters are Javascript Objects. 

### name (*Required)
Name property identifies the parameter name and also returns the value in functions that receives the parameters input. Access the value using the parameters.name property.

### type (*Required)
Segments, set the type as "Segments"

### displayName
Interface display name.

### description
Interface detail text

### defaultValue
Array of objects in pre defined form:  [ { displayName: "Display Name", enabled: 0 }, ... ]