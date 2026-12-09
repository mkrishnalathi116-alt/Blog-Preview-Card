# CSS Flexbox & Alignment Notes

## 1. Core Alignment Rules (Requires `display: flex` or `display: grid`)
* **Parent Requirement:** Properties like `align-items`, `align-self`, `justify-content`, and `gap` only work when the parent container has `display: flex` (or `display: grid`).
* **Parent vs. Child Control:**
  * `align-items`: Applied to the **parent** to align all children together along the cross-axis.
  * `align-self`: Applied to a **specific child** to override the parent's alignment for that single item. Both share the exact same values (`flex-start`, `center`, `flex-end`, `stretch`, `baseline`).

---

## 2. The `margin: auto` Trick (Pushing Items)
* **Concept:** `margin: auto` absorbs all available empty space in that direction, pushing the element away without changing the element's size.

### Example 1: Pushing Navbar Links to the Right
When a navbar (`display: flex`) contains a logo and links:
```css
.links {
  margin-left: auto; /* Absorbs empty space on the left, pushing links to the far right */
}
```

### Example 2: Pushing a Button to the Bottom of a Card
When a card has `display: flex` and `flex-direction: column`:
```css
.card-btn {
  margin-top: auto; /* Absorbs empty space above, pushing the button to the bottom */
}
```

---

## 3. `margin: auto` vs. `flex: 1` (Key Difference)

| Feature | `margin: auto` | `flex: 1` |
| :--- | :--- | :--- |
| **Behavior** | **Pushes (Dhakka)** the element into position using empty margins. | **Expands (Failta)** the element itself to fill all available space. |
| **Element Size** | Remains compact (fits its content). | Grows to occupy the remaining width/height. |
| **Best Use Case** | Pushing a single button/link to an edge or centering a fixed box. | Making a `<main>` section or search input fill the remaining screen space, then centering content inside it using `justify-content` and `align-items`. |

grid
min-height: 100dvh modern par purane device ke liye alag se 100vh.  
  
project footer ho aur project ko poore page ke center mei rakhna ho toh. body pe display grid, min-height: 100dvh.  
fir dono ko ak hi dabbe mei rakhna .project, .footer {grid-area: 1/1} (row 1 column 1).  
project ko poori screen ke center mei laane ke liye .project {place-self: center} use karna.padding-block: 60px taki choti screen pe footer se n takraye.
.footer { align-self: end } taki footer hamesha bottom pe rahe.  
---
### CSS GRID
space between two grid line gird track  
area within two grid lines is grid area  
---

# CSS Flexbox & Grid: Parent (Container) Properties
These properties are applied to the **parent element** (`display: flex` or `display: grid`) to control the layout, spacing, and alignment of all direct children simultaneously.

| Property | Flexbox | Grid | Key Values | What It Actually Does |
| :--- | :---: | :---: | :--- | :--- |
| **`display`** | `flex` | `grid` | `flex`, `inline-flex`, `grid`, `inline-grid` | Turns a standard block element into a Flex or Grid container. |
| **`grid-template-columns`** | ❌ | ✅ | `repeat(3, 1fr)`, `200px auto 1fr` | **Grid only:** Defines the number of columns and their widths. |
| **`grid-template-rows`** | ❌ | ✅ | `repeat(2, 100px)`, `auto 1fr auto` | **Grid only:** Defines the number of rows and their heights. |
| **`gap`** | ✅ | ✅ | `10px`, `20px 10px` *(row column)* | Creates space *between* items/cells without adding outer edge margins. |
| **`justify-content`** | ✅ | ✅ | `flex-start`, `center`, `flex-end`, `space-between`, `space-around`, `space-evenly` | Moves the **entire group** of items/tracks along the Main Axis (usually horizontal) or distributes extra space between them. |
| **`align-items`** | ✅ | ✅ | `stretch`, `flex-start`, `center`, `flex-end`, `baseline` | Aligns **every individual item** along the Cross Axis (usually vertical). |
| **`justify-items`** | ❌ | ✅ | `stretch`, `start`, `center`, `end` | **Grid only:** Aligns content *inside* each individual grid cell horizontally (inline axis). |
| **`align-content`** | ✅ *(when wrapped)* | ✅ | `start`, `center`, `end`, `space-between`, `space-around`, `stretch` | Distributes space between **multiple lines/rows** as a whole block vertically. *(No effect on single-line flexbox).* |
| **`place-items`** | ❌ | ✅ | `center`, `start end` *(align justify)* | Shorthand for setting `align-items` and `justify-items` in one line. |
| **`place-content`** | ✅ *(when wrapped)* | ✅ | `center`, `space-between center` | Shorthand for setting `align-content` and `justify-content` in one line. |
| **`flex-wrap`** | ✅ | ❌ | `nowrap`, `wrap`, `wrap-reverse` | **Flexbox only:** Controls whether items stay on a single line (shrinking/overflowing) or wrap onto new lines. |

