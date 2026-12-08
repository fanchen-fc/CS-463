## Code Review Exercise

Write your code review here in markdown format.


In `index.html`, the `<div class="form space-evenly-distributed-row-container form-buttons-container">` containing the `submit` and `reset` buttons is placed outside the closing `</form>` tag. Because these `<input>` buttons are not nested inside `<form id="RequestInfo">` and do not include a `form="RequestInfo"` attribute, clicking **Submit** or **Reset** does nothing—the browser has no form associated with those controls. Moving the button container inside the `<form>` element associates the buttons with the form so native submission and resetting work properly.

Initial code:

```html
        <textarea
          class="form-textarea form-element-container"
          name="message"
          id="message"
          cols="30"
          rows="10"
        ></textarea>
      </form>
      <div
        class="form space-evenly-distributed-row-container form-buttons-container"
      >
        <input class="form-button" type="submit" value="submit" />
        <input class="form-button" type="reset" value="reset" />
      </div>
    </div>
```

Updated code:

```html
        <textarea
          class="form-textarea form-element-container"
          name="message"
          id="message"
          cols="30"
          rows="10"
        ></textarea>
        <div
          class="form space-evenly-distributed-row-container form-buttons-container"
        >
          <input class="form-button" type="submit" value="submit" />
          <input class="form-button" type="reset" value="reset" />
        </div>
      </form>
    </div>
```

### Issue #2: Loader Bug on Subsequent `fetchCatFacts()` Calls (JavaScript / DOM Manipulation)

The issue, why this is an issue, and the solution:

In `index.js`, `fetchCatFacts()` calls `createLoadingContainer()` at the beginning of every fetch, which queries `.loading-container` and appends a new `<img>` loader. However, in the `finally` block, `loading.setAttribute('class', 'display-none')` overwrites the element's `class` attribute completely—removing `loading-container`. When the user clicks **Load New Cats Facts** a second time, `document.querySelector('.loading-container')` returns `null`, throwing a `TypeError: Cannot read properties of null (reading 'append')` and breaking the reload button. Additionally, if `loading-container` were preserved, calling `append(loader)` repeatedly without clearing it would stack duplicate spinner images. Using `classList.add('display-none')` and `classList.remove('display-none')` (while clearing previous children via `replaceChildren()`) keeps the container queryable and prevents duplicate loaders.

Initial code:

```javascript
const createLoadingContainer = function () {
  const loadingContainer = document.querySelector('.loading-container');
  const loader = document.createElement('img');
  loader.src = '../../images/loader.gif';
  loader.alt = 'loader gif while the data loads';
  loader.width = 60;
  loader.height = 60;
  loadingContainer.append(loader);
};

// ... inside fetchCatFacts() finally block:
  } finally {
    const loading = document.querySelector('.loading-container');
    loading.setAttribute('class', 'display-none');
  }
```

Updated code:

```javascript
const createLoadingContainer = function () {
  const loadingContainer = document.querySelector('.loading-container');
  loadingContainer.classList.remove('display-none');
  loadingContainer.replaceChildren();
  const loader = document.createElement('img');
  loader.src = '../../images/loader.gif';
  loader.alt = 'loader gif while the data loads';
  loader.width = 60;
  loader.height = 60;
  loadingContainer.append(loader);
};

// ... inside fetchCatFacts() finally block:
  } finally {
    const loading = document.querySelector('.loading-container');
    loading.classList.add('display-none');
  }
```

### Issue #3: Non-Semantic Interactive Controls (`<a>` Instead of `<button>`) and Missing `aria-label` Attributes (Semantics & Accessibility)

The issue, why this is an issue, and the solution:

1. In `index.html`, the **More Info** triggers (`<a class="more-info-button">`) and **Load New Cats Facts** trigger (`<a class="reload-cat-facts">`) use `<a>` tags without `href` attributes to trigger JavaScript actions. Without an `href`, `<a>` elements are not keyboard-focusable via `Tab` and do not announce as interactive controls to screen readers. Interactive controls that trigger in-page actions rather than navigating to a URL should use `<button type="button">`.
2. Two of the three `.close-popup-button` buttons (in the *Origin* and *Acceptance* modals) are missing `aria-label` and `title` attributes, leaving icon-only buttons unannounced to assistive technologies (whereas the third modal under *Popularity* already includes them).

Initial code:

```html
<!-- Card trigger -->
<a class="more-info-button">More Info</a>

<!-- Modal close buttons in Origin and Acceptance -->
<button class="close-popup-button">
  <i class="fa-solid fa-xmark"></i>
</button>

<!-- Cat facts reload trigger -->
<a class="reload-cat-facts">Load New Cats Facts</a>
```

Updated code:

```html
<!-- Card trigger -->
<button type="button" class="more-info-button">More Info</button>

<!-- Modal close buttons in Origin and Acceptance -->
<button
  type="button"
  class="close-popup-button"
  aria-label="close popup window"
  title="close popup window"
>
  <i class="fa-solid fa-xmark"></i>
</button>

<!-- Cat facts reload trigger -->
<button type="button" class="reload-cat-facts">Load New Cats Facts</button>
```

### Issue #4: Unassociated Form Labels and Missing `<fieldset>` / `<legend>` Grouping (HTML Semantics & Accessibility)

The issue, why this is an issue, and the solution:

In the `#RequestInfo` form, the text inputs (`name`, `username`, `email`, `phone-number`) use `<span class="form-label">` instead of `<label for="...">` elements, and the checkbox group wraps its prompt in `<div class="form-fieldset">` and `<p>` rather than semantic `<fieldset>` and `<legend>` tags. Without programmatic `<label for="...">` associations or `<fieldset>`/`<legend>` grouping, screen readers cannot announce the field names when inputs receive focus, and clicking the text labels does not focus the corresponding inputs.

Initial code:

```html
<p class="label-input-group form-element-container">
  <span class="form-label">Name</span>
  <input
    aria-label="name"
    class="form-input-box"
    type="text"
    id="name"
    name="name"
  />
</p>
...
<div class="form-fieldset form-element-container">
  <p class="form-label">What breeds would you like to learn?</p>
  <div>
    <input type="checkbox" id="siamese" name="breed1" value="siamese" />
    <label for="siamese">Siamese Cat</label>
  </div>
  ...
</div>
```

Updated code:

```html
<p class="label-input-group form-element-container">
  <label class="form-label" for="name">Name</label>
  <input
    class="form-input-box"
    type="text"
    id="name"
    name="name"
  />
</p>
...
<fieldset class="form-fieldset form-element-container">
  <legend class="form-label">What breeds would you like to learn?</legend>
  <div>
    <input type="checkbox" id="siamese" name="breed1" value="siamese" />
    <label for="siamese">Siamese Cat</label>
  </div>
  ...
</fieldset>
```