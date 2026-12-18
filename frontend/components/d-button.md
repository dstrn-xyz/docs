# d-button

native button wrapper with automatic haptic feedback and standard form semantics.

```html
<d-button class="btn btn-accent" type="submit">save changes</d-button>
```

## attributes and properties

| attribute  | property   | type      | default    | form | description                                                  |
| :--------- | :--------- | :-------- | :--------- | :--- | :----------------------------------------------------------- |
| `type`     | `type`     | `string`  | `"button"` | no   | button type (`"button"`, `"submit"`)                          |
| `disabled` | `disabled` | `boolean` | `false`    | no   | whether the button is disabled                               |
| `haptic`   | `haptic`   | `string`  | `""`       | no   | haptic feedback type fired on click, set to false to disable |

## programmatic api

```javascript
const button = select('d-button');

// change the native button type
button.type = 'submit';

// toggle disabled state
button.disabled = true;
```

## events

| event   | detail             | bubbles | description                              |
| :------ | :----------------- | :------ | :--------------------------------------- |
| `click` | native click event | yes     | dispatched by the inner native button |

## behavior

- renders an inner `<button>`, so form submission, keyboard activation, and focus behavior are native.
- classes on the host move onto the inner button except `fs-*` and sizing utilities (`w-*`, `h-*`, `flex-1`, `grow`), which stay on the host so em based sizing still scales and width utilities size the element.
- fires `selection` haptic feedback on click by default; set `haptic` to another type to change it, or `haptic="false"` to disable it.
- `disabled` blocks clicks and haptics, and the button also disables alongside parent `d-form` submission or `d-buttongroup` disabled states.
