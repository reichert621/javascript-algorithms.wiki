## General Questions:

#### What did you learn yesterday/this week?
I've been interested in Haskell, Clojure, Elm (functional programming languages in general).

#### What excites or interests you about coding?
I love solving problems, both in the form of new features and existing bugs or technical debt. I find writing beautiful, elegant, modular code immensely satisfying.

#### What is a recent technical challenge you experienced and how did you solve it?
I recently was struggling to learn Elm, so I forced myself to build my personal website with it.

#### What UI, Security, Performance, SEO, Maintainability or Technology considerations do you make while building a web application or site?
* UI - (explain)
* Security - (explain)
* Performance - (explain)
* SEO - (explain)
* Maintainability - (explain)
* Other - (explain)

#### Talk about your preferred development environment.
I mainly use OSX, iTerm, Sublime Text, and Chrome Dev Tools

#### Which version control systems are you familiar with?
Git.

#### Can you describe your workflow when you create a web page?
Start with `index.html`, then...

#### If you have 5 different stylesheets, how would you best integrate them into the site?
Import them into a single file, concatenate and minify.

#### Can you describe the difference between progressive enhancement and graceful degradation?
* Progressive Enhancement - (explain)
* Graceful Degradation - (explain)

#### How would you optimize a website's assets/resources?
Concatenate, minify, and uglify CSS/JS; Load CSS before JS; Caching; (More please!)

#### How many resources will a browser download from a given domain at a time? What are the exceptions?
http://stackoverflow.com/a/7456934

#### Name 3 ways to decrease page load (perceived or actual load time).
* Minimize assets, decrease the number of HTTP requests for files - (explain)
* G-zipping - (explain)
* Optimize your images - (explain)
* Resource prefetching - (explain)
* Show a spinner/loader icon

#### If you jumped on a project and they used tabs and you used spaces, what would you do?
- Suggest the project utilize something like EditorConfig
- Conform to the conventions (stay consistent)
- issue :retab! command

#### Describe how you would create a simple slideshow page.
TODO (link to JS Fiddle or Codepen)

#### If you could master one technology this year, what would it be?
* Languages: Haskell, Elm, or Clojure
* Technologies: Redux, Immutable, React, Relay, GraphQL

#### Explain the importance of standards and standards bodies.
The relevance of web standards is most obvious when considering the emergence of new technologies. Where are these new tools going to belong? How do we structure them? What are they here for? The use of standards automatically makes every page you build genuinely cross-browser and cross-platform. 

With the use of web standards, web designers, developers, and engineers will be able to achieve a more stable web despite the ongoing introduction of new hardware and software. With the use of standards, both development and maintenance time become reduced as a result of faster debugging and troubleshooting when it comes to handling the code we create. 

Standards allow backwards compatibility and validation since they are written to be compliant with older browser versions. This compliant code can be validated through a validation service which makes the developer’s work a lot easier resulting in less production time. In addition to the previously mentioned benefits, the use of standards can also increase search engine success while also allowing for the certainty of graceful degradation.

#### What is Flash of Unstyled Content? How do you avoid FOUC?
It is caused when content is loaded before styles are applied to the content. It happens when style tags are placed after other content, or applied asynchronously by scripts.

To avoid FOUC, the styles should be placed so that they can be loaded and applied before the HTML elements. The easiest way to do this is to place them in the `<head>`, and avoid applying styles by scripts in the initial load.

#### Explain what ARIA and screenreaders are, and how to make a website accessible.
Accessible Rich Internet Applications (ARIA) defines ways to make Web content and Web applications (especially those developed with Ajax and JavaScript) more accessible to people with disabilities.

A screen reader is a software application that attempts to identify and interpret what is being displayed on the screen (or, more accurately, sent to standard output, whether a video monitor is present or not).

#### Explain some of the pros and cons for CSS animations versus JavaScript animations.
See https://developers.google.com/web/fundamentals/design-and-ui/animations/css-vs-javascript?hl=en

#### What does CORS stand for and what issue does it address?
CORS stands for Cross Origin Resource Sharing and is used to get around the browsers same-origin policy. For security purposes, a browser won't load requests for resources to other domains when those requests are initiated by scripts. CORS gets around this issue by supplying a special header that specifies which domains may make XMLHttpRequests for its resources.

## HTML Questions:

#### What does a `doctype` do?

