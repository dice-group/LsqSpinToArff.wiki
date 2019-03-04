### Writing and reading a model

```Java
// Write
File modelFile = File.createTempFile("Weka", ".model");
weka.core.SerializationHelper.write(modelFile.getPath(), tree);
// Read
J48 tree = (J48) weka.core.SerializationHelper.read("/tmp/Weka.model");
```