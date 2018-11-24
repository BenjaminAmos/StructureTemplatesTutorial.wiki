This page covers a rough overview of the StructureTemplate API, as a prerequisite to
building a new module utilising the API.

### Requirements
Ideally, an understanding of how to write code in Java.

### The StructureTemplateProvider class
#### Usage
To obtain an instance of the StructureTemplateProvider class, just import it into the
system via the ```@In``` annotation e.g.
```java
@In
private StructureTemplateProvider templateProvider;
```

#### Methods
##### getRandomTemplateOfType
This method returns 

##### iterateStructureTempaltesOfTypeInRandomOrder
This method returns all the templates of the given template type, in a random order
weighted by their spawn chance.

*NOTE: This needs to be spelt exactly as above*

#### Next: [Creating a module using Structure Templates](Template-Module-Create)