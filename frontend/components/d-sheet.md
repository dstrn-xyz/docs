# d-sheet

bottom sheet overlay with a draggable handle, a fixed handle wrap and a scrolling body.

```html
<d-sheet id="filters-sheet" persistent>
  <div class="flex-column g-1">
    <h3>filters</h3>
    <p class="text-content-l">narrow results by category.</p>
    <button class="btn fs-08" onclick="this.closest('d-sheet').close()">apply</button>
  </div>
</d-sheet>
```

## attributes and properties

| attribute    | property     | type      | default | form | description                                                  |
| :----------- | :----------- | :-------- | :------ | :--- | :----------------------------------------------------------- |
| `opened`     | `opened`     | `boolean` | `false` | no   | whether the sheet is currently visible                       |
| `persistent` | `persistent` | `boolean` | `false` | no   | whether the element remains in the dom when closed via backdrop click or handle drag |

## programmatic api

```javascript
const sheetEl = select('d-sheet');

// open the sheet
sheetEl.open();

// close the sheet (runs the exit animation)
sheetEl.close();

// toggle open state
sheetEl.toggle();

// close, await exit transition, and remove element from dom
await sheetEl.destroy();
```

- `fillPanel(title, panel, header)`: moves a live panel node into the sheet content on this instance, restoring its placeholder when the sheet closes.
- `fillActions(options)`: builds a header and button list inside this instance, same options as `dSheet.actions`.

## static helpers

```javascript
// move a live panel node into the sheet content
dSheet.panel('now playing', panelNode);

// build a sheet with an optional media header and button actions
dSheet.actions({
  coverUrl: '/covers/track.jpg',
  title: 'track title',
  subtitle: 'artist name',
  actions: [
    { icon: 'trash', label: 'remove', danger: true, onClick: () => {} }
  ]
});

// close the current static sheet
dSheet.close();
```

- `dSheet.panel(title, panel, header)`: opens or reuses the current static sheet, moves the given panel node into its content, and restores the original placeholder when the sheet closes.
- `dSheet.actions(options)`: opens a static sheet with an optional cover, title and subtitle header plus a `d-button` list built from `actions`, where each action is `{ icon, label, danger, onClick }`.
- `dSheet.close()`: closes the current static sheet. static sheets remove themselves from the dom after the close completes.

## events

| event   | detail | bubbles | description                  |
| :------ | :----- | :------ | :--------------------------- |
| `open`  | none   | yes     | dispatched when sheet opens  |
| `close` | none   | yes     | dispatched when sheet closes |

## sheet utility

```javascript
const el = sheet('<p class="p-2">hello</p>', (sheetEl) => {
  sheetEl.addEventListener('open', () => {});
});
```

- `sheet(content, setupFn)`: accepts html, text or a node as content, appends a `d-sheet` to the body, runs `setupFn` with the element, opens it on the next frame, and destroys it after the `close` event. returns the element.

## behavior and styling boundaries

- renders an overlay at the bottom of the viewport. the panel slides up from the bottom while the backdrop fades in.
- the panel is a flex column capped at `85dvh` (override with `var(--d-sheet-max-height)`).
- the handle wrap stays fixed at the top of the panel while the content scrolls in its own wrapper.
- dragging the handle down dismisses the sheet when released past a distance threshold or with enough velocity. upward drags are resisted, and a cancelled drag snaps back without dismissing.
- when `persistent` is omitted (or `false`), clicking the backdrop or dismissing by drag closes and destroys the element (`destroy()`), removing it from the dom.
- when `persistent` is present (`<d-sheet persistent>`), clicking the backdrop or dismissing by drag closes the sheet (`close()`) without removing the element from the dom, allowing it to be reopened.
- the content scroll container pads its bottom with `env(safe-area-inset-bottom)` so actions clear the device home indicator.
- `<d-sheet>` generates `.d-sheet-backdrop`, `.d-sheet-panel`, `.d-sheet-handle-wrap` with `.d-sheet-handle`, and `.d-sheet-content` when the authored markup lacks them. authored children move into `.d-sheet-content`. an authored `.d-sheet-panel` is reused and any missing pieces are generated inside it.
- to customize or restyle the sheet appearance, target `d-sheet .d-sheet-panel` or `d-sheet .d-sheet-content` in your css.