It specifies which markup standard the page is using. With the information, the browser determines how to render the page according to the page's source code.

The tag is an instruction to the web browser about what version of HTML the page is written in. It can trigger quirks mode, or strict mode.

#### What's the difference between full standards mode, almost standards mode and quirks mode?
They are modes used by browser rendering engines. In the standards mode, the engine will render a page as HTML and CSS specifications specify. The quirks mode is to render legacy pages written before these standards are fixed. The legacy pages contain non-standard behaviors emulated in old browsers such as Internet Explorer 5 or Navigator 4.

We can enforce browsers to use standards mode with a `<!DOCTYPE html>` tag.

#### What's the difference between HTML and XHTML?
* HTML:
  * Start tags are not required for every element.
  * End tags are not required for every element.
  * Only void elements such as `br`, `img`, and `link` may be “self-closed” with `/>`.
  * Tags and attributes are case-insensitive.
  * Attributes do not need to be quoted.
  * Some attributes may be empty (such as checked and disabled).
  * Special characters, or entities, do not have to be escaped.
  * The document must include an HTML5 `DOCTYPE`

* XHTML:
  * All elements must have a start tag.
  * Non-void elements with a start tag must have an end tag (`p` and `li`, for example).
  * Any element may be “self-closed” using `/>`.
  * Tags and attributes are case sensitive, typically lowercase.
  * Attribute values must be enclosed in quotes.
  * Empty attributes are forbidden (checked must instead be `checked="checked"` or `checked="true"`).
  * Special characters must be escaped using character entities.

#### Are there any problems with serving pages as `application/xhtml+xml`?
IE < 8 will show a download dialog for the pages, instead of rendering them properly.

#### How do you serve a page with content in multiple languages?
Use `lang` (or `xml:lang` for XHTML) in tags. Also metadata and Content-Language HTTP header can be used.

#### What kind of things must you be wary of when design or developing for multilingual sites?
* `hreflang` attr in link
* `dir` attr indicating language direction, such as `rtl`
* `<meta charset='UTF-8'>`
* `font-size` for `:lang({ language_code })` selectors in CSS
* difference in word length for each language

#### What are `data-` attributes good for?
Storing data in HTML for DOM parsing, or other ways of keeping track of information.

#### Consider HTML5 as an open web platform. What are the building blocks of HTML5?
The main building blocks are centered on HTML 5, CSS3, Javascript and SVG. Where HTML is a language to define the mark-up of a document (titles, headers, body, footer, tables, input forms etc.), CSS is a language to define style (formatting, colors, shades and the like). Javascript is a programming/scripting language and SVG is a language for creating 2D scalable vector graphics and images.

#### Describe the difference between a `cookie`, `sessionStorage` and `localStorage`.
* `cookie`:
  * Max size of 4093 bytes
  * Can set expiration date
  * Sent on every request
* `sessionStorage`:
  * Max size of 2.5MBs+ depending on browser
  * Stored in browser and not sent with every request
  * If you close a tab using `sessionStorage`, open a new tab, or exit the browser - you'll lose that specific `sessionStorage` data.
* `localStorage`:
  * Max size of 2.5MBs+ depending on browser
  * Stored in browser and not sent with every request
  * Will persist if browser/tabs are closed.

#### Describe the difference between `<script>`, `<script async>` and `<script defer>`.
A regular `<script>` tag will block rendering of the page, and the page will not continue to load until the script finishes.

`<script async>` will run the script asynchronously, meaning that it will not block rendering, but will run as soon as the script is available. This is usually intended for CDN files, or other such files, which do not change the page structure.

`<script defer>` will defer the script to run after the page is done parsing and before an `onload` event.

#### Why is it generally a good idea to position CSS `<link>`s between `<head></head>` and JS `<script>`s just before `</body>`? Do you know any exceptions?
You usually put the `<link>` tags in between the `<head>` to prevent Flash of Unstyled Content which gives the user something to look at while the rest of the page is being parsed.

Since JS blocks rendering by default, and the DOM (Document Object Model) and CSSOM (CSS Object Model) construction can be also be delayed, it is usually best to keep scripts at the bottom of the page.

Exceptions are if you grab the scripts asynchronously, or at least defer them to the end of the page.

