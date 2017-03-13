## Collection method

### indices

要素の位置（インデックス）のコレクションを返す。

```scala
scala> List('a,'b,'c).indices
res0: scala.collection.immutable.Range = Range(0, 1, 2)
```

### foldLeft

_を使って簡略化することも可能。

```scala
scala> val testList = List(1, 2, 3, 4)
testList: List[Int] = List(1, 2, 3, 4)

scala> testList.foldLeft(0)(_ + _)
res3: Int = 10
```

### exists

1つでも条件pを満たす要素があるとき、true。

```scala
scala> List(1, 2, 3).exists(n => n % 2 == 0)
res6: Boolean = true
```

### foreach

bodyをfork.insertの引数として渡す。

```scala
scala> bodies foreach fork.insert
```