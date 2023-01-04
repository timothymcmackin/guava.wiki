# Immutable collections

Guava provides immutable versions of core JDK and Guava collection types.
These types behave like the other collection types, but they cannot be changed after they are initialized.
Specifically, elements cannot be added, removed, or replaced.

These types have a few other differences from other types:

*   Guava immutable collections reject null values.
Rejecting null values is a design decision based on a study of Google's internal code base, which indicated that 95% of the time, rejecting null values made sense.
If you need to use null values, consider converting a collection that permits null values to an unmodifiable list with methods such as `java.util.Collections.unmodifiableList()`.
For more information about working with null values, see [Using and avoiding null][using-and-avoiding-null].
*   Elements retain the order in which they were added to the collection at creation time, unless the type sorts them, as in [`ImmutableSortedSet`], [`ImmutableSortedMap`], and [`ImmutableSortedMultiset`].

    For example, this code creates an unsorted set of letters out of alphabetical order, removing duplicates:

    ```java
    ImmutableSet<String> mySet = ImmutableSet.of("d", "c", "a", "b", "d");
    System.out.println(String.join(", ", mySet));
    // d, c, a, b
    ```

    Passing the same letters to the `ImmutableSortedSet.of()` method creates an alphabetical collection of letters, again removing duplicates:

    ```java
    ImmutableSortedSet<String> mySet = ImmutableSortedSet.of("d", "c", "a", "b", "d");
    System.out.println(String.join(", ", mySet));
    // a, b, c, d
    ```

For more details about how Guava immutable types behave, see the notes to the [`ImmutableCollection`] interface.

## Immutable types

Guava provides immutable versions of these JDK interfaces:

Interface | Immutable type
:-------- | :-------------
`java.util.Collection` | [`ImmutableCollection`]
`java.util.List`       | [`ImmutableList`]
`java.util.Set` | [`ImmutableSet`]
`java.util.SortedSet` and `java.util.NavigableSet` | [`ImmutableSortedSet`]
`java.util.Map` | [`ImmutableMap`]
`java.util.SortedMap` | [`ImmutableSortedMap`]

Guava also provides immutable versions of these new Guava types:

Mutable type               | Immutable type
:------------------------- | :-------------------
[`Multiset`]               | [`ImmutableMultiset`]
[`SortedMultiset`]         | [`ImmutableSortedMultiset`]
[`Multimap`]               | [`ImmutableMultimap`]
`ListMultimap`             | [`ImmutableListMultimap`]
`SetMultimap`              | [`ImmutableSetMultimap`]
[`BiMap`]                  | [`ImmutableBiMap`]
[`ClassToInstanceMap`]     | [`ImmutableClassToInstanceMap`]
[`Table`]                  | [`ImmutableTable`]

## Why use immutable types?

Immutable objects have many advantages:

*   They are useful as constants.
*   They can be part of defensive programming to prevent future bugs.
*   They are safe for use by untrusted libraries.
*   They are thread safe, because multiple threads can use them with no risk of race conditions.
*   They are more memory-efficient because they don't need to support mutation. For more information, see this analysis of the memory cost of different data structures: [ElementCostInDataStructures.txt](https://github.com/DimitrisAndreou/memory-measurer/blob/master/ElementCostInDataStructures.txt).

This example shows how you can create a defensive copy of a collection within a class.
The constructor for this class accepts a mutable collection and makes an immutable copy as an instance variable.
Callers can access this instance variable but not add or remove values.
However, they can reassign the variable to a new value.

```java
import java.util.Set;

import com.google.common.collect.ImmutableSet;

public class MyClass {
  ImmutableSet<String> myClassCollection;

  // Constructor
  MyClass(Set<String> passedClassValues) {
    // Create a defensive copy of the passed collection
    this.myClassCollection = ImmutableSet.copyOf(passedClassValues);
  }

}
```

You can use JDK methods such as `Collections.unmodifiableList()` to create immutable copies of collections, but these copies still have the overhead of mutable collections, such as concurrent modification checks and extra space in hash tables.
These methods also preserve the original mutable collections, which other objects might be able to access.

In short, if you don't intend to modify a collection, it's good practice to create it from an immutable type or defensively copy it into an immutable collection.

## Creating immutable collections

You can create Guava's immutable collections in these ways:

## Specifying literal values

To create an immutable collection from literal values, use the Guava type's `of()` method.
These examples create `ImmutableSet` and `ImmutableMap` objects:

```java
import com.google.common.collect.ImmutableSet;
import com.google.common.collect.ImmutableMap;

public static void main(String[] args) {

  ImmutableSet<String> myImmutableSet = ImmutableSet.of("a", "b", "c");
  System.out.println(String.join(", ", myImmutableSet));
  // a, b, c

  ImmutableMap<String, Integer> myImmutableMap = ImmutableMap.of("a", 1, "b", 2, "c", 3);
  System.out.println(myImmutableMap.toString());
  // {a=1, b=2, c=3}

}
```

### Copying other collections

To create an immutable version of another collection, use the Guava type's `copyOf()` method.
These examples create `ImmutableList` and `ImmutableMap` objects:

