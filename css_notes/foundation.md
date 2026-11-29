# 🎨 CSS Study Notes (Beginner Friendly)

---

## 1. CSS Fundamentals

**CSS (Cascading Style Sheets)** controls the visual styling and layout of HTML elements on a webpage.

### 🔹 Styling Rules
Every CSS rule has two main parts:
* **Selector:** Targets the HTML element you want to style.
* **Declaration Block:** Contains `property: value;` pairs inside curly braces `{}`.

### 🔹 Types of Selectors
| Selector | Syntax | Example | Description |
| :--- | :--- | :--- | :--- |
| **Element** | `tag` | `p { }` | Targets all `<p>` tags on the page. |
| **Class** | `.classname` | `.box { }` | Targets multiple elements with `class="box"` (reusable). |
| **ID** | `#idname` | `#header { }` | Targets one unique element with `id="header"`. |

### 🔹 Cascade & Specificity
When multiple CSS rules target the same element, CSS decides which style applies using two rules:
1. **Specificity (Priority Order):** `Inline Style` > `ID (#)` > `Class (.)` > `Element (tag)`
2. **Source Order:** If two rules have the exact same specificity, the one written **last** wins.

### 🔹 Basic Properties
* `color` – Sets text color.
* `background-color` – Sets background color.
* `font-size` – Sets text size.
* `text-align` – Aligns text (`left`, `center`, `right`).

### 💻 Example:
```css
/* Element Selector */
p {
  color: gray;
}

/* Class Selector (Wins over 'p' because class has higher specificity) */
.highlight {
  color: blue;
  background-color: lightyellow;
  font-size: 18px;
  text-align: center;
}