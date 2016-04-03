* [책의 예제 코드](http://booksites.artima.com/programming_in_scala_2ed/examples/html/ch16.html)
# Working with Lists
가장 기본적이며 자주 쓰이는 데이터 구조.
<b>
</b>

## 1. List Literals
배열array과 비슷하지만 다음 두 가지의 차이점을 보인다.
* immutable
* recursive structure

## 2. The `List` type
* 균일(homogeneous) 한 형태의 데이터 타입
* 공변성(covaraiance)
 변성: `[T]`의 수퍼타입이 `[U]` 인 경우, `List[T]`의 수퍼타입이 `List[U]` 가 될 수 있는 성질, 될수 있다면 공변, 반대가 된다면 반공변성 
 `List[String]`은 `List[Object]`의 서브타입
 `List[Cat]`은 `List[Animal]`의 서브타입
* 빈 리스트의 타입은 `List[Nothing]`
 `4 :: List[Nothing]` => `List[Int](4)`

## 3. Constructing List
* 건출 블록(Building Block)으로 구성됨
 * `Nil`
 * `::` cons, 오른쪽 결합 법칙
```scala
val xs1 = 1 :: 2 :: 3 :: Nil
//> List(1, 2, 3)
val xs2 = 1 :: (2 :: (3 :: Nil))
//> List(1, 2, 3)
val xs3 = Nil.::(3).::(2).::(1)
//> List(1, 2, 3)
```

## 4. Basic operations on lists
리스트의 모든 연산은 다음 세 가지로 모두 표현 할 수 있다.
* `head`: 리스트의 첫 번재 요소를 반환
* `tail`: 첫 번쩨 원소를 제외한 나머지 원소
* `isEmpty`: 리스트가 비어있는 경우 `true`를 리턴

빈 리시트의 경우 `head`, `tail` 메소드를 호출 하면 `NoSuchElementException` 예외 발생

```scala
Nil.head
//> java.util.NoSuchElementException: head of empty list
Nil.tail
//> java.lang.UnsupportedOperationException: tail of empty list
```
Insertion sort(삽입정렬)
```scala
val ls = List(5, 2, 4, 6, 1, 3)

def isort(xs: List[Int]): List[Int] =
  if (xs.isEmpty) Nil
  else insert(xs.head, isort(xs.tail))

def insert(x: Int, xs: List[Int]): List[Int] =
  if (xs.isEmpty || x <= xs.head) x :: xs
  else xs.head :: insert(x, xs.tail)
  
isort(ls) //> res = List(1, 2, 3, 4, 5, 6)
```

## 5. List patterns
`::` 연산자 `Nil` 상수가 들어간 패턴을 사용해 리스트를 분리한다.
```scala
val fruit = List("apple", "orange", "banana")
val List(a, b, c) = fruit
//> a = apple
//| b = orange
//| c = banana
```
단, `List(a, b, ...)` 형태에서 개수가 다른 경우는 `MatchError` 발생

다음과 같이 길이가 특정 되지 않은 리스트의 패턴 매칭은 다음과 같은 형태로 가능하다.

```scala
val ns = List.range(1, 10)
val a :: b :: c = ns
//> a : Int = 1
//| b : Int = 2
//| c : List[Int] = List(3, 4, 5, 6, 7, 8, 9)
```

패턴으로 리스트를 분해하는 것은 `head`, `tail`, `isEmpty`를 호출해서 내부 필드를 얻는 다른 방법이다. 경우에 따라 더 가독성이 좋을 수 있다.

```scala
val ls = List(5, 2, 4, 6, 1, 3)

def isort(xs: List[Int]): List[Int] = xs match {
  case List()   => List()
  case x :: xs1 => insert(x, isort(xs1))
}

def insert(x: Int, xs: List[Int]): List[Int] = xs match {
  case List() => List(x)
  case y :: ys => if (x <= y) x :: xs
  else y :: insert(x, ys)
}

isort(ls) //> List[Int] = List(1, 2, 3, 4, 5, 6)
```

> `p op q` => `op(p, q)` 스칼라는 중위 연산자를 생성자 패턴으로 다룸. `x :: xs`는  `::(x, xs)`로 바뀐다.

```scala
val a :: b :: c :: Nil = List(1, 2, 3)
case class Person(name: String) {
  def love(target: Person) = new love(this, target)
}
case class love(p1: Person, p2: Person)

val brandon = Person("Brandon")
val zzuwi = Person("Zzuwi")

val some = brandon love zzuwi

val man love woman = some
println(man.name)
println(woman.name)

// a op b ==> op(a, b)와 같으므로
some match {
  // 아래 표현은 love(man, woman) 과 같다.
  case man love woman => man.name + " ❤ " + woman.name
}
```

## 6. First-order methods on class List
1차 메소드(first-order method)
### 두 리스트 연결
`:::` : 리스트의 원소를 연결하는 리스트
```scala
List(1, 2, 3) ::: List(4, 5)  //> List(1, 2, 3, 4, 5)
List(1, 2, 3) :: List(4, 5)   //> List(List(1, 2, 3), 4, 5)
List(1, 2, 3).:::(List(4, 5)) //> res2: List[Int] = List(4, 5, 1, 2, 3)
```
### The Divide and Conquer principle
* Divide: 리스트를 패턴 매치를 통해 더 간단한 리스트로 쪼갬
* Conquer: 재귀적으로 호출해 결과를 생성

```scala
def append[T](xs: List[T], ys: List[T]): List[T] =
  xs match {
    case List()   => ys
    case x :: xs1 => x :: append(xs1, ys)
  }
```
### Taking the length of a list: `length`
```scala
List(1, 2, 3).length //> 3
```
리스트는 `length`를 계산하기 위해서는 모든 요소를 순회해야 하므로 원소 개수에 비례해서 시간이 걸린다. 따라서 `xs.isEmpty`를 `xs.length == 0`으로 대체하는 건 잘판단해야 한다.

### Accessing the end of a list: init and last
`init`: 마지막 요소를 제외한 리스트를 리턴
`last`: 마지막 요소를 리턴
`head`, `tail`과 dual인 연산
```scala
List(1, 2, 3, 4, 5).init  //> List(1, 2, 3, 4)
List(1, 2, 3, 4, 5).last  //> 
```
`head`, `tail`과는 다르게 모든 요소를 순회해야 하므로 비효율적임
> 리스트를 뒤에서 부터 접근하기 보다는 앞에서 접근하는 것을 우선시 해야 함
> 필요한 경우는 다음의 `reverse`를 활용할 수 있음.

### Reversing lists: `reverse`
알고리즘이 리스트의 마지막 요소를 자주 참조하면, 순서를 뒤집은 결과를 가지고 작업하는 편이 효율이 나을 수 있음
```scala
List(1, 2, 3, 4, 5).reverse //> List(5, 4, 3, 2, 1)
```
1. `xs.reverse.reverse`는 `xs` 이다.
 1. `xs.reverse.init` == `xs.tail.reverse`
 2. `xs.reverse.tail` == `xs.init.reverse`
 3. `xs.reverse.head` == `xs.last`
 4. `xs.reverse.last` == `xs.head`

`:::`를 활용한 reverse
```scala
def rev[T](xs: List[T]): List[T] = xs match {
  case List()   => xs
  case x :: xs1 => rev(xs1) ::: List(x)
}
```
복잡도는 (1+n)*2/n, 제곱으로 증가

### Prefixes and suffixes: `drop`, `take`, and `splitAt`
* `drop`: `tail`을 일반화, n 개만큼을 제외한 나머지를 반환
* `take`: `init`를 일반화, n 개만큼을 원소로 취함
```scala
List(1, 2, 3, 4, 5).take(3)  //> List(1, 2, 3)
List(1, 2, 3, 4, 5).drop(3)  //> List(4, 5)
```
> index의 개념으로 접근 하는 것 보다. n 개 만큼을 제거하고, n 개 만큼을 취한다고 간주한다

### Element selection: `apply` and `indices`
`apply`: n 번째 요소를 반환(0 base), 메소드 호출에서 함수가 있어야 할 위치에 어떤 객체가 있는 경우 `apply`를 암묵적으로 삽입
```scala
val ns = List(1, 2, 3, 4, 5)
ns.apply(3)      //> 4
ns apply 3       //> 4
ns(3)            //> 4
(ns drop 3).head //> 4
```
리스트에서 index를 이용한 접근은 배열(array)에 비해서 비효율적이다.
`indices`: 0부터 시작하는 인덱스를 반환함
```scala
val ax = List.range('a', 'f') //> List(a, b, c, d, e)
ns.indices                    //> Range(0, 1, 2, 3, 4)
```

### Flattening a list of lists: `flatten`
중첩 리스트를 평평하게(flatten) 만듦.
```scala
List(List(1, 2), List(3), List(4, 5)).flatten
//> List(1, 2, 3, 4, 5)
List(1, 2, 3).flatten
//> ... GenTraversableOnce[B]
```
[`GenTraversableOnce[B]`](http://www.scala-lang.org/api/rc2/scala/collection/GenTraversableOnce.html)

### Zipping lists: `zip` and `unzip`
`zip`: 두 리스트를 인자로 받아서 묶음(`Tuple[T1, T2]`)
```scala
List(1, 2) zip List('a', 'b', 'c') //> List((1,a), (2,b))
```
원소의 개수가 짝이 맞지 않는 경우 긴쪽의 남는 원소를 버림
`unzip`: 묶인 리스트를 다시 튜플로 변환
```scala
val (l1, l2) = List((1,'a'), (2,'b'), (3,'b')).unzip
//> l1  : List[Int] = List(1, 2, 3)
//| l2  : List[Char] = List(a, b, b)
```

### Displaying lists: `toString` and `mkString`
문자열 만들기
```scala
List(1, 2, 3, 4, 5) mkString ("***", "|", "***")
//> ***1|2|3|4|5***
List(1, 2, 3, 4, 5) mkString ("|")
//> 1|2|3|4|5
```

### Converting lists: `iterator`, `toArray`, `copyToArray`
`toArray`: 배열로 변환
```scala
val arr = List(1, 2, 3, 4, 5).toArray
//> Array(1, 2, 3, 4, 5)
```
`copyToArray`: 배열과 index와 length를 통해 복사
```scala
val arr = new Array[Int](10)
List(1, 2, 3) copyToArray (arr, 2, 2)
arr //> Array(0, 0, 1, 2, 0, 0, 0, 0, 0, 0)
```

### Example: Merge sort

## 7. Higher-order methods on class `List`
자바나 다른 언어의 `for`, `while` 등을 통해 표현 되던 패턴을 추상화해서 표현 할 수 있다.
### Mapping over lists: `map`, `flatMap` and `foreach`
`map`: 리스트내의 요소 `T` 타입을 `U` 타입으로 변환하는 메소드
```scala
List[Char]('a', 'b', 'c').map(_.toInt)    //> List[Int](97, 98, 99)
```
`flatMap`: `map`과 `flatten`을 결합
```scala
val fruits = List[String]("apple", "melon", "banana")
//> fruits  : List[String] = List(apple, melon, banana)
fruits.flatMap(_.toList)
//> List(a, p, p, l, e, m, e, l, o, n, b, a, n, a, n, a)
fruits.map(_.toList).flatten
//> List(a, p, p, l, e, m, e, l, o, n, b, a, n, a, n, a)
```
```scala
List.range(1, 5) flatMap (
  i => List.range(1, i) map (j => (i, j))
)
//> List((2,1), (3,1), (3,2), (4,1), (4,2), (4,3))
```
`for` 문을 통해 같은 결과를 만들 수 있음
```scala
for {
  i <- List.range(1, 5)
  j <- List.range(1, i)
} yield (i, j)
//> List((2,1), (3,1), (3,2), (4,1), (4,2), (4,3))
```
`foreach`: `Unit`을 리턴. 즉, 사이드 이펙트에 필요한 작업에서 활용
```scala
var sum = 0
List(1, 2, 3, 4, 5) foreach (sum += _)
println(sum) //> 15
```

### Filtering lists: `filter`, `partition`, `find`, `takeWhile`, `dropWhile`, and `span`

`filter`: 조건에 맞는 새로운 리스트를 만들어 냄
```scala
List(1, 2, 3, 4, 5) filter (_ % 2 == 0)
//> List(2, 4)
```
`partition`: `filter`와 비슷하지만 조건이 참인 결과 뿐 아니라 거짓인 결과도 반환함
```scala
val (even, odd) = List(1, 2, 3, 4, 5) partition (_ % 2 == 0)
//> even  : List[Int] = List(2, 4)
//| odd  : List[Int] = List(1, 3, 5)
```
`find`: 조건에 맞는 첫 번째 원소만 반환함.
 * 조건에 맞는 값이 존재하는 경우 `Some[T]` 형태로 반환
 * 조건에 맞는 값이 존재하지 않는 경우 `None` 형태로 반환
```scala
List(1, 2, 3, 4, 5) find (_ % 2 == 0)   //> Some(2)
List(1, 2, 3, 4, 5) find (_ <= 0)       //> None
```

`takeWhile`: 조건을 만족하는 경우 순회하며 반환, 조건을 만족하지 않는 첫 번째 요소가 나올때 까지만 수행함
```scala
List(1, 2, 3, 4, 5, 6) takeWhile (_ < 3) //> List(1, 2)
```
`dropWhile`: 조건을 만족하는 경우까지 drop후 나머지를 반환. 이후 조건은 확인하지 않음 
```scala
List(1, 2, 3, 4, 5, 6, 1) dropWhile (_ < 3) //> List(3, 4, 5, 6, 1)
```
`span`: `takeWhile`, `dropWhile`을 결합한 메소드
```scala
List(1, 2, 3, 4, 5, 6, 1) span (_ < 3)
//> (List(1, 2),List(3, 4, 5, 6, 1))
```

### Predicates over lists: `forall` and `exists`
`forall`: 전체 리스트가 조건을 만족하는지 확인
```scala
List(1, 2, 3, 4, 5).forall(_ > 3)
```
`exists`: 조건에 맞는 요소가 존재하는지 확인. 첫 번째 요소가 발견 되면 더 이상 확인하지 않고 `true`를 리턴
```scala
List(1, 2, 3, 4, 5).exists(_ > 3)
```

### Folding lists: `/:` and `:\`

`foldLeft`, `/:`: 초기값과 함수를 전달 받은 후, 모든 요소를 하나씩 순회하며 값을 적용
```scala
val nums = 1 to 10
val sum  = (0 /: nums) (_+_) //> 55
```

```scala
val words = List("the", "quick", "brown", "fox")
("" /: words) (_ +" "+ _)
" the quick brown fox"
```
공백을 제거 하기 위해서 다음과 같이 적용 할 수 있다
```scala
(words.head /: words.tail)  (_ +" "+ _)
"the quick brown fox"
```

예제 
```scala
val nums = List(4,2,9,3,1)
val sum  = (0 /: nums) (_+_)
```
```
      _ + _     _     _     _     _
     / / | |   | |   | |   | |   | |
    / /  | |   | |   | |   | |   | |
   /0/   |4|   |2|   |9|   |3|   |1|
  / /    | |   | |   | |   | |   | |
 / /     | |   | |   | |   | |   | |
        \____________nums___________/

            _ + _     _     _     _
           / / | |   | |   | |   | |
          / /  | |   | |   | |   | |
 0 + 4 = /4/   |2|   |9|   |3|   |1|
        / /    | |   | |   | |   | |
       / /     | |   | |   | |   | |

                  _ + _     _     _
                 / / | |   | |   | |
                / /  | |   | |   | |
 (0 + 4) + 2 = /6/   |9|   |3|   |1|
              / /    | |   | |   | |
             / /     | |   | |   | |

                        _ + _     _
                       / / | |   | |
                      / /  | |   | |
   (0 + 4 + 2) + 9 = 15/   |3|   |1|
                    / /    | |   | |
                   / /     | |   | |

                              _ + _
                             / / | |
                            / /  | |
     (0 + 4 + 2 + 9) + 3 = 18/   |1|
                          / /    | |
                         / /     | |

                                    _
                                   / /
                                  / /
       (0 + 4 + 2 + 9 + 3) + 1 = 19/
                                / /
                               / /
```
[source](https://nicholassterling.wordpress.com/2010/07/28/an-intuition-about-scalas-operator-foldleft/)

`foldRight`: `foldLeft`와 반대로 리스트의 마지막 요소부터 함수를 적용함. (단, 수행속도에 있어서 불이익이 있음)

### Example: List reversal using `fold`
```scala
def reverseLeft[T](xs: List[T]) =
  (List[T]() /: xs) { (ys, y) => y :: ys }
val nums = List.range(1, 10)
reverseLeft(nums) //> List(9, 8, 7, 6, 5, 4, 3, 2, 1)
```
`sortWith`: 조건에 따라 정렬
```scala
List(1, -3, 4, 2, 6) sortWith (_ < _)  //> List(-3, 1, 2, 4, 6)
words sortWith (_.length > _.length)   //> List(quick, brown, the, fox)
```

## 8. Methods of the List object
### Creating lists from their elements: `List.apply`
```scala
List apply (1, 2, 3)  //List(1, 2, 3)
```
### Creating a range of numbers: `List.range`
```scala
List.range(1, 5)      //List(1, 2, 3, 4)
```
### Creating uniform lists: `List.fill`
```scala
List.fill(5)("apple")  //> List(apple, apple, apple, apple, apple)
List.fill(2, 3)(1)     //> List(List(1, 1, 1), List(1, 1, 1))
```
### Tabulating a function: `List.tabulate`
```scala
List.tabulate(3, 3)(_ * 3 + _)  //> List(List(0, 1, 2), List(3, 4, 5), List(6, 7, 8))
```
### Concatenating multiple lists: `List.concat`
```scala
List.concat(List('a', 'b'), List('c'))  //> List(a, b, c)
```
## 9. Processing multiple lists together
```scala
(List(10, 20), List(3, 4, 5)).zipped.map(_ * _)  //> List(30, 80)
```
## 10 Understanding Scala’s type inference algorithm


