## Overview

Feature                                 | [Fluture][1]       | [data.task][2]     | [Ramda Fantasy][3] | [LazyEither][7]
----------------------------------------|--------------------|--------------------|--------------------|-----------------
[Parallel Apply](#parallel-apply)       | :white_check_mark: | :x:                | :white_check_mark: | :white_check_mark:
[Cleanup handler](#cleanup-handler)     | :x:                | :white_check_mark: | :x:                | :x:
[Nice errors](#nice-errors)             | :white_check_mark: | :x:                | :x:                | :x:
[Async utilities](#async-utilities)     | :white_check_mark: | :white_check_mark: <sup>separate</sup> | :x: | :x:
[Throw safety](#throw-safety)           | :x:                | :x:                | :white_check_mark: | :x:
[Elegant Pipelines](#elegant-pipelines) | :white_check_mark: | :x:                | :x:                | :white_check_mark:
[High performance](#performance)        | :white_check_mark: | :white_check_mark: | :x:                | :x:

## Features

### Parallel apply

This is a subtle difference between the implementations of `.ap()` across the different libraries. Most implementations take advantage of the independent nature of both Future's involved in an apply, by running them in parallel. Data.task, however, implements `ap` in terms of `chain`, forcing the two to run in sequence. This has as a consequence that abstractions like [`R.commute`][5] don't work as expected when used with data.task. A [pull request][6] to resolve this issue is pending (at the time of writing).

### Cleanup handler

Data.task can be constructed with an extra parameter, which expects a function. The function is passed down the chain and exposed as `cleanup` on the Task instances.

### Nice errors

Neither data.task nor Ramda Fantasy perform any kind of type-checking on arguments passed. This often leads to very difficult to understand error messages. Fluture was created to lift that pain:

```txt
> Task.of('world').chain(thing => `Hello ${thing}!`).fork(console.error, console.log)
TypeError: f(...).fork is not a function
    at data.task/lib/task.js:117:19
    at data.task/lib/task.js:58:12
    at Task.fork (data.task/lib/task.js:114:12)

> RamdaFuture.of('world').chain(thing => `Hello ${thing}!`).fork(console.error, console.log)
[TypeError: f(...).fork is not a function]

> Fluture.of('world').chain(thing => `Hello ${thing}!`).fork(console.error, console.log)
TypeError: Future#chain expects the function its given to return a Future
  Actual: "Hello world!"
  From calling: thing => `Hello ${thing}!`
  With: "world"
    at check$chain$f (fluture/fluture.js:103:29)
    at Future$chain$res (fluture/fluture.js:229:9)
    at Object.Future$of$fork [as _f] (fluture/fluture.js:214:7)
    at Object.Future$chain$fork [as _f] (fluture/fluture.js:227:13)
    at Object.Future$fork [as fork] (fluture/fluture.js:220:10)
```

### Async utilities

Ramda Fantasy only has Future.cache(). Data.task can be installed with [control.async][4] to gain async control utilities. Fluture comes bundled with async control utilities.

### Throw safety

Ramda Fantasy prevents thrown errors from ever breaking out. When an error is thrown within one of the functions called by Ramda Fantasy, it ends up in the rejection branch of the Future.

### Elegant pipelines

[LazyEither][7] is a Future with a single branch (no rejection branch) which must contain an `Either`. This allows it's `fork` method (called `value`) to only be passed a single continuation for more elegant pipelines.

The same effect can be achieved in [Fluture][1] by forking the Future by means of `.fold(Left, Right).value(continuation)`.

## Performance

The results from [this benchmark](https://github.com/Avaq/Fluture/blob/develop/bench/all.js) show a significant difference between the performance of Fluture and data.task against Ramda Fantasy and LazyEither:

```txt
Fluture x 1,538,076 ops/sec ±0.23% (94 runs sampled)
data.task x 1,406,959 ops/sec ±0.65% (91 runs sampled)
Ramda Fantasy x 356,013 ops/sec ±0.55% (93 runs sampled)
LazyEither x 258,734 ops/sec ±0.63% (94 runs sampled)
```

[1]:  https://github.com/Avaq/Fluture
[2]:  https://github.com/folktale/data.task
[3]:  https://github.com/ramda/ramda-fantasy
[4]:  https://github.com/folktale/control.async
[5]:  http://ramdajs.com/docs/#commute
[6]:  https://github.com/folktale/data.task/pull/32
[7]:  https://github.com/Risto-Stevcev/lazy-either