

#### Fight verbosity
  - Lines and characters are valuable; eliminate or minimize redundant information.
  - Never write JavaDoc or comments that duplicate the name of a class or method (e.g. `/** Gets the thing */` for `getThing()`) or the semantics of the code (e.g. `/** Increment i. */` for `i += 1`).
  - Keep names short when context is obvious.  For example, if you have one instance of `AppPatientDelta` in scope, name it `delta` rather than `appPatientDelta` (unless necessary to distinguish it from something else named "delta" in scope).
  - Avoid using mostly repetitive names where reasonable.  For a method to compute a GCD, `int gcd(int a, int b)` is better than `int gcd(int number1, int number2)`.

#### Naming
  - Class names should be nouns and method names should be verbs or verb phrases.
  - For normal classes, never use plural names.  For static classes, generally use plural names (e.g. `Lists`, `FooUtils`).
  - If a package name describes what the classes in it are examples of, the package name should be plural (e.g. `widgets` for a package containing widget classes).
  - Collections (arrays, lists, sets, maps) should always have plural names, e.g. a List of Concepts should be named `concepts` unless there is a compelling reason otherwise.  Prefer `concepts` to `conceptList`.
  - Avoid plural names for variables that are not collections and not iterable.
  - Maps often have names in the form "valuesByKey", e.g. a Map of Concepts keyed by their UUIDs should be named `conceptsByUuid` or simply `concepts` if there are no other collections of Concepts in scope.
  - Use the "m" prefix for names of instance members and "s" for names of static members.
  - Form camel-case names by capitalizing based on where you would put spaces in normal writing, e.g. `XmlHttpRequest` is correct, `XMLHTTPRequest` is not.

#### Line breaks
  - Single-line `if` or `else` is permitted with `break`, `continue`, or `return`.
  - Otherwise, always use braces around `if`, `else`, `for`, and `while` blocks.
  - `/** When JavaDoc fits on one line, write it in single-line style. */`
  - Generally avoid a line break after `@Override`.

#### Indentation
  - Indent with spaces only, never tab characters.
  - Indent blocks by 4 spaces; also indent continuation lines by 4 spaces.
  - If parentheses become deeply nested, feel free to indent their contents and arrange the parentheses as you would do with braces (line break immediately after the open paren, indent the contents, closing paren at the beginning of a new line).

#### Whitespace
  - Never use multiple spaces within code; use just one.
  - Spaces inside braces that surround code, e.g. `void doNothing() { }`.
  - No spaces inside all other braces, square brackets, angle brackets, or parentheses, e.g. `new String[] {"foo", "bar"}`.
  - No spaces before and one space after each comma.
  - Spaces around operators in general, e.g. `a + b`.  You may omit spaces to convey precedence, e.g. `2*a + 3*c`.
