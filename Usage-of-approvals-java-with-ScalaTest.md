
When you use `approvals.verify()` from a spec, you need to specify the filename for *approved* and *received* files 
because it is not inferred from the stack like in JUnit tests 
(the classes and methods are not expressive in this context).

```scala
 "Parser" should "parse example" in {
    val problem = myParser.parse(data)
    approvals.verify(problem, "parsedExample")
  }
```

You can define a trait `Approbation` like this:

```scala
import com.github.writethemfirst.approvals.Approvals

trait Approbation {
  val approvals = new Approvals(getClass)
}
```