```java
import java.util.List;
import java.util.ArrayList;
import java.util.Map;

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;

public static void main(String[] args) {

  List<String> myMutableList = new ArrayList<String>();
  myMutableList.add("one");
  myMutableList.add("two");
  myMutableList.add("three");

  ImmutableList<String> myImmutableList = ImmutableList.copyOf(myMutableList);
  System.out.println(String.join(", ", myImmutableList));
  // one, two, three

  Map<String, String> myMutableMap = new HashMap<String, String>();
  myMutableMap.put("one", "two");
  myMutableMap.put("three", "four");
  myMutableMap.put("five", "six");

  ImmutableMap<String, String> myImmutableMap = ImmutableMap.copyOf(myMutableMap);
  System.out.println(myImmutableMap.toString());
  // {one=two, three=four, five=six}

}
```

### Using a builder

To create an immutable collection with a chain of methods in the builder pattern, use methods in the Guava type such as `add()` and `addAll()` and end with `build()`.
This example uses a chain of methods to create an `ImmutableSet` object:

```java
import java.awt.Color;

import com.google.common.collect.ImmutableSet;

public static final ImmutableSet<Color> MY_COLORS =
  ImmutableSet.<Color>builder()
    .addAll(WEBSAFE_COLORS)
    .add(new Color(0, 191, 255))
    .build();
```




### `copyOf` is smarter than you think

It is useful to remember that `ImmutableXXX.copyOf` attempts to avoid copying
the data when it is safe to do so -- the exact details are unspecified, but the
implementation is typically "smart". For example,

```java
ImmutableSet<String> foobar = ImmutableSet.of("foo", "bar", "baz");
thingamajig(foobar);

void thingamajig(Collection<String> collection) {
   ImmutableList<String> defensiveCopy = ImmutableList.copyOf(collection);
   ...
}
```

In this code, `ImmutableList.copyOf(foobar)` will be smart enough to just return
`foobar.asList()`, which is a constant-time view of the `ImmutableSet`.

As a general heuristic, `ImmutableXXX.copyOf(ImmutableCollection)` tries to
avoid a linear-time copy if

*   it's possible using the underlying data structures in constant time. For
    example, `ImmutableSet.copyOf(ImmutableList)` can't be done in constant
    time.
*   it wouldn't cause memory leaks -- for example, if you have
    `ImmutableList<String> hugeList`, and you do
    `ImmutableList.copyOf(hugeList.subList(0, 10))`, an explicit copy is
    performed, so as to avoid accidentally holding on to references in
    `hugeList` that aren't needed.
*   it won't change semantics -- so `ImmutableSet.copyOf(myImmutableSortedSet)`
    will perform an explicit copy, because the `hashCode()` and `equals` used by
    `ImmutableSet` have different semantics from the comparator-based behavior
    of `ImmutableSortedSet`.

This helps minimize the performance overhead of good defensive programming
style.

### `asList`

All immutable collections provide an `ImmutableList` view via `asList()`, so --
for example -- even if you have data stored as an `ImmutableSortedSet`, you can
get the `k`th smallest element with `sortedSet.asList().get(k)`.

The returned `ImmutableList` is frequently -- not always, but frequently -- a
constant-overhead view, rather than an explicit copy. That said, it's often
smarter than your average `List` -- for example, it'll use the efficient
`contains` methods of the backing collection.

[using-and-avoiding-null]: UsingAndAvoidingNullExplained

[`ImmutableCollection`]: https://guava.dev/releases/snapshot/api/docs/com/google/common/collect/ImmutableCollection.html
[`ImmutableList`]: https://guava.dev/releases/snapshot/api/docs/com/google/common/collect/ImmutableList.html
[`ImmutableSet`]: https://guava.dev/releases/snapshot/api/docs/com/google/common/collect/ImmutableSet.html
[`ImmutableSortedSet`]: https://guava.dev/releases/snapshot/api/docs/com/google/common/collect/ImmutableSortedSet.html
[`ImmutableMap`]: https://guava.dev/releases/snapshot/api/docs/com/google/common/collect/ImmutableMap.html
[`ImmutableSortedMap`]: https://guava.dev/releases/snapshot/api/docs/com/google/common/collect/ImmutableSortedMap.html

[`Multiset`]: NewCollectionTypesExplained#Multiset
[`SortedMultiset`]:NewCollectionTypesExplained#SortedMultiset

[`ImmutableMultiset`]: https://guava.dev/releases/snapshot/api/docs/com/google/common/collect/ImmutableMultiset.html
[`ImmutableSortedMultiset`]: https://guava.dev/releases/12.0/api/docs/com/google/common/collect/ImmutableSortedMultiset.html

[`Multimap`]: NewCollectionTypesExplained#Multimap

[`ImmutableMultimap`]: https://guava.dev/releases/snapshot/api/docs/com/google/common/collect/ImmutableMultimap.html
[`ImmutableListMultimap`]: https://guava.dev/releases/snapshot/api/docs/com/google/common/collect/ImmutableListMultimap.html
[`ImmutableSetMultimap`]: https://guava.dev/releases/snapshot/api/docs/com/google/common/collect/ImmutableSetMultimap.html

[`BiMap`]: NewCollectionTypesExplained#BiMap

[`ImmutableBiMap`]: https://guava.dev/releases/snapshot/api/docs/com/google/common/collect/ImmutableBiMap.html

[`ClassToInstanceMap`]: NewCollectionTypesExplained#ClassToInstanceMap

[`ImmutableClassToInstanceMap`]: https://guava.dev/releases/snapshot/api/docs/com/google/common/collect/ImmutableClassToInstanceMap.html

[`Table`]: NewCollectionTypesExplained#Table

[`ImmutableTable`]: https://guava.dev/releases/snapshot/api/docs/com/google/common/collect/ImmutableTable.html
