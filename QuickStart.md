# Quick start

Specify some of the methods of `List[T]` like this:

```scala
import scalaprops._

object ListTest extends Scalaprops {

  val revAndRevIsOriginal =
    Property.forAll { xs: List[Int] => xs.reverse.reverse == xs }

  val revIsOriginal =
    Property.forAll { xs: List[Int] => xs.reverse == xs }

  val empty =
    Property.forAll { xs: List[Int] => xs.isEmpty }
      .ignore("ignore a test")
}
```

If you use sbt, put your Scalaprops properties in test directory. And then use the `test` task to check them:

```
scalaprops.quickstart.ListTest$
+- empty  Ignored(0,0,ignore a test) 85
+- revAndRevIsOriginal .................................................. Passed(100,0) 217
`- revIsOriginal . Falsified(2,0,[Arg(0, List(1433016875, -112171523))]) 4
[error] falsified scalaprops.quickstart.ListTest$ revIsOriginal Falsified(2,0,[Arg(0, List(1433016875, -112171523))])
[info] scalaprops.quickstart.ListTest$ 539 ms
[info] done
[info] Total test count: 3
[info] Failed 1, Errors 0, Passed 1, Ignored 1
```

Scalaprops collect variable or method as a test that returns `Property` or `Properties[A]`.


see also <https://github.com/scalaprops/scalaprops-examples>