#### What is progressive rendering?
Progressive rendering is chunking the HTML into separate bits and loading each block as it's finished. Usually, the backend code loads the HTML at once, but if you flush after finishing one part of the structure, it can be rendered immediately to the page.

This can be done asynchronously with different components being loaded as they finish. There's new features which can be used with [Web Components](http://www.html5rocks.com/en/tutorials/webcomponents/imports/) making it more standard. Another interesting article on this is from eBay with [Async Fragments](http://www.ebaytechblog.com/2014/12/08/async-fragments-rediscovering-progressive-html-rendering-with-marko/).

#### Have you used different HTML templating languages before?
Yes, I've used SLIM, EJS, Jade.

## CSS Questions:

#### What is the difference between classes and IDs in CSS?
IDs are unique, while classes are not. Each element can have only one ID, and each page can have only one element with that ID. IDs can also be used in URLs in a "hash value", which causes the browser to attempt to find the element on the page with that ID.

#### What's the difference between "resetting" and "normalizing" CSS? Which would you choose, and why?
Normalizing creates a set of default styles in order to make webpages look consistently "good" across browsers. Resetting basically strips styling from elements so you have more control over the styling of everything. I would tend to choose normalizing over resetting, but it really depends.

#### Describe Floats and how they work.
Float is a CSS positioning property. Elements are floated horizontally, this means that an element can only be floated `left` or `right`, not up or down.

A floated element will move as far to the left or right as it can. Usually this means all the way to the left or right of the containing element. The elements after the floating element will flow around it. The elements before the floating element will not be affected.

Note: Elements after the floating element will flow around it. To avoid this, you can use the clear property. The clear property specifies which sides of an element other floating elements are not allowed.

#### Describe z-index and how stacking context is formed.
z-index is for visual depth. Because some elements overlap, and because some elements are nested within each other, there’s a natural visual depth that builds, where you can see some elements on top or behind other ones.

The natural depth depends upon a couple of things:
* If an element is nested within another one, then it shows up on top of its parent
* If a sibling comes after another sibling, it’s on top as well

Position `absolute` or position `fixed` will mess with that: they’ll show up on top regardless of their tree position. Because it’s sometimes a burden to move elements in the HTML tree, or because the depth behavior can be unreliable, you can use the z-index property to determine how elements will “stack” upon each other. By the way, you need an element to be positioned (`relative`, `absolute`, `fixed`) for the z-index to work.

#### Describe BFC (Block Formatting Context) and how it works.
See https://www.sitepoint.com/understanding-block-formatting-contexts-in-css/

A BFC is part of the visual CSS rendering of a web page in which block boxes are laid out. For effectively creating the block content, applying CSS like overflow: scroll/hidden, display: inline-block/flex/table, float:left/right to the container.

In a block formatting context, each box’s left outer edge touches the left edge of the containing block (for right-to-left formatting, right edges touch).

#### What are the various clearing techniques and which is appropriate for what context?
* Empty Div Method - `<div style="clear:both;"></div>`

* Overflow Method: setting `auto` or `hidden` `overflow` property on parent will expand it to contain the floats.

* The Psuedo Method: uses the parent's `:after` to add the `clear: both` property:
```css
/* Bootstrap mixin */
.clearfix() {
  &:before,
  &:after {
    content: " ";
    display: table;
  }
  &:after {
    clear: both; /* this is where the magic happens! */
  }
}
```

#### Explain CSS sprites, and how you would implement them on a page or site.
CSS sprites is the technique to combine all individual images into one big image so that it can help reduce HTTP requests and data size.

Usually, you don’t know how many images you need at the beginning, so it will be done at the stage of production launch. Locating of individual images is by using background image position index.

#### What are your favorite image replacement techniques and which do you use when?
https://css-tricks.com/the-image-replacement-museum/

#### How would you approach fixing browser-specific styling issues?
* Use normalized CSS library
* Add vendor-specific CSS fixes to the pages
* Test in all browsers

#### How do you serve your pages for feature-constrained browsers? What techniques/processes do you use?
See above

#### What are the different ways to visually hide content (and make it available only for screen readers)?
* `visibility: hidden;`
* `width: 0; height: 0;`
* `text-indent: -1000px;`
* absolute position off the screen

#### Have you ever used a grid system, and if so, what do you prefer?
Yes, only Bootstrap.

#### Have you used or implemented media queries or mobile specific layouts/CSS?
Yes. See https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries/Using_media_queries

