# visualizer-samples

> [日本語の README](README.md)

**Sample programs** for the **Visualizer** family: web apps that run a program one step at a time and draw what's happening. There are samples in seven languages (JavaScript, Python, Java, C, C++, Go, and Rust), and each one opens and runs in your browser from a link.

The "try it" links in our articles load their code from here. This repository holds only the sample data. The apps themselves live in the repositories listed under [Languages and apps](#languages-and-apps).

## See it in action

If you change `b` after `b = a`, does `a` change too? It depends on the language.

| Python: two variables point to one list | Rust: ownership moves to `b`, and `a` can't be used |
|---|---|
| ![Arrows from a and b point to the same list](images/en-py-memory.png) | ![a is marked moved, and only b points to the value on the heap](images/en-rs-memory.png) |

**Try it:** [JavaScript](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F00-assign.en.json&view=memory) · [Python](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F00-assign.en.json&view=memory) · [Java](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F00-assign.en.json&view=memory) · [C](https://tntetsu.github.io/CppVisualizer/c/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fc%2F00-assign.en.json&view=memory) · [C++](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F00-assign.en.json&view=memory) · [Go](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F00-assign.en.json&view=memory) · [Rust](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F00-assign.en.json&view=memory)

1. Open a link and the code is already loaded. There's nothing to install and no account needed.
2. Press **▶ Run** to open the memory diagram.
3. Step forward and back with the buttons at the top. Switch tabs to see the same run in a different view.

Your code runs entirely in the browser and is never sent to a server.

## Samples

| File name | What it shows | Languages |
|---|---|---|
| `00-assign` | Changing `b` after `b = a` (sharing, copying, and moving) | All seven |
| `00-assign-moved` | Using `a` after it was moved (a compile error; [open](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F00-assign-moved.en.json&view=memory)) | Rust |
| `01-default-arg` | A list used as a default argument is shared between calls ([open](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F01-default-arg.en.json&view=memory)) | Python |
| `01-default-arg-none` | Use `None` and create the list inside (the fix) ([open](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F01-default-arg-none.en.json&view=memory)) | Python |
| `02-swap` | `swap` by value (no effect) and `swap` with pointers ([open](https://tntetsu.github.io/CppVisualizer/c/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fc%2F02-swap.en.json&view=memory)) | C |
| `03-plus` | String `+`, number `+`, and `int` overflow ([open](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F03-plus.en.json&view=exprtrace)) | Java |
| `04-append` | When `append` keeps sharing the underlying array and when it stops ([open](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F04-append.en.json&view=memory)) | Go |
| `04-append-full` | Limit the capacity before `append` to disconnect from the original slice ([open](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F04-append-full.en.json&view=memory)) | Go |
| `05-event-loop` | The order of sync code, promises, `await`, and `setTimeout` ([open](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F05-event-loop.en.json&view=exectrace)) | JavaScript |
| `05-event-loop-await` | Use `await` in the caller too, so it waits (the fix) ([open](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F05-event-loop-await.en.json&view=exectrace)) | JavaScript |
| `06-move` | Pass a `String` to a function (move) ([open](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F06-move.en.json&view=memory)) | Rust |
| `06-borrow` | Pass `&s` to a function (borrowing) ([open](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F06-borrow.en.json&view=memory)) | Rust |
| `06-move-error` | Use a variable after it was moved (compile error) ([open](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F06-move-error.en.json&view=memory)) | Rust |
| `07-push-back` | Use an old iterator after `push_back` (stops with an error) ([open](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F07-push-back.en.json&view=memory)) | C++ |
| `07-push-back-fixed` | Get the iterator again after `push_back` (the fix) ([open](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F07-push-back-fixed.en.json&view=memory)) | C++ |
| `08-int-div` | Integer division and remainder (negative numbers give different answers by language) ([open](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F08-int-div.en.json&view=exprtrace)) | Python |
| `08-int-div` | Integer division and remainder (negative numbers give different answers by language) ([open](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F08-int-div.en.json&view=exprtrace)) | JavaScript |
| `08-int-div` | Integer division and remainder (negative numbers give different answers by language) ([open](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F08-int-div.en.json&view=exprtrace)) | Java |
| `08-int-div` | Integer division and remainder (negative numbers give different answers by language) ([open](https://tntetsu.github.io/CppVisualizer/c/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fc%2F08-int-div.en.json&view=exprtrace)) | C |
| `08-int-div` | Integer division and remainder (negative numbers give different answers by language) ([open](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F08-int-div.en.json&view=exprtrace)) | C++ |
| `08-int-div` | Integer division and remainder (negative numbers give different answers by language) ([open](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F08-int-div.en.json&view=exprtrace)) | Go |
| `08-int-div` | Integer division and remainder (negative numbers give different answers by language) ([open](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F08-int-div.en.json&view=exprtrace)) | Rust |
| `08-odd` | Check for odd numbers with `n % 2 == 1` (fails for negative numbers in some languages) ([open](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F08-odd.en.json&view=exprtrace)) | Python |
| `08-odd` | Check for odd numbers with `n % 2 == 1` (fails for negative numbers in some languages) ([open](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F08-odd.en.json&view=exprtrace)) | Java |
| `09-grid` | A grid made with `[[0] * 3] * 3`: all three rows are the same list ([open](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F09-grid.en.json&view=memory)) | Python |
| `09-grid-fixed` | Build each row with a comprehension so the rows are separate lists ([open](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F09-grid-fixed.en.json&view=memory)) | Python |
| `10-defer` | When deferred calls run, and in what order ([open](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F10-defer.en.json&view=lifetime)) | Go |
| `10-defer-loop` | `defer` inside a loop (nothing runs until the function ends) ([open](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F10-defer-loop.en.json&view=lifetime)) | Go |
| `10-defer-loop-fixed` | `defer` in a function of its own, once per iteration ([open](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F10-defer-loop-fixed.en.json&view=lifetime)) | Go |
| `11-this` | `this` in a method taken out of its object ([open](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F11-this.en.json&view=state)) | JavaScript |
| `11-this-fixed` | keeping `this` with an arrow function or `bind` ([open](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F11-this-fixed.en.json&view=state)) | JavaScript |
| `12-string` | strings with `==` and `equals` ([open](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F12-string.en.json&view=memory)) | Java |
| `12-integer` | `Integer`s with `==` and `equals` (127 and 128) ([open](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F12-integer.en.json&view=memory)) | Java |
| `13-array` | the order array `map` and `filter` run in ([open](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F13-array.en.json&view=exectrace)) | JavaScript |
| `13-lazy` | the order iterator `map` and `filter` run in ([open](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F13-lazy.en.json&view=exectrace)) | JavaScript |
| `13-lazy` | the order `map` and `filter` run in (lazy evaluation) ([open](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F13-lazy.en.json&view=exectrace)) | Python |
| `13-lazy` | the order `map` and `filter` run in (lazy evaluation) ([open](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F13-lazy.en.json&view=exectrace)) | Java |
| `13-lazy` | the order `map` and `filter` run in (lazy evaluation) ([open](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F13-lazy.en.json&view=exectrace)) | Go |
| `13-lazy` | the order `map` and `filter` run in (lazy evaluation) ([open](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F13-lazy.en.json&view=exectrace)) | Rust |
| `14-bounds` | writing past the end of an array ([open](https://tntetsu.github.io/CppVisualizer/c/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fc%2F14-bounds.en.json&view=colorbox)) | C |
| `14-bounds-fixed` | staying inside the array ([open](https://tntetsu.github.io/CppVisualizer/c/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fc%2F14-bounds-fixed.en.json&view=colorbox)) | C |
| `15-rc` | sharing with `Rc` and `RefCell` ([open](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F15-rc.en.json&view=memory)) | Rust |
| `15-panic` | calling `borrow_mut` while borrowed ([open](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F15-panic.en.json&view=memory)) | Rust |
| `15-fixed` | giving the borrow back first ([open](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F15-fixed.en.json&view=memory)) | Rust |
| `16-closure` | closures created in a loop ([open](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F16-closure.en.json&view=state)) | Python |
| `16-closure-fixed` | closures created in a loop (fixed with a default argument) ([open](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F16-closure-fixed.en.json&view=state)) | Python |
| `16-var` | closures created in a loop (`var`) ([open](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F16-var.en.json&view=state)) | JavaScript |
| `16-let` | closures created in a loop (`let`) ([open](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F16-let.en.json&view=state)) | JavaScript |
| `16-closure` | closures created in a loop ([open](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F16-closure.en.json&view=state)) | Go |
| `16-closure` | lambda captures `[&]` and `[=]` ([open](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F16-closure.en.json&view=state)) | C++ |
| `16-closure-error` | closures created in a loop (compile error) ([open](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F16-closure-error.en.json&view=state)) | Java |
| `16-closure` | closures created in a loop ([open](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F16-closure.en.json&view=state)) | Java |
| `17-raii` | when destructors run, and in what order ([open](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F17-raii.en.json&view=lifetime)) | C++ |
| `17-new` | `new` without `delete` ([open](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F17-new.en.json&view=lifetime)) | C++ |
| `17-unique` | letting `unique_ptr` clean up ([open](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F17-unique.en.json&view=lifetime)) | C++ |
| `18-sort` | the order `sort` puts numbers in ([open](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F18-sort.en.json&view=colorbox)) | JavaScript |
| `18-sort-fixed` | `sort` with a comparison function ([open](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F18-sort-fixed.en.json&view=state)) | JavaScript |
| `19-deadlock` | a send with no receiver (deadlock) ([open](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F19-deadlock.en.json&view=state)) | Go |
| `19-goroutine` | sending from a goroutine ([open](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F19-goroutine.en.json&view=state)) | Go |
| `19-range` | ranging over a channel that is never closed ([open](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F19-range.en.json&view=state)) | Go |
| `19-range-close` | closing the channel after the last send ([open](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F19-range-close.en.json&view=state)) | Go |
| `20-value` | `finally` runs after `return` ([open](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F20-value.en.json&view=exectrace)) | Java |
| `20-override` | `return` inside `finally` ([open](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F20-override.en.json&view=exectrace)) | Java |
| `21-lost` | a lost update between two threads ([open](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F21-lost.en.json&view=state)) | Python |
| `21-lost-lock` | preventing the lost update with a lock ([open](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F21-lost-lock.en.json&view=state)) | Python |
| `21-lost` | a lost update between two threads ([open](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F21-lost.en.json&view=state)) | Java |
| `21-lost` | a lost update between two goroutines ([open](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F21-lost.en.json&view=state)) | Go |
| `21-counter` | two threads incrementing one variable (data race) ([open](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F21-counter.en.json&view=state)) | C++ |
| `21-mutex` | incrementing under a `mutex` ([open](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F21-mutex.en.json&view=state)) | C++ |
| `21-counter-error` | two threads incrementing one variable (compile error) ([open](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F21-counter-error.en.json&view=state)) | Rust |
| `21-mutex` | sharing with `Arc` and `Mutex` ([open](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F21-mutex.en.json&view=state)) | Rust |
| `22-class-var` | a list shared through a class variable ([open](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F22-class-var.en.json&view=objgraph)) | Python |
| `22-class-var-fixed` | one list per instance ([open](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F22-class-var-fixed.en.json&view=objgraph)) | Python |
| `22-assign` | assigning to the instance ([open](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F22-assign.en.json&view=objgraph)) | Python |
| `23-param` | changing a parameter's contents, then reassigning it ([open](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F23-param.en.json&view=state)) | JavaScript |
| `23-param` | changing a parameter's contents, then reassigning it ([open](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F23-param.en.json&view=state)) | Python |
| `23-param` | changing a parameter's contents, then reassigning it ([open](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F23-param.en.json&view=state)) | Java |
| `23-param` | changing a parameter's contents, then reassigning it ([open](https://tntetsu.github.io/CppVisualizer/c/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fc%2F23-param.en.json&view=state)) | C |
| `23-value` | passing a `vector` by value ([open](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F23-value.en.json&view=state)) | C++ |
| `23-ref` | passing a `vector` by reference ([open](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F23-ref.en.json&view=state)) | C++ |
| `23-slice` | passing a slice ([open](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F23-slice.en.json&view=state)) | Go |
| `23-array` | passing an array ([open](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F23-array.en.json&view=state)) | Go |
| `23-ref` | passing with `&mut` ([open](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F23-ref.en.json&view=state)) | Rust |
| `16-closure-func` | closures created in a loop (inside a function) ([open](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F16-closure-func.en.json&view=state)) | Python |

## Languages and apps

| Language | Samples | App | Repository |
|---|---|---|---|
| JavaScript | [`js/`](js/) | [JSVisualizer](https://tntetsu.github.io/JSVisualizer/) | [GitHub](https://github.com/tntetsu/JSVisualizer) |
| Python | [`py/`](py/) | [PyVisualizer](https://tntetsu.github.io/PyVisualizer/) | [GitHub](https://github.com/tntetsu/PyVisualizer) |
| Java | [`java/`](java/) | [JavaVisualizer](https://tntetsu.github.io/JavaVisualizer/) | [GitHub](https://github.com/tntetsu/JavaVisualizer) |
| C | [`c/`](c/) | [CVisualizer](https://tntetsu.github.io/CppVisualizer/c/) | [GitHub](https://github.com/tntetsu/CppVisualizer) |
| C++ | [`cpp/`](cpp/) | [CppVisualizer](https://tntetsu.github.io/CppVisualizer/) | [GitHub](https://github.com/tntetsu/CppVisualizer) |
| Go | [`go/`](go/) | [GoVisualizer](https://tntetsu.github.io/GoVisualizer/) | [GitHub](https://github.com/tntetsu/GoVisualizer) |
| Rust | [`rs/`](rs/) | [RsVisualizer](https://tntetsu.github.io/RsVisualizer/) | [GitHub](https://github.com/tntetsu/RsVisualizer) |

The JavaScript sample links open in [JSVisualizer-preview](https://tntetsu.github.io/JSVisualizer-preview/), a preview of the new version.

## File format

Each file is one sample: a JSON object with a title and the code.

```json
{
  "title": "Change b after b = a",
  "code": "a = [1, 2, 3]\nb = a\n..."
}
```

- `<language>/<number>-<name>.json`: Japanese title
- `<language>/<number>-<name>.en.json`: English title (same code)

The number is the installment of the article series that uses the sample.

## Link to your own code

Every app accepts the URL of a JSON file in this format through the `code` parameter and opens with that code loaded. It's handy for course materials and articles.

```
https://tntetsu.github.io/PyVisualizer/?code=<URL of the JSON>&view=memory
```

- `code`: the URL of the JSON file, encoded with `encodeURIComponent()`. If you host it on another site, that server must allow cross-origin requests (CORS).
- `view`: the view to open first, such as `memory`, `trace` (variables), `state` (call stack), `exprtrace` (expression evaluation), or `controlflow`.

## License

[MIT License](LICENSE)
