# d-morph

<p align="center">
  <video autoplay loop muted playsinline width="400">
    <source src="https://raw.githubusercontent.com/dstrn-xyz/docs/refs/heads/main/.videos/morph.mp4" type="video/mp4">
  </video>
</p>

physics based morphing animation engine (`dMotion`) that transitions between named elements anywhere in the document with continuous geometry and border-radius interpolation, and form state carried over onto the morphing clones.

```html
<d-morph name="summary-card" d-action="click" d-to="detail-card" d-duration="350" d-visible>
  <div class="card p-2">
    <h4>project summary</h4>
    <p>click to expand details</p>
  </div>
</d-morph>

<d-morph name="detail-card" d-action="click" d-to="summary-card" d-duration="350">
  <div class="card p-4">
    <h4>detailed project view</h4>
    <p>full metadata and extended controls</p>
  </div>
</d-morph>
```

## attributes and properties

| attribute    | property | type      | default  | description                                                   |
| :----------- | :------- | :-------- | :------- | :------------------------------------------------------------ |
| `name`       | `name`   | `string`  | `""`     | unique morph identifier registered in `window.dMotion`        |
| `d-visible`  | none     | `boolean` | `false`  | marks this morph element as initially active and visible      |
| `d-action`   | none     | `string`  | `""`     | trigger actions: `"click"`, `"long-press"`, `"click-out"`     |
| `d-to`       | none     | `string`  | `""`     | target morph name to transition to                            |
| `d-duration` | none     | `number`  | computed | transition duration in ms (computed from distance if omitted) |

## programmatic api (`window.dMotion`)

```javascript
// get a morph element instance by name
const morph = dMotion.get('summary-card');

// get the immediately previous morph element
const prev = dMotion.getPrevious();

// programmatically trigger a transition between two named elements
await dMotion.transition('summary-card', 'detail-card', optionalTriggerNode);

// register transition lifecycle hooks ('before' or 'after')
dMotion.listen('summary-card', 'detail-card', () => {
  console.log('transition starting');
}, 'before');

// unregister hook
dMotion.unlisten('summary-card', 'detail-card', callback, 'before');

// component methods on <d-morph>
morph.show();
morph.hide();
```

## behavior

- morphs run in a fixed overlay placed at the target frame, at the full target size from the first frame.
- a clip layer inside the overlay interpolates the start frame clip inset to the target frame (position and size via insets, border radius in the clip).
- the exiting element stays in place inside the clip layer while it fades out and blurs.
- the entering element is laid out at its final size from the start and scales from the shared anchor point (starting scale fitted to the start frame at edge anchors and capped at 2.5 when shrinking, otherwise .4 to 1 when growing and 2.5 to 1 when shrinking) while it fades in and deblurs, so contents are never distorted or laid out again during the flight.
- timing uses the framework standard easing curve for every layer over the morph duration.
- supports click, long-press, and click-out triggers.
- child elements with `d-no-morph` remain interactive without triggering the transition.
- morphs without `d-visible` are hidden by css before mount, so the inactive state never flashes.