### Quick Rules of Thumb
* **Flexbox Axis Swap:** By default (`row`), `justify-*` is horizontal and `align-*` is vertical. Setting `flex-direction: column` **swaps** them.
* **Grid Fixed Axes:** Grid axes never swap. `justify-*` is **always** horizontal (inline axis) and `align-*` is **always** vertical (block axis).
---
# CSS Flexbox & Grid: Child (Item) Properties

These properties are applied directly to an **individual child item** inside a Flex or Grid container to override the parent's rules, control sizing, or span across multiple tracks.

## 1. Alignment & Placement Properties

| Property | Flexbox | Grid | Key Values | What It Actually Does |
| :--- | :---: | :---: | :--- | :--- |
| **`align-self`** | ✅ | ✅ | `auto`, `start`, `center`, `end`, `stretch` | Overrides the parent's `align-items` for **one specific item** along the Cross Axis (usually vertical). |
| **`justify-self`** | ❌ | ✅ | `auto`, `start`, `center`, `end`, `stretch` | **Grid only:** Overrides `justify-items` to align **one specific item** horizontally inside its own grid cell. |
| **`place-self`** | ❌ | ✅ | `center`, `end start` *(align justify)* | **Grid only:** Shorthand for setting `align-self` and `justify-self` in a single declaration. |
| **`order`** | ✅ | ✅ | `-1`, `0` *(default)*, `1`, `2` | Changes the **visual order** of an item on screen without modifying the HTML source code. |

## 2. Sizing & Spanning Properties

| Property | Flexbox | Grid | Key Values | What It Actually Does |
| :--- | :---: | :---: | :--- | :--- |
| **`flex-grow`** | ✅ | ❌ | `0` *(default)*, `1`, `2` | **Flexbox only:** Determines how much of the remaining empty space an item should absorb to grow wider/taller. |
| **`flex-shrink`** | ✅ | ❌ | `1` *(default)*, `0` | **Flexbox only:** Controls how much an item shrinks when space is tight (`0` prevents the item from squishing). |
| **`flex-basis`** | ✅ | ❌ | `auto`, `200px`, `50%` | **Flexbox only:** Sets the initial main size of an item *before* free space is distributed. |
| **`flex`** *(Shorthand)* | ✅ | ❌ | `1` *(1 1 0%)*, `0 1 auto` | Shorthand for `flex-grow`, `flex-shrink`, and `flex-basis` combined. |
| **`grid-column`** | ❌ | ✅ | `1 / 3`, `span 2`, `1 / -1` | **Grid only:** Specifies how many columns an item spans across (e.g., `1 / -1` spans the entire row). |
| **`grid-row`** | ❌ | ✅ | `1 / 3`, `span 2` | **Grid only:** Specifies how many rows an item spans vertically. |

## 3. The `margin: auto` Alignment Trick (Flexbox & Grid)

In both Flexbox and Grid, setting `margin: auto` on a **child item** absorbs all available free space in that direction, pushing the item to the opposite edge.

| Property | Target | Behavior & Practical Use Case |
| :--- | :---: | :--- |
| **`margin: auto;`** | Child | Absorbs free space equally on all four sides $\rightarrow$ **Perfectly centers** the item horizontally and vertically. |
| **`margin-left: auto;`** | Child | Absorbs all empty space on the left $\rightarrow$ Pushes the item (and any items after it) to the **far right** (e.g., Navbar Login button). |
| **`margin-right: auto;`** | Child | Absorbs all empty space on the right $\rightarrow$ Keeps the item on the left and pushes all subsequent siblings to the **far right**. |
| **`margin-top: auto;`** | Child | Absorbs all empty space above $\rightarrow$ Pushes the item to the **very bottom** in a column layout (e.g., sticky Footer). |
| **`margin-bottom: auto;`** | Child | Absorbs all empty space below $\rightarrow$ Keeps the item at the top and pushes all subsequent siblings to the **bottom**. |
