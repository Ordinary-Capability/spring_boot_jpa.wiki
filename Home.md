* how to avoid infinite recursive 
```
@JsonIdentityInfo(generator= ObjectIdGenerators.PropertyGenerator.class, property="id")
public class Parent {
...
}
```
