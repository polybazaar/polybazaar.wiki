# Models
A model is a class that defines the structure of an object saved in the database. With Firebase, each model typically defines a document structure.

## Create a Model

The Firebase API has some requirements for (de)serializing objects:
* Each model class should have a **no-argument constructor** (can be private)
* Each field that corresponds to a database field should have a public getter
  * A model class field with a getter that should not be mapped to a database field can be excluded with a `@Exclude` annotation

Here is an example of a model

```java
public class ModelExample extends Model {
    public static final String COLLECTION = "modelExample";

    private String modelExampleId;
    private String name;
    
    // won't be mapped to DB because its getter is annotated with @Exclude
    private String excludedField;
    
    // won't be mapped because it has no getter
    private String useless;

    private ModelExample() {}

    public ModelExample(String modelExampleId, String name, String excludedField, String useless) {
        this.modelExampleId = modelExampleId;
        this.name = name;
        this.excludedField = excludedField;
    }

    @Override
    public String collectionName() {
        return COLLECTION;
    }

    @Override
    @Exclude
    public String getId() {
        return modelExampleId;
    }

    @Override
    public void setId(String id) {
        this.modelExampleId = id;
    }

    public String getName() {
        return name;
    }

    @Exclude
    public String getExcludedField() {
        return excludedField;
    }

    public static Task<ModelExample> fetch(String id) {
        return ModelTransaction.fetch(COLLECTION, id, ModelExample.class);
    }

```

It is a good practice to have a public constant `COLLECTION` with the name of the collection in database. This value can be used to implement a helper method `fetch`. It would be ideal if this method was part of the Model abstract class somehow, but unfortunately there is no simple way to do this kind of things in Java.

### Important
Make sure to define all getters and their respective attributes in the very same order. Also, it is necessary to make sure that the same order is respected in the constructor; that is in the constructor's parameters, as well as in the assignments of the constructor body. Make sure to use the very same attribute name throughout the model and respect getter naming convention.