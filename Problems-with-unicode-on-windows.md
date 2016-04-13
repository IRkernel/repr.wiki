R on windows has the problem that it does strange "escapes" with unicode chars which are not in the current locale. This happens both when we use `parse(code)` to execute code ("in") and when we use `capture.output(print(obj))` to print an object to get the plain/text representation ("out").

The first problem ("in") can lead to subtle bugs when you specify such a char in the frontend (e.g., a notebook cell) and then use it for comparison with strings which come from elsewhere (e.g., a csv file), because internally, R would compare `"法" == "<U+6CD5>"` (the "proper" escape for this char would be `\u6CD5`). If you submit such code to be executed in the kernel, the R kernel will send you warning that you used unicode chars in your code which were automatically converted to such an "escaped" form.

The second problem ("out") only affects `plain/text` representation of code and is therefore (per default) only visible when you use `print(obj)` in a code cell. It's also possible to experience this issue if you disable the rich display of objects. It only affects what you see in the frontend and is not used in any computations. As long as you don't c&p such output and use it to construct new code, you are fine.

Note that the latter is happening any time you do a `capture.output` and it's not specific to the R kernel, but all windows versions of R are affected.

For more information, see the following bugreports:

* https://github.com/IRkernel/repr/issues/28
* https://github.com/IRkernel/repr/issues/21
* https://github.com/hadley/evaluate/issues/66