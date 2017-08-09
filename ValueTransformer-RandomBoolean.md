## Usage
Generates random True / False with 50% chance.

## Source Code

[Github Link](https://github.com/swiftjsoneditor/ValueTransformers/blob/master/ValueTransformer.randombool.js)

```Javascript
var ValueTransformer = function () {

    this.displayName = "Random Boolean value";
    this.shortDescription = "Generate true values with 50% of chance.";
    this.isEditingDisabled = true;
    this.infoUrl = "https://github.com/SmartJSONEditor/PublicDocuments/wiki/ValueTransformer-RandomBoolean";
    
    this.transform = function (inputValue, jsonValue, arrayIndex, parameters, info) {
        var chance = (Math.random() * 100);
        return (chance <= 50);
    };
}

function sjeClass() {
    return new ValueTransformer();
}

```