#### Are you familiar with styling SVG?
I've done it before.

#### How do you optimize your webpages for print?
* Create a stylesheet specifically for print
* Avoid unnecessary HTML tables
* Know which parts of the page have no print value (`.no-print { display:none; }`)
* Use page breaks
* Size your page for print
* Test

```css
@media print {
  ...
}
```

#### What are some of the "gotchas" for writing efficient CSS?
* Know different browsers have different CSS hacks
* Cater to mobile devices or small screen sizes
* Good HTML structure and CSS OOP rules with good naming
* Avoid key selectors that match large numbers of elements (tag and universal selectors)
* Prefer class and ID selectors over tag selectors
* Avoid redundant selectors
* Preferably don’t use * (universal selector)

See https://speckyboy.com/website-speed-part-1-write-more-efficient-css/

#### What are the advantages/disadvantages of using CSS preprocessors? Describe what you like and dislike about the CSS preprocessors you have used.
Advantages:
* better organization from nesting them
* ability to define variables and mixins
* mathematical functions
* joining multiple files
* in some cases, cleaner syntaxes

Disadvantages:
* http://adamsilver.io/articles/the-disadvantages-of-css-preprocessors/
* http://blog.millermedeiros.com/the-problem-with-css-pre-processors/

#### How would you implement a web design comp that uses non-standard fonts?
Use `@font-face` or link the webfont url as CSS.
(`<link href='http://fonts.googleapis.com/css?family=Lato' rel='stylesheet' type='text/css'>`)

#### Explain how a browser determines what elements match a CSS selector.
See https://programmerinnervoice.wordpress.com/2013/12/18/how-does-browser-read-css-selector/ and http://stackoverflow.com/a/5813672

#### Describe pseudo-elements and discuss what they are used for.
Pseudo-elements like `before`, `after`, `first-letter` will help to select elements partially. It is also distinguished by using '::'.

#### Explain your understanding of the box model and how you would tell the browser in CSS to render your layout in different box models.
All HTML elements can be considered as boxes. The CSS box model is essentially a box that wraps around HTML elements, and it consists of: margins, borders, padding, and the actual content.

When you set the width and height properties of an element with CSS, you just set the width and height of the content area. To calculate the full size of an element, you must also add the padding, borders and margins.

IE8 and earlier versions of IE, included padding and border in the width property. To fix this problem, add a `<!DOCTYPE html>` to the HTML page.

See https://css-tricks.com/the-css-box-model/

#### What does ```* { box-sizing: border-box; }``` do? What are its advantages?
For the `box-sizing` property:
* `content-box` - (default) element width doesn’t include padding and border
* `border-box` -  element width includes padding and borders (**more intuitive**)

#### List as many values for the display property that you can remember.
* none
* inherit
* inline
* inline-block
* block
* table
* table-cell
* (just look at the damn spec)

#### What's the difference between inline and inline-block?
Inline:
* respects left and right margins and padding
* doesn’t respect top and bottom  margins and padding
* doesn’t have a width and height
* allow other elements to sit to its left and right

Block:
* respects all margins and paddings
* respects width and height
* line break after

Inline-block:
* placed like an inline element (on the same line) but behaves as block
* respects all margins and paddings
* respects width and height
* allow other elements to sit to its left and right

See http://stackoverflow.com/a/14033814

#### What's the difference between a relative, fixed, absolute and statically positioned element?
Absolute
* displayed on the page in relation to the document, or a parent element with a positioning different from static
* using top, left, bottom and right CSS properties, exact position can be specified

Fixed
* position in relation to the browser window
* allows to display toolbars, buttons or navigation menus, which are anchored at a fixed position and scroll with the page

Relative
* moves an element from its normal position with the top, left, bottom and right CSS properties

Static
* means that every element is positioned in the natural order it is added to the page

Demo: http://demo.tutorialzine.com/2010/06/microtut-how-css-position-works/demo.html
Source: http://tutorialzine.com/2010/06/microtut-how-css-position-works/

#### The 'C' in CSS stands for Cascading.  How is priority determined in assigning styles (a few examples)?  How can you use this system to your advantage?

#### What existing CSS frameworks have you used locally, or in production? How would you change/improve them?
I've mainly used Bootstrap. 

#### Have you played around with the new CSS Flexbox or Grid specs?
Yes, a bit.

