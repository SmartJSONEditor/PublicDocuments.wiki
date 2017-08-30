# String UI Parameter

String parameter allows to save and return string value.

```javascript
this.parameters = function () {
		
    var stringUIParameter = { 
        name: "myStringParam",
	type: "String", 
	displayName: "String Parameter",
	description: "Input any text here.", 
	defaultValue: "My Default Value"
    };

    return [stringUIParameter];
}
    
this.environments = function (parameters, info) {
    var stringParameterValue = parameters.myStringParam;
    DocumentModel.log(stringParameterValue);
};

```

All UI parameters are Javascript Objects. 

#