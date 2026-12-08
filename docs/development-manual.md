# Development Manual <!-- omit in toc -->

One reference for creating software. General rules come first, then the rules for JavaScript and Node, CSS and HTML, the code library, and SQL, with a dictionary of terms at the end.

Each `####` heading states a rule. The text beneath it explains or illustrates the rule.

## Copyright <!-- omit in toc -->

Jake Knerr ©

## Table of Contents <a id="toc" name="toc"></a> <!-- omit in toc -->

- [General](#general)
- [JavaScript and Node](#javascript-and-node)
- [CSS and HTML (CHESS)](#css-and-html-chess)
- [Library](#library)
- [SQL](#sql)
- [Dictionary](#dictionary)

# General

- [Architecture vs. Style](#architecture-vs-style)
- [Background](#background)
  - [Terms](#terms)
  - [English Language](#english-language)
- [Decision Minimization Workflow (DMW)](#decision-minimization-workflow-dmw)
- [Code Analyzers](#code-analyzers)
  - [Prettier](#prettier)
  - [Linters](#linters)
- [Files](#files)
  - [Character Encoding](#character-encoding)
  - [Filenames](#filenames)
  - [Path Normalization](#path-normalization)
- [Comments](#comments)
- [NPM](#npm)
- [GitHub](#github)
- [Globalization](#globalization)
- [Programming Paradigms](#programming-paradigms)
- [Abstraction Concepts](#abstraction-concepts)

**[⬆ Table of Contents](#toc)**

---

## Architecture vs. Style

This manual focuses on more than simply aesthetic/styling issues like formatting. It also provides architectural guidance.

When is a rule a style rule? When is a rule an architectural rule? Like most decisions in artistic endeavors, the difference is a matter of judgment.

#### Style is usually more specific.

For example, "use semicolons after statements" as opposed to "use domain-specific language" or "prefer higher-level abstractions."

#### Style is more focused on visuals.

In other words, style is more concerned with how information looks, rather than what it means or represents.

#### Style is more coupled to a particular language.

Different languages produce different style guides, but architectural rules invoke high-level abstractions that apply to many languages.

#### Style does not trigger side effects.

For example, choosing to put a blank line before a _return_ statement does not trigger code refactoring.

#### Many rules are edge cases that can be classified as style or architectural (or both) by reasonable developers.

> Why are these distinctions important? It is good practice to question, consider, and understand architectural decisions. It is not essential to spend mental capital on styling decisions.

**[⬆ General](#general)**

---

## Background

### Terms

#### Prefer the following terms when describing rules:

- **discouraged, preferred** (weaker suggestion)
- **avoid, good** (stronger suggestion)
- **weakly / strongly** (use to adjust the strength of suggestion)
- **acceptable** (permissible)
- **Prefix optional rules with (Optional). Start the sentence with "Consider".**
  - (Optional) Consider using ....

**[⬆ General](#general)**

---

### English Language

#### Use Wikipedia's style guide to resolve any style questions.

[Wikipedia:Manual of Style](https://en.wikipedia.org/wiki/Wikipedia:Manual_of_Style)

> Why Wikipedia? Their guide is thorough, free, searchable, and accessible.

#### When choosing a national variety of English, prefer American English.

> Why? I am American.

These rules also settle grammar and spelling in comments and documentation.

**[⬆ General](#general)**

---

## Decision Minimization Workflow (DMW)

#### Prefer systems that minimize the number of decisions required.

This is the decision minimization workflow.

**[⬆ General](#general)**

---

## Code Analyzers

### Prettier

#### Use Prettier.

This manual does not restate formatting rules that Prettier already enforces.

> Why Prettier? The Prettier website puts it best: "By far the biggest reason for adopting Prettier is to stop all the on-going debates over styles. It is generally accepted that having a common style guide is valuable for a project and team but getting there is a very painful and unrewarding process. People get very emotional around particular ways of writing code and nobody likes spending time writing and receiving nits.<br><br>So why choose the 'Prettier style guide' over any other random style guide? Because Prettier is the only 'style guide' that is fully automatic. Even if Prettier does not format all code 100% the way you'd like, it's worth the "sacrifice" given the unique benefits of Prettier, don't you think?"

#### Use Prettier's default configuration.

> Why? The default configuration is reasonable and the easiest to set up.

**[⬆ General](#general)**

---

### Linters

#### (Optional) Consider using linters to catch code quality warnings and errors. Leave formatting to Prettier.

Use ESLint for JavaScript, and HTML and CSS linters for markup and styles. Linters can help enforce conventions and consistency. However, if you do decide to use a linter, don't let it boss you around because sometimes otherwise good conventions should be violated.

> Why ESLint? ESLint is a very mature and extensive JavaScript linter.

#### This manual does not reference linter rules.

> Why? Allowing style/design conventions to vary independently of the linter prevents changes to the linter from forcing changes to this manual. Not referencing linter rules also promotes rules that require independent thinking and not merely copying/pasting linter rules. This manual is the source of truth, not the linter configuration file. Finally, many linter rules do not bear repeating because they are catching bugs.

**[⬆ General](#general)**

---

## Files

### Character Encoding

#### Use UTF-8.

- HTML files — include the `<meta charset="utf-8">` meta element.
- CSS and JavaScript files — nothing is required because UTF-8 is assumed.

> Why UTF-8? Because it is compatible with ASCII, compact, and fully supports Unicode.

#### Use 7-bit ASCII for identifiers.

> Why? ASCII provides the broadest support and uses the same character set (Latin) that JavaScript uses for keywords.

```javascript
// avoid
let é = 10;

// good
let e = 10;
```

#### Prefer Unicode characters over escape sequences.

If an escape sequence is required, leave a comment describing the character.

> Why? The actual character is much clearer than the escape sequence.

```javascript
// discouraged
const euroSymbol = "\u20AC";

// preferred
const euroSymbol = "€";
```

```css
/* discouraged */
.icon {
  content: "\20AC";
}

/* preferred */
.icon {
  content: "€";
}
```

#### Avoid the byte order mark (BOM).

> Why? The BOM typically does not cause any problems, but it can trigger unexpected issues on older browsers or when parsing string content. Also, the Unicode standard does not recommend using it, "Use of a BOM is neither required nor recommended for UTF-8 ..." Unicode Version 5.0 http://www.unicode.org/versions/Unicode5.0.0/ch02.pdf

**[⬆ General](#general)**

---

### Filenames

#### Use the proper file extension for each file type.

- HTML files — `.html`
- CSS files — `.css`
- JavaScript files — `.js`

#### Filenames are nounal.

> Why? Files are nouns, not verbs.

#### When naming files:

- **Use only lowercase letters, numbers, and hyphens.**
- **The first character of a filename is a letter.**
- **Use kebab-case (hyphens) to separate words.**

Use descriptive names.

> Why? Alphanumeric file names ensure the widest compatibility and are simple.

> Why kebab-case and no underscores? Underlined filenames and links can obscure the underscore, making it easy to miss.

```
# avoid
Index.html
pageSummary.html
toggle_button.css
UTILITIES_COLOR.js
defaultClass.js

# good
index.html
page-summary.html
toggle-button.css
utils-color.js
class-default.js
```

#### Strongly prefer named files over _index.\*_ files.

The only exception is `index.html` due to how web servers handle such files.

> Why? It is easier to track named files in an IDE, and named files are more descriptive than _index_. It is easy to get confused with a sea of `index` files in your IDE tabs.

> Discussion: `index` files are useful for creating an API for the functionality in the folder, but I don't think the payoff is worth the complexity.

```
# discouraged
/utils/math/index.js

# preferred
/utils/math.js
```

**[⬆ General](#general)**

---

### Path Normalization

#### A file's purpose should be described by its parent folder(s), the file name, and the file extension.

> Why? A reader should not have to open the file to determine its purpose.

```
# good
/website
  /pages
    /contact.html

# avoid - ejs files are templates
profile-template.ejs

# good
profile.ejs
```

#### Put related files in a folder and shorten their names, since the folder provides the context they share. This reduces the total length of their paths.

This is path normalization.

```
# discouraged
/home-page.ejs
/contact-page.ejs

# preferred - fewer characters in the paths overall
/pages
  /home.ejs
  /contact.ejs
```

#### Prefer folder names that minimize the total path length for all of the contained files. This should help decide what folders to create and their names.

Basically, prefer efficient folder names.

```
# discouraged
/database
  /database-queries
    /sql-queries.js

# preferred
/database
  /queries
    /sql.js
```

#### Single file folders are allowed.

Alternatively, having a longer filename is also acceptable instead of a single file folder.

> Why use a single file folder? Perhaps you expect to add more files in the future or a folder is consistent with the structure of the parent folder.

```
# acceptable
/views
  /contact.ejs

# also acceptable
/contact-view.ejs
```

**[⬆ General](#general)**

---

## Comments

These rules apply in every language. [CSS and HTML Comments](#css-and-html-comments) and [Comments and Documentation](#comments-and-documentation) add the syntax for each.

#### Write comments in a natural language.

> Why? Comments complement code; comments do not restate code. Since code uses a non-natural language, comments should use a natural language to avoid merely repeating the code.

```javascript
// avoid
function fn() {
  // forEach(element => ...)?
  for (let i = 0; i < 10; i++) {}
}

// good
function fn() {
  // foreach may be better
  for (let i = 0; i < 10; i++) {}
}
```

#### Use technical terms in comments.

Use a vocabulary that is understood by the intended audience.

```css
/* fixing ancient ie — web developers know what ie is referring to */
.ie-fix {
}
```

#### Prefer self-documenting code. A comment earns its place by saying something the code cannot.

Some code requires comments to make it clear, but most code does not. Comments are useful for breaking code into discrete sections and for explaining complex or unintuitive code. Keep them concise, and skip comments that restate the code.

> Why? Using a comment to provide clarity couples the comment to the code so that changes in the code trigger changes to the comment. If this coupling is unnecessary, then avoid it.

```javascript
// discouraged - comment below is unnecessary
for (let i = 0; i < 10; i++) {
  // retrieve item by index
  const item = items[i];
}
```

#### Write comments with simplified grammar:

- **Prefer lowercase.**
- **Use punctuation only when necessary for clarity.**
- **Sentence fragments are permissible if the meaning of the fragment is clear.**
- **Separate sentences and sentence fragments with semicolons.**

**Otherwise, use formal grammar, e.g., verb conjugation, subject-verb agreement, etc. Focus on clarity.**

Lowercase is preferred, but using uppercase is acceptable if used for a reason. Perhaps the comment is quoting a function with uppercase letters in the name.

Documentation comments, such as JSDoc and a file's top-level comment, are the exception: they use formal grammar and punctuation.

> Why simplify grammar? Simplifying grammar frees developers from many grammatical debates and decisions. Also, grammatical simplification means that a developer does not have to drift as far from the coding mindset when writing a comment as one would if formal grammar was required. In other words, thinking about formal grammar can throw one's mind out of a coding groove.

```javascript
// avoid
// The function below calculates the color value and then returns it. Color is
// encoded using R.G.B. values.
const color = fn();

// good
// returns color; color is rgb
const color = fn();
```

#### Place comments immediately above the subject of the comments.

Also, prefer to not place comments on lines that also contain code. In other words, prefer comments on their own line.

> Why immediately above the subject? This convention makes it clear to what code a comment refers to.

> Why discourage comments inline with code? Because comments and code mixed within a single line are a distraction that hurts code comprehension.

```javascript
// discouraged

// test database

function testDatabase() {}

function testDatabase() {} // test database

/**
 * This is the test database function.
 */

function testDatabase() {}

// preferred

// test database
function testDatabase() {}

/**
 * This is the test database function.
 */
function testDatabase() {}
```

```css
/* discouraged */

.red {
  color: /* i like red */ red; /* shows error state */
}

/* preferred */

.red {
  /* i like red; shows error state */
  color: red;
}
```

#### Place an empty line before a comment unless it's on the first line of a block.

> Why? Without a blank line, code becomes cramped.

```javascript
// avoid

const foo = 1;
/**
 * A function.
 */
function fn() {
  let foo = 10;
  // bar is the default
  let bar = -10;
}

// good

const foo = 1;

/**
 * A function.
 */
function fn() {
  let foo = 10;

  // bar is the default
  let bar = -10;
}
```

#### Break comments that overflow the line width after the last word that fits, and continue on the next line.

In JavaScript, an implementation comment continues with a new `//` on the next line, and a JSDoc description continues on the next `*` line.

> Why? This ensures that the comment is visible regardless of the word-wrapping setting on the reader's text editor.

#### Use a _TODO_ comment to signify follow-up work.

In JavaScript, place TODO comments at the top of the file to call attention to them.

> Why? _TODO_ is the most common convention for action comments.

```javascript
// TODO rewrite using new syntax
```

**[⬆ General](#general)**

---

## NPM

#### Package names are all lowercase.

**[⬆ General](#general)**

---

## GitHub

#### Repository names are all lowercase.

**[⬆ General](#general)**

---

## Globalization

#### Combine localization and internationalization into one concept: globalization.

> Why? Making localization and internationalization different concepts is confusing and unnecessary. IBM and Oracle also use globalization.

**[⬆ General](#general)**

---

## Programming Paradigms

#### (Optional) Consider a functional-lite approach, especially for helper/utility functions.

Some criteria for a functional-lite approach:

- Plan for composition.
  - Write small, unary functions that have outputs that can serve as inputs to other functions when possible.
  - Keep function signatures simple to generalize inputs.
- Prefer the use of pure functions.
  - A function counts as pure here even if impure techniques are used in the function body as long as the impure techniques are not observable outside the function.
- Prefer idempotent functions.
- When triggering side effects, try to isolate them and make them obvious.
- Use a point-free style if convenient, but do not get carried away.
- If using complex functors/monads, consider an explanatory comment because many developers are not familiar with this programming style.

#### Avoid becoming an architectural astronaut.

Obsessing over the perfect folder structure, names, and design will only ensure the application is never finished.

**[⬆ General](#general)**

---

## Abstraction Concepts

#### Be cautious when using terms for concepts that do not exist in JavaScript. For example, including but not limited to terms like abstract classes, interfaces, or access modifiers like public, private, protected.

This isn't a prohibition of the usage of such terms; just be judicious.

> Why? Usage of such terms may cause confusion and unnecessary theological debates about the propriety of the use of concepts that do not exist in JavaScript.

```javascript
// discouraged
class IAbstractFoo {
  publicBar() {}
}
```

#### Avoid hard-to-maintain abstractions.

> Why? A complex abstraction, despite good intentions, is typically not maintained.

```javascript
// avoid - hungarian notation; hard to enforce across application
const intNum = 10;
const floatNum = 10.5;
```

**[⬆ General](#general)**

---

# JavaScript and Node

- [Transpilers](#transpilers)
- [Naming](#naming)
  - [Naming at a Glance](#naming-at-a-glance)
  - [General Naming](#general-naming)
  - [Identifiers](#identifiers)
  - [Naming Data](#naming-data)
  - [Naming Functions](#naming-functions)
- [Storybook Design, Code Order](#storybook-design-code-order)
- [Code as Documentation](#code-as-documentation)
- [JavaScript Features](#javascript-features)
  - [Whitespace](#whitespace)
  - [Control Statements and Structures](#control-statements-and-structures)
  - [Exceptions](#exceptions)
  - [Operators](#operators)
  - [Primitive Types and Built-Ins](#primitive-types-and-built-ins)
  - [Strings](#strings)
  - [Variables](#variables)
  - [Enums](#enums)
  - [Objects](#objects)
  - [Object Concepts](#object-concepts)
  - [Arrays](#arrays)
  - [Events](#events)
  - [Functions](#functions)
  - [Function Concepts](#function-concepts)
  - [Arrow Functions](#arrow-functions)
  - [Generator Functions](#generator-functions)
  - [Classes](#classes)
  - [Object Factories and Composition](#object-factories-and-composition)
  - [Modules](#modules)
  - [Module Imports](#module-imports)
  - [Module Exports](#module-exports)
  - [CJS Modules](#cjs-modules)
  - [Module Concepts](#module-concepts)
  - [Restricted JavaScript Features](#restricted-javascript-features)
- [Application Architecture](#application-architecture)
  - [Project Folder Structure](#project-folder-structure)
  - [Middleware](#middleware)
  - [Deployment](#deployment)
- [Minification](#minification)
- [Comments and Documentation](#comments-and-documentation)
  - [Commenting Overview](#commenting-overview)
  - [Implementation Comments](#implementation-comments)
  - [Documentation Comments, JSDoc](#documentation-comments-jsdoc)
  - [Documentation Concepts](#documentation-concepts)
- [Resources](#resources)

**[⬆ Table of Contents](#toc)**

---

## Transpilers

#### Prefer configuring transpilers via configuration files instead of adding directives to the source code.

For example, configure a plugin in `rollup.config.js` instead of using custom import syntax in the source.

> Why? Avoid coupling source code to a particular transpiler's syntax; otherwise, changes to the transpiler will trigger changes to the source code.

```javascript
// discouraged - loader directives in the import path
import "style-loader!css-loader?modules!./styles.css";

// preferred - the build configuration decides how CSS is handled
import "./styles.css";
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

## Naming

Naming is hard and very important. Imagine reading a novel and being unclear on who many of the characters are. This is the experience of reading code with unclear identifiers for variables, functions, object properties, and everything else. One of the reasons naming is hard is because identifiers' names are purposely concise; thus, regardless of how complex an idea is, it needs to be reflected in a short name.

### Naming at a Glance

Each kind links to its rule.

| Kind                                                                                                                                                                                                                                                                                                                                     | Convention                                      | Example                   |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- | ------------------------- |
| [Variables, functions, properties](#the-default-word-separation-style-for-javascript-identifiers-is-lowercamelcase)                                                                                                                                                                                                                      | lowerCamelCase                                  | `fooBar`                  |
| [Classes](#name-classes-like-data-nounal-in-uppercamelcase-and-without-a-leading-verb)                                                                                                                                                                                                                                                   | UpperCamelCase noun                             | `RedButton`               |
| [Functions](#when-naming-functions-other-than-classes-first-consider-the-data-that-the-function-acts-on-next-follow-the-same-naming-instructions-for-data-identifiers-explained-above-next-add-an-action-verb-or-preposition-as-a-prefix-to-the-name-the-action-verb-or-preposition-should-describe-the-functions-operation-on-the-data) | Action word, then the data                      | `getColor`, `lamp.on()`   |
| [Callbacks](#a-function-passed-as-a-callback-can-take-a-nounal-name-such-as-listener-or-handler)                                                                                                                                                                                                                                         | A noun is acceptable                            | `listener`                |
| [Booleans](#give-a-boolean-a-name-that-sounds-like-a-boolean-an-is-prefix-is-one-option)                                                                                                                                                                                                                                                 | Sounds like a boolean                           | `isValid`, `hasRanch`     |
| [Deeply immutable constants](#use-uppercase-and-snake_case-for-deeply-immutable-constants)                                                                                                                                                                                                                                               | UPPER_SNAKE_CASE                                | `PI`                      |
| [Enums](#fake-the-enum-data-type-using-these-rules)                                                                                                                                                                                                                                                                                      | UpperCamelCase object, UPPER_SNAKE_CASE keys    | `BigCarCompanies.TESLA`   |
| [DOM references](#for-references-to-dom-elements-append-dom-to-the-name)                                                                                                                                                                                                                                                                 | `DOM` suffix                                    | `buttonDOM`               |
| [Abbreviations](#abbreviations-acronyms-and-initialisms-stay-uppercase-only-at-the-end-of-a-compound-name-anywhere-else-capitalize-them-like-an-ordinary-word)                                                                                                                                                                           | Uppercase only at the end                       | `userID`, `parseUrlState` |
| [Event types](#prefer-verbal-event-names-in-other-words-the-name-should-begin-or-end-with-a-verb-or-verb-like-word)                                                                                                                                                                                                                      | Verbal                                          | `menuOpen`                |
| [Cancelable events](#for-events-that-can-be-canceled-prefer-names-that-have-the-present-participle-ing-appended-to-the-event-name)                                                                                                                                                                                                       | `-ing` suffix                                   | `loading`                 |
| [Listener-adding functions](#prefer-to-name-a-function-that-adds-listeners-for-an-event-type-on_-for-event-emitters-that-dispatch-generally-on-all-events-prefer-the-name-subscribe_)                                                                                                                                                    | `on`, or `subscribe` for all events             | `on(type, handler)`       |
| [Event handlers](#name-event-handler-functions-on--the-event-name-the-entire-name-should-use-the-standard-lowercamelcase-convention)                                                                                                                                                                                                     | `on` + the event                                | `onClick`                 |
| [Middleware](#name-middleware-by-what-it-does-with-the-request)                                                                                                                                                                                                                                                                          | `handle`, `process`, or `handleValidate` prefix | `handleUserAuthCheck`     |
| [Object factories](#for-object-factories-prefer-names-using-the-format-create--object-name)                                                                                                                                                                                                                                              | `create` + the object                           | `createPerson`            |
| [Mixin objects](#for-mixin-objects--objects-intended-for-object-composition--prefer-names-using-the-format-nounal-name--mixin)                                                                                                                                                                                                           | Noun + `Mixin`                                  | `eventEmitterMixin`       |
| [Functional mixins](#for-functional-mixins--functions-intended-to-add-behavior-to-objects--prefer-names-using-the-format-mix--a-verbal-description-of-what-the-mixin-does)                                                                                                                                                               | `mix` + what it adds                            | `mixColor`                |
| [Plugin hooks](#for-plugins-that-add-functionality-to-a-framework-prefer-naming-their-hook-methods-by-using-a-leading-register-and-a-descriptor)                                                                                                                                                                                         | `register` + a descriptor                       | `registerRoutes`          |
| [Module initializers](#for-modules-that-require-initialization-and-do-not-export-an-api-or-return-anything-prefer-to-export-a-single-function-that-performs-the-initialization-named-initialize-plus-what-it-initializes)                                                                                                                | `initialize` + the subject                      | `initializeRouter`        |
| [Exports](#prefer-exported-identifier-names-that-are-specific-enough-to-not-easily-collide-with-other-module-apis)                                                                                                                                                                                                                       | Specific enough not to collide                  | `addResizeListener`       |
| [Rest properties](#when-using-rest-syntax-in-a-destructuring-assignment-for-arguments-prefer-to-name-the-rest-properties-props-in-an-object-that-holds-only-optional-parameters-name-them-optprops)                                                                                                                                      | `props`, or `optProps` for optional ones        | `...props`                |
| [Types](#when-creating-types-in-jsdoc-leave-the-word-type-off-the-name)                                                                                                                                                                                                                                                                  | No `Type` suffix                                | `Point`                   |
| [Entity types](#map-database-schema-to-types-defined-in-jsdoc-such-types-are-entity-types)                                                                                                                                                                                                                                               | `Entity` suffix                                 | `UserEntity`              |
| [Files](#when-naming-files)                                                                                                                                                                                                                                                                                                              | kebab-case                                      | `page-summary.js`         |
| [Constant and enum files](#define-constants-and-enums-in-the-file-where-they-are-used-promote-them-to-types-when-code-across-domains-shares-them)                                                                                                                                                                                        | `-enums` suffix                                 | `entity-enums.js`         |

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### General Naming

#### Prefer names that are as short as possible but as long as necessary. Aim for intuitive names that are also descriptive.

Clarity is king when creating names.

> Remember that readers may not be fluent in English. Do not show off your dictionary/thesaurus skills.

> What is an intuitive name? It is a name that other developers will recognize and know its meaning.

> What is a descriptive name? It is a name that provides adequate detail.

```javascript
// discouraged - not intuitive
let bn;
let pulchritudinousPerson;

// preferred
let button;
let prettyPerson;

// discouraged - not descriptive
let asset;
let data;

// preferred
let icon;
let personData;
```

#### The default word-separation style for JavaScript identifiers is lowerCamelCase.

Exceptions are clearly stated in this manual.

> Why? lowerCamelCase is the standard convention.

```javascript
// lowerCamelCase
let fooBar;

function getColor() {}
```

#### Abbreviations (acronyms and initialisms) are acceptable as long as they are familiar to other developers.

```javascript
// acceptable - nearly everyone knows these abbreviations
let usa;
let nasa;
```

#### Abbreviations (acronyms and initialisms) stay uppercase only at the end of a compound name. Anywhere else, capitalize them like an ordinary word.

> Why? To be consistent with this manual's naming rules. For example, uppercase has a specific meaning in this manual and contravening this meaning because the name is an abbreviation is confusing. At the end of a compound name, the uppercase abbreviation cannot be mistaken for anything else.

```javascript
// avoid
const FBI = {};
const HTTPGet = {};
class NASA {}
const userId = 10;
function parseURLState() {}
function createCSSPlugin() {}

// good
const fbi = {}; // lowercase names for objects
const httpGet = {}; // lowerCamelCase for compound names
class Nasa {} // UpperCamelCase for classes
const userID = 10; // abbreviation ends the compound name
const buttonDOM = fe("button");
function buildStateURL() {}
function getID() {}
function parseUrlState() {}
function createCssPlugin() {}
```

#### Prefer positive names.

Use `isOnline` instead of `isOffline`.

> Why? For negative names, signaling `true` requires a double negative: `!isOffline`, which is confusing.

```javascript
// discouraged
let hasLoginFailed;

// preferred
let hasLoginSucceeded;
```

#### Minimize the use of architectural terms like "model", "view", or "controller" in identifiers.

Names should aim to be more specific than broad architectural abstractions. Technical-category folders, such as `/controllers` and `/views`, are the exception: there the term names the category.

> Why? These terms are too generic and usually lead to confusion and poor organization.

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Identifiers

The naming rules below rest on a few ideas about identifiers and their contexts.

**Identifiers (names) in JavaScript refer to data or functions that act on data.**

```javascript
const articles = {
  users: [],
};

class Foo {}

function bar() {}
```

**Identifiers' referenced data has many different _contexts_.**

> What is a context? A context is a category of ideas, problems, or activities that the data could be useful within. Data has many different contexts.

> Example: assume we have data that is a brand of running shoes. The possible values for the data are "nike" | "adidas" | "converse". The number of contexts for this data is infinite: sports, shoes, basketball, winning, losing, football, rubber, stitching, running, performance, brands, shoe companies, etc.

> Example 2: assume we have data that is the value of π. The number of contexts for this data is infinite: math, geometry, artillery, homework, long, memorization, etc.

**Some contexts are more specific than other contexts.**

> What is a more specific context? A sub-context within a broader context. In other words, a context that is a subset of another context.

> Taking the example above using shoe brands, the context of "basketball" is more specific than "sports" because all of the ideas, problems and activities of basketball are also contained within the context of "sports".

Programming Example - the constant `PI` has the context of class `Foo` and the context of method `bar`. The `bar` context is more specific than the `Foo` context because `bar` is contained within `Foo`. Restated, the context of `Foo` contains the context of `bar`, which makes `bar` a sub-context and more specific than `Foo`.

```javascript
// context
class Foo {
  // context
  bar() {
    // data
    const PI = 3.14159;
  }
}
```

**Some contexts are more relevant than others.**

> What is a more relevant context? A relevant context for data is the context that the data is currently useful for. Imagine GPS coordinate data. GPS data has the contexts of dropping bombs and locating endangered baby seals. However, both of these contexts would never be relevant at the same time (I would hope).

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Naming Data

#### When creating a name for a data identifier, consider the relevant contexts for the referenced data. Next, consider the relevant contexts in the order of their specificity. Next, prefer to create a name by listing these contexts from left to right in descending order of specificity.

Contexts are nounal because they are _things_.

#### Avoid including irrelevant contexts in the name.

If you have more than two contexts in the name, consider if the remaining contexts are necessary.

#### Do not include a context in a name that is implicit from the surrounding code.

In other words, the context that surrounds a name can be viewed as part of the name; thus, repeating it is often unnecessary.

> Note, even the file system can provide implicit context.

```javascript
// avoid
function createUserProfile() {
  const userProfileID = 10;
}

// good - user profile context is clear - unnecessary
function createUserProfile() {
  const id = 10;
}
```

#### Add prepositions, helping and linking verbs, or adjectives to contexts to provide additional information about a context or how multiple contexts relate to one another.

Common examples are "min", "max", "prev", "next", "had", "will", "is", "does", etc.

```javascript
// acceptable - "in" is a preposition relating address and database
let addressInDatabase;

// acceptable - "primary" is an adjective for user
let primaryUser;

// acceptable - "has" is a helping verb relating salad and ranch
let saladHasRanch;
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Naming Functions

#### When naming functions other than classes, first consider the data that the function acts on. Next, follow the same naming instructions for data identifiers explained above. Next, add an action verb or preposition as a prefix to the name. The action verb or preposition should describe the function's operation on the data.

This is the only place in identifier names that an action verb appears.

Common examples are: "get", "set", "fetch", "remove", "add", "delete", etc. _handle_ is reserved for [middleware](#name-middleware-by-what-it-does-with-the-request), and _on_ for [event handlers](#name-event-handler-functions-on--the-event-name-the-entire-name-should-use-the-standard-lowercamelcase-convention).

> Why an action verb? Functions are actions and behavior, just like verbs.

> Why a preposition? Prepositions typically relate different nouns which is akin to a function acting on data inputs and creating data outputs.

```javascript
// discouraged
const isTrue = () => {}; // "is" is not an action verb

// preferred
function getColor() {}
const obj = {
  calcTip() {},
};
const createCar = function () {};
function testUserData() {}
```

#### The leading word names an action in the domain. It does not have to be a strict English verb.

> Why? The name exists to say what the function does to the data. A word the domain already uses for that action says it more clearly than a grammatically correct substitute.

```javascript
// good - "on" and "off" are what a switch does, as in "power on"
const lamp = {
  on() {},
  off() {},
};
```

#### Name classes like data: nounal, in UpperCamelCase, and without a leading verb.

> Why? Classes create data (objects), and UpperCamelCase is the standard convention for them.

```javascript
// avoid
class foo {}
class CreateCar {}

// good
class Foo {}
class Car {}
```

#### A function passed as a callback can take a nounal name, such as `listener` or `handler`.

In this context, the function is a "thing" being passed around rather than an action the code performs.

> Why? Callbacks using verbal names can sometimes feel awkward.

```javascript
// avoid - a nounal name for a function the code calls directly
function userData() {}

userData();

// acceptable - the callback is a thing being stored
function addListener(listener) {
  listeners.push(listener);
}
```

#### Names for methods of an object typically have shorter names than standalone named functions because methods have the object name as context.

Standalone named functions do not get the implicit context from the object name.

On the plus side, standalone named functions are easily minified.

```javascript
export class Car {
  // drive inherits the context of Car
  drive() {}
}

// standalone function name is longer because it lacks the context provided
// by the class name
export function driveCar() {}
```

Exported names need enough context to survive being imported elsewhere. See [Module Exports](#prefer-exported-identifier-names-that-are-specific-enough-to-not-easily-collide-with-other-module-apis).

**[⬆ JavaScript and Node](#javascript-and-node)**

---

## Storybook Design, Code Order

#### Prefer to write source code using storybook design.

Storybook design is the idea that source code should read as a story. Without pushing the analogy too far, when a reader scans the source code in a file/module, the purpose of the code should be clear and logical: what is the interface, how is the code interacted with, what does it do, why do I care?

The following rules are designed to support this idea. However, thinking beyond rules, keep the idea of storybook design in mind when writing code.

#### Prefer to declare and initialize variables where they are needed. For variables intended for use in a nested block, prefer to declare them above and as close as possible to the nested block where they are used.

> Why? Since `let` and `const` are not hoisted, always declaring variables at the top of the enclosing block is no longer needed. Declaring variables where they are needed minimizes their scope, reduces variable span, and reduces variable live time.

> However, if in one's discretion, burying a variable declaration and initialization deep within complex code is unclear, then trust your judgment and move the declaration and initialization closer to the top of the enclosing scope.

Example - variable intended for use in the same block where defined:

```javascript
// discouraged
function foo(goo) {
  let bar = 10; // bar is not needed yet

  if (goo) return false;
}

// preferred - no need to declare a variable before it is used
function foo(goo) {
  if (goo) return false;

  let bar = 10;
}
```

Example - variable intended for use in a nested block:

```javascript
// discouraged - bar defined below the nested block where it is used
function foo() {
  return bar;
}

const bar = 10;

// preferred - bar defined above and close to the nested block where it is used
const bar = 10;

function foo() {
  return bar;
}
```

#### Prefer to define a function below its call site and as close as possible to its call site.

When a function has multiple call sites, place the function definition as close as possible to the first call site.

At a module's top level, exported functions come first, so a helper goes below all of them rather than directly below its caller. See [Order a module's top level](#order-a-modules-top-level-as-follows).

This concept applies to functions defined on an object literal, class methods, function expressions, and function declarations across a module.

> Why? When using this technique, function calls are typically encountered in the code before the function is defined. Therefore, the reader may be able to determine the purpose of the function from the name alone. This way, if the reader encounters the function definition below they have the option of skipping peering into the implementation; thus saving time and brainpower.<br><br>When this technique is coupled with declaring module exports where they are defined, the module presents itself in an auto-documenting manner.

However, sometimes it may be advisable to define a function farther away from its call site to avoid breaking up a logical block of code. Use your discretion.

```javascript
// preferred
{
  function a() {
    b();
    c();
  }

  // called by a() so goes below a()
  function b() {
    c();
  }

  // called by a() and b() so goes below both
  function c() {}
}

// same idea for methods of an object literal
const obj = {
  a() {
    this.b();
    this.c();
  },
  b() {
    this.c();
  },
  c() {},
};

// same idea for prototype methods
class Foo {
  a() {
    this.b();
    this.c();
  }

  b() {
    this.c();
  }

  c() {}
}

// discouraged
function foo() {
  bar();
}

function goo() {}

function bar() {} // further away than necessary from foo()

// preferred - bar is defined close to foo()
function foo() {
  bar();
}

function bar() {}

function goo() {}
```

Example - module code; notice how a reader can scan the exports first, then the helpers they depend on, in the order they are called:

```javascript
export function foo() {
  a();
  b();
}

export class Bar {
  constructor() {
    c();
  }
}

function a() {}

function b() {}

function c() {}
```

Example - Function declaration moved farther away from call site to facilitate the logical flow of initialization code.

```javascript
initA();
aToB();
bToC();

function initA() {}

function aToB() {}

function bToC() {}
```

#### When ordering sets of statements/data, which includes variable declarations, object (including class) methods/properties, values in a destructuring assignment, or any other set of statements/data, prefer to define the order using the following guidelines in descending order of importance:

- **Define dependent members above the members they depend on (if possible).**
- **Keep related API functions like `addEventListener` and `removeEventListener` close together.**
- **Place public members above private members.**
- **Place object properties above object methods.**

> Why? These rules are intended as a catch-all rule to help resolve how to order your code.

> Why push public members towards the top? The API should be obvious to a reader.

```javascript
// preferred - object properties above object methods
const api = {
  name: "Calvin",

  foo: 1,

  bar() {},

  drive() {},
};

// preferred - place dependent object property above object property depended
// upon
const api = {
  getUser() {
    return this.user;
  },

  user: "Jake",
};

// preferred - group api methods in expected order they would be called
const api = {
  addEventListener() {},

  removeEventListener() {},
};

// preferred - place public method above private method
class Api {
  getName() {}

  #sortData() {}
}

// preferred - export (public) statement above module private statement
export const PI = 3.14159;

const derivedPi = 22 / 7;
```

#### Do not worry about sorting by alpha or any arbitrary ordering system.

> Why? These ordering systems create a lot of overhead for very little gained.

```javascript
// discouraged - no need to arbitrarily sort by alpha
let a;
let b;
let c;
let d;
let e;
let f;
let g;
```

#### Order a module's top level as follows:

1. **[Imports](#prefer-to-order-imports-in-the-following-way).**
1. **`@typedef` and `@import` annotations.**
1. **Exported variables and constants.**
1. **Module variables and constants.**
1. **[Code that runs when the module loads](#place-code-that-runs-when-the-module-loads-after-the-modules-variables-and-above-its-functions).**
1. **Functions: exported functions first, then helpers in the order they are called.**

A module variable that only one function uses goes directly above that function instead.

```javascript
import "./styles/menu.css";

import { readFile } from "node:fs/promises";

/** @import { Item } from "./items.js" */

export const MENU_LIMIT = 10;

const cache = new Map();

export function openMenu() {
  loadItems();
}

let lastClosed = 0;

export function closeMenu() {
  lastClosed = Date.now();
}

function loadItems() {}
```

#### In router files, define GET routes, then POST routes.

A route that sends a payload has the payload's `@typedef` directly above it, as [Define a route's payload](#define-a-routes-payload-with-a-typedef-directly-above-the-route) describes.

Other ordering rules sit beside the code they order:

- [Class members](#prefer-the-following-code-order-inside-a-class-definition).
- [Imports](#prefer-to-order-imports-in-the-following-way).
- [`const` declarations above `let` declarations](#for-a-sequence-of-variable-declarations-prefer-to-group-const-declarations-above-grouped-let-declarations).
- [`@typedef` and `@import` annotations](#place-typedef-and-import-annotations-at-the-top-of-the-module-below-the-imports).
- Data and service functions, in CRUD order, under [Common technical categories](#common-technical-categories-and-subfolders).

**[⬆ JavaScript and Node](#javascript-and-node)**

---

## Code as Documentation

#### Adding unnecessary code for documentation purposes is discouraged. Use code comments or documentation comments (more later) instead.

Note that clarity and documentation are different concepts. Additional code that substantially improves clarity is generally preferred. Additional code that exists to document how the code works or how the code is used is discouraged.

This is a key rule that will help guide many decisions as to how to write code.

> Why? Unnecessary code for documentation can ultimately result in code that is less clear due to there being more code. Also, unnecessary code hurts performance due to larger package sizes.

```javascript
// discouraged - getA() is doing nothing but documenting obj.a
const obj = {
  a: 10,

  getA() {
    return this.a;
  },
};

// preferred
const obj = {
  /**
   * @readonly
   */
  a: 10,
};

// discouraged - no behavior; just creating references to document they exist
class Data {
  constructor() {
    this.a;
    this.b;
  }
}
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

## JavaScript Features

### Whitespace

#### Prefer placing a blank line above a statement that is a different type or serves a different purpose than the statement that precedes it unless it is on the first line of a block. In other words, prefer logical groupings of statements by using blank lines to separate different groups.

For example, a sequence of simple `let` declarations does not need blank lines because they are the same type of statement and serve the same purpose. However, if they were followed by a `for` loop, a blank line above the loop is advised since the `for` loop is different from a `let` declaration and serves a different purpose.

This is just a general advisory for blank lines, and more specific whitespace rules in this manual may override this general preference. Also, this is a very discretionary rule, and a developer's discretion is paramount.

> Why use blank lines? Think of the blank line as a comma in the English language. A comma provides a slight separation between words, phrases, and clauses; similarly, a blank line in JavaScript can show some additional separation between statements. Often, the application of blank lines is a subtle and vital element of a developer's craft like the comma is to a writer.

```javascript
// preferred
const foo = 1;
const bar = 2;

let x = 1;
let y = 2;

// blank line because a function expression is substantively different than a
// simple let declaration
let fn = () => 5;

if (fn() === 5) throw new Error();

for (;;) {}
```

#### For statements that redirect control flow:

- **Prefer to place an empty line above unless it is on the first line of a block.**
- **Prefer to place an empty line below unless it is on the last line of a block.**

For example, place empty lines above and below statements like `return`, `break`, `continue`, and `throw`.

> Why? The blank line draws more attention to a statement that is having a consequential effect on the control flow of the program.

```javascript
// discouraged
function fn(isDone) {
  if (isDone) return; // missing blank line below
  const foo = 1;
  return foo; // missing blank line above
}

for (let i = 0; i < 10; i++) {
  if (i === 5) {
    log(i);
    break; // missing blank line above
  }
}

// preferred
function fn(isDone) {
  if (isDone) return;

  const foo = 1;

  return foo;
}

for (let i = 0; i < 10; i++) {
  if (i === 5) {
    log(i);

    break;
  }
}
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Control Statements and Structures

#### Prefer to drop unnecessary braces for control structures except for conditional statements with more than one branch.

```javascript
// discouraged
if (foo === "bar") {
  console.log();
}

// preferred
if (foo === "bar") console.log();

// discouraged
if (foo === "bar") console.log("bar");
else console.log("not bar");

// preferred - always use braces for multiple branches
if (foo === "bar") {
  console.log("bar");
} else {
  console.log("not bar");
}
```

#### Prefer `switch` statements to `if` and `else` statements when you have four or more conditions.

Leave a blank line between each `case` statement, but do not have a blank line above the `break` statement. This is an exception to the [control flow](#for-statements-that-redirect-control-flow) rule.

```javascript
// discouraged
if (foo === 1) {
} else if (foo === 2) {
} else if (foo === 3) {
} else {
}

// preferred
switch (foo) {
  case 1:
    break;

  case 2:
    break;

  case 3:
    break;

  default:
}
```

#### Prefer `for-of` statements when looping through iterables.

> Why? Since JavaScript allows the creation of custom iterables that can be looped over via `for-of`, it makes sense to prefer `for-of` as a standard looping mechanism.

```javascript
const arr = [1, 2, 3];

// discouraged
for (let i = 0; i < arr.length; i++) {
  console.log(arr[i]);
}

// preferred
for (const element of arr) {
  console.log(element);
}
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Exceptions

#### Throw `Error` objects, or objects of a type derived from `Error`, rather than handling errors some other way.

Avoid custom error handling, such as throwing strings.

> Why? The language provides an error-handling technique that is widely understood by developers. Using custom error handling techniques is unnecessary.

```javascript
// avoid
throw "error";

// good
throw new Error("error");
```

#### Prefer to create errors with a message. The message should use proper grammar.

> Why? The error message helps to quickly understand the error.

```javascript
// discouraged
throw new Error();

// discouraged
throw new Error("no user input");

// preferred
throw new Error("No user input.");
```

#### Prefer to have non-empty catch blocks.

If one believes that an empty catch block is appropriate, leave a comment explaining why.

> Why? Ignoring errors is unusual and requires justification.

```javascript
// discouraged
try {
  errorThrowingCode();
} catch {}
```

#### Prefer to omit the catch error argument if the argument is not used.

> Why? Its omission is allowed by the language and is more concise.

```javascript
// discouraged
try {
} catch (err) {
  log("error");
}

// preferred
try {
} catch {
  log("error");
}
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Operators

#### Prefer strict equality operators like `===` and `!==` when performing comparisons.

> Why? If abstract and strict comparison operators are mixed, it can be easy for a conscientious developer to confuse them. Using only strict equality frees one's mind from needing to be careful to catch the difference between `==` and `===`.

```javascript
// discouraged
let foo = bar == 1 ? goo : car;

// preferred
const foo = bar === 1 ? goo : car;
```

#### For conditional statements like `if` comparisons, prefer using shortcut "truthy" checks over explicit comparisons when applicable.

> Why? Truthy checks are concise and consistent. Learning the rules of type coercion to boolean values requires some effort, but it is worthwhile. Especially since it prevents one from being confused when reading the abundant code out in the wild that uses truthy checks.

```javascript
// discouraged
if (str === "") {
}
if (bool === true) {
}

// preferred
if (str) {
}
if (bool) {
}
```

#### Prefer control structures (`if` statements, etc.) over operators (`|| && ? :`, etc.) when the expression's return value is not used.

> Why? Semantically, operators are intended for expressions, not statements, and should be used sparingly when managing control flow rather than returning values.

```javascript
// discouraged
!isTrue && start();
!isTrue ? start() : null;

// preferred
if (!isTrue) start();

// acceptable - expression's return value is used
const foo = !isTrue && start();
const bar = !isTrue ? start() : false;
```

#### Prefer control statements to break up complex expressions.

Be wary of complex nested logical and conditional operators.

> Why? Nested operators can be very difficult to comprehend.

```javascript
// discouraged
let value = isTrue ? (check() ? 10 : isString() ? 5 : 1) : 1;

// preferred
const value = (() => {
  if (isTrue && check()) return 10;

  if (isString()) return 5;

  return 1;
})();
```

#### Prefer the unary arithmetic operators (`++` and `--`) where applicable.

Be certain you understand how prefix versus postfix unary operators differ.

> Why prefer unary arithmetic operators? They are expressive, concise, and fundamental to the language.

```javascript
// discouraged
num += 1;
num -= 1;

// preferred
num++;
num--;
--num;
++num;
```

#### Include parentheses when applying the `new` operator to a class.

> Why? For consistency and because omitting the parentheses may result in subtle errors.

```javascript
// good
const foo = new Foo();
```

#### If using bitwise operators, leave a comment describing their usage.

> Why? Most mere mortals will not immediately understand bitwise operations.

```javascript
let num = 10;

// avoid - no explanatory comment
(num & 1) === 0;

// good
// true if even
(num & 1) === 0;
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Primitive Types and Built-Ins

#### Prefer creating regular expressions via a regular expression literal.

> Why? The literal is faster, clearer, and a bit more concise.

```javascript
// discouraged
const re = new RegExp("ab+c");

// preferred
const re = /ab+c/;
```

#### Never create primitives by using the new operator on primitive object wrappers.

> Why? The created value is not a primitive; it is an object. This is extremely confusing and should be avoided. The objects are also slower than true primitives.

```javascript
// avoid
const num = new Number(0);
const str = new String("");
const bool = new Boolean(false);

console.log(typeof num); // "object"
console.log(typeof str); // "object"
console.log(typeof bool); // "object"

if (num) console.log("yes, I am truthy");
if (str) console.log("yes, I am truthy");
if (bool) console.log("yes, I am truthy");

// good
const num = 0;
const str = "";
const bool = false;

console.log(typeof num); // "number"
console.log(typeof str); // "string"
console.log(typeof bool); // "boolean"

if (!num) console.log("no, I am not truthy");
if (!str) console.log("no, I am not truthy");
if (!bool) console.log("no, I am not truthy");
```

#### Prefer to convert data to a primitive type by explicitly passing the data as an argument to an object wrapper function.

Booleans are the exception; see the next rule.

> Why use object wrapper functions for conversion? This technique is more evident because it uses explicit conversion rather than implicit coercion techniques.

```javascript
// discouraged
const str = 0 + "";

// preferred
const str = String(0);
```

#### Prefer to use two logical NOT operators (`!`) to perform boolean type conversion.

> Why? This technique is concise, clear, and effective.

```javascript
const num = 10;

// discouraged
const bool = new Boolean(num);
const bool = Boolean(num);

// preferred
const bool = !!num;
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Strings

#### Prefer to allow string literals to overflow the line width rather than placing them across multiple lines.

> Why? Broken strings are difficult to maintain and can be less obvious to readers.

```javascript
// discouraged
const kennedy =
  "We choose to go to the moon. We choose to go to the moon in this decade \
and do the other things, not because they are easy, but because they are \
hard ...";

const kennedy =
  "We choose to go to the moon. We choose to go to the moon in this decade" +
  " and do the other things, not because they are easy, but because they are" +
  " hard ...";

// preferred
const kennedy =
  "We choose to go to the moon. We choose to go to the moon in this decade and do the other things, not because they are easy, but because they are hard ...";
```

#### Prefer template literals/strings over string concatenation.

> Why? Template strings support convenient features, use a standard syntax, and are easier to make changes to.

```javascript
const foo = "foo";
const bar = "bar";

// discouraged
const str = foo + " " + bar;

// preferred
const str = `${foo} ${bar}`;
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Variables

#### Declare variables with `const` or `let`, never `var`. Use `const` by default. Use `let` only if a variable needs to be reassigned.

> Why? Both declaration types avoid the confusion that stems from functional hoisting. `let` can accomplish everything `var` can, and its block scope is more obvious than functional scoping.

```javascript
// avoid
var foo = "bar";

// good
const foo = "bar";

// good - reassigned later
let foo = "bar";
```

#### Use one declaration per variable.

> Why? By decoupling variable declarations, it is easier to add new declarations and to locate variables. Also, one declaration per variable makes it less tempting to define all variables in one place rather than above where they are needed as dictated by storybook design.

```javascript
// avoid
let foo, bar;

const goo = 1,
  car = 2;

// good
let foo;
let bar;

const goo = 1;
const car = 2;
```

#### For a sequence of variable declarations, prefer to group `const` declarations above grouped `let` declarations.

> Why? Consistency. Also, mixed-up declarations are ugly.

```javascript
// discouraged
const foo = 1;
let bar;
const goo = 2;
let car;

// preferred
const foo = 1;
const goo = 2;

let bar;
let car;
```

#### Use UPPERCASE and snake_case for deeply immutable constants.

> Why? This is the standard convention.

> What is deeply immutable? If the value is determined at write-time, it is probably deeply immutable. Conversely, if the value is determined at runtime, or it could change, then it is probably not deeply immutable.

```javascript
// avoid - not deeply immutable; could change later
const FAV_NUMBER = 7;
const LAST_USER_BIRTHDAY = "8.8.2019";
const COLOR = "red";

// good
const PI = 3.14159;
const FELIX_BIRTHDAY = "8.8.2019";
const RED = "red";
```

#### Give a boolean a name that sounds like a boolean. An _is_ prefix is one option.

Other common forms are _has_, _can_, and _should_.

> Why? A reader can tell from the name alone that the value is true or false.

```javascript
// discouraged - could hold anything
const valid = true;
const ranch = true;

// preferred
const isValid = true;
const hasRanch = true;
const canEdit = true;
```

#### For references to DOM elements, append "DOM" to the name.

> Why? It is useful to have a quick convention to spot DOM elements in code.

```javascript
// avoid
const div = document.createElement("div");

// good
const divDOM = document.createElement("div");
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Enums

#### Fake the enum data type using these rules:

- **A `const` variable assigned to an object literal.**
- **The variable identifier is named using UpperCamelCase.**
- **Property names are UPPERCASE snake_case.**
- **Give each property a string value that identifies the property.**

> Why? This technique is a reasonable compromise to fake the enum data type in JavaScript. It lacks guards to prevent different properties from having the same value, and it lacks a simple membership test, but it is simple and intuitive to use.

```javascript
const BigCarCompanies = {
  TESLA: "tesla",
  TOYOTA: "toyota",
  VOLKSWAGEN: "volkswagen",
};
```

#### Define constants and enums in the file where they are used. Promote them to `/types` when code across domains shares them.

A promoted file takes an `-enums` postfix on the filename. This is the same placement as [types](#define-types-where-they-are-implemented-promote-a-type-to-types-when-a-consumer-would-benefit-from-an-easy-place-to-find-it).

```
# good
/types
  /http-status-codes-enums.js
  /entity-enums.js
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Objects

#### Prefer to create objects using literal syntax.

> Why? The literal syntax is concise and fast.

```javascript
// discouraged
const obj = new Object();

// preferred
const obj = {};
```

#### Prefer placing an object literal on a single line if it fits within the line width. However, format the object as a block-like structure if, in one's discretion, clarity is substantively improved.

> Why? Being concise is generally superior as long as clarity is preserved. However, clarity is paramount; trust your judgment.

```javascript
// discouraged
const obj = {
  foo: 1,
  bar: 2,
};

// preferred - assuming the single line version is clear
const obj = { foo: 1, bar: 2 };

// discouraged
const arr = [
  {
    foo: 1,
  },
];

// preferred - assuming the single line version is clear
const arr = [{ foo: 1 }];
```

#### For pure data POJOs, prefer object literals that do not have empty rows.

> Why? The lack of empty rows makes the object look more like a data structure.

```javascript
// discouraged
const foo = {
  name: "Jake",

  sonOne: "Felix",

  sonTwo: "Calvin",

  doggo: "Laika",
};

// preferred
const foo = {
  name: "Jake",
  sonOne: "Felix",
  sonTwo: "Calvin",
  doggo: "Laika",
};
```

#### For objects that have methods, prefer placing empty rows between all properties.

> Why? The empty rows make the object look more like an API.

```javascript
// discouraged
const foo = {
  birthday: "8.8.2019",
  getAge() {},
  getHeight() {},
};

// preferred
const foo = {
  birthday: "8.8.2019",

  getAge() {},

  getHeight() {},
};
```

#### Prefer dot notation `.` to access object properties over bracket notation `[""]`.

> Why? Dot notation avoids adding the noisy quotations required by bracket notation.

```javascript
// discouraged
const foo = obj["foo"];

// preferred
const foo = obj.foo;
```

#### Avoid using special characters in object property names.

> Why? Special characters require bracket notation to access object properties.

```javascript
// avoid
const goo = obj["foo-bar"];

// good
const goo = obj.fooBar;
```

#### Prefer to create all object properties in one place.

This preference includes dynamic property names.

> Why? Grouped properties make it easier to understand the object's purpose.

```javascript
// discouraged
const obj = {};
obj.foo = 1;
obj[getKey("bar")] = 2;

// preferred
const obj = {
  foo: 1,
  [getKey("bar")]: 2,
};
```

#### Prefer object property shorthand.

> Why? Shorthand is descriptive and concise.

```javascript
const foo = "bar";

// discouraged
const obj = {
  addBar: function (value) {
    return value * 2;
  },

  foo: foo,
};

// preferred
const obj = {
  addBar(value) {
    return value * 2;
  },

  foo,
};
```

#### Prefer the spread operator to copy objects.

> Why? The spread operator is concise and avoids additional mutations.

```javascript
const obj = { a: 1, b: 2 };

// discouraged
const newObj = Object.assign({}, obj);

// preferred
const newObj = { ...obj };
```

#### Prefer destructuring to access object properties.

> Why? Destructuring is concise and clear.

```javascript
const obj = { a: 1, b: 2 };

// discouraged
const a = obj.a;
const b = obj.b;
const val1 = obj.a;
const val2 = obj.b;

// preferred
const { a, b, a: val1, b: val2 } = obj;
```

#### For mixin objects — objects intended for object composition — prefer names using the format: nounal name + "Mixin".

> Why? This nomenclature clearly states the purpose of a mixin and signals that these objects are intended to be used with object composition.

```javascript
// preferred
const eventEmitterMixin = {
  addEvent() {},

  removeEvent() {},
};
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Object Concepts

#### Prefer cohesive objects.

If an object has internal state data, the more object methods that use the internal state, the more cohesive the object.

> Why prefer high cohesion? Highly cohesive objects are typically loosely-coupled and adhere to the single responsibility rule.

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Arrays

#### Prefer to create arrays using literal syntax.

> Why? Faster creation time, a simpler syntax, and less error-prone due to the variadic nature of the Array constructor.

```javascript
// discouraged
const arr = new Array();

// preferred
const arr = [];
```

#### Prefer the spread operator when applicable.

This preference includes, but not limited to, (1) copying arrays, (2) converting iterables to arrays, and (3) array concatenation.

> Why? The spread operator is very concise.

```javascript
// copying arrays
const foo = [1, 2, 3];
const bar = [...foo]; // preferred over foo.slice()

// converting iterables to arrays
const items = [...document.querySelectorAll("li")]; // preferred over Array.from()

// array concatenation
let foo = [0, 1, 2];
let bar = [3, 4, 5];

foo = [...foo, ...bar]; // preferred over foo.concat(bar)
```

#### Prefer array destructuring.

Omit variables for unused elements.

> Why? Array destructuring is very concise and clear.

```javascript
const arr = [1, 2, 3, 4, 5];

// discouraged
const value1 = arr[0];
const value2 = arr[1];

// preferred
const [value1, value2] = arr;

// preferred - omit elements not used
const [value1, , , , value5] = arr;
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Events

#### Prefer verbal event names. In other words, the name should begin or end with a verb or verb-like word.

> Why? Events represent actions and processes.

```javascript
// discouraged
const event = { type: "menu" };

// preferred
const event = { type: "menuOpen" };
```

#### Prefer to name a function that adds listeners for an event type _on_. For event emitters that dispatch generally on all events, prefer the name _subscribe_.

```javascript
// discouraged
function addListener(type, handler) {}
function addAllEventHandler(handler) {}

// preferred
function on(type, handler) {}
function subscribe(handler) {}
```

#### Name event handler functions _on_ + the event name. The entire name should use the standard lowerCamelCase convention.

In a class, define event handlers as arrow-function fields, as [Component Lifetime](#component-lifetime) describes.

> Why? This technique makes it easy to recognize an event handler, and it reads as what happens: on click, do this. It also leaves _handle_ free for [middleware](#name-middleware-by-what-it-does-with-the-request).

```javascript
// avoid
function clickListener(event) {}
function handleClick(event) {}

// good
function onClick(event) {}

class Menu {
  #onKeydown = (event) => {};
}
```

#### For events that can be canceled, prefer names that have the present participle `ing` appended to the event name.

> Why? This convention makes it clear that the event is cancellable.

```javascript
addEventListener("loading", (event) => {
  event.preventDefault();
});

dispatchEvent(new Event("loading", { cancelable: true }));
```

#### Prefer object literals for events.

Even if the pertinent return data are primitives.

> Why? It is easier to add new event data in the future, and literals are self-documenting due to the property names.

```javascript
// discouraged
dispatch("Data");

// preferred
dispatch({ data: "Data" });
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Functions

#### Prefer function declarations over function expressions.

Default to function declarations, but remember that function expressions are still useful.

> Why prefer declarations? The principal argument against declarations is that they hoist. However, hoisting can be viewed as an advantage for functions because it allows depended-upon functions to be written under the dependent code, and this is useful because it facilitates code that reads in a top-down manner (storybook design). Also, function declarations require a name, which eliminates the hard-to-track-down bugs that unnamed function expressions create. Finally, the keyword `function` appearing on the left side of the declaration provides clarity to the reader. When a reader scans the source code, the functions are clear. When one assigns all of one's functions to `const` variables, the source is less self-documenting.

> Named functions are the only reliable way to get robust stack inspection.

```javascript
// discouraged
const getValue = function anotherName() {};
const getValue = () => {};

// preferred
function getValue() {}
```

#### Place a blank line above function declarations unless the declaration is on the first line of a block.

```javascript
// avoid
function foo() {}
function bar() {}

// good
function foo() {}

function bar() {}
```

#### Avoid declaring functions inside conditional blocks. Use function expressions instead or rewrite the code.

> Why? In strict mode, which modules always use, a function declared in a block exists only inside that block. That surprises a reader who expects a function declaration to be available across the enclosing function.

```javascript
// avoid
if (true) {
  function checker() {}
}

// acceptable
if (true) {
  const checker = function () {};
}
```

#### When passing multiple values as a single argument or returning multiple values, prefer object literals over arrays.

> Why? An object literal allows each value to have a different name, which facilitates destructuring the return value. Also, it is easier to add new values to an object because arrays couple a value to its position, which makes it harder to add values without breaking any code that relies on the old order.

```javascript
// discouraged
function foo([strValue = "one", numValue = 1] = []) {
  return ["two", 2];
}

// preferred
function foo({ strValue = "one", numValue = 1 } = {}) {
  return {
    strValue: "two",
    numValue: 2,
  };
}
```

#### Use rest parameter syntax for variadic functions.

Avoid relying on the `arguments` object.

> Why? `...` parameters are a real array, unlike the array-like `arguments`.

```javascript
// avoid
function foo() {
  const args = Array.prototype.slice.call(arguments);
}

// good
function foo(...args) {}
```

#### Never name a parameter `arguments`.

Prefer using the term `args`.

> Why? Because of the confusion from shadowing the array-like arguments object.

```javascript
// avoid
function foo(arguments) {}

// good
function foo(args) {}
```

#### When calling a function and a specific value for `this` is not needed, prefer the spread operator over `Function.prototype.apply`.

> Why? The spread operator syntax is concise and prevents the need to provide a dummy `this` value.

```javascript
const arr = [1, 2, 3];

function foo(one, two, three) {}

// discouraged
foo.apply(null, arr);

// preferred
foo(...arr);
```

#### Prefer to place optional parameters after required parameters in the function signature.

> Why? These conventions make it clear to readers what parameters are optional and which are not. Placing optional parameters at the end of the function signature is the standard convention most developers know and expect, and by supplying optional parameters with values, it is even more apparent which parameters are optional and which are not.

```javascript
// discouraged
function foo(bar = 10, car, goo) {}

// preferred
function foo(goo, bar = 10, car = "") {}
```

#### Prefer an object parameter over positional parameters when:

- **The function takes four or more parameters, required and optional together.**
- **The function takes more than one optional parameter. Required parameters can stay positional, followed by an object for the optional ones.**
- **The parameters are likely to change.**

> Why? An object is easier to extend without breaking call sites, and a caller never passes a placeholder for an optional parameter it skips.

```javascript
// discouraged - four positional parameters
function foo(a, b, c, d = 10) {}

// preferred
function foo({ a, b, c, d = 10 } = {}) {}

// discouraged - a placeholder for the skipped optional parameter
function bar(reqA, optA, optB) {}

bar(1, null, 3);

// preferred
function bar(reqA, { optA, optB } = {}) {}

bar(1, { optB: 3 });
```

#### When a function takes an object parameter, put the optional properties in that object rather than in a second, optional object. List the required properties first.

> Why? One object is one thing to build at the call site and one place to look in the signature. Square brackets in the JSDoc already mark which properties are optional. Required first matches the convention for positional parameters.

```javascript
// discouraged
/**
 * @param {Object} arg
 * @param {number} arg.siteID
 * @param {Object} [optArg]
 * @param {number} [optArg.subjectID]
 * @param {string} [optArg.subjectName]
 */
function getFilters({ siteID }, { subjectID, subjectName } = {}) {}

// preferred
/**
 * @param {Object} arg
 * @param {number} arg.siteID
 * @param {number} [arg.subjectID]
 * @param {string} [arg.subjectName]
 */
function getFilters({ siteID, subjectID, subjectName }) {}

// discouraged - an optional property before the required one
function foo({ optA = "a", req } = {}) {}

// preferred
function foo({ req, optA = "a" } = {}) {}
```

#### Parameters do not use default value initializers that create side effects.

> Why? This creates undesirable coupling between function call sites and functions.

```javascript
// avoid
let val = 1;

// ++val changes state outside the function
function foo(bar = ++val) {}

foo();

// good
let val = 1;

function foo(bar = val) {}

foo(++val);
```

#### When using rest syntax in a destructuring assignment for arguments, prefer to name the rest properties "props". In an object that holds only optional parameters, name them "optProps".

> Why? This convention is clear and frees the developer from having to invent a name.

```javascript
// discouraged
function foo({ a, b, optA, ...args }) {}
function bar(a, { optA, optB, ...options } = {}) {}

// preferred
function foo({ a, b, optA, ...props }) {}
function bar(a, { optA, optB, ...optProps } = {}) {}
```

#### Avoid `null` and `undefined` arguments in function calls.

Use an optional parameter instead or change the order of the required parameters.

> Why? They are ugly and noisy.

```javascript
// avoid
function foo(a, b, c) {}

foo(undefined, 1, 2);

// good
function foo(b, c, a) {}

foo(1, 2);
```

#### For global calls in a browser, omit `window`.

> Why? If one couples global calls to `window`, then the JavaScript code only works in the browser environment. Also, it is unnecessarily verbose.

```javascript
// avoid
window.addEventListener("click", (event) => {});

// good
addEventListener("click", (event) => {});
```

#### For functional mixins — functions intended to add behavior to objects — prefer names using the format: "mix" + a verbal description of what the mixin does.

> Why? This nomenclature clearly states the purpose of the function.

```javascript
// preferred
function mixColor(obj) {
  return Object.assign(obj, {
    getColor() {
      return "red";
    },
  });
}

const obj = {
  blackAndWhite() {
    return true;
  },
};
const colorObj = mixColor(obj);
```

#### For plugins that add functionality to a framework, prefer naming their hook methods by using a leading "register" and a descriptor.

```javascript
// preferred
const plugin = {
  registerRoutes(app) {},
};

function startApp(app, plugin) {
  plugin.registerRoutes(app);
}
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Function Concepts

#### Avoid functions that do so much they are hard to understand.

Split a function when a reader can no longer follow what it does, not to reach a target size. Splitting has a cost too: each call to a helper sends the reader away from the code and back, like a paragraph in a novel that sends you to a glossary for every sentence. A longer function that reads top to bottom can be clearer than several short ones.

> Why? A function is what a reader takes in at once. One that does too much forces the reader to hold more than they can.

#### Prefer to break out reusable logic into helper/utility functions.

> Why? DRY code is preferable to WET code.

#### Avoid single-use helper functions unless there is a clear reason for one.

Making a function that is [hard to understand](#avoid-functions-that-do-so-much-they-are-hard-to-understand) easier to follow is a clear reason.

> Why? A helper called once makes the reader jump away from the only code that uses it without any reuse in return.

#### (Optional) Consider adding explicit block scopes inside of function bodies to improve code clarity and isolate variable declarations.

> Why? Limiting a scope's exposure is an extension of the principle of least privilege. Optional blocks are a form of defensive programming.

```javascript
function foo() {
  let x;

  // adding optional block scope to isolate the code block below
  {
    const y = 10;
    for (let i = 0; i < y; i++) {
      x = i;
    }
  }

  return x;
}
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Arrow Functions

#### Prefer arrow function expressions for anonymous functions.

> Why? All things being equal, they offer a more concise syntax.

```javascript
// discouraged
const arr = [1, 2, 3].map(function (x) {
  return x * 2;
});

// preferred
const arr = [1, 2, 3].map((x) => x * 2);

// discouraged
function foo(x, y, z = function () {}) {}

// preferred
function foo(x, y, z = () => {}) {}
```

#### Prefer arrow functions over techniques that use `this` hacks.

In other words, if one needs a lexical `this`, then use arrow functions.

> Why? Arrow functions are an idiomatic way to handle function context.

```javascript
// discouraged
const context = this;
addEventListener("click", function (event) {
  context.onClick();
});

// preferred
addEventListener("click", (event) => {
  this.onClick();
});
```

#### Omit the curly brackets only if the return value is used and there are no side effects.

> Why? Arrow functions are already difficult to read. By requiring brackets and an explicit `return` for more complex functions, confusion is minimized.

```javascript
let foo = 1;
let bar = 2;

// avoid - side effects and the return value is not used
arr.forEach((element) => (foo++, bar++));

// good
arr.forEach((element) => {
  foo++;
  bar++;
});

// avoid - side effects
const newArr = arr.map((element) => (foo++, element * 2));

// good
const newArr = arr.map((element) => {
  foo++;

  return element * 2;
});

// acceptable - return value is used and no side effects
const newArr = arr.map((element) => element * 2);
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Generator Functions

#### Use generators to create custom iterables.

> Why? Generators enable developers to create custom iterables, which is something to be embraced.

```javascript
// good
function* genFunction(start = 0, end = 100, step = 1) {
  let count = 0;

  for (let i = start; i < end; i += step) yield ++count;

  return count;
}
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Classes

#### Use `class` syntax over prototype techniques.

This includes using `extends` for inheritance. Avoid manipulating prototypes directly.

> Why? `class` syntax is clear and easy to understand. Also, since it is the new standard, it is better understood by other developers than ad-hoc techniques.

```javascript
// avoid
function Kls() {}

Kls.prototype.foo = function () {};

// good
class Kls {
  foo() {}
}

// good
class ExtKls extends Kls {}
```

#### Prefer the following code order inside a class definition.

The order of methods within each section should reflect storybook design as defined earlier in this manual.

> Why? Predictable structure is helpful because it reduces the number of decisions the person writing the code has to make, and it helps the reader navigate to sought-out methods.

1. Static public properties
1. Static private properties
1. Static public setter/getter
1. Static private setter/getter
1. Static public methods
1. Static private methods
1. Public properties
1. Private properties
1. Public setter/getter
1. Private setter/getter
1. Constructor
1. Public methods
1. Private methods

> Note - Even though the preference for public methods is above private ones, storybook design may require private methods to be defined above public methods. Storybook design is dispositive.

```javascript
// preferred
class Foo {
  static a;

  static #b;

  static get c() {}

  static set c(value) {}

  static get #d() {}

  static set #d(value) {}

  static e() {}

  static #f() {}

  g = 10;

  #h = 20;

  get i() {}

  set i(value) {}

  get #j() {}

  set #j(value) {}

  constructor() {}

  k() {}

  #l() {}
}
```

#### Prefer to place a blank line after `super` calls when extending.

> Why? The separation makes methods easier to read.

```javascript
// discouraged
class Foo extends Bar {
  constructor() {
    super();
    this.prop = 1;
  }
}

// preferred
class Foo extends Bar {
  constructor() {
    super();

    this.prop = 1;
  }
}
```

#### Place a blank line between methods, getters, and setters.

> Why? The blank line makes it much easier to distinguish the methods.

```javascript
// avoid
class Kls {
  foo() {}
  bar() {}
  goo() {}
}

// good
class Kls {
  foo() {}

  bar() {}

  goo() {}
}
```

#### Avoid empty constructors.

> Why? Habitually defining constructors is a waste of time and bytes.

```javascript
// avoid
class Kls extends Base {
  constructor(...args) {
    super(...args);
  }
}

// good
class Kls extends Base {}
```

#### Use a getter alone for read-only access to internal state, and a getter with a setter to control how that state changes.

```javascript
// acceptable
class Kls {
  #foo = 1;

  get foo() {
    return this.#foo;
  }

  set foo(value) {
    this.#foo = calcFoo(value);
  }
}
```

#### Define getters before setters.

```javascript
// avoid
class Kls {
  set foo(value) {}

  get foo() {}
}

// good
class Kls {
  get foo() {}

  set foo(value) {}
}
```

#### Avoid changing state in getters.

> Why? Changing state in the getter couples call sites to the getter, which is unnecessary and potentially confusing.

```javascript
// avoid
class Kls {
  #count = 0;

  get count() {
    return ++this.#count;
  }
}
```

#### Use idiomatic private properties and methods for classes.

They help document the code and they are easily compressed by minifiers.

```javascript
// good
class Foo {
  #internal = 10;

  #update() {}
}
```

#### A value that only one method uses is a local variable in that method, not a private property.

A property is still right when the value has to survive between calls.

> Why? A property tells the reader to look for other uses across the class. A local variable says the value starts and ends in one method.

```javascript
// avoid - #count is never used outside of bar
class Foo {
  #count;

  bar() {
    this.#count = 10;
  }
}

// good
class Foo {
  bar() {
    const count = 10;
  }
}
```

#### Prefer to define bound methods as properties rather than using `bind` on prototype methods.

When creating instance properties that are functions, define them in the functions section of the class definition rather than the properties section.

> Why? This is a much cleaner syntax.

```javascript
// discouraged
class Kls {
  constructor() {
    this.setProp = this.setProp.bind(this);
  }

  setProp(value) {}
}

// preferred
class Kls {
  setProp = (value) => {};
}

// discouraged - `setProp` points to a function; should be defined in the methods
// section that is below the constructor
class Kls {
  setProp = (value) => {};

  constructor() {}
}

// preferred
class Kls {
  constructor() {}

  setProp = (value) => {};
}
```

#### Prefer class methods that use the `this` variable.

If a method does not use `this`, consider moving it out of the class into a module function.

> Why? This practice promotes cohesive classes that do not violate the single responsibility rule.

```javascript
// discouraged - no `this` is used
class Kls {
  double(value) {
    return value * 2;
  }
}

// preferred - double moved to a module function
class Kls {}

function double(value) {
  return value * 2;
}
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Object Factories and Composition

#### Prefer classes over object factories for object creation.

This was a challenging rule to create because good arguments can be made for either choice.

However, on the balance of considerations, classes are preferred:

- They are idiomatic, which means that they work better in IDEs and other developers understand them better.
- Extending a native object, such as `Error` or a custom element, requires a class.
- Having `this` available in the constructor is useful to pass around to other functions.
- `this` makes the object's entire API immediately available for use.
- Classes are generally faster to create.

As much as I like how factory functions can be more easily destructured and there is no dealing with `this`, the above reasons are compelling.

```javascript
class Kls {
  constructor() {
    // `this` is convenient to pass the new object
    new Jingle(this);
  }

  x() {}
}

function createKls() {
  // a factory has to build and return its own object
  const api = {
    x() {},
  };

  createJingle(api);

  return api;
}
```

```javascript
// requires a class
class PopupInfo extends HTMLElement {}

customElements.define("popup-info", PopupInfo);

// requires a class
class NotFoundError extends Error {}
```

#### For object factories, prefer names using the format: "create" + object name.

> Why? This nomenclature clearly states the purpose of the function.

```javascript
// preferred
function createPerson() {
  return { name: "Calvin" };
}
```

#### Move pure or pure-ish functions out of the factory functions to increase performance.

> Why? This technique allows the functions to be shared across all instances of the object and only initialized once. Thus, increasing performance of the program.

```javascript
// discouraged
function createPerson() {
  const tip = calcTip(20);

  function calcTip(mealCost) {
    return mealCost * 0.2;
  }

  const api = { tip };

  return api;
}

// preferred - calcTip is a pure function; move it out of the factory
function createPerson() {
  const tip = calcTip(20);

  const api = { tip };

  return api;
}

function calcTip(mealCost) {
  return mealCost * 0.2;
}
```

#### Prefer object composition over prototypal inheritance.

Think of objects as peers rather than as parents and children in a hierarchy.

> Why? Object composition is more flexible, and thinking in peers rather than hierarchies leads to it.

```javascript
// discouraged
class Dog {}

class Golden extends Dog {}

// preferred
function createDog() {
  return {};
}

function createGolden() {
  return Object.assign(createDog(), {});
}
```

#### Prefer prototypal inheritance over object composition when:

- The entire API of the superclass must be available to consumers of the extended object.
- The types of arguments stay consistent.
  - TypeScript-flavored JSDoc doesn't allow extensions to change argument types without re-declaring them. I hate writing code to accommodate JSDoc.
- Inheritance is intended to be performed by third parties. Inheritance has the advantage of providing a simple mechanism for other users to conform to your implementation.

Generally, object composition is preferred.

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Modules

#### For greenfield projects, prefer JavaScript modules syntax to import dependencies and export bindings.

If one is using a bundler, prefer this syntax for import/export.

> Why? JavaScript modules are a part of the specification, and browser support is very good.

```javascript
// discouraged
const utility = require("./utilities.js");

module.exports = class Kls {};

// preferred
import { utility } from "./utilities.js";

export class Kls {}
```

#### Module filenames are not required to rigidly reflect the names of exported identifiers.

Generally, exported identifiers will likely reflect the file's purpose and be reflected in the filename. But, this is not required.

> Why? Naming flexibility is necessary. Also, it is not always possible to reflect the exported identifiers in the filename. For example, a module may export several functions, none of which matches the module's broader purpose.

```javascript
// color-utils.js - acceptable; no export is named after the file
export function lightenColor() {}

export function mixColors() {}
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Module Imports

#### Include the file extension in import paths.

> Why? This convention promotes consistency and prevents transpilation issues.

```javascript
// avoid
import "./code";

// good
import "./code.js";
```

#### Imports go above other code in the module.

> Why? This convention reinforces the fact that import statements are hoisted and available across the module.

```javascript
// avoid
let foo;

import "bar";

// good
import "bar";

let foo;
```

#### Wildcard imports are discouraged.

> Why? Wildcard imports are more difficult to tree-shake and less self-documenting because they do not explicitly list what is imported.

```javascript
// discouraged
import * as fns from "./fns.js";

// preferred
import { fnA, fnB } from "./fns.js";
```

#### Prefer to order imports in the following way:

1. **Non-JavaScript files, such as CSS.**
1. **Built-in (native) modules.**
1. **Modules in node_modules.**
1. **Local library modules, through the `#lib/*` subpath import mapped in package.json.**
1. **Local modules.**

**Place a blank line between each section.**

> Why are non-JavaScript files placed at the top? This highlights their distinctiveness, and makes IDE handling easier. However, sometimes imported styles may need to be imported later for styling overrides to work properly.

```javascript
// preferred
import "./styles/a.css"; // non-js files

import { readFile } from "node:fs/promises"; // built-in module

import MagicString from "magic-string"; // node_modules

import { fe } from "#lib/cogent/utils/fe.js"; // local library

import { getColor } from "./color.js"; // local modules
```

#### Import built-in Node modules with the `node:` prefix.

> Why? The prefix marks the module as built-in at a glance, and a package in node_modules cannot shadow it.

```javascript
// avoid
import path from "path";

// good
import path from "node:path";
```

#### Do not habitually sort imports or their destructured bindings by alpha.

> Why? It is a lot of effort for very little gain and is a difficult to maintain abstraction.

```javascript
// discouraged
import { A, a, b, g, Z, z } from "./utils.js";

// acceptable
import { g, Z, b, A, G, a, j } from "./utils.js";
```

#### (Optional) Consider breaking up a section into subsections for clarity.

Separate each subsection with a newline and order them in any way that makes sense.

```javascript
// acceptable - each import is a local module and could be one group, but
// subsections separate the components from the utilities
import { Menu } from "./menu.js";
import { Tooltip } from "./tooltip.js";

import { clamp } from "./utils/math.js";
import { debounce } from "./utils/timing.js";
```

#### If importing both a default export and destructured exports from a single module, prefer to use a single import statement.

> Why? This convention minimizes the number of import statements.

```javascript
// discouraged
import Foo from "./foo.js";
import { utils } from "./foo.js";

// preferred
import Foo, { utils } from "./foo.js";
```

#### Renaming named imports is discouraged.

Only do so to avoid naming collisions.

> Why? Aliasing adds an additional level of indirection.

```javascript
// discouraged
import { foo as bar } from "./foo.js";

// preferred
import { foo } from "./foo.js";

// acceptable - avoid name collision
import { addEventListener } from "./foo.js";
import { addEventListener as addBarEventListener } from "./bar.js";
```

#### Instead of importing a module for its side effects only, prefer to export a single function that performs the side effect.

Stylesheets are the exception: import them for their side effect, as the [import order](#prefer-to-order-imports-in-the-following-way) shows.

> Why? This convention makes it clearer to the reader that the module is affecting the program.

```javascript
// discouraged
import "./foo.js";

// preferred
import { foo } from "./foo.js";

foo();
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Module Exports

#### Prefer named exports over default exports.

> Why prefer named exports? This is a tough one: on the one hand, default exports encourage smaller modules, which fosters cohesive and orthogonal modules. However, since default exports do not have a default import name, this leads to inconsistencies for the import name across modules. It is simpler to avoid default exports.

```javascript
// discouraged
export default class Kls {}

// preferred
export class Kls {}
```

#### Re-exporting from other modules is discouraged.

When a re-export is needed, place it at the top of the module, below the imports.

> Why are they discouraged? In general, re-exports create indirection and redundancy.

```javascript
// discouraged
export { A } from "./a.js";
```

#### Prefer to export values/functions where they are defined.

> Why? This convention makes the module's interface evident to a reader as they scan the code. Also, it encourages storybook design.

```javascript
// discouraged
function foo() {}

const obj = {};

function bar() {}

export { foo, bar };

// preferred - export where defined
export function foo() {}

const obj = {};

export function bar() {}
```

#### Circular dependencies between modules are discouraged.

If circular dependencies are necessary, use with caution.

> Why? Circular dependencies are simply confusing and increase coupling between modules.

#### Use constant exports.

Avoid exporting mutable bindings.

> Why? Modules should be able to depend on an exported item without it changing.

```javascript
// avoid
export let foo = 10;

// good
export const foo = 10;
```

#### Place a blank line above and below export statements.

> Why? This convention makes the important keyword `export` more easily noticed by the reader.

```javascript
// avoid
const foo = 1;
export { foo };
for (;;) {}

// good
const foo = 1;

export { foo };

for (;;) {}
```

#### Prefer exported identifier names that are specific enough to not easily collide with other module APIs.

Avoid overly general names. An exported method or property can stay short when its object carries the context, as in `authUtils.check`.

> Why? Exported names will be used in other modules as destructured imports. Thus, a very general or very common name will likely collide with other modules. Instead of requiring imports to be aliased, use a more specific name.

> Imported names lose the surrounding context provided in their definitional module. The imported name should carry the context of the module it is exported from. However, add context in a minimal way to avoid obvious collisions. Do not make the name so specific that it is cumbersome.

```javascript
// discouraged - too general
export function set() {}

export function addListener() {}

// preferred
export function setStore() {}

export function addResizeListener() {}

// discouraged - too specific
export function addWholeNumbersTogether() {}

export function addCallbackToResizeListener() {}

// preferred
export function addNumbers() {}

export function addResizeListener() {}
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### CJS Modules

#### If using CJS modules, export inline code using the `exports.*` syntax rather than `module.exports`.

> Why? This is consistent with the ES modules preference and reduces refactoring time since a change in the name of an exported function does not trigger another change in the `module.exports` object.

```javascript
// avoid
function exportMe() {}

module.exports = {
  exportMe,
};

// good
exports.exportMe = function () {};
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Module Concepts

#### When exporting an API and determining whether to export a class or object factory or standalone data and functions, export a class or object factory if:

1. Multiple instances (possibly) are required.
1. Initialization data or creation timing is required and an API is returned. Or,
1. A consistent technique across a series of related components is needed.

Otherwise, prefer to export data/functions and manage state directly in the module.

> Why? Module syntax provides great support for inline export of data and functions. Other than the use cases above, there is no need to create an object factory.

```javascript
// discouraged - pure functions do not need to be wrapped in an object factory
export function createPureUtils() {
  return {
    foo() {},

    bar() {},
  };
}

// preferred
export function foo() {}

export function bar() {}
```

#### For modules that require initialization and do not export an API or return anything, prefer to export a single function that performs the initialization, named "initialize" plus what it initializes.

The initialization function can accept configuration values and it should be idempotent.

> Why the suffix? A bare `initialize` would collide with the next module's, as [exported names](#prefer-exported-identifier-names-that-are-specific-enough-to-not-easily-collide-with-other-module-apis) warns.

```javascript
// preferred
export function initializeRouter(config) {}
```

#### Prefer highly orthogonal modules.

Minimize how changes in one module force changes in other modules. Try to keep modules independent and decoupled.

#### Place code that runs when the module loads after the module's variables and above its functions.

This is its place in the [module's top-level order](#order-a-modules-top-level-as-follows).

> Why? Since the code causes a side effect when the module loads, it should be obvious to readers. Placing it after the variables keeps it from reading a `const` or `let` before its declaration.

```javascript
// avoid - the side effect is buried below the functions
import { addStyleRules } from "./utils/dom.js";

function longFunc() {}

addStyleRules();

// good
import { addStyleRules } from "./utils/dom.js";

addStyleRules();

function longFunc() {}
```

#### Avoid creating large numbers of small, narrowly related files.

In other words, do not create lots of small files that serve a very narrow, related purpose. Combine related small files when possible.

> Why? It becomes very difficult to scan and locate functionality when it is spread out over large numbers of tiny files.

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Restricted JavaScript Features

#### Avoid executing JavaScript in loose mode.

Note, JavaScript modules only run in strict mode.

> Why strict mode? For a multitude of reasons: security, performance, preventing global variables, and standardization, to name a few.

#### Use dynamic code evaluation (`eval`, `new Function`) with extreme caution.

Leave an explanatory comment to justify their use.

> Why? Both features are slow, potentially dangerous, and almost always unnecessary.

#### Avoid non-standard JavaScript features. Only use features that are in the official spec and have broad runtime support.

This proscription includes features that have been removed, in-progress web standards, or features that rely on transpilers for broad support.

```javascript
// avoid - not in spec; requires transpilers
@deco
class Kls {}

function deco(target) {
  deco.annotated = true;
}
```

#### Modify built-ins with extreme caution.

There are legitimate use cases (shims/polyfills) for modifying built-ins, but they are narrowly prescribed.

> Why? Modifying built-ins open up the possibility of collisions with other library code and bugs due to breaking changes in the future.

```javascript
// avoid
Array.prototype.sum = () => {};
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

## Application Architecture

### Project Folder Structure

#### Structure a project server first: the server is the project root, and each client is a _surface_ in the `/clients` folder.

```
/clients
  /admin # surface
  /spa # surface
/controllers
/routers
/services
server.js
```

#### The top-level folders are technical categories. Domains and surfaces are subfolders inside them.

In other words, prefer to keep files together based on what type of architectural role they satisfy at the top level. These folders are known as "technical-category folders." Within a technical category, subfolders name the domain or surface the code serves and also serve path normalization.

> Why? Because developers tend to think in terms of technical categories when organizing project files.

```
/routers
  /admin
  /api
/services
  /admin
  /api
/data
  /crud
    /admin
    /api
```

#### A clear domain that is not a technical category gets its own top-level folder.

```
/prompts # domain
  /challenges
  /rewards
```

#### Code shared between sibling folders goes in a `/common` folder within their closest parent folder.

The siblings can be surfaces or domains.

```
/clients
  /admin
  /spa
  /common # shared between the client surfaces
/services
  /admin
    /common # shared within the admin domain
  /api
  /common # shared between the service domains
```

#### Code used by only one file can go in a `/helpers` folder beside that file, for housekeeping.

```
/prompts
  /challenges
    /challenge-prompts.js
    /helpers # used only by challenge-prompts.js
      /concepts.js
```

#### Common technical categories and subfolders:

- /assets
- /clients - client surfaces.
- /config - configuration for the server's software, such as nginx, MySQL, and Redis.
- /controllers
  - Functions that can accept `req`, `res`, and `next` objects.
  - Prefer thin controllers and put business logic in the services.
  - HTTP request handlers should just concern themselves with HTTP and data shape validation.
  - Responses prefer a JSON response with the following signature: `{ok: boolean, error: string|string[]}`;
  - Exported functions follow the [middleware naming rule](#name-middleware-by-what-it-does-with-the-request).
  - Controllers can be merged into routes if they are only used in a single route.
  - `/controllers/validators` - Validators are a type of controller middleware that are used to validate and sanitize data before it gets to the services.
    - All exported functions use `handleValidateXXX` as a naming scheme.
    - They validate the shape of data so typically there are no hits to the database or services.
    - For errors, either throw `400`|`500` for tampering, or errors in an array on the `Request` object for handling by other controllers.
- /data
  - All exported functions use simple CRUD prefix names like `readData`, `updateData`, etc. Data functions are "dumb". The services are smart.
  - Data functions are the gateway to the persistence layer. All SQL/DB code is in these functions.
  - Prefer the following top-down order for exported functions: `read, create, update, delete`.
- /lib - Third-party libraries that are not available on npm, imported through the `#lib/*` subpath import.
- /logs
- /managers
  - Client infrastructure, state, and UI, such as tooltips or routing.
  - Data and business logic belong in `/services`.
- /public
- /routers
- /scripts - scripts that are used to build, test, or run tasks for the application.
- /services
  - The business logic of the application. They are the gateway to the data model. Services are "smart" and data models are "dumb", and they provide the data to the controllers.
  - When deciding which service a function belongs to, consider the data. What data is being mutated, created, or read? What service does this data fit into the best?
  - Prefer CRUD functions using the following prefixes: `get`, `add`, `set`, `remove`, defined in this same top-down order.
  - On a client, services are the data services and business logic. Infrastructure, state, and UI belong in `/managers`.
- /static
- /styles
- /src
  - Files that are destined for compilation/transpilation.
- /system - scripts that set up and deploy the server.
- /templates
- /testing
- /types
  - Global types, including types promoted here so consumers have an easy place to find them.
  - Entity types, e.g., `UserEntity`.
  - Constants and enums shared across domains, in files with an `-enums` postfix.
- /utils
  - Pure (purish...) functions and classes that are not specific to your application's business logic.
  - Code that is cross-domain or could become cross-domain.
  - The utilities folder should be a toolbox that you can ideally lift and put in another project with minimal effort.
- /views
- /workers

#### Prefer a layer-based architecture.

Bootstrap (`server.js`) → routers → controllers → services → data

Each layer is a technical-category folder. A lower layer does not call a higher layer.

> Why can't a lower layer call a higher layer? This creates circular dependencies.

#### Map database schema to types defined in JSDoc. Such types are "Entity" types.

Such types have "Entity" as a postfix and are typically placed in the `types` folder.

```javascript
// good

// /types/entities.js

/**
 * @typedef {Object} UserEntity
 * @prop {number} id
 * @prop {string} username
 */
```

#### For entity types, list the indexes each property belongs to: `pk` for the primary key and the index's name for any other index.

When an index covers more than one column, follow its name with the property's position in the index. Separate several indexes with commas. Index names follow the [SQL index naming rule](#name-an-index-idx_-followed-by-its-columns-in-index-order-start-the-name-of-a-unique-index-with-uq_-instead).

```javascript
// good
/**
 * @typedef {Object} UserEntity
 * @prop {number} id pk
 * @prop {number} siteID uq_site_email 1, idx_site_created 1
 * @prop {string} email uq_site_email 2
 * @prop {EpochTimeStamp} createdMS idx_site_created 2
 */
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Middleware

#### Name middleware by what it does with the request:

- **`handleXXX` — handles the HTTP response or calls the `next` function.**
- **`processXXX` — performs work but does not handle the response or call `next`.**
- **`handleValidateXXX` — validates the request.**

```javascript
// good
function handleUserAuthCheck(req, res, next) {}
function processUserLogout(req, res, hostname) {}
function handleValidateNumber(req, res, next) {}
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Deployment

#### Assume a DigitalOcean deploy with 16 GB of memory and 8 cores when writing server configuration and optimizations.

**[⬆ JavaScript and Node](#javascript-and-node)**

---

## Minification

#### Prefer to assign object properties to new variables when it will substantially increase minification.

In other words, if an object property is used many times or has a very long name, assigning the property to a variable can allow a minifier to greatly reduce the code length.

This indirection is only worthwhile if the minification savings are substantial.

> Why? Object properties can not be reliably minified. Variables defined in the local scope can be minified.

> Private class properties are easily minified.

```javascript
// destructuring
function foo({ someExampleProp: a }) {}

// assignment
const a = this.someExample.prop.view.state.a;
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

## Comments and Documentation

The general [Comments](#comments) rules apply. This section adds the JavaScript syntax and JSDoc.

### Commenting Overview

#### Use `//` (end-of-line comments) and single-line `/* ... */` (asterisks comments) for _implementation comments_. Use `/** ... */` for all _documentation comments_.

> What exactly are implementation comments? Implementation comments are technical comments that describe a particular concrete implementation. They are intended to be consumed by readers of the source and usually directly reference specific code. Implementation comments are not required, and their creation is left up to the developer's discretion. If a comment does not make sense without reference to the source code, it is probably an implementation comment.

> What are documentation comments? Documentation comments describe how to interact with code and should be comprehensible without reference to the source code. Documentation comments are designed to be consumed by developers reading the source and by anyone who is reading external documentation. Documentation comments examples include license, copyright, module description, API methods, export descriptions, JSDoc, etc. If a comment would make sense to readers of an external manual on how to use the source code, then it is probably a documentation comment.

```javascript
/**
 * This class helps with colors. (documentation)
 */
class Color {
  getColor(foo /** string (doc comment) */) {
    // memory leaks can occur here if you are not careful (implementation)
    let fn = function () {
      /* lorem ipsum (impl comment) */
    };
  }
}
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Implementation Comments

#### `//` is strongly preferred over `/* */` for implementation comments.

If `/* */` are used for implementation comments, they must be on a single line.

> Why discourage `/* */` style comments? Since this type of comment can be embedded inline within code, they are a distraction that hurts code comprehension. Also, by only using asterisks in documentation comments, the distinction between implementation and documentation comments is stark.

```javascript
// discouraged
function getColor(foo /* always an integer */) {}

// preferred
// foo is always an integer
function getColor(foo) {}
```

#### Start implementation comments with a single space.

> Why? A comment with a space is much easier to read.

```javascript
// avoid
//test database

// good
// test database
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Documentation Comments, JSDoc

#### All documentation comments are written using JSDoc syntax.

The terms JSDoc and documentation comments can be used interchangeably.

> Why? JSDoc is useful for auto-documentation and is the standard convention for JavaScript.

#### Prefer TypeScript-flavored JSDoc.

> Why? TypeScript enabled IDEs will get improved type checking and intellisense support.

```javascript
// discouraged
/** @type {function(string, boolean): number} Closure syntax */

// preferred
/** @type {(s: string, b: boolean) => number} TypeScript syntax */
```

#### Write JSDoc descriptions using formal grammar.

> Why? JSDoc may be used to generate documentation that is read without reference to the code. Therefore, the code can not serve as the implied subject for descriptions, and formal grammar can help provide clarity to the reader.

```javascript
// avoid
/**
 * get ui colors
 *
 * @param {string} type Component type
 */
function getColor(type) {}

// good
/**
 * Retrieves the correct color for UI components.
 *
 * @param {string} type The type of component.
 */
function getColor(type) {}
```

#### Single-line annotations are only allowed for `@type`, `@import`, and `@typedef` aliases.

> Why? No documentation is necessary since the type is defined elsewhere.

```javascript
// acceptable
/** @type {Custom} */
let foo;

// acceptable - type import
/** @import { Foo } from "../foo.js" */

// acceptable - type alias
/** @typedef {Foo|Bar} FooOrBar */
```

#### Place a blank line between the JSDoc description and any block tags. Avoid placing empty lines between block tags.

> Why? The blank line makes it much easier to read the description. Other blank lines are not necessary.

```javascript
// avoid
/**
 * Description goes here.
 * @param {string} foo
 *
 * @param {string} bar
 *
 * @returns {number} The sum of foo and bar.
 */

// good
/**
 * Description goes here.
 *
 * @param {string} foo
 * @param {string} bar
 * @returns {number} The sum of foo and bar.
 */
```

#### Allow inline descriptions for block tags to overflow the line width.

This is an exception to the [overflow rule](#break-comments-that-overflow-the-line-width-after-the-last-word-that-fits-and-continue-on-the-next-line).

> Why not indent? Continuation lines between block tags are simply ugly.

```javascript
// discouraged
/**
 * @param {string} X The following is a very long comment that does not fit on
 *   one very long line.
 */

// preferred
/**
 * @param {string} X The following is a very long comment that does not fit on one very long line.
 */
```

#### Capitalize all object types, including `Object`.

> Why? Consistency and TypeScript flavored JSDoc sometimes requires it.

```javascript
// avoid
/**
 * @typedef {object} Point A point on the screen.
 */

// good
/**
 * @typedef {Object} Point A point on the screen.
 */
```

#### Write union types without spaces around the union character "|".

> Why? Without spaces, the union reads as one type.

```javascript
// avoid
/**
 * @param {string | boolean} value
 */

// good
/**
 * @param {string|boolean} value
 */
```

#### Spaces around the equal sign "=" in default values are preferred.

> Why? It matches the spacing of default values in code.

```javascript
// discouraged
/**
 * @prop {string} [prop="a"]
 */

// preferred
/**
 * @prop {string} [prop = "a"]
 */
```

#### Prefer to start descriptions with a capital letter.

> Why? It makes the start of the description obvious.

```javascript
// discouraged
/**
 * @typedef {Object} Point a point on the screen.
 */

// preferred
/**
 * @typedef {Object} Point A point on the screen.
 */
```

#### Hyphens before an inline description are discouraged unless one is required for clarity.

> Why? It is more concise to exclude the hyphen and is already clear since IDEs change colors for contrast.

```javascript
// discouraged - inline descriptions have hyphen
/**
 * @typedef {Object} Point - A point on the screen.
 * @prop {number} x - The horizontal position.
 * @prop {number} [z = 0] - The depth, with a default.
 */

// preferred
/**
 * @typedef {Object} Point A point on the screen.
 * @prop {number} x The horizontal position.
 * @prop {number} [z = 0] The depth, with a default.
 */
```

#### A description is not required if the type already provides an adequate description.

```javascript
// good
/**
 * A type that is a Foo.
 *
 * @typedef {Object} Foo
 * @prop {string} bar
 */

// no description is necessary since the type provides a description
/**
 * @type {Foo}
 */
export const foo = createFoo();
```

#### Do not worry about sorting @props by alpha or any other arbitrary sorting system.

> Why? This is a hard to maintain abstraction that provides little benefit.

#### Import types with `@import` rather than with inline `import()` types.

> Why? One `@import` names the type for the whole module, without repeating the path at each use.

```javascript
// avoid
/** @type {import("./types.js").Foo} */
let foo;

/** @type {import("./types.js").Foo} */
let anotherFoo;

// good
/** @import { Foo } from "./types.js" */

/** @type {Foo} */
let foo;

/** @type {Foo} */
let anotherFoo;
```

#### For the anything/everything type, prefer to use `any` instead of `*`.

> Why? Asterisks can be confusing since they are also used for other purposes.

```javascript
// discouraged
/** @type {*} */

// preferred
/** @type {any} */
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Documentation Concepts

#### A file/module can, at a developer's discretion, have a top-level JSDoc comment with:

- **An optional description.**
- **An optional `@author` tag.**
- **An optional `@version` tag.**
- **An optional `@license` tag.**

#### Link to license descriptions.

> Why? Large license headers are very noisy, distracting, and force heavy scrolling.

```javascript
// avoid
/**
 * @license Permission is hereby granted, free of charge,...
 */

// good
/**
 * @license MIT - https://en.wikipedia.org/wiki/MIT_License
 */
```

#### Trust the type checker. Document an export only where the checker cannot infer what a caller needs, or where the name leaves its purpose unclear.

Parameter types are the usual case, since the checker cannot infer them, so always document those. Skip a description when the name already makes the purpose obvious. An export whose name and inferred types already say everything needs no documentation comment.

> Why? Documentation that repeats what the checker or the name already says is more to maintain, and it can drift from the code.

```javascript
// discouraged - the checker infers the type
/**
 * The maximum number of menu items.
 *
 * @type {number}
 */
export const MENU_LIMIT = 10;

// preferred
export const MENU_LIMIT = 10;

// discouraged - the description restates the name
export class Foo {
  /**
   * This method sets the color of the class.
   *
   * @param {string} color Hex representation of the color.
   */
  setColor(color) {}
}

// preferred
export class Foo {
  /**
   * @param {string} color Hex representation of the color.
   */
  setColor(color) {}
}
```

#### Omit `@returns` when the type checker infers the return type.

Add it when the inferred type is too loose, or when the return type is novel or confusing.

```javascript
// avoid
/**
 * @param {number} x
 * @param {number} y
 * @returns {number}
 */
export function add(x, y) {
  return x + y;
}

// good
/**
 * @param {number} x
 * @param {number} y
 */
export function add(x, y) {
  return x + y;
}
```

#### Documentation comments state the contract: what a member does, what it takes and returns, and what a caller must know to use it.

Keep implementation details out of them. How the code works, why it was built that way, and what it guards against belong in short implementation comments beside the code they explain.

```javascript
// discouraged
/**
 * Returns the user. Users are cached in a map keyed by ID because lookups
 * happen on every request.
 *
 * @param {number} id
 */
export function getUser(id) {}

// preferred
/**
 * Returns the user, or `undefined` when no user has the ID.
 *
 * @param {number} id
 */
export function getUser(id) {
  // cached by id because lookups happen on every request
}
```

#### Define a route's payload with a `@typedef` directly above the route.

A consumer imports the typedef with `@import` rather than redeclaring it, so the route that sends the payload holds the one definition of its shape. A JSDoc import is erased at build, so client code can name a server type this way without the bundles touching.

```javascript
// good

// routers/api/data.js
/**
 * @typedef {Object} DataResponse
 * @prop {boolean} ok
 * @prop {string|string[]} [error]
 */
router.get("/data", (req, res) => {
  if (!req.session) return res.json({ ok: false, error: "No session." });

  res.json({ ok: true });
});

// clients/spa/src/services/data.js
/** @import { DataResponse } from "../../../../routers/api/data.js" */
```

#### Documenting private/non-exported/non-interface code is discouraged.

The exceptions are satisfying a type-checker and documenting a return type that is novel or confusing.

Prefer to make private code self-documenting, and failing that, use implementation comments to provide guidance.

> Why? JSDoc for everything is overkill.

```javascript
// discouraged - documenting a private method
class Foo {
  /**
   * @private
   * @param {string} value
   */
  #method(value) {}
}
```

#### Place `@typedef` and `@import` annotations at the top of the module, below the imports.

This is their place in the [module's top-level order](#order-a-modules-top-level-as-follows). The exception is a route's payload, which sits [above its route](#define-a-routes-payload-with-a-typedef-directly-above-the-route).

> Why? This way the types are available within the entire file and are easy for the reader to locate.

```javascript
import { fe } from "#lib/cogent/utils/fe.js";

/** @import { Component } from "#lib/cogent/components/component.js" */

/**
 * A number or a string containing a number.
 *
 * @typedef {number|string} NumberLike
 */

/**
 * @param {NumberLike} x The magic number.
 */
export function setMagicNumber(x) {}
```

#### Define types where they are implemented. Promote a type to `/types` when a consumer would benefit from an easy place to find it.

A route's payload is the exception: it stays above its route, and consumers import it from there.

#### When creating types in JSDoc, leave the word "type" off the name.

> Why? Prefer names that describe what something does rather than what it is. Also, the fact that it is a type is already clear from the `@typedef` annotation.

```javascript
// avoid
/**
 * @typedef {Object} FooType
 */

// good
/**
 * @typedef {Object} Foo
 */
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

## Resources

Thanks to the guides below for inspiration.

- Airbnb JavaScript Style Guide.
- Google JavaScript Style Guide.
- [Naming cheatsheet](https://github.com/kettanaito/naming-cheatsheet#ahclc-pattern)

**[⬆ JavaScript and Node](#javascript-and-node)**

---

# CSS and HTML (CHESS)

_CSS and HTML Encapsulated Style System_ (CHESS) is how Cogent styles its components. A Cogent component has two halves with one name: a [`Component`](#component-classes) subclass that builds the DOM and toggles states, and a CHESS component, the stylesheet that styles them. The formatting rules also apply to CSS and HTML outside components, such as host pages.

The goals of CHESS:

- Pair each component's stylesheet with its `Component` subclass.
- Keep a component's styles inside the component. Other components change it only through its API.
- Make CSS specificity predictable.
- Use the cascade rather than avoid it.
- Keep formatting consistent.

- [Why CHESS](#why-chess)
- [CHESS at a Glance](#chess-at-a-glance)
- [Glossary](#glossary)
- [Shared Rules for both CSS and HTML](#shared-rules-for-both-css-and-html)
  - [Formatting](#formatting)
  - [CSS and HTML Comments](#css-and-html-comments)
  - [General Design](#general-design)
- [HTML](#html)
  - [HTML Formatting](#html-formatting)
  - [HTML General Design](#html-general-design)
- [CSS](#css)
  - [CSS Suggested Review](#css-suggested-review)
  - [CSS Formatting](#css-formatting)
  - [CSS General Design](#css-general-design)
  - [Rule Order](#rule-order)
  - [Layers](#layers)
  - [Fonts](#fonts)
  - [Themes](#themes)
  - [Signals](#signals)
  - [Globals](#globals)
  - [Components](#components)
  - [Components - Fragments](#components---fragments)
  - [Components - Signals](#components---signals)
  - [Components - States](#components---states)
  - [Components - Composites](#components---composites)
  - [Components - Extensions](#components---extensions)
  - [Components - Media \& Container Queries](#components---media--container-queries)
  - [Components - Documenting Components](#components---documenting-components)
  - [Overrides](#overrides)
  - [Animations](#animations)
- [Miscellaneous](#miscellaneous)
  - [F.A.Q.](#faq)
  - [Comparison to BEM](#comparison-to-bem)
  - [Comparison to Tailwind](#comparison-to-tailwind)

**[⬆ Table of Contents](#toc)**

---

## Why CHESS

Every component's stylesheet has the same shape: the defining rule, then fragments, signal opt-ins, states, extensions, and queries. Each component reads the same way, and the specificity of each kind of rule is known in advance.

CHESS also uses the cascade rather than avoiding it. Most CSS systems give every styled element a class of its own, which means inventing names constantly and makes repeated content, like the rows of a list, clunky to style. A CHESS fragment can reach child content through selectors, so child content can go without class names of its own. See [Comparison to BEM](#comparison-to-bem) and [Comparison to Tailwind](#comparison-to-tailwind) for how CHESS differs from other systems.

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

## CHESS at a Glance

**Naming**

| Kind                      | Pattern                                | Example                       |
| ------------------------- | -------------------------------------- | ----------------------------- |
| Component                 | `.(component)`                         | `.button`                     |
| Named fragment            | `.(fragment)__(component)`             | `.icon__button`               |
| State                     | `.(state)--(component)`                | `.selected--button`           |
| Composite                 | `.(composite)-(component).(component)` | `.fancy-button.button`        |
| Signal                    | `.__(signal)`                          | `.__dark`                     |
| Component custom property | `--(component)-(property)-(modifier)`  | `--button-bg-hover`           |
| Animation                 | `@keyframes (state)--(component)`      | `@keyframes spinning--button` |

**Inside a component, in this order** ([details](#components))

1. Custom properties, then declarations.
2. Fragments.
3. Signal opt-ins.
4. States, inside `&&`.
5. Extensions.
6. Media and container queries.

`@keyframes` follow the component.

**Layers** ([details](#layers))

The reset goes in `@layer reset`. Other layers are optional.

**Key rules**

- One component per element. A composite counts as one.
- Globals use only type and universal selectors; anything more goes inside `:where()`.
- Fragments select child content through the cascade or with named fragments, at the developer's discretion.
- States live in `&&` blocks.
- An outer component places an inner component. Anything else goes through the inner component's API, and nothing reaches inside it.
- Overrides come after the rules they override, within the same layer.

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

## Glossary

| Term               | Meaning                                                                                                                                                                          |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| API                | A component's defining rule, documented states, and custom properties: the parts other code may use. The CSS side of the boundary `components/component.js` draws in JavaScript. |
| Child content      | Everything inside a component's root element. The inside of an inner component belongs to the inner component.                                                                   |
| Component          | The stylesheet half of a Cogent component: a set of style rules applied together to content through its defining rule.                                                           |
| Component name     | The unique class name of a component's defining rule, e.g., `button`.                                                                                                            |
| Composed component | The component a composite builds on.                                                                                                                                             |
| Composite          | A component that builds on a composed component. Both classes are applied: `.fancy-button.button`.                                                                               |
| Defining rule      | A component's class selector rule, applied to its root element.                                                                                                                  |
| Extension          | A rule in an outer component that styles an inner component's root element.                                                                                                      |
| Fragment           | A rule that styles a component's child content.                                                                                                                                  |
| Global             | A rule that styles elements across the document with type or universal selectors.                                                                                                |
| Inner component    | A component whose root element sits in another component's child content. In JavaScript, a child component.                                                                      |
| Layer              | A cascade layer (`@layer`). The reset always gets one; others are optional.                                                                                                      |
| Named fragment     | A fragment selected by a `(fragment)__(component)` class.                                                                                                                        |
| Outer component    | A component that contains an inner component.                                                                                                                                    |
| Override           | A rule that changes another rule's styles by using the same selectors.                                                                                                           |
| Reset              | A global that evens out inconsistent browser defaults.                                                                                                                           |
| Root element       | The element a component's defining rule is applied to: the `dom` of its `Component` subclass.                                                                                    |
| Signal             | A `.__(signal-name)` class, typically on `<html>`, that rules can opt into.                                                                                                      |
| Signal opt-in      | A rule in a component that changes its styles while a signal is present: `.__dark & {}`.                                                                                         |
| State              | A rule for styling that changes at runtime or with configuration, defined in a `&&` block.                                                                                       |

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

## Shared Rules for both CSS and HTML

### Formatting

#### Use lowercase for all language-dependent strings (strings with special meaning in CSS or HTML) when uppercase and lowercase are both permissible options.

In other words, use lowercase when defining style rules, selectors, declarations, properties, tags, attributes, etc.

> Why? Mixing uppercase and lowercase is very dissonant.

```css
/* avoid */
.Button {
  color: RED;
}

/* good */
.button {
  color: red;
}

/*
  acceptable - "Jake" is not language-dependent (it has no special meaning to
  the CSS language)
*/
.button::after {
  content: "Jake";
}
```

```html
<!-- avoid -->
<div data-Custom="xyz"></div>
<div style="COLOR: RED"></div>

<!-- good -->
<div data-custom="xyz"></div>
<div style="color: red"></div>

<!--
  acceptable - uppercase is allowed in user-specified strings because they are
  not language-dependent
-->
<div data-custom="A Lovely Name"></div>
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### CSS and HTML Comments

In this section, _code_ refers to HTML markup and CSS code. The general [Comments](#comments) rules apply. These rules add the CSS and HTML syntax.

#### Single-line comments should have a single space at the beginning and the end of the comment.

> Why? A comment enclosed in spaces is much easier to read.

```css
/* spaces are on each side of this comment */
```

```html
<!-- spaces are on each side of this comment -->
```

#### Write multi-line comments in the following way:

- **Place a newline after the opening `<!--` (HTML) or `/*` (CSS).**
- **Indent each line of the comment's text content.**
- **Place a newline before the closing `-->` (HTML) or `*/` (CSS).**

```css
/*
  lorem ipsum dolor sit amet consectetur adipiscing elit sed do eiusmod tempor
  incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis

  line x
  line y
  line z
*/
```

```html
<!--
  lorem ipsum dolor sit amet consectetur adipiscing elit sed do eiusmod tempor
  incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis

  line x
  line y
  line z
-->
```

#### Break single-line comments that overflow the line width into a multi-line comment.

> Why? This ensures that the comment is visible regardless of the word-wrapping setting on the reader's text editor.

```css
/* avoid */
/* lorem ipsum dolor sit amet consectetur adipiscing elit sed do eiusmod tempor incididunt ut labore */

/* good */
/*
  lorem ipsum dolor sit amet consectetur adipiscing elit sed do eiusmod tempor
  incididunt ut labore
*/
```

```html
<!-- avoid -->
<!--
  lorem ipsum dolor sit amet consectetur adipiscing elit sed do eiusmod tempor incididunt ut labore
-->

<!-- good -->
<!--
  lorem ipsum dolor sit amet consectetur adipiscing elit sed do eiusmod tempor
  incididunt ut labore
-->
```

#### (Optional) A file can, at a developer's discretion, have a top-level comment with a description of the file, its purpose, authors, licenses, copyrights, and any other pertinent top-level information. The top-level comment has the following requirements:

- **Be placed on the first line of the file.**
- **Have a blank line following it.**
- **Unlike other comments in the document that use simplified grammar, the top-level comment uses formal grammar, i.e., complete sentences, proper noun capitalization, punctuation, etc.**

A reader should be able to comprehend the top-level comment without directly referring to the code.

```css
/*
  This file contains the styling for the contact forms.

  Author: Jake Knerr
  All rights reserved.
*/

.button {
}
```

```html
<!--
  This file contains the markup for the contact forms.

  Author: Jake Knerr
  All rights reserved.
-->

<!DOCTYPE html>
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### General Design

#### Prefer valid HTML and CSS.

Exceptions to valid CSS and HTML are very narrowly prescribed.

> Why? Valid code can be expected to work correctly across clients and is easier to maintain.

#### (Optional) Consider HTML and CSS validators to check for validity.

For example, https://validator.w3.org/ (HTML) and https://jigsaw.w3.org/css-validator/ (CSS).

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

## HTML

These rules cover markup written as HTML, such as host pages and templates in `/views`. Components build their markup in JavaScript with `fe`, as [Component Classes](#component-classes) describes.

### HTML Formatting

#### Rules for how to arrange multiple values:

- **When a node has multiple attributes, arrange them in any order.**
- **When an attribute has multiple values, prefer to arrange them in any order.**

These are defaults. Other rules in this manual may specify more specific attribute ordering.

> Why? Creating specific ordering rules creates a lot of overhead for very little gained.

```html
<!-- acceptable -->
<div disabled data-custom="xyz" alt="xyz"></div>

<!-- also acceptable -->
<div alt="xyz" data-custom="xyz" disabled></div>

<!-- acceptable -->
<div
  class="zeta alpha omega"
  style="z-index: 1; color: red; background: black;"
></div>

<!-- also acceptable -->
<div
  class="alpha omega zeta"
  style="background: black; color: red; z-index: 1;"
></div>
```

#### Use the valueless option for boolean attributes.

> Why? The valueless option is concise without any loss of clarity.

```html
<!-- avoid -->
<button type="submit" disabled="disabled"></button>
<button type="submit" disabled=""></button>

<!-- good -->
<button type="submit" disabled></button>
```

#### Avoid the _type_ attribute for script tags and avoid the _type_ attribute for link tags that point to external style sheets.

> Why? Because the HTML5 specification and browsers assume JavaScript and CSS for these tags.

```html
<!-- avoid -->
<link href="styles.css" rel="stylesheet" type="text/css" />
<script src="scripts.js" type="text/javascript"></script>

<!-- good -->
<link href="styles.css" rel="stylesheet" />
<script src="scripts.js"></script>
```

#### Include optional tags.

> Why? The omission of optional tags can be confusing.

```html
<!-- avoid - head and body omitted -->
<!DOCTYPE html>
<title>Page</title>
<p>
  Content

  <!-- good -->
  <!DOCTYPE html>
  <html>
    <head>
      <title>Page</title>
    </head>
    <body>
      <p>Content</p>
    </body>
  </html>
</p>
```

#### The use of HTML entities is discouraged.

However, one must use HTML entities for characters that possess special meaning in HTML, e.g., <, >, &, etc.

> Why? Entities are more verbose and require the developer to memorize what they represent. Also, most entities are unnecessary because documents should be encoded in UTF-8.

```html
<!-- discouraged -->
<div>&copy; &cent; &reg;</div>

<!-- preferred -->
<div>© ¢ ®</div>
```

#### Quote attribute values.

In other words, avoid unquoted attribute values.

> Why? Consistency, fewer rules to memorize, greater editor support, and quoted attributes are easier to maintain because values can be edited without worrying about breaking them because quotes are missing.

```
<!-- avoid -->
<div class=foo>

<!-- good -->
<div class="foo">
```

#### Avoid writing attribute values that merely restate the default value.

> Why? There are a lot of default values, and restating them is extremely redundant and verbose.

```html
<!-- avoid -->
<div draggable="auto"></div>

<!-- good -->
<div></div>
```

#### When Prettier gives one the option:

- **Prefer placing block elements on a new line.**
- **Prefer placing inline elements (inline as defined by HTML) on the same line as their parent element if everything fits within the line width.**

However, the most important issue is clarity; the chosen format should be clear.

```html
<!-- discouraged - block elements should be on new lines -->
<header><div>Hello World</div></header>

<!-- preferred -->
<header>
  <div>Hello World</div>
</header>

<!-- discouraged - inline element not on the same line as the parent -->
<div>
  <span>Hello World</span>
</div>

<!-- preferred -->
<div><span>Hello World</span></div>
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### HTML General Design

#### Use the HTML5 doctype.

> Why? HTML5 is more capable than other doctypes, and browser adoption of HTML5 is high.

```html
<!DOCTYPE html>
```

#### Prefer semantic elements where applicable.

> Why? HTML5's semantic elements add additional context to the document. Also, they can improve search engine results and accessibility.

```html
<!-- preferred -->
<article></article>
```

#### Avoid inline styles, except for custom properties whose values are only known at runtime.

For example, a progress bar can receive its percentage as `style="--progress-bar-value: 40%"` and let its stylesheet decide what to do with it.

> Why? Inline styles do not separate the content from its styling. This lack of separation makes styling management more difficult. Also, inline styles bloat the HTML because they can not be reused like style rules defined in style sheets.

> Why allow custom properties? A runtime value, such as a measurement or a percentage, has nowhere else to come from. Passing it as a custom property keeps the styling itself in the stylesheet.

```html
<!-- avoid -->
<div style="display: flex; color: red;">
  <button>Click Me</button>
</div>

<!-- good -->
<div class="alert-button">
  <button>Click Me</button>
</div>

<!-- good - a runtime value passed as a custom property -->
<div class="progress-bar" style="--progress-bar-value: 40%"></div>
```

#### Avoid unnecessary parent elements.

> Why? Complexity should serve a purpose, and extra containers hurt performance.

```html
<!-- avoid - div serves no purpose -->
<header>
  <div>
    <span>Foo bar</span>
  </div>
</header>

<!-- good -->
<header>
  <span>Foo bar</span>
</header>
```

#### Prefer fallbacks (alternative content) for images, videos, and any other media.

Fallbacks include `alt` tags, captions, and any content that will be displayed if the media is not supported by the client.

> Why? Fallbacks are necessary for accessibility.

```html
<!-- discouraged -->
<img src="red-balloon.jpg" />

<!-- preferred -->
<img src="red-balloon.jpg" alt="Red Balloon" />
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

## CSS

### CSS Suggested Review

Since one of CHESS's primary motivations is managing CSS specificity, it is recommended that readers possess a firm grasp of how [CSS specificity is resolved and calculated](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity).

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### CSS Formatting

#### Prefer to arrange declaration properties in alphabetical order within a declaration block.

This is a soft preference.

> Why? Sorted properties provide a predictable and searchable structure. Also, the rule is simple and easy to follow. There is no requirement to memorize what attributes should come first, last, or any particular order.

```css
/* discouraged */
.button {
  text-align: center;
  box-shadow: 1px #000;
  background: red;
}

/* preferred */
.button {
  background: red;
  box-shadow: 1px #000;
  text-align: center;
}
```

#### Declare custom properties (CSS variables) at the top of the declaration block that contains them, sorted alphanumerically.

This applies to every block that declares custom properties: `:root`, a component's defining rule, or a nested rule.

> Why? Custom properties work like variables, and variables are easiest to find when they are declared at the top of their scope. A reader sees at a glance which values the rest of the block can use.

```css
/* avoid */
.button {
  color: var(--button-color);
  --button-color: red;
  display: flex;
  --button-gap: 4px;
}

/* good */
.button {
  --button-color: red;
  --button-gap: 4px;
  color: var(--button-color);
  display: flex;
}
```

#### Prefer to place vendor-prefixed styles at the top of the declaration block, after any custom properties, sorted alphanumerically.

> Why? This way, they are easier to notice, find, and remove as browsers evolve.

> Why after custom properties? A plain character sort produces this order: custom properties (`--`), then vendor prefixes (`-`), then standard properties.

```css
/* discouraged */
.button {
  color: red;
  display: block;
  -webkit-background-clip: text;
  -ms-hyphens: auto;
}

/* preferred */
.button {
  -ms-hyphens: auto;
  -webkit-background-clip: text;
  color: red;
  display: block;
}
```

#### Prefer shorthand CSS properties.

> Why? Shorthand properties are more concise and still very clear.

```css
/* discouraged */
.button {
  padding-bottom: 10px;
  padding-left: 10px;
  padding-right: 5px;
  padding-top: 10px;
}

/* preferred */
.button {
  padding: 10px 5px 10px 10px;
}
```

#### Avoid units for properties with a value of 0.

> Why? They are unnecessary noise.

```css
/* avoid */
.button {
  margin: 0px;
}

/* good */
.button {
  margin: 0;
}
```

#### Any color notation is acceptable.

Hexadecimal, named colors, `rgb()`, `hsl()`, `oklch()`, `color-mix()`, and the rest are all fine. Use whatever is clearest for the job.

#### Prefer three-character hexadecimal notation over six-character notation when possible.

> Why? Three character notation is more concise and still very clear.

```css
/* discouraged */
.button {
  color: #555555;
}

/* preferred */
.button {
  color: #555;
}
```

#### Use kebab-case (lowercase words separated by hyphens) for class selector names and custom property names.

```css
/* avoid */
.hugetogglebutton {
}

:root {
  --backgroundPrimary: brown;
}

/* good */
.huge-toggle-button {
}

:root {
  --background-primary: brown;
}
```

#### Each style rule is followed by a blank line.

```css
/* avoid */
* {
}
body {
}
.button {
}

/* good */
* {
}

body {
}

.button {
}
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### CSS General Design

#### Prefer class names to be as short as possible but as long as necessary. Aim for intuitive names that are also descriptive.

Clarity is king when naming class selectors. Whether to abbreviate (`btn` or `button`) is up to you, except that a component that mirrors a JavaScript class uses the class name (see [Components](#components)).

> Remember that readers may not be fluent in English. Do not show off your dictionary/thesaurus skills.

> What is an intuitive name? It is a name that other developers will recognize and know its meaning.

> What is a descriptive name? It is a name that provides adequate detail.

```css
/* discouraged - not intuitive */
.pulchritudinous-button {
}

/* preferred */
.pretty-button {
}

/* discouraged - not descriptive */
.asset {
}

/* preferred */
.icon {
}
```

#### Prefer semantic names over comparative names when possible.

In other words, prefer using names that describe the purpose of the class instead of how it compares to another state (how it looks).

> Why? Semantic names are more clear to the reader and more reusable.

```css
/* discouraged - just states how it looks */
.red-button {
}

/* preferred - states the purpose of the button */
.error-button {
}
```

#### If a custom property needs a comparative name, postfix the difference to the default name. Use `x`, `xx`, `xxx`, etc. to provide additional strength to the comparison.

For a component that comes in sizes, use states instead, such as `large--button` (see [Components - States](#components---states)).

```css
/* s, xs, and xxs are smaller than the default; l, xl, and xxl are larger */
:root {
  --space: 8px;
  --space-l: 16px;
  --space-s: 4px;
  --space-xl: 24px;
  --space-xs: 2px;
  --space-xxl: 32px;
  --space-xxs: 1px;
}
```

#### Prefer to use `rem` for font sizes (or anything that should scale with fonts) and use `px` for everything else.

Sometimes, it may be useful to use `rem` for styles that are related to displayed text. For example, the padding around text may be specified in `rem` units.

Do not change the browser's default `font-size`.

> Why? This way, users can change the font size of your document without affecting the layout.

```css
/* discouraged */
html,
body {
  font-size: 16px;
}

/* preferred */
html,
body {
  font-size: 100%;
}
```

#### Avoid becoming obsessive over DRY and reusability with CSS.

These principles taken too far will cause madness.

#### Use CSS Nesting.

Support is extremely good and it makes code more readable and concise.

```css
/* avoid */
.button {
}

.button > div {
}

/* good */
.button {
  > div {
  }
}
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Rule Order

#### Rules can be defined in any order in the stylesheets.

In other words, different rules for fonts, themes, globals, components, etc. can be added to the document in any order. CHESS makes it so their order does not matter: its specificity rules handle it, and the reset's [cascade layer](#layers) keeps the reset beneath everything else.

There are two exceptions. A `@layer` statement that sets the order of several layers comes before every other rule. And `overrides` must be declared after the rules they override in the same layer. `Overrides` are discussed later in this manual.

Also, components can be defined anywhere, but a component's styles must be defined together (more later).

> Why? When building an application it can be difficult to completely control the order of style rules. This is especially true when multiple developers are working on the same project. CHESS makes it so the order of rules does not matter.

#### Prefer to declare fonts, globals, and theme rules early in your stylesheets.

The more global a rule is, the earlier it should be declared in the document. For example, fonts are typically used by many components, so they should be declared early in the document. However, this is not required.

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Layers

#### Put reset rules in a `reset` layer.

> Why? Unlayered styles beat layered styles regardless of specificity or order. With the reset in a layer, every global and component wins over it, whatever the file order.

```css
/* components/styles/reset.css */
@layer reset {
  :where(*, ::before, ::after) {
    box-sizing: border-box;
    margin: 0;
  }
}
```

#### (Optional) Add other layers where they help.

Layers listed later win over layers listed earlier, and unlayered styles win over all of them. Two common uses:

- **Third-party CSS.** In a layer of its own, a third-party library's styles can be overridden with ordinary selectors, placed anywhere.
- **Globals.** In a layer above `reset`, globals lose to every unlayered component, whatever their specificity.

With more than one layer, declare their order once, at the top of the first stylesheet that loads.

> Why first? Layers are ordered by where they first appear. A layer block that loads before the statement would fix the order by accident.

```css
/* first line of the first stylesheet */
@layer reset, globals, charts;
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Fonts

#### Prefer to place `@font-face` rules early in your stylesheets.

> Why? Including font definitions towards the top will start the asynchronous download of the font files sooner rather than later. However, with browser performance and caching becoming better and better, this is not as important as it once was.

```css
@font-face {
  font-family: Inter var;
  src: url("/fonts/Inter.var.woff2") format("woff2");
}
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Themes

#### Use CSS variables to create a default visual theme.

> Why? Custom properties work well for creating a default theme, are natively supported, and browser support for them is excellent.

#### CSS variables are useful for styles that are reused across many different components.

> Why? They can help prevent the developer from typing the same styles over and over.

#### CSS variables are particularly useful for styles that do not cause side effects.

Side effects are styles that when changed force changes in other styles. An example of styles that do not typically cause side effects are "colors", and styles that typically cause side effects are layout styles like "width".

> Why are CSS variables so useful for styles without side effects? Without side effects, variables can be adjusted in isolation without requiring other changes, which is a perfect use case for CSS variables and theming.

```css
/* good - colors can change in isolation */
:root {
  --background-color: white;
  --text-color: black;
}

/* less useful - changing a width typically forces other layout changes */
:root {
  --sidebar-width: 240px;
}
```

#### Use the _:root_ selector to declare document-wide variables.

Variables that are only needed by one component can be declared in that component's block instead. Wherever a variable lives, declare it at the top of its block.

> Why use the _:root_ selector? This way, variables cascade down for use by the entire document.

```css
/* bright color theme */
:root {
  --accent-color: #00f;
  --border-small: 2px solid blue;
  --code-font: Courier;
}

.button {
  border-color: var(--accent-color);
  font-family: var(--code-font);
}
```

#### Name custom properties with the noun first and any adjectives after it.

For example, `--text-muted` instead of `--muted-text`. Component names follow the same idea (see [Components](#components)).

> Why? Related variables sort together and are easy to scan. Typing `--text` in an editor lists every text variable.

```css
/* avoid */
:root {
  --muted-text: #999;
  --raised-surface: #333;
  --sunken-surface: #111;
}

/* good */
:root {
  --surface-raised: #333;
  --surface-sunken: #111;
  --text-muted: #999;
}
```

#### For multiple themes, use a _signal_ to trigger a particular theme.

More on [signals](#signals) later in this manual.

```css
/* default theme */
:root {
  --accent-color: red;

  /* dark theme */
  &.__dark {
    --accent-color: blue;
  }
}
```

```html
<html class="__dark">
  <head></head>
  <body></body>
</html>
```

#### (Optional) Consider adding a namespace prefix to a CSS variable property name to help avoid naming collisions.

> Why? Other libraries in your document using CSS variables are unlikely to use the same name and the same prefix.

```css
/* no namespace prefixes */
:root {
  --color-primary: red;
  --color-secondary: #00f;
}

/*
  namespace prefix b- — risk of name collisions with other libraries has been
  reduced
*/
:root {
  --b-color-primary: red;
  --b-color-secondary: #00f;
}
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Signals

**.\_\_(signal-name)**<br>
Example: `.__dark`

#### Signal rules:

- **Signals are classes that can be used to add or override styles in any other style rule.**
- **Signals are typically added to the `<html>` element, so they reach the whole document. They can be added to any element, and then affect only the content inside that element.**
- **Signals are named by prefixing a double underscore (\_\_) to a descriptive name. Signals use kebab-case to separate words.**

A component opts into a signal with `.__(signal-name) &`, which matches when the signal is on any ancestor of the component's root element.

In Cogent, `<html>` is the root element of the `Application` component, so a signal there reaches every component.

Signals do not break encapsulation of style rules because signals are opt-in. Style rules must be designed to use signals. In other words, signals do not directly provide styles.

> Why use signals? Because a signal can be added once in the document and trigger style changes anywhere in the document. Sometimes, adding states for all style changes either does not work or is unwieldy. A good example is themes. If every component needed states to accommodate every theme, the document would be unmanageable.

> Why are they called signals? Because they _signal_ to other style rules that they should change their styles. Think of the document CSS system being a large observer pattern and signals are events.

```css
/* theme example */
:root {
  &.__dark {
    /* overriding theme variables */
    --background-color: black;
  }
}

/* component example */
.button {
  .__dark & {
    /* overriding component styles */
    color: white;
  }
}
```

```html
<html class="__dark">
  <button class="button"></button>
</html>
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Globals

This section contains style rules that are applied to elements across the entire document. This includes _reset_ rules.

Resets live in the `reset` layer. Other globals can have a layer of their own or stay unlayered. See [Layers](#layers).

#### A global style rule, or _global_ has the specificity of a simple selector:

- **A [universal](https://developer.mozilla.org/en-US/docs/Web/CSS/Universal_selectors) selector; or**
- **A [type](https://developer.mozilla.org/en-US/docs/Web/CSS/Type_selectors) selector.**

**Global styles are applied to elements across the entire document.**

A global is not intended to be applied to specific content that will definitely only appear once in the application. When creating styling intended for such content, use components, which are detailed later in the section titled "Components."

Globals are useful to prevent declaring the same styles repeatedly and for repeated default styling.

> Why only permit type or universal selectors in globals? Globals are document-wide defaults, so they should stay simple and easy to override. Low specificity keeps them beneath every component, keeps conflicts between globals easy to predict, and keeps them from looking like components.

> Why allow type and attribute selectors when other CSS naming schemas do not? To avoid adding a large number of style classes and rules to the document merely to follow the component abstraction. Avoid blindly adhering to abstractions.

```css
/* avoid - specificity too high */
a.button {
}

/* good */
* {
  box-sizing: border-box;
}

a {
  text-decoration: underline;
}

div {
  box-sizing: border-box;
}
```

#### Global rules include reset style rules, which normalize the display across different browsers/clients.

In other words, a reset fixes an inconsistent default style among browsers/clients.

```css
/* not a reset - body.backgroundColor is not inconsistent among browsers */
body {
  background-color: red;
}

/* is a reset - body.margin is inconsistent among browsers */
body {
  margin: 0;
}
```

#### Global rules can use additional selectors like attribute selectors, but they must be contained within a `:where` pseudo-class function. The specificity of a global rule must not be greater than a type selector.

It is acceptable for a rule to have a specificity of multiple type selectors. Do not use class selectors (`.name`), even inside `:where()`, because they make a global look like a component.

> Why? Global rules can be useful to prevent redefining the same styles over and over, but their specificity must remain low so that components and other globals can predictably override them.

```css
/* avoid */
div {
  &:where(.error) {
  }
}

div.error {
}

input[type="email"] {
}

div#logo {
}

/* acceptable */
input {
  &:where([type="email"]) {
  }
}

div {
  &:where(#logo) {
  }
}
```

#### (Optional) Globals can be nested and style complex structure.

As long as the specificity is just simple selectors, this is permissible.

> Why can this be useful? One can create styled documents using simple HTML tags without adding classes all over the document. If more complexity is required, use components.

```css
/* acceptable */
table {
  border-collapse: collapse;
  font-size: 0.875rem;
  table-layout: fixed;
  width: 100%;

  > :where(thead) {
    font-weight: bold;

    > :where(tr) {
      border-bottom: 2px solid #fff;
    }
  }

  > :where(tbody) > :where(tr) > :where([data-format="overflow-text"]) {
    text-overflow: unset;
    white-space: normal;
  }
}
```

#### When a nested global styles an element that can contain other content, be specific to avoid overmatching.

Descendant selectors cascade into everything below them. If the element can accept children, such as a table cell or list item that holds components, a loose descendant selector also styles matching content inside those children. Use child combinators to stop at the intended depth.

```css
/* avoid - also matches the rows of any table nested inside a cell */
table {
  :where(tr) {
  }
}

/* good */
table {
  > :where(thead, tbody) > :where(tr) {
  }
}
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Components

**.(component)**<br>
Example: `.button`

This section is typically the most substantial portion of an application's styles.

A CHESS component is the stylesheet half of a Cogent component. In this part, _component_ means the stylesheet, and the JavaScript half is its `Component` subclass.

#### Component Structure Overview:

```css
.defining-rule {
  /* custom properties, then declarations */
  --defining-rule-gap: 4px;
  display: flex;

  /* fragments */
  div {
  }

  .fragment__defining-rule {
    > span {
    }
  }

  /* signal opt-ins */
  .__signal & {
    div {
      color: red;
    }
  }

  /* states */
  && {
    &.state--defining-rule {
    }

    > .state-2--defining-rule div {
    }
  }

  /* extensions */
  .inner-component {
  }

  /* media & container queries */
  @media (min-width: 640px) {
    & {
    }
  }
}

/* animations */
@keyframes state {
}
```

#### A component is a set of related style rules that are applied as a group to document content.

> Why the name _component_? It is the stylesheet half of a Cogent component, paired with the [`Component`](#component-classes) subclass of the same name.

#### Components consist of many types of style rules:

- **The defining rule.**
- **Component fragments, which apply default styling to child content.**
- **Component signal opt-ins.**
- **Component states, which apply dynamic styling to content.**
- **Component extensions, which apply styling to inner components.**
- **Component media and container queries.**

These types will be described later in this manual.

#### Typical specificity of a component's rules:

| Rule          | Example                           | Specificity |
| ------------- | --------------------------------- | ----------- |
| Global        | `button`                          | (0,0,1)     |
| Defining rule | `.button`                         | (0,1,0)     |
| Fragment      | `.button > span`                  | (0,1,1)     |
| Signal opt-in | `.__dark .button`                 | (0,2,0)     |
| State         | `.button.button.selected--button` | (0,3,0)     |

Each rule beats the ones above it. This ladder is what makes CHESS's specificity predictable. Fragments that stack several classes or pseudo-classes can climb past a signal opt-in or state, which is one more reason to keep fragment selectors simple. Globals placed in a [layer](#layers) lose to every unlayered component, whatever their specificity.

#### The _defining rule_:

- **Each component has at least one style rule, the _defining rule_.**
- **The defining rule uses a class selector with a unique name.**
- **The unique name is the _component name_.**
- **The component name should be nounal.**
- **The defining rule is applied to document content to trigger component styling. The element it is applied to is the component's _root element_.**
- **When listing the style rules for a component, list the defining rule first.**

For the component name, the use of gerunds, infinitives, and participles are discouraged because even though they can function as nouns/adjectives in a sentence, they are typically perceived as verbs.

Sometimes the term "defining rule" simply refers to the class selector used by the defining rule.

> Why is the _component name_ unique? The component name serves as a namespace to group all of the component's style rules, and its uniqueness helps reduce name collisions with other style rules.

> Why prefer nounal names? Components are _things_, just like nouns. They represent content on the page.

```css
/* defining rule for component */
.button {
}
```

#### A component is _applied_ to document content by adding the component's defining rule to the content's class attribute.

The defining rule must be applied to content, even if the defining rule doesn't apply any styling.

```css
/* component - defining rule */
.button {
}
```

```html
<!-- component is being applied to the content below -->
<div class="button">Click</div>
```

#### An element can only have a single component applied to it.

In other words, multiple components cannot be applied to the same content. A composite is a single component, even though it uses two classes (see [Components - Composites](#components---composites)).

> Why? The combining of components' styling leads to confusion and specificity uncertainty.

```css
.button {
}

.error-button {
}
```

```html
<!-- avoid - multiple components applied -->
<div class="button error-button">
  <svg></svg>
</div>
```

#### Breaking up a document into components is an excellent way to reduce styling complexity and encourage style reuse.

```html
<!-- component - form-container -->
<div class="form-container">
  <div>Welcome to my form.</div>

  <!-- component - email-field -->
  <input class="email-field" />

  <!-- component - address-field -->
  <input class="address-field" />
</div>
```

#### All of a component's style rules are defined together in the same place in a style sheet.

A component must keep all of its rules in a single file.

> Why? By grouping all of a component's style rules, a developer can more easily locate and understand a component's purpose. Also, the order of rules matters and keeping all rules together keeps the order clear and accessible.

#### Name a component after its `Component` subclass, in kebab-case.

For example, `class RedButton` becomes `.red-button`. A component with no subclass, such as part of a host page, takes a name in natural word order, as one would say it.

> Why? With one name for both halves of the component, each is easy to find from the other.

```javascript
export class RedButton extends Component {}
```

```css
.red-button {
}
```

#### A component's _API_ is its defining rule, its documented states, and its custom properties.

Outer components and the application change an inner component only through its API: they apply its states or set its custom properties. Beyond that, an outer component's extensions should mostly just place the inner component (see [Components - Extensions](#components---extensions)). Document the states and custom properties a component offers.

In JavaScript, [`components/component.js`](#componentscomponentjs-is-the-source-of-truth-for-what-a-components-boundary-permits) draws the same boundary.

> Why? A small, explicit surface lets a component change its internals without breaking the components around it.

#### Name a component's custom properties with the component name first, then the property, then any modifier: `--(component)-(property)-(modifier)`.

Outer code can set them from an extension rule or in a theme. To let a theme set one, give the default inside `var()` rather than declaring it on the root element.

> Why give the default inside `var()`? A value the element inherits, such as one set on `:root`, cannot beat a value declared on the element itself.

```css
.button {
  --button-padding: 0.375rem;
  background: var(--button-bg, #eee);
  padding: var(--button-padding);

  && {
    &.large--button {
      --button-padding: 0.5rem;
    }
  }
}

/* theme - works because .button does not declare --button-bg */
:root {
  --button-bg: #ddd;
}

/* extension - sets the inner component's custom property */
.card {
  > .button {
    --button-bg: #fff;
  }
}
```

#### When the defining rule has no styles, there is no need to define it.

However, it still must be applied to HTML content.

> Why apply a non-existent CSS rule? Even if the defining rule does not exist in CSS, it still functions as a target for selectors used by other component rules.

```css
/* component "button" - no defining rule */

.button {
  /* fragment */
  a {
  }
}
```

```html
<!-- defining rule still applied - necessary to target the `a` fragment -->
<div class="button">
  <a></a>
</div>
```

#### Skip namespace prefixes on component class names. Cogent's build scopes them.

The JavaScript marks each class name with the [scoped marker](#mark-class-names-with-the-scoped-marker-in-javascript-and-write-them-as-plain-classes-in-the-stylesheet), and the build rewrites the name in the JavaScript and the stylesheet together, so it cannot collide.

```css
/* avoid - a prefix the build makes unnecessary */
.b-button {
}

/* good */
.button {
}
```

#### Prefer a file for each component, named after the component.

In Cogent, the file lives in `components/styles` and the component's JavaScript file imports it, as [the Library](#keep-a-components-css-in-componentsstyles-and-import-it-at-the-top-of-the-component-file) describes.

> Why? A file per component emphasizes how components are isolated and decoupled, and the shared name makes each half easy to find from the other.

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Components - Fragments

Fragments are rules that style a component's child content.

#### Fragments style a component's child content.

Prefer to use the simplest selectors possible that will not overmatch.

> Isn't this madness? The prevailing wisdom is that using child combinators leads to specificity problems and unmanageable CSS. In my experience, as long as components are well designed, selecting child content via type simple selectors, combinators, and pseudo-classes results in far less work, code, and complexity. The risk of overmatching is real. But, since CSS gives us a huge array of selectors, we can use them to be very specific as to what we select. Instead of ignoring all of the tools CSS gives us, we should embrace and use them.

```html
<div class="button">
  <span><svg></svg></span>
</div>
```

```css
.button {
  /* fragment - type selectors and combinators to target the svg */
  > span > svg {
  }
}
```

#### If overmatching is a problem, use specific type selectors, child/sibling combinators, `:where`, and/or pseudo-classes.

Being very precise with type selectors, combinators, and pseudo-classes can negate overmatching.

```html
<table class="footer">
  <tbody>
    <tr>
      <td>Target</td>
      <td></td>
    </tr>
  </tbody>
</table>
```

```css
.footer {
  /* fragment - very specific to match exactly - uses a single class selector */
  > tbody {
    > tr {
      > td:first-of-type {
      }
    }
  }
}

/* alternative - :where() narrows the match without adding specificity */
.footer {
  > tbody > tr > td:where(:first-of-type) {
  }
}
```

#### A single fragment rule can target one or many document elements.

There does not need to be a mapping between a fragment rule and a single document element.

```html
<table class="footer">
  <tbody>
    <tr>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>
```

```css
.footer {
}

.footer {
  /* fragment - matches five elements */
  > tbody {
    > tr {
      > td {
      }
    }
  }
}
```

#### Alternatively, a fragment may be defined with a single class selector formed by combining (1) a fragment identifier, (2) two underscores (\_\_), and (3) the component name.

Such fragments are called "named fragments."

Whether to name a fragment or reach it through the cascade is the developer's choice.

> Why name a fragment? The name says what the element is in the `fe()` call that creates it, and the rule keeps matching when the markup around the element changes. The cascade needs no names at all.

```html
<button class="button">
  <span class="icon__button"><svg></svg></span>
</button>
```

```javascript
// the same markup, built in the component
fe(this.dom, fe("span.:::icon__button:::", iconDOM));
```

```css
.button {
  /* named fragment */
  .icon__button {
  }
}
```

#### Named fragments can use additional selectors to select the child content.

In this way, a named fragment is a type of subcomponent.

> Why? It can be very convenient.

```html
<button class="button">
  <span class="icon__button"><svg></svg></span>
</button>
```

```css
.button {
  .icon__button {
    /* acceptable */
    > svg {
    }
  }
}
```

#### Pseudo-elements are child content and are styled by fragment rules.

```css
.button {
  /* fragment - using a pseudo-element selector */
  &::before {
  }

  /* fragment - using a pseudo-element selector */
  > div::after {
  }

  /* fragment - using a pseudo-element selector */
  table a::first-letter {
  }
}
```

#### Prefer to define fragments in the order they target the component's HTML structure.

```css
.button {
  /* discouraged - fragments defined out of order */
  span:last-child {
  }

  span:first-child {
  }
}

/* preferred - fragments defined in the same order they appear in the html */
.button {
  span:first-child {
  }

  span:last-child {
  }
}
```

```html
<div class="button">
  <span></span>
  <span>Click Me</span>
</div>
```

#### Fragments can be defined but not used. Fragments can be optional.

In other words, the existence of a fragment does not mean it must be applied to document content. Fragments may be created to accommodate different content structure scenarios for a component.

```css
/* component */
.button {
}

/* fragment - optional; only applied if the button has an icon */
.button {
  svg {
  }
}
```

```html
<!--
  notice that the fragment was not applied because the button does not have
  an icon
-->
<div class="button">Click</div>
```

#### Prefer to apply a single fragment rule to an element.

In other words, applying multiple fragments to the same content is discouraged.

> Why? The composition of fragments leads to confusion and specificity issues.

```html
<div class="button">
  <svg></svg>
</div>
```

```css
/* discouraged - multiple fragments will target the same content */
.button {
  svg {
  }

  > * {
  }
}
```

#### A fragment may select an inner component's root element, but never content inside the inner component.

A fragment that lands on an inner component's root element is an extension. See [Components - Extensions](#components---extensions).

#### Do not put an outer component's named fragment class on an inner component's root element.

Select that element with an extension instead.

> Why? The element would take rules from two components through two class selectors, which reads like two components applied to one element. The specificity also collides: the named fragment `.card .actions__card` and the inner component's signal opt-in `.__dark .button` are both (0,2,0), so file order would decide which wins.

```html
<div class="card">
  <!-- avoid - the card's named fragment on the button's root element -->
  <button class="button actions__card"></button>
</div>
```

```css
/* good - an extension selects the button's root element */
.card {
  > .button {
  }
}
```

#### If it is difficult to select child content due to deep nesting or any other issue, consider breaking up the component into smaller components.

> Why? Smaller components are easier to comprehend.

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Components - Signals

#### Define signal opt-ins after fragments and before states.

Signal opt-ins usually adjust a component's default look, such as a theme, so they sit next to the default styling. States describe runtime changes on top of that look, so they come after.

> Do states still win when a signal is active? Yes. States use `&&`, which gives them higher specificity than a signal opt-in's default styles.

```css
.button {
  /* fragments */
  > span {
  }

  /* signal opt-ins */
  .__dark & {
    > span {
    }

    && {
      &.selected--button {
      }
    }
  }

  /* states */
  && {
    &.selected--button {
    }
  }

  /* extensions */
  .inner-component {
  }
}
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Components - States

This section describes the portion of a component's style rules that are states.

**.(state)--(component)**<br>
Example: `.error--button`

#### States:

- **States are style rules that change the appearance, behavior or any other aspect of a component or a component's child content.**
- **Prefer to define states by using a single class selector formed by combining (1) a state identifier, (2) two hyphens (--), and (3) the component name. The state identifier describes a condition or variant, such as `selected`, `error`, or `large`.**
- **A rule whose pseudo-class reflects a runtime condition is a state rule. Examples include `:hover`, `:focus`, `:checked`, and a `:has()` that tests for a state class.**

A pseudo-class that only describes structure, such as `:first-child` or a `:has()` that tests for markup that never changes, belongs in a fragment. `:has()` can be either; ask whether what it tests can change at runtime.

States can be applied to any content in a component. This includes content already targeted by another rule.

Prefer to use the simplest selectors possible that will not overmatch.

> Why describe a condition or variant? States are _modifiers_. They represent change on the page, or a configuration chosen when the content is created.

```css
.button {
  /* fragment - structural; a button without a label never gains one */
  &:not(:has(.label__button)) {
  }

  && {
    /* state - the child's state class comes and goes */
    &:has(> .busy--button) {
    }
  }
}
```

```css
.button {
  /* states are in && blocks */
  && {
    /* state */
    &.selected--button {
    }

    /* state */
    &:focus {
    }
  }
}
```

#### Define states inside a double `&&` block.

`&&` repeats the parent selector. Inside `.button`, `&&` becomes `.button.button`, and the state's own class or pseudo-class adds one more: `.button.button.selected--button` has a specificity of (0,3,0). Inside a fragment, `&&` repeats the whole fragment selector, so `.button > span` becomes (0,2,2) before the state is added.

> Why? The extra class lifts states above the component's fragments and signal opt-ins (see the [specificity ladder](#typical-specificity-of-a-components-rules)). The block also indents state code, which makes it easier to read.

```css
/* avoid */
.button {
  &&.selected--button {
  }
}

/* avoid */
.button {
  .selected--button {
  }
}

/* good */
.button {
  && {
    /* state */
    &.selected--button {
    }
  }
}
```

#### States are applied to content for styling that may change during runtime or for initial configuration.

In other more simple terms, a state is for anything that may vary either when created or in realtime due to user interaction.

They should not be used for default styling. For changes to default styling, see the section titled "Composites".

> If a rule is dynamic and applied indeterminately — it could be due to user interaction like a click — then a state is appropriate.

> Also, if a style rule can vary based on the content's initial configuration, then a state is appropriate.

```css
.button {
  && {
    /*
      state - added or removed based on whether the button is selected
      (changing content)
    */
    &.selected--button {
    }
  }
}

.user {
  && {
    /*
      state - added or removed based on whether the user is banned
      (configuration)
    */
    &.banned--user {
    }
  }
}
```

```html
<div class="button selected--button">Click to select</div>
```

```javascript
// the component toggles the state
this.classList.toggle(":::selected--button:::", isSelected);
```

#### States that use pseudo-classes do not require a unique class name.

> Why? An additional class does not help target the content and creates complexity for no advantage.

```css
/* component */
.button {
}

/* avoid */
.button {
  && {
    &.focus--button:focus {
    }
  }
}

/* good - states using pseudo-classes do not require a unique class name */
.button {
  && {
    &:focus {
    }
  }
}
```

#### Multiple states can be applied to the same content.

> Specificity problems when using multiple states? Consider creating a new state instead.

#### Define a state either nested under the fragment it applies to or on the root element, whichever reads better. Either way, place it after the other rules in its block.

Nesting a state under its fragment keeps the structure and its states together. Defining it on the root element (or on a shared ancestor fragment) works well when a state touches several parts of the inner structure, because it avoids repeating selectors.

> Why allow both? Neither placement is clearly better in every case. Pick the one that makes the component easier to read.

```css
/* avoid - state above fragment */
.button {
  svg {
    && {
      &:focus {
      }
    }

    path {
    }
  }
}

/* good - state nested under the fragment it applies to */
.button {
  svg {
    path {
    }

    && {
      &:focus {
      }
    }
  }
}

/* also good - state defined on the root element */
.button {
  svg {
    path {
    }
  }

  && {
    svg:focus {
    }
  }
}
```

#### In HTML, prefer to write state classes after other classes. If multiple states are applied, there is no need to sort them.

```css
/* component */
.button {
  && {
    &.selected--button {
    }

    &.error--button {
    }
  }
}
```

```html
<!-- discouraged - states listed before defining rule -->
<div class="selected--button error--button button"></div>

<!-- preferred -->
<div class="button error--button selected--button"></div>
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Components - Composites

**.(composite-component)-(composed-component)**<br>
Example: `.toggle-button.button`

#### A "composite component" — or simply "composite" — inherits the styling of the component being composed, known as the composed component.

Composites can add new rules or override existing composed component rules.

- **Define the composite's name (its class selector) by combining (1) a descriptive name for the composite, (2) a single hyphen, and (3) the component name for the composed component.**
- **The composite's defining rule is two class selectors: the composite name (class selector) and the composed component's defining rule.**
- **Apply the class selectors for the composite and the composed component together to HTML content. Write the composite class after the composed component class in HTML.**
- **Write overridden rules before new rules.**

See the examples below.

> Why use composites? Use one when it prevents defining significant amounts of redundant styling. Do not abuse the concept for the same reasons we avoid treacherous class hierarchies when programming.

```css
/* component to be composed (composed component) */
.button {
  & > span:first-child {
  }

  .icon__button {
  }

  && {
    &.hover--button {
    }
  }
}

/* composite component */
.fancy-button.button {
  /* overriding fragment */
  & > span:first-child {
  }

  /* overriding named fragment */
  & .icon__button {
  }

  /* new composite fragment rule - not overriding */
  &::before {
  }

  /* overriding state */
  && {
    &.hover--button {
    }
  }
}
```

```html
<!-- apply composite and composed classes -->
<button class="fancy-button button"><span></span></button>
```

```css
/* avoid */
.button.fancy-button {
}

/* good - composite class selector before composed component's defining rule */
.fancy-button.button {
}
```

#### Scenarios where composites can be preferred over using states:

- **The composite is changing the default styling of the composed component.**
- **The composite is changing the default structure of the composed component.**
- **New styles must be added to a new file rather than the original file where the composed component is defined.**
- **Or, the new component is fundamentally different than the composed component.**

Creating a composite or adding more states to a component is a judgment call.

```css
/* state is more appropriate */
.button {
  && {
    &:focus {
      background: red;
    }
  }
}

/* composite is more appropriate */
.clown-button.button {
  background: url("clown.png");

  a {
    &:hover {
    }
  }

  && {
    &.selected--button {
      background: url("fireworks.png");
    }
  }
}
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Components - Extensions

This section concerns rules where outer components style inner components.

#### Extensions add or override styles on an inner component's root element.

The root element is the element that the inner component's defining rule is applied to. Create an extension by starting from the outer component's defining rule and selecting that root element.

> Why use extensions? The outer component decides where an inner component sits, so it supplies the inner component's placement.

```css
/* component */
.outer {
}

/* component */
.inner {
}

/* extension */
.outer {
  .inner {
  }
}
```

```html
<div class="outer">
  <div class="inner"></div>
</div>
```

#### An extension may select the inner component's root element through the outer component's own fragments, using type selectors, attribute selectors, combinators, or pseudo-classes. It does not have to use the inner component's defining rule.

However it gets there, an extension stops at the root element. The inner component's fragments, named fragments, and other child content belong to the inner component and are off-limits.

> Why allow reaching the root element without its class? The root element is part of the outer component's structure too. The outer component decides where the inner component sits and how it fits, and selecting that element like any other fragment is often the most natural way to do it.

> Why stop at the root element? The inside of an inner component is that component's business. Reaching into it breaks encapsulation and leads to nondeterministic specificity and styling.

```html
<div class="card">
  <footer>
    <button class="button" type="submit">
      <svg class="icon__button"></svg>
    </button>
  </footer>
</div>
```

```css
.card {
  /* good - extension using the inner component's defining rule */
  > footer > .button {
  }
}

/* also good - same root element, reached through the card's fragments */
.card {
  > footer > [type="submit"] {
  }
}

.card {
  /* avoid - styles the button component's named fragment */
  .icon__button {
  }

  /* avoid - styles content inside the button component */
  .button > svg {
  }
}
```

#### Prefer extensions for placement: margins, grid and flex placement, and order. For other changes, use the inner component's API.

Set one of the inner component's custom properties or apply one of its states, rather than overriding its styles directly.

> Why? An extension can tie with the inner component's own signal opt-ins. `.card .button` and `.__dark .button` are both (0,2,0), so which one wins would depend on file order. An inner component rarely sets its own placement, so placement leaves nothing to tie with. Its API, by contrast, is built to be changed from outside.

```css
.card {
  > .button {
    /* preferred - uses the button's API */
    --button-bg: #fff;

    /* preferred - placement */
    margin-block-start: 1rem;
  }
}

/* discouraged - overrides the button's own styling */
.card {
  > .button {
    background: #fff;
  }
}
```

#### Extensions are defined below states.

```html
<div class="outer">
  <span></span>
  <div class="inner"></div>
</div>
```

```css
/* avoid - extension should be below the fragment and states */
.outer {
  .inner {
  }

  > span {
  }

  && {
  }
}

/* good */
.outer {
  > span {
  }

  && {
  }

  .inner {
  }
}
```

#### Do not overmatch content in inner components.

A loose descendant selector in the outer component can match content inside an inner component by accident. Be specific enough to stop at the inner component's root element.

> Why? Breaking a component's encapsulation leads to nondeterministic specificity and styling.

```html
<div class="outer">
  <span></span>
  <div class="inner">
    <span></span>
  </div>
</div>
```

```css
/* avoid - fragment overmatches span in the inner component */
.outer {
  span {
  }
}

/* good */
.outer {
  > span {
  }
}
```

#### Extensions that target inner composites must include the composite's full defining rule.

> Why? This ensures the necessary specificity.

```css
.toggle-button.button {
}

/* avoid */
.outer {
  > .toggle-button {
  }
}

/* good - included the full defining rule for the composite */
.outer {
  > .toggle-button.button {
  }
}
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Components - Media & Container Queries

#### Media and container queries are defined at the bottom of a component's styles.

> Why? Media queries change styles based on the viewport and the device's characteristics and settings. Container queries change them based on the space a container gives. By defining them at the bottom of a component's styles, it is easier to see how the component's styles change in each case.

#### Use container queries when a component should respond to the space its container gives it, and media queries when it should respond to the viewport or the device.

Name containers and query them by name. A container query cannot style the container itself, so declare the container on an outer element, often an outer component's root element, and query it from inside.

> Why prefer container queries for layout? The same component can sit in a wide main area or a narrow sidebar. The viewport's width says nothing about which.

```css
.sidebar {
  container: sidebar / inline-size;
}

.card {
  @container sidebar (min-width: 320px) {
    & {
      display: flex;
    }
  }
}
```

#### Mobile-first or desktop-first is each application's decision. Whichever it chooses, write a component's breakpoints in the order they build on each other.

Mobile-first starts from the narrowest layout and adds breakpoints in ascending `min-width` order. Desktop-first starts from the widest layout and adds them in descending `max-width` order. Media and container queries work the same way. Choose one direction for the whole application.

Common breakpoints are `640px`, `768px`, `1024px`, `1280px`, and `1440px`.

> Why order them? Several breakpoints can match at once, and when they set the same property, the last one in the source wins. Writing them in the direction they build keeps the closest match last.

```css
/* mobile-first - ascending min-width */
.button {
  && {
    &:focus {
    }
  }

  /* after all other component rules, define breakpoints */
  @media (min-width: 640px) {
    & {
    }

    && {
      &:focus {
      }
    }
  }

  @media (min-width: 1024px) {
    & {
    }
  }
}

/* desktop-first - descending max-width */
.button {
  @media (max-width: 1023px) {
    & {
    }
  }

  @media (max-width: 639px) {
    & {
    }
  }
}
```

#### When overriding a style rule inside a media query or container query, write the overridden rule exactly as it appeared earlier.

> Why? The query's rule then has the same specificity as the rule it overrides, and because the query comes later in the component, it wins.

```css
.button {
  div {
    > div {
      > div:first-of-type {
      }
    }
  }

  @media (min-width: 1024px) {
    /* write the rule being overridden exactly as above */
    div {
      > div {
        > div:first-of-type {
        }
      }
    }
  }
}
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Components - Documenting Components

#### Be wary of documentation. Documentation of a component can easily go stale.

Detailed documentation of a component's structure and usage is typically not worth it. Document when something is unclear.

Example - Documentation is useful here because the pseudo-element effect is not obvious.

```css
.button {
  /* ripple effect */
  &::before {
  }
}
```

#### When listing multiple components in a single file, consider adding a comment to separate them.

```css
/* fancy-button */
.fancy-button {
}

/* simple-button */
.simple-button {
}
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Overrides

These rules are designed to add styles or change style properties that other rules define. They `override` those rules.

#### Overrides use the same selectors as the rule they are overriding and apply new styles by either overriding existing styles or adding new ones.

Overrides can change the styling of any other rules: globals, components, and everything else are available for overriding. Overrides can also be used to theme an application.

> When are overrides appropriate? When one cannot change the HTML or CSS for a document or third-party library, creating new components is not an option, or you are building an SPA that requires it. In such a case, overrides are the only way to change the styling of the document. Third-party code with hard-coded HTML and CSS is a good use case for when overrides are appropriate.

> Why not just use CSS custom properties? While custom properties work to create themes, it can become oppressive, verbose, and inflexible to add a custom property for every style that may need to change. Also, CSS custom properties can not be used to add styles that are not already defined, unlike overrides that can add styles that were not anticipated earlier.

```css
/* component: button */
.button {
  color: red;
}

/* override */
.button {
  /* overriding color */
  color: blue;

  /* overrides can also add new styles like text-align */
  text-align: center;
}
```

#### Overrides of layered code can be defined anywhere.

Unlayered rules beat layered ones, so an unlayered override of third-party CSS in its own layer wins wherever it appears. Still use the same selectors as the rule being overridden, so a reader can see what is being overridden.

```css
/* vendor/charts.css */
@layer charts {
  .legend {
    color: red;
  }
}

/* overrides.css - unlayered; wins no matter which file loads first */
.legend {
  color: blue;
}
```

#### Overrides in the same layer as the rules they override are defined after them.

For example, unlayered code that changes other unlayered code. These are the only rules where order matters.

```css
/* default variables */
:root {
  --button-color: red;
}

.button {
  color: var(--button-color);
}

/* overrides */

/* new blue sub-theme */
:root {
  --button-color: blue;
}
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Animations

#### Prefer to give an animation the same name as the class that uses it. Define the animation immediately following the component that uses it.

Note that `@keyframes` rules cannot be defined nested within a component. They are defined after the component that uses them.

Many rules that use animations will be component states.

```css
/* discouraged */
@keyframes spinning {
}

.button {
  && {
    &.spinning--button {
      animation-name: spinning;
    }
  }
}

/*
  preferred - animation has the same name and defined after the class that uses
  it
*/
.button {
  && {
    &.spinning--button {
      animation-name: spinning--button;
    }
  }
}

@keyframes spinning--button {
}
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

## Miscellaneous

### F.A.Q.

> Is CHESS flexible with regards to its rules?

Yes, be as flexible as necessary. An inflexible approach towards CSS is doomed to fail.

> What about id selectors, e.g., `#image`?

Avoid id selectors for styling because their specificity is so high that CHESS's class-selector-based methodology falls apart.

> How does one solve CSS specificity problems?

If in a pinch, an easy way to raise CSS specificity is by repeating class selectors.

```css
/* component */
.button {
}

/* simple technique to increase specificity - repeat class selector */
.button.button {
}

.button.focused--button {
}
```

> What about selector performance?

Do not concern yourself with selector performance. The runtime difference between optimized and unoptimized CSS is nearly always inconsequential.

> Where are the utility rules?

Inclusion of utility rules would impose more strict rule ordering, which CHESS proscribes. Instead of utilities, use theming rules.

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Comparison to BEM

BEM gives every styled element a custom class, in both the CSS and the HTML. It avoids specificity conflicts, at the cost of significant overhead for developers.

```html
<!-- BEM - lots of custom CSS classes and lots of classes in HTML -->
<figure class="photo">
  <img class="photo__img" src="me.jpg" />
  <figcaption class="photo__caption">Look at me!</figcaption>
</figure>
```

```css
/* BEM */
.photo {
}

.photo__img {
}

.photo__caption {
}
```

Prominent differences between CHESS and BEM:

- BEM frowns on resets.
- BEM discourages elements, attribute selectors, and global selectors.
- BEM leads to larger style sheets due to its more atomic naming schema.

Initially, CHESS used the BEM terms _block_ and _element_. Ultimately, CHESS dropped these terms because they were confusing since block and element already have special meaning in CSS, HTML, and JavaScript. See block ([HTML](https://developer.mozilla.org/en-US/docs/Web/HTML/Block-level_elements), [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/Syntax#CSS_declaration_blocks), [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/block)) and element ([HTML](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)).

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Comparison to Tailwind

Tailwind is a utility-first paradigm that eschews component-based design. It puts lots of predefined classes in the HTML and keeps custom CSS to a minimum.

```html
<!-- Tailwind - lots of predefined classes in HTML -->
<input
  class="bg-gray-50 border-gray-300 focus:ring-3 focus:ring-blue-300 h-4 w-4 rounded"
/>
```

I like Tailwind, and I understand the motivation. However, I prefer thinking of documents as being composed of composable blocks rather than building up structure with loads of small classes — especially for SPA projects.

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

# Library

The library is Cogent's code: components, managers, utilities, and the build plugins they rely on. It follows the rest of this manual, and its stylesheets follow [CHESS](#css-and-html-chess). This part covers what is specific to building on the library and what a host project must provide.

- [Component Classes](#component-classes)
- [Component Lifetime](#component-lifetime)
- [Shared Managers](#shared-managers)
- [Host Contract](#host-contract)
- [Type Checking](#type-checking)
- [Claude Setup](#claude-setup)

**[⬆ Table of Contents](#toc)**

---

## Component Classes

#### Subclass `Component` for anything with behavior or a lifetime. Use `fe` alone for markup that has neither.

#### Build a component's interior with `fe(this.dom, ...)` from inside the constructor.

#### Take content in as a parameter rather than reaching into another component to place it.

The stylesheet keeps the same boundary: an outer component changes an inner one only through its [API](#a-components-api-is-its-defining-rule-its-documented-states-and-its-custom-properties).

#### `components/component.js` is the source of truth for what a component's boundary permits.

Add a member to the public surface when something needs one rather than in advance. Treat a call to `unsafeDOM` as something to justify.

#### Anything that lives above the application, such as a tooltip, a toast, or a dialog, extends `Popup`.

> Why? Mounting and unmounting then go through the application's popup layer instead of the document.

#### Mark class names with the scoped marker in JavaScript, and write them as plain classes in the stylesheet.

The root class tracks the JavaScript class name, as [CHESS](#name-a-component-after-its-component-subclass-in-kebab-case) describes. Named fragments are marked the same way. The [Host Contract](#host-contract) explains the build step that resolves the markers.

```javascript
// tooltip.js
fe("div.:::tooltip:::");
fe("div.:::arrow__tooltip:::");
```

```css
/* tooltip.css */
.tooltip {
  .arrow__tooltip {
  }
}
```

#### Keep a component's CSS in `components/styles` and import it at the top of the component file.

**[⬆ Library](#library)**

---

## Component Lifetime

#### Event handlers are arrow-function class fields.

> Why? The reference stays stable, so the handler can be removed again.

```javascript
class Menu extends Component {
  #onKeydown = (event) => {};
}
```

#### Add listeners on the document or the window when they start mattering, and remove them when they stop, rather than for the life of the component.

#### An override of `destroy` ends with `super.destroy()`.

The override releases what the DOM will not: timers, animations in flight, and listeners on anything outside the component's own root.

> Why? Forgetting the call leaks everything the base would have released, including the walk that destroys nested components.

#### Clear fields that hold nodes or components only when the component can be destroyed while something outside may still hold it.

A popup qualifies, as does a child destroyed while its parent lives on, like a list row. A component that lives exactly as long as its owner, like a view, can skip it.

#### Work still in flight when a component is destroyed checks `destroyed` when it lands, rather than counting on cleared fields.

**[⬆ Library](#library)**

---

## Shared Managers

#### Reach a shared manager through `app` in `/host` when a component needs one and has no wiring site.

Import the created instance instead when its typing matters, since `app` is annotated loosely on purpose.

**[⬆ Library](#library)**

---

## Host Contract

Three things the library needs from whatever project embeds it. None can be enforced, and two of them fail quietly rather than loudly, which is why they are written down here instead of left to be discovered.

**`__DEV__`, from the build.** Several client modules branch on it at runtime to warn that a caller has violated an invariant. They expect the bundler to substitute a literal for the name, through @rollup/plugin-replace or an equivalent.

**`:::name:::` CSS class markers, from the build.** Components write their class names as `:::modal:::` rather than `modal`, and a scoped-class rewrite turns each into a real name in the JavaScript and the stylesheets at once. `build/plugins/rollup-scoped-classes.js` is that rewrite, and the build has to install it.

**`mountApp`, at runtime.** `host/app.js` holds what the library reaches for where it has no wiring site. See `Application` for how to mount managers.

**[⬆ Library](#library)**

---

## Type Checking

#### Set jsconfig.json's `moduleResolution` to one that reads the `imports` field.

The default, `classic`, does not read it. `bundler`, `node16`, and `nodenext` all do; `bundler` is the laxest of the three.

#### Make sure the type checker includes Cogent's files.

When Cogent is vendored into `/lib`, `**/*` already includes it. When it is installed in `/node_modules`, include it explicitly. A wildcard such as `**/*` never matches inside `node_modules` on its own, so the rest of `node_modules` stays out without an `exclude`.

```json
{
  "compilerOptions": {
    "checkJs": true,
    "moduleResolution": "bundler"
  },
  "include": ["**/*", "node_modules/cogent/**/*"]
}
```

**[⬆ Library](#library)**

---

## Claude Setup

#### Import Cogent's CLAUDE.md from the project's root CLAUDE.md, using the path where Cogent lives.

```markdown
<!-- cogent in /node_modules -->

@node_modules/cogent/CLAUDE.md

<!-- cogent in /lib -->

@lib/cogent/CLAUDE.md
```

**[⬆ Library](#library)**

---

# SQL

SQL lives in the [data layer](#common-technical-categories-and-subfolders): data functions are the only code that queries the database. These rules cover SQL in `.sql` files and in query strings in JavaScript. Prettier does not format SQL, so its layout is kept by hand. The examples are MySQL.

- [SQL Terms](#sql-terms)
- [Database Naming](#database-naming)
- [Queries](#queries)
- [SQL Formatting](#sql-formatting)

**[⬆ Table of Contents](#toc)**

---

## SQL Terms

The formatting rules use these terms. The [Dictionary](#structured-query-language-sql-sql-statements-or-commands-sql-clauses) has more on SQL.

- A **statement** is one complete instruction to the database, such as a query, an insert, an update, or a delete.
- A **clause** is a part of a statement led by a keyword, such as `SELECT`, `FROM`, `JOIN`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, or `LIMIT`. A statement is a series of clauses.
- An **expression** evaluates to a value. It can be a literal (`42`, `'Ada'`), a column (`users.name`), a function call (`COUNT(*)`), or a combination of these (`price * quantity`).
- An **operator** combines or compares the values in an expression:
  - arithmetic: `+`, `-`, `*`, `/`, `%`
  - comparison: `=`, `<>`, `!=`, `<`, `>`, `<=`, `>=`, `BETWEEN`, `LIKE`, `IN`, `IS NULL`
  - logical: `AND`, `OR`, `NOT`
  - set: `UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`, which combine the results of whole queries

```sql
-- one statement with three clauses
SELECT
  name,
  price * quantity AS total -- an expression with the operator *
FROM orders
WHERE
  quantity > 10
  AND status = 'shipped';
```

**[⬆ SQL](#sql)**

---

## Database Naming

#### Name databases, tables, and columns with nouns.

> Why? A database stores things, and nouns name things.

#### Name databases and tables in lowercase snake_case.

> Why? In MySQL, whether a table name is case-sensitive depends on the server's operating system. Lowercase names behave the same everywhere, and snake_case is the common convention for SQL names.

#### Name a table with a plural noun.

> Why? A table holds many rows, and a plural reads naturally in a query: `FROM users`.

#### Name a join table after the tables it joins, such as `channels_users`.

#### Name columns in lowerCamelCase and follow the JavaScript [naming rules](#naming), such as `userID` and `createdMS`.

> Why? A row maps onto its [entity type](#map-database-schema-to-types-defined-in-jsdoc-such-types-are-entity-types) without renaming, so a column has one name in SQL and in JavaScript.

#### Name a single-column primary key `id`. Name a column that references another table's `id` with that table's singular noun plus `ID`, such as `userID` for `users.id`.

> Why? A reference names its table, so `users.id = comments.userID` reads without a lookup.

#### Name an index `idx_` followed by its columns, in index order. Start the name of a unique index with `uq_` instead.

Write each column in snake_case, shortened to the word that identifies it, such as `user` for `userID`. Leave out the table name, since an index name only has to be unique within its table.

```sql
-- good
ALTER TABLE stars_user_history
  ADD INDEX idx_user_created (userID, createdMS);

ALTER TABLE users
  ADD UNIQUE INDEX uq_site_email (siteID, email);
```

**[⬆ SQL](#sql)**

---

## Queries

#### Pass values to a query through `?` placeholders. Never insert a value into the query string.

> Why? The driver treats each placeholder value as data, so a value cannot change the query. A value inserted into the string can, which is SQL injection.

Text written in the code itself, such as an enum value or a condition chosen by an `if`, can be inserted.

```javascript
// avoid
await query(`SELECT * FROM users WHERE email = '${email}'`);

// good
await query("SELECT * FROM users WHERE email = ?", [email]);

// acceptable - the inserted text is a constant in the code
await query(`SELECT * FROM users WHERE type = '${UserTypes.ADMIN}'`);
```

#### Write string literals in single quotes.

> Why? Single quotes are standard SQL. With MySQL's `ANSI_QUOTES` mode on, double quotes name an identifier, so `"shipped"` becomes a column.

```sql
-- avoid
WHERE status = "shipped"

-- good
WHERE status = 'shipped'
```

#### Write `AS` before every alias.

> Why? Without `AS`, an alias looks like a missing comma, and a missing comma looks like an alias: `SELECT id name` returns `id` under the name `name`.

```sql
-- avoid
SELECT COUNT(*) total
FROM milestones_user_history milestone

-- good
SELECT COUNT(*) AS total
FROM milestones_user_history AS milestone
```

#### Avoid reserved words as names. When one is already in use, quote it with backticks.

> Why? An unquoted reserved word is a syntax error, and a quote is easy to forget.

In a JavaScript template literal, escape each backtick: `` \`key\` ``.

```sql
-- good
SELECT `key`, value
FROM settings
```

**[⬆ SQL](#sql)**

---

## SQL Formatting

#### Use an 80-character line width.

In JavaScript, count the indentation of the query string.

> Why? 80 is Prettier's default width, which the rest of the code follows. Prettier does not format SQL, so the width is kept by hand.

#### Capitalize keywords and built-in function names.

> Why? Capitals contrast with the lowercase and lowerCamelCase names of tables and columns.

```sql
-- avoid
select count(*) as total
from users

-- good
SELECT COUNT(*) AS total
FROM users
```

#### Write comments with `--` and a space.

> Why? `--` is standard SQL, while `#` works only in MySQL. MySQL also needs the space after `--`.

```sql
-- avoid
# active users only

-- good
-- active users only
```

#### End a statement with a semicolon in a `.sql` file. Leave the semicolon off a query string in JavaScript.

> Why? A `.sql` file can hold many statements, and the semicolon ends each one. A query string holds one statement, so a semicolon there adds nothing.

#### Prefer left-alignment at the same syntactic level.

> Why? Left-alignment is much easier to maintain than right-alignment, especially for SQL written in raw strings.

```sql
-- discouraged
SELECT *
  FROM channels
 WHERE id > 10

-- preferred
SELECT *
FROM channels
WHERE id > 10
```

#### Prefer to place clauses on their own line.

A clause's continuation, such as a join's `ON` condition, goes on indented lines below it.

> Why? The keywords stand out at the left edge, and line-wrapping stays simple.

```sql
-- discouraged
SELECT * FROM channels
JOIN channels_users ON channels.id = channels_users.channelID AND channels.siteID = channels_users.siteID
GROUP BY
  channels.id

-- preferred
SELECT *
FROM channels
JOIN channels_users
  ON channels.id = channels_users.channelID
  AND channels.siteID = channels_users.siteID
GROUP BY channels.id
```

#### Prefer to place solitary expressions on the same line as the clause and place multiple expressions on indented separate lines.

A function call can stay on one line if it fits within the line width. Otherwise, place its arguments on separate lines, as the [parentheses rule](#when-parentheses-span-lines-prefer-to-end-the-first-line-with-the-opening-parenthesis-indent-the-contents-and-put-the-closing-parenthesis-on-a-line-of-its-own) describes.

```sql
-- discouraged
SELECT id, userName, userLocation,
  GREATEST(
    minMoney,
    maxMoney
  ) AS greatest
FROM
  channels
WHERE id > 10 AND userName = 'Ada'

-- preferred
SELECT
  id,
  userName,
  userLocation,
  GREATEST(minMoney, maxMoney) AS greatest
FROM channels
WHERE
  id > 10
  AND userName = 'Ada'

-- discouraged
SELECT
  id
FROM
  users

-- preferred
SELECT id
FROM users
```

#### Put a space between a keyword and its opening parenthesis, but none between a function name or data type and its opening parenthesis.

> Why? Unless the `IGNORE_SPACE` mode is on, MySQL rejects a space after many built-in function names, so `COUNT (*)` is a syntax error. The space also tells a keyword from a call at a glance.

```sql
-- avoid
SELECT COUNT (*) AS total
FROM users
WHERE type IN('admin', 'owner')

-- good
SELECT COUNT(*) AS total
FROM users
WHERE type IN ('admin', 'owner')
```

#### When parentheses span lines, prefer to end the first line with the opening parenthesis, indent the contents, and put the closing parenthesis on a line of its own.

```sql
-- discouraged
SELECT
  GREATEST(aReallyLongName, anotherEvenLongerName, wowTheseNamesAreGettingRidiculous) AS greatest

-- discouraged
SELECT
  GREATEST(aReallyLongName,
    anotherEvenLongerName, wowTheseNamesAreGettingRidiculous) AS greatest

-- preferred
SELECT
  GREATEST(
    aReallyLongName,
    anotherEvenLongerName,
    wowTheseNamesAreGettingRidiculous
  ) AS greatest

-- preferred
WITH recent AS (
  SELECT userID
  FROM stars_user_history
  WHERE createdMS >= ?
)
SELECT COUNT(DISTINCT userID) AS total
FROM recent

-- preferred
CREATE TABLE prompts (
  id INT UNSIGNED NOT NULL AUTO_INCREMENT,
  slug VARCHAR(100) NOT NULL,
  createdMS BIGINT UNSIGNED NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uq_slug (slug)
)
```

#### Keep an operator inline unless an operand spans lines. Then place the operator on a line of its own, with its operands left-aligned above and below.

```sql
-- good - the operands of LIKE fit on one line
SELECT *
FROM users
WHERE userName LIKE '%j%'

-- good - the operands of UNION ALL span lines
SELECT id
FROM users

UNION ALL

SELECT id
FROM clients
```

Prefer a blank line above and below a set operator, and prefer to place a logical operator at the start of its line.

```sql
-- discouraged
WHERE
  id > 10 AND
  userName = 'Ada'

-- preferred
WHERE
  id > 10
  AND userName = 'Ada'
```

#### Keep a trailing keyword, such as `DESC`, on the line of the expression it modifies.

```sql
-- avoid
ORDER BY createdMS
  DESC

-- good
ORDER BY createdMS DESC
```

**[⬆ SQL](#sql)**

---

# Dictionary

- [Structure](#structure)
- [Good Sources](#good-sources)
- [Index](#index)

**[⬆ Table of Contents](#toc)**

---

## Structure

Term definitions are grouped by the first letter in the term, just like in a standard dictionary. Within a letter, terms sort word by word, ignoring a leading "The".

The first sentence of the definition is the _summary_. The summary has an implied subject that is the term being defined and concisely answers the question, "What does [insert term here] mean?" Also, the summary may be a sentence fragment. Any further sentences in the definition are complete sentences.

**[⬆ Dictionary](#dictionary)**

---

## Good Sources

- See [The Jargon File](http://www.catb.org/~esr/jargon/html/go01.html) for definitions of many terms in hacker culture.

**[⬆ Dictionary](#dictionary)**

---

## Index

[A](#a) [B](#b) [C](#c) [D](#d) [E](#e) [F](#f) [G](#g) [H](#h) [I](#i) [J](#j) [K](#k) [L](#l) [M](#m) [N](#n) [O](#o) [P](#p) [Q](#q) [R](#r) [S](#s) [T](#t) [U](#u) [V](#v) [W](#w) [X](#x) [Y](#y) [Z](#z)

---

## A <!-- omit in toc -->

#### A Duck

a software feature added merely to draw attention, be noticed by management, and ultimately be removed.

Ducks are used to satisfy management's need to exert influence and avoid changes to other parts of the software.

#### Abstract Class

a class that can only be extended or subclassed but not instantiated.

#### Abstract Data Type (ADT)

a data type that describes how to manipulate its data but does not describe the implementation.

A `List` is an ADT, and an `ArrayList` is a concrete implementation. Think of an ADT as an interface for the data type.

See [data structure](#data-structure).

#### Abstract Method

a method that is declared but contains no implementation.

#### Abstract Syntax Tree (AST), Syntax Tree

a tree representation of structured data.

The syntax is _abstract_ because it does not represent every detail appearing in the data. For example, if an AST represented JavaScript source code, semicolons would be dropped because they are unnecessary to understand the data.

See [concrete tree](#concrete-tree-parse-tree).

#### Abstraction

simplification by focusing on details of greater interest in a given context and ignoring everything else.

Put another way, the goal of abstraction is to reduce complexity by removing unnecessary information. An interface to a complex system is an abstraction.

Put more concretely, abstraction allows for a name to represent a complex operation and allows a developer to ignore how the operation is achieved and focus on what the operation does.

The higher the level of abstraction, the less detail in the representation. For example, when traveling from point A to point B, a high-level abstraction focuses on driving directions. In contrast, a low-level abstraction would include details on the car's engine temperatures while traveling from A to B.

As a verb, _abstract_ means to take away. An abstraction is the simpler set of ideas that are abstracted from a more complex set of ideas. It is useful to think of abstraction as a verb because it emphasizes how something less complex is taken from something that is more complex.

See [generalization, specialization](#generalization-specialization).

#### Acceptance Testing, Customer Testing, Functional Testing

testing to determine if the system complies with the requirements of the project and whether it can be delivered.

This is the last phase of software testing before making the system available for client use.

#### Access Control

a feature of classical OOP that determines how an object's properties can be accessed via keywords like `public`, `private`, `protected`, etc.

#### Accessor Method, Getter

simply reads data and does not change data.

See [mutator method](#mutator-method-setter).

#### Accumulator

a variable used to store intermediate results — for example, a variable in a loop that is added to in successive iterations.

```javascript
for (let i = 0; i < 10; i++) {} // i is the accumulator
```

#### Action Comment

a type of comment that signals the need for some action to be taken.

For example, "rewrite code below" is an action comment.

#### Acyclic

literally, not forming a cycle.

In programming terms, it acyclic generally means no looping.

#### Ada

a compiled and strongly typed language that extends Pascal and other languages.

Ada was first designed in 1980 by Frenchman Jean Ichbiah and is named after Ada Lovelace.

See [Ada Lovelace](#ada-lovelace).

#### Ada Lovelace

considered by many to be the world's first software programmer.

Born 1815 in London, Ada was the daughter of the famous poet Lord Byron.

#### Agile Software Development

very generally, an iterative approach to software delivery that builds software incrementally from the start of the project instead of trying to deliver it all at once near the end.

The "Agile Manifesto" introduced the term in 2001 after a conference of 17 developers. Scrum & Extreme Programming are two typical examples.

#### Algebra Laws: Associative, Commutative, Distributive, Identity

the laws that govern how an operation combines values.

- Associative.
  - Addition and multiplication only.
  - `(a + b) + c = a + (b + c)`
  - `(a × b) × c = a × (b × c)`
- Commutative.
  - Addition and multiplication only.
  - `a + b = b + a`
  - `a × b = b × a`
- Distributive.
  - Addition and subtraction in parentheses only.
  - `a × (b + c) = a × b + a × c`
- Identity.
  - `a = b`

#### Algorithm

a series of steps to solve a problem.

#### Aliasing

assigning multiple variables to the same value in memory.

#### Allocation, Heap Based Memory Allocation, Memory Allocation

process by which a computer allocates memory for a program.

#### Ambient Context

a pattern where data is implicitly passed down an execution chain without manually passing it.

Unlike global state, ambient state is scoped.

#### Ambient Declarations

when the declaration is implicitly assumed to exist.

They can be global or scoped to a file.

#### Anemic Objects, Anemic Domain Model

domain objects that have little or no behavior.

Anemic objects are pure data objects (or nearly pure). Some people consider them an antipattern because they go against the tenet of OOP that objects encapsulate data and behavior rather than just data.

#### Annotations

metadata in code that does not directly affect the code but can be used by a compiler.

For example, JSDoc comments in JavaScript code are annotations. Anecdotally, annotations are consumed by a different compiler than the code compiler.

#### Anonymous Function, Lambda Function

a function definition that is not bound to an identifier.

```javascript
(function () {})(); // function has no identifier
```

#### Apache Ant

a scripting tool for creating automated build processes for your project.

Ant is typically used to automate the build process, create documentation, etc. Ant is an abbreviation for _another neat tool_.

#### API Gateway

a program that functions as the entry point into a collection of backend services, often providing authentication, security, and request routing services.

#### Application Framework

a framework that contains libraries that provide functionality for many types of applications.

#### Application Programming Interface (API)

a set of rules that programs follow to communicate with one another.

APIs serve as an interface between different programs and allow them to interact.

#### Applicative Functor

a functor that supports an `ap` method; `ap` allows a functor that wraps a function to apply this function to the wrapped value of another functor of the same type.

Often, the `ap` method is used by a functor that wraps a function to get arguments for the function from other functors.

```javascript
// getJSON :: String -> Task

// each getJSON Task monad will deliver an argument to the curry(x, y) function
Task.of(curry((x, y) => {}))
  .ap(getJSON("./a.js"))
  .ap(getJSON("./b.js"));
```

#### Architectural Frameworks

a framework that provides guidance when implementing an architectural pattern within a software system.

#### Architectural Pattern

guidance for solving a repeatable problem in software architecture.

These patterns generally refer to a broad description rather than a concrete implementation. Architectural patterns have a large impact on the codebase. The Model-View-Controller (MVC) pattern is an example of an architectural pattern.

#### Architecture Astronauts

developers who spend their energy on architecture instead of writing code.

#### Architecture vs. Design

architecture is concerned with the design of software in the broadest sense. Think layers and high-level modules and how they interact with one another. Changes to architecture generally cause changes to the entire codebase.

Design is more localized and affects a smaller and more specific part of the application. Changes to design may not trigger application-wide changes.

#### Arguments

the values passed to an invoked function.

Do not confuse arguments with parameters, which are the variables listed as part of a function definition.

```javascript
function fn(x, y) {} // parameters x and y

fn(1, 2); // fn called with arguments 1 and 2
```

#### Arity

the number of arguments a function accepts.

A function's arity could be none, one (unary), two (binary), or more (polyadic).

See [variadic function](#variadic-function).

#### Array

a data structure that is a collection of elements that can be identified by an index.

#### asm.js

a strict subset of JavaScript that improves performance by limiting the language to constructs that are easier to optimize for performance.

asm.js is compiled to, not handwritten. Much of the performance gain is due to strict type consistency and no garbage collection.

#### Aspect-Oriented Programming (AOP)

aspect-oriented programming provides techniques to compose aspects.

#### Aspects

a modularized cross-cutting concern is called an _aspect_.

See [aspect-oriented programming](#aspect-oriented-programming-aop)

#### Assembly Language (ASM), Assembler Language, Symbolic Machine Code

a low-level computer language that is specific to a particular computer architecture.

#### Assertion, Assert Statement

a statement that tests if a condition that is expected to be true is actually true.

#### Association for Computing Machinery (ACM)

the world's largest scientific and educational computing society.

The organization is based in New York City.

#### Asymmetric Key Algorithm, Public-Key Cryptography

cryptography that uses two keys: a public and private key.

The public key can be freely available, while the private is secret, just like symmetric cryptography. TLS/SSL both use this algorithm.

#### Atomic Operation

an operation that appears to complete in a single step.

#### Atomicity, Consistency, Isolation, Durability (ACID), ACID Compliance

the general requirements for a database transaction system.

ACID compliance ensures the validity of a database in case of errors.

#### Atwood's Rule

coined by Jeff Atwood, the creator of Stack Overflow, "Any application that can be written in JavaScript, will eventually be written in JavaScript."

#### Auto-Boxing, Boxing, Boxed

the process by which languages, including JavaScript, will automatically convert a primitive type into an object type to access its methods.

An example in JavaScript is `"abc".length`. The string `"abc"` is automatically boxed to provide the `length` property on the wrapper object.

#### Automated Test Framework, Testing Harness

a collection of software and test data configured to test a program.

Test harnesses automate tests.

#### Automatic Semicolon Insertion (ASI)

the process by which JavaScript adds semicolons to the end of code lines when the semicolon is omitted.

As a general rule, newlines trigger ASI.

#### Availability

the percentage of time a computer system is operational.

**[⬆ back to index](#index)**

## B <!-- omit in toc -->

#### B-Tree

similar to a binary search tree, but nodes can have more than two children.

Databases and file systems typically use B-trees. The meaning of _B_ is unclear.

#### Back of the Envelope

making a quick, rough estimate.

Originates from the idea of making a quick calculation on the back of an envelope due to not having ideal circumstances and time to do so.

#### Backpressure, Backpressure Routing

a technique to help direct traffic in a message queue to limit the queue size and improve performance.

See [Message Queues](#message-queues-mailboxes).

#### Baklava Code

code with too many layers.

#### Barrel Files

a file that exports many modules in a directory.

#### base64

a binary to text encoding scheme.

Base64 converts binary data to a string that has 64 different ASCII characters. These encodings are websafe, but they add 33% to the size of binary data.

#### Bash

default Unix shell for many versions of Linux and OSX.

Bash is a command processor.

#### Basic Availability, Soft State, Eventual Consistency (BASE)

refers to database design where the database is usually available (basic availability), and different stores are not necessarily consistent (soft state) but will be eventually.

BASE principles allow databases to be scaled faster, cheaper, and across multiple servers.

#### Bean, Java Bean

without getting too specific, a simplified type of class in the Java language.

#### Behavior Driven Development (BDD)

testing that requires that tests are specified in terms of how the software should behave.

BDD is a more specific version of test-driven development.

#### Belt and Suspenders, Belt and Braces

a defensive coding strategy where you implement two or more independent safeguards to prevent the same failure.

#### Bezier Curves, Bézier Curves

commonly used in vector graphics, they model smooth curves.

A series of control points define bezier curves.

#### Bicrement

adding two to a variable.

#### Bidi Algorithm, Bidirectional Algorithm

rules used by browsers to render text in the given direction.

The bidi algorithm is used for left to right and right to left languages.

#### Big O Notation, Big-O, O(N), Complexity

approximates how long an algorithm will take relative to the input.

O(n) means that the run-time will grow in proportion to the size of the input. O(1) means that the algorithm is static or constant; in other words, the complexity stays the same no matter the inputs. O(n^2) means that the run-time will grow in proportion to the square of the size of the input. The growth rate is the _order_ of the algorithm.

#### Bike Shedding, Parkinson's Law of Triviality

spending a disproportionate amount of time on insignificant details.

#### Binary Data

data that can only take on two possible states: zero and one.

#### Binary Function

a function that takes two arguments.

#### Binary Operator

operates on two operands and manipulates them to return a result.

For example, `1 + 1` where `+` is the binary operator.

#### Binary Search Tree (BST), Ordered Binary Tree, Sorted Binary Tree

a node-based data structure in which each node has no more than two child nodes.

Each child must either be a leaf node or the root of another binary search tree. The left subtree contains only nodes with keys less than the parent node; the right subtree contains only nodes with keys greater than the parent node.

#### Bindings

a binding is a general term for the association of an identifier with a value in memory.

See [reference](#reference).

#### Bit

a unit of information that can take on only two possible states: 0 and 1.

The term bit is a portmanteau of binary digit.

#### Bitmap Graphics, Raster Graphics

images defined by a grid of specific pixels.

#### Bitwise AND

an operation that takes two binary numbers and compares each corresponding bit by multiplying them.

Thus, the resulting bit is `0` unless each input bit is `1`. Bitwise AND is useful to quickly determine if a number is even or odd by applying `& 1`. Example: `0101 & 0001 = 0001` is _odd_. The `&` operator in JavaScript.

#### Bitwise LEFT-SHIFT

an operation that takes a binary number and shifts the bits left n times.

This operation is equivalent to multiplying by 2^n. The `<<` operator in JavaScript.

#### Bitwise NOT

an operation that takes a binary number and changes its bits: Bits that are `0` become `1`, and those that are `1` become `0`.

Example: `NOT 1100 = 0011`. The `~` operator in JavaScript.

#### Bitwise OR

an operation that takes two binary numbers and compares each corresponding bit by setting the resulting bit to `0` only if both input bits are also `0`.

The `|` operator in JavaScript.

#### Bitwise RIGHT-SHIFT

an operation that takes a binary number and shifts the bits right n times.

This operation is equivalent to division by 2^n and rounding toward zero. The `>>` operator in JavaScript.

#### Bitwise XOR

an operation that takes two binary numbers and compares each corresponding bit by setting the resulting bit to `1` only if a single input bit is set to `1`.

Example: `0101 ^ 0011 = 0110`. The `^` operator in JavaScript.

#### Black Box Testing, Specification Based Testing

testing an application without analyzing the implementation, thus a black box.

Generally, considered superior to white box testing because the implementation can change, but the test will not need to.

#### Blackboard System

a problem-solving technique where a shared knowledge base, the _blackboard_, is updated with partial solutions.

Think of a detective case board where different detectives add evidence and conclusions to the board.

#### Block, Compound Statement

a collection of statements treated as a single statement for purposes of control flow.

#### Block Storage, Block-Level Storage

storage technique that divides data into blocks and stores each block with a unique identifier for retrieval.

Block storage is commonly used by cloud storage providers.

#### Bootstrapping

i have seen two definitions:

- Starting up a computer; or
- A single script that loads an application and its dependencies into memory.

#### Bottom Up Programming

(1) the individual base elements of the system are specified, (2) these elements are then linked forming subsystems, (3) these subsystems are then linked, and so on, until (4) a top-level system is built.

#### Bound Variables

a variable used within a function, which is either a parameter to the function or defined in the function's body.

See [free variables](#free-variables).

```javascript
function fn(x) {
  // x is the bound variable
  return x + y;
}
```

#### Boundary Testing

testing at the boundaries of the input domain because bugs often occur at boundaries.

#### Boy Scout Rule

leave code cleaner than when you found it.

#### Boyce–Codd Normal Forms

a normal form used in database normalization.

#### Breaking Encapsulation

roughly speaking, in an object-oriented context, encapsulation breaks when the internal state of an object is accessible outside the object itself.

#### Broken Window Theory

not attending to small issues creates a perception of abandonment and results in the development of more significant issues.

#### Browser Object Model (BOM)

a browser-specific interface provided to expose browser functionality separate from the DOM.

#### Bubble Sort

an algorithm for sorting arrays.

A bubble sort starts on the left of an array and switches elements that are next to each other if they are in the wrong order. This technique usually requires multiple passes to sort the array. It is an inefficient technique and rarely used in the wild. O(n^2)

#### Buffer, Data Buffer

memory used to store data temporarily while the data is transported.

#### Bus Factor, Truck Factor, Bus Problem, Bus Number, Truck Number

the number of developers that have to suddenly disappear (get hit by a truck/bus) before a project stalls due to a lack of competent people.

#### Business Process

a collection of related business rules that serve a particular purpose.

#### Business Rules

rules that apply to any aspect of a business that resolve to true or false.

In totality, they dictate what an organization can and cannot do.

#### Byte

eight bits.

Historically, byte referred to the amount of memory needed to store one character of text. The IBM 360 used an eight-bit byte for its text encoding, and due to the 360s overwhelming popularity, the Intel 8008 also used an eight-bit byte, even though it didn't support an eight-bit encoding scheme for text. Since then, 8 bits is a byte even though ASCII is 7 bits.

#### Byte Order Mark (BOM)

a Unicode character, U+FEFF, when appearing as a magic number at the start of a text file can signal several things: (1) the byte order, or endianness of the text stream, (2) that the text encoding is Unicode, or (3) the particular Unicode encoding system.

Some Microsoft text software, like Notepad, requires the BOM to use UTF-8 encoding.

#### Bytecode

a more efficient version of source code designed for faster execution by a virtual machine. Bytecode is not as low-level as object/machine code.

**[⬆ back to index](#index)**

## C <!-- omit in toc -->

#### C

a compiled and statically typed high-level language.

Dennis Ritchie developed C between 1969 and 1973 at Bell Labs.

#### C#, C Sharp

a compiled language developed by Microsoft that generally follows C/C++ syntax and is commonly known as a Java alternative.

It is less verbose than Java.

#### C++, C with Classes

a language that is similar to C with stronger OOP features.

It was developed at Bell Labs starting in 1979.

#### Cache Stampede, Dog-Piling, Dog Piling

the result of multiple server instances rebooting and each hitting the central database simultaneously to rebuilt their cache.

This can cause a severe slowdown in performance.

#### Call Stack, Execution Stack, Program Stack, Control Stack

an abstraction that represents a vertical stack of called functions.

Called functions are added to the stack, and when the function completes, it is popped off the stack; last in first out. In JavaScript, the call stack is often named the Execution Stack or Execution Context Stack.

#### Callback

a reference to a function passed as an argument to other functions.

```javascript
addEventListener("click", callback);
```

#### Callback Hell, Pyramid of Doom

name given to deeply nested callbacks.

Nested callbacks are hard to reason around. Pyramid of Doom derives from the fact that they can look like a pyramid on its side.

```javascript
function a(b) {
  b.forEach(function (c) {
    c.forEach(d);
  });
}
```

#### camelCase, LowerCamelCase, Dromedary Case

a naming convention where each letter in a compound word is capitalized except for the first letter.

The name is derived from the humps on a camel's back.

See [UpperCamelCase](#camelcase-uppercamelcase-pascal-case).

```javascript
let smallVar;
let camelCaseVar;
```

#### CamelCase, UpperCamelCase, Pascal Case

a naming convention where each letter in a compound word is capitalized.

The name is derived from the humps on a camel's back.

See [LowerCamelCase](#camelcase-lowercamelcase-dromedary-case).

```javascript
let BigVar;
let CamelCaseVar;
```

#### CAP Theorem

the idea that a distributed system can only possess two of three of these characteristics: consistency, availability, and partition tolerance.

#### Casting

code that explicitly tells the compiler that a value is of a certain type.

#### Category Theory

branch of mathematics that is used extensively in the functional programming (FP) paradigm.

The terms category, functor, monoid, monad, and many others that appear in FP originally come from category theory.

#### Charity Code Jam

events where developers produce an app for charity in a quick time frame.

#### Checked Exceptions

in Java, exceptions that must be explicitly handled by being caught or thrown.

#### Child Process

a process that is created by another process.

See [Thread](#thread) and [Process](#process).

#### Cipher

an algorithm for performing encryption or decryption.

#### Ciphertext

an encrypted form of data.

#### Circuit Breaker Design Pattern

a pattern where a program detects failures and prevents the application from trying to perform doomed operations.

Generally, the circuit breaker pattern detects when an external service is down, like a database. In such a scenario, the circuit breaker prevents the application from calling the code to connect to the external service over and over.

#### clang-format

an auto-code formatter developed by Google.

#### Class

a template for creating objects that provide initial values for member properties (data) and member methods (functions).

Class is a widely implemented design pattern.

#### Class Attributes

properties that are shared by all instances of a class, including the class itself.

#### Classical Inheritance, Class Inheritance, White-Box Reuse

a technique characterized by using classes as templates to define objects and creating subclasses to extend functionality.

_White_ in _white-box_ because the parent implementation is visible to the subclass.

#### Clean Room Design, Clean-Room Design, Chinese Wall Technique

copying a design by reverse engineering and then recreating a new design with the knowledge gained from the reverse engineering, but without infringing any original design's copyrights.

#### Client Code

source code that is intended to consume the API of other code, classes, objects, etc.

Client code is a _client_ of the API.

#### Cloning

the process of making a replica of an object instead of a reference.

#### Close To The Metal

programming in an environment that allows direct interaction with the hardware.

#### Closure, Bound Method, Bound Function

a function that can access its outer variables.

Unlike many languages, which do not allow closures or require special techniques, in JavaScript nearly all functions are closures because functions in JavaScript retain an internal reference to the lexical environment that created it.

Sometimes people require that a closure be observable. In the code below, `bar()` does not reference bindings in its outer lexical environment and thus isn't an observable closure.

```javascript
function foo() {
  let x = 1;

  function bar() {}
  bar();
}
foo();
```

In the code below, `bar()` does reference outer free variables, and therefore we have observed a function that is a closure.

```javascript
function foo() {
  let x = 1;

  function bar() {
    console.log(x);
  }

  return bar;
}

let boo = foo();
boo();
```

#### Cluster Geeking

spending a lot of time in the computer cluster/lab.

#### COBOL, Common Business-Oriented Language

a compiled language designed in 1959 that added OOP features in 2002.

COBOL was partly based on previous design work by Grace Hopper.

#### Code Freeze

when no more work will be done to the code before release.

#### Code Smell

a surface indication in code that usually corresponds to a deeper problem.

#### Codewalker

a program that traverses the source code of other programs.

#### Cognitive Load

refers to the used amount of working memory resources; working memory resources refers to the part of our brain that is managing information in the present moment.

Working memory can only hold around three to four bits of information at one time, and data in working memory lasts only around ten seconds.

#### Cohesion

a measure of how strongly-related the code inside a module is.

Typically, cohesion is inversely proportional to _coupling_.

#### Color Channel

stores the color information for one of the primary color components of a particular color model.

For example, the RGB color model has three separate color channels: one for red, one for green, and one for blue.

#### Command and Query Responsibility Segregation (CQRS)

a pattern that uses commands as instructions to perform a task and queries to perform read-only operations that do not affect state or cause side effects.

#### Common Law Feature

a bug that has existed long enough that it has become part of the expected functionality.

#### Communicating Sequential Processes (CSP)

a formal language for writing code in concurrent systems.

#### Compiled Language

languages that use a compiler to implement a program.

Typically compiled languages run faster than interpreted languages.

#### Compiler

a program that takes source code and converts it to a lower-level language, typically object/machine code, which is then processed directly by the CPU.

#### Complex Primitives, Primitive Wrapper Objects

an object type that wraps primitives to provide useful methods.

Complex primitives can be auto-boxed or manually created. For example, `String(), Number()` are functions that can create a complex primitive type.

#### Complexity Boosters

development decisions that substantially increase the complexity of your software.

For example, using explicit multithreading, extreme performance, or distributed layers.

#### Composition

typically the term is referring to either (1) functional composition or (2) object composition.

#### Computer-Aided Software Engineering (CASE)

software tools that automate the development of software.

#### Computer Cluster, Clustering

a set of computers working together such that they can be viewed as a single system by an end-user.

#### Computer Vision

the study and pursuit of how computers can understand digital images and videos.

#### Concatenate

adding elements together, typically strings, front-to-back.

Pronounced (CON-CAT-IN-NATE). For example, `"Jake" + " " + "Knerr"` concatenated is `Jake Knerr`.

#### Concrete Class

a class that can be instantiated.

In other words, a class that is not abstract or sealed.

#### Concrete Tree, Parse Tree

a rooted tree representation of structured data.

Unlike an abstract syntax tree, a concrete tree does represent every detail appearing in the data.

#### Concurrency

working on more than one task at a time, and the tasks do not run at precisely the same instant.

For example, multitasking on a single-core machine.

See [parallelism](#parallelism).

#### Concurrency Pattern

a design pattern designed to deal with multithreading issues.

#### Consistency Patterns, Strong Consistency, Weak Consistency, Eventual Consistency

patterns that help ensure that data is consistent across distributed systems (nodes).

Strong consistency ensures all nodes see the same data at the same time. Weak consistency allows for a lag between nodes seeing the same data. Eventual consistency allows for a lag between nodes seeing the same data, but eventually, all nodes will see the same data.

#### Consistent Hashing

a distributed hashing scheme that is independent of the number of servers in the system, which makes it easier for a backend system to scale.

See [Virtual Nodes](#virtual-nodes-vnode).

#### Constructor

functions that create objects when invoked.

#### Constructor Overloading

defining several constructors with different signatures, so that `new` invokes the one whose parameters match the arguments' types.

Java and other languages support it. JavaScript does not.

#### Container Class

a C++ concept, they are similar to collections.

#### Containerization, Containers

a type of software that includes the code, dependencies, and operating system necessary to run an application and allows for portability between different computing environments.

Containers are similar to traditional virtual machines. The difference is that containers virtualize at the operating system level rather than down to the hardware layer.

#### Containment

a type of object composition that stores several instances of the composited data type.

An array is a containment.

#### Content Delivery Network (CDN)

a system of geographically distributed servers designed to quickly satisfy internet requests.

CDNs use both origin and edge servers.

See [Origin Server](#origin-server) and [Edge Server](#edge-server).

#### Content Negotiation

as defined by the HTTP protocol: when the browser requests data in a specific format and the server decides what to deliver — for example, a server deciding to return JSON or XML.

#### Context, Function Context

in JavaScript, context is determined by how a function is called, which will determine to what`this` refers.

Not to be confused with execution context.

In more specific terms, the execution context that is created when a function is invoked will create a lexical environment with a reference to the `this` binding. Often, the value of `this` is named the function context or merely context for a function call, even if this is confusing with regards to the term execution context.

#### Context Variables

a variable that is used to point to a current item in a collection, and is reassigned when you move to a new item in the collection.

```javascript
let currentItem;
for (let i = 0; i < 100; i++) {
  // currentItem is the context variable
  currentItem = array[i];
}
```

#### Continuation Line, Continued Line

a line of code that requires more than one line and continues on the next line.

#### Continuation Passing Style (CPS)

a style of programming in which functions take an explicit _continuation_ argument.

When the function finishes, it calls the continuation function and passes any calculated values. CPS is associated with functional programming and recursion.

```javascript
function calc(x, y, callback) {
  callback(x + y);
}
```

#### Continuous Integration (CI)

the practice of merging developers' code into a shared repository regularly.

#### Control Flow

the execution order of the statements of an imperative program.

#### Control Flow Graph

a graph representation of all possible control flow paths through a program during its execution.

#### Cookie, Magic Cookie, Opaque Object

a packet of data passed between communicating programs.

Typically, it is data that is not meaningful to the recipient. The name derives from _fortune cookies_ because of the hidden information inside.

#### Corner Case

a problem that occurs outside of normal operation.

#### Coupling

the degree of interdependence between software modules.

In other words, coupling measures how closely connected two modules are.

Typically, coupling is inversely proportional to _cohesion_.

#### Covering Indexes

an index in a database that contains all the columns needed to return the requested data.

Therefore, the database only needs to access the index alone, which is typically faster

#### Cowboy Coding

a derogatory term for development without a defined or structured team.

In other words, cowboy coding is undisciplined development.

#### Craft

a mix of artistic and technical work.

An excellent example of a craft is creating software.

#### Create, Get, Put, Delete (CRUD)

an acronym to remember the typical ways to interact with data collections.

CRUD is commonly used in database operations.

#### Critical Path

the sequence of critical tasks in a project.

The critical path determines the minimum time that is required to complete a project.

#### Critical Path Method (CPM)

a technique used in project management to plan and manage project scheduling.

See [critical task](#critical-task) and [critical path](#critical-path).

#### Critical Task

a task that must be completed for a project to be completed.

Delaying critical tasks will affect the project's finish date.

#### Cross-Cutting Concerns

behavior that affects disparate parts of a program and could be scattered or tangled throughout the program.

Cross-cutting concerns do not serve the primary role of the modules in which they exist, and they do not fit cleanly into object-oriented programming. Logging is a classic example.

See [aspects](#aspects)

#### Cross-Origin Resource Sharing (CORS)

in the context of web browsers, CORS is a security mechanism that allows a web page from one domain to access a resource from a different domain (cross-origin). CORS is a W3C standard.

Simple CORS requests are GET or POST requests that only allow modification of a handful of specific headers, notably the only allowed `content-types` values are `plain`, `application/x-www-form-urlencoded`, or `multipart/form-data`. Simple CORS requests do not require a preflight request. All other CORS requests require a preflight request that asks the server if it will accept the request. If the server responds with the correct headers, the client will make the request. If the server does not respond with the correct headers, the client will not make the request. Non-simple CORS requests require two requests to the server, a preflight request and the actual request.

Requests made to different subdomains of the same domain are considered cross-origin and require CORS.

Note, `slack.com` makes all API requests to `api.slack.com` using `content-type: multipart/form-data` to keep the CORS requests simple. Responses can be of any content type.

See [Preflight Request](#cross-origin-resource-sharing-cors-preflight-request), [Same Site](#same-site-same-site-cross-site-cross-site), and [Same Origin](#same-origin-same-origin-cross-origin-cross-origin).

#### Cross-Origin Resource Sharing (CORS) Preflight Request

a CORS request that checks to see if the CORS protocol is understood.

See [CORS](#cross-origin-resource-sharing-cors).

#### Cryptographically Secure Pseudo-Random Number Generator (CSPRNG)

a pseudo-random number generator that is suitable for use in cryptography.

#### CSS Combinators

the symbols that can go between simple selectors in a rule: ` `, `>`, and `+`.

All the combinators match parent-child relationships.

```css
/* white space is the combinator */
div img {
}

/* > is the combinator */
div > img {
}

/* + is the combinator */
div + img {
}
```

#### CSS Selector

a sequence of one or more simple selectors separated by combinators.

#### CSS Simple Selector

a type or universal selector followed by optional attribute selectors, ID selectors, or pseudo-classes.

#### CSS Subjects of the Selector

the elements in the HTML document that match a selector.

#### Currying

transforming a function with an arity of >= two to a series of functions that each have an arity of one.

Currying is very useful in JavaScript because functions can only return a single value, so curried functions can be composed.

```javascript
function foo(a, b, c) {
  return a + b + c;
}

// curried foo
function bar(a) {
  return (b) => {
    return (c) => {
      return a + b + c;
    };
  };
}

// these provide the same value
console.log(foo(1, 2, 3) === bar(1)(2)(3));
```

#### Cyclomatic Complexity

a metric used to measure the complexity of a program.

Cyclomatic complexity is calculated by counting the number of paths through the source code using control flow graphs. For instance, if the source code contained no branching points (`if` or `for` statements), the complexity would be one since there is only a single path. However, if the code had a single branching point (one `if` statement) then the complexity would be two.

**[⬆ back to index](#index)**

## D <!-- omit in toc -->

#### Daemon

in UNIX, a program that runs in the background.

Pronounced (DEE-MIN).

#### Data Intensive Real Time Applications (DIRT)

applications that focus on real-time communications.

#### Data Last Style, Data-Last

a traditional convention in functional languages that states that the data to be processed is the last parameter for a function.

The reason for the style is to make function composition easier because currying/partial application is applied to the parameters starting on the left of the function signature.

#### Data Structure

the implementation of an abstract data type.

#### Data Transfer Object (DTO)

an object that carries data between processes and has no behavior.

#### Database Federation, Functional Partitioning, Virtual Database, Federated Database

a system where multiple databases are combined and presented transparently as a single database to the end user.

#### Database Management System (DBMS)

a general-purpose DBMS enables the definition, creation, querying, update, and administration of databases.

#### Database Normalization

a technique to eliminate redundancy and dependencies for relational databases.

In a normalized database, all rows are unique, and no entries are null.

#### Database Schema

a description of the structure of a database.

#### Database View, View On SQL

the result set of a stored query on the data.

#### Deadly Embrace, Deadlock

when two concurrent processes are waiting for each other to do something before they do anything, causing them both to freeze.

#### Debouncing

ensures that a function is not called again until a specified interval passes.

For example, "execute this function only if 100 milliseconds have passed without it being called." Debouncing is useful to slow down processing to prevent application lockup.

See [throttling](#throttling).

#### Declarative Programming

a non-imperative style that does not explicitly list commands.

Declarative programming relies on expressions rather than statements. Functional programming is characterized by using this style.

#### Declarative vs. Imperative

declarative is to declare what one wants (HTML/CSS), and imperative is to state commands as to how to do it (JavaScript).

#### Decorator Function, Decorators

derived from the decorator pattern: A function that calls another function, and _decorates_ it by adding additional functionality.

Often, decorators add generalized functionality to other more specific functions. In some languages, they have a specialized syntax.

Decorators are not supported in JavaScript, but they have been proposed.

```javascript
function readonly(target, name, descriptor) {
  descriptor.writable = false;

  return descriptor;
}

class Car {
  @readonly // syntax for decorator proposal
  name() {
    return "corvette";
  }
}
```

#### Deep Copy

copy an object and all embedded objects.

#### Deep Equality

when all the properties of two objects are equal.

#### Deep Linking, Deep Link

hyperlinks that point to a resource that is not the home page.

#### Delegation

when a sender object method is called, and it actually calls another object's (receiver) method. In the receiver's called method, `this` refers to the sender object.

JavaScript's _call()_ and _apply()_ are explicit delegation mechanisms.

Delegation is commonly confused with forwarding. The difference between delegation and forwarding is that for forwarding, _this_ refers to the receiver, unlike delegation, where `this` refers to the sender.

A great example on Stack Overflow is to think of receiving an email asking you to donate money to a charity. If you forward the email to a friend who gives money, this is forwarding. If you delegate responding to your accountant, who donates your money, this is delegation.

```javascript
// sender object
let objA = {
  val: "a",
  runA() {
    return objB.runB.call(objA); // delegates the call to the receiver
  },
};

// receiver object
let objB = {
  val: "b",
  runB() {
    // this refers to the sender (objA); this is delegation not forwarding
    return this.val;
  },
};

console.log(objA.runA()); // outputs "a"
```

#### Delimiter, Delimited

a character used to signify a boundary between separate terms in plain text.

For example, the comma is the delimiter in this string "john,muhammad,sally,fernando,juan,xiao,bill".

#### Denormalization

process of adding redundant data to tables to reduce the need for costly JOIN operations and increase read performance.

However, the redundant data will decrease write performance.

#### Dense Array

an array without holes.

#### Dense Index

regarding databases when an index record is created for each search-key value.

This type of index is fast but consumes a lot of storage.

See [Sparse Index](#sparse-index).

#### Dependency

when an object (A) _depends_ on another object (B), and both objects exist independently.

#### Dependency Diagram, Dependency Graph

a diagram where arrows signify module interdependencies.

#### Dependency Injection (DI)

a form of IoC; this is a design pattern where an object's dependencies are not created internally from within an object but are created from outside the object and passed to it.

DI _inverts_ the typical way of creating object dependencies.

Robert Martin and Martin Fowler popularized the term.

```javascript
// classic way of making Goodyear a hard-wired dependency of Car
class Car {
  constructor() {
    this.wheel = new Goodyear();
  }
}

// DI - the wheel dependency is passed when Car is instantiated; Car is not explicitly creating a dependency on Goodyear
class Car {
  constructor(wheel) {
    this.wheel = wheel;
  }
}

let car = new Car(new Goodyear());
```

#### Dependency Inversion Principle

the SOLID principle that high-level and low-level modules both depend on abstractions:

- High-level modules should not depend on low-level modules. Both should depend on abstractions, such as interfaces.
- Abstractions should not depend on details. Details, such as concrete implementations, should depend on abstractions.

Instead of high-level modules creating hard dependencies to low-level modules, both should depend on abstractions that generalize the modules' interactions rather than involving implementation details. This technique works to decouple modules.

This principle _inverts_ the common scenario, which is high-level modules coupling themselves to low-level modules via hardwired dependencies.

See [SOLID](#solid-solid).

#### Dependency Magnet

a class or module that many other classes or modules must use.

Dependency magnets are similar to a god class and are discouraged.

#### Derived Class, Subclass

another name for a child class.

#### Descender

in typography, the part of a lowercase letter that falls below the baseline.

In English: _g_, _j_, _p_, _q_, and _y_ have descenders.

#### Deserialize, Unmarshalling

extracting a data structure or object from serialized data.

#### Design By Contract

when designers define formal, precise, and verifiable interface specifications for software components with preconditions, postconditions, and invariants for function calls.

#### Design vs. Style

style is more concerned with aesthetic issues, while design is more concerned with functionality.

Both terms overlap each other, but their primary focus is different.

See [architecture vs. design](#architecture-vs-design).

#### Determinism, Deterministic

a system in which the same input always produces the same output.

In other words, determinism is predictable behavior.

#### Deterministic Finite Automaton (DFA)

a finite state machine where the state to which the machine moves is deterministic.

See [Non-Deterministic Finite Automaton (NFA)](#non-deterministic-finite-automaton-nfa).

#### DevOps, Dev Ops

a set of practices that emphasizes collaboration between software developers and other IT workers while automating the process of frequent software deployment.

DevOps grew out of the Agile movement and is similar to continuous delivery. A typical example is collaboration between development, quality testers, and operations workers to deliver software releases. DevOps aims to bring together siloed teams.

#### Diamond Problem

for multiple inheritance languages, this refers to the ambiguity when two classes (B & C) inherit from the same class (A), and another class (D) inherits from the original two classes (B & C).

In the above example, D may not know which overridden version of a method to use.

#### Dictionary, Dictionaries

a data structure that uses key-value pairs.

A JavaScript object literal is a dictionary.

#### Digest, Hash, Hash Value, Message Digest

the output of a cryptographic hash function.

`hash(message) => digest`

#### Dijstra's Rules on Structured Programming

programs should use only one-in, one-out control constructs.

In other words, a block of code can only have one start point and one endpoint.

#### Diktat

an order or decree imposed by someone in power without popular consent.

Pronounced: dik-tat

#### Direct Recursion

when a recursive function calls itself.

#### Directive, Pragma

a language construct that specifies how a compiler should process its input.

Directives are not part of the grammar of a programming language and may vary from compiler to compiler — for example, third-party tags in code that the compiler uses to customize the compilation.

Directives are used to refer to the code compiler, unlike annotations.

#### Dispatch, Dispatching, Dispatch Resolution

generally speaking, dispatch refers to the process by which the engine consumes a function invocation in code, resolves what function should be called, handles any other tasks like setting up default arguments, and then executes the call.

The decision of what function to call may be made lexically (static dispatch) or dynamically (dynamic dispatch).

Also known as dispatch resolution.

#### Distributed Monolith

an anti-pattern where a microservices architecture becomes so tightly coupled that it more closely resembles a monolithic application.

See [Monolith Application](#monolith-application) and [Microservices](#microservices).

#### Divide and Conquer

a type of algorithm that takes a larger problem and breaks it into similar sub-problem, solves the sub-problems recursively, and then combines the results.

A typical example of divide and conquer is sorting an array by dividing it in half and sorting each half and then combining the result.

#### DNS Lookup

the process of retrieving the IP address associated with a given domain name.

See [Reverse DNS Lookup](#reverse-dns-lookup-reverse-dns-resolution-rdns).

#### DNS Zones

part of the domain namespace delegated to entities responsible for maintenance and providing additional control of DNS components like authoritative name servers.

#### Do Not Repeat Yourself (DRY)

do not repeat code in your application that serves the same purpose.

DRY is a principle of software development that aims to reduce code repetition.

#### Doctype Decoration

when web developers add a doctype declaration to a web page but then do not write valid and semantic markup.

#### Document Object Model (DOM)

the DOM is the data representation of a web document and also provides an interface to interact with the document.

#### Dog and Pony Shows

demonstrating software to customers or clients.

#### Dogfooding, Eating Your Own Dog Food

when a company uses its products internally.

The origin is from an 1970s ad for Alpo dog food where an executive said he fed Alpo to his dogs.

#### Domain-Driven Design, Domain Driven Design (DDD)

a software development approach where the structure and language of the code matches the business domain.

In other words, the names and structure of the code match the language of the purpose of the application. e.g., for a driving simulator, a class could be `DriveAtNight` etc.

#### Domain Logic, Business Logic

a general term referring to program code for business rules.

Domain logic is specific to the _domain_ of the application.

#### Domain Name Structure, Generic Top-Level Domain (gTLD), Country Code Top-Level Domain (ccTLD), Effective TLDs (eTLDs), Second-Level Domain (SLD), Third-Level Domain, Subdomain, eTLD+1

a domain name is a human-readable name that is used to identify a website. Domain names are organized in a hierarchy, with the right-most label representing the top-level domain (TLD). The TLD is followed by the second-level domain (SLD) and then any further domain names. For example, `www.example.com` has a gTLD of `com`, an SLD of `example`, and a third-level domain of `www`. `www.example.co.uk` has a ccTLD of `uk`, an SLD of `co`, a third-level domain of `example`, and a fourth-level domain of `www`.

Effective TLDs are used to identify the actual top-level domain in a given domain name, taking into account country code top-level domains (ccTLDs) and generic top-level domains (gTLDs). For example, `www.example.co.uk` has an eTLD of `co.uk` and `youtube.com` has an eTLD of `com`. eTLDs are useful to get the actual "site" address.

The actual "site" name is the label that follows the eTLD. Often, the eTLD plus the next label is known as the eTLD+1. The `eTLD+1` is the registerable domain name. Any further labels are subdomains.

eTLD+1 examples: `nytimes.com`, `telegraph.co.uk`. These are what are registered by the owner of the domain.

See [Same-Site](#same-site-same-site-cross-site-cross-site) and [Same-Origin](#same-origin-same-origin-cross-origin-cross-origin).

#### Domain Name System (DNS)

a hierarchical and decentralized naming system used to map domain names to other information, chiefly IP addresses.

#### Domain Objects, Business Objects

an object used as a container for domain data and behavior.

Domain objects make up the domain model.

#### Domain Sharding

splitting up a website's assets across multiple domains to circumvent the limit of how many connections can be opened per domain, thus improving page load times.

The downside is that it increases the number of DNS lookups, which lowers load performance.

#### Domain Specific Language (DSL)

a computer language specialized in a particular application domain.

HTML and CSS are DSLs.

#### Dot Syntax, Dot Operator

accessing properties and methods of objects via dots.

For example, `object.x`

#### Downcasting, Type Refinement

casting a derived class's type to its base class.

#### Downstream

moving code away from the original developers of software.

#### Duck Typing

a style of dynamic typing in which an object's exposed methods and properties determine its type rather than the object itself.

In other words, object type is not determined by class, inheritance, or interfaces, but rather if the object has specific methods and properties.

_If it `quacks()` like a duck, and `walks()` like a duck, then it is a duck._

```javascript
class Rhino {
  quack() {}
  walks() {}
}

let rhino = new Rhino();

// is a Rhino a duck? YES.
if (rhino.quack && rhino.walks) console.log("it's a duck!");
```

#### Dunder, Magic Methods

names that use two prefixes and two suffix underscores.

For example, `__proto__`.

#### Dynamic Allocation, Dynamically Allocated

processes where memory is allocated on the fly.

Dynamic allocation is important for languages with manual memory management like C.

#### Dynamic Binding, Late Binding

when called object methods are looked up by name at runtime, so they do not need to be known at compile time.

#### Dynamic Programming, Dynamic Optimization

solving problems by breaking them into smaller steps, storing the solutions using memoization, and using the stored solutions later to prevent recalculation.

Dynamic programming is used most often for recursive problems.

#### Dynamic Typing, Dynamic Classes

checking type at runtime as opposed to compile time.

**[⬆ back to index](#index)**

## E <!-- omit in toc -->

#### Eager Evaluations, Strict Evaluations, Greedy Evaluations

expressions that are evaluated immediately.

See [thunk](#thunk) and [lazy evaluations](#lazy-evaluations).

#### ECMAScript

a trademarked scripting language specification that JavaScript tracks.

ECMAScript was initially based on JavaScript. Other implementations of ECMAScript are ActionScript and JScript.

ActionScript (_wipes tear_), good times man, good times...

#### Edge Computing

an architectural approach that brings computation and storage closer to requests to reduce latency.

Imagine the source of truth server replicating itself to many edge servers across the world. Next, user requests can be routed to the closest edge server to reduce latency.

#### Edge Server

a server on a CDN that stores cached copies of content and delivers them to users based on geographic proximity.

See [Origin Server](#origin-server).

#### Egyptian Brackets, K & R Style

a brace style where the opening brace goes on the end of the line.

Egyptian brackets are named after the hand positions from the famous Bangles song "Walk Like an Egyptian."

```javascript
if (true) {
  // ...
}
```

#### Eiffel

a compiled, object-oriented language created to increase the reliability of commercial software development.

Eiffel was designed in 1985 by Betrand Meyer.

#### Elm

a purely functional language that compiles to JavaScript for web use.

Elm was designed in 2012 by Evan Czaplicki.

#### Encapsulation

collecting data and functions together and restricting access except via an interface.

Encapsulation is when one puts your data and functions _in a capsule_.

#### Encode

converting information into a particular form.

For example, locations can be encoded into GPS coordinates.

#### End-Of-Line Comment, Slash Comments

comments that can be inserted anywhere on a line and start with double slashes //.

#### Endianness

the sequential order used to interpret bytes as words in computer memory.

The big-endian format is when the most significant byte is stored first, and the following bytes are stored in order of decreasing significance. The little-endian format flips the order.

#### Enshittification, Platform Decay

when online platforms start out great and useful, then gradually get worse as companies squeeze more money out of users and businesses.

#### Enterprise Service Bus (ESB)

a service architecture where a centralized program manages the high-level communications between applications.

ESB implies a more complex distributed system.

#### Enum Types, Enumerated Types

a data type that is a set of named constants.

```javascript
// pseudo enum; not an actual enum but has the spirit of an enum
const COLORS = {
  RED: 1,
  BLUE: 2,
  GREEN: 3,
};

let color = COLORS.RED;
if (color == COLORS.RED) {
}
```

#### Enumeration

a set of constant values.

#### Equational Reasoning

reasoning that involves equations.

Equational reasoning is typically is used in functional programming contexts to refer to how code can be replaced by other code in any context and not change the result of an expression.

#### Event-Driven Architecture (EDA)

a pattern that prioritizes events for service communication.

EDA is a way to more loosely couple services.

See [Publish-Subscribe](#publish-subscribe-pattern-pubsub).

#### Event Loop, Message Loop

an abstraction that puts functions from the message queue onto the call stack.

The event loop continuously checks if the call stack is empty, and if the call stack is empty, the event loop passes in queued functions from the message queue for execution.

Event Table -> Message Queue -> Event Loop -> Call Stack

#### Event Loop Utilization (ELU)

a metric that measures how much time a code runtime spends actively processing.

#### Event Sourcing

a pattern that stores state as a series of atomic events.

Recreating state is accomplished by replaying the events in sequence.

#### Event Table

an abstraction that sends functions to the message queue after certain events fire.

Event Table -> Message Queue -> Event Loop -> Call Stack

#### Evergreen Browser

browsers that automatically update themselves silently without prompting the user.

An example is the Chrome browser.

#### Ex Nihilo Object

an object created using literal object notation.

Ex Nihilo is Latin for _object from nothing_.

#### Exception Handler, Handling An Exception

when an exception is thrown, the runtime engine looks for code to handle the error.

Typically, the use of `try {} catch {} finally{}` blocks are used to handle exceptions.

#### Exceptions

`Error` objects that carry message data.

Exceptions is shorthand for "exceptional event."

#### Execution Context in JavaScript

an abstraction used to describe the environment that functions are invoked in JavaScript.

An execution context is created when a function is called, and it consists of (roughly) the function being called and the lexical environment the function is being executed within.

Execution contexts are placed on the execution stack.

#### Expando Properties

properties added to DOM nodes that are not a part of the node's specification.

```javascript
window.xyz = 1; // xyz is an expando property
```

#### Expression

code that produces a value and can be used anywhere a value is expected.

#### Extreme Programming

a type of agile software development that advocates frequent releases, code review, unit testing, pair programming, a flat management structure, and more.

**[⬆ back to index](#index)**

## F <!-- omit in toc -->

#### Factory Function

in JavaScript, when invoking a function returns an object.

#### Falsy Objects

an artifact of JS is that some objects are falsy, like document.all.

Falsy objects are retained for legacy support.

#### Fan-In, High Fan-In, Low Fan-In

refers to the number of classes that consume a particular class.

When a large number of classes use a given class, that class has high fan-in. High fan-in is typically desirable for low-level utility classes that are designed to be reusable.

#### Fan-Out, High Fan-Out, Low Fan-Out

refers to how many classes a given class uses.

When a class uses many other classes, that class has high fan-out. High fan-in is typically desirable for high-level classes that should reuse lower-level classes.

#### Fat Client

a computer designed to not depend on another computer for its functions.

#### Fear Driven Development

when management uses fear to motivate.

#### Fear, Uncertainty, and Doubt (FUD)

a disinformation strategy to influence perception by disseminating negative, dubious, and false information to create uncertainty and apprehension.

#### Feature Envy

a code smell where one object uses (envies) the members of another object more than its own.

#### First Class Objects, First Class Functions, First-Class

an object that can be passed as a parameter, returned by a function, or assigned to a variable.

First class objects are typically referenced with regard to functions.

#### First Order Functions

functions that are not higher-order functions.

#### Fizz Buzz, FizzBuzz

a common interviewing question used to gauge coding habits instead of difficulty since the algorithm is simple.

Fizz Buzz is a counting game for children. Counting from 1, numbers divisible by 3 become Fizz, numbers divisible by 5 become Buzz, and numbers divisible by 3 and 5 become Fizz Buzz. For example, a game would progress as follows:

1, 2, Fizz, 4, Buzz, Fizz, 7, 8, Fizz, Buzz, 11, Fizz, 13, 14, Fizz Buzz

#### Flyweight

an object that minimizes memory use by sharing as much data as possible with other similar objects.

#### Footgun

a feature that has a high likelihood of causing the developer or user to shoot themselves in the foot.

#### Forking

with regards to Git, duplicating a repository, and creating a new independent repository.

Forking implies a hard break with the original.

#### Formal Inspections, Fagan Inspection

peer review of work looking for defects using a well-defined process.

#### Formal Technical Reviews

a review that is governed by written rules.

Studies show that formal technical reviews are more effective than informal reviews.

#### Fortran

a compiled, general-purpose, non-OOP language that is especially suited to numeric computation and scientific computing.

Fortran is the oldest high-level programming language in use today. It was designed in the 1950s by IBM. The name is derived from _formula translation_.

#### Forward Compatibility, Forward Compatible

when a new feature would not break an older version of the program.

For example, JavaScript is not forwards compatible because if you use a feature from ES2019 in a browser from 2005, it breaks the old browser. CSS, on the other hand, is forwards compatible because if you included a new CSS directive in a browser from 2005, it would not break the page but would instead be skipped. The ancient browser is forwards compatible with regard to CSS.

#### Forward Proxy

a server used to grab data from the internet and forward it to the client.

See [reverse proxy](#reverse-proxy).

#### Forwarding

when a sender object method is called, and it actually calls another object's (receiver) method.

In the receiver's called method, `this` refers to the receiver.

Delegation is nearly the same, but `this` is different. See delegation for a more detailed explanation of the difference between the two.

```javascript
// sender object
let objA = {
  val: "a",
  runA() {
    return objB.runB(); // forwards the call to the receiver
  },
};

// receiver object
let objB = {
  val: "b",
  runB() {
    return this.val; // `this` refers to the receiver: `objB`
  },
};

console.log(objA.runA()); // outputs "b"
```

#### Framework

an abstract design that requires a user to insert their behavior into the framework's abstractions.

Typically, frameworks make many design decisions for the program. "Your code calls a Library; a framework calls your code."

#### Free As In Puppy

getting a free puppy is great, but puppies also come with responsibilities.

#### Free Theorems and Parametricity

properties of a polymorphic function that follow from its type alone.

Parametricity is the idea that a polymorphic function acts on all types in a uniform manner. For example, a function of type `a -> a` knows nothing about `a`, so all it can do is return its argument.

That conclusion is a _free theorem_. It is _free_ because you do not need to look at the function's code to derive it.

#### Free Variables

with regard to a function, a variable that is used but is not declared locally and not passed as a parameter.

```javascript
let x;

function y() {
  // x is a free variable for function y
  console.log(x);
}
```

#### Friend Class, Friend Function

a C++ concept in which a class can access the private/protected members of another class.

#### Fruitful Functions

a function that returns a value.

#### Full Semantics

defining the purpose of a program.

#### Function Body, Method Body

the statements that make up a function.

#### Function Composition, Functional Composition

feeding the output of a function to the input of another function.

The functional programming paradigm is characterized by function composition.

```javascript
f(g(x));
```

#### Function Declaration, Function Statement

a named function not assigned to a variable as an expression.

```javascript
function fn() {}
```

#### Function Expression

either an unnamed function, a function assigned to a variable as an expression, or a function defined as an IIFE.

```javascript
const fn = function () {};
```

#### Function, Method

a type of procedure that accepts arguments and returns data.

#### Function Overloading

a feature of some programming languages (like Java) that allows for the creation of several methods with the same name that accept different argument types, and depending on the type of the passed argument, the appropriate method is called.

Strictly speaking, function overloading is not supported in JavaScript.

#### Function Signature, Method Signature

the declaration of the function and its parameters.

The function signature typically includes inputs, return types, errors, and arguments.

#### Function Specification, Method Specification

a comment that defines:

- Assumptions about the arguments.
- What the function returns.
- Side effects caused by the function.

#### Functional Programming (FP)

a programming paradigm that focuses on immutable data, first-class functions, higher-order functions, pure functions, referential transparency, and recursion.

FP can deliver code that is more concise than imperative programming but is typically harder to understand.

Often, FP is considered declarative because the focus is on expressing what is done rather than how.

It would be difficult to get ten programmers in a room to fully agree on a definition of FP.

#### Functor

practically speaking, a data structure that wraps a value and provides a `map` method; `map` runs over the wrapped value and returns another functor of the same type that wraps the newly mapped value.

Arrays in JavaScript are functors. `[1, 2, 3].map(x => 2 * x) // [2, 4, 6]`

Functors come from category theory and observe a set of functor laws that ensure they can be composed.

- Preserves Identity. <br>`functor.map(x => x) ≍ functor`
- Composable. <br>`functor.map(compose(f, g)) ≍ functor.map(g).map(f)`.

Note, this is a reductive definition of functors but is essentially accurate.

Functors are also known as containers, wrapped values, boxes, mappables, and many other terms.

#### Fuzzing, Fuzz Testing

a software testing technique that provides invalid, unexpected, and/or random inputs to software to gauge the response.

**[⬆ back to index](#index)**

## G <!-- omit in toc -->

#### Garbage Collection, Automatic Memory Management

the process by which a program deallocates memory and removes unused data.

In JavaScript, the garbage collector uses a reference counting technique.

#### General-Purpose Language

a general-purpose language is broadly applicable across domains and lacks specialized features for a particular domain.

JavaScript/Java/C are all examples of a general purpose language.

#### Generalization, Specialization

removing the shared functionality from multiple functions, and moving the shared functionality into new functions; generalization leaves the affected functions more _specialized_, i.e., they serve a more specific purpose.

Generalization also fosters DRY code. Abstraction may be achieved through _generalization_.

#### Generic Functions

a function declared with generic types.

Generic functions are not supported in JavaScript.

```typescript
// generic function
function ducky<T>(arg: T): T {
  return arg;
}
```

#### Generic Types, Parameterized Types

when a programming language allows users to define a placeholder for the type in a function signature.

When using generic types, users pass in the explicit types when the method is called. In other words, the specification of one or more types is deferred until the class or method is instantiated or called by client code.

Not supported in JavaScript, but they are supported in TypeScript.

```typescript
// T below is the generic type
function ducky<T>(arg: T): T {
  return arg;
}
```

#### Geohashing

a technique to encode latitude and longitude as a hash.

For example, Timbuktu's geohash is efvz7sm87q8pp.

#### Glob Patterns

a pattern system used to match filenames.

Glob patterns resemble regular expressions. For example, `*.js` matches all files ending in `.js`.

#### Global Gary

a lousy programmer who uses the global namespace.

#### GLOC

1,000,000,000 (1 billion) lines of code.

#### God Object

an object that knows too much or does too much.

These are considered an anti-pattern.

#### Grace Hopper

an early pioneer in computer hardware and software who is credited with the development of COBOL and recording the first literal computer bug.

Also, she retired as an Admiral in the United States Navy.

#### Granular Objects

refers to objects that are defined at a low level of abstraction in your program.

#### Graph Database (GDB)

a NoSQL database that stores data in nodes with edges (graphs) expressing the relationship between nodes.

Since data is stored without a pre-defined model, storage and usage of the data are very flexible.

#### GraphQL

a data query language developed by Facebook that has been publicly released.

GraphQL provides an alternative to REST and other architectures.

#### Graphs

a data structure consisting of nodes (also known as vertices) and edges (also known as lines or arcs).

In such a structure, nodes are data, and the edges represent a linkage between nodes. A Facebook network could be abstracted as a graph, with each person being a node and their friends being connected to them via an edge.

#### Greedy Algorithm

a type of algorithm that maximizes the function at the current step without any concern about other steps.

#### Greenfield Project

a project that lacks constraints imposed by prior work.

#### Grep

a Unix command used to search files for the occurrence of a string that matches a specified pattern.

#### Grok

understanding code in a profound way.

To grok something is not only to understand it, but to have deeply entered the world view and spirit of the concept.

#### Guardian Code, Defensive Programming

writing code to make sure that the input data is the expected type or to more generally look for a potential error.

**[⬆ back to index](#index)**

## H <!-- omit in toc -->

#### Hadoop Distributed File System (HDFS)

a distributed file system designed to run on inexpensive hardware.

#### Handler

a function designed to handle asynchronous events.

#### 'Has-a' Relationship

in object composition, this is a type of relationship between objects in which the composited object _belongs_ to another object (the composite object).

See ['is-a' relationship](#is-a-relationship).

#### Hash Function, Hashing

a function that takes variable length data and converts it to a fixed length.

See digest.

#### Hash Tables

a data structure that takes key/value data, hashes the key into an integer (index), and then stores the key/value data at the hashed index.

If the keys for different key/value pairs hash to the same index, store collisions in a linked list for lookup at each index and iterate through the key/value pairs to find the desired data.

Hash tables are efficient data structures.

#### Headless Software

software that can function without a graphical user interface.

#### Heap, Min Heap, Max Heap

a specialized tree-based data structure that comes in two types: (1) min-heap means that for each node, its children have higher values, and (2) max-heap means that for each node, its children have lower values.

#### Heisenbug

a software bug that is hard to understand, hard to eliminate, and may be non-deterministic.

#### Helper Functions, Helpers

refer to functions that perform part of the computation of another function. They may be used in multiple modules but serving a related purpose each time.

Helpers do not add to the API for an object. Instead, helpers allow objects to share code without affecting their exposed interface. They are not generally used for cross-cutting concerns and therefore do not exist in a top-level directory like utilities.

#### Hero Image

a prominently placed image on a web page designed to be the first thing a visitor will see.

#### Heuristic

an approach to problem solving that uses a practical method, not guaranteed to be optimal, for reaching an immediate goal.

Also known as a rule of thumb, an educated guess, etc.

#### Higgs-Bugson

a bug predicted to exist based on vague reports.

Such bugs are difficult to reproduce, and their existence is debatable.

#### High-Cardinality Columns

a column in a database that has many unique values. Common examples are user IDs.

#### High Quality Henry

a highly competent programmer.

#### Higher Order Function, Higher-Order Function

a function that does at least one of two things:

- Takes one or more functions as an input; or
- Returns a function.

#### Hindenbug

a catastrophic bug that destroys data.

#### Hindley-Milner (HM) Type System

used by many functional programming languages to describe the signatures of pure functions.

HM syntax is borrowed from the classical type system used in lambda calculus.

```javascript
// power :: Number → Number
const power = (num) => Math.pow(num, 2);
```

#### Hoisting, Early Activation

in JavaScript, the process by which function and variable declarations are moved to the top of their containing scope.

Function declarations have early activation, and `var` declarations are partially early activated because their value is not hoisted.

Hoisting stems from how lexical environments are created.

#### The Hollywood Principle, Don't Call Us, We'll Call You, Inversion of Control (IoC)

a paradigm where the framework controls the application control flow instead of the application code.

#### Hook, Hooking

code designed to tap into different modules and provide functionality.

#### Hooker Code

code that is problematic and causes application instability.

Hooker code causes applications to _go down_.

#### Horizontal Partitioning

the process of splitting up data in a database table across multiple tables.

For example, instead of having a table of all employee names, the data is split into two tables with names from A-K (table 1) and L-Z (table 2).

Horizontal partitioning is a way to reduce the size of tables and split the server workload across multiple instances.

See [Shard](#shard-sharding).

#### Horizontal Scaling

dividing a system over multiple servers, with each server handling a subset of the overall workload.

Horizontal scaling is capable of delivering unlimited performance, but the trade off is increased complexity.

#### Host Objects

objects supplied by a runtime environment.

For example, a browser provides the `window` object.

#### HTML: Tags vs. Elements

a tag in HTML is the opening or closing entity for an element, and an element is an entire entity.

An element includes the tags and the element's content.

```html
<!-- <div> is a tag and </div> is a tag -->
<!-- <div>Content</div> is an element -->
<div>Content</div>
```

#### HTTP Methods, HTTP Verbs

request methods defined by HTTP that serve different purposes:

- GET: Request a resource.
- HEAD: GET request without the response body.
- POST: Submitting a data payload to the targeted resource.
- PUT: Replace the target resource with the request payload.
- DELETE: Delete the targeted resource.
- CONNECT: Start a two-way communication with the targeted resource.
- OPTIONS: Request communication options for the targeted resource.
- TRACE: Sends back the exact request for debugging purposes.
- PATCH: Partially modify the targeted resource with the request.

Some are actually nouns. Thus, I think the authors must be using "verb" to refer to the concept of performing an action rather than the grammatical concept of a verb.

#### Hungarian Notation

a naming convention where the prefix for a variable is the value's type.

For example, `let longAddress = "4657 Decatur..."` would be `let stringLongAddress = "4657 Decatur..."` in Hungarian notation.

_Hungarian_ because in Hungary, a person's name is reversed, meaning that the family name precedes the given name. I would be _Knerr Jake_. I think Japanese is the same.

#### Hunt and Peck

derogatory term for typing in which only one or two fingers are used while looking at the keys.

#### Hydra Code

code that cannot be fixed.

Hydra code derives from the hydra that grew two heads for each head cut off.

#### Hypermedia

an extension of the term hypertext, a non-linear medium of information , which includes graphics, audio, video, plain text, and hyperlinks.

The web is hypermedia.

#### Hyperthreading (HT), Hyper-Threading

a proprietary type of multi-threading owned by Intel that allows a single CPU core to execute multiple threads simultaneously.

#### Hypervisor, Virtual Machine Monitor (VMM), Virtualizer

software, firmware, or hardware that creates and operates virtual machines.

**[⬆ back to index](#index)**

## I <!-- omit in toc -->

#### i18n

internationalization and localization where 18 stands for the number of letters between the first i and the last n in the word _internationalization_.

Generally, i18n refers to enabling easy localization for specific target audiences.

#### Idempotent

an operation that is safe to perform multiple times.

Pronounced (I-DEM-PO-TENT).

#### Identifier

characters in code that identify variables, functions, or other properties.

Identifiers differ from strings in that strings are data and identifiers are not.

```javascript
const iAmAIdentifier = 10;
```

#### Idiomatic, Idiomatic JavaScript

code that is written in a natural and familiar way to programmers.

#### Immediately Invoked Function Expressions (IIFE)

a JavaScript concept in which a function expression is immediately called.

IIFEs are typically used to create a functional scope for code to run within. In modern JavaScript, they are no longer useful since you can create a block scope using curly brackets.

```javascript
(function () {
  let i = 10;
})(); // IIFE

// this achieves the same thing
{
  let i = 10;
}
```

#### Imperative Programming

describing computation in terms of state-changing statements.

Think of it as giving commands like an imperator. JavaScript is an imperative programming language. HTML is not.

#### Implementation

an implementation is a realization of a technical specification.

#### Implementation Detail

describes how to implement a specification.

In other words, a specific implementation. For example, a List ADT may require a list of data but doesn't specify what kind of list. Using an Array would be an implementation detail of the List specification.

#### Implicit Conversion, Coercion

the process by which a compiler or runtime engine automatically converts data to a specific type.

The conversion is not explicit in the code.

```javascript
// `1` is implicitly coerced to a string before being concatenated with `abc`
let str = "abc" + 1;

console.log(str); // outputs abc1
```

#### Incremental Development

a type of software development characterized by building small portions of a program at a time.

#### Indirection

referencing a value with a pointer.

A variable is a level of indirection with regard to the value it points too.

#### Informal Technical Reviews

a review that is not governed by written rules.

Studies show they are less effective than formal reviews.

#### Information Hiding

the concept of suppressing data from direct access.

See [encapsulation](#encapsulation).

#### Input Method Editor (IME)

a program that enables users to enter characters and symbols not found on their input devices.

Typically, IMEs convert keystrokes to characters in another language.

#### Input/output operations per second (IOPS)

a performance measurement for storage devices.

Pronounced `eye-ops`.

#### Instance

a specific object created from a class.

The specific object is known as an _instance_ of the class.

#### Institute of Electrical and Electronics Engineers (IEEE)

the world's largest association of technical professionals with more than 400,000 members in chapters around the world.

The IEEE objectives are the educational and technical advancement of electrical and electronic engineering, telecommunications, computer engineering, and allied disciplines.

Its headquarters is in Piscataway, NJ.

#### Integration Testing

testing individual modules when they are linked together as a group.

These tests are typically performed after unit testing.

#### Interface Description Language, Interface Definition Language (IDL)

a language used to describe an API.

IDLs describe an interface in a language-independent way.

#### Interface Segregation Principle

no client should be forced to depend on methods it does not use.

In other words, client code should not be tied to interfaces that offer more functionality than the client needs. Interfaces should be specific and narrowly prescribed.

See [SOLID](#solid-solid).

#### Interleaved, Interleaving

i have seen multiple definitions of this term:

- Combining iterable data structures like strings or arrays while preserving their original order with respect to themselves; or
- The order of function calls.

```javascript
let strA = "abc";
let strB = "def";

// combine `strA` and `strB` and determine if the resulting combination is an
// interleaved version of them

("adefcb"); // no, not interleaved; because c should not come before b
("eabdfbc"); // no, not interleaved; because e should not come before d
("abdecf"); // yes, interleaved
("dabecf"); // yes, interleaved
```

#### Internet Protocol version 4 (IPv4)

type of IP addresses that are represented using the familiar four numbers with three decimals separating the numbers.

```
IPv4: 127.169.0.1
```

IPv4 allows for 2^32 addresses.

See [IPv6](#internet-protocol-version-6-ipv6).

#### Internet Protocol version 6 (IPv6)

current standard for representing internet IP addresses, which is eight groups of four hexadecimal digits.

```
IPv6: 2001:0db8:85a3:0000:0000:8a2e:0370:7334
```

IPv6 solves the problem of IPv4 address exhaustion.

See [IPv4](#internet-protocol-version-4-ipv4).

#### Interop, Syntactic Interoperability, Semantic Interoperability

the ability of different systems to share data.

There are two primary types of interop:

1. Syntactic interoperability refers to the underlying data format and transmission protocols to process and understand the data. Data formats like XML, JSON, and SQL are all examples of data formatting, and HTTP is an example of a transmission protocol. Think of Syntactic Interoperability as the packaging of the data.
1. Semantic interoperability refers to how different systems have a shared understanding of how to use exchanged data. If systems both know that exchanged numbers represent kilograms then this is semantic interoperability. Semantic interoperability requires syntactic interoperability.

#### Interpolate, Interpolation, Lerp

estimating a value based on other known data.

#### Interpreted Language

languages that are executed by an interpreter instead of being compiled.

Interpreted languages are generally slower than compiled languages but have greater platform independence.

Browsers were initially interpreters running JavaScript as an interpreted language. However, modern JavaScript engines compile code right before running it.

See [just in time compilation](#just-in-time-compilation-jit-dynamic-translation-run-time-compilation).

#### Interpreter

an interpreter is a program that runs another program.

#### 'Is-a' Relationship

if object A is a subclass of object B, A has an "is-a" relationship with B.

#### Isomorphic Data

data that can be converted to a different form and back without any loss of information.

#### Isomorphic JavaScript, Universal JavaScript

JavaScript applications that can run in the server and the browser.

Isomorphic applications are useful to speed up the initial page load time.

#### Iteration

a control structure that executes a group of statements multiple times.

#### Iterator, Cursor

an object with behavior used to traverse a collection.

**[⬆ back to index](#index)**

## J <!-- omit in toc -->

#### Java

an object-oriented, compiled, concurrent, and class-based language that is designed to run in virtual machines on many platforms.

Java first appeared in 1995 and was designed by James Gosling at Sun Microsystems. Java is still the world's most popular language by many definitions. It is named after American slang for coffee.

#### Java Swing

the primary Java GUI widget toolkit.

#### Jenga Code

programs that collapse after you alter a block of code.

#### Jimmy

an inexperienced developer.

#### JSON Lines, JSONL, NDJSON

when each line is a complete JSON value.

Standard JSON wraps an entire dataset inside one massive outer array ([...]) separated by commas. JSONL removes the outer brackets and trailing commas.

JSONL is useful because you can read one record at a time instead of loading an entire JSON array into memory.

```
// json
[
  {"id": 1, "event": "login", "status": "success"},
  {"id": 2, "event": "upload", "status": "failed"}
]

// jsonl - each line is parsed individually
{"id": 1, "event": "login", "status": "success"}
{"id": 2, "event": "upload", "status": "failed"}
```

#### JSON with Padding, JSONP

technique used to circumvent cross-domain scripting restrictions.

Below is a very basic example:

```html
<!-- client -->
<script>
  function getData(data) {
    console.log("data from server -> ", data);
  }
</script>
<script src="another-site.php"></script>
```

```php
// another-site.php
// when the script in client receives this string it will execute
// `getData(data)` with the returned data as an argument
echo "getData('data')";
```

#### Just In Time Compilation (JIT), Dynamic Translation, Run-Time Compilation

a technique where source code is compiled right before execution.

Modern JavaScript environments use JIT.

**[⬆ back to index](#index)**

## K <!-- omit in toc -->

#### Kaizen

continuously improving one's applications and work.

Kaizen is Japanese for "improvement." Pronounced KAI-ZN.

#### Keep It Simple Stupid (KISS)

the principle that simplicity is the ultimate sophistication.

#### Keywords

reserved words used by the programming language that have special meaning.

For example, `class`, `for`, `if`, etc.

#### Kleene Star

the `\*` in regular expressions that denote "match the preceding character zero or many times."

Pronounced KLEE-NEE.

#### KLOC

one-thousand (1000) lines of code.

Pronounced KAY-LOC.

#### Kludge

an awkward or clumsy solution.

Kludge is indirectly derived from the German word _klug_, which means clever.

#### Knowledge Portfolio

all of one's knowledge and experience.

#### Knurd

alternative spelling of nerd.

Originates from slang referring to college students who pursued interests that are the opposite of getting "drunk", which spelled backwards is knurd.

#### Kubernetes, K8S, Kube

open-source software that helps manage container deployments.

**[⬆ back to index](#index)**

## L <!-- omit in toc -->

#### L10n

language localization that generally refers to adapting software to a specific market.

#### Labeled Jumps, Labeled Loops

in JavaScript, a label can be used to identify a loop, and then the `break` or `continue` statements can be used to indicate whether a program should interrupt the loop or continue executing.

Labeled jumps are similar to the `goto` statement in other languages.

```javascript
let i;
let j;

loopI: for (i = 0; i < 1; i++) {
  loopJ: for (j = 0; j < 10; j++) {
    console.log(i, j);
    break loopI;
  }
}

// logged: 0 0
// notice how the outer loop was broken inside the inner loop
```

#### Lambda Expressions, Anonymous Functions

a function that is not bound to a pointer.

#### Language Lawyer

a software engineer familiar with many drawbacks and features of a particular programming language.

#### Laravel

an open source MVC framework for PHP.

#### Large Language Model (LLM)

a language model that is trained on a large corpus of text and works by taking an input text and repeatedly predicting the next token or word.

#### Last In First Out (LIFO)

See [stack](#stack).

#### Last Responsible Moment

the moment at which failing to make a decision eliminates a valuable alternative.

#### Law of Demeter (LoD), Principle of Least Knowledge

avoid calling methods on an object returned by calling a method on a different object.

For example, if A calls a method on B, and B returns C, A should not then call methods on C. Instead, B should present an interface that allows A to do what it wants by directly calling a method on B. Otherwise, A requires knowledge of B's implementation in violation of the idea of programming to an interface.

```javascript
let objA = {
  runA() {
    return objB;
  },
  a() {
    return objA;
  },
  b() {
    return objA;
  },
  c() {
    return objA;
  },
};
let objB = {
  runB() {},
};

// violates the law of demeter; `runA()` and `runB()` are methods on different
// objects
objA.runA().runB();

// does not violate the law of demeter because the returned objects are the
// same as the object used for the initial function call
objA.a().b().c();
```

#### Layers Architectural Pattern, Layer, Logical Layer

layers are an abstract way of organizing one's application code separated by specific roles, and each layer only communicates with the layer above and below it.

Layers can all run on the same tier or not. Typical layers are:

- Presentation layer.
- Application/Service layer.
- Business/Domain layer.
- Data/Persistence layer.

#### Lazy Evaluations

expressions that are not evaluated immediately.

#### Leaky Abstraction

when details, which should be suppressed, _leak_ and become visible to a user of the abstraction.

#### Leaky Bucket

an algorithm that implements rate limiting via the same concept as a bucket; requests are appended to a queue, and if the queue is already full, they are discarded (leaked).

#### LeBlanc's Law

later equals never.

#### Left Hand Side (LHS)

refers to the left-hand side of an assignment.

For example, `let a = 10`. The LHS is `a`.

#### Lenses

pure getter and setter functions that can retrieve or update data within an object.

They are used to abstract the process of interacting with complex data objects. Typically, lenses arise in functional programming paradigms.

```javascript
const person = { name: "Jake", type: "human" };

const lens = (getter, setter) => ({ get: getter, set: setter });
const getName = (obj) => obj.name;
const setName = (obj) => (part) => ({ ...obj, name: part });
const nameLens = lens(getName, setName);

nameLens.get(person); // Jake
nameLens.set(person)("Jacque"); // { name: "Jacque", type: "human" }
```

#### LePUS3

a software modeling language.

#### Lexer, Lexing, Tokenizing

converts text into smaller units, such as words or letters.

A lexer may also attach meta-data to the tokens. Results are typically fed into a parser to create an abstract syntax tree.

#### Lexical Scope, Static Scope

scope that is determined at compile time by the location of the code.

JavaScript uses lexical scoping, but it can be cheated in a few ways like `eval` in non-strict mode.

#### Library

a library is essentially a set of functions designed for reuse.

"Your code calls a Library; a Framework calls your code."

#### Lifting

in a general sense, transforming a function into another function for use in another context; the new context is typically more generalized.

Lifting is commonly used in functional programming to move non-functor functions into a functor context.

#### Line of Business (LOB)

an application that is vital for running an enterprise.

Often, LOBs refer to internal applications.

#### Linked Lists, Double Linked Lists

a data structure where each element of a list points to its value and to the next element in the list.

Each element is the list is _linked_ to the next element. A doubly linked list is a list where each element has pointers to the next element and the previous element.

#### Liskov's Substitution Principle

a notion in object-oriented programming that states that functions that use a base class must be able to use objects of a derived class without knowing it.

In other words, derived classes cannot remove any functionality from the interface of the base classes.

See [SOLID](#solid-solid).

#### Lisp

a family of languages that use impure functional programming paradigms.

Lisp, after Fortran, is the second-oldest high-level programming language in use. John McCarthy created Lisp in 1958 at MIT.

#### List

an ADT that is an ordered sequence of elements.

#### Literal

a value appearing directly in code.

#### Literal Expressions

creating data directly in code.

For example, `let data = 12; let data = { a:1 };`

#### Literal Types

in JavaScript, an exact value for a string, number, or boolean.

#### Liveness

a concurrent application's ability to execute on time is known as its _liveness_.

#### Load Balancing

the process of distributing computing tasks over a set of computers to make overall processing more efficient.

For example, load balancing could distribute incoming network traffic across multiple servers to improve responsiveness.

#### Loch Ness Monster Bug, Bugfoot, Nessiebug

a bug that has only been seen by a single person.

#### Locks

enforcing limits on access to a resource to prevent deadlock and racing.

#### Long Polling

when a server receives a client request and keeps the connection open until the server needs to send the client a new message or until the connection time outs.

Long polling is useful when clients and servers cannot establish a persistent connection like WebSockets.

See [WebSockets](#websockets).

#### Long-Running Transactions, Saga Interaction Pattern, Sagas

a sequence of database transactions where the completion of a transaction triggers the next transaction to run, and when a transaction fails the saga will execute steps to undo any changes made by earlier transactions in the sequence.

#### Long-Term Support (LTS)

software that is supported for an extended period.

Typically this type of support is offered over standard support.

#### Loose Currying

type of currying where more than one argument may be passed per function call.

Loose currying is loose because strict currying only allows one argument per call.

**[⬆ back to index](#index)**

## M <!-- omit in toc -->

#### Machine Epsilon

the upper bound on the relative error due to rounding in floating-point arithmetic.

#### Macro

a rule or pattern that specifies how a particular input sequence should be mapped to an output sequence.

Macros are often used for keystrokes, mouse movements, and clicks.

#### Macrotasks Queue

in JavaScript, the queue of execution contexts that are queried by the event loop.

See [microtasks queue](#microtasks-queue).

#### Mad Girlfriend Bug

when one sees something strange happening, but the software is telling you everything is fine.

#### Magic Characters, Magic Number, Magic Strings, Magic Values

values that are specified directly in application code that can affect the application’s behavior.

```javascript
return "you are correct sir!"; // magic string
```

#### Main Thread

all program processes must have at least one thread running, the main thread.

#### Makefiles

a file containing a set of directives used with build automation tools like Make, Ant, etc.

#### Mark Sweeping

a garbage collection technique.

The process works by the collector walking through the program from its root, marking all objects that are reachable from the program, and then garbage collecting all the remaining marooned objects. Typically, a costly operation for the garbage collector.

#### Markdown

a lightweight markup language used to convert text to HTML.

#### Masked Bugs

when two bugs cancel each other out and the software performs correctly.

#### Master-Slave Replication

a data storage technique where a master data source replicates data to slaves.

If the master goes offline, the slaves can provide data reads or be promoted to a master data source.

#### Materialized View

a pre-computed data set that contains the results of a database query stored for later use.

Using materialized views can improve the query performance of a database.

#### Megamoth

the MEGA MOnolithic meTHod.

A megamoth can stretch over multiple screens in height. These are very, very scary.

#### Members, Class Members

the properties and methods of a class.

#### Memoization

saving previously calculated problems for lookup later, rather than recalculation.

#### Merge Sort

an algorithm used to sort a collection.

Roughly described, a merge sort is splitting an array until it consists of many arrays with lengths of one. Next, merge these sub-arrays back together incrementally, moving the smallest number to the far left and the largest to the far right.

#### Message Brokers, Integration Broker, Interface Engine

a program that translates messages from a sender's messaging protocol to the messaging protocol of the receiver, thus enabling communication between software that would otherwise not be able to communicate.

#### Message Queue, Queue

stores the order of the functions that are waiting to be placed on the call stack by the event loop.

JavaScript has two message queues: the macrotask queue and the microtask queue.

#### Message Queues, Mailboxes

software that facilitates asynchronous communication between different software components.

Message queues are similar to the pub/sub pattern and are designed to help manage requests in large distributed systems.

See [Backpressure](#backpressure-backpressure-routing).

#### Metaprogramming

programs that write or manipulate other programs, including themselves.

[Decorators](#decorator-function-decorators) are a common type of metaprogramming.

#### Method

a function that is defined on and can be executed by an object.

#### Microcontroller

a small integrated circuit used to control part of an embedded system.

A microcontroller often includes a processor, memory, and IO.

#### Microdata

a microformat for html.

Microdata can be used by search engines or any machine processing programs.

#### Microformat

simple conventions for embedding semantics in HTML to enable automated processing.

Typically, a microformat describes data on a web page so it can be processed by a script and exposed via an API.

#### Microservices

an architecture that focuses on small, self-contained programs that provide a tightly-defined, discrete service to the application.

#### Microtasks Queue

in JavaScript, a stack of queued functions that are executed before the event loop executes the next function on the macrotasks queue.

Promises in JavaScript use this stack.

See [macrotasks queue](#macrotasks-queue).

#### Mixins

essentially copying the members of an object to another object.

Mixins typically extend the interface of an object.

The inheriting object 'has-a' relationship with the mixin. Named by reference to an ice-cream hangout around MIT in the 1970's that would dump a spoonful of _mixins_ on ice cream.

#### MLOC

one-million (1000000) lines of code.

#### Mock, Stub

a simple implementation of an external interface used for testing.

A mock is a more complex version of a stub. Stubs are only complex enough to allow the test to execute.

#### Mocking

testing to simulate an intended or specific behavior.

Often, mocking is creating objects that simulate the behavior of dependencies that are difficult to incorporate into the test.

An example of mocking is putting a stub in for a data model.

#### Model Context Protocol (MCP)

an open standard, open-source framework introduced by Anthropic in 2024 to standardize the way artificial intelligence systems integrate and share data with external systems.

MCP provides a universal interface for reading files, executing functions, and handling contextual prompts.

#### Model – View – Controller (MVC)

a design pattern for building applications that organizes components into the model (data), the user interface (view), and a controller that handles user interaction.

MVC can be highly fractal, meaning that an application may involve many components broken into MVC parts.

#### Model View ViewModel (MVVM)

similar to MVC, but the controller, known as the ViewModel, is passive and knows nothing of the Model.

The ViewModel processes Model data and passes it to View for display.

#### Modifier Functions

functions that modify their arguments and can cause side effects.

See [pure function](#pure-function).

#### Modular Monolith

a monolithic application built with some modules and modularity.

This approach facilitates the reuse and swapping of implementations of the modules.

See [Monolith Application](#monolith-application).

#### Modules

a collection of related functions.

#### Monad

a pointed and applicative functor that provides a `chain` method (also known as `flatMap` or `bind`), that maps and also joins nested monads by unwrapping the nested monad's value.

Monads are useful because it is common to build up a series of nested monads when mapping data through a pipeline. `chain` is a technique to flatten the result and make composition more convenient.

Monads come from category theory and satisfy mathematical laws to ensure they are composable.

Monads are notoriously difficult to describe to persons without the requisite background.

#### Monkey Patching, Duck Punching, Shaking The Bag

a technique to extend or change the behavior of code at runtime without changing the source code and only affecting the running instance of the program.

```javascript
let patchedFunc = func;
patchedFunc = function (x) {
  func(x + 1);
};
```

#### Monkey Testing

testing that generates random user input: clicks, swipes, keystrokes, with the sole purpose of finding issues with a program.

#### Monoid

a type with an associative operation and an identity value:

- Some type A.
  - e.g., `String`
- An operation that takes two values of type A and combines them into one value of type A. The operation must satisfy associativity.
  - e.g., (operation) `concat("x", "y") = "xy"`
  - e.g., (associativity) `concat(concat("x", "y"), "z") === concat("x", concat("y", "z")) === "xyz"`
- A value that is an identity for the operation.
  - e.g., (identity value) `""`
  - e.g., `concat("x", "") === "x"`

Note that type A is not the monoid. The monoid is the type, the operation over the type satisfying associativity, and the existence of an identity element for the operation.

#### Monolith Application

a self-contained and single-tiered application where a single program resides on a single platform.

#### Monte Carlo Method

a computational algorithm that relies on repeated random sampling to compute the results.

#### Multi-Model Database

a database that combines multiple database types into a single backend system.

#### Mutable Data

data that can be modified after creation.

#### Mutator Method, Setter

a method that is designed to change data and not read it.

See [accessor method](#accessor-method-getter).

#### Mutual Recursion

when multiple functions recursively call each other.

**[⬆ back to index](#index)**

## N <!-- omit in toc -->

#### N-Tier Architecture, Multitier Architecture

divides an application into logical layers and physical tiers, with each layer possessing a different responsibility.

See [Three-Tier Architecture](#three-tier-architecture-3-tier-architecture) and [Two-Tier Architecture](#two-tier-architecture-2-tier-architecture).

#### N+1 Query Problem, N+1 Selects Problem

a performance anti-pattern for data retrieval (database or otherwise) that refers to retrieving a set of data and then needing to run a query for each result of the previous query.

Thus, N+1 total queries are necessary.

#### Namespaces

a scope used to group related names.

#### Native Objects, Built-In Objects

objects provided by the programming language itself.

For example, `String, Number`.

#### new Operator

in languages that support the class pattern, the `new` operator triggers the creation of an instance of the class.

#### NGINX

an asynchronous reverse proxy web server.

NGINX is similar to Apache, but Apache is synchronous.

#### The Nine's of Availability

a measure of availability expressed as how many nines are present in the uptime percentage.

For example, two nines are 99.0%, three nines are 99.9%, and so on.

#### Ninja Comments

comments that are so invisible, so stealthy, they don't exist.

#### Non-Deterministic

when the same input conditions do not produce the same, predictable result.

More simply put, non-determinism is unpredictable behavior.

#### Non-Deterministic Finite Automaton (NFA)

a finite state machine in which for each input, the state to which the machine moves is non-deterministic.

#### Noop, NOP, no-op

a computer instruction that does nothing; short for "no operation."

Noop is pronounced "no op" (two syllables).

```javascript
function noop() {}
```

#### Nopping

zoning out.

Nopping derives from "no operation" and "nap."

#### NoSQL Databases

databases that store data in simple key -> value collections.

Typically, NoSQL databases have much faster write performance than SQL databases. MongoDB is a popular example.

#### Null

null is a specific value applied to a typed object.

A famous bug in JavaScript is `typeof null == "object"`

**[⬆ back to index](#index)**

## O <!-- omit in toc -->

#### OAuth 2.0, Open Authorization 2.0

an authorization protocol used to grant user access to resources.

OAuth 2.0 is not an authentication protocol.

#### Object

a complex data type that couples data and the functions that operate on the data.

#### Object Acquaintance, Object Association

implies that an object merely knows of another object through a reference, usually passed as an argument.

#### Object Aggregation, Aggregation

different from object composition in that aggregated objects can exist independently of each other.

The classic example is UI components, where objects are combined to form larger structures, but child UI components can exist independently.

#### Object Code, Machine Code

the name for the program code that is created by a compiler.

#### Object Composition, Black-Box Reuse

very generally, creating parent objects (composites) that contain child objects to reuse functionality.

Composition implies ownership. When the parent object is destroyed, all child objects are also destroyed. If child objects can exist independently of the parent object, then this is aggregation.

Parent and child objects interact through each others' interfaces. The parent (composer) composes the child (composed).

The term _black_ in _black-box_ refers to the fact that only the interfaces are involved in the composition. Thus, the internals of the child objects are unknown or "black boxes."

#### Object Diagram

a UML diagram that shows a complete or partial view of the structure of a modeled system at a specific time.

#### Object Model

seen the following two definitions:

- Object-based programming in general; or
- The interface to a system that is modeled by using a collection of objects. The DOM is an example.

#### Object-Modeling Technique (OMT)

an object modeling approach designed in 1992.

#### Object-Relational Impedance Mismatch

refers to the difficulty in mapping relational database data (tabular) to objects/classes and vice-versa.

#### Object-Relational Mapping (ORM)

a technique that allows one to query and manipulate data from a database using an object-oriented paradigm.

#### Object Schizophrenia, `this` Schizophrenia

a complication arising from delegation in object-oriented programming where `this` can refer to more than one object depending on the context.

Object schizophrenia can be very confusing, especially when you are new to the concept of delegation and context.

#### OCaml

a programming language that is the principal implementation of the programming language Caml, created by Xavier Leroy, Jérôme Vouillon, Damien Doligez, Didier Rémy, Ascánder Suárez and others in 1996.

OCaml is strictly object-oriented and focused on type safety. It was initially named Objective Caml.

#### Opaque Tokens

tokens in a proprietary format.

Typically, only the issuing server can validate opaque tokens. This type of token contrasts with open standard tokens like JWTs.

#### Open/Closed Principle

this principle states that "software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification."

In other words, one should be able to alter the functionality of an entity without modifying its source code. Think of inheritance as an example.

See [SOLID](#solid-solid).

#### Open Systems Interconnection (OSI)

a conceptual framework that describes the functions of a networking system by breaking up such a system into seven abstraction layers.

OSI was created in 1984.

#### OpenGL (Open Graphics Library)

an agnostic API for rendering vector graphics initially developed by Silicon Graphics in 1991.

Typically, OpenGL is used to interface with a GPU.

#### Operand

the values that an operator operates on.

#### Operator Overloading, Ad-Hoc Polymorphism, Ad Hoc Polymorphism

when operators are implemented in user-defined types with customized logic that is based on the types of arguments passed.

JavaScript does not support operator overloading.

#### Optimistic Locking

when files are not locked for editing.

If two people edit the same file in optimistic locking, the first committer wins. The second person must resolve any conflicts before committing their changes. Git is an example.

See [pessimistic locking](#pessimistic-locking).

#### Oracle

the code in a test that determines if the test passed.

#### Ordinal

relating to an item's position in a series.

#### Origin Server

the server on a CDN that stores the original version of the content.

See [Edge Server](#edge-server).

#### Orthogonality

the degree to which changes to code in one place triggers changes in other places.

Higher orthogonality means changes are more isolated and trigger fewer changes elsewhere — basically, the degree of coupling in your code. In general, higher orthogonality is preferred.

#### OSI Model

a conceptual model for communications between different parts of a computing system created by splitting the system into seven layers.

- Physical Layer
- Data Link Layer
- Network Layer
- Transport Layer
- Session Layer
- Presentation Layer
- Application Layer

#### Overflow

the result when a numerical result is so large that it cannot be presented in numerical format.

**[⬆ back to index](#index)**

## P <!-- omit in toc -->

#### PACELC Theorem

a refinement of the CAP theorem; for a distributed system that uses network partitioning, the system can have either availability or consistency.

See [CAP Theorem](#cap-theorem).

#### Paging

when a computer exchanges data in memory for data retrieved from a secondary source, typically a hard drive.

See [thrashing](#thrash-thrashing).

#### Pair Programming

an agile software development technique in which two programmers work together at one workstation.

One, the driver, writes code while the other, the observer or navigator, reviews each line of code as it is typed. The two programmers switch roles frequently.

#### Parallelism

when tasks run at the same time.

For example, when one executes tasks on a multicore processor.

See [concurrency](#concurrency).

#### Parameters

the variables listed as part of a function definition.

Do not confuse parameters with arguments, which are data passed to the function when the function is invoked.

```javascript
function fn(x, y) {} // parameters x and y

fn(1, 2); // fn called with arguments 1 and 2
```

#### Pareto Principle

when 20% of the causes are responsible for 80% of the effects.

For example, 20% of your code consumes 80% of your development time.

#### Parsing

figuring out the structure of a statement.

#### Partial Application

the process of taking a function that accepts more than one argument, binding values to some of the arguments, and returning a new function that only accepts the remaining, un-bound arguments.

In JavaScript, the _Function.prototype.bind_ method is a partial application function. Currying is a type of partial application.

```javascript
function x(a, b, c) {
  console.log(arguments);
}

// x has been partially applied
let partialX = (c) => x(1, 2, c);

partialX(3);

// could also use .bind
partialX = x.bind(undefined, 1, 2);
partialX(3);
```

#### Pattern Trap

a claim that inexperienced developers overuse design patterns.

#### Paving The Cowpath

taking an existing solution and formalizing it.

#### Perl

an interpreted language that is known for its text processing capabilities.

Designed in 1987 by Larry Wall.

#### Pessimistic Locking

when only one person can edit a file at a time.

In pessimistic locking, when a file is _checked out_, no one else can edit it.

See [optimistic-locking](#optimistic-locking).

#### PHP

an interpreted server-side scripting language created for web development.

Originally PHP was an acronym for _Personal Home Page_, but now it refers to _Hypertext Preprocessor_. PHP was designed in 1994 by Rasmus Lerdorf.

#### Plain Old JavaScript Object (POJO)

a JavaScript object literal.

#### Plugin, Plug-in

a software component that adds features to an existing main program.

The main program provides services which the plugins can use. Plugins depend on the main program and do not function on their own — conversely, the main application functions independently of the plugins. Plugins can be added without requiring changes to the main program's source code.

#### Point Free Style, Point-Free, Pointfree, Tacit Programming

a style of programming where functions do not explicitly name the parameters (points) in function definitions.

Instead, the focus in point-free style is on using lots of little functions and composing functions.

```javascript
// not point free because the parameter `point` has been explicitly named in
// the definition of an anonymous function
let notPointFree = list.filter((point) => isTrue(point));

// point free because no parameter has been named in a function definition
let pointFree = list.filter(isTrue);
```

#### Pointed Functor

a functor that implements the pointed interface; a functor with an `of` (also known as `unit`) method that lifts the passed value into the functor's context.

In other words, the `of` method returns a functor of the same type with the passed value as the wrapped value for the returned functor.

#### Pointer

a pointer is a data type whose value refers directly to another value stored in memory.

Often, pointer is used interchangeably with _reference_.

#### Pokémon Exception Handling

when you Gotta Catch'em All.

#### Polyadic Function

a function that takes three or more arguments.

#### Polyfill

a type of shim that enhances legacy browsers with more modern features.

#### Polymorphic Functions

functions that can accept multi-typed inputs.

#### Polymorphism

polymorphism usually means either:

- Type A somehow derives from type B; or
- Type C implements type B's interface.

#### Post/Redirect/Get Pattern (PRG)

typical pattern for form submission to prevent resubmission when the back button is activated.

#### Postfix Notation, Reverse Polish Notation

when using an operator that increments or decrements a value, and the expression returns the _original_ value. For example, `i--; i++;`

```javascript
let i = 10;
console.log(i++); // 10
console.log(i); // 11
```

#### Predicate Function

a function that determines if something is true or false.

In other words, a function that returns a boolean value.

#### Prefix Notation, Polish Notation

when using an operator that increments or decrements a value, and the expression returns the new value.

For example, `--i; ++i;`

```javascript
let i = 10;
console.log(--i); // 9
console.log(i); // 9
```

#### Premature Optimization

"Premature optimization is the root of all evil (or at least most of it) in programming," said Donald Knuth.

#### Primitive Types

in JavaScript, `string`, `number`, `bigint`, `null`, `boolean`, `undefined`, `symbol`.

#### Principle of Least Astonishment/Surprise

software components should behave in a manner consistent with how users of that component expect it to behave.

In other words, users should not be astonished at the way software behaves. For example, clicking a "Delete" button should delete.

#### Principle of Least Privilege

components should only be able to access data and behavior that is necessary for their operation.

#### Problem Domain

the domain that defines the problem and constrains the solution.

In other words, the problem domain is only concerned with information relevant to solving the problem.

#### Procedural Programming

programming with a focus on breaking down problems into variables, data structures, and functions, as opposed to OOP, which focuses on breaking down problems into objects.

Procedural programming focuses on an imperative, top-down approach.

#### Procedure, Operation, Routine, Subroutine, Behavior, Function

these are all referring to the same concept: a bundle of functionality.

They may accept arguments; they may return values. Often, if the procedure returns a value, it is considered a function.

#### Process

an instance of a computer program that is being executed.

#### Program

a sequence of instructions, like a recipe.

#### Programming Paradigms

ways to organize programming languages based on their syntax, features, or preferred techniques.

Languages can be multi-paradigm. Some common examples are:

- Imperative.
  - Procedural.
  - Object-oriented.
- Declarative.
  - Functional.
  - Logic.
  - Mathematical.

#### Prompt Engineering

the process of designing prompts that can be interpreted and understood effectively by a generative AI model.

See [Prompts](#prompts-ai-prompts-mega-prompts).

#### Prompts, AI Prompts, Mega-Prompts

natural language that describes a task or question directed at an AI. The AI is typically a generative text AI.

Mega prompts are prompts that are longer than 2048 tokens.

For example, "Write a poem about a dog."

#### Prop Drilling

the process of passing down props (data/state) through a component hierarchy.

In other words, a parent component passes props (data) to its children and then from the children to their own children and so on.

#### Proper Tail Calls (PTC)

a tail call in JavaScript that satisfies the following requirements:

- The calling function is in strict mode.
- The calling function is either a normal function or an arrow function.
- The calling function is not a generator function.
- The calling function returns the return value of the called function.

#### Protocol Buffers (Protobufs)

a language and platform neutral technique to serialize structured data for transmission.

Protobufs were designed by Google and are similar to XML and JSON but more efficient.

#### Prototypal Inheritance

inheritance via a prototype object.

#### Prototype Chain

the chain of object prototypes for a particular object.

`A.prototype → b.prototype → c.prototype`

#### Prototype Development

creating rough drafts via incremental development.

#### Proxy Server

a server that acts as an intermediary for requests from clients seeking resources from other servers.

Proxy servers keep everything behind it hidden from the client.

#### Pseudo Code, Pseudocode

writing a natural language description of formal programming language code.

#### Pseudo Threading

dividing up large computations into small chunks that are then processed individually, which frees up the computer to run other tasks between chunks.

Pseudo threading is a way to allow the UI to refresh during a large computation without proper threading.

#### Pseudocode Programming Process (PPP)

practice that advocates large amounts of pseudocode before writing a function.

#### Pseudorandom Number Generator (PRNG)

a deterministic algorithm that produces a sequence of numbers that approximates the properties of random numbers.

#### Psychological Distance

the ease with which one can differentiate two items.

#### Publish-Subscribe Pattern, Pub/Sub

a messaging pattern where publishers dispatch messages to subscribers.

Publishers are unaware of who the subscribers are, and subscribers are unaware of each other. This pattern facilitates asynchronous messaging.

See [Event-Driven Architecture](#event-driven-architecture-eda).

#### Pull CDN

a CDN where the CDN will pull assets from the origin server when not available in the CDN cache.

Using a Pull CDN means the site owner does not explicitly push content to the CDN. However, the first request will require a trip to the origin server.

See [Push CDN](#push-cdn).

#### Pull Request

asking a repository author to incorporate changes you have made to a forked version of their repository.

#### Punycode

an encoding syntax that translates non-ASCII Unicode characters into ASCII used by domain names.

E.G. `münchen.de → xn--mnchen-3ya.de`

#### Pure Function

a function that returns a value that is only determined by its input values and has no observable side effects.

A pure function _maps_ input values to output values.

Most definitions also require that a pure function can not use mutable data outside of the scope of the function, even if it is not mutating it.

```javascript
function pure(a, b) {
  return a + b;
}

let c = 10;
function notPure() {
  return c + 10; // depending on free variable
}

function notPure2() {
  io.write(buffer); // side effect
}

// i have seen some debate on whether the function below is pure; it depends on
// data outside functional scope, but the data is immutable; no clear answer
const d = 20;
function maybePure() {
  return d + 10;
}
```

#### Push CDN

a CDN where the site owner pushes the content to the CDN, and CDN content is not automatically updated when content changes on the origin server.

See [Pull CDN](#pull-cdn).

#### PushState Ajax (PJAX)

web technique that uses AJAX requests to retrieve the HTML to update a web page.

AJAX avoids a hard web page refresh.

#### Python

an interpreted language designed to emphasize code readability and conciseness.

Designed in 1991 by Guido van Rossum. The name was inspired by Monty Python's Flying Circus sketch comedy show.

**[⬆ back to index](#index)**

## Q <!-- omit in toc -->

#### Quality Without a Name (QWAN)

quality that one can recognize, but it is hard to describe; you know it when you see it.

#### Queue Data Structure

a data structure in which data is either added to the back or removed from the front.

Enqueue adds an item to the back of the queue, and dequeue removes an item from the front of the queue. Think of how a line to enter a movie theater works.

#### Quick Sort

an algorithm used to sort an array.

A random element is selected from the array, and then the array is partitioned so that all the numbers less than the element are placed before it and the ones greater than it are placed after it. However, if the randomly selected element isn't near the median, quick sort can be inefficient.

#### Quicksand Code

dive in and get stuck.

**[⬆ back to index](#index)**

## R <!-- omit in toc -->

#### Race Condition

when program behavior is dependent on the timing of uncontrollable events.

Race conditions are not a desirable condition.

#### Radix

the numeric base, for example, base 10, base 8, etc.

#### Random Seed, Seed, Seed State

a number used to initialize a random number generator.

The seed can be a key that creates the same random number each time. Seeds are useful in cryptography.

#### Rasterization

converting non-bitmap images to bitmap (raster) images.

#### Rate Limiting

when a server limits access to a resource or API to prevent resource unavailability due to malicious or unintended overuse.

#### Reactive Programming

a paradigm where when data changes, other changes occur automatically.

Typically, in reactive programming, changes in the data model propagate to the view automatically. Data-binding is a specific form of Reactive Programming.

#### Read–Eval–Print Loop (REPL), Language Shell

the command line.

#### Reality 101 Failure

when a program performs correctly, but it turns out that the problem was misunderstood, and the program is essentially useless.

#### Recursive, Recursion

when the solution to a problem depends on solutions to smaller instances of the same problem.

The typical example of recursion is when a function calls itself.

#### Reduce, Folding, Reduction Operation

an operation that takes an iterable and reduces it down to a single value.

Reduce typically takes two arguments: (1) the reducer function and (2) the initial value. The reducer function's return value is assigned to the accumulator on each iteration and ultimately is the final returned value.

Reduce is sometimes described as _folding_ multiple values together into one value.

```javascript
// example for arrays
const initialValue = 0;
const sum = [1, 2, 3].reduce(
  (accumulator, currentValue) => accumulator + currentValue,
  initialValue,
); // 6
```

See [reducer function](#reducer-function-reducer).

#### Reducer Function, Reducer

a function that takes an accumulation and another value as arguments; and returns a new accumulation.

Reducers are often used to carry out a reduce operation.

```javascript
function reducer(accumulator, currentValue) {
  return accumulator + currentValue;
}

const sum = reduce(1, 2); // 3
```

#### Redundant Array of Independent Disks (RAID)

storing redundant data on multiple hard disks or solid-state drives to improve performance and data backup.

#### Refactoring

changing existing source code to improve its design/structure without changing its functionality.

Refactoring is typically done to improve readability, ease of maintenance, conciseness, or other design-focused goals.

#### Reference

a pointer to a non-primitive data type.

For example, when a variable points to an object, it has a reference to the object.

See [binding](#bindings).

#### Reference Counting Garbage Collection

a memory freeing technique in which objects are garbage collected when no other objects have references that point to them.

See [weak reference](#weak-reference).

#### ReferenceError

the ReferenceError object represents an error when a non-existent variable is referenced in JavaScript.

#### Referential Integrity

a relational database concept that states that table relationships must always be consistent.

In other words, any foreign key field must agree with the primary key that is referenced by the foreign key.

#### Referential Transparency

a functional programming concept that requires that a function call can be replaced with its return value with no observable difference.

#### Reflection, Reflexivity

the process by which a program can observe and modify its own structure and behavior.

#### Refuctoring

a technique used to take clean code and make it so only you can maintain it.

#### Regression Testing

verifying that previously functioning software still performs correctly after changes.

#### Relational Data Stream Management System (RDSMS)

a table based database design that uses SQL to query and insert data.

#### Remote Procedure Call (RPC)

a protocol that one program can use to trigger a procedure call on another program located on another network.

A web service can be a form of RPC.

#### Repositories, Repository

a central store of data that clients can connect to and share data.

#### Representational State Transfer (REST), RESTful API

a set of architectural design constraints for creating stateless communication between physically separated computers (distributed systems).

REST defines four constraints:

1. Identification of resources.
1. Manipulation of resources.
1. Self-descriptive messages, and
1. Hypermedia as the engine of application state.

REST is primarily used to create stateless web APIs using a client-server architecture. In the interest of simplicity, RESTful systems are often web services that use POST, GET, PUT, DELETE (and other) verbs combined with HTTP-based URLs to create a web API.

See [HTTP Verbs](#http-methods-http-verbs).

#### ReScript, Reason, or BuckleScript

a typed language that compiles to human-readable JavaScript.

Bucklescript was renamed to Reason, which was again renamed to ReScript. ReScript started as a fork of OCaml.

#### Rest Parameters

the rest parameter syntax in JavaScript allows for representing an indefinite number of arguments as an array.

```javascript
// ...args is the rest parameter
function fn(a, b, ...args) {
  console.log(args);
}

fn(1, 2, 3, 4, 5);

// logs [3, 4, 5]
```

#### Retrieval-augmented Generation (RAG)

the process of giving a generative AI access to internal data.

#### Revenue Operations (RevOps)

an organizational framework to combine revenue related activies together.

#### Reverse DNS Lookup, Reverse DNS Resolution (rDNS)

querying the Domain Name System (DNS) to determine the domain name associated with an IP address.

Reverse DNS is the reverse of "forward" DNS, which determines the IP addresses mapped to a domain name.

See [DNS Lookup](#dns-lookup).

#### Reverse Proxy

a server that grabs data from other servers on a private network and forwards the data to the client.

See [forward proxy](#forward-proxy).

#### RHS

refers to the right-hand side of an assignment.

For example, `let a = 10`. The RHS is `10`.

#### Richardson Maturity Model

a grade for how well an API conforms to the constraints of REST.

The better the conformity, the higher the score from 0-3. A score of 3 is for a truly RESTful API.

See [REST](#representational-state-transfer-rest-restful-api).

#### Robbing An Intellectual Bank

taking good ideas from a source that is not you.

#### Rubber Ducking

explaining a problem to a nodding duck to reason through it and possibly answer your question.

#### Ruby

a mostly interpreted, high-level, reflective, OO language that focuses on user productivity and the principle of least astonishment.

The name Ruby was partially a reference to the birthstone of one of the creator's colleagues.

Ruby was designed in 1995 by Yukihiro Matsumoto in Japan. Mr. Matsumoto is also a Mormon, which must be unique in Japan.

#### Run-To-Completion

functions that are executed completely before any other functions are executed.

**[⬆ back to index](#index)**

## S <!-- omit in toc -->

#### Safe Programming Language

a language that does not provide low-level access to memory or CPU for the operating environment.

JavaScript in a web browser is "safe."

#### Salt

in cryptography, an additional piece of data used while hashing to make the digest more secure.

#### Same Origin, Same-Origin, Cross Origin, Cross-Origin

two URLs have the "same origin" if they have the same protocol, domain and port.

Subdomains are not same-origin.

For example, `http://www.example.com:8080` and `https://example.com:80` are not same-origin because they differ in protocol (https), subdomain (www) and port number (80).

See [Same-Site](#same-site-same-site-cross-site-cross-site) and [CORS](#cross-origin-resource-sharing-cors).

#### Same Site, Same-Site, Cross Site, Cross-Site

a website is considered same-site if the portion of the domain name preceding the eTLD is the same. Unlike cross-origin, same-site does not consider the protocol, subdomain, or port number.

For example, `http://www.example.com:8080` and `https://example.com:80` are same-site even though they differ in protocol (https), subdomain (www) and port number (80).

See [Same-Origin](#same-origin-same-origin-cross-origin-cross-origin), [CORS](#cross-origin-resource-sharing-cors), and [Domain Names](#domain-name-structure-generic-top-level-domain-gtld-country-code-top-level-domain-cctld-effective-tlds-etlds-second-level-domain-sld-third-level-domain-subdomain-etld1).

#### Scaffolding

code used during program development that is not part of the final program.

#### Scalability

the measure of the effectiveness of adding resources to a system to handle increased workloads.

See [Vertical Scaling](#vertical-scaling) and [Horizontal Scaling](#horizontal-scaling).

#### Scalar Data

data that holds only one value at a time.

For example, scalar data is strings or numbers but not arrays.

#### Scope

the variables and bindings that are accessible at a particular point in code.

#### Scripting Language

a language designed to control software applications.

JavaScript is a scripting language because it controls the web browser. Often, scripting languages are interpreted rather than compiled.

#### Scrum

scrum is a flavor of Agile software development.

#### Sealed Class

classes that cannot be inherited from or have members added to them.

#### Secure Sockets Layer (SSL)

a protocol for encrypting internet data streams.

SSL has been deprecated in favor of TLS.

See [TLS](#transport-layer-security-tls).

#### Semantic Versioning (semver)

a popular software versioning system used in most open-source projects.

Broadly, the versioning system is `major.minor.patch`. `Major` changes are for incompatible API changes. `Minor` changes add functionality in a backwards-compatible manner. `Patch` changes are for backwards-compatible bug fixes.

Versions can also include an optional pre-release label following a `-` after the patch number and a build number following a `+` after the pre-release label. For example, `1.1.1-unstable+1` indicates that this is a pre-release buld labeled `unstable` with a build number of `1`.

The Node.js implementation of semver also introduces shorthand ranges `~` and `^`. The `~` character defines a range of acceptable versions for patches. `~1.2.3` can be interpreted as `>=1.2.3 & <1.3.0`. The `^` character defines a range of acceptable versions for patches and minor versions. So `^1.2.3` can be interpreted as `>=1.2.3 & <2.0.0`.

#### Sentinel Value, Flag Value

a value that is a condition of termination for an algorithm.

In JavaScript, an example is `-1` for `indexOf`.

#### Sequence

generally, a collection of values where the order is essential.

#### Sequence Diagram

a diagram that depicts control flow as a function of execution time.

#### Sequential Programming

programming line by line without functions.

For example, C64 basic is sequential programming.

#### Serialize, Marshalling

the process of converting data into a form that can be stored or transmitted across a network and used in another computer environment.

Marshalling is a specific type of serialization whose definition depends on the particular context. For example, in some languages, marshalling specifically refers to serialization when sending objects remotely.

Often, serializing data means to encode it as a string for transmission over the internet to a web server.

#### Server Affinity

the ability of a load balancer or router to send a user's request to the same server where their session was initiated.

#### Server-Sent Events (SSEs)

a technique where servers can stream data to clients without the client initiating the request, which is unlike the traditional client-server model.

SSE flips the traditional "pull" web model into a "push" model.

#### Service Discovery Protocol (SDP)

a networking standard for automatically detecting devices and services on a computer network.

#### Service Level Agreement (SLA)

an agreement between a service provider and a client that specifies required service metrics, such as quality, availability, and responsibilities.

#### Service Level Indicator (SLI), SLA Metric.

the measured value of the objective defined in an SLO.

For example, an SLI could be that availability has been 89% for the last 30 days.

See [SLO](#service-level-objective-slo).

#### Service Level Objective (SLO)

a specific metric for a service that is a part of the greater SLA.

SLOs are a means to measure compliance with the SLA. For example, availability of greater than 99% each month would be an SLO.

See [SLA](#service-level-agreement-sla).

#### Service-Oriented Architecture (SOA)

an architectural style that focuses on tightly-defined, discrete services rather than monolithic design.

#### Service Registry

a database with the network locations of available services.

#### Set

generally, a collection of values with no particular order.

#### Shadowing, Variable Shadowing

in JavaScript, refers to a variable in an inner scope that has the same name as a variable in an outer scope and thus controls the name reference.

Shadowing can also refer to overriding in class inheritance.

#### Shallow Copy

copy an object, but do not copy any embedded objects, only copy references to the embedded objects.

#### Shallow Equality

when two variables or objects are pointing to the same thing in memory.

#### Shard, Sharding

a distinct database server instance that holds a horizontal partition of data in a database.

Shards are typically used to spread the workload of a database system.

See [Horizontal Partitioning](#horizontal-partitioning).

#### Shebang

is the characters #! at the beginning of a text file.

A shebang causes Unix-like operating systems to treat such files as executables. The path after the shebang on the same line is the executable to run and the shebang's file contents are passed to the executable. For example, #! /bin/sh would cause the Bourne shell to run.

#### Shim

a small library that transparently intercepts API calls and changes the arguments passed, handles the operation itself, or redirects the operation elsewhere.

Shims are frequently used to handle browser deficiencies.

#### Short-Circuit Evaluation, Short-Circuit Operators

using the logical OR (`||`) to end evaluation of the expression and return.

#### Shoutbox

an internet forum where the most recent comments go on the top rather than a thread.

#### Side Causes, Indirect Inputs

when a function is affected by changes to free variables.

Free variables are _indirect inputs_.

#### Side Effects, Indirect Outputs

when a function call causes an observable effect outside the function.

The observable outside effect being the _indirect output_. The classic example is changing global data in a function call.

#### Signed Cookies

cookies that come with a digest to confirm that the cookie value was not tampered with.

Servers test the signed cookie by combining the cookie value with a secret key, hashing the combined string, and then checking that the resulting digest equals the digest the cookie returned. This process validates that the cookie's value has not changed.

#### Signed Integer

an integer that can have a negative value.

#### Single Page Application (SPA)

web apps that load a single HTML page and dynamically update the page without a full page reload.

#### Single Responsibility Principle

every module or class encapsulates and has responsibility over a single aspect of a program.

See [SOLID](#solid-solid).

#### Sloppy Mode

the default operation mode of JavaScript as opposed to strict mode.

Sloppy mode is an official designation.

#### Slug

a human-readable, unique identifier that identifies a specific resource.

#### Smalltalk

a compiled, object-oriented, dynamically typed, reflective programming language.

Smalltalk programs are usually compiled to bytecode. Smalltalk first appeared in 1972 and was designed at Xerox PARC.

#### Smoke Testing, Confidence Testing, Sanity Testing, Build Verification Test (BVT), Build Acceptance Test

preliminary software testing to uncover simple failures that can cause severe issues.

Smoke tests typically test the most prominent parts of an application.

#### Smug Report

a bug submitted by a person with an exaggerated sense of self-worth.

#### Smurf Naming Convention

when many classes have the same prefix: SmurfView, SmurfModel, SmurfButton, etc.

#### Snake Case

one_two_three

#### Snowflake Server

a server configuration that is difficult to reproduce.

#### Software Accretion

incremental software development.

#### Software Rot, Code Rot

increasing disorder and degradation in software.

#### SOLID, S.O.L.I.D.

a famous mnemonic acronym for design principles intended to make better software.

- [Single responsibility principle](#single-responsibility-principle).
- [Open/closed principle](#openclosed-principle).
- [Liskov substitution principle](#liskovs-substitution-principle).
- [Interface segregation principle](#interface-segregation-principle).
- [Dependency inversion principle](#dependency-inversion-principle).

#### Solution Domain

the domain that concerns solving a problem.

#### Sparse Arrays

arrays with holes and no values.

```javascript
const arr = [, ,];
arr.length == 3;
arr[0] == undefined;
```

#### Sparse Index

regarding databases when an index record is not created for each search-key value.

This type of index consumes less storage than a dense index but is slower.

See [Dense Index](#dense-index).

#### Spec vs Schema

a schema defines the structure and rules of data, while a specification (spec) defines the broader behavior, rules, and interfaces of an entire system, feature, or API.

A schema usually acts as a component inside a larger specification. So for an API, the payload would follow a schema and the overall API would follow a spec.

#### Speech Synthesis Markup Language (SSML)

an XML markup language for text to speech creation.

#### Spooler

the part of the operating system that keeps track of pages as they are waiting to be printed and sends them to the printer when the printer is available.

#### Spread Syntax, Spread Operator

in JavaScript, it allows iterables like arrays, strings, etc., to be expanded in places where zero or more arguments or elements are expected.

Also, the spread operator can spread the properties of one object to a different object.

```javascript
let arr = [1, 2, 3];
let newArr = [...arr, 4, 5, 6]; // spread iterables

console.log(newArr.length); // 6

let obj = { a: 1, b: 2, c: 3 };
let newObj = { ...obj, d: 4 }; // spread properties

console.log(newObj); // { a: 1, b: 2, c: 3, d: 4 }
```

#### Stack

a _last in, first out_ abstract data type that is characterized by push/pop.

Imagine creating a stack with blocks. One adds and removes blocks from the top only: last in, first out.

See [queue](#queue-data-structure).

#### Stack Frame

a frame on the call stack that represents an active function call and its input data.

In JavaScript, stack frames are often named execution contexts.

#### Stack Overflow

a stack overflow occurs when the call stack consumes more memory than is available.

#### Stack Trace, Stack Traceback, Traceback

a report of the active stack frames during the execution of a program.

#### State

all the stored information to which a program can access at a given instant in time.

#### Statement

a legal command that the programming language can understand.

A statement is a command to do something. Typically, it does not return a value in contrast to expressions. Also, unlike expressions, statements can have side effects.

#### Statement Completion Value

in JavaScript, this is what is reported in the console after a statement.

The statement completion value is only accessible via eval calls and can report unintuitive values.

#### Static Binding, Early Binding, Late Binding

bindings in which the methods called on an object are known and fixed at compile time.

See [dynamic binding](#dynamic-binding-late-binding).

#### Static Memory Allocation, Statically Allocated

when memory is allocated for a fixed duration.

#### Static Typing

a type that is checked at compile time.

#### Stochastic Process

a process that has random elements in it.

#### Stream

a flow of data over time.

#### Strict Equality

a comparison where no type conversion on the values is performed before the comparison is made.

In JavaScript, the `===` operator performs strict quality comparisons.

#### Stringly Typed

using an implementation that relies on strings when better options are available.

Stringly typed is a derogatory term.

#### Strong Reference

a strong reference to data prevents data from being removed by the garbage collector.

In JavaScript, references are strong by default.

See [weak reference](#weak-reference).

#### Structured Query Language (SQL), SQL Statements or Commands, SQL Clauses

a standard language used to access and update data in table based databases.

SQL is a declarative language, meaning that it describes what should be done, not how it should be done.

A SQL statement is a primary command used to perform CRUD or authorization commands on the database. For example, "SELECT", "ALTER", "DROP" are all statements. Statements are sometimes referred to as commands.

SQL clauses are instructions used to clarify how statements should behave. Instructions that filter, sort, group, join, or otherwise manipulate the data being retrieved, modified, or manipulated by the SQL statement are clauses. For example, "WHERE", "ORDER BY", "GROUP BY", "JOIN" are all clauses.

Designed in 1974 by Donald D. Chamberlin and Raymond F. Boyce at IBM.

#### StUdLyCaPs

mixed case with no semantic significance with regards to capitalization.

The name derives from the sarcastic implication that it was used by the writer to be cool. For example, "thaTDuDEisCoOL".

#### SWE

a software engineer.

#### Symmetric Key Algorithms, Symmetric Cryptography

an algorithm for cryptography that uses the same key for encryption of plaintext and decryption of ciphertext.

#### Syntactic

relating to syntax.

#### Syntactic Sugar, Sugar

syntax within a programming language that is designed to make things easier to read or to express.

It makes the language "sweeter." The `class` construct in JavaScript is often (incorrectly) deemed to be purely syntactic sugar.

#### Syntax

defines the allowable sequence of characters in code.

#### System Design

the process of designing the architecture, components, interfaces, and data for a system that satisfies end-user requirements.

#### System Under Test (SUT)

refers to a system that is being tested for correct operation.

**[⬆ back to index](#index)**

## T <!-- omit in toc -->

#### Tacit Knowledge

knowledge that is difficult to transfer to another person.

#### Tail Call Optimization (TCO)

JavaScript can optimize code that uses a proper tail call to limit the growth of the call stack.

See [proper tail call](#proper-tail-calls-ptc).

#### Tail Call, Tail Recursion

when a function returns a functional call.

```javascript
function foo() {
  return 10;
}

function bar() {
  // foo() is the tail call
  return foo();
}
```

#### Technical Debt, Design Debt

choosing an easy solution now that will cost reworking time later.

If technical debt is not paid, it can accumulate interest, meaning even more work in the future to fix.

#### Telemetry

the gathering and transmission of application performance data to remote servers for analysis.

#### Temporal Dead Zone, TDZ

in JavaScript, an ES2015 concept that applies to `const` and `let`.

Their declarations still hoist, but they throw a ReferenceError when accessed before being declared, instead of returning undefined as a `var` variable would.

```javascript
// demonstrates that let/const still hoists
let x = "outer scope";

(function () {
  console.log(x); // throws a ReferenceError
  let x = "inner scope";
})();
```

#### Tenured Grad Student

one who has been in graduate school for 10 years because they are a "ten-yeared" student.

Can also refer to a seventh-year student because they have most likely been around longer than any untentured faculty.

#### Ternary Operator, Conditional Operator

an operator that takes three arguments.

#### Test Coverage, Code Coverage

the percentage of the total source code of a program that is executed when a test suite runs.

The percentage of the total program is commonly determined by measuring how many functions are invoked or how many statements are run.

#### Test Driven Development (TDD)

a software development process that can be summed up as writing tests before writing program code, next writing the program code that passes the test, next refactoring as necessary, and then repeating the process.

#### Test Suite

a collection of test cases used to analyze the behavior of a program.

#### Tethering

connecting electronic devices.

#### Thin Client

a computer that connects to another computer and depends heavily on the other computer to function.

The classic client-server model.

#### Third Party Cookie, 3rd Party Cookie

when a site that is not the currently visited site adds a browser cookie.

Third-party cookies are never set by a script included on the page.

For example, when you visit `site.com` but a banner ad for `ads.com` pushes a tracking cookie to you, `ads.com` has pushed a third party cookie to you.

#### this, self, me

a language construct in which the `this` variable represents the context of the function call.

`this` is not lexical, meaning that it is not bound at compile time. Instead, `this` is set at runtime.

#### Thrash, Thrashing

thrashing occurs when a computer is in a constant state of paging.

Thrashing slows down a computer's operation.

#### Thread

the smallest unit of processing that can be scheduled by the operating system.

#### Three-Tier Architecture, 3-Tier Architecture

the most common n-tier architecture:

- Presentation Tier/Layer: the topmost layer that users interact with.
- Application/Business Tier/Layer: processes data per application business rules.
- Data Tier/Layer: exposes data and persistence mechanisms.

See [Two-Tier Architecture](#two-tier-architecture-2-tier-architecture).

#### Throttling

to enforce a maximum number of times that a function can be called over an interval.

As in "execute this function at most once every 100 milliseconds." Throttling is useful to slow down processing to prevent application lockup.

See [debouncing](#debouncing).

#### Throwing An Exception, Raise An Exception

creating an exception object and handing it to the runtime system.

Such exceptions typically propagate upwards if not handled.

#### Thunk

an argumentless function that performs an action when called.

Often, thunks are created via a return from a partially applied function.

```javascript
function setupUIWrite(data) {
  return () => io.write(data);
}

let thunk = setupUIWrite("new data");

thunk();
```

#### Tier

a real, physical computing resource where abstract layers are deployed.

A client-server relationship is a two-tier system.

#### TL; DR;

too long, didn't read.

#### Tokens

the basic elements of a language: words, letters, constants, operators, etc.

#### Top-Down Programming, Stepwise Design, Decomposition

an approach that involves breaking a high-level system into subsystems and then breaking those subsystems into more subsystems and so forth until you reach the basic elements of the system.

#### Tracing

specialized use of logging to record information about a program's execution.

Tracing is logging information for debugging purposes.

#### Train-Case, Kebab-Case, Spinal-Case

writing with hyphens separating words.

#### Train Wrecks

when a series of method calls are chained together.

Train wrecks may violate the law of demeter and are seen by some as an anti-pattern.

For example, `obj.a().b().c()`

#### Tramp Data

data that is passed from the first function to a second function and is not used by the first function.

#### Trampolining

a technique used to limit the growth of the call stack by not making the final continuation call inside the called function, but rather exit and return the continuation call to a trampoline that then loops and invokes the continuations.

Imagine how a recursive function keeps adding to the call stack with each recursive iteration. Because of this, memory consumption can grow out of control. Now, instead of immediately calling the recursive function, return the intent to call the recursive function to a trampoline, which allows the initial function to end, get popped off the call stack, and then the trampoline calls the recursive function. This technique keeps the call stack from growing.

#### Transactions

a block of SQL statements executed together.

Changes are only made at the end after the COMMIT statement. If the COMMIT statement fails to execute, the data is automatically rolled back.

#### Transcompiler, Transpiler, Transpiling

a compiler that converts one language to another when both languages are at approximately the same level of abstraction.

An example would be the TypeScript to JavaScript compiler.

#### Transducer Function, Transducer

a pattern that involves functions that accept a reducer as input and return a different reducer.

Unlike reducers, which cannot be composed because they have an arity of > 1, transducers can be composed because they have an arity of one. The composition of transducers can be useful to only iterate over an iterable once instead of creating intermediate step iterables when, for example, performing multiple mappings or reduce operations.

```javascript
const transducer = (reducer) => {
  return (accumulator, value) => {
    // ...
  };
};
```

#### Transferable Objects

objects that can be transferred from one context to another, but they are available to only a single context at any time.

After transferring, the original object is no longer usable. Data transferred between threads commonly uses transferable objects.

#### Transmission Control Protocol (TCP)

a protocol for data transmission between connected clients and servers.

TCP is reliable because it provides error checking and sends data in the order it was requested. Since TCP is reliable, it is slower than other protocols.

TCP is one of the primary protocols of the internet. SSL/TLS runs on top of TCP.

See [UDP](#user-datagram-protocol-udp).

#### Transport Layer Security (TLS)

the standard protocol for encrypting internet data streams.

#### Tree

a tree is a type of graph data structure that is hierarchical and unidirectional.

Trees have a root value and subtrees of children and are represented as a series of linked nodes. Each node has a value and then pointers to its children. A common example is a binary tree, which is a tree where a parent node has 2 child nodes at most.

#### Troff

a document processing system that has been supplanted by LaTeX.

#### Tuple, Tuple Data Type

an ordered sequence of elements.

A tuple is similar to an array with ordered indices. In Python, they are also immutable. JavaScript does not have tuples.

#### Two-Tier Architecture, 2-Tier Architecture

an n-tier architecture with only a presentation layer and a data layer.

See [Three-Tier Architecture](#three-tier-architecture-3-tier-architecture).

#### TypeError

in JavaScript, the TypeError object represents an error when an operation could not be performed.

Usually, a TypeError is thrown because a value was not of the expected type.

#### TypeScript

a programming language that is a superset of JavaScript that adds static typing and compiles to JavaScript.

TypeScript was developed and is maintained by Microsoft.

#### Typographic Ligatures

when multiple characters combine into a single character.

The ampersand "&" character developed from a Latin ligature in which e and t were combined.

**[⬆ back to index](#index)**

## U <!-- omit in toc -->

#### Unary Function

a function that takes one argument.

#### Unary Operator

an operator that takes a single operand.

Examples: `i+; delete i; typeof i;`.

#### undefined

in JavaScript, this is a type.

Variables that are declared but not assigned to anything are automatically `undefined`.

#### Unhandled Exceptions

an exception that has propagated up through the entire program without being handled and has triggered a runtime error.

#### Unicorny

a feature that is proposed so early in the planning phase that it may as well be imaginary.

#### Unified Modeling Language (UML)

a general-purpose modeling language that provides a standard way to visualize the design of a system.

#### Uniform Resource Identifier (URI)

a named identifier for a resource that does not necessarily indicate how to access the resource.

See [URL](#uniform-resource-location-url).

#### Uniform Resource Location (URL)

a URI that provides the means of accessing the resource.

For example, `https://resource.com/resource` is a URL because it contains the network location that can access the resource. All URLs are URIs, but not all URIs are URLs.

#### Union Data Type

a data type that specifies two or more primitive data types that a variable can reference.

#### Unit Testing

testing each part of the program separately.

Unit tests are typically the most numerous tests for a project.

#### Unsigned Integer

an integer that cannot be negative.

#### Upstream

sending code back to the original developers of the software.

Upstream code is usually a patch or bug fix for the original codebase.

#### User Datagram Protocol (UDP)

a simple, connection-less data transmission protocol that eschews the reliability of TCP for faster transmission speeds.

DNS, DHCP, voice, and video traffic uses UDP.

See [TCP](#transmission-control-protocol-tcp).

#### UTF-8

character encoding that uses 8-bit code units to encode UTF code points.

UTF-8 is a variable-length encoding that uses one to four bytes per character. Approximately 90% of the web uses this encoding.

#### Utility Functions, Utilities

functions that handle common, often reused tasks and usually do not have side effects.

Generally speaking, utility functions are more generalized and less specific than other functions.

**[⬆ back to index](#index)**

## V <!-- omit in toc -->

#### Variable Live Time

the number of lines of code that a variable is used.

Generally, lower variable live time is better.

#### Variable Span, Variable Distance

the number of lines between successive references to the same variable.

Generally, lower variable span is better.

#### Variadic

an operator or function that can take a variable number of arguments.

#### Variadic Function

a function that takes a variable number of arguments.

#### Vector Database

a type of database that stores data as vector embeddings (vectors), which is multi-dimensional data where each dimension represents some attribute of a data object.

Vector databases are good at searching for vectors by similarity and are heavily used in machine learning applications.

#### Vertical Scaling

increasing the capacity of a single server, such as using a more powerful CPU, adding more RAM, or increasing the amount of storage space.

Since it is a single server that is vertically scaled, there is a practical maximum for vertical scaling.

See [horizontal scaling](#horizontal-scaling).

#### Virtual Functions, Virtual Methods

a function or method whose behavior is intended to be redefined in derived classes.

#### Virtual Machine (VM)

software that emulates a computer environment.

#### Virtual Nodes, VNode

breaking up a physical node from a consistent hashing scheme into several additional nodes.

See [Consistent Hashing](#consistent-hashing).

#### Visual Basic, Visual Basic .NET (VB.NET)

a compiled and object-oriented language that supports Microsoft's Component Object Model.

Visual Basic first appeared in 1991 and was designed by Microsoft.

#### Void, Void Type

in JavaScript, the `void` operator evaluates the given expression and returns `undefined`.

In some other languages, like C, when a function returns a void type, it is returning an empty result.

**[⬆ back to index](#index)**

## W <!-- omit in toc -->

#### Waterfall

a sequential and non-iterative process where software development flows down from one level to the next.

A typical waterfall would be Requirements -> Design -> Implementation -> Testing -> Maintenance. Agile is a different approach.

#### Weak Reference

a reference to data that does not protect the data from the garbage collector.

Weak references are not counted by the garbage collector.

#### Web NFC

provides a low-level API that gives websites the ability to read and write to nearby near-field communication (NFC) devices.

#### Web Services

specific functionality offered by a server to connected clients.

#### WebAssembly, Wasm

an assembly-like language that uses a binary format that web browsers can execute.

WebAssembly is intended to be fast.

#### Webhook, Web Callback, HTTP Push API, Reverse APIs

a server to server event notification that is typically accomplished via HTTP POST.

For example, server B asks server A to send a message to `http://serverB.com` whenever Jake posts content. Jake posts content. Server A sends a message to server B. Server B now knows Jake posted content.

#### WebSockets

a full-duplex TCP persistent connection between a client and server.

WebSockets allows the server and client to send data to each other at any time.

#### What You See Is What You Mean (WYSIWYM)

an editor where users edit structured data rather than the visual presentation.

#### White Box Testing

testing both the implementation and functionality of software.

White box testing is considered bad form because the test and implementation are coupled and will need to change together.

See [black box testing](#black-box-testing-specification-based-testing).

#### Why Isn't Sam Coding Anything? (WISCA), Why Isn't Mary Programming? (WIMP)

complaint leveled at programmers when they are working on non-programming tasks.

#### Wicked Problem

a problem that is difficult to solve because of incomplete, contradictory, and changing requirements that are often difficult to recognize.

Solving one aspect of a wicked problem may create other problems.

#### Wide Column Databases, Wide Column Stores

a database that uses tables, rows, and columns but the names and format of the columns can vary from row to row in the same table.

This schema-agnostic approach allows for data to be spread across multiple servers.

#### WISDOM

useful acrostic to effectively communicate ideas to an audience:

- _What_ do you want them to learn?
- What is their _interest_ in what you've got to say?
- How _sophisticated_ are they?
- How much _detail_ do they want?
- Whom do you want to _own_ the information?
- How can you _motivate_ them to listen to you?

#### Write Everything Twice (WET), Waste Everyone's Time (WET)

a tongue-in-cheek way to describe the result of not being DRY.

**[⬆ back to index](#index)**

## X <!-- omit in toc -->

**[⬆ back to index](#index)**

## Y <!-- omit in toc -->

#### Yak Shaving

performing necessary tasks before a project can progress.

Also, yak shaving is used to denote finishing a simple task.

#### YAML (YAML Ain't Markup Language)

a human-readable data serialization language.

It is similar to XML, but it uses a simpler syntax that is easier to read by humans.

```yaml
data: 12345
names:
  name: John Doe
```

#### Yoda Conditions

flipping the typical order of the operands in a comparison.

```javascript
// Normal person: "A Jedi does not crave these things"
if (foo === 10) {
}

// Yoda: "A Jedi craves not these things"
if (10 === foo) {
}
```

#### You Aren't Gonna Need It (YAGNI)

principle that states that functionality should not be added until necessary.

Adding functionality before it is needed runs a high risk of wasted time and money.

**[⬆ back to index](#index)**

## Z <!-- omit in toc -->

**[⬆ back to index](#index)**