#### How is responsive design different from adaptive design?
* Responsive - There is one basic layout, and it changes responsively to screen changes
* Adaptive - For each possible screen size, there is a distinct layout

Responsive is fluid and adapts to the size of the screen no matter what the target device. Responsive uses CSS media queries to change styles based on the target device such as display type, width, height etc., and only one of these is necessary for the site to adapt to different screens.

Adaptive design, on the other hand, uses static layouts based on breakpoints which don’t respond once they’re initially loaded. Adaptive works to detect the screen size and load the appropriate layout for it – generally you would design an adaptive site for six common screen widths (320,480,760,960,1200,1600).

#### Have you ever worked with retina graphics? If so, when and what techniques did you use?
Nope.

#### Is there any reason you'd want to use `translate()` instead of *absolute positioning*, or vice-versa? And why?
See https://www.paulirish.com/2012/why-moving-elements-with-translate-is-better-than-posabs-topleft/

## JS Questions:

#### Explain event delegation
Event delegation allows you to avoid adding event listeners to specific nodes;  instead, the event listener is added to one parent.  That event listener analyzes bubbled events to find a match on child elements. 

#### Explain how `this` works in JavaScript
https://github.com/getify/You-Dont-Know-JS/blob/master/this%20%26%20object%20prototypes/ch2.md#determining-this

* Called with new? Use the newly constructed object.
* Called with call or apply (or bind)? Use the specified object.
* Called with a context object owning the call? Use that context object.
* Default: undefined in strict mode, global object otherwise.

#### Explain how prototypal inheritance works
https://github.com/getify/You-Dont-Know-JS/blob/master/this%20%26%20object%20prototypes/ch5.md#prototypal-inheritance

#### What do you think of AMD vs CommonJS?

#### Explain why the following doesn't work as an IIFE: `function foo(){ }();`. What needs to be changed to properly make it an IIFE?
See http://lucybain.com/blog/2014/immediately-invoked-function-expression/

`function foo() {};` is a function declaration, not a function expression. To fix this, wrap it in parentheses like so: `(function() {})();`

#### What's the difference between a variable that is: `null`, `undefined` or undeclared? How would you go about checking for any of these states?
A variable that is `null` is a variable that has been declared and assigned a value of `null`.
A variable that is `undefined` is a variable that has been declared by not assigned any value.
A variable that is undeclared is a variable that has not been declared anywhere in the program (i.e. no `var`/`const`/`let`/`function` definition).

Trying to access an undeclared variable would produce a reference error, but its `typeof` would return `'undefined'`. An `undefined` variable would `=== undefined`, and its `typeof` would return `'undefined'`. A `null` variable would `=== null`, and though its `typeof` returns `'object'`, `null` is actually a primitive. Both `null` and `undefined` are falsey.

#### What is a closure, and how/why would you use one?
https://github.com/getify/You-Dont-Know-JS/blob/12d775717f79526dbc9be043a3af8b9e123b7787/scope%20%26%20closures/ch5.md

Closure is when a function can remember and access its lexical scope even when it's invoked outside its lexical scope.

Closures can trip us up, for instance with loops, if we're not careful to recognize them and how they work. But they are also an immensely powerful tool, enabling patterns like modules in their various forms.

Modules require two key characteristics: 1) an outer wrapping function being invoked, to create the enclosing scope 2) the return value of the wrapping function must include reference to at least one inner function that then has closure over the private inner scope of the wrapper.

#### What's a typical use case for anonymous functions?
* A callback/argument for another function
* An IIFE

#### How do you organize your code? (module pattern, classical inheritance?)
I prefer the module pattern.

#### What's the difference between host objects and native objects?

#### Difference between: `function Person(){}`, `var person = Person()`, and `var person = new Person()`?

#### What's the difference between `.call` and `.apply`?
Both accept the context (the `this`) as the first argument, but `.call` accepts "unlimited" arguments after that while `.apply` accepts an array of arguments as the second parameter.

#### Explain `Function.prototype.bind`.

#### When would you use `document.write()`?

#### What's the difference between feature detection, feature inference, and using the UA string?
Feature detection: checks for a features existence. (We need to write code that checks if features exist in JS since different browsers have different implementations.)

Feature inference: checks for another feature that should infer the other exists. (When you make an assumption that because one feature is present (or not) another one will also be present (or not).)

