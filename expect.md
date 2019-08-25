# Expect assertions

The @{Expect} class implements a unidirectional single path [compute graph](https://en.wikipedia.org/wiki/Graph_(abstract_data_type)) and can be viewed as a form of [assertion definition language](https://en.wikipedia.org/wiki/Assertion_definition_language). It provides methods that are easy to use and fast to declare as long as the subject has a clearly defined structure.

Assertions can be described as [premises](https://en.wikipedia.org/wiki/Premise) that must evaluate to a true state. The outcome of a successive set of test can be viewed as a sequence of statements that are conjoined together with an `and`. Because of the [logical conjunction](https://en.wikipedia.org/wiki/Logical_conjunction), the first [falsy](https://en.wiktionary.org/wiki/falsy) in the sequence will then imply that any further assertions can be dismissed. This is the default case.

In some cases it is only necessary that one of a few tests has a true state. Because of the [logical disjunction](https://en.wikipedia.org/wiki/Logical_disjunction), the first [truthy](https://en.wiktionary.org/wiki/truthy) in the sequence will then imply that any further tests can be dismissed. This is what happens when several assertions are run in sequence, and each fail hard.

*NOTE*: It is not clear how the [logical connectives](https://en.wikipedia.org/wiki/Logical_connective) should be set for a logical disjunction of assertions.

## Usage

### <a id="pick">Pick</a>

This is delayed actions to chose one of several returned values. The numbered versions will only return a single value, but the generalized pick method @{expect:pick}.

### <a id="transform">Transform</a>

This is delayed actions to somehow transform a value. The delayed action will return the same value, but somehow transformed.

### <a id="condition">Condition</a>

This is delayed actions to compare the values. The delayed action will return a boolean value.
