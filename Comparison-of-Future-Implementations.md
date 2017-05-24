## Overview

Feature                         | [Fluture][] | [Folktale][] | [Ramda Fantasy][] | [FunTask][]
--------------------------------|-------------|--------------|-------------------|-------------
Cancellation                    | **✔**       | **✔**        | :x:               | **✔**
Stack safety                    | **✔**       | :x:          | :x:               | :x:
Continuation guarding           | **✔**       | **✔**        | :x:               | **✔**
Resource management             | **✔**       | **✔**        | :x:               | :x:
Nice errors                     | **✔**       | :x:          | :x:               | :x:
High performance                | **✔**       | **✔**        | :x:               | :x:
Automatic exception catching    | :x:         | :x:          | :x:               | **✔**
Automatic caching               | :x:         | **✔**        | :x:               | :x:

[Fluture]: #fluture
[Folktale]: #folktale
[Ramda Fantasy]: #ramda-fantasy
[FunTask]: #funtask

## [Fluture](https://github.com/fluture-js/Fluture)

I'll first establish a list of things that Fluture does and doesn't do, as a
basis for my comparison to other libraries. It is my intention to keep this list
updated with features that other libraries implement, as well as the ones that
Fluture does. If you notice a discrepancy, feel free to [report it][issue].

You may also be interested to see a more practical comparison. This exists
in the form of the [async problem][].

**✔** Cancellation - Fluture allows running computations to be canceled. These
      computations can abort whatever they were doing, clearing the event loop
      and memory. Fluture automatically cancels computations which are no longer
      necessary, like the loser of a [`Future.race`][race].      

**✔** Stack safety - Fluture interprets the lazy computation with constant stack
      usage which means that no matter how big your computation might get it
      memory, running it will never cause it to blow the stack.

**✔** Continuation guarding - When a computation attempts to settle multiple
      times, Fluture ignores it automatically. A computation can only ever
      resolve once.

**✔** Resource management - [`Future.hook`][hook] allows for resources to be
      safely disposed after use, and it ties in with cancellation to ensure
      resources are also disposed when the computation is canceled.

**✔** Nice errors - Fluture performs type-checking of almost all user input, in
      order to ensure that any mistake is quickly discovered through an
      informative error message:
      
      ```js
      Future.of('world').chain(thing => `Hello ${thing}!`).value(console.log)
      ```
      
      ```text
      TypeError: Future#chain expects the function its given to return a Future.
        Actual: "Hello world!" :: String
        From calling: thing => `Hello ${thing}!`
        With: "world"
      ```

**✔** High performance - Despite being lazy, supporting cancellation, and
      performing type-checking, Fluture's Futures perform twice as good as
      native Promises (and about half as good as some to the best performing
      asynchronous libraries, such as [Bluebird][] and [Creed][]).

:x:   Automatic exception catching - Fluture does not provide a way for
      exceptions to be automatically caught, instead they are allowed to flow
      into global exception handlers such as Node's
      `process.on('uncaughtException')`.
      
:x:   Automatic caching - Futures will re-run their computation every time they
      are forked, unless the Future is cached using [`Future.cache`][cache]

[issue]: https://github.com/fluture-js/Fluture/issues/new 
[hook]: https://github.com/fluture-js/Fluture#hook
[race]: https://github.com/fluture-js/Fluture#race
[cache]: https://github.com/fluture-js/Fluture#cache
[Bluebird]: http://bluebirdjs.com
[Creed]: https://github.com/briancavalier/creed
[async problem]: https://github.com/plaid/async-problem

## [Folktale](https://origamitower.github.io/folktale/en/folktale.data.task.html)

**✔** Cancellation - When you `run` a Folktale Task, it gives you back a
      TaskExecution on which one may call `cancel`, which triggers the
      cancellation handlers on the original Task to be called.

:x:   Stack safety - Folktale Task and Future both use function composition
      as the basis for transformations. Every time you transform the structure,
      its rejection, resolution, and cancellation handlers will have higher
      stack usage.

**✔** Continuation guarding - When a computation attempts to settle multiple
      times, Folktale throws an Error. This differs from Fluture, which ignores
      multiple rejections/resolutions. Folktale does guard against it, but moves
      the responsibility of stopping it from happening to its users. This can be
      good, because it may lead to a user catching a bug they wouldn't otherwise
      have noticed. Solving the bug would almost always involve implementing the
      same pattern though, which Fluture has included by default.

**✔** Resource management - Folktale TaskExecution allows for the registration
      of cleanup handlers. When a Folktale Task is rejected, resolved, or
      canceled, it runs all the cleanup handlers.

:x:   Nice errors - Folktale Tasks fail with weird error messages if the user
      makes a mistake:
      
      ```js
      data.task.of('world').chain(thing => `Hello ${thing}!`).run()
      ```
      
      ```text
      TypeError: transformation(...).run is not a function
      ```
      
      That said, they have plans to move to TypeScript, which should prevent
      some of these mistakes from ever being made.

:x:   Automatic exception catching - Same approach as [Fluture][].

:x:   High performance - Folktale tasks are roughly three times slower than
      native Promises, and therefore roughly six times slower than [Fluture][].

**✔** Automatic caching - When a Folktale task is `run`, the returned
      TaskExecution automatically caches the result for you, so that multiple
      conversions to Folktale Future or Promise yield the same result without
      having to run the computation again.

## [Ramda Fantasy](https://github.com/ramda/ramda-fantasy/blob/master/docs/Future.md)

:x:   Cancellation - Ramda Futures cannot be canceled.

:x:   Stack safety - Same approach as [Folktale][].

:x:   Continuation guarding - When a Ramda Future is resolved multiple times,
      its transformations and completion handlers are called multiple times as
      well, possibly leading to unexpected results.

:x:   Resource management - Ramda Fantasy provides no mechanisms for resource disposal.

:x:   Nice errors - Same approach as [Folktale][].

:x:   High performance - About three times slower than [Fluture][].

:x:   Automatic exception catching - Ramda Fantasy *does* catch exceptions, but
      it does so even if you don't want it to. This is not a good thing, as
      documented by [this section on error handling][wiki:errors].

:x:   Automatic caching - Same approach as [Fluture][].

[wiki:errors]: https://github.com/fluture-js/Fluture/wiki/Comparison-to-Promises#error-handling

## [FunTask](https://github.com/rpominov/fun-task)

**✔** Cancellation - Same approach as [Fluture][].

:x:   Stack safety - Same approach as [Folktale][].

**✔** Continuation guarding - Same approach as [Fluture][].

:x:   Resource management - Same approach as [Ramda Fantasy][].

:x:   Nice errors - Same approach as [Folktale][].

:x:   High performance - About ten times slower than [Fluture][].

**✔** Automatic exception catching - FunTask can catch thrown errors for you,
      and separates them to a third branch. This allows users to handle bugs
      gracefully, and separately from expected failures.

:x:   Automatic caching - Same approach as [Fluture][].
