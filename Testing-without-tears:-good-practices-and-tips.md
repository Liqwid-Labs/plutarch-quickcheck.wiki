# What is this about?

QuickCheck, and property testing in general, are a quagmire of bad documentation and folklore. A lot of what material exists on the topic of either, or both, is old, vague, overly-general or straight-up wrong, sometimes at the same time. This makes it difficult for newcomers to understand how to use the tools provided, or leads to common errors that lead to frustration or bad test quality. While `plutarch-quickcheck` aims to make the more tedious parts of this invisible, there are many such issues that we _cannot_ do for our users.

To remedy this, we have created this list. It contains a mixture of how-tos and best practices, alongside warnings; our goal is to reduce friction and learning curves, while helping our users avoid common pitfalls. We also give a collection of time-saving tips and tricks to help get good tests faster.

# The suggestions, tips and tricks

## Be careful of `suchThat` and `suchThatMap`

The following functions are provided by QuickCheck for the purpose of producing values in the `Gen` monad subject to constraints:

```haskell
suchThat :: forall (a :: Type) . Gen a -> (a -> Bool) -> Gen a

suchThatMap :: forall (a :: Type) (b :: Type) . Gen a -> (a -> Maybe b) -> Gen b
```

Both of these are implemented in a rather naive way by QuickCheck:

1. Generate a random `a` using the provided generator.
2. Attempt to apply the predicate (for `suchThat`) or Kleisli arrow (for `suchThatMap`).
3. If successful, return the generated value (for `suchThat`) or the result (for `suchThatMap`); otherwise, go back to 1 and retry.

Notably, there is absolutely no retry limit or timeout. What this means is that if the predicate or Kleisli arrow fail often (or even _always_, such as due to an implementation mistake), it can make generators run for a long time or possibly forever, without even indicating what might be wrong or why. Furthermore, QuickCheck doesn't (and indeed, _can't_) be any smarter than that, as this would require being able to inspect the provenance of the predicate or Kleisli arrow and force the generator to act accordingly, neither of which QuickCheck presently even _attempts_.

Thus, you should avoid using either of these functions whenever possible. There _are_ two cases where their use is justifiable:

1. When you know that the predicate is very likely to succeed; or
2. When you need to use a smart constructor, and can provide the variety of input required, but don't want to use something like `fromJust`.

