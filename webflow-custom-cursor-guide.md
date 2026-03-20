# Webflow Custom Cursor — Swiper Slider

> Reference guide for implementing a custom cursor that follows the mouse on a Swiper slider in Webflow.

---

## Overview

Webflow's native "Mouse move in viewport" interaction maps mouse position to a 0–100% range and only fires on `mousemove` events — not on scroll. This makes it unreliable for a custom cursor that needs to stick to the pointer at all times.

**Solution:** Use Webflow interactions for show/hide (opacity) and a minimal custom script for positioning only.

---

## Element Setup

### `.curser-view` (the custom cursor element)

| Property        | Value          |
|-----------------|----------------|
| Position        | Fixed          |
| Width           | 68px           |
| Height          | 68px           |
| Pointer Events  | None           |
| Z-Index         | 9999+          |
| Parent          | **Direct child of `<body>`** — do NOT nest inside sections or containers |

> **Important:** Do NOT set opacity in the Webflow style panel. Let the interaction handle it via "Set as initial state."

---

## Webflow Interaction Setup

### Trigger

- **Type:** Mouse hover
- **Trigger element:** `.cs-swiper` (the main Swiper container, not individual `.swiper-slide`)

### Hover In Action

- **Target:** `.curser-view` (select by **Class**, not Element)
- **Action:** Set opacity to `1`

### Hover Out Action

- **Target:** `.curser-view` (select by **Class**, not Element)
- **Action:** Set opacity to `0`

### Initial State

- **Set as initial state:** ✅ Tick this on the hover-in action with opacity `0`

> Using `.cs-swiper` as the trigger instead of `.swiper-slide` avoids Swiper's internal drag overlays stealing hover events.

---

## Custom Code

Paste in **Page Settings → Custom Code → Before `</body>` tag**:

```html
<script>
document.addEventListener('mousemove', function(e) {
  var c = document.querySelector('.curser-view');
  if (!c) return;
  c.style.left = (e.clientX - 34) + 'px';
  c.style.top = (e.clientY - 34) + 'px';
});
</script>
```

### How the offset works

- Cursor element is `68px × 68px`
- Offset = `68 / 2 = 34`
- `e.clientX - 34` and `e.clientY - 34` centers the element on the mouse pointer
- If your cursor size changes, update the offset to `newSize / 2`

---

## Class Reference

| Class              | Element                        |
|--------------------|--------------------------------|
| `.curser-view`     | The custom cursor element      |
| `.cs-swiper`       | Combo class on Swiper container (interaction trigger) |
| `.swiper-wrapper`  | Inside `.swiper` / `.cs-swiper` |
| `.swiper-slide`    | Individual slide items         |

---

## Common Issues

### 1. Custom cursor not showing at all

- **Check the class name** — Webflow class names are case-sensitive. Inspect the element in browser DevTools to confirm.
- **Check if the element exists** — Add `console.log(document.querySelector('.curser-view'))` to confirm it's found.
- **Opacity set in style panel** — If you set opacity to 0 in the Webflow style panel, interactions may not override it. Remove opacity from the style panel and set it as the initial state inside the interaction instead.
- **Multiple interactions conflict** — If more than one interaction targets `.curser-view` opacity (e.g., page load + hover), they will fight. Keep only one interaction controlling opacity.

### 2. Cursor appears offset from mouse position

- **Nested inside a transformed parent** — `position: fixed` breaks when any ancestor has `transform`, `will-change`, or `filter` set. Move `.curser-view` to be a direct child of `<body>`.
- **Wrong offset calculation** — Offset must be exactly half the element's width/height. For 68px: offset = 34.

### 3. Cursor shows in top-left corner on page load or scroll

- **No mousemove has fired yet** — The element sits at its default position (0, 0) until the mouse moves. Set initial `top` and `left` to `-100px` in Webflow styles to park it off-screen.

### 4. Cursor disappears during Swiper drag

- Swiper's drag mechanism adds overlays that fire `mouseleave` on slides and containers. This causes Webflow's hover-out interaction to trigger.
- **Potential fix:** Override opacity via JS during `mousedown` inside `.cs-swiper` and restore on `mouseup`. (Requires additional scripting beyond the base setup.)

### 5. Hover interaction not firing on `.swiper-slide`

- Swiper injects internal layers that intercept hover events on individual slides. **Use `.cs-swiper` (the outer container) as the trigger** instead of `.swiper-slide`.

### 6. Interaction target not working

- When using "Affect different element" in Webflow interactions, make sure the target dropdown is set to **Class** — not **Element**. Targeting by element looks for `.curser-view` as a sibling/child of the trigger, which won't work if it's at the body level.

### 7. `position: fixed` not working

- Any parent with `transform`, `perspective`, `will-change`, or `filter` creates a new containing block, breaking `position: fixed`. Inspect the DOM tree and remove or move the element outside these parents.

---

## Architecture Summary

```
Webflow Interactions     →  Controls visibility (opacity show/hide)
Custom Script            →  Controls positioning (left/top on mousemove)
.curser-view             →  Direct child of <body>, position fixed
Trigger                  →  .cs-swiper (outer container, not individual slides)
```

The key principle: **let each tool do what it's good at.** Webflow handles declarative state changes (hover in/out). Code handles the one thing Webflow can't — real-time mouse tracking via `mousemove`.
