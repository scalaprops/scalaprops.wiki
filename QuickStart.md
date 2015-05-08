# Quick start

Specify some of the methods of `List[T]` like this:

```scala
import scalaprops._

object ListTest extends Scalaprops {

  val testRevAndRevIsOriginal =
    Property.forAll { xs: List[Int] => xs.reverse.reverse == xs }

  val testRevIsOriginal =
    Property.forAll { xs: List[Int] => xs.reverse == xs }

  val empty =
    Property.forAll { xs: List[Int] => xs.isEmpty }
}
```

If you use sbt, put your Scalaprops properties in test directory. And then use the `test` task to check them:

```
scalaprops.quickstart.ListTest$
+- RevAndRevIsOriginal .................................................. Passed(100,0) 136
`- RevIsOriginal ... Falsified(6,0,[Arg(0, List(-1695018313, -1188560358, 0, 1662514116))]) 5
[error] falsified scalaprops.quickstart.ListTest$ RevIsOriginal Falsified(6,0,[Arg(0, List(-1695018313, -1188560358, 0, 16625
14116))])
[info] scalaprops.quickstart.ListTest$ 261 ms
[info] done
[info] Total test count: 2
[info] Failed 1, Errors 0, Passed 1, Ignored 0
```

Scalaprops collect variable or method as a test that returns 'Property' or 'Properties[A]' and name starts with "test".