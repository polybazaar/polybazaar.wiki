# Models
A model is a class that defines the structure of an object saved in the database. With Firebase, each model typically defines a document structure.

## Create a Model

The Firebase API has some requirements for (de)serializing objects:
* Each model class should have a **no-argument constructor** (can be private)
* Each field that corresponds to a database field should have a public getter
  * A model class field with a getter that should not be mapped to a database field can be excluded with a `@Exclude` annotation

Here is an example of a model

```java
package ch.epfl.polybazaar;

import com.google.android.gms.tasks.Task;
import com.google.firebase.firestore.DocumentId;
import com.google.firebase.firestore.Exclude;

import ch.epfl.polybazaar.database.Model;
import ch.epfl.polybazaar.database.ModelTransaction;

public class ModelExample extends Model {
    public static final String COLLECTION = "modelExample";

    @DocumentId
    private String modelExampleId;
    private String name;
    private String excludedField;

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
}

```