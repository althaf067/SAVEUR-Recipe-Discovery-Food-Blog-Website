# SAVEUR — Recipe Discovery & Food Blog Website

A warm, elegant food blog and recipe discovery website with a soft organic aesthetic, recipe modal popups, category filtering, live search, and a newsletter section.

---

## 🎨 Design Concept

**Theme:** Warm organic editorial — cream, terracotta, sage, and rich brown  
**Aesthetic:** Refined food magazine meets modern web app  
**Mood:** Inviting, appetizing, cozy, trustworthy

---

## 🚀 Features

| Feature | Description |
|---|---|
| Hero Section | Split layout with animated floating food cards and community stats |
| Recipe Grid | 3-column card grid with hover lift effects |
| Category Filter | Pill-style category tabs that filter visible recipes |
| Live Search | Real-time recipe name/category filtering as you type |
| Save Recipes | Heart toggle button on each recipe card |
| Recipe Modal | Click any recipe for a full popup with ingredients |
| Featured Section | Full-bleed dark callout with chef's pick + info cards |
| Newsletter | Clean email signup form |
| Scroll Reveal | Observer-powered smooth entry animations |
| Responsive | Stacks cleanly from desktop → tablet → mobile |

---

## 📁 File Structure

```
website2-recipes/
└── index.html       ← Complete self-contained website (HTML + CSS + JS)
```

---

## 🛠️ Technology Stack

- **HTML5** — Semantic structure
- **CSS3** — Custom properties, CSS Grid, Flexbox, animations
- **Vanilla JavaScript** — Modal system, filter, search, save toggle, scroll reveal
- **Google Fonts** — Cormorant Garamond, Outfit, Playfair Display

---

## 🖥️ How to Run

No build step needed:

```bash
# Option 1: Open directly
open index.html

# Option 2: Local server
python3 -m http.server 3000
# Visit: http://localhost:3000
```

---

## 📐 Sections

1. **Navigation** — Sticky top bar with logo, links, and live search input
2. **Hero** — Split layout with feature recipe card + floating info badges + stats
3. **Categories** — Scrollable pill-row filter (All, Pasta, Salads, Soups, etc.)
4. **Recipe Grid** — 6 recipe cards with save, difficulty badge, meta info
5. **Featured Recipe** — Full-bleed dark block with chef's pick
6. **Newsletter** — Email signup with submit button
7. **Footer** — 4-column links grid with brand statement

---

## 🍳 Built-In Recipes

| Recipe | Category | Time | Difficulty |
|---|---|---|---|
| Pasta al Limone | Pasta · Italian | 20 min | Easy |
| Classic Greek Salad | Salad · Mediterranean | 10 min | Easy |
| White Miso Ramen | Soup · Japanese | 45 min | Medium |
| French Lemon Tart | Dessert · French | 2 hrs | Advanced |
| Fancy Avocado Toast | Breakfast · Modern | 15 min | Easy |
| Prawn Tacos with Mango Salsa | Seafood · Mexican | 30 min | Medium |

---

## 🎨 Color Palette

| Name | Hex | Usage |
|---|---|---|
| Background | `#faf7f2` | Page background |
| Surface | `#ffffff` | Cards |
| Brown | `#2c1a0e` | Primary text, dark elements |
| Terracotta | `#c4622d` | Accent, highlights, CTA |
| Tan | `#8b6f47` | Secondary accents |
| Sage | `#7a8c6e` | Easy difficulty badge |
| Cream | `#e8dcc8` | Subtle backgrounds |
| Muted | `#9a8a78` | Subdued text |

---

## 📱 Responsive Breakpoints

- **Desktop (>960px):** Full 2-column hero, 3-column recipe grid
- **Tablet (≤960px):** Hidden hero visual, 2-column recipes, stacked newsletter
- **Mobile (≤640px):** Single column everything, full-width modals

---

## ✏️ Customization

### Add a new recipe:
1. Add a new `.recipe-card` div to `#recipesGrid` with appropriate `data-category`
2. Add the recipe data to the `recipes` JS object with matching key

### Change color scheme:
Update the CSS variables in `:root` — all colors are centrally managed.

### Connect a backend:
Replace the static `recipes` JS object with a `fetch()` call to your API endpoint.

---

## 🔧 JavaScript Functions

| Function | Description |
|---|---|
| `openModal(id)` | Opens recipe detail modal by recipe key |
| `closeModal()` | Closes the modal overlay |
| `toggleSave(e, btn)` | Toggles heart save button on a card |
| `filterByCategory(cat, el)` | Shows/hides cards by category |
| `filterRecipes(val)` | Live search by recipe name/category |

---

## 📄 License

MIT — Free to use and modify for personal or commercial projects.
