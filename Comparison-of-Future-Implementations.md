## Outdated

:warning: *This wiki page was useful back when Fluture was created, and there were several implementations out there.* The contents on this page are still true, but not as relevant any more, for the following reasons:

- Ramda Fantasy has been discontinued.
- Folktale's implementation is diverging.
- FunTask's author helped integrate its features into Fluture.

The new alternatives to Fluture that have been called into existence differ in fundamental ways, and it doesn't make as much sense to compare them like the table below does. Even Folktale already balances on this line.

Some new alternatives:

- [TaskEither](https://github.com/gcanti/fp-ts/blob/master/docs/modules/TaskEither.ts.md) from the `fp-ts` module.
- [QIO](https://github.com/tusharmath/qio).
- [WaveGuide](https://github.com/rzeigler/waveguide).
- [Effect-TS](https://github.com/Matechs-Garage/effect-ts).
- [ForgeFX](https://github.com/briancavalier/forgefx).

-------

## Overview

This is a table of the most popular Future-like libraries and the things they do
and don't do. It is my intention to keep this list updated with features that
other libraries implement, as well as the ones that Fluture does. If you notice
a discrepancy, feel free to [report it][issue].

You may also be interested to see a more practical comparison. This exists
in the form of the [async problem][].

Feature                         | [Fluture][] | [Folktale][] | [FunTask][] | [Ramda Fantasy][]
--------------------------------|-------------|--------------|-------------|-------------------
Cancellation                    | **✔**       | **✔**        | **✔**       | :x:
Stack safety                    | **✔**       | :x:          | :x:         | :x:
Continuation guarding           | **✔**       | **✔**        | **✔**       | :x:
Resource management             | **✔**       | **✔**        | :x:         | :x:
Nice errors                     | **✔**       | :x:          | :x:         | :x:
High performance                | **✔**       | :x:          | :x:         | :x:
Automatic exception catching    | **✔**       | :x:          | **✔**       | :x:
Automatic caching               | :x:         | **✔**        | :x:         | :x:

[Fluture]: #fluture
[Folktale]: #folktale
[Ramda Fantasy]: #ramda-fantasy
[FunTask]: #funtask



## [Fluture](https://github.com/fluture-js/Fluture)

#### **✔** Cancellation

Fluture allows running computations to be canceled. These computations can abort
whatever they were doing, clearing the event loop and memory. Fluture
automatically cancels computations which are no longer necessary, like the loser
of a [`Future.race`][race].

#### **✔** Stack safety

Fluture interprets the lazy computation with constant stack usage which means
that no matter how big your computation might get it memory, running it will
never cause it to blow the stack.

#### **✔** Continuation guarding

When a computation attempts to settle multiple times, Fluture ignores it
automatically. A computation can only ever resolve once.

#### **✔** Resource management

[`Future.hook`][hook] allows for resources to be safely disposed after use, and
it ties in with cancellation to ensure resources are also disposed when the
computation is canceled.

#### **✔** Nice errors

Fluture performs type-checking of almost all user input, in order to ensure that
any mistake is quickly discovered through an informative error message:

```js
Future.of('world').chain(thing => `Hello ${thing}!`).value(console.log)
```

```text
TypeError: Future#chain expects the function it's given to return a Future.
  Actual: "Hello world!" :: String
  From calling: thing => `Hello ${thing}!`
  With: "world"
```

#### **✔** High performance

Despite being lazy, supporting cancellation, and performing type-checking,
Fluture's Futures perform roughly twice as well as native Promises (and about
half as well as some to the best performing asynchronous libraries, such as
[Bluebird][] and [Creed][]).

#### **✔** Automatic exception catching

As of version 9.0.0, Fluture provides `forkCatch` to allow exceptions to be
handled. The original `fork` function still causes exceptions to be thrown.

#### :x: Automatic caching

Futures will re-run their computation every time they are forked, unless the
Future is cached using [`Future.cache`][cache].

[issue]: https://github.com/fluture-js/Fluture/issues/new
[hook]: https://github.com/fluture-js/Fluture#hook
[race]: https://github.com/fluture-js/Fluture#race
[cache]: https://github.com/fluture-js/Fluture#cache
[Bluebird]: http://bluebirdjs.com
[Creed]: https://github.com/briancavalier/creed
[async problem]: https://github.com/plaid/async-problem



## [Folktale](https://folktale.origamitower.com/api/v2.3.0/en/folktale.concurrency.task.html)

#### **✔** Cancellation

When you `run` a Folktale Task, it gives you back a TaskExecution on which one
may call `cancel`, which triggers the cancellation handlers on the original Task
to be called.

#### :x: Stack safety

Folktale's Tasks and Futures use function composition as the basis for
transformations. Every time you transform the structure, its rejection,
resolution, and cancellation handlers will have higher stack usage, putting the
user in potential danger to Stack Overflow Exceptions.

#### **✔** Continuation guarding

When a computation attempts to settle multiple times, Folktale throws an Error.
This differs from Fluture, which ignores multiple rejections/resolutions.
Folktale does guard against it, but moves the responsibility of stopping it from
happening to its users. This can be good, because it may lead to a user catching
a bug they wouldn't otherwise have noticed. Solving the bug would almost always
involve implementing the same pattern though, which Fluture has included by default.

#### **✔** Resource management

Folktale TaskExecution allows for the registration of cleanup handlers. When a
Folktale Task is rejected, resolved, or canceled, it runs all the cleanup handlers.

#### :x: Nice errors

Folktale Tasks fail with weird error messages if the user makes a mistake:

```js
data.task.of('world').chain(thing => `Hello ${thing}!`).run()
```

```text
TypeError: transformation(...).run is not a function
```

That said, they have plans to move to TypeScript, which should prevent
some of these mistakes from ever being made.

#### :x: Automatic exception catching

Same approach as [Fluture][].

#### :x: High performance

Folktale tasks are roughly three times as slow as native Promises, and roughly
six times as slow as [Fluture][].

#### **✔** Automatic caching

When a Folktale task is `run`, the returned TaskExecution automatically caches
the result for you, so that multiple conversions to Folktale Future or Promise
yield the same result without having to run the computation again.



## [FunTask](https://github.com/rpominov/fun-task)

#### **✔** Cancellation

Same approach as [Fluture][].

#### :x: Stack safety

Same approach as [Folktale][].

#### **✔** Continuation guarding

Same approach as [Fluture][].

#### :x: Resource management

FunTask provides no mechanisms for resource disposal.

#### :x: Nice errors

Same approach as [Folktale][].

#### :x: High performance

About ten times as slow as [Fluture][].

#### **✔** Automatic exception catching

FunTask can catch thrown errors for you, and separates them to a third branch.
This allows users to handle bugs gracefully, and separately from expected failures.

#### :x: Automatic caching

Same approach as [Fluture][].



## [Ramda Fantasy](https://github.com/ramda/ramda-fantasy/blob/master/docs/Future.md)

#### :x: Cancellation

Ramda Futures cannot be canceled.

#### :x: Stack safety

Same approach as [Folktale][].

#### :x: Continuation guarding

When a Ramda Future is resolved multiple times, its transformations and
completion handlers are called multiple times as well, possibly leading to
unexpected results.

#### :x: Resource management

Ramda Fantasy provides no mechanisms for resource disposal.

#### :x: Nice errors

Mistakes made by users are not detected, often leading to errors like
`f(...)._fork is not a function`. What's worse, because exceptions are
automatically caught it can happen that they end up in the rejection branch,
becoming indistinguishable from expected failures.

#### :x: High performance

About three times as slow as [Fluture][].

#### :x: Automatic exception catching

Ramda Fantasy *does* catch exceptions, but it places the Error objects in the
rejection branch of the Future. This potentially causes the type of `a` in
`Future a b` to become a mixed type like `String | Error`, leading to users
having to write weird polymorphic code. It also causes bugs to become
indistinguishable from expected failures.

#### :x: Automatic caching

Same approach as [Fluture][].