UA string: "UA" stands for user agent, which means the browser (and a whole lot of other stuff)

So it would be possible to check for a specific version of Chrome by “sniffing” the user agent string. This is generally considered bad practice (but seems to be slightly better practice than feature inference).

Just like with feature inference, if you use the UA string you're making an assumption about how the string will be written, what changes are likely to happen in this particular version, and that your code will be able to handle any future changes.

#### Explain Ajax in as much detail as possible.
Asynchronous JavaScript And XML.

Not a technology, but a term to describe an approach to using some others together, HTML, CSS, JS, DOM, XML, most importantly `XMLHttpRequest` object.

Instead of doing a full page request, client can get data from server at any time, which pushes messages to page. Messages can be treated as events + data, usually in JSON but can be in other formats.

#### What are the advantages and disadvantages of using Ajax?
Advantages of Ajax: 
* Applications built with Ajax have more responsive interfaces. 
* Users experience changes that they feel are instantaneous. 
* Visitors do not have to wait for the entire page to be downloaded resent when they make new requests. Only part of the page changes and users can still interact with the web site. 
* There is also protection from errors. When an error is identified on a web page section, the rest of the page is unaffected and entered data is not lost. 
* Ajax use also reduces server traffic and bandwidth use because the entire information is not sent with every new request. 

Disadvantages of Ajax: 
* The main disadvantage is increased development time and costs.
* If there is a very small change in the web page, it may not even be noticed by the user. 
* Ajax’s asynchronous nature can also cause conflict because it interferes with traditional ways of navigating the web. 
* For example, when parts of the page change, other parts of the page no longer correspond to the new page. This means bookmarks or web browser history will not be able to locate the page in an exact state. 
* Also, the ‘Back’ function will sometimes not work because the URL of the page hasn’t changed, even if sections of the page have. 
* All browsers do not support JavaScript or XMLHttpRequest

#### Explain how JSONP works (and how it's not really Ajax).
JSONP (acronym for JavaScript Object Notation with Padding) is a common method to retrieve data from another domain and bypass CORS (Cross Origin Resource Sharing) rules.

I’ve also heard of CORS as a set of rules regarding retrieving and transferring data or assets from 3rd parties or different domains from a client. This strictly applies to `XMLHttpRequest` for security reasons. Making HTTP Requests with `XMLHttpRequest` object will only let us make request to our own domain and restricts us from different domain, thus, JSONP was created as a way to bypass this rule.

After reading further, implementation of JSONP differ from JavaScript libraries to the actual native JavaScript. In native JavaScript, JSONP requests aren’t dispatched with XMLHttpRequest object, rather, a script tag is added to the DOM, targeting its src attribute with the url. Reason is script tag does not have limitation to which domains it can retrieve its scripts from. Also, since JavaScript has a global scope, we can reference a function to handle incoming JSON data from a 3rd party api url and link that to our application. While, in JavaScript libraries such as jQuery, it automatically generate callback and clean up any inserted script tags unto the DOM.

#### Have you ever used JavaScript templating? If so, what libraries have you used?
Yes. Handlebars, Mustache.

#### Explain "hoisting".
https://github.com/getify/You-Dont-Know-JS/blob/master/scope%20%26%20closures/ch4.md#chapter-4-hoisting

#### Describe event bubbling.
http://info.meteor.com/blog/browser-events-bubbling-capturing-and-delegation

#### What's the difference between an "attribute" and a "property"?
http://stackoverflow.com/questions/5874652/prop-vs-attr/5884994#5884994

#### Why is extending built-in JavaScript objects not a good idea?
http://lucybain.com/blog/2014/js-extending-built-in-objects/

http://wandrr.io/JS-Interview-Question-Why-is-extending-built-in-JavaScript-objects-not-a-good-idea

#### Difference between document load event and document DOMContentLoaded event?
The DOMContentLoaded event is fired when the document has been completely loaded and parsed, without waiting for stylesheets, images, and subframes to finish loading (the load event can be used to detect a fully-loaded page).

#### What is the difference between `==` and `===`?
`===` does a strict check for equality (types must be equal), while `==` can return true even if the types are different (`'2' == 2`)

http://stackoverflow.com/a/359509

#### Explain the same-origin policy with regards to JavaScript.

#### Make this work:
```javascript
duplicate([1,2,3,4,5]); // [1,2,3,4,5,1,2,3,4,5]
```
Solution:
```javascript
// without mutating original array
function duplicate(arr) {
  return arr.concat(arr);
}

// mutating original array
function duplicate(arr) {
  let i = 0;
  let len = arr.length;

  while (i < len) {
    arr.push(arr[i++]);
  }

  return arr;
}
```
#### Why is it called a Ternary expression, what does the word "Ternary" indicate?

#### What is `"use strict";`? what are the advantages and disadvantages to using it?

#### Create a for loop that iterates up to `100` while outputting **"fizz"** at multiples of `3`, **"buzz"** at multiples of `5` and **"fizzbuzz"** at multiples of `3` and `5`
Solution:
```javascript
function fizzbuzz(n) {
  for (let i = 1; i <= n; i++) {
    console.log(`${fizz(i)}${buzz(i)}` || i);
  }
}

function fizz(n) {
  return n % 3 === 0 ? 'fizz' : '';
}

function buzz(n) {
  return n % 5 === 0 ? 'buzz' : '';
}

// fizzbuzz(100);
```


#### Why is it, in general, a good idea to leave the global scope of a website as-is and never touch it?

#### Why would you use something like the `load` event? Does this event have disadvantages? Do you know any alternatives, and why would you use those?

#### Explain what a single page app is and how to make one SEO-friendly.

#### What is the extent of your experience with Promises and/or their polyfills?

#### What are the pros and cons of using Promises instead of callbacks?

#### What are some of the advantages/disadvantages of writing JavaScript code in a language that compiles to JavaScript?

#### What tools and techniques do you use debugging JavaScript code?

#### What language constructions do you use for iterating over object properties and array items?

#### Explain the difference between mutable and immutable objects.
  * What is an example of an immutable object in JavaScript?
  * What are the pros and cons of immutability?
  * How can you achieve immutability in your own code?

#### Explain the difference between synchronous and asynchronous functions.

#### What is event loop? What is the difference between call stack and task queue?

#### Explain the differences on the usage of `foo` between `function foo() {}` and `var foo = function() {}`

## Testing Questions:

#### What are some advantages/disadvantages to testing your code?

#### What tools would you use to test your code's functionality?

#### What is the difference between a unit test and a functional/integration test?

#### What is the purpose of a code style linting tool?

## Performance Questions:

#### What tools would you use to find a performance bug in your code?

#### What are some ways you may improve your website's scrolling performance?

#### Explain the difference between layout, painting and compositing.

## Network Questions:

#### Traditionally, why has it been better to serve site assets from multiple domains?

#### Do your best to describe the process from the time you type in a website's URL to it finishing loading on your screen.

#### What are the differences between Long-Polling, Websockets and Server-Sent Events?

#### Explain the following request and response headers:
  * Diff. between Expires, Date, Age and If-Modified-...
  * Do Not Track
  * Cache-Control
  * Transfer-Encoding
  * ETag
  * X-Frame-Options

#### What are HTTP methods? List all HTTP methods that you know, and explain them.

## Coding Questions:

*Question: What is the value of `foo`?*
```javascript
var foo = 10 + '20';
```

*Question: How would you make this work?*
```javascript
add(2, 5); // 7
add(2)(5); // 7
```

*Question: What value is returned from the following statement?*
```javascript
"i'm a lasagna hog".split("").reverse().join("");
```

*Question: What is the value of `window.foo`?*
```javascript
( window.foo || ( window.foo = "bar" ) );
```

*Question: What is the outcome of the two alerts below?*
```javascript
var foo = "Hello";
(function() {
  var bar = " World";
  alert(foo + bar);
})();
alert(foo + bar);
```

*Question: What is the value of `foo.length`?*
```javascript
var foo = [];
foo.push(1);
foo.push(2);
```

*Question: What is the value of `foo.x`?*
```javascript
var foo = {n: 1};
var bar = foo;
foo.x = foo = {n: 2};
```

*Question: What does the following code print?*
```javascript
console.log('one');
setTimeout(function() {
  console.log('two');
}, 0);
console.log('three');
```

## Fun Questions:

#### What's a cool project that you've recently worked on?

#### What are some things you like about the developer tools you use?

#### Who inspires you in the front-end community?

####Do you have any pet projects? What kind?

#### What's your favorite feature of Internet Explorer?

#### How do you like your coffee?