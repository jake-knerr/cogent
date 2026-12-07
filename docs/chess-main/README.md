# CHESS <!-- omit in toc -->

_CSS and HTML Encompassing Style System_ (CHESS) is a set of style and design rules for frontend component-based web development.

The goals of CHESS include:

- Facilitate component-based development.
- Provide a complete solution without requiring style preprocessors, JavaScript, compilation, or a frontend framework.
- Create universal formatting standards.
- Be easy to learn and be easy to use.
- Create predictable CSS specificity.
- Enforce consistency.

  _This document focuses on more than merely aesthetic issues like formatting. It also provides design guidance — styling with a purpose._

## Copyright <!-- omit in toc -->

Jake Knerr © Ardisia Labs LLC

---

## Table of Contents <a id="toc" name="toc"></a> <!-- omit in toc -->

- [Why develop CHESS? Why not use a pre-existing solution?](#why-develop-chess-why-not-use-a-pre-existing-solution)
- [Document Structure](#document-structure)
- [CHESS at a Glance](#chess-at-a-glance)
- [Glossary](#glossary)
- [Code Analyzers](#code-analyzers)
  - [Prettier](#prettier)
  - [Linters](#linters)
- [Shared Rules for both CSS and HTML](#shared-rules-for-both-css-and-html)
  - [Formatting](#formatting)
  - [Filenames](#filenames)
  - [Character Encoding](#character-encoding)
  - [Comments](#comments)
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
- [Epilogue](#epilogue)

---

## Why develop CHESS? Why not use a pre-existing solution?

When developing a naming/design system, one has to decide if the system will emphasize writing CSS classes, classes in HTML, styles, or a combination of these priorities. For example, Tailwind maximizes writing classes directly in HTML but minimizes the creation of custom CSS classes and styling.

```html
<!-- Tailwind example - lots of predefined classes in HTML -->
<input
  class="bg-gray-50 border-gray-300 focus:ring-3 focus:ring-blue-300 h-4 w-4 rounded"
/>
```

BEM maximizes writing custom CSS classes and styles, and BEM also requires writing lots of classes in HTML. BEM avoids specificity conflict but at the cost of creating significant overhead for developers.

```html
<!-- BEM example - lots of custom CSS classes and lots of classes in HTML -->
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

CHESS aims for a compromise between these different priorities.

Also, most CSS/HTML systems avoid the CSS cascade entirely. The downsides of avoiding all style cascading are that (1) developers must constantly create names for classes (naming is hard), and (2) writing components with repeating elements (like a list) is very clunky because each repeated element requires custom classes. CHESS embraces the idea that the CSS cascade can make life easier and development faster.

Finally, some CSS/HTML systems do not focus on "components." A component is a bundle of styles and HTML nodes that are applied together in a web document. CHESS fully embraces the concept of components and componentizing a web document.

## Document Structure

This guide can roughly be broken up into two parts: (1) a series of style rules that are generally aimed at consistency and formatting, and (2) a design system for component-based development.

Feel free to jump ahead to the part of the guide focused on component-based development [here](#components).

## CHESS at a Glance

**Naming**

| Kind                      | Pattern                                | Example                       |
| ------------------------- | -------------------------------------- | ----------------------------- |
| Component                 | `.(component)`                         | `.button`                     |
| Named fragment            | `.(fragment)__(component)`             | `.icon__button`               |
| State                     | `.(state)--(component)`                | `.selected--button`           |
| Composite                 | `.(composite)-(component).(component)` | `.fancy-button.button`        |
| Signal                    | `.__(signal)`                          | `.__dark-theme`               |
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

`@layer reset, globals, library;` Application components, themes, and overrides stay unlayered.

**Key rules**

- One component per element. A composite counts as one.
- Globals use only type and universal selectors; anything more goes inside `:where()`.
- Fragments select child content through the cascade. Use a named fragment only when the cascade cannot reach it.
- States live in `&&` blocks.
- An outer component places an inner component. Anything else goes through the inner component's API, and nothing reaches inside it.
- Overrides come after the rules they override, within the same layer.

**[⬆ Table of Contents](#toc)**

---

## Glossary

| Term               | Meaning                                                                                                        |
| ------------------ | -------------------------------------------------------------------------------------------------------------- |
| API                | A component's defining rule, documented states, and custom properties: the parts other code may use.           |
| Child content      | Everything inside a component's root element. The inside of an inner component belongs to the inner component. |
| Component          | A set of style rules applied together to content through its defining rule.                                    |
| Component name     | The unique class name of a component's defining rule, e.g. `button`.                                           |
| Composed component | The component a composite builds on.                                                                           |
| Composite          | A component that builds on a composed component. Both classes are applied: `.fancy-button.button`.             |
| Defining rule      | A component's class selector rule, applied to its root element.                                                |
| Extension          | A rule in an outer component that styles an inner component's root element.                                    |
| Fragment           | A rule that styles a component's child content.                                                                |
| Global             | A rule that styles elements across the document with type or universal selectors.                              |
| Inner component    | A component whose root element sits in another component's child content.                                      |
| Layer              | A cascade layer (`@layer`): `reset`, `globals`, or a library's own layer.                                      |
| Named fragment     | A fragment selected by a `(fragment)__(component)` class.                                                      |
| Outer component    | A component that contains an inner component.                                                                  |
| Override           | A rule that changes another rule's styles by using the same selectors.                                         |
| Reset              | A global that evens out inconsistent browser defaults.                                                         |
| Root element       | The element a component's defining rule is applied to.                                                         |
| Signal             | A `.__(signal-name)` class, typically on `<html>`, that rules can opt into.                                    |
| Signal opt-in      | A rule in a component that changes its styles while a signal is present: `.__dark-theme & {}`.                 |
| State              | A rule for styling that changes at runtime or with configuration, defined in a `&&` block.                     |

**[⬆ Table of Contents](#toc)**

---

## Code Analyzers

### Prettier

#### Use Prettier.

This guide does not restate formatting rules that Prettier already enforces.

> Why Prettier? The Prettier website puts it best: "By far the biggest reason for adopting Prettier is to stop all the on-going debates over styles. It is generally accepted that having a common style guide is valuable for a project and team but getting there is a very painful and unrewarding process. People get very emotional around particular ways of writing code and nobody likes spending time writing and receiving nits.<br><br>So why choose the 'Prettier style guide' over any other random style guide? Because Prettier is the only 'style guide' that is fully automatic. Even if Prettier does not format all code 100% the way you'd like, it's worth the "sacrifice" given the unique benefits of Prettier, don't you think?"

#### Use Prettier's default configuration.

> Why? The default configuration is reasonable and the easiest to set up.

### Linters

#### (Optional) Consider using HTML and CSS linters to catch code quality warnings and errors. Leave formatting to Prettier.

Linters can help enforce conventions and consistency. However, if you do decide to use a linter, don't let it boss you around because sometimes otherwise good conventions should be violated.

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

**[⬆ Table of Contents](#toc)**

---

### Filenames

#### Use the proper file extension for each file type.

- HTML files — extension is .html
- CSS files — extension is .css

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
toggleButton.css
toggle_button.css

# good
index.html
page-summary.html
toggle-button.css
```

**[⬆ Table of Contents](#toc)**

---

### Character Encoding

#### Use UTF-8.

- HTML files — include the `<meta charset="utf-8">` meta element.
- CSS files — nothing is required because UTF-8 is assumed.

> Why UTF-8? Because it is compatible with ASCII, compact, and fully supports Unicode.

#### Prefer using Unicode characters instead of escape sequences.

If an escape sequence is required, leave a comment describing the character.

> Why? Escape sequences are less clear than the actual character.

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

**[⬆ Table of Contents](#toc)**

---

### Comments

In this section, _code_ refers to HTML markup and CSS code.

#### Use comments to provide context and documentation for the code.

> Why? Comments are an excellent way to break up code sections into discrete parts and provide guidance to other developers in understanding complex or unintuitive code.

#### Write comments using a natural language.

> Why? Comments complement code; they do not restate code. Since code uses a non-natural language, comments use a natural language to avoid merely repeating the code.

#### Unless an exception is clearly stated in this guide, prefer to write comments:

- **In lowercase only.**
- **Use punctuation only when necessary for clarity.**
- **Sentence fragments are permissible if the meaning of the fragment is clear.**
- **Separate sentences and sentence fragments with semicolons.**

This rule only applies if it makes sense with regard to one's natural language. This author intends no English language chauvinism.

> Why simplify grammar? Simplifying grammar frees developers from many grammatical debates and decisions. Also, grammatical simplification means that a developer does not have to drift as far from the coding mindset when writing a comment as one would if formal grammar was required. In other words, thinking about formal grammar can throw one's mind out of a coding groove.

```css
/* discouraged */
/* 
  The CSS rule below adds a red outline to a document HTML node. Also, this 
  rule is not required for Electron apps.
*/
.red-outline {
}

/* preferred */
/* adds a red outline; not required for electron apps */
.red-outline {
}
```

```html
<!-- discouraged -->
<!-- The DIV below is used to indicate the author of the article herein. -->
<div>By Jake</div>

<!-- preferred -->
<!-- author -->
<div>By Jake</div>
```

#### Do not be afraid to use technical terms in comments.

Use a vocabulary that is understood by the intended audience.

```css
/* fixing ancient ie — web developers know what ie is referring to */
.ie-fix {
}
```

#### Choose a style guide to resolve any natural language style questions.

Also, if one's natural language has different national varieties, pick one to resolve differences between them. For example, if using English, decide to use American English, British English, Canadian English, or any other national variety to resolve differences.

For example, Wikipedia's style guide for English is here: [Wikipedia:Manual of Style [English]](https://en.wikipedia.org/wiki/Wikipedia:Manual_of_Style)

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
- **For comments that overflow the line width, break after the last word that fits on the line, and continue on the next line.**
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

#### Place comments immediately above the subject of the comments.

Also, prefer to not place comments on lines that also contain code. In other words, prefer comments on their own line.

> Why immediately above the subject? This convention makes it clear to what code a comment refers to.

> Why discourage comments inline with code? Because comments and code mixed within a single line are a distraction that hurts code comprehension.

```css
/* avoid */

/* simple red class */

.red {
  color: red;
}

/* good */

/* simple red class */
.red {
  color: red;
}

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

```html
<!-- avoid -->

<!-- author byline -->

<div>
  <div class="author">Jake</div>
</div>

<!-- good -->

<!-- author byline -->
<div>
  <div class="author">Jake</div>
</div>
```

#### Place an empty line above a comment unless it's on the first line of a block.

> Why prefer an empty line? Without a blank line, code becomes cramped.

```css
/* avoid */

.button {
  color: blue;
  /* my favorite font */
  font: Arial;
}
/* error class */
.error {
  color: red;
}

/* good */

.button {
  color: blue;

  /* my favorite font */
  font: Arial;
}

/* error class */
.error {
  color: red;
}
```

```html
<!-- avoid -->

<div></div>
<!-- below is for buttons -->
<div class="button"></div>

<!-- good -->

<div></div>

<!-- below is for buttons -->
<div class="button"></div>
```

#### Use a _TODO_ comment to signify follow-up work.

> Why? _TODO_ is the most common convention for action comments.

```css
/* TODO add hover transitions */
.button {
}
```

```html
<!-- TODO add a logo -->
<div></div>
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

**[⬆ Table of Contents](#toc)**

---

### General Design

#### Prefer valid HTML and CSS.

Exceptions to valid CSS and HTML are very narrowly prescribed.

> Why? Valid code can be expected to work correctly across clients and is easier to maintain.

#### (Optional) Consider HTML and CSS validators to check for validity.

For example, https://validator.w3.org/ (HTML) and https://jigsaw.w3.org/css-validator/ (CSS).

**[⬆ Table of Contents](#toc)**

---

## HTML

### HTML Formatting

#### Rules for how to arrange multiple values:

- **When a node has multiple attributes, arrange them in any order.**
- **When an attribute has multiple values, prefer to arrange them in any order.**

These are defaults. Other rules in this document may specify more specific attribute ordering.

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
- **Prefer placing inline elements (inline as defined by HTML) on the same line as their parent element if everything fits within the column width.**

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

**[⬆ Table of Contents](#toc)**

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

**[⬆ Table of Contents](#toc)**

---

## CSS

### CSS Suggested Review

Since one of CHESS's primary motivations is managing CSS specificity, it is recommended that readers possess a firm grasp of how [CSS specificity is resolved and calculated](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity).

**[⬆ Table of Contents](#toc)**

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

**[⬆ Table of Contents](#toc)**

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

#### Prefer to use `REM` for font sizes (or anything that should scale with fonts) and use `px` for everything else.

Sometimes, it may be useful to use `REM` for styles that are related to displayed text. For example, the padding around text may be specified in `REM` units.

Do not change the browser's default `font-size`.

> Why? This way, users can change the font size of your document without affecting the layout.

```css
/* avoid */
html,
body {
  font-size: 16px;
}

/* good */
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

**[⬆ Table of Contents](#toc)**

---

### Rule Order

#### Rules can be defined in any order in the stylesheets.

In other words, different rules for fonts, themes, globals, components, etc. can be added to the document in any order. CHESS makes it so their order does not matter: its specificity rules handle this within a layer, and [cascade layers](#layers) handle it between library and application code.

There are two exceptions. The `@layer` statement that sets the layer order comes before every other rule. And `overrides` must be declared after the rules they override in the same layer. `Overrides` are discussed later in this document.

Also, components can be defined anywhere, but a component's styles must be defined together (more later).

> Why? When building an application it can be difficult to completely control the order of style rules. This is especially true when multiple developers are working on the same project. CHESS makes it so the order of rules does not matter.

#### Prefer to declare fonts, globals, and theme rules early in your stylesheets.

The more global a rule is, the earlier it should be declared in the document. For example, fonts are typically used by many components, so they should be declared early in the document. However, this is not required.

**[⬆ Table of Contents](#toc)**

---

### Layers

#### Use cascade layers to separate library code from application code: `@layer reset, globals, library;`

Each layer has one job. Layers listed later win over layers listed earlier, and unlayered styles win over all of them.

| Layer       | Contains                                                         |
| ----------- | ---------------------------------------------------------------- |
| `reset`     | Reset rules, from libraries or the application.                  |
| `globals`   | All other globals: library globals, then application globals.    |
| `library`   | Library components and themes. Name the layer after the library. |
| (unlayered) | Application components, themes, and overrides.                   |

Library code always goes in a layer. Application code never does, apart from its reset and globals. When a document uses several libraries, give each one its own layer after `globals`, e.g. `@layer reset, globals, charts, forms;`.

> Why put library code in a layer? Unlayered styles beat layered styles regardless of specificity or order. Application code can therefore override a library with ordinary selectors, placed anywhere, without matching the library's selectors. This includes theme variables: an application's `:root` variables replace a library's.

> Why put application globals in a layer too? An unlayered global would beat every layered rule, including library components. An application's `button { border-radius: 0 }` would override a library's `.button { border-radius: 6px }`. In the `globals` layer, below the library, globals stay low-priority defaults. `:where()` cannot fix this: layer order is decided before specificity.

> Why is `reset` below `globals`? Globals often adjust what a reset sets, such as heading sizes. With resets in a lower layer, globals win without depending on file order.

#### Declare the layer order once, at the top of the first stylesheet that loads.

Repeating the same statement in another file is harmless, so a library may declare it too.

> Why first? Layers are ordered by where they first appear. A layer block that loads before the statement would fix the order by accident.

```css
/* first line of the first stylesheet */
@layer reset, globals, library;
```

#### Give layered rules files of their own, one layer per file, and wrap each file's contents in a single `@layer` block.

In particular, globals live in their own file, apart from components. Importing a file into a layer with `@import url("globals.css") layer(globals);` also works, but a wrapped file keeps its layer when a bundler inlines it.

> Why? The file says which layer its rules belong to. An application can also leave out a library's reset or globals by not loading the file.

```css
/* library/reset.css */
@layer reset {
  :where(*, ::before, ::after) {
    box-sizing: border-box;
    margin: 0;
  }
}

/* library/globals.css */
@layer globals {
  * {
    &:where(:focus-visible) {
      outline: 2px solid;
    }
  }
}

/* library/button.css */
@layer library {
  .button {
    border-radius: 6px;
  }
}

/* app/globals.css - loaded after library/globals.css */
@layer globals {
  button {
    border: 0;
  }
}

/* app/card.css - unlayered; beats every layer */
.card {
  > .button {
    border-radius: 0;
  }
}
```

#### Within the `globals` layer, load library globals before application globals.

Globals in the same layer are settled by specificity, then order. An application global that changes a library global is an [override](#overrides), so it comes after the rule it changes.

**[⬆ Table of Contents](#toc)**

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

**[⬆ Table of Contents](#toc)**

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

More on [signals](#signals) later in this document.

```css
/* default theme */
:root {
  --accent-color: red;

  /* dark theme */
  &.__dark-theme {
    --accent-color: blue;
  }
}
```

```html
<html class="__dark-theme">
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

**[⬆ Table of Contents](#toc)**

---

### Signals

**.\_\_(signal-name)**<br>
Example: `.__dark-theme`

#### Signals:

- **Signals are classes that can be used to add or override styles in any other style rule.**
- **Signals are typically added to the `<html>` element, so they reach the whole document. They can be added to any element, and then affect only the content inside that element.**
- **Signals are named by prefixing a double underscore (\_\_) to a descriptive name. Signals use kebab-case to separate words.**

A component opts into a signal with `.__(signal-name) &`, which matches when the signal is on any ancestor of the component's root element.

Signals do not break encapsulation of style rules because signals are opt-in. Style rules must be designed to use signals. In other words, signals do not directly provide styles.

> Why use signals? Because a signal can be added once in the document and trigger style changes anywhere in the document. Sometimes, adding states for all style changes either does not work or is unwieldy. A good example is themes. If every component needed states to accommodate every theme, the document would be unmanageable.

> Why are they called signals? Because they _signal_ to other style rules that they should change their styles. Think of the document CSS system being a large observer pattern and signals are events.

```css
/* theme example */
:root {
  &.__dark-theme {
    /* overriding theme variables */
    --background-color: black;
  }
}

/* component example */
.button {
  .__dark-theme & {
    /* overriding component styles */
    color: white;
  }
}
```

```html
<html class="__dark-theme">
  <button class="button"></button>
</html>
```

**[⬆ Table of Contents](#toc)**

---

### Globals

This section contains style rules that are applied to elements across the entire document. This includes _reset_ rules.

Resets live in the `reset` layer and all other globals in the `globals` layer, each in their own files, apart from components. See [Layers](#layers).

#### A global style rule, or _global_ has the specificity of a simple selector:

- **A [universal](https://developer.mozilla.org/en-US/docs/Web/CSS/Universal_selectors) selector; or**
- **A [type](https://developer.mozilla.org/en-US/docs/Web/CSS/Type_selectors) selector.**

**Global styles are applied to elements across the entire document.**

A global is not intended to be applied to specific content that will definitely only appear once in the application. When creating styling intended for such content, use components, which are detailed later in the section titled "Components."

Globals are useful to prevent declaring the same styles repeatedly and for repeated default styling.

> Why only permit type or universal selectors in globals? Globals are document-wide defaults, so they should stay simple and easy to override. Their layer already puts them beneath every component. Low specificity also keeps conflicts between globals easy to predict, and keeps them from looking like components.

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

> Why? Global rules can be useful to prevent redefining the same styles over and over, but their specificity must remain low so that other globals in the same layer, such as an application global refining a library global, can predictably override them.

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

**[⬆ Table of Contents](#toc)**

---

### Components

**.(component)**<br>
Example: `.button`

This section is typically the most substantial portion of an application's styles.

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

> Why the name _component_? CHESS's concept of components is well suited for documents built using a view-component-based design since each view-component object can be coupled with a CHESS component to encapsulate styling.

#### Components consist of many types of style rules:

- **The defining rule.**
- **Component fragments, which apply default styling to child content.**
- **Component signal opt-ins.**
- **Component states, which apply dynamic styling to content.**
- **Component extensions, which apply styling to inner components.**
- **Component media and container queries.**

These types will be described later in this document.

#### Typical specificity of a component's rules:

| Rule          | Example                           | Specificity |
| ------------- | --------------------------------- | ----------- |
| Global        | `button`                          | (0,0,1)     |
| Defining rule | `.button`                         | (0,1,0)     |
| Fragment      | `.button > span`                  | (0,1,1)     |
| Signal opt-in | `.__dark-theme .button`           | (0,2,0)     |
| State         | `.button.button.selected--button` | (0,3,0)     |

Each rule beats the ones above it. This ladder is what makes CHESS's specificity predictable. Fragments that stack several classes or pseudo-classes can climb past a signal opt-in or state, which is one more reason to keep fragment selectors simple. Globals also sit in a lower [layer](#layers), so they lose to every component whatever their specificity.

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

#### When a component mirrors a JavaScript class, prefer the class name in kebab-case for the component name.

For example, `class RedButton` becomes `.red-button`. Otherwise, write the name in natural word order, as one would say it.

> Why? With one name for both halves of the component, each is easy to find from the other.

```js
export class RedButton {}
```

```css
.red-button {
}
```

#### A component's _API_ is its defining rule, its documented states, and its custom properties.

Outer components and the application change an inner component only through its API: they apply its states or set its custom properties. Beyond that, an outer component's extensions should mostly just place the inner component (see [Components - Extensions](#components---extensions)). Document the states and custom properties a component offers.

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

#### (Optional) Consider adding a namespace prefix to a component's class names to help avoid style collisions with other components, libraries, and any other styling present in the document.

Namespacing via a prefix is particularly useful for component libraries since the styles in a library may be used across large numbers of documents.

```css
/* no namespace prefix */
.button {
}

/* namespace prefix b- — risk of style collisions has been reduced */
.b-button {
}
```

#### (Optional) Consider creating a file for each component.

> Why? Putting each component in a separate file is an excellent way to emphasize how components are isolated and decoupled.

**[⬆ Table of Contents](#toc)**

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

> Why use a named fragment? Sometimes, it may not be possible or convenient to select sub-structure using child selectors. A named fragment could ease `querySelector` difficulties.

```html
<button class="button">
  <span class="icon__button"><svg></svg></span>
</button>
```

```css
.button {
  /* named fragment */
  .icon__button {
  }
}
```

#### Named fragments can use additional selectors to select the child content.

In this way, a named fragment is a type of sub-component.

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
  /* avoid - fragments defined out of order */
  span:last-child {
  }

  span:first-child {
  }
}

/* good - fragments defined in the same order they appear in the html */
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

> Why? The element would take rules from two components through two class selectors, which reads like two components applied to one element. The specificity also collides: the named fragment `.card .actions__card` and the inner component's signal opt-in `.__dark-theme .button` are both (0,2,0), so file order would decide which wins.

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

**[⬆ Table of Contents](#toc)**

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
  .__dark-theme & {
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

**[⬆ Table of Contents](#toc)**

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

**[⬆ Table of Contents](#toc)**

---

### Components - Composites

**.(composite-component)-(composed-component)**<br>
Example: `.toggle-button.button`

#### A "composite component" — or simply "composite" — inherits the styling of the component being composed (known as the composed component or the composed component).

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

**[⬆ Table of Contents](#toc)**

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

> Why? An extension can tie with the inner component's own signal opt-ins. `.card .button` and `.__dark-theme .button` are both (0,2,0), so which one wins would depend on file order. An inner component rarely sets its own placement, so placement leaves nothing to tie with. Its API, by contrast, is built to be changed from outside.

```css
.card {
  > .button {
    /* good - uses the button's API */
    --button-bg: #fff;

    /* good - placement */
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

**[⬆ Table of Contents](#toc)**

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

#### Mobile-first or desktop-first is each application's decision. Whichever it chooses, write a component's break-points in the order they build on each other.

Mobile-first starts from the narrowest layout and adds break-points in ascending `min-width` order. Desktop-first starts from the widest layout and adds them in descending `max-width` order. Media and container queries work the same way. Choose one direction for the whole application.

Common break-points are `640px` `768px` `1024px` `1280px` and `1440px`.

> Why order them? Several break-points can match at once, and when they set the same property, the last one in the source wins. Writing them in the direction they build keeps the closest match last.

```css
/* mobile-first - ascending min-width */
.button {
  && {
    &:focus {
    }
  }

  /* after all other component rules, define break-points */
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

**[⬆ Table of Contents](#toc)**

---

### Components - Documenting Components

#### Be wary of documentation. Documentation of a component can easily become stale and out of date.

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

**[⬆ Table of Contents](#toc)**

---

### Overrides

These rules are designed to add styles or change style properties that other rules define. They `override` those rules.

#### Overrides use the same selectors as the rule they are overriding and apply new styles by either overriding existing styles or adding new ones.

Overrides can change the styling of any other rules: globals, components, and everything else are available for overriding. Overrides can also be used to theme an application.

> When are overrides appropriate? When one cannot change the HTML or CSS for a document or library, creating new components is not an option, or you are building an SPA that requires it. In such a case, overrides are the only way to change the styling of the document. Library code with hard-coded HTML and CSS is a good use case for when overrides are appropriate.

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

#### Overrides of library code can be defined anywhere.

Library code lives in a layer and application code does not, so an application's override wins wherever it appears. Still use the same selectors as the library rule, so a reader can see what is being overridden.

```css
/* library/button.css */
@layer library {
  .button {
    color: red;
  }
}

/* app/overrides.css - unlayered; wins no matter which file loads first */
.button {
  color: blue;
}
```

#### Overrides in the same layer as the rules they override are defined after them.

For example, an application global that changes a library global (both in the `globals` layer), or application code that changes other application code. These are the only rules where order matters.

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

**[⬆ Table of Contents](#toc)**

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

**[⬆ Table of Contents](#toc)**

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

### Comparison to BEM

Prominent differences between CHESS and BEM:

- BEM frowns on resets.
- BEM discourages elements, attribute selectors, and global selectors.
- BEM leads to larger style sheets due to its more atomic naming schema.

Initially, CHESS used the BEM terms _block_ and _element_. Ultimately, CHESS dropped these terms because they were confusing since block and element already have special meaning in CSS, HTML, and JavaScript. See block ([HTML](https://developer.mozilla.org/en-US/docs/Web/HTML/Block-level_elements), [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/Syntax#CSS_declaration_blocks), [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/block)) and element ([HTML](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)).

### Comparison to Tailwind

Tailwind is a utility-first paradigm that eschews component-based design.

I like Tailwind, and I understand the motivation. However, I prefer thinking of documents as being composed of composable blocks rather than building up structure with loads of small classes — especially for SPA projects.

**[⬆ Table of Contents](#toc)**

---

## Epilogue

Perhaps the single most crucial point to take from any style guide is to be consistent. When an abrupt style change occurs, it can cause a cognitive break that throws a developer out of their groove. Try to be consistent!

I hope you found this guide to be helpful. Even if you do not agree with a single statement contained herein, I am willing to bet it got the juices flowing.

Thanks for reading!

\- Jake Knerr

**[⬆ Table of Contents](#toc)**

---
