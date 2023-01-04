# Immutable collections (TPM edit)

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
*   They are more memory-efficient because they don't need to support mutation. For more information, see [Performance enhancements for copying collections][performance-enhancements].

You can use JDK methods such as `Collections.unmodifiableList()` to create immutable copies of collections, but these copies still have the overhead of mutable collections, such as concurrent modification checks and extra space in hash tables.
These methods also preserve the original mutable collections, which other objects might be able to access.

In short, if you don't intend to modify a collection, it's good practice to create it from an immutable type or defensively copy it into an immutable collection.

## Making defensive copies

This example shows how you can create a defensive copy of a collection within a class.
The constructor for this class accepts a mutable collection and makes an immutable copy as an instance variable.
Callers can access this instance variable but not add or remove values.
The `final` keyword prevents callers from reassigning the variable to a new value.

```java
import java.util.Set;

import com.google.common.collect.ImmutableSet;

public class MyClass {
  final ImmutableSet<String> myClassCollection;

  // Constructor
  MyClass(Set<String> passedClassValues) {
    // Create a defensive copy of the passed collection
    this.myClassCollection = ImmutableSet.copyOf(passedClassValues);
  }

}
```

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

## Performance enhancements for copying collections

Aside from being more memory-efficient than types that support mutation, Guava immutable types improve performance by avoiding copying data when it is safe to do so.
These enhancements improve performance when you make defensive copies of collections.

For example, this function makes a defensive copy of a collection.
Because the original collection is immutable, the `ImmutableList.copyOf()` method calls the original collection's `asList()` method instead of making a full copy of the collection's elements:

```java
import com.google.common.collect.ImmutableSet;
import com.google.common.collect.ImmutableList;

ImmutableSet<String> originalCollection = ImmutableSet.of("foo", "bar", "baz");
doSomething(originalCollection);

void doSomething(Collection<String> passedCollection) {
   ImmutableList<String> defensiveCopy = ImmutableList.copyOf(passedCollection);
   ...
}
```

The exact details are unspecified, but in general, the Guava `copyOf()` methods avoid making a copy of the input collection where possible.
However, they make a full copy of the input collection in these cases:

*   If it's not possible to use the underlying data structures in constant time.
For example, `ImmutableSet.copyOf(ImmutableList)` can't be done in constant time because the operation takes longer for longer lists.
*   If copying the collection could cause memory leaks.
For example, if you have a large list and copy certain elements from it with code such as `ImmutableList.copyOf(myHugeList.subList(0, 10))`, the `copyOf()` method copies the elements to avoid accidentally retaining references to the original list.
*   If the semantics are not compatible.
For example, creating an `ImmutableSet` object from a copy of an `ImmutableSortedSet` object as in the code `ImmutableSet.copyOf(myImmutableSortedSet)` performs an explicit copy because `hashCode()` and `equals` used by `ImmutableSet` have different semantics from the comparator-based behavior of `ImmutableSortedSet`.

Also, you can get an [`ImmutableList`] object from any Guava immutable collection by calling the collection's `asList()` method.
For example, you can get the 5th smallest element in an `ImmutableSortedSet` object with the code `sortedSet.asList().get(5)`.

This returned `ImmutableList` object is frequently a constant-overhead view of the original collection rather than an explicit copy, which is often more efficient than an ordinary Java list object.
For example, the `ImmutableList` object can use the efficient `contains()` methods in the Guava class.

For more information about performance, see this comparison of the cost per element in major data structures offered by Java and Guava: [ElementCostInDataStructures.txt](https://github.com/DimitrisAndreou/memory-measurer/blob/master/ElementCostInDataStructures.txt).

[using-and-avoiding-null]: UsingAndAvoidingNullExplained

[performance-enhancements]: #performance-enhancements-for-copying-collections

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
