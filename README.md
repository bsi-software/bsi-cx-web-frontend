# @bsi-cx/web-frontend

Standard web frontend library for BSI CX designs.

## Features

* **FieldRules.ts**: Interpreter for dynamic forms (JSON syntax).
  This class uses the [expr-eval](https://www.npmjs.com/package/expr-eval) library, to evaluate expressions defined in the JSON document.
  Check the documentation on the GitHub project page for a full list of supported operators.

### FieldRules: target field lookup

A `visible` rule hides or shows two DOM elements per target. Both are looked up by a protected function:

| Function                                  | Default implementation                                                                     |
|-------------------------------------------|--------------------------------------------------------------------------------------------|
| `findTargetField(source, target)`         | Returns `target`, i.e. the element with the ID from `targets`.                             |
| `findTargetFieldParent(source, target)`   | Returns the closest ancestor which contains `<label for="{target.id}">` (`target.closest('*:has(label[for="..."])')`). |

If a function returns no element, nothing is changed for it.

The default matches designs where the input and its label share a parent element, for example:

```html
<div>
  <label for="feld">Feld</label>
  <input type="text" name="feld" id="feld">
</div>
```

If the HTML of your design differs, extend `FieldRules` and override one or both functions:

```js
// Bundler:    import {FieldRules} from '@bsi-cx/web-frontend';
// Script tag: const FieldRules = window.bsiCxWebFrontend.FieldRules;

class CustomFieldRules extends FieldRules {
  // Hide the outermost wrapper of the form field (incl. its margin)
  findTargetFieldParent(source, target) {
    return target.closest('.bsi-form-field-element');
  }
}

new CustomFieldRules().init();
```

Alternatively, override the function on an instance:

```js
const fieldRules = new FieldRules();
fieldRules.findTargetFieldParent = (source, target) => target.closest('.bsi-form-field-element');
fieldRules.init();
```

## How-to publish the module on Npmjs.com

* Check the version number in the package.json and increase it, if needed.
* Use `npm login` in the root directory of the module to connect to the official NPM registry.
* Make sure that the correct registry is used (depends on your .npmrc settings).Force the correct registry with the
  following option:
* `npm login --auth-type=web --registry=https://registry.npmjs.org/`
* Use `npm publish` to publish the module. Example:
* `npm publish --registry=https://registry.npmjs.org/ --access public`
* Enter your NPM username, password, e-mail address (make sure it is the address you use in your NPM profile)
  and finally enter the OTP token, when requested.
