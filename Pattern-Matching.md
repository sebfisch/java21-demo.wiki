Pattern matching is a feature that found its way from functional programming to Java.
It is often used with (but not limited to) [algebraic data types](https://sebfisch.github.io/java-data/)
where patterns are used to distinguish different variants of sum types (or union types) 
as well as to extract components from product types (like records.)
Defining algebraic data types in Java is much simpler 
since [Records](https://openjdk.org/jeps/395) and [Sealed Classes](https://openjdk.org/jeps/409) have been available.
In JDK 21 [Record Patterns](https://openjdk.org/jeps/440) and [Pattern Matching for switch](https://openjdk.org/jeps/441)
are a significant step forward for manipulating values of such data types.

In this part of the demo, we will see different use cases that demonstrate the new features.
The first example uses a file search program to illustrate how algebraic data types are useful in stream pipelines, 
especially in handling errors as values when using a functional programming style.
This approach, which enhances compositional programming without affecting the control flow,
enables us to handle failures seamlessly, 
demonstrating a practical application of algebraic data types.

The next example of handling tree-structured data with sealed classes and records
underlines the importance of pattern matching in simplifying the manipulation of complex, recursive data types.
An emphasis on the compiler's role in verifying all cases in pattern matching
highlights the robustness of pattern matching in Java.

Building on this example, we will see how core ideas from functional programming, especially related to data traversal, 
can be integrated into Java, leveraging streams and other functional programming patterns. 
This section reinforces the versatility of using algebraic data types and pattern matching in Java.
Interestingly, we can generalize the definitions for data traversal such that they can be reused for other tree-structured data types.

# Errors as Values

Algebraic data types are well-suited to represent the results of computations where failure is an expected outcome.
Representing errors as values turns out to be especially useful in programs
using a stream pipeline to process multiple elements in a [functional style](https://sebfisch.github.io/java-fun/).
Here is an example program that searches through all files in a given folder.
```java
public class FileSearch {
    public static void main(final String[] args) {
        final Path folderPath = Path.of(args[0]);
        final String extension = args[1];
        final Predicate<String> isMatching = Pattern.compile(args[2]).asPredicate();

        try (Stream<Path> files = Files.walk(folderPath)) {
            files
                    .map(Path::toAbsolutePath)
                    .filter(Files::isRegularFile)
                    .filter(filePath -> filePath.toString().endsWith(extension))
                    .map(filePath-> FileMatches.from(filePath, isMatching))
                    .filter(matches -> !matches.matchingLines().isEmpty())
                    .peek(matches -> System.out.println(matches.filePath()))
                    .map(FileMatches::matchingLines)
                    .mapMulti(List::forEach)
                    .forEach(System.out::println);
        } catch (IOException | UncheckedIOException e) {
            System.err.println(e);
        }
    }

    private record FileMatches(Path filePath, List<String> matchingLines) {
        static FileMatches from(Path filePath, Predicate<String> isMatching) {
            try (Stream<String> lines = Files.lines(filePath)) {
                List<String> matchingLines = lines.filter(isMatching).toList();
                return new FileMatches(filePath, matchingLines);
            } catch (IOException e) {
                throw new UncheckedIOException(e);
            }
        }
    }
}
```
The program contains a record holding a file path and a list of matching lines.
The `main` method uses a stream pipeline to print all lines from files in the given folder
that match a given regular expression together with corresponding absolute file paths.
Apart from `map` and `filter` the pipeline uses 
[`peek`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html#peek(java.util.function.Consumer))
to print file paths and 
[`mapMulti`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html#mapMulti(java.util.function.BiConsumer))
to create a stream of matching lines.
As a result of the demand-driven evaluation,
file paths appear interleaved with matching lines from the corresponding file.
The preceding filter ensures that only paths from files that include matching lines are printed.

We can run the program in the root folder of this repository to find all definitions of sealed interfaces.
```console
me@java-dev:~/java21-demo$ java -cp target/classes sebfisch.FileSearch src .java 'sealed interface'
/home/me/java21-demo/src/main/java/sebfisch/expressions/Expr.java
public sealed interface Expr extends Rec<Expr> {
    sealed interface Const extends Expr permits Small, Num {
    sealed interface OpExpr extends Expr permits Neg, Bin {
    sealed interface Bin extends OpExpr, Rec.Binary<Expr> permits Add, Sub, Mul, Div {
/home/me/java21-demo/src/main/java/sebfisch/util/Partial.java
public sealed interface Partial<R, E> {
```
The printed results give a glimpse of what is to come.
For now, we just observe that lines from two different files are printed,
and the corresponding file paths directly precede matching lines.

A problem with stream pipelines is that intermediate operations usually do not support checked exceptions.
The static method `FileMatches.from` wraps a potential `IOException` in an `UncheckedIOException`
so it can be called inside `map` in the stream pipeline.
When an exception occurs,
for example due to insufficient access rights,
the whole pipeline is aborted.

We can use `chmod` to remove read access for `Expr.java` before running the search program again.
```console
me@java-dev:~/java21-demo$ chmod a-r src/main/java/sebfisch/expressions/Expr.java 
me@java-dev:~/java21-demo$ java -cp target/classes sebfisch.FileSearch src .java 'sealed interface'
java.nio.file.AccessDeniedException: /home/me/java21-demo/src/main/java/sebfisch/expressions/Expr.java
```
Although `Expr.java` is the only file without read access, no other results are returned from the search.

We can adjust the program to print a potential `IOException` for files that cannot be read successfully,
but still print search results for other files that can.
We would like to add this feature without breaking the compositional nature of the implementation.

## `Partial` Type and Record Patterns

Once failing read access is an integral part of our program behavior,
it makes sense to not treat it as exceptional.
Moreover, exceptions change the control flow of programs,
which is problematic in combination with the demand-driven execution of stream pipelines.
To handle anticipated problems in a compositional way without interfering with control flow,
we can define a data type for the results of computations where failure is an expected outcome.
```java
public sealed interface Partial<R, E> {
    record Success<R, E>(R result) implements Partial<R, E> {}
    record Failure<R, E>(E error) implements Partial<R, E> {}
    // more definitions to follow
}
```
The `Partial` type is similar to `Optional` but allows to store additional information in case of failure.
Without such information, it is essentially the same: `Optional<T>` is semantically equivalent to `Partial<T, Void>`.

Inspired by `Optional.ifPresent`, we can define `Partial.ifSuccess` to handle the results of successful computations.
```java
    default void ifSuccess(Consumer<R> action) {
        if (this instanceof Success(var result)) {
            action.accept(result);
        }
    }
```
The `instanceof` check uses a record pattern to extract the result of a successful computation.
Another method `ifFailure` can be defined similarly.

## `FileSearch` Improvement

We can now change `FileMatches.from` to return a result of type `Partial<FileMatches, IOException>`.
```diff
    private record FileMatches(Path filePath, List<String> matchingLines) {
-       static FileMatches from(Path filePath, Predicate<String> isMatching) {
+       static Partial<FileMatches, IOException> from(Path filePath, Predicate<String> isMatching) {
            try (Stream<String> lines = Files.lines(filePath)) {
                List<String> matchingLines = lines.filter(isMatching).toList();
-               return new FileMatches(filePath, matchingLines);
+               return new Partial.Success<>(new FileMatches(filePath, matchingLines));
            } catch (IOException e) {
-               throw new UncheckedIOException(e);
+               return new Partial.Failure<>(e);
            }
        }
    }
```
Now, the stream pipeline can be changed to include two more lines after the call to `FileMatches.from`.
No other changes to the stream pipeline are necessary.
```diff
        try (Stream<Path> files = Files.walk(folderPath)) {
            files
                    .map(Path::toAbsolutePath)
                    .filter(Files::isRegularFile)
                    .filter(filePath -> filePath.toString().endsWith(extension))
                    .map(filePath -> FileMatches.from(filePath, isMatching))
+                   .peek(partial -> partial.ifFailure(System.err::println))
+                   .mapMulti(Partial<FileMatches, IOException>::ifSuccess)
                    .filter(matches -> !matches.matchingLines().isEmpty())
                    .peek(matches -> System.out.println(matches.filePath()))
                    .map(FileMatches::matchingLines)
                    .mapMulti(List::forEach)
                    .forEach(System.out::println);
        } catch (IOException | UncheckedIOException e) {
            System.err.println(e);
        }
```
The program now prints search results from subsequent files, even if a previous file cannot be read successfully.
```console
me@java-dev:~/java21-demo$ chmod a-r src/main/java/sebfisch/expressions/Expr.java 
me@java-dev:~/java21-demo$ java -cp target/classes sebfisch.FileSearch src 'sealed interface'
java.nio.file.AccessDeniedException: /home/me/java21-demo/src/main/java/sebfisch/expressions/Expr.java
/home/me/java21-demo/src/main/java/sebfisch/util/Partial.java
public sealed interface Partial<R, E> {
```

### Task: `FileSearch` Refactoring

Refactor the improved [`FileSearch`](https://github.com/sebfisch/java21-demo/blob/latest/src/main/java/sebfisch/FileSearch.java) program
(maintaining its robustness in the presence of failing read access) to use normal exception handling instead of representing errors as values.
Compare your program to the original one discussing relevant aspects of the respective designs like simplicity and extensibility.

# Complex Recursive Types

Programs often handle data that is tree-shaped.
Tree structures are inherently recursive: inner nodes contain other trees as children.
Sealed classes and records available since JDK 17 significantly simplify the definition of trees
as custom data types with different variants for inner nodes and leaves.

A famous example represents different variants of arithmetic expressions with a recursive type where different variants can have different numbers of child expressions.
In Java, we can define such a type as a sealed interface with nested definitions for the variants.
```java
public sealed interface Expr {
    sealed interface Const extends Expr permits Small, Num {}
    enum Small implements Const { ZERO, ONE }
    record Num(int intValue) implements Const {}
    // more variants to follow
}
```
This initial part of the definition shows that variants can be other sealed interfaces
as well as enums or records implementing them.
For demonstration purposes, we define two special constants as enum values
and also define a record with an `int` component to represent constants with an arbitrary value.

There are more complex types of expressions that contain an operator. 
We can distinguish them by how many child expressions they contain.
```java
public sealed interface Expr {
    // previous variants omitted
    sealed interface OpExpr extends Expr permits Unary, Binary {
        String op();
    }
    sealed interface Unary extends OpExpr permits Neg {
        Expr child();
    }
    sealed interface Binary extends OpExpr permits Add, Sub, Mul, Div {
        Expr left();
        Expr right();
    }
    // more variants to follow
}
```
We define corresponding interfaces including methods like `op`, `child`, `left`, and `right` that we expect certain variants to implement.
The remaining variants can be implemented as records.
```java
public sealed interface Expr {
    // previous variants omitted
    record Neg(Expr child) implements Unary {
        public String op() { return "-"; }
    }
    record Add(Expr left, Expr right) implements Binary {
        public String op() { return "+"; }
    }
    // similar definitions for Sub, Mul, and Div omitted
}
```
We do not need to override the methods `child`, `left`, and `right` defined by the `Unary` and `Binary` interfaces,
because the records provide these methods automatically based on their components.
We only override the method `op` which has a different implementation for each variant.
As an alternative to modeling binary expressions with different operators as different record types,
we could instead define a single record `Binary` with an additional component for the string representation of the operator.
The advantage of the presented design is that we can use more specific patterns for more specific expressions when needed. 

## Pattern Matching for `switch`

To demonstrate how pattern matching simplifies programming with algebraic data types,
we define a method that computes the (integer) value of an arithmetic expression.
```java
public sealed interface Expr {
    // variants omitted
    default int value() {
        return switch (this) {
            case Small.ZERO        -> 0;
            case Small.ONE         -> 1;
            case Num(var i)        -> i;
            case Neg(var e)        -> -e.value();
            case Add(var l, var r) -> l.value() + r.value();
            case Sub(var l, var r) -> l.value() - r.value();
            case Mul(var l, var r) -> l.value() * r.value();
            case Div(var l, var r) -> l.value() / r.value();
        };
    }
}
```
There are several notable aspects of this definition.
1. The compiler verifies that we have covered all cases because we have not written a `default` case. Omitting the `default` case is preferred exactly for this reason.
1. The first two cases use fully qualified enum constants which are now supported as case constants.
1. The remaining cases use record patterns to not only check for the corresponding variant but also extract components. We could use concrete type declarations for the components but instead use type inference with `var`.

As another example, we define a method for formatting an arithmetic expression.
```java
public sealed interface Expr {
    // previous definitions omitted
    default String format() {
        return switch (this) {
            case Const e    -> Integer.toString(e.value());
            case Neg(var e) -> "-%s".formatted(e.format());
            case Binary bin -> "(%s %s %s)".formatted(bin.left().format(), bin.op(), bin.right().format());
        };
    }
}
```
Some additional observations:
1. We use type patterns for `Const` and `Binary` cases, covering multiple variants with each case.
1. We could use a type pattern for all unary expressions too but prefer not to cover possible future variants where the operator is not written in front of the child expression.
1. We can freely mix and match patterns from different parts of the `Expr` type hierarchy, and the compiler still verifies that we have covered all cases.

### Interlude: Random Testing

We can check that `value` works for $1+2$ with a unit test.
```java
    @Test
    void testEvaluatingSimpleExpression() {
        final Expr expr = new Expr.Add(Expr.Small.ONE, new Expr.Num(2));
        assertEquals(3, expr.value());
    }
```
Here is a similar test for `format`.
```java
    @Test
    void testFormattingSimpleExpression() {
        final Expr expr = new Expr.Add(Expr.Small.ONE, new Expr.Num(2));
        final String string = "(1 + 2)";
        assertEquals(string, expr.format());
    }
```
This repository comes with a [Parser](https://github.com/sebfisch/java21-demo/blob/latest/src/main/java/sebfisch/expressions/Parser.java) for the defined expressions.
We can check that when parsing and then formatting (or the other way around) the result is the same value we started with, at least for some expressions and strings.
```java
    @Test
    void testFormattingParsedExpr() {
        final String string = "(1 + 2)";
        assertEquals(string, new Parser(string).parseExpression().format());
    }
    @Test
    void testParsingFormattedExpr() {
        final Expr expr = new Parser("(1 + 2)").parseExpression();
        assertEquals(expr, new Parser(expr.format()).parseExpression());
    }
```
This repository also comes with a random [Generator](https://github.com/sebfisch/java21-demo/blob/latest/src/main/java/sebfisch/expressions/Generator.java) for the defined expression type.
We can use it to check that formatting an expression and then parsing the result results in the original expression for a large number of randomly generated expressions.
```java
    private static final Generator GEN = new Generator();
    public static Stream<Expr> randomExpression() {
        return Stream.generate(GEN::randomExpr).limit(1000);
    }
    @ParameterizedTest
    @MethodSource("randomExpression")
    void parsedIsSameAsFormatted(Expr expr) {
        assertEquals(expr, new Parser(expr.format()).parseExpression());
    }
```

### Task: Fixing evaluation

The [unit tests for arithmetic expressions](https://github.com/sebfisch/java21-demo/blob/latest/src/test/java/sebfisch/expressions/ExprTests.java) contain the following methods to check corner cases of evaluation:
- `testDivisionByZero`
- `testIntOverflow`
- `testDivOverflow`

Change the implementation of `Expr.value` using appropriate methods from
[`java.lang.Math`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Math.html)
so it throws an `ArithmeticException` whenever integer overflow occurs during evaluation.
Adjust the tests accordingly.

# Tree Traversals

With the new support for algebraic data types in Java,
we can transfer core ideas for 
[generic data traversal](https://www.cs.york.ac.uk/plasma/publications/pdf/MitchellRuncimanHW07.pdf)
from functional programming to Java.
We do not translate corresponding APIs verbatim 
but can integrate the ideas with existing support for functional programming patterns such as streams.
We will look at definitions for traversals, queries, and transformations to see how using them can make programs more compositional.

## Traversals

The definition of our type `Expr` for arithmetic expressions is recursive because variants implementing `OpExpr` contain child expressions of type `Expr`.
As a result, many operations on expressions (like `format` above) are recursive.

Complex recursive operations can often be implemented in terms of simpler and/or more general ones. 
For example, the following operation for traversing direct child expressions included in a single value of type `Expr` will turn out useful.
```java
public final class Traverse {
    public static void children(final Expr parent, final Consumer<Expr> action) {
        switch (parent) {
            case Unary p -> {
                action.accept(p.child());
            }
            case Binary p -> {
                action.accept(p.left());
                action.accept(p.right());
            }
            case Const unused -> {
            }
        }
    }
}
```
Similar to the `forEach` method of streams, `Traverse.children` calls the passed consumer for each child expression of the first argument.

We do not use a default pattern for the final case, so the compiler can verify exhaustiveness.
As a result, we introduce an unused variable which would be obsolete when using
[Unnamed Patterns and Variables (Preview)](https://openjdk.org/jeps/443).

We can test this method by counting how often a passed consumer is called on $-1 + 2$.
```java
    @Test
    void testTraversingChildren() {
        final Expr expr = new Expr.Add(new Expr.Neg(Expr.Small.ONE), new Expr.Num(2));
        AtomicInteger counter = new AtomicInteger(0);
        Traverse.children(expr, e -> { counter.incrementAndGet(); });
        assertEquals(2, counter.intValue());
    }
```
Based on traversing children we can implement two more methods:
- one for traversing all nested expressions (children, their children, and so on)
- and one for traversing all expressions, including the original one.
```java
public final class Traverse {
    // previous definition omitted
    public static void nested(final Expr parent, final Consumer<Expr> action) {
        Traverse.children(parent, child -> Traverse.all(child, action));
    }
    public static void all(final Expr parent, final Consumer<Expr> action) {
        action.accept(parent);
        Traverse.nested(parent, action);
    }
}
```
These methods are mutually recursive.
We can test them too by counting how often a passed consumer is called on $-1 + 2$.
```java
    @Test
    void testTraversingNested() {
        final Expr expr = new Expr.Add(new Expr.Neg(Expr.Small.ONE), new Expr.Num(2));
        AtomicInteger counter = new AtomicInteger(0);
        Traverse.nested(expr, e -> { counter.incrementAndGet(); });
        assertEquals(3, counter.intValue());
    }
    @Test
    void testTraversingAll() {
        final Expr expr = new Expr.Add(new Expr.Neg(Expr.Small.ONE), new Expr.Num(2));
        AtomicInteger counter = new AtomicInteger(0);
        Traverse.all(expr, e -> { counter.incrementAndGet(); });
        assertEquals(4, counter.intValue());
    }
```

## Queries

Java provides [Streams](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/package-summary.html) to transform and consume multiple elements in a functional style.
The following definitions enable stream programming for querying child expressions, nested expressions, and all expressions included in a single value of type `Expr`.
```java
public final class Query {
    public static Stream<Expr> children(Expr parent) {
        return Stream.of(parent).mapMulti(Traverse::children);
    }
    public static Stream<Expr> nested(Expr parent) {
        return Stream.of(parent).mapMulti(Traverse::nested);
    }
    public static Stream<Expr> all(Expr parent) {
        return Stream.of(parent).mapMulti(Traverse::all);
    }
}
```
Using these methods, we can implement more queries as a stream pipeline.
For example, we could define the size of an expression as the number of operators it contains 
and implement this notion as another method for the `Expr` type.
```java
public sealed interface Expr {
    // previous definitions omitted
    default long opCount() {
        return Query.all(this).filter(e -> e instanceof OpExpr).count();
    }
}
```
Incidentally, our random generator for expressions supports a `size` parameter.
By checking it for small size values,
we can verify that the generator uses the number of operators as its notion of size.
```java
    private record ExprWithSize(Expr expr, int size) {}
    static Stream<ExprWithSize> smallRandomExpression() {
        return IntStream.range(0, 100).boxed().mapMulti((size, addToStream) -> {
            IntStream.range(0, 10).forEach(unused -> {
                addToStream.accept(new ExprWithSize(GEN.randomExpr(size), size));
            });
        });
    }
    @ParameterizedTest
    @MethodSource("smallRandomExpression")
    void generatedHasCorrectSize(ExprWithSize e) {
        assertEquals(e.size(), e.expr().opCount());
    }
```

### Task: Query Implementation

Add a method `Expr.constants` that returns an `IntStream` containing all constant values included in the expression.
Add a test that checks the result of your method for a simple expression.

## Transformations

Operations that transform an expression into another expression are a special case of recursive traversals.
Our `Expr` type is immutable, so we cannot transform its instances in place using `Traverse`.
However, we can define functions that take an expression as an argument and return another expression as a result.

Here is an example of a function that replaces all occurrences of `Num(0)` with `Small.ZERO` and `Num(1)` with `Small.ONE`.
```java
public final class Simpler {
    static Expr normalizeConst(Expr expr) {
        return switch (expr) {
            case Expr.Num(var value) when value == 0 -> Expr.Small.ZERO;
            case Expr.Num(var value) when value == 1 -> Expr.Small.ONE;
            case Expr.Const e           -> e;
            case Expr.Neg(var e)        -> new Expr.Neg(normalizeConst(e));
            case Expr.Add(var l, var r) -> new Expr.Add(normalizeConst(l), normalizeConst(r));
            case Expr.Sub(var l, var r) -> new Expr.Sub(normalizeConst(l), normalizeConst(r));
            case Expr.Mul(var l, var r) -> new Expr.Mul(normalizeConst(l), normalizeConst(r));
            case Expr.Div(var l, var r) -> new Expr.Div(normalizeConst(l), normalizeConst(r));
        };
    }
}
```
This definition is much longer than the verbal description preceding it,
because only the first two cases are interesting.
They use a *guard* to check the component of the `Num` record to decide if the expression should be normalized.
Future versions of Java might support constants as nested patterns,
which would make the guards obsolete in the first two cases.
The third case overlaps with the previous cases and covers constants that cannot be normalized in the described way.
The remaining cases handle the recursive transformation of child expressions.

When cases are overlapping their order is important.
In general, cases are tried from top to bottom, so more general cases should be placed below more specific ones.
The compiler uses the notion of *dominance* to find out if one pattern matches in all cases another does.
It is a compile-time error to place a dominating pattern before a dominated one.
So, moving the `Expr.Const e` pattern to the top in `normalizeConst` is not allowed.

To unify the recursive cases,
we can add a method to the interfaces `Unary` and `Binary` as follows.
```diff
public sealed interface Expr {
    // other variants omitted
    sealed interface Unary extends OpExpr permits Neg {
        Expr child();
+       Expr withChild(Expr child);
    }
    sealed interface Binary extends OpExpr permits Add, Sub, Mul, Div {
        Expr left();
        Expr right();
+       Expr withChildren(Expr left, Expr right);
    }
}
```
Here is the implementation of `withChild` within the `Neg` record.
```java
        public Neg withChild(Expr child) {
            return new Neg(child);
        }
```
The result is a new instance of `Neg` with the given argument as the child expression.
The records `Add`, `Sub`, `Mul`, and `Div` can be extended to override `withChildren` in a similar way.
Future versions of Java might support [record reconstruction](https://mail.openjdk.org/pipermail/amber-spec-experts/2022-June/003461.html)
making the definitions of `withChild` and `withChildren` obsolete.

Now we can replace the last five cases in `normalizeConst` with two new ones.
```diff
public final class Simpler {
    static Expr normalizeConst(Expr expr) {
        return switch (expr) {
            case Expr.Num(var value) when value == 0 -> Expr.Small.ZERO;
            case Expr.Num(var value) when value == 1 -> Expr.Small.ONE;
            case Expr.Const e  -> e;
-           case Expr.Neg(var e)        -> new Expr.Neg(normalizeConst(e));
-           case Expr.Add(var l, var r) -> new Expr.Add(normalizeConst(l), normalizeConst(r));
-           case Expr.Sub(var l, var r) -> new Expr.Sub(normalizeConst(l), normalizeConst(r));
-           case Expr.Mul(var l, var r) -> new Expr.Mul(normalizeConst(l), normalizeConst(r));
-           case Expr.Div(var l, var r) -> new Expr.Div(normalizeConst(l), normalizeConst(r));
+           case Expr.Unary e  -> e.withChild(normalizeConst(e.child()));
+           case Expr.Binary e -> e.withChildren(normalizeConst(e.left()), normalizeConst(e.right()));
        };
    }
}
```
Here is another example of a transformation. 
It evaluates multiplications where one factor is zero.
```java
public final class Simpler {
    // previous definition omitted
    static Expr cancelMul(Expr expr) {
        return switch (expr) {
            case Expr.Mul e when Query.children(e).anyMatch(Expr.Small.ZERO::equals) -> Expr.Small.ZERO;
            case Expr.Const e  -> e;
            case Expr.Unary e  -> e.withChild(cancelMul(e.child()));
            case Expr.Binary e -> e.withChildren(cancelMul(e.left()), cancelMul(e.right()));
        };
    }
}
```
Only the first case is interesting.
Inside the guard, we use stream programming with `Query.children` to check if any of the (direct) child expressions are zero.
The remaining three cases are very similar to the definition before.

The function `cancelMul` can be more useful when applying it after `normalizeConst`
because the check for zero uses `Small.ZERO` and not `Num(0)`.
To combine the two functions, we can apply one after the other.
But there is a better way.

We have already seen that half of the cases of the shown transformations are not very interesting and mostly concerned with recursive calls.
Now, as an additional disadvantage, combining different transformations would lead to multiple recursive traversals of an expression.
Both transformations can be performed with a single recursive traversal.
However, implementing this in a compositional way is not straightforward.

We can start by removing the recursion from the shown transformations.
```diff
public final class Simpler {
    static Expr normalizeConst(Expr expr) {
        return switch (expr) {
            case Expr.Num(var value) when value == 0 -> Expr.Small.ZERO;
            case Expr.Num(var value) when value == 1 -> Expr.Small.ONE;
-           case Expr.Const e  -> e;
-           case Expr.Unary e  -> e.withChild(normalizeConst(e.child()));
-           case Expr.Binary e -> e.withChildren(normalizeConst(e.left()), normalizeConst(e.right()));
+           default -> expr;
        };
    }
    private static Expr cancelMul(Expr expr) {
        return switch (expr) {
            case Expr.Mul e when Query.children(e).anyMatch(Expr.Small.ZERO::equals) -> Expr.Small.ZERO;
-           case Expr.Const e  -> e;
-           case Expr.Unary e  -> e.withChild(cancelMul(e.child()));
-           case Expr.Binary e -> e.withChildren(cancelMul(e.left()), cancelMul(e.right()));
+           default -> expr;
        };
    }
}
```
All uninteresting cases are collapsed into a single default case for each definition.
This brevity comes with a catch
because now the compiler cannot help us if we accidentally forget to handle a case.
Here, however, expressing that all uninteresting cases should be handled in the same way
(not changing anything) is clearer than listing them all.
The disadvantage of using a default case can be outweighed by its advantage:
if we later add unrelated variants to `Expr`,
we do not have to change the definitions of these transformations
which are only concerned with constants and multiplications.

Now we can combine both transformations in a definition that performs a single recursive traversal.
```java
public final class Simpler {
    // previous definitions omitted
    static Expr normalizeConstAndCancelMul(Expr expr) {
        return cancelMul(normalizeConst(switch (expr) {
            case Expr.Unary e -> e.withChild(normalizeConstAndCancelMul(e.child()));
            case Expr.Binary e -> e.withChildren(
                normalizeConstAndCancelMul(e.left()), 
                normalizeConstAndCancelMul(e.right())
            );
            case Expr.Const e -> e;
        }));
    }
}
```
This function first applies itself recursively to all nested expressions
and then calls `normalizeConst` and `cancelMul` on the resulting expression.
Extending the definition to apply additional transformations would still be cumbersome,
because it conflates function composition with recursion.
But we can create a new abstraction to separate the two.
```java
@FunctionalInterface
public interface Transform extends UnaryOperator<Expr> {
    static Transform of(Transform... transforms) {
        final Transform id = e -> e;
        return Stream.of(transforms).reduce(id, Transform::before);
    }
    default Transform before(Transform that) {
        return this.andThen(that)::apply;
    }
    // more to come
}
```
A transform is a unary operator on expressions that supports operations for function composition with a specialized type.
The static method `of` expects an arbitrary number of transforms.
It returns a new transform that applies all given transforms in order.

Similar to `Traverse.children` and `Query.children`,
we define a static method `Transform.children` that applies a given transform to every (direct) child expression of a given expression.
This method returns an new expression if children are transformed.
```java
public interface Transform extends UnaryOperator<Expr> {
    // previous definitions omitted
    static Expr children(Expr parent, Transform tfm) {
        return switch (parent) {
            case Expr.Unary p  -> p.withChild(tfm.apply(p.child()));
            case Expr.Binary p -> p.withChildren(tfm.apply(p.left()), tfm.apply(p.right()));
            case Expr.Const p  -> p;
        };
    }
}
```
Unless the given expression is a constant, we call the inherited `apply` method on every child expression and return a transformed expression.

Like in `Traverse`, we can use `children` to define two more methods.
They return a potentially updated expression and apply a given transform
to all nested expressions or all expressions included in a given expression.
```java
public interface Transform extends UnaryOperator<Expr> {
    // previous definitions omitted
    static Expr nested(Expr parent, Transform tfm) {
        return Transform.children(parent, child -> Transform.all(child, tfm));
    }
    static Expr all(Expr parent, Transform tfm) {
        return tfm.apply(Transform.nested(parent, tfm));
    }
}
```
Again, the methods `nested` and `all` are mutually recursive.

Now we can use `Transform.all` to define a transformation simplifying a given expression in a compositional way.
```java
public final class Simpler {
    public static Expr expression(Expr expr) {
        return Transform.all(expr, Transform.of(
                Simpler::normalizeConst,
                Simpler::cancelMul
        ));
    }
    private static Expr normalizeConst(Expr expr) {
        return switch (expr) {
            case Expr.Num(var value) when value == 0 -> Expr.Small.ZERO;
            case Expr.Num(var value) when value == 1 -> Expr.Small.ONE;
            default -> expr;
        };
    }
    private static Expr cancelMul(Expr expr) {
        return switch (expr) {
            case Expr.Mul e when Query.children(e).anyMatch(Expr.Small.ZERO::equals) -> Expr.Small.ZERO;
            default -> expr;
        };
    }
}
```
The following unit test checks that the transformation is applied correctly for $0 \times 1$.
```java
    @Test
    void testSimplifyingSimpleExpression() {
        final Expr expr = new Expr.Mul(new Expr.Num(0), Expr.Small.ONE);
        assertEquals(Expr.Small.ZERO, Simpler.expression(expr));
    }
```

### Task: Adding Simplifications

Think about more ways to simplify arithmetic expressions (short of evaluating them) and extend the definition of `Simpler.expression` accordingly.

### Task: Simplification Tests

Implement a method `Expr.partialValue` that returns a result of type `Partial<Integer, ArithmeticException>`
and add corresponding tests.
Discuss advantages and disadvantages of implementing `partialValue` recursively or reusing the `value` method.

Then use `partialValue` to test `Simpler.expression` (with or without your extensions from the previous task.)
Write a test that verifies that the value of random expressions remains the same after simplification.
Think about expressions that might violate this property and restrict the inputs for the random test appropriately.

## Generic Traversals

The presented implementations for queries and transformations can be generalized.
To reuse them, we can move `Unary` and `Binary` to a parameterized interface 
[`Rec<C extends Rec<C>>`](https://github.com/sebfisch/java21-demo/blob/latest/src/main/java/sebfisch/util/traversal/Rec.java).
The definitions in 
[`Traverse`](https://github.com/sebfisch/java21-demo/blob/latest/src/main/java/sebfisch/util/traversal/Traverse.java),
[`Query`](https://github.com/sebfisch/java21-demo/blob/latest/src/main/java/sebfisch/util/traversal/Query.java), and 
[`Transform`](https://github.com/sebfisch/java21-demo/blob/latest/src/main/java/sebfisch/util/traversal/Transform.java)
have been generalized appropriately.

The decision to define static methods in `Traverse`, `Query`, and `Transform` is an interesting design choice.
Static methods provide an easy way to define additional constraints on type variables via
[bounded type parameters](https://docs.oracle.com/javase/tutorial/java/generics/bounded.html).
The implementation of all methods for generic traversals is based on an interface
[`Has<P, C>`](https://github.com/sebfisch/java21-demo/blob/latest/src/main/java/sebfisch/util/traversal/Has.java)
that is intended to be implemented by instances of `P` with children of type `C`.
The static methods have different constraints on these type variables depending on whether they are recursive or not.

Apart from changing some types (and removing generic functionality) we do not have to change our implementation of `Expr`
to use the generalized implementation.

### Task: Implementing `BoolExpr`

Define a recursive algebraic data type `BoolExpr` to represent boolean expressions supporting constants ($true$ and $false$), negation ($\lnot$), conjunction ($\land$) and disjunction ($\lor$).

Decorate your type and its variants with appropriate `Rec` interfaces
and then use `Query.all` to implement methods `BoolExpr.hasDoubleNot` and `BoolExpr.hasOr` that check if a boolean expression contains double negation or disjunction, respectively.

Implement a static method `Simpler.boolExpr` that can be used to eliminate all occurrences of
- double negation and
- disjunction (using [de Morgan's laws](https://en.wikipedia.org/wiki/De_Morgan%27s_laws))

from an arbitrary boolean expression.
Write a test that verifies that the result of transforming $\lnot (\lnot true \lor \lnot false)$ does not contain double negation or disjunction.

# Summary

In this part of the demo,
we have seen how pattern-matching features added to JDK 21 help write more compositional code.
Representing errors as values becomes economical with algebraic data types
and enables targeted error handling without disturbing the control flow of stream pipelines.
Furthermore, complex recursive types can now be manipulated succinctly,
and common patterns for generic data traversal help build complex queries and transformations on such types from simpler ones.

An interesting aspect of [Pattern Matching for switch](https://openjdk.org/jeps/441) we have not covered is null hostility.
Unlike `instanceof` checks, which return `false` for null values,
the switch construct throws a `NullPointerException` when examining a null value.
However, when using the newly introduced case label for null values, this behavior is changed, 
and the corresponding branch is executed instead.
As a result, null checks can now be incorporated into switch constructs and do not need to be handled separately.

An interesting aspect of exhaustiveness checking is what happens when a previously compiled switch construct is not exhaustive
because it has not been recompiled since new variants have been added to the examined data type.
Recompilation would fail due to exhaustiveness checking.
If we run the old switch construct on a new value without recompiling it
an `IncompatibleClassChangeError` is thrown.

# Solutions

Before you read through the solutions I recommend you try to solve the tasks yourself so your solutions are not influenced by mine.
Here is a brief summary intended to help you prioritize tasks based on your experience and interest.

[`FileSearch` Refactoring](#task-filesearch-refactoring) is an interesting task if you are new to the functional programming style 
and would like to compare the functional design with a more traditional imperative design. 
Replicating the behavior of the file search program imperatively is not trivial.
If you currently prefer imperative programs to functional ones
this task might pose an interesting challenge.
However, the solution does not involve any of the new features in JDK 21.
If you already appreciate the benefits of functional program design,
feel free to start with a different task.

[Fixing evaluation](#task-fixing-evaluation) provides an opportunity to read and adjust a function that uses pattern matching.
You do not need to write your own patterns for this task.
Adjusting the tests, you can take a first look at the unit tests provided in this repository.
The main focus of this task is to review pattern matching and research the standard library for math functions.
If you want to use pattern matching in your own programs, feel free to start with a different task.

[Query implementation](#task-query-implementation) requires you to review the implementation of `Query` methods for recursive data traversal.
Once you understand how they can be used, you can solve the task using appropriate methods from the Stream API.

[Adding Simplifications](#task-adding-simplifications) requires you to review the `Transform` methods for recursive data transformation
and then use pattern matching to define your own functions to manipulate arithmetic expressions.
If you want to write your own functions with pattern matching right away, feel free to start with this task.

[Simplification tests](#task-simplification-tests) makes you think about using the `Partial` type for handling errors as values.
The second part of the task is concerned with reviewing more advanced aspects of the provided unit tests such as parameterized tests.
Using the `Partial` type will pay off when defining a custom method for test inputs as a stream pipeline.

[Implementing `BoolExpr`](#task-implementing-boolexpr) is the most comprehensive task.
It involves defining a new algebraic data type from scratch as well as using presented operations for tree traversal.
It also invites you to investigate the generic implementation of the traversal functionality
so you can make use of it for the new data type.
Implementing the suggested simplifications requires you to think deeply about their interaction, especially if you want to combine them in a single traversal.
If you are up for a challenge, you can start directly with this task.
It touches on everything discussed in this part of the demo, 
except for *errors as values* and random testing (but both are covered by the previous task.)

All solutions are available on the `solutions` branch in this repository.

## `FileSearch` Refactoring

We can refactor the `FileSearch` program to use normal exception handling and imperative control structures.

We do not wrap the `FileMatches` record in a `Partial` value anymore.
Instead, the `FileMatches.from` method now throws an `IOException`.
```java
    private record FileMatches(Path filePath, List<String> matchingLines) {
        static FileMatches from(Path filePath, Predicate<String> isMatching) throws IOException {
            try (Stream<String> lines = Files.lines(filePath)) {
                List<String> matchingLines = lines.filter(isMatching).toList();
                return new FileMatches(filePath, matchingLines);
            }
        }
    }
```
We can rewrite the `main` method to use an imperative design instead of a stream pipeline.
```java
    public static void main(final String[] args) {
        final Path folderPath = Path.of(args[0]);
        final String extension = args[1];
        final Predicate<String> isMatching = Pattern.compile(args[2]).asPredicate();

        try (Stream<Path> files = Files.walk(folderPath)) {
            final Iterable<Path> iterableFiles = () -> files.iterator();

            for (final Path file : iterableFiles) {
                final Path filePath = file.toAbsolutePath();

                if (!Files.isRegularFile(filePath)) {
                    continue;
                }

                if (!filePath.toString().endsWith(extension)) {
                    continue;
                }

                final FileMatches matches;
                try {
                    matches = FileMatches.from(filePath, isMatching);
                } catch (IOException e) {
                    System.err.println(e);
                    continue;
                }

                if (matches.matchingLines().isEmpty()) {
                    continue;
                }

                System.out.println(matches.filePath());

                for (final String line : matches.matchingLines()) {
                    System.out.println(line);
                }
            }
        } catch (IOException | UncheckedIOException e) {
            System.err.println(e);
        }
    }
```
We convert the stream `files` to an `Iterable` so we can use a traditional `for` loop to iterate over the files.
The loop body contains nested `try-catch`, `if`, and `for` statements
and uses `continue` in multiple places to manipulate control flow.
The statement aborts the current execution of the outer loop body without aborting the whole loop.

Simplicity is subjective.
Depending on whether we are more familiar with the Stream API (including `peek` and `mapMulti`) 
or with imperative control flow constructs (including `Iterable` and `continue`)
the functional or the imperative version of the program might seem easier to understand.

Regarding extensibility,
we could argue that the stream pipeline is easier to extend,
because streams provide additional operations that might become useful,
for example to count the number of matching lines.

## Fixing evaluation

Here is an adjusted `value` method for `Expr`.
```java
    default int value() {
        return switch (this) {
            case Small.ZERO        -> 0;
            case Small.ONE         -> 1;
            case Num(var i)        -> i;
            case Neg(var e)        -> Math.negateExact(e.value());
            case Add(var l, var r) -> Math.addExact(l.value(), r.value());
            case Sub(var l, var r) -> Math.subtractExact(l.value(), r.value());
            case Mul(var l, var r) -> Math.multiplyExact(l.value(), r.value());
            case Div(var l, var r) -> Math.divideExact(l.value(), r.value());
        };
    }
```
We use appropriate methods from `java.lang.Math` to detect integer overflow.

The adjusted tests verify that all tested examples throw an `ArithmeticException` now.
```java
    @Test
    void testDivisionByZero() {
        final Expr expr = new Expr.Div(Expr.Small.ONE, Expr.Small.ZERO);
        assertThrows(ArithmeticException.class, () -> expr.value());
    }
    @Test
    void testIntOverflow() {
        final Expr expr = new Expr.Add(new Expr.Num(Integer.MAX_VALUE), Expr.Small.ONE);
        assertThrows(ArithmeticException.class, () -> expr.value());
    }
    @Test
    void testDivOverflow() {
        final Expr expr = new Expr.Div(
                new Expr.Num(Integer.MIN_VALUE),
                new Expr.Neg(Expr.Small.ONE)
        );
        assertThrows(ArithmeticException.class, () -> expr.value());
    }
```

## Query implementation

The following method can be added to `Expr` to compute all constants in an expression.
```java
    default IntStream constants() {
        return Query.all(this)
                .filter(e -> e instanceof Expr.Const)
                .mapToInt(Expr::value);
    }
```
It uses `Query.all` to compute a stream of all included expressions,
filters it to keep only constant expressions,
and evaluates the remaining constants to get an `IntStream`.

The following test checks the result of this method for $1+2$.
```java
    @Test
    void testTraversingConstants() {
        final Expr expr = new Expr.Add(Expr.Small.ONE, new Expr.Num(2));
        assertArrayEquals(new int[]{1, 2}, expr.constants().toArray());
    }
```

## Adding Simplifications

We extend `Simpler.expression` with two more transformations.
```diff
    public static Expr expression(Expr expr) {
        return Transform.all(expr, Transform.of(
                Simpler::normalizeConst,
+               Simpler::removeNeg,
+               Simpler::removeId,
                Simpler::cancelMul
        ));
    }
```
We place them between the two existing transformations so they can benefit from normalized constants
and canceling of multiplications can benefit from them.

The method `removeNeg` simplifies some occurrences of negated expressions.
```java
    private static Expr removeNeg(Expr expr) {
        return switch (expr) {
            case Expr.Neg(Expr.Neg(var e))        -> e;
            case Expr.Add(var l, Expr.Neg(var r)) -> new Expr.Sub(l, r);
            case Expr.Sub(var l, Expr.Neg(var r)) -> new Expr.Add(l, r);
            default                               -> expr;
        };
    }
```
The definition is not recursive and uses a default case to handle uninteresting cases all at once.

The method `removeId` partially evaluates additions and multiplications where one argument is the identity element.
```java
    private static Expr removeId(Expr expr) {
        return switch (expr) {
            case Expr.Add(var l, var r) when l == Expr.Small.ZERO -> r;
            case Expr.Add(var l, var r) when r == Expr.Small.ZERO -> l;
            case Expr.Mul(var l, var r) when l == Expr.Small.ONE  -> r;
            case Expr.Mul(var l, var r) when r == Expr.Small.ONE  -> l;
            default                                               -> expr;
        };
    }
```
Again, we use a single case for when no transformation is performed.

It is possible that the result of `Simpler.expression` is not fully simplified,
because earlier transformations can benefit from later ones.
To fully simplify an expression, it might have to be simplified repeatedly.
We could provide additional `Transform` methods that transform an expression repeatedly until nothing changes,
but that was not part of this task.

## Simplification Tests

The following function returns a `Partial` value instead of throwing an exception.
```java
    default Partial<Integer, ArithmeticException> partialValue() {
        try {
            return new Partial.Success<>(value());
        } catch (ArithmeticException e) {
            return new Partial.Failure<>(e);
        }
    }
```
We reuse the `value` method instead of re-implementing evaluation with a `Partial` result.
The latter would be possible and we could add `Partial.map` and `Partial.flatMap` to support such an implementation.
However, handling `Partial` intermediate results is still more cumbersome than reusing `value` and wrapping the result.
A potential advantage of a new implementation might be that we could skip the evaluation of some sub-expressions
(for example, if one argument of multiplication or division is zero.)
But the same optimizations would be possible in the implementation of `value` without the `Partial` type.

In the end, the `Partial` type can be useful for callers of `partialValue` 
but complicates recursive definitions when using it for intermediate results.

Here are tests for `partialValue` mimicking the previous tests.
```java
    @Test
    void testPartialDivisionByZero() {
        final Expr expr = new Expr.Div(Expr.Small.ONE, Expr.Small.ZERO);
        assertTrue(
                expr.partialValue() instanceof Partial.Failure(var e)
                && e instanceof ArithmeticException
        );
    }
    @Test
    void testPartialIntOverflow() {
        final Expr expr = new Expr.Add(new Expr.Num(Integer.MAX_VALUE), Expr.Small.ONE);
        assertTrue(
                expr.partialValue() instanceof Partial.Failure(var e)
                && e instanceof ArithmeticException
        );
    }
    @Test
    void testPartialDivOverflow() {
        final Expr expr = new Expr.Div(
                new Expr.Num(Integer.MIN_VALUE),
                new Expr.Neg(Expr.Small.ONE)
        );
        assertTrue(
                expr.partialValue() instanceof Partial.Failure(var e)
                && e instanceof ArithmeticException
        );
    }
```
Record patterns in `instanceof` expressions are useful to check the wrapped exception.

In principle, simplifying an expression should not change the result of evaluating it.
However, `cancelMul` sometimes eliminates complex sub-expressions.
If an eliminated expression leads to an `ArithmeticException`
then the simplified expression (unlike the original one) might be evaluated successfully.
To verify that simplification does not change the result of evaluation,
we restrict ourselves to those expressions that can be evaluated successfully.
The following method generates such expressions.
```java
    static Stream<Expr> safeRandomExpression() {
        return Stream.generate(GEN::randomExpr)
                .filter(e -> e.partialValue() instanceof Partial.Success)
                .limit(1000);
    }
```
Now we can write a parameterized test that verifies that for expressions returned by `safeRandomExpression`
the `value` method returns the same result before and after simplification.
```java
    @ParameterizedTest
    @MethodSource("safeRandomExpression")
    void simplifiedHasSameResult(Expr expr) {
        assertEquals(expr.value(), Simpler.expression(expr).value());
    }
```

## Implementing `BoolExpr`

We can define an algebraic data type for boolean expressions as follows.
```java
public sealed interface BoolExpr extends Rec<BoolExpr> {
    enum Const implements BoolExpr { TRUE, FALSE }
    record Not(BoolExpr child) implements BoolExpr, Rec.Unary<BoolExpr> {
        @Override
        public Not withChild(BoolExpr child) {
            return new Not(child);
        }
    }
    sealed interface Bin extends BoolExpr, Rec.Binary<BoolExpr> permits And, Or {}
    record And(BoolExpr left, BoolExpr right) implements Bin {
        @Override
        public And withChildren(BoolExpr left, BoolExpr right) {
            return new And(left, right);
        }
    }
    record Or(BoolExpr left, BoolExpr right) implements Bin {
        @Override
        public Or withChildren(BoolExpr left, BoolExpr right) {
            return new Or(left, right);
        }
    }
    // more to follow
}
```
As we used appropriate `Rec` interfaces in the definition,
we can use `Query.all` to check if an expression contains disjunction or double negation.
```java
    default boolean hasDoubleNot() {
        return Query.all(this).filter(e -> e instanceof Not(Not(var unused))).count() > 0;
    }

    default boolean hasOr() {
        return Query.all(this).filter(e -> e instanceof Or).count() > 0;
    }
```
In the case of double negation, 
a nested record pattern helps check included expressions succinctly.

Removing double negation and disjunction is tricky
because removing disjunction might introduce double negation in a nested position.
For example,
when transforming $\lnot true \lor false$ the result of eliminating disjunction according to de Morgan's laws is $\lnot(\lnot\lnot true \land \lnot false)$.

To eliminate all occurrences of double negation and disjunction, 
we could perform two traversals: the first one eliminating disjunction and the second one eliminating double negation.
The following definition achieves the same result with a single traversal.
```java
    public static BoolExpr boolExpr(BoolExpr be) {
        return Transform.all(be, Transform.of(
                Simpler::withoutDoubleNot,
                Simpler::withoutOr, // may introduce double negation on grandchildren
                Transform.of(Simpler::withoutDoubleNot).<BoolExpr>atChildren().atChildren()
        ));
    }
```
This implementation performs a cleanup step after eliminating disjunction during a single traversal.
The cleanup step uses the method `atChildren` twice to descend to the grandchildren of the transformed expression.
In front of the first call of `atChildren` we have to provide a hint to the type checker.
The method `atChildren` is provided by the generalized implementation of `Transform<C>` and is defined as follows.
```java
    default <P extends Has<P, C>> Transform<P> atChildren() {
        return parent -> Transform.children(parent, this);
    }
```
We can use this method with implementations of `Rec<C>` like `BoolExpr` because `Rec` extends the more general interface `Has`.

For the sake of completeness, here are the definitions of `withoutDoubleNot` and `withoutOr`.
```java
    private static BoolExpr withoutDoubleNot(BoolExpr be) {
        return switch (be) {
            case BoolExpr.Not(BoolExpr.Not(var b)) -> b;
            default                                -> be;
        };
    }

    private static BoolExpr withoutOr(BoolExpr be) {
        return switch (be) {
            case BoolExpr.Or(var l, var r) ->
                new BoolExpr.Not(new BoolExpr.And(new BoolExpr.Not(l), new BoolExpr.Not(r)));
            default -> be;
        };
    }
```
Like the previous building blocks for complex transformations 
they are not recursive and use a single case when no transformation is performed.