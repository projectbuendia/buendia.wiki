###### 2019 status: Current

The style guidelines below are largely copied from Google's Java Style Guide.

This project uses a more compact Java style.  In general, consult [[Java Style]] instead of this page; it's shorter and focuses on the most important guidelines (especially those that may be less common in other Java code).

Where this page disagrees with [[Java Style]], [[Java Style]] takes priority.

# 1 Overview

This page details the style rules we use for Android development. The style guide is largely based on the [[ Google Java Style Guide | https://google-styleguide.googlecode.com/svn/trunk/javaguide.html ]], with some tweaks from the [[ Android Style Guide | https://source.android.com/source/code-style.html ]].

## 1.1 Terminology Notes

In this document, unless otherwise clarified:

1. The term __class__ is used inclusively to mean an "ordinary" class, enum class, interface or annotation type (`@interface`).
1. The term __comment__ always refers to __implementation__ comments. We do not use the phrase "documentation comments", instead using the common term "Javadoc."

Other "terminology notes" will appear occasionally throughout the document.

# 2 Source File Basics

## 2.1 File Name

The source file name consists of the case-sensitive name of the top-level class it contains, plus the `.java` extension.

## 2.2 File Encoding: UTF-8

Source files are encoded in **UTF-8**.

### 2.3.1 Whitespace Characters

Aside from the line terminator sequence, the **ASCII horizontal space character (0x20)** is the only whitespace character that appears anywhere in a source file. This implies that:

1. All other whitespace characters in string and character literals are escaped.
1. Tab characters are **not** used for indentation.

### 2.3.2 Special Escape Sequences

For any character that has a special escape sequence (`\b`, `\t`, `\n`, `\f`, `\r`, `\"`, `\'` and `\\`), that sequence is used rather than the corresponding octal (e.g. `\012`) or Unicode (e.g. `\u000a`) escape.

### 2.3.3 Non-ASCII Characters

For the remaining non-ASCII characters, either the actual Unicode character (e.g. `∞`) or the equivalent Unicode escape (e.g. `\u221e`) is used, depending only on which makes the code **easier to read and understand**.

**Tip**: In the Unicode escape case, and occasionally even when actual Unicode characters are used, an explanatory comment can be very helpful.

Examples:

| Example | Discussion |
| ------------- | ------------- |
| `String unitAbbrev = "μs";` | Best: perfectly clear even without a comment. |
| `String unitAbbrev = "\u03bcs"; // "μs"` | Allowed, but there's no reason to do this. |
| `String unitAbbrev = "\u03bcs"; // Greek letter mu, "s"` | Allowed, but awkward and prone to mistakes. |
| `String unitAbbrev = "\u03bcs";` | Poor: the reader has no idea what is this. |
| `return '\ufeff' + content; // byte order mark` | Good: use escapes for non-printable characters, and comment if necessary. |

**Tip**: Never make your code less readable simply out of fear that some programs might not handle non-ASCII characters properly. If that should happen, those programs are **broken** and they must be **fixed**.

# 3 Source File Structure

A source file consists of, **in order**:

1. License or copyright information, if present
1. Package statement
1. Import statements
1. Exactly one top-level class

**Exactly one blank line** separates each section that is present.

## 3.1 __Optional__ License or Copyright Information

If license or copyright information belongs in a file, it belongs here.

## 3.2 Package Statement

The package statement is **not line-wrapped**. The column limit does not apply to package statements.

## 3.3 Import Statements

### 3.3.1 No Wildcard Imports

**Wildcard imports**, static or otherwise, **are not used**.

### 3.3.2 No Line-Wrapping

Import statements are **not line-wrapped**. The column limit does not apply to import statements.

### 3.3.3 Ordering and Spacing

Import statements are divided into the following groups, in this order, with each group separated by a single blank line:

1. Third-party imports, one group per top-level package, in ASCII sort order (e.g., `android`, `com`, `junit`, `org`, `sun`)
1. `java` imports
1. `javax` imports

Within a group there are no blank lines, and the imported names appear in ASCII sort order. (**Note**: this is not the same as the import statements being in ASCII sort order; the presence of semicolons warps the result).

## 3.4 Class Declaration

### 3.4.1 Exactly One Top-Level Class Declaration

Each top-level class resides in a source file of its own.

### 3.4.2 Class Member Ordering

The ordering of the members of a class can have a great effect on learnability, but there is no single correct recipe for how to do it. Different classes may order their members differently.

What is important is that each class order its members in **some logical order**, which its maintainer could explain if asked. For example, new methods are not just habitually added to the end of the class, as that would yield "chronological by date added" ordering, which is not a logical ordering.

#### 3.4.2.1 Overloads: Never Split

When a class has multiple constructors, or multiple methods with the same name, these appears sequentially, with no intervening members.

# 4 Formatting

**Terminology Note**: __block-like construct__ refers to the body of a class, method or constructor. Note that, by Section 4.8.3.1 on array initializers, any array initializer __may__ optionally be treated as if it were a block-like construct.

## 4.1 Braces

### 4.1.1 Braces Wherever Optional

Braces are used with `if`, `else`, `for`, `do` and `while` statements, even when the body is empty or contains only a single statement.

### 4.1.2 Nonempty Blocks: K & R Style

Braces follow the Kernighan and Ritchie style ("[[ Egyptian brackets | http://www.codinghorror.com/blog/2012/07/new-programming-jargon.html ]]") for nonempty blocks and block-like constructs:

* No line break before the opening brace.
* Line break after the opening brace.
* Line break before the closing brace.
* Line break after the closing brace if that brace terminates a statement or the body of a method, constructor or named class. For example, there is no line break after the brace if it is followed by else or a comma.

Example:

  return new MyClass() {

      @Override public void method() {
          if (condition()) {
              try {
                  something();
              } catch (ProblemException e) {
                  recover();
              }
          }
      }
  };

A few exceptions for enum classes are given in Section 4.8.1, Enum Classes.

### 4.1.3 Empty Blocks Allowed

An empty block or block-like construct may be closed immediately after it is opened, with no characters or line break in between (`{}`), **unless** it is part of a __multi-block statement__ (one that directly contains multiple blocks: `if/else-if/else` or `try/catch/finally`).

Example:

  void doNothing() {}

## 4.2 Block Indentation: +4 Spaces

Each time a new block or block-like construct is opened, the indent increases by 4 spaces. When the block ends, the indent returns to the previous indent level. The indent level applies to both code and comments throughout the block. (See the example in Section 4.1.2, Nonempty Blocks: K & R Style.)

## 4.3 One Statement per Line

Each statement is followed by a line-break.

## 4.4 Column Limit: 100

The column limit is 100 characters. Except as noted below, any line that would exceed this limit must be line-wrapped, as explained in Section 4.5, Line-Wrapping.

**Exceptions:**

1. Lines where obeying the column limit is not possible (for example, a long URL in Javadoc, or a long JSNI method reference).
1. `package` and `import` statements (see Sections 3.2 Package statement and 3.3 Import statements).
1. Command lines in a comment that may be cut-and-pasted into a shell.

## 4.5 Line-Wrapping

**Terminology Note**: When code that might otherwise legally occupy a single line is divided into multiple lines, typically to avoid overflowing the column limit, this activity is called __line-wrapping__.

There is no comprehensive, deterministic formula showing exactly how to line-wrap in every situation. Very often there are several valid ways to line-wrap the same piece of code.

**Tip**: Extracting a method or local variable may solve the problem without the need to line-wrap.

### 4.5.1 Where to Break

The prime directive of line-wrapping is: prefer to break at a **higher syntactic level**. Also:

1. When a line is broken at a __non-assignment__ operator the break comes __before__ the symbol.
  * This also applies to the following "operator-like" symbols: the dot separator (`.`), the ampersand in type bounds (`<T extends Foo & Bar>`), and the pipe in catch blocks (`catch (FooException | BarException e)`).
1. When a line is broken at an __assignment__ operator the break typically comes __after__ the symbol, but either way is acceptable.
  * This also applies to the "assignment-operator-like" colon in an enhanced `for` ("foreach") statement.
1. A method or constructor name stays attached to the open parenthesis (`(`) that follows it.
1. A comma (`,`) stays attached to the token that precedes it.

### 4.5.2 Continuation Indentation: At Least +8 Spaces

When line-wrapping, each line after the first (each __continuation line__) is indented at least +4 from the original line.

When there are multiple continuation lines, indentation may be varied beyond +4 as desired. In general, two continuation lines use the same indentation level if and only if they begin with syntactically parallel elements.

Section 4.6.3 on horizontal alignment addresses the discouraged practice of using a variable number of spaces to align certain tokens with previous lines.

## 4.6 Whitespace

### 4.6.1 Vertical Whitespace

A single blank line appears:

1. __Between__ consecutive members (or initializers) of a class: fields, constructors, methods, nested classes, static initializers, instance initializers.
  * **Exception**: A blank line between two consecutive fields (having no other code between them) is optional. Such blank lines are used as needed to create __logical groupings__ of fields.
1. Within method bodies, as needed to create __logical groupings__ of statements.
1. __Optionally__ before the first member or after the last member of the class (neither encouraged nor discouraged).
1. As required by other sections of this document (such as Section 3.3, Import Statements).

__Multiple__ consecutive blank lines are permitted, but never required (or encouraged).

### 4.6.2 Horizontal Whitespace

Beyond where required by the language or other style rules, and apart from literals, comments and Javadoc, a single ASCII space also appears in the following places **only**:

1. Separating any reserved word, such as `if`, `for` or `catch`, from an open parenthesis (`(`) that follows it on that line
1. Separating any reserved word, such as `else` or `catch`, from a closing curly brace (`}`) that precedes it on that line
1. Before any open curly brace (`(`), with two exceptions:
  * `@SomeAnnotation({a, b})` (no space is used)
  * `String[][] x = {{"foo"}};` (no space is required between `{{`, by item 8 below)
1. On both sides of any binary or ternary operator. This also applies to the following "operator-like" symbols:
  * the ampersand in a conjunctive type bound: `<T extends Foo & Bar>`
  * the pipe for a catch block that handles multiple exceptions: `catch (FooException | BarException e)`
  * the colon (`:`) in an enhanced `for` ("foreach") statement
1. After `,:;` or the closing parenthesis (`)`) of a cast
1. On both sides of the double slash (`//`) that begins an end-of-line comment. Here, multiple spaces are allowed, but not required.
1. Between the type and variable of a declaration: `List<String> list`
1. __Optional__ just inside both braces of an array initializer
  * `new int[] {5, 6}` and `new int[] { 5, 6 }` are both valid

**Note**: This rule never requires or forbids additional space at the start or end of a line, only __interior__ space.

### 4.6.3 Horizontal Alignment: Not Required

**Terminology Note**: __Horizontal alignment__ is the practice of adding a variable number of additional spaces in your code with the goal of making certain tokens appear directly below certain other tokens on previous lines.

This practice is permitted, but is **never required** by Google Style. It is not even required to __maintain__ horizontal alignment in places where it was already used.

Here is an example without alignment, then using alignment:

  private int mValue; // this is fine
  private Color mColor; // this too

  private int   mValue;  // permitted, but future edits
  private Color mColor;  // may leave it unaligned

**Tip**: Alignment can aid readability, but it creates problems for future maintenance. Consider a future change that needs to touch just one line. This change may leave the formerly-pleasing formatting mangled, and that is **allowed**. More often it prompts the coder (perhaps you) to adjust whitespace on nearby lines as well, possibly triggering a cascading series of reformattings. That one-line change now has a "blast radius." This can at worst result in pointless busywork, but at best it still corrupts version history information, slows down reviewers and exacerbates merge conflicts.

## 4.7 Grouping Parentheses: Recommended

Optional grouping parentheses are omitted only when author and reviewer agree that there is no reasonable chance the code will be misinterpreted without them, nor would they have made the code easier to read. It is __not__ reasonable to assume that every reader has the entire Java operator precedence table memorized.

## 4.8 Specific Constructs

### 4.8.1 Enum Classes

After each comma that follows an enum constant, a line-break is optional.

An enum class with no methods and no documentation on its constants may optionally be formatted as if it were an array initializer (see Section 4.8.3.1 on array initializers).

  private enum Suit { CLUBS, HEARTS, SPADES, DIAMONDS }

Since enum __classes__ are classes, all other rules for formatting classes apply.

### 4.8.2 Variable Declarations

#### 4.8.2.1 One Variable per Declaration

Every variable declaration (field or local) declares only one variable: declarations such as `int a, b;` are not used.

### 4.8.2.2 Initialize near Declaration

Local variables are __not__ habitually declared at the start of their containing block or block-like construct. Instead, local variables are declared close to the point they are first used (within reason), to minimize their scope. Local variable declarations typically have initializers, or are initialized immediately after declaration.

Our linter considers declarations more than three statements prior to their first use to be too far away. This does not apply to variables whose declarations and first uses are in different scopes.

### 4.8.3 Arrays

#### 4.8.3.1 Array Initializers: Can Be "Block-Like"

Any array initializer may optionally be formatted as if it were a "block-like construct" but with a continuation indent of 8 spaces rather than 4. For example, the following are all valid (**not** an exhaustive list):

  new int[] {
      0, 1, 2, 3
  }

  new int[] {
      0,
      1,
      2,
      3,
  }

  new int[] { 0, 1, 2, 3 }

#### 4.8.3.2 C-style Array Declarations: Prohibited

The square brackets form a part of the __type__, not the variable: `String[] args`, not `String args[]`.

### 4.8.4 Switch Statements

**Terminology Note**: Inside the braces of a __switch block__ are one or more __statement groups__. Each statement group consists of one or more __switch labels__ (either `case FOO:` or `default:`), followed by one or more statements.

#### 4.8.4.1 Indentation

As with any other block, the contents of a switch block are indented +4.

After a switch label, a newline appears, and the indentation level is increased +4, exactly as if a block were being opened. The following switch label returns to the previous indentation level, as if a block had been closed.

#### 4.8.4.2 Fall-Through: Commented

Within a switch block, each statement group either terminates abruptly (with a `break`, `continue`, `return` or `thrown exception`), or is marked with a comment to indicate that execution will or __might__ continue into the next statement group. Any comment that communicates the idea of fall-through is sufficient (typically `// fall through`). This special comment is not required in the last statement group of the switch block. Example:

switch (input) {
    case 1:
    case 2:
        prepareOneOrTwo();
        // fall through
    case 3:
        handleOneTwoOrThree();
        break;
    default:
        handleLargeNumber(input);
}

#### 4.8.4.3 Default Case: Required

Each switch statement includes a `default` statement group, even if it contains no code.

### 4.8.5 Annotations

Annotations applying to a class, method or constructor appear immediately after the documentation block, and each annotation is listed on a line of its own (that is, one annotation per line). These line breaks do not constitute line-wrapping (Section 4.5, Line-Wrapping), so the indentation level is not increased. Example:

  @Override
  @Nullable
  public String getNameIfPresent() { ... }

**Exception**: A __single__ parameterless annotation may instead appear together with the first line of the signature, for example:

  @Override public int hashCode() { ... }

Annotations applying to a field also appear immediately after the documentation block, but in this case, __multiple__ annotations (possibly parameterized) may be listed on the same line; for example:

  @Partial @Mock DataLoader mLoader;

There are no specific rules for formatting parameter and local variable annotations.

### 4.8.6 Comments

#### 4.8.6.1 Block Comment Style

Block comments are indented at the same level as the surrounding code. They may be in `/* ... */` style or `// ...` style. For multi-line `/* ... */` comments, subsequent lines must start with `*` aligned with the `*` on the previous line.

  /*
   * This is
   * okay.
   */

  // And so
  // is this.

  /* Or you can
   * even do this. */

Comments are not enclosed in boxes drawn with asterisks or other characters.

**Tip**: When writing multi-line comments, use the `/* ... */` style if you want automatic code formatters to re-wrap the lines when necessary (paragraph-style). Most formatters don't re-wrap lines in `// ...` style comment blocks.

### 4.8.7 Modifiers

Class and member modifiers, when present, appear in the order recommended by the Java Language Specification:

  public protected private abstract static final transient volatile synchronized native strictfp

### 4.8.8 Numeric Literals

`long`-valued integer literals use an uppercase `L` suffix, never lowercase (to avoid confusion with the digit `1`). For example, `3000000000L` rather than `3000000000l`.

# 5 Naming

## 5.1 Common Rules

Identifiers use only ASCII letters and digits, and in two cases noted below, underscores. Thus each valid identifier name is matched by the regular expression `\w+`.

## 5.2 Rules by Identifier Type

### 5.2.1 Package Names

Package names are all lowercase, with consecutive words simply concatenated together (no underscores). For example, `com.example.deepspace`, not `com.example.deepSpace` or `com.example.deep_space`.

### 5.2.2 Class Names

Class names are written in PascalCase.

Class names are typically nouns or noun phrases. For example, `Character` or `ImmutableList`. Interface names may also be nouns or noun phrases (for example, `List`), but may sometimes be adjectives or adjective phrases instead (for example, `Readable`).

There are no specific rules or even well-established conventions for naming annotation types.

__Test__ classes are named starting with the name of the class they are testing, and ending with `Test`. For example, `HashTest` or `HashIntegrationTest`.

### 5.2.3 Method Names

Method names are written in camelCase.

Method names are typically verbs or verb phrases. For example, `sendMessage` or `stop`.

Underscores may appear in JUnit __test__ method names to separate logical components of the name. One typical pattern is `test<MethodUnderTest>_<state>`, for example `testPop_emptyStack`. There is no One Correct Way to name test methods.

### 5.2.4 Constant Names

Constant names use `CONSTANT_CASE`: all uppercase letters, with words separated by underscores. But what __is__ a constant, exactly?

Every constant is a static final field, but not all static final fields are constants. Before choosing constant case, consider whether the field really __feels like__ a constant. For example, if any of that instance's observable state can change, it is almost certainly not a constant. Merely __intending__ to never mutate the object is generally not enough. Examples:

  // Constants
  public static final int NUMBER = 5;
  public static final ImmutableList<String> NAMES = ImmutableList.of("Ed", "Ann");
  public static final Joiner COMMA_JOINER = Joiner.on(',');  // because Joiner is immutable
  public static final SomeMutableType[] EMPTY_ARRAY = {};
  public enum SomeEnum { ENUM_CONSTANT }

  // Not constants
  public static String nonFinal = "non-final";
  public final String nonStatic = "non-static";
  public static final Set<String> mutableCollection = new HashSet<String>();
  public static final ImmutableSet<SomeMutableType> mutableElements = ImmutableSet.of(mutable);
  public static final Logger logger = Logger.getLogger(MyClass.getName());
  public static final String[] nonEmptyArray = {"these", "can", "change"};

These names are typically nouns or noun phrases.

### 5.2.5 Non-Constant Field Names

#### 5.2.5.1 Public Fields

Public non-constant field names, static or otherwise, are written in camelCase.

These names are typically nouns or noun phrases. For example, `computedValues` or `index`.

#### 5.2.5.2 Non-Public Fields

Non-public non-constant field names are prefixed with `s` if they are static and `m` otherwise.

### 5.2.6 Parameter Names

Parameter names are written in camelCase.

One-character parameter names should be avoided.

### 5.2.7 Local Variable Names

Local variable names are written in camelCase, and can be abbreviated more liberally than other types of names.

However, one-character names should be avoided, except for temporary and looping variables.

Even when final and immutable, local variables are not considered to be constants, and should not be styled as constants.

### 5.2.8 Type Variable Names

Each type variable is named in one of two styles:
* A single capital letter, optionally followed by a single numeral (such as `E`, `T`, `X`, `T2`)
* A name in the form used for classes (see Section 5.2.2, Class Names), followed by the capital letter `T` (examples: `RequestT`, `FooBarT`).

## 5.3 Converting to Pascal Case and Camel Case

Sometimes there is more than one reasonable way to convert an English phrase into PascalCase and camelCase, such as when acronyms or unusual constructs like "IPv6" or "iOS" are present. We try to use the following (nearly) deterministic scheme.

Beginning with the prose form of the name:

1. Convert the phrase to plain ASCII and remove any apostrophes. For example, "Müller's algorithm" might become "Muellers algorithm".
1. Divide this result into words, splitting on spaces and any remaining punctuation (typically hyphens).
  * If any word already has a conventional camel-case appearance in common usage, split this into its constituent parts (e.g., "AdWords" becomes "ad words"). Note that a word such as "iOS" is not really in camel case *per se*; it defies any convention, so this recommendation does not apply.
  * Some English words are ambiguously hyphenated; for example, "nonempty" and "non-empty" are both correct spellings.  If the first part is a common prefix rather than a real word, don't split it off ("non" is not a word, so the method name `checkNonempty` is better than `checkNonEmpty`).  Otherwise prefer the most common hyphenation.

1. Now lowercase __everything__ (including acronyms), then uppercase only the first character of:
  * ... each word, to yield __PascalCase__, or
  * ... each word except the first, to yield __camelCase__
1. Finally, join all the words into a single identifier.

Note that the casing of the original words is almost entirely disregarded. Examples:

| Prose form | Correct | Incorrect |
| ------------- | ------------- | ------------- |
| "XML HTTP request" | XmlHttpRequest | XMLHTTPRequest |
| "new customer ID" | newCustomerId | newCustomerID |
| "inner stopwatch" | innerStopwatch | innerStopWatch |
| "check non-empty" | checkNonempty | checkNonEmpty |
| "battery-powered devices" | batteryPoweredDevices | batterypoweredDevices |
| "supports IPv6 on iOS?" | supportsIpv6OnIos | supportsIPv6OnIOS |
| "YouTube importer" | YouTubeImporter | YoutubeImporter* |

*Acceptable, but not recommended.

# 6 Programming Practices

## 6.1 `@Override`: Required

A method is marked with the `@Override` annotation whenever it is legal. This includes a class method overriding a superclass method, a class method implementing an interface method, and an interface method respecifying a superinterface method.

**Exception**:`@Override` may be omitted when the parent method is `@Deprecated`.

## 6.2 Caught Exceptions: Not Ignored

Except as noted below, it is very rarely correct to do nothing in response to a caught exception. (Typical responses are to log it, or if it is considered "impossible", rethrow it as an `AssertionError`.)

When it truly is appropriate to take no action whatsoever in a catch block, the reason this is justified is explained in a comment.

  try {
      int value = Integer.parseInt(response);
      return handleNumericResponse(value);
  } catch (NumberFormatException ok) {
      // it's not numeric; that's fine, just continue
  }
  return handleTextResponse(response);

## 6.3 Static Members: Qualified by Class

When a reference to a static class member must be qualified, it is qualified with that class's name, not with a reference or expression of that class's type.

  Foo aFoo = ...;
  Foo.aStaticMethod(); // good
  aFoo.aStaticMethod(); // bad
  somethingThatYieldsAFoo().aStaticMethod(); // very bad

## 6.4 Finalizers: Strongly Discouraged

It is **extremely rare** to override `Object.finalize`.

**Tip**: Don't do it. If you absolutely must, first read and understand [[ Effective Java | http://www.amazon.com/Effective-Java-Edition-Joshua-Bloch/dp/0321356683 ]] Item 7, "Avoid Finalizers", very carefully, and __then__ don't do it.

# 7 Javadoc

## 7.1 Formatting

### 7.1.1 General Form

The __basic__ formatting of Javadoc blocks is as seen in this example:

/**
 * Multiple lines of Javadoc text are written here,
 * wrapped normally...
 */
public int method(String p1) { ... }

... or in this single-line example:

/** An especially short bit of Javadoc. */

The basic form is always acceptable. The single-line form may be substituted when there are no at-clauses present, and the entirety of the Javadoc block (including comment markers) can fit on a single line.

### 7.1.2 Paragraphs

One blank line—that is, a line containing only the aligned leading asterisk (`*`)—appears between paragraphs, and before the group of "at-clauses" if present. Each paragraph but the first has `<p>` immediately before the first word, with no space after.

### 7.1.3 At-Clauses

Any of the standard "at-clauses" that are used appear in the order `@param`, `@return`, `@throws`, `@deprecated`, and these four types never appear with an empty description. When an at-clause doesn't fit on a single line, continuation lines are indented four (or more) spaces from the position of the `@`.

## 7.2 Summary Fragment

The Javadoc for each class and member begins with a brief **summary fragment**. This fragment is very important: it is the only part of the text that appears in certain contexts such as class and method indexes.

This is a fragment—a noun phrase or verb phrase, not a complete sentence. It does **not** begin with `A {@code Foo} is a...`, or `This method returns...`, nor does it form a complete imperative sentence like `Save the record..` However, the fragment is capitalized and punctuated as if it were a complete sentence.

**Tip**: A common mistake is to write simple Javadoc in the form `/** @return the customer ID */.` This is incorrect, and should be changed to `/** Returns the customer ID. */`.

## 7.3 Where Javadoc is Used

At the __minimum__, Javadoc is present for every `public` class, and every `public` or `protected` member of such a class, with a few exceptions noted below.

Other classes and members still have Javadoc as __needed__. Whenever an implementation comment would be used to define the overall purpose or behavior of a class, method or field, that comment is written as Javadoc instead. (It's more uniform, and more tool-friendly.)

### 7.3.1 Exception: Self-Explanatory Methods

Javadoc is optional for "simple, obvious" methods like `getFoo`, in cases where there __really__ and __truly__ is nothing else worthwhile to say but "Returns the foo".

**Important**: it is not appropriate to cite this exception to justify omitting relevant information that a typical reader might need to know. For example, for a method named `getCanonicalName`, don't omit its documentation (with the rationale that it would say only `/** Returns the canonical name. */`) if a typical reader may have no idea what the term "canonical name" means!

### 7.3.2 Exception: Overrides

Javadoc is not always present on a method that overrides a supertype method.