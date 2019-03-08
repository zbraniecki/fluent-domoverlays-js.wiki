This article lists all the new features proposed for revision 3 of DOMOverlays API.

# 1) Retain Element Identity

Current behavior: all elements from the source are recreated at each translation, including at locale changes.

Proposed behavior: This feature is about retaining the element in the source during localization. The goal is to allow developers to operate on the element, and store its reference during the lifecycle of the document.

```html
<div data-l10n-id="">
  <a id="main-link"/>
</div>
```

```js
document.getElementById("main-link").setAttribute("href", "https://www.mozilla.org");
```

Developer benefit: We remove a developer paper cut and allow the JS and L10n DOM code flows to co-exist without races.
Localizer benefit: None

References:
* [Firefox Preferences JS code which currently cannot be cached](https://searchfox.org/mozilla-central/rev/2a6f3dde00801374d3b2a704232de54a132af389/browser/components/preferences/in-content/sync.js#148)
* [Another Firefox Preferences JS code which currently cannot be cached](https://searchfox.org/mozilla-central/rev/2a6f3dde00801374d3b2a704232de54a132af389/browser/components/preferences/in-content/findInPage.js#35)

# 2) Ensure source elements remain in the source

Current behavior: Broken localization can result in source elements (and in result their references) getting lost.
In result a broken localization can result in JS error when the JS code attempts to operate on source elements that were removed during localization.

Proposed behavior: Elements from the source are always stored in the source. If they cannot be matched to anything in the translation, they're added at the end.

```html
<div data-l10n-id="key1">
  <a id="main-link"/>
</div>
```

```properties
key1 = This is a translation without an anchor.
```

```js
document.getElementById("main-link").setAttribute("href", "https://www.mozilla.org");
```

Developer benefit: We remove a risk of localization causing JS errors and breaking the UI.
Localizer benefit: Same as above.

References:
* [Firefox Preferences JS code which currently will break Preferences on broken translation](https://searchfox.org/mozilla-central/rev/2a6f3dde00801374d3b2a704232de54a132af389/browser/components/preferences/in-content/sync.js#148)
* [Another Firefox Preferences JS code which currently will break Preferences on broken translation](https://searchfox.org/mozilla-central/rev/2a6f3dde00801374d3b2a704232de54a132af389/browser/components/preferences/in-content/findInPage.js#35)

# 3) Allow for the source to define the allowed elements in the translation

Current behavior: Only text level elements and flat elements with `data-l10n-name` are allowed to be in the translation, which makes nested DOM Overlays impossible and flat ones hard to read.

Proposed behavior: Allow for the source to include elements that define what elements can be used in the translation. Recursively nest into them to allow for nested structures.

```html
<div data-l10n-id="key1">
  <ul>
    <li></li>
    <li></li>
    <li></li>
  </ul>
</div>
```

```properties
key1 = This is a list of errors with
  <ul>
    <li>Bullet 1</li>
    <li>Bullet 2</li>
    <li>Bullet 3</li>
  </ul>
```

Developer benefit: Developer gains an easy visual way to express what DOM structure is allowed in the localization. In combination with #1 they can now operate on this DOM from JS without interfering with the localization.
Localizer benefit: Localizers gain ability to localize complex DOM structures in a safe way.

References:
* [netError.dtd model cannot be currently ported to Fluent](https://searchfox.org/mozilla-central/rev/2a6f3dde00801374d3b2a704232de54a132af389/browser/locales/en-US/chrome/overrides/netError.dtd#28-35)

# 4) Auto-match elements from the source and translation based on type and position

Current behavior: For an element to be matched between source and translation, both have to use a unique `data-l10n-name`.

Proposed behavior: Allow for the source structure to be replicated in the translation and auto-match elements on each "level" based on their type and position.

```html
<div data-l10n-id="key1">
  <ul>
    <li></li>
    <li></li>
    <li></li>
  </ul>
</div>
```

```properties
key1 = This is a list of errors with
  <ul>
    <li>Bullet 1</li>
    <li>Bullet 2</li>
    <li>Bullet 3</li>
  </ul>
```

Developer benefit: Developers don't need to add `data-l10n-name` on each element they want to provide in the DOM Fragment, removing visual clutter and lowering the burden of working with DOM Overlays.

Localizer benefit: Localizers don't need to add `data-l10n-name` on each element they localize in DOM Overlays which makes the localization cleaner and easier to read with less markup.

References:

# 5) Use `data-l10n-pos` to allow translations to match elements of the same type in different order.

Current behavior: Only `data-l10n-name` can, and must, be used to match elements between source and translation.

Proposed behavior: Localization can, optionally, define `data-l10n-pos` to explicitly match a different elements than it would get assigned based on the order in DOM.

```html
<div data-l10n-id="key1">
  <a href="https://www.mozilla.org"/>
  <a href="https://www.firefox.com"/>
</div>
```

default:
```properties
key1 = Go to <a>Mozilla</a>'s <a>Firefox</a>.
```

exception:
```properties
key1 = Open <a data-l10n-pos="2">Firefox</a>, which is a <a data-l10n-pos="1">Mozilla</a> product.
```

Developer benefit: Developer can offer elements in DOM Overlay to be reordered in localization without having to explicitly add their identifiers for localizers to use. The implicit position in the source becomes the handler.

Localizer benefit: Localizers can reorder elements in DOM Overlays and only need to add the markup in exceptional cases when they need to reorder them.

References:

# 6) Use XML parser to allow for all elements to be self-contained.

Current behavior: Since we use HTML parser, only certain elements can be self-contained.

Proposed behavior: Every type of an element can be self-contained and won't lead to a surprising behavior.

```html
<div data-l10n-id="key1">
  <img src="logo.png"/>
</div>
```

```properties
key1 = Click on <img/> to go to the next page.
```

Developer benefit: Removing a papercut when a developer provides an element that is not self contained and needs to debug the resulting DOM structure.

Localizer benefit: Removeing a papercut when a localizer can accidentally create a different DOM structure than indented.

References:

# 7) Allow for elements inside the DOM Fragment to be skipped from translation.

Current behavior: It is not possible to define an element inside the source DOM Fragment that is not meant to be localized.

Proposed behavior: Use `data-l10n-opaque` attribute to specify an element that can only be positioned within the DOM Fragment, but not localized.

```html
<div data-l10n-id="key1">
  <menulist data-l10n-opaque="true"/>
</div>
```

```properties
key1 = Always <menulist/> when opening a new tab. 
```

Developer benefit: Allowing developers to embed a DOM fragment within a DOM Overlay.

Localizer benefit: Localizers can adjust the position of the element within the DOM Overlay fragment without bothering with its content.

References:

# 8) Allow for nested localizations inside a DOM Fragment.

Current behavior: It is not possible to have an element meant to be localized with a separate localization unit inside a DOM Fragment.

Proposed behavior: Allow for it.


```html
<div data-l10n-id="key1">
  <menulist>
    <menuitem data-l10n-id="menuitem1"/>
    <menuitem data-l10n-id="menuitem2"/>
    <menuitem data-l10n-id="menuitem3"/>
  </menulist>
</div>
```

```properties
key1 = Always <menulist/> when opening a new tab.
menuitem1 = sing
menuitem2 = blink
menuitem3 = play a sound 
```

Developer benefit: A developer can express a nested localization structure with simple translation units within a more complex DOM Overlay.

Localizer benefits: Localizers can use isolated simple translation units as parts of a larger DOM fragment.

References:

# 9) Allow for arbitrary nested structures inside of a DOM Fragment

Current behavior: Only elements with `data-l10n-name` listed in the source can be added in translation.

Proposed behavior: Allow for whitelist that defines which types of elements can be added, in arbitrary amount, to the translation:

```html
<div data-l10n-id="key1" data-l10n-whitelist="ul, ul > li">
</div>
```

Translation 1:
```properties
key1 = This is a list of errors with
  <ul>
    <li>Bullet 1</li>
    <li>Bullet 2</li>
    <li>Bullet 3</li>
  </ul>
```

Translation 2:
```properties
key1 = This is a list of errors with
  <ul>
    <li>Bullet 1</li>
    <li>Bullet 2</li>
    <li>Bullet 3</li>
    <li>Bullet 4</li>
  </ul>
```

Translation 3:
```properties
key1 = This is a list of errors with
  <ul>
    <li>Bullet 1</li>
    <li>Bullet 2</li>
    <li>Bullet 3</li>
  </ul>
  <ul>
    <li>Bullet 4</li>
  </ul>
```

Developer benefit: Allows developers to whitelist allowed DOM node patterns without having to provide all possible permutations of them.

Localizer benefit: Localizers can freely adjust their DOM structure in translation based on the whitelist without having to match the exact structure from the source.

Notes:
This proposal is inconsistent with #2 since it means that non-text-level elements can appear or disappear from the DOM between retranslations resulting in handlers not being preserved.

References:

# 10) Strengthen recovery and error reporting

Current behavior: Certain behaviors may lead to data loss and unrecoverable error thrown out of the localization logic.

Proposed behavior: In all scenarios, attempt to recover as much as possible, provide as complete translation as possible, and accumulate errors to report to the developer without bailing out of translation.

Developer benefit: Developers will have less risk of introducing logic that will result in broken translation.

Localizer benefit: Localizers will have less risk of writing translation that will come in conflict with the JS logic operating on the DOM.

References: