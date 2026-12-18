# d-file-input

<p align="center">
  <video autoplay loop muted playsinline width="400">
    <source src="https://raw.githubusercontent.com/dstrn-xyz/docs/refs/heads/main/.videos/file-input.mp4" type="video/mp4">
  </video>
</p>

drag and drop file upload container with interactive item list, formatted byte size calculations, and compact bar modes.

```html
<d-file-input accept=".pdf,.zip,.csv" name="documents" multiple compact></d-file-input>
```

## attributes and properties

| attribute     | property      | type             | default                | form | description                                  |
| :------------ | :------------ | :--------------- | :--------------------- | :--- | :------------------------------------------- |
| `accept`      | `accept`      | `string`         | `"*/*"`                | no   | allowed mime types or file extensions        |
| `icon`        | `icon`        | `string`         | `"dstrn-folder-line"`  | no   | icon class displayed in dropzone             |
| `placeholder` | `placeholder` | `string`         | `null`                | no   | primary dropzone title (defaults to localized `"drag & drop file"`) |
| `subtitle`    | `subtitle`    | `string`         | `null`                | no   | secondary helper subtitle (defaults to localized `"or click to browse"`) |
| `compact`     | `compact`     | `boolean`        | `true`                 | no   | renders as a slim horizontal bar when true   |
| `multiple`    | `multiple`    | `boolean`        | `false`                | no   | allows selecting and dropping multiple files |
| `name`        | `name`        | `string`         | `""`                   | no   | form payload field name                      |
| `id`          | `id`          | `string`         | `""`                   | no   | component id                                 |
| `value`       | `value`       | `object`/`array` | `null`                 | yes  | `File`, `File[]`, or url string payload          |
| `disabled`    | `disabled`    | `boolean`        | `false`                | no   | disables dropzone and omits the field from form payloads |
| `error`       | `error`       | `string`         | `""`                   | no   | validation error message                         |
| `haptic`      | `haptic`      | `string`         | `""`                   | no   | disables tactile vibration when set to false |

## programmatic api

```javascript
const fileInput = select('d-file-input');

// reset dropzone, clearing value, file list, and native input
fileInput.reset();

fileInput.error = 'file upload failed';
fileInput.showError('file upload failed');
fileInput.clearError();

// inspect selected files
console.log(fileInput.value); // File instance or File[] array
```

## events

| event    | detail                      | bubbles | description                                             |
| :------- | :-------------------------- | :------ | :------------------------------------------------------ |
| `change` | `File`, `File[]`, or `null` | yes     | dispatched when files are selected, dropped, or deleted |

## behavior

- drag and drop file upload with file list display, formatted sizes (Bytes, KB, MB, GB), and delete buttons.
- automatically clears error states when files are selected, dropped, or removed, or when `reset()` is called.
- integrates with standard form submission.