Additionally, for certain common types, you can use a [modifier](https://github.com/Liqwid-Labs/plutarch-quickcheck/wiki/Testing-without-tears:-good-practices-and-tips#use-modifiers) instead of these functions; in those cases, such issues are handled for you.

## Use modifiers

QuickCheck has an entire [module](https://hackage.haskell.org/package/QuickCheck-2.14.2/docs/Test-QuickCheck-Modifiers.html) of _modifiers_: newtypes whose only purpose is to provide the ability to generate (and shrink) restricted subsets of the values of the type being wrapped. Some notable examples (whose names largely speak for themselves) include:

* `Positive`, `Negative`, `NonZero`, `NonNegative` and `NonPositive` for numeric types;
* `NonEmptyList`, `SortedList` and `InfiniteList` for lists; and
* `ASCIIString`, `UnicodeString` and `PrintableString` for `String`s.

Other packages (including [`plutarch-quickcheck`](https://github.com/Liqwid-Labs/plutarch-quickcheck/blob/main/src/Test/Tasty/Plutarch/Instances.hs#L93)) may also define their own. These allow you more control over your generators with minimal fuss, while avoiding any issues with `suchThat` and `suchThatMap`. This is _particularly_ important for shrinkers, as getting this right can be a bit tedious.

Using a modifier to generate a value can be done in several ways:

```haskell
-- Usually helps to add a type signature
Positive (ix :: Int) <- arbitrary
-- Can also be done with TypeApplications
Positive ix <- arbitrary @Int
-- Or using an 'unwrapper'
ix :: Int <- getPositive <$> arbitrary
-- Or using an 'unwrapper' and TypeApplications
ix <- getPositive <$> arbitrary @Int
```

Likewise, shrinking a value can also be done in several ways:

```haskell
-- No need for a signature, the argument has you covered
Positive ix' <- shrink . Positive $ ix
-- You can also use an 'unwrapper' if you want
-- You need the parentheses due to precedence
ix' <- getPositive <$> (shrink . Positive $ ix)
-- If you really hate parens, you can do this too
ix' <- fmap getPositive . shrink . Positive $ ix
```

## Take extra care with recursive data type generators

Consider the following example of a [2-3 tree](https://en.wikipedia.org/wiki/2%E2%80%933_tree):

```haskell
data TwoThree (a :: Type) = 
   Leaf a |
   Two a (TwoThree a) (TwoThree a) |
   Three a a (TwoThree a) (TwoThree a) (TwoThree a)
```

A naive attempt at writing a generator for this data type is below. We elide the issue of the tree needing to be ordered or balanced here; this is a [whole separate concern](https://www.cs.tufts.edu/comp/150FP/archive/john-hughes/beginners-luck.pdf).

```haskell
genTwoThree :: Gen a -> Gen (TwoThree a)
genTwoThree gen = oneof [Leaf <$> gen, 
                         Two <$> gen <*> genTwoThree gen <*> genTwoThree gen,
                         Three <$> gen <*> gen <*> genTwoThree gen <*> genTwoThree gen <*> genTwoThree gen
                        ]
```

This definition has a subtle, but major, problem: because generators are probabilistic, and each possibility in `oneof` is equally likely, you are statistically _more_ likely to keep generating forever than to stop! More precisely, there is absolutely no limit to how 'deep' the generator can recurse when constructing `TwoThree` subtrees: thus, the most likely possibility is that the generator will either create absolutely huge inputs (consuming a tonne of memory) or never finish at all (until the OS's OOM killer ends the test). This is not a theoretical problem: there are [published libraries](https://hackage.haskell.org/package/generic-arbitrary) which make this mistake!

To avoid this, you can make use of _sizing_. This is an additional parameter stored by the `Gen` monad which is meant to represent 'how large' a value to produce. We can then force the size to shrink every time we recurse, ensuring we eventually hit a non-recursive case and stop. In this case, you want to write something like so:

```haskell
genTwoThree :: Gen a -> Gen (TwoThree a)
genTwoThree gen = sized go
   where
      go :: Int -> Gen (TwoThree a)
      go size
         | size <= 0 = Leaf <$> gen
         | otherwise = oneof [Leaf <$> gen,
                              Two <$> gen <*> 
                                      (scale (`quot` 2) . genTwoThree $ gen) <*>
                                      (scale (`quot` 2) . genTwoThree $ gen),
                              Three <$> gen <*>
                                        gen <*> 
                                        (scale (`quot` 2) . genTwoThree $ gen) <*>
                                        (scale (`quot` 2) . genTwoThree $ gen) <*>
                                        (scale (`quot` 2) . genTwoThree $ gen)
```

By using this combination of `sized` and `scale`, and reducing the size at every recursive step, we ensure that we stop generating eventually (and reasonably quickly). Furthermore, this interacts well with sizing: if we want deeper trees, we can increase the size; if we want shallower ones, we can decrease it.

## Tell QuickCheck to run (many) more tests

By default (unless coverage is being used), QuickCheck (and by extension, `tasty-quickcheck`) will run only 100 tests for any property. This is a relatively small (and in most cases, _uselessly_ small) number: if your property is even slightly interesting, or the input type even slightly large, this will probably pass due to false negatives (namely, not finding any counterexamples even though they exist). This is the worst kind of failure: you think everything is fine, but it's actually not. While property-based testing is inherently probabilistic (which means there is _always_ a small chance of false negatives catching you out), this is a significant, and unnecessary, pitfall.

Fortunately, `plutarch-quickcheck` uses coverage automatically for conditional properties (that is, the ones defined with `classifiedProperty`); however, for universal properties (that is, those defined with `peqProperty`), this default still holds. The reason we have left it this way (instead of manually forcing the number upward) is because it's not possible for us in general to determine how many tests would be 'a good number'. Thus, if you have any universal properties in your test suite, you need to raise this number manually. The easiest way to do this is using `adjustOption`:

```haskell
defaultMain . testGroup $ [adjustOption go . testProperty "Some universal property" $ myProp]
   where
       go :: QuickCheckTests -> QuickCheckTests
       go = min 10_000
```

We observe a few things in this example:

* You can change the number of tests you run for individual properties. If you want to do multiple properties at once, this is also possible: simply apply it to their parent `TestTree` (from `testGroup`, for example).
* `QuickCheckTests` has a `Num` instance, allowing you to use numerical syntax to say how many tests you want.
* `adjustOption` (together with `min`) allows you to set a _minimum_ number of tests to run for a property, but still allows that number to be increased if someone wants (using the command line for `tasty`, for example).

This leaves the question of 'how many tests are enough?'. This is difficult to answer in general: it depends on how many possible values the type of your inputs to the property is, how long tests take to run, and how much certainty you want to have that you haven't missed any obvious cases. A general rule of thumb is this: _run as many tests as you can afford_. A good starting point is anything between 10,000 and 100,000; if you find that the tests take too long, feel free to decrease this number. Likewise, if your input values come from a type with a small cardinality, feel free to substitute 'anything between 10,000 and 100,000' with 'between 2 and 4 times the cardinality of the input type'; this way, you can be fairly confident that you cover all cases, even if you get unlucky that day. 

## Use the `Alternative` interface for shrinkers, especially `guard`

A QuickCheck shrinker has the type `a -> [a]`. In this case, it represents the Kleisli endomorphism arrow in the non-determinism effect; stated more simply, this is a computation that non-deterministically produces a 'smaller' or 'simpler' `a` based on a 'larger' or 'more complicated' `a`. Since we are using the list monad (for non-determinism), we have access to its API; in particular, lists are an instance of `Alternative`, which provides us with the following function:

```haskell
-- Similar to how it's defined in Control.Applicative
guard :: forall (f :: Type -> Type) . (Alternative f) => Bool -> f ()
guard cond = if cond then pure () else empty
```

Essentially, given a `Bool`, if it evaluates to `True`, we continue the computation; otherwise, we stop and give `empty`; in the case of the list monad, this essentially says 'cut off this branch of non-determinism unless the condition holds'. We can use this for shrinkers to ensure that we don't shrink in ways we don't like: for instance, suppose we wanted a shrinker for `Int` that wouldn't shrink to values below 5. We can define them as follows:

```haskell
shrinkFivePlus :: Int -> [Int]
shrinkFivePlus x = do
    x' <- shrink x
    guard (x' >= 5)
    pure x'
```

This is quite convenient in itself; furthermore, `guard cond1 *> guard cond1 = guard (cond1 && cond2)`, so you can have multiple `guard`s for multiple conditions instead of having to 'bundle' them. `Alternative` also provides other APIs that can be useful for shrinkers in specific cases (such as `asum`), but `guard` is convenient and useful even in simple cases.

## Define `Universe` and `Finite` with `Generic`

To define a property using `classifiedProperty`, you need to provide a type corresponding to 'cases' or 'partitions' of the input values. To be usable, this type must be an instance of each of these type classes:

* `Eq`
* `Show`
* `Universe`
* `Finite`

The first two pose few problems, as they can be `stock` derived; the second two, however, are quite mechanical to define, and need to be written manually. We can use `Generic`-based derivations to do this with considerably less code:

```haskell
data MyCases = Case1 | Case2 | Case3 | Case4 | Case5
   deriving stock (Eq, Show, Generic)
   deriving anyclass (Universe, Finite)
```

It is worth noting that, in general, `Generic`-based type class derivations are bad: they have bad compile-time performance, bad (and largely inscrutable) _run_time performance, leak internals and make it difficult to see what exact code they generate. In this case, however, none of these are significant issues: performance costs relative the CEK machine evaluating PlutusCore are insignificant, there are no real internals _to_ leak, and the code that is generated here is 100% predictable. If you need to write a lot of conditional properties, this can save considerable time.

## Use `IsList` and `IsString` to help write generators

In Haskell, there are many 'is basically a list but better' types (such as `Vector`, `ByteString`, and so on), as well as 'is basically a `String` but better' types (such as the various flavours of `Text`). These frequently lack instances of QuickCheck type classes, and thus, generators and shrinkers. While [you could obtain these](https://hackage.haskell.org/package/quickcheck-instances), for more obscure cases, they might not exist at all. However, in many cases, they implement `IsList` or `IsString` (and sometimes, even both): you can use these to help you define generators and shrinkers. For example, we could use the `IsList` instance for `ByteString` to define a generator and shrinker:

```haskell
import GHC.Exts (fromList, toList)

genByteString :: Gen ByteString
genByteString = fromList <$> arbitrary

shrinkByteString :: ByteString -> [ByteString]
shrinkByteString = fmap fromList . shrink . toList
```

## Pre-emptively solve encoding problems

When using `tasty-quickcheck`, especially in a Nix shell, you can run into encoding issues, which will cause your tests to fail. To avoid this, you want to define your `main` as follows:

```haskell
import GHC.IO.Encoding (setLocaleEncoding, utf8)
import Test.Tasty (defaultMain, testGroup)

main :: IO ()
main = do
    setLocaleEncoding utf8
    defaultMain . testGroup "My tests" $ [ 
        -- tests go here
        ]
```

This will ensure that, whatever the settings, such issues do not arise.

## Define good `ghc-options` for testing

To get maximum performance out of your property tests, you want the following settings in the `ghc-options` for your tests:

```
ghc-options: -O2 -threaded -rtsopts -with-rtsopts=-N
```

This ensures that the property tests will run in parallel, and use as much parallelism as possible. We recommend putting this in a `common` stanza, which you then `import` into every `test-suite` stanza to avoid having to repeat yourself.

## Ensure that you get good test output

By default, `cabal new-test` produces minimal output: on success, you will not see anything other than the tests having all passed. Furthermore, colourized output will not be used at all. Usually, we want to have as much feedback as possible: even on success, you want to know how many tests were run for each property, what the distribution of cases is for conditional properties, and how long it took. Furthermore, you want progress indication even if all your tests pass.

To ensure this, you want to set the tests to run in direct mode. This can be done in one of two ways:

* Set `test-show-details: direct` in your `cabal.project` file (recommended); or
* Pass `--test-show-details=direct` to `cabal new-test`.

We recommend the first as it means you never have to remember to do this from that point onward. The only time when you _don't_ want direct mode is possibly in unattended cases (such as CI) to reduce the amount of IO being performed; in that case, it's easier to request `--test-show-detail=failures` directly.

## Use `tasty-expected-failure` to mark tests that should fail

Sometimes, it can be useful to mark tests as expected failures: usually, this is for in-progress work for test-driven development. This is done with [`tasty-expected-failure`](https://hackage.haskell.org/package/tasty-expected-failure-0.12.3/docs/Test-Tasty-ExpectedFailure.html).