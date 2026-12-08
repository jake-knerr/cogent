# Development Manual <!-- omit in toc -->

One reference for creating software. General rules come first, then the rules for JavaScript and Node, CSS and HTML, and SQL. The code library comes last, since it builds on all of them.

Software terms are defined in the companion [Dictionary](dictionary.md).

## Copyright <!-- omit in toc -->

Jake Knerr ©

## Table of Contents <a id="toc" name="toc"></a> <!-- omit in toc -->

- [General](#general)
- [JavaScript and Node](#javascript-and-node)
- [CSS and HTML (CHESS)](#css-and-html-chess)
- [SQL](#sql)
- [Library](#library)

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

> Why? American English pervades the spelling of fundamental API methods. E.G. CSS's `color`.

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
  // forEach(element => ...) ?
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
- Avoid complex functors/monads because most developers are not familiar with this programming style. At the minimum, add an explanatory comment on how the code works.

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
  - [Asynchronous Code](#asynchronous-code)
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
- [Security](#security)
  - [Rendering](#rendering)
  - [Requests](#requests)
  - [Sessions and Secrets](#sessions-and-secrets)
- [Comments and Documentation](#comments-and-documentation)
  - [Commenting Overview](#commenting-overview)
  - [Implementation Comments](#implementation-comments)
  - [Documentation Comments, JSDoc](#documentation-comments-jsdoc)
  - [Documentation Concepts](#documentation-concepts)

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
| [Units](#end-a-name-with-its-unit-when-the-value-has-one)                                                                                                                                                                                                                                                                                | Unit at the end                                 | `timeoutMS`               |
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

> Remember that readers may not be fluent in English or be immersed in a particular pop culture. Also, do not show off your dictionary/thesaurus skills.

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
let personDetails;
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
// acceptable - virtually everyone knows these abbreviations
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

#### End a name with its unit when the value has one.

Common units are `MS`, `PX`, `Seconds`, and `Bytes`. An abbreviated unit follows the [abbreviation rule](#abbreviations-acronyms-and-initialisms-stay-uppercase-only-at-the-end-of-a-compound-name-anywhere-else-capitalize-them-like-an-ordinary-word), so it stays uppercase at the end.

> Why? A number alone does not say whether it counts milliseconds or seconds, and mixing the two is a common bug.

```javascript
// avoid
const timeout = 500;
const durationMs = 20;

// good
const timeoutMS = 500;
const durationMS = 20;
const createdMS = Date.now();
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
- Data and service functions, in CRUD order, under the [server's technical categories](#prefer-these-technical-categories-for-the-servers-top-level-folders).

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

### Asynchronous Code

#### Prefer `async` functions and `await` over `then` chains and callbacks.

Fall back to `then` or a callback only where `await` is not available. Wrap a callback API in a promise once, then await the wrapper. Node already provides promise versions of many APIs, such as `node:fs/promises` and `node:timers/promises`.

> Why? Awaited code reads top to bottom like synchronous code, and `try` and `catch` handle its errors the same way.

```javascript
// discouraged
function getUserName(id) {
  return getUser(id).then((user) => user.name);
}

// preferred
async function getUserName(id) {
  const user = await getUser(id);

  return user.name;
}
```

#### Start independent work together and await it with `Promise.all`.

Await one step at a time only when a step needs the result of the one before it, or the work must run in order. Use `Promise.allSettled` when one failure should not reject the rest.

> Why? Awaiting independent work in sequence adds the waits together.

```javascript
// avoid
const user = await getUser(id);
const sites = await getSites();

// good
const [user, sites] = await Promise.all([getUser(id), getSites()]);

// avoid - each call waits for the one before it
for (const id of ids) await removeSession(id);

// good
await Promise.all(ids.map((id) => removeSession(id)));
```

#### Await or return every promise. To run work in the background on purpose, mark the call with `void` and handle its errors with `catch`.

> Why? A promise that is neither awaited nor returned rejects with no handler. Its error skips every `try` around the call, and Node exits on an unhandled rejection by default.

```javascript
// avoid
saveDraft(draft);

// good
await saveDraft(draft);

// good - in the background on purpose
void saveDraft(draft).catch(log);
```

#### Inside a `try` block, await a promise before returning it.

> Why? Returning the promise unawaited leaves the `try` block before the promise settles, so the `catch` block never sees its rejection.

```javascript
// avoid
async function findUser(id) {
  try {
    return getUser(id);
  } catch {
    return null;
  }
}

// good
async function findUser(id) {
  try {
    return await getUser(id);
  } catch {
    return null;
  }
}
```

#### Catch errors inside an async function that nothing awaits, such as an event handler or a timer callback.

Express route handlers are the exception: Express 5 passes a rejected promise to the error middleware.

> Why? The code that calls an event handler ignores the promise it returns, so a rejection inside goes unhandled.

```javascript
// avoid
button.addEventListener("click", async () => {
  await saveDraft(draft);
});

// good
button.addEventListener("click", async () => {
  try {
    await saveDraft(draft);
  } catch (error) {
    showError(error);
  }
});
```

#### Avoid top-level `await`, except in an entry file such as `server.js`.

Export a function that performs the asynchronous setup instead, as the [initialization rule](#for-modules-that-require-initialization-and-do-not-export-an-api-or-return-anything-prefer-to-export-a-single-function-that-performs-the-initialization-named-initialize-plus-what-it-initializes) describes.

> Why? Every module that imports a module with top-level `await` waits for it to settle, and nothing at the import says so.

#### (Optional) Consider aborting a request that is no longer wanted with an `AbortController`.

For example, a search can abort the search before it. Pass the controller's `signal` to `fetch`. An aborted request rejects with an `AbortError`, which the caller can ignore.

```javascript
let searchController;

async function search(text) {
  searchController?.abort();
  searchController = new AbortController();

  const url = `/api/search?q=${encodeURIComponent(text)}`;

  return await fetch(url, { signal: searchController.signal });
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

The component system is the exception. Components extend [`Component`](#component-classes), because a class matches the encapsulated nature of a component, a single unit that owns its DOM, state, and lifetime, and because a class makes that structure clear at a glance.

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

#### Prefer these technical categories for the server's top-level folders.

- /clients - the client surfaces, each structured as [the next rule](#structure-a-client-surface-by-technical-category-as-well-with-its-code-in-src) describes.
- /config - configuration for the server's software, such as nginx, MySQL, and Redis.
- /controllers
  - Functions that can accept `req`, `res`, and `next` objects.
  - Prefer thin controllers and put business logic in the services.
  - HTTP request handlers should just concern themselves with HTTP and data shape validation.
  - Responses prefer a JSON response with the following signature: `{ok: boolean, error: string|string[]}`.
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
- /logs - log files, git-ignored.
- /public - the files the web server serves, written by the build and git-ignored.
- /routers - Express routers, which map request paths to controllers.
- /scripts - scripts that are used to build, test, or run tasks for the application.
- /services
  - The business logic of the application. They are the gateway to the data model. Services are "smart" and data models are "dumb", and they provide the data to the controllers.
  - When deciding which service a function belongs to, consider the data. What data is being mutated, created, or read? What service does this data fit into the best?
  - Prefer CRUD functions using the following prefixes: `get`, `add`, `set`, `remove`, defined in this same top-down order.
- /system - scripts that set up and deploy the server.
- /testing
- /types
  - Global types, including types promoted here so consumers have an easy place to find them.
  - Entity types, e.g., `UserEntity`.
  - Constants and enums shared across domains, in files with an `-enums` postfix.
- /utils
  - Pure (purish...) functions and classes that are not specific to your application's business logic.
  - Code that is cross-domain or could become cross-domain.
  - The utilities folder should be a toolbox that you can ideally lift and put in another project with minimal effort.
- /views - templates the server renders, such as EJS pages.
- /workers

#### Structure a client surface by technical category as well, with its code in `/src`.

The entry file, which the build starts from, sits at the surface root. A small surface uses only the categories it needs.

```
/clients
  /spa # surface
    spa-entry.js # entry file
    /src
      /assets
      /components
        /header # a group of related components
          /styles
          header.js
        /styles
        frame.js
      /gateway
      /managers
      /services
```

- /assets - assets that code imports, such as icons.
- /components - one component class per file. A subfolder groups related components, and each folder keeps its components' stylesheets in a `/styles` folder, as [the Library](#keep-a-components-css-in-componentsstyles-and-import-it-at-the-top-of-the-component-file) describes.
- /gateway - the module that sends requests to the server. It reports failed requests to the rest of the surface as dispatcher events.
- /managers
  - Infrastructure, state, and UI shared across the surface, such as the dispatcher, the router, and tooltips.
  - Each manager is [created once](#create-each-manager-once-in-its-own-module-in-the-clients-managers-folder-and-import-that-instance-in-application-code), in its own module.
  - Data and business logic belong in `/services`.
- /services
  - The surface's data and business logic. A service requests its data through the gateway and keeps what it has received.
  - Infrastructure, state, and UI belong in `/managers`.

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

## Security

Treat anything that does not come from the code itself as untrusted: user input, request data, URL parameters, and values read from the database or another service. The SQL part's [placeholder rule](#pass-values-to-a-query-through--placeholders-never-insert-a-value-into-the-query-string) covers SQL injection.

### Rendering

#### Insert untrusted text as text, never as HTML. `fe` parses a string argument as HTML, so pass untrusted text through `textContent`.

The same applies to `innerHTML`, `outerHTML`, and `insertAdjacentHTML`.

> Why? Markup in untrusted text runs as markup, including attributes such as `onerror` that run script. `textContent` always inserts plain text.

```javascript
// avoid
fe("p", comment.body);

// good
fe("p", { textContent: comment.body });
```

#### When untrusted HTML has to be rendered, sanitize it with DOMPurify first.

> Why? Filtering HTML by hand misses cases. DOMPurify is maintained against new ones.

#### Before using an untrusted URL in `href` or `src`, check that its protocol is `http:` or `https:`.

> Why? A `javascript:` URL runs script when the link is followed.

```javascript
// good
const url = new URL(input, location.origin);

if (url.protocol === "https:" || url.protocol === "http:")
  linkDOM.href = url.href;
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Requests

#### Validate every request on the server, even when the client already validated it.

[Validators](#prefer-these-technical-categories-for-the-servers-top-level-folders) check the shape of the data before it reaches the services.

> Why? Anyone can send a request without the client. Validation on the client is for the user's convenience; validation on the server is for safety.

#### Authorize each request against the data it touches, not only against the session.

Signing in proves who the user is, not that the user may read or change a particular row.

```javascript
// avoid - any signed-in user can remove any issue
await removeIssue(req.body.issueID);

// good
await removeIssue(req.body.issueID, req.session.userID);
```

#### Change state only in `POST`, `PUT`, `PATCH`, and `DELETE` requests, never in `GET`.

> Why? Links, images, prefetching, and crawlers all send `GET` requests, so a `GET` must be safe to send at any time.

#### Accept state-changing requests only as JSON, and reject other content types.

A route that has to accept a form or a file upload checks that the `Origin` header matches the site instead.

> Why? Another site can submit a form to your server without the browser checking first. A JSON request from another site makes the browser ask the server, and the browser stops the request when the server does not allow that site.

#### Send the client a general error message, and log the details on the server.

> Why? Stack traces and database errors tell an attacker how the server is built.

```javascript
// avoid
res.status(500).json({ ok: false, error: error.stack });

// good
res.status(500).json({ ok: false, error: "Something went wrong." });
```

**[⬆ JavaScript and Node](#javascript-and-node)**

---

### Sessions and Secrets

#### Keep sessions in cookies marked `HttpOnly`, `Secure`, and `SameSite=Strict`.

> Why? `HttpOnly` hides the cookie from script, including injected script. `Secure` keeps it off unencrypted connections. `SameSite=Strict` keeps other sites from sending it with their requests.

#### Keep secrets out of the repository and out of client code.

Secrets include credentials, API keys, and signing keys. Load them from environment variables, set from a git-ignored `.env` file in `/config`.

> Why? A secret stays in the git history after it is deleted, and anyone can read the code sent to a browser.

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
  - [Accessibility](#accessibility)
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
| Component          | A set of style rules applied together to content through its defining rule. In Cogent, the stylesheet half of a component that has styles.                                       |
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

Fallbacks include `alt` attributes, captions, and any content that will be displayed if the media is not supported by the client.

> Why? Fallbacks are necessary for accessibility.

```html
<!-- discouraged -->
<img src="red-balloon.jpg" />

<!-- preferred -->
<img src="red-balloon.jpg" alt="Red Balloon" />
```

**[⬆ CSS and HTML (CHESS)](#css-and-html-chess)**

---

### Accessibility

These rules also apply to markup that components build with `fe`.

#### Prefer a native element over an ARIA role.

> Why? A native element brings its keyboard behavior, focus, and meaning with it. An ARIA role only announces them; the rest is left to the code.

```html
<!-- discouraged -->
<div role="button" tabindex="0">Save</div>

<!-- preferred -->
<button>Save</button>
```

#### For a widget with no native element, such as a tooltip, menu, or tab list, follow its pattern in the [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/patterns/).

Each pattern gives the roles, states, keyboard interaction, and focus handling for the widget. This manual does not restate them.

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

For example, `class TitleBar` becomes `.title-bar`. A component with no subclass, such as part of a host page, takes a name in natural word order, as one would say it.

A subclass of a component that has a stylesheet of its own is a [composite](#components---composites), and the composite rule names it: a descriptive name followed by the base component's name. Name the subclass so it matches, such as `class NavListItem extends ListItem` for `.nav-list-item.list-item`. A subclass of a class with no stylesheet, such as `Component`, `Popup`, or `View`, is an ordinary component.

> Why? With one name for both halves of the component, each is easy to find from the other.

```javascript
export class TitleBar extends Component {}

// a composite, since Button has a stylesheet
export class FancyButton extends Button {}
```

```css
.title-bar {
}

.fancy-button.button {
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

In Cogent, a composite is a subclass of the composed component's class. The base class applies the composed component's class, and the subclass adds its own, as [Component Classes](#a-subclass-of-a-styled-component-adds-its-composite-class-to-the-root) describes. A composite of a composite adds one more name in front: `.section-nav-list-item.nav-list-item.list-item`.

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

# SQL

SQL lives in the [data layer](#prefer-these-technical-categories-for-the-servers-top-level-folders): data functions are the only code that queries the database. These rules cover SQL in `.sql` files and in query strings in JavaScript. Prettier does not format SQL, so its layout is kept by hand. The examples are MySQL.

- [SQL Terms](#sql-terms)
- [Database Naming](#database-naming)
- [Schema](#schema)
- [Queries](#queries)
- [SQL Formatting](#sql-formatting)

**[⬆ Table of Contents](#toc)**

---

## SQL Terms

The formatting rules use these terms. The [Dictionary](dictionary.md#structured-query-language-sql-sql-statements-or-commands-sql-clauses) has more on SQL.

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

## Schema

#### Declare columns `NOT NULL` unless a missing value means something.

> Why? Code that reads a column that cannot be null needs no null checks.

#### Type a nullable column as `type|null` on its entity, and write `null` to it, never `undefined`.

> Why? The driver returns a SQL `NULL` as `null`, so writing `null` keeps both directions the same. mysql2's `execute` also throws on an `undefined` value.

```javascript
// good
/**
 * @typedef {Object} UserEntity
 * @prop {number} id pk
 * @prop {string|null} promoCode
 */
```

#### Write each schema change as a `.sql` file named for what it changes, and start the file with a comment that explains why.

```sql
-- good
-- add-user-created-indexes.sql

-- The users overview counts stars and votes with userID = ? AND createdMS >= ?.
-- Neither table had an index leading (userID, createdMS).

ALTER TABLE stars_user_history
  ADD INDEX idx_user_created (userID, createdMS);

ALTER TABLE votes_user_history
  ADD INDEX idx_user_created (userID, createdMS);
```

#### Make each schema change work with the code that is already running: add first, deploy the code, then remove.

Add a column as nullable or with a default, deploy the code that uses it, and drop an old column only once no running code reads it.

> Why? The schema and the code do not change at the same moment. A change that the running code cannot handle breaks the site until the deploy finishes.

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

#### Run statements that must succeed or fail together in a transaction, through one helper that commits, rolls back on an error, and releases the connection.

> Why? Without a transaction, a failure partway through leaves the data half changed. A helper makes forgetting the rollback or the release impossible.

```javascript
// good
export async function deleteIssue(issueID) {
  await withTransaction(async (conn) => {
    await conn.execute("DELETE FROM issues_notes WHERE issueID = ?", [issueID]);
    await conn.execute("DELETE FROM issues WHERE id = ?", [issueID]);
  });
}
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

# Library

The library is Cogent's code: components, managers, utilities, and the build plugins they rely on. It follows the rest of this manual, and its stylesheets follow [CHESS](#css-and-html-chess). This part explains how the pieces work together, the rules for building on them, and what a host project must provide. The source files document each class and function in detail.

- [How the Pieces Fit](#how-the-pieces-fit)
- [Application](#application)
- [Building DOM with `fe`](#building-dom-with-fe)
- [Component Classes](#component-classes)
- [Component Lifetime](#component-lifetime)
- [Events](#events-1)
- [Shared Managers](#shared-managers)
- [Views and Modals](#views-and-modals)
- [Component Catalog](#component-catalog)
- [The Build](#the-build)
  - [Scoped Classes](#scoped-classes)
  - [Rollup Configuration](#rollup-configuration)
- [Host Contract](#host-contract)
- [Type Checking](#type-checking)
- [Claude Setup](#claude-setup)

**[⬆ Table of Contents](#toc)**

---

## How the Pieces Fit

A Cogent client is a tree of components under one application.

| Piece         | What it is                                                                                                                  |
| ------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `Application` | The root component. It wraps `<html>`, builds the document's layers, mounts the managers, and renders the interface.        |
| `Component`   | The base class. A component wraps one root element and owns the interior it builds inside it.                               |
| `fe`          | The function that builds DOM: elements, attributes, listeners, and children, components included.                           |
| `app`         | The host object in `host/app.js`. Library code reaches the managers and the popup layer through it.                         |
| Managers      | Shared services, created once and mounted on `app`: the dispatcher, the router, the tooltips, and the media signals.        |
| Catalog       | Ready-made components, such as `Button`, `List`, `Modal`, and `ViewStack`. See the [Component Catalog](#component-catalog). |
| Build plugins | Rollup plugins that resolve the class markers and bundle the stylesheets. See [The Build](#the-build).                      |

The document has two layers inside `<body>`. The static layer holds the interface. The popup layer above it holds tooltips, dropdowns, and modals, and while a modal is open the static layer is inert.

**[⬆ Library](#library)**

---

## Application

#### Subclass `Application`, and start it with `create()`, never `new`.

`create` constructs the application, runs `setup`, closes `app` to further mounting, and then runs `render`. The constructor throws when it is called any other way.

`<html>` is the application's root. It carries the `application` class and is a query container named `application`, so any rule can respond to the window's width with `@container application (width < 640px) {}`.

```javascript
// spa-entry.js
export function start() {
  SpaApplication.create();
}
```

#### Mount the managers in `setup`, with one call to the `mount` function it receives. Build the interface in `render`.

The dispatcher is required, and `create` throws without it. The router, the tooltips, and the media signals are optional; when `setup` mounts no media signals, `create` mounts a default instance. `render` receives the static layer to build into.

```javascript
// good
export class SpaApplication extends Application {
  setup(mount) {
    mount({ dispatcher, router, tooltips, mediaSignals });
  }

  render(dom) {
    fe(dom, new Frame());
  }
}
```

**[⬆ Library](#library)**

---

## Building DOM with `fe`

`fe(parent, ...args)` builds an element, or fills an existing one, and returns it.

The parent is one of:

- a spec string: a tag with an optional id and classes, such as `"button#save.:::button:::"`;
- a string of HTML with a single root;
- an element.

Each argument after the parent is handled by its type:

| Argument                                                        | Effect                                                           |
| --------------------------------------------------------------- | ---------------------------------------------------------------- |
| A node                                                          | Inserted.                                                        |
| A component                                                     | Mounted with its `appendTo`.                                     |
| `"beforebegin"`, `"afterbegin"`, `"beforeend"`, or `"afterend"` | Sets where the next argument goes. The default is `"beforeend"`. |
| Any other string                                                | Parsed as HTML and inserted.                                     |
| A function                                                      | Called with the element.                                         |
| An object                                                       | Applied as props, described below.                               |
| A falsy value                                                   | Skipped, so `isOpen && child` works.                             |

An object of props is applied key by key:

- `on` maps event names to listeners.
- `addClass` adds a class name or an array of them. A falsy name is skipped, so `[isGhost && ":::ghost--button:::"]` adds the class only when `isGhost` is true.
- `style` appends CSS text to the element's inline style.
- A key that names a method of the element calls it, with the value as the argument or an array's items as the arguments.
- A key that names another property of the element sets it. An object value, such as one for `dataset`, is merged into the property.
- Any other key sets an attribute. A value of `null` or `undefined` removes the attribute.

```javascript
const saveDOM = fe(
  "button.:::save__toolbar:::",
  { type: "button", "aria-label": "Save", on: { click: onSave } },
  iconSVG,
);
```

#### Build DOM with `fe` rather than `document.createElement` or `innerHTML`.

> Why? One call builds an element with its attributes, listeners, and children, and it mounts a component the same way it inserts a node.

#### Pass a string argument to `fe` only for markup written in the code, such as an SVG icon. Pass text through `textContent`.

`fe` parses a string argument as HTML. See the [security rule](#insert-untrusted-text-as-text-never-as-html-fe-parses-a-string-argument-as-html-so-pass-untrusted-text-through-textcontent).

```javascript
// avoid
fe("span.:::label__badge:::", label);

// good
fe("span.:::label__badge:::", { textContent: label });
```

**[⬆ Library](#library)**

---

## Component Classes

#### Subclass `Component` for anything with behavior or a lifetime. Use `fe` alone for markup that has neither.

#### Pass the component's root element to `super`, built with `fe`.

Children the class keeps in fields can be built as locals before `super` and stored after it, or built after `super` with `fe(this.dom, ...)`.

```javascript
export class Frame extends Component {
  #rail;

  constructor() {
    const rail = new Rail();

    super(fe("div.:::frame:::", new Header(), rail));

    this.#rail = rail;
  }
}
```

#### Take the component's own options in a props object, and pass the rest to `fe` for the root.

Type the parameter as `ComponentProps` combined with the component's own props type.

> Why? A caller can set attributes, classes, and listeners on the root without the component listing each one.

```javascript
/** @import { ComponentProps } from "#lib/cogent/utils/fe.js" */

/**
 * @typedef {Object} BadgeProps
 * @prop {string} [label]
 */

export class Badge extends Component {
  /**
   * @param {ComponentProps & BadgeProps} [props]
   */
  constructor({ label, ...props } = {}) {
    super(fe("span.:::badge:::", props));

    if (label) this.setLabel(label);
  }
}
```

#### Build a component's interior with `fe(this.dom, ...)` from inside the class.

`fe` throws when a component is passed as the parent, so code outside a component cannot build inside it.

#### Take content in as a parameter rather than reaching into another component to place it.

The stylesheet keeps the same boundary: an outer component changes an inner one only through its [API](#a-components-api-is-its-defining-rule-its-documented-states-and-its-custom-properties).

#### Reach another component through its public surface, never through its DOM.

A component's root is its public face, and its interior is private. The public surface acts on the root: `classList`, `disabled`, `inert`, `isConnected`, `offsetHeight`, `offsetWidth`, `addEventListener`, `removeEventListener`, `appendTo`, `remove`, `blur`, `focus`, `contains`, `comparePosition`, `getAttribute`, `setAttribute`, `removeAttribute`, `getBoundingClientRect`, `matches`, `setTooltip`, `destroyed`, and `destroy`. `dom` is `@protected`, so the type checker refuses it outside the class.

#### `components/component.js` is the source of truth for what a component's boundary permits.

Add a member to the public surface when something needs one rather than in advance. Treat a call to `unsafeDOM` as something to justify.

#### Change a component through methods named `set` plus what they change, and return `this` from them.

> Why? Returning `this` lets a caller chain the calls, such as `new Button().setLabel("Save").setTooltip(tip)`.

#### Name a component's own handler methods `on` and `off` plus the change, such as `onSelectedChange` and `offSelectedChange`.

Keep the handlers in a `Set`, so adding the same handler twice keeps one.

#### Show a state with a state class on the root, together with any ARIA attribute that states the same thing.

```javascript
// good
class Button extends Component {
  #writeSelected(selected) {
    this.setAttribute("aria-pressed", selected ? "true" : "false");
    this.classList?.toggle(":::selected--button:::", selected);
  }
}
```

#### Anything that lives above the application, such as a tooltip, a toast, or a dialog, extends `Popup`.

`show` puts a popup in the popup layer. `hide` takes it out and keeps it for showing again. `destroy` removes it for good.

> Why? Mounting and unmounting then go through the application's popup layer instead of the document.

#### A subclass of a styled component adds its composite class to the root.

Pass it through `addClass` in the props given to `super`, or add it with `classList` after `super`. The composite rule in [CHESS](#name-a-component-after-its-component-subclass-in-kebab-case) gives the name.

```javascript
// good
export class NavListItem extends ListItem {
  constructor(data, list) {
    super(data, list);

    this.classList?.add(":::nav-list-item:::");
  }
}
```

#### Keep a component's CSS in `components/styles` and import it at the top of the component file.

A component with no styles of its own has no stylesheet, as `Component`, `Popup`, and `View` do.

**[⬆ Library](#library)**

---

## Component Lifetime

`destroy` releases what the library knows about. It destroys every component nested inside the root, detaches the component from the dispatcher, which ends its `watch` subscriptions, removes its tooltip and its resize handler, and removes the root.

#### Event handlers are arrow-function class fields.

> Why? The reference stays stable, so the handler can be removed again.

```javascript
class Menu extends Component {
  #onKeydown = (event) => {};
}
```

#### Add listeners on the document or the window when they start mattering, and remove them when they stop, rather than for the life of the component.

#### An override of `destroy` ends with `super.destroy()`.

The override releases what the base does not: timers, animations in flight, listeners on anything outside the component's own root, and components it holds outside its root, such as a modal it opened.

> Why? Forgetting the call leaks everything the base would have released, including the walk that destroys nested components.

#### Clear fields that hold nodes or components only when the component can be destroyed while something outside may still hold it.

A popup qualifies, as does a child destroyed while its parent lives on, like a list row. A component that lives exactly as long as its owner, like a view, can skip it.

#### Work still in flight when a component is destroyed checks `destroyed` when it lands, rather than counting on cleared fields.

Work that newer work can overtake, such as a navigation followed quickly by another, is dropped the same way: count the requests, and compare the count when the work lands.

```javascript
class Frame extends Component {
  #showCount = 0;
  #view;

  async #showSubject(state) {
    const count = ++this.#showCount;
    const data = await this.#view.load(state);

    if (this.destroyed || count !== this.#showCount) return;

    this.#view.render(data);
  }
}
```

**[⬆ Library](#library)**

---

## Events

The dispatcher, `ComponentDispatcher`, carries events that the whole application hears, such as a navigation or a failed request. It calls the attached handlers in document order, parents before children. A component's own `on` methods carry events that only its owner hears.

#### Attach a component's dispatcher handler with `attach(this, handler)`, and switch on `event.type` inside it.

`destroy` detaches the handler, so a component does not detach it itself.

```javascript
// good
dispatcher.attach(this, (event) => {
  switch (event.type) {
    case "gateway:response-error":
      this.#onGatewayError(event);

      break;
  }
});
```

#### Name a dispatcher event type `domain:event`, in kebab-case, such as `router:navigate` or `media-signals:change`. Define the types in an enum.

```javascript
// good
export const MediaSignalEventTypes = /** @type {const} */ ({
  CHANGE: "media-signals:change",
});
```

#### Type the application's dispatcher with the union of the events it carries.

`app.dispatcher` is typed loosely, so application code imports its own instance.

```javascript
// managers/dispatcher.js

/** @typedef {GatewayEvents|RouterNavigateEvent<RouteState>} SpaEvents */

/** @type {ComponentDispatcher<SpaEvents>} */
export const dispatcher = new ComponentDispatcher();
```

**[⬆ Library](#library)**

---

## Shared Managers

| Manager               | What it does                                                                                                                                                                                                                                                                                                                      |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ComponentDispatcher` | Carries application-wide events to components. Required.                                                                                                                                                                                                                                                                          |
| `Router`              | Reads the URL into a state object with `parseUrlState`, and writes state back with `buildStateURL`. `router.state` is the current state, `navigate(state, "push"\|"replace")` changes it, and `watch(this, onState)` follows it.                                                                                                  |
| `MediaSignals`        | Signals named media queries: as a class on `<html>`, such as `.__dark`, for [signal opt-ins](#signals), and in JavaScript through `matches(name)` and `watch(this, name, onChange)`. Built in are `dark`, `light`, `mouse`, `narrow`, and `reduced-motion`. `pin` holds a signal on or off, for a setting such as a chosen theme. |
| `TooltipManager`      | Shows the one shared tooltip. A component asks for it with `setTooltip({ primaryText })`.                                                                                                                                                                                                                                         |

#### Create each manager once, in its own module in the client's `/managers` folder, and import that instance in application code.

> Why? The imported instance keeps its full type, such as `Router<RouteState>`, which `app` does not.

```javascript
// managers/tooltips.js
export const tooltips = new TooltipManager();
```

#### Reach a shared manager through `app` in `/host` only in library code, or when a component has no wiring site.

`app` is annotated loosely on purpose, since the library never needs an application's own types.

#### Follow a manager's state with `watch(this, ...)`, so the subscription ends when the component is destroyed.

```javascript
// good
mediaSignals.watch(this, "narrow", this.#onNarrowChange);
router.watch(this, this.#showState);
```

**[⬆ Library](#library)**

---

## Views and Modals

#### Subclass `View` for a screen that a `ViewStack` shows. Start fetching in `load`, and draw in `render`.

`load` runs as soon as a route asks for the view, before it shows, and returns the data or a promise for it. `render` draws the data once it arrives. Wait on the `entered` promise it receives before animating anything inside the view.

```javascript
/** @extends {View<RouteState, SubjectData>} */
export class SubjectView extends View {
  #overview = new SubjectOverview();

  load(state) {
    return getSubjectData(state.subjectSlug);
  }

  render(data, { entered }) {
    this.#overview.setData(data);
  }
}
```

#### Open a modal with `show()`, and give it an `ariaLabel`.

A modal is destroyed when it closes, unless `destroyOnClose` is `false`. Open modals stack, and the newest takes all input. Escape and a click outside close a modal unless `dismissible` is `false`. With `autoHistory`, the browser's back button closes it.

```javascript
// good
this.picker = new Modal({
  ariaLabel: "Subjects",
  content: subjectsPicker,
  onDestroy: () => (this.picker = undefined),
}).show();
```

**[⬆ Library](#library)**

---

## Component Catalog

Check the catalog before building a component; extend one that is close.

| Component        | What it is                                                                                                   |
| ---------------- | ------------------------------------------------------------------------------------------------------------ |
| `Button`         | A button with an optional icon and label, and an optional selected state.                                    |
| `DrawerModal`    | A modal panel held against one side of the viewport at full height.                                          |
| `DropdownButton` | A button that shows the selected option and opens the options in a modal list.                               |
| `List`           | An accessible list of flat or tree data, built on the ARIA disclosure pattern.                               |
| `ListItem`       | One row of a `List`, and the base class for every row type.                                                  |
| `Modal`          | A popup that takes all input while open, closes with Escape or a click outside, and can add a history entry. |
| `Popup`          | The base class for anything in the popup layer.                                                              |
| `SplitPane`      | A primary pane between two optional asides. An aside without room moves into a drawer until there is room.   |
| `TabBar`         | A row of tabs that scrolls sideways once it outgrows its width.                                              |
| `TitleBar`       | A mobile-style bar across the top of a panel, with optional back and close buttons.                          |
| `Tooltip`        | The one shared tooltip, which the `TooltipManager` positions.                                                |
| `View`           | A screen that a `ViewStack` shows, with `load` and `render`.                                                 |
| `ViewStack`      | Shows one view at a time, runs each view's `load` and `render`, and animates between views.                  |

**[⬆ Library](#library)**

---

## The Build

Cogent builds with [Rollup](https://rollupjs.org). Each client surface is one entry in the project's `rollup.config.js`, and each entry emits one JavaScript bundle and one stylesheet. Cogent provides three Rollup plugins in `build/plugins`. The project adds the standard plugins it needs, such as `@rollup/plugin-node-resolve`, `@rollup/plugin-replace`, and `@rollup/plugin-terser`.

| Plugin                           | File                       | What it does                                                                                                                                             |
| -------------------------------- | -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `createScopedClassRewritePlugin` | `rollup-scoped-classes.js` | Turns each `:::name:::` marker into a class name in the JavaScript, in templates rendered at build time, and, through the CSS plugin, in the stylesheet. |
| `createCssPlugin`                | `rollup-css.js`            | Collects every stylesheet the bundle imports and emits them as one stylesheet, scoped and minified with lightningcss.                                    |
| `watchStatic`                    | `rollup-watch-static.js`   | Adds directories to Rollup's watch, such as templates that no module imports.                                                                            |

`NODE_ENV` sets the mode. In production, each marked name becomes a short generated name, and the stylesheet is minified. In development, the build only strips the colons, so devtools show each name as written.

The CSS plugin joins the stylesheets in import order, walking the imports depth first from the entry file. The first module to import a stylesheet decides its place, so a subclass's stylesheet can land ahead of its base's. A [composite](#components---composites) wins on specificity, never on order.

**[⬆ Library](#library)**

---

### Scoped Classes

A marker opts a class name into scoping. Before any module is transformed, the scoped-class plugin reads every `.js`, `.ejs`, and `.html` file under its `sources`, plus Cogent's own `components`, `host`, and `managers` directories, and gives each marked name a generated one. It also reads each `.css` file there, so that no generated name matches a class a stylesheet writes by hand. Then it rewrites the markers in every JavaScript module in the bundle, dependencies included, and the CSS plugin asks it for the new name of each class in each selector. A class without a marker keeps its name.

> Why markers rather than CSS Modules? CSS Modules give JavaScript an object of names, such as `styles.tooltip`. `fe` takes selector strings, such as `fe("div.:::tooltip:::")`, and a marker fits inside one.

A production build warns when a marked class appears in no stylesheet in the bundle. Usually the stylesheet is not imported from anywhere the entry reaches, or the marker is misspelled or left over. Cogent's own classes never trigger the warning.

#### Mark class names with the scoped marker in JavaScript, and write them as plain classes in the stylesheet.

The root class tracks the JavaScript class name, as [CHESS](#name-a-component-after-its-component-subclass-in-kebab-case) describes. Named fragments and states are marked the same way.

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

#### Write each scoped marker whole, as one literal in the source.

> Why? The build finds markers by scanning the text of `.js`, `.ejs`, and `.html` files, so a name assembled at runtime is never rewritten.

```javascript
// avoid
this.classList.add(`:::${state}--button:::`);

// good
this.classList.add(":::selected--button:::");
```

#### Write markers only in files the build processes: modules in the bundle and templates rendered at build time.

A template the server renders on each request is never rewritten, so a marker in it reaches the browser as `:::name:::`. Such a template uses plain class names.

**[⬆ Library](#library)**

---

### Rollup Configuration

Each surface is one entry, with its own scoped-class plugin and its own CSS plugin.

```javascript
// rollup.config.js
import { nodeResolve } from "@rollup/plugin-node-resolve";
import replace from "@rollup/plugin-replace";
import terser from "@rollup/plugin-terser";

import { createCssPlugin } from "#lib/cogent/build/plugins/rollup-css.js";
import { createScopedClassRewritePlugin } from "#lib/cogent/build/plugins/rollup-scoped-classes.js";

const isProduction = process.env.NODE_ENV === "production";

const scopedClasses = createScopedClassRewritePlugin({
  sources: ["./clients/spa"],
});

export default [
  {
    input: "./clients/spa/spa-entry.js",
    output: {
      dir: "./public/assets/bundles",
      entryFileNames: "spa-[hash].js",
      assetFileNames: "[name]-[hash][extname]",
      format: "es",
      sourcemap: !isProduction,
      plugins: isProduction ? [terser()] : [],
    },
    plugins: [
      replace({
        preventAssignment: true,
        values: { __DEV__: JSON.stringify(!isProduction) },
      }),
      nodeResolve({ browser: true }),
      scopedClasses,
      createCssPlugin({
        extract: "spa.css",
        scopeClassName: scopedClasses.getScopedNameHandler(),
      }),
    ],
  },
];
```

#### List every directory of the surface that writes markers in the scoped-class plugin's `sources`.

Leave out Cogent's own folder. The plugin adds Cogent's `components`, `host`, and `managers` directories itself, and Cogent's build plugins write markers in their doc comments.

> Why? Every generated name is assigned before the first stylesheet is compiled. A marked name found later, outside `sources`, keeps its original name in the JavaScript and the stylesheet, and the build warns about it.

#### Pass the scoped-class plugin's `getScopedNameHandler()` to the surface's CSS plugin as `scopeClassName`.

> Why? The handler is the only link between the two halves of the rename. Without it, the JavaScript gets the generated names while the stylesheet keeps the originals, and no rule matches. The build warns when that happens.

#### Rewrite the markers in templates rendered at build time with the function that `onClassMapReady` receives.

The plugin transforms JavaScript modules only. `onClassMapReady` runs once every name is assigned and before any module is transformed, and it receives a function that rewrites the markers in a string.

```javascript
const scopedClasses = createScopedClassRewritePlugin({
  sources: ["./clients/sites"],
  onClassMapReady: (rewrite) => renderStaticSites({ transformHtml: rewrite }),
});
```

#### Leave the CSS plugin's `targets` unset unless the project supports browsers without native CSS nesting.

> Why? With `targets`, lightningcss flattens nested selectors, which grows the stylesheet by about a third. Without them, modern syntax ships as written, and the stylesheet needs Chrome 112, Firefox 117, Safari 17.2, or later.

#### In development, add template directories to Rollup's watch with `watchStatic`.

> Why? Rollup watches only the modules in the bundle, so an edit to a template that no module imports would not trigger a rebuild.

```javascript
// one entry's plugins
const plugins = [
  isProduction ? null : watchStatic({ dirs: ["./clients/sites"] }),
  nodeResolve({ browser: true }),
];
```

**[⬆ Library](#library)**

---

## Host Contract

Three things the library needs from whatever project embeds it. None can be enforced, and two of them fail quietly rather than loudly, which is why they are written down here instead of left to be discovered.

**`__DEV__`, from the build.** Several client modules branch on it at runtime to warn that a caller has violated an invariant. They expect the bundler to substitute a literal for the name, through @rollup/plugin-replace or an equivalent, as the [Rollup configuration](#rollup-configuration) shows.

**`:::name:::` CSS class markers, from the build.** Components write their class names as `:::modal:::` rather than `modal`, and a scoped-class rewrite turns each into a real name in the JavaScript and the stylesheets at once. `build/plugins/rollup-scoped-classes.js` is that rewrite, and the build has to install it, as [The Build](#the-build) describes.

**Managers, at runtime.** `host/app.js` holds what the library reaches for where it has no wiring site. The application fills it in `setup`, as [Application](#application) describes.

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
