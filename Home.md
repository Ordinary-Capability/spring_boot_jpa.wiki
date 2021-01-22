* how to avoid infinite recursive 
usejackson annotation JsonIdentityInfo at the parent(referenced) side
```
@JsonIdentityInfo(generator= ObjectIdGenerators.PropertyGenerator.class, property="id")
public class Parent {
...
}
```
