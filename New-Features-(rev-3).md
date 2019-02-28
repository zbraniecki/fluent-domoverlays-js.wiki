This article lists all the new features proposed for revision 3 of DOMOverlays API.

# Retain Element Identity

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

References:
* [Firefox Preferences JS code which currently cannot be cached](https://searchfox.org/mozilla-central/rev/2a6f3dde00801374d3b2a704232de54a132af389/browser/components/preferences/in-content/sync.js#148)
* [Another Firefox Preferences JS code which currently cannot be cached](https://searchfox.org/mozilla-central/rev/2a6f3dde00801374d3b2a704232de54a132af389/browser/components/preferences/in-content/findInPage.js#35)

# Ensure source elements remain in the source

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

References:
* [Firefox Preferences JS code which currently will break Preferences on broken translation](https://searchfox.org/mozilla-central/rev/2a6f3dde00801374d3b2a704232de54a132af389/browser/components/preferences/in-content/sync.js#148)
* [Another Firefox Preferences JS code which currently will break Preferences on broken translation](https://searchfox.org/mozilla-central/rev/2a6f3dde00801374d3b2a704232de54a132af389/browser/components/preferences/in-content/findInPage.js#35)
