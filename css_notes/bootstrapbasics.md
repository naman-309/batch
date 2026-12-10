# Bootstrap Utility & Form Classes

## 1. Layout & Utility Classes

### A. Container Classes
Used to control page width.

| Class | Purpose |
| :--- | :--- |
| `container` | Centered responsive container |
| `container-fluid` | Full-width container |
| `container-lg` | Responsive container from large breakpoint |

**Example:**
```html
<div class="container">
  <h2>Hello Bootstrap</h2>
</div>
```

---

### B. Display Classes

| Class | Purpose |
| :--- | :--- |
| `d-flex` | Display flex |
| `d-block` | Display block |
| `d-inline` | Display inline |
| `d-none` | Hide element |
| `d-grid` | Display grid |

**Example:**
```html
<div class="d-flex">
  <div class="card">Card 1</div>
  <div class="card">Card 2</div>
</div>
```

---

### C. Flex Classes
These are very commonly used for alignment and layout direction.

| Class | Purpose |
| :--- | :--- |
| `flex-row` | Horizontal direction |
| `flex-column` | Vertical direction |
| `justify-content-center` | Center horizontally |
| `justify-content-between` | Space between items |
| `align-items-center` | Center vertically |
| `flex-wrap` | Move items to next row |

**Example:**
```html
<div class="d-flex flex-row justify-content-between align-items-center">
  <div>Left</div>
  <div>Right</div>
</div>
```

---

### D. Spacing Classes
Bootstrap uses `m` for margin and `p` for padding. Spacing values usually range from `0` to `5`.

| Class | Meaning |
| :--- | :--- |
| `m-3` | Margin all sides |
| `mt-3` | Margin top |
| `mb-3` | Margin bottom |
| `ms-3` | Margin start |
| `me-3` | Margin end |
| `p-3` | Padding all sides |
| `px-3` | Horizontal padding |
| `py-3` | Vertical padding |

---

### E. Colors and Backgrounds

| Class | Purpose |
| :--- | :--- |
| `text-primary` | Primary text |
| `text-danger` | Red text |
| `text-success` | Green text |
| `bg-primary` | Primary background |
| `bg-dark` | Dark background |
| `bg-light` | Light background |
| `text-white` | White text |

---

### F. Width and Height

| Class | Purpose |
| :--- | :--- |
| `w-25` | 25% width |
| `w-50` | 50% width |
| `w-75` | 75% width |
| `w-100` | 100% width |
| `h-100` | 100% height |

---

## 2. Bootstrap Form Classes
Let's learn the most commonly used form classes.

### Example: Registration Form
* **Full Name** — *Bootstrap class:* `form-control`
* **Email** — *Bootstrap class:* `form-control`
* **Password** — *Bootstrap class:* `form-control`
* **Gender** — Select gender (*Bootstrap class:* `form-select`)
* **Register** — *Bootstrap class:* `btn btn-primary`

*(Visual example of a Bootstrap-style form)*

### Important Form Classes

| Class | Usage |
| :--- | :--- |
| `form-label` | Label styling |
| `form-control` | Text, email, password inputs |
| `form-select` | Dropdown |
| `form-check` | Checkbox wrapper |
| `form-check-input` | Checkbox input |
| `form-check-label` | Checkbox label |
| `form-control-lg` | Large input |
| `form-control-sm` | Small input |
| `btn` | Button styling |
| `btn-primary` | Primary button |
