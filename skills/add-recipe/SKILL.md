---
name: add-recipe
description: >-
  Use this skill when the user wants to add a new recipe to the culinary-canvas
  website from a rough draft (notes, bullet points, voice transcript, external
  URL, or recipe photo/screenshot). It distills the draft into a concise,
  house-style recipe entry, wires it into index.html, generates and inspects a
  portrait editorial hero image, and runs repository validation checks.
---

# Add Recipe to Culinary Canvas

Turn a rough recipe draft into a concise, validated recipe entry in `culinary-canvas` with a matching hero image.

## Workflow

### 1. Parse the Rough Draft

Handle whichever input format the user provides:

- **Notes, bullet points, or voice transcript:** Extract the dish name, ingredients, quantities, timings, and key technique steps. Clean up dictation artifacts and filler words.
- **External URL:** Fetch the page content and distill it into the house style below. Never copy blog prose verbatim. Save the source URL in `references`.
- **Photo or screenshot:** Inspect the image visually to transcribe ingredients, quantities, and steps. Flag any text that is illegible or uncertain.

### 2. Infer Defaults & Check Existing Recipes

1. Find the next available unique integer `id`:
   ```bash
   grep -h "id:" recipes/*.js | grep -o '[0-9]*' | sort -n | tail -1
   ```
2. Infer sensible defaults for any missing metadata:
   - `category`: Match one of the home collections in `js/filters.js` (`curry`, `mains`, `breakfast`, `appetizer`, `side`, `dip`, `beverage`, `dessert`).
   - `time`, `servings`, and `difficulty` (`Easy`, `Medium`, `Hard`).
   - `tags`: Check **every** ingredient against the valid filter buttons in `index.html`:
     - `gluten-free` — exclude if wheat, semolina/semiya/vermicelli, regular pasta, regular soy sauce, flour, etc. are present.
     - `dairy-free` — exclude if milk, ghee, butter, cream, yogurt, paneer, cheese, whey, etc. are present.
     - `caffeine-free` — **only** apply to recipes in **The Café: Sips & Sweets** collection (`category`: `beverage` or `dessert`), and exclude if tea, chai, coffee, matcha, cocoa, chocolate, etc. are present.
3. Only pause to ask the user when the dish itself or a critical ingredient/step is genuinely ambiguous. Otherwise proceed and list all inferred defaults and assumptions in the final summary.

### 3. Write Concise, House-Style Recipe Data

- **`description`:** Short and punchy, `<= 65` characters so it fits within the 2-line card clamp without truncating.
- **`ingredients`:** Default to structured objects `{ amount, unit, rest, note }`:
  - Use `amount: null, unit: ""` for unmeasured ingredients (e.g., pinch of salt, jaggery to taste).
  - Use `note` for prep details, substitutions, `"optional"`, or `"to taste"` (never scaled).
  - Normalize numeric amounts to decimals (`0.5`, `0.25`, `0.125`) matching existing recipes.
- **`instructions`:**
  - Keep steps brief, direct, and **unlabeled** — avoid `"Label: ..."` prefixes.
  - Prefer one clear action per step (short individual steps over fewer verbose ones).
  - Strip obvious appliance and prep mechanics: do not explain how to seal, open, or vent an Instant Pot, how to rinse rice until water runs clear, or how to preheat/operate an air fryer beyond temperature and time.
- **`references`:** Include source URLs or reference image paths (`images/...`) when applicable; otherwise `[]`.

### 4. Create the Recipe File & Wire It Into `index.html`

1. Create `recipes/<slug>.js` (lowercase kebab-case filename matching the dish title):

```javascript
(function () {
  const recipe = {
    id: <next available integer>,
    title: "Recipe Name",
    description: "One-line description (<= 65 chars)",
    category: "curry|mains|breakfast|appetizer|side|dip|beverage|dessert",
    tags: ["tag1", "tag2"],
    time: "XX min",
    servings: "X",
    difficulty: "Easy|Medium|Hard",
    image: "images/<slug>.jpg", // omit only if no image is added
    references: [],
    ingredients: [
      { amount: 1, unit: "cup", rest: "water" },
      { amount: null, unit: "", rest: "salt", note: "to taste" },
    ],
    instructions: ["Step 1.", "Step 2."],
  };

  if (typeof window.registerRecipe === "function") {
    window.registerRecipe(recipe);
  } else {
    window.__preRegisteredRecipes = window.__preRegisteredRecipes || [];
    window.__preRegisteredRecipes.push(() => recipe);
  }
})();
```

2. Add `<script src="recipes/<slug>.js"></script>` to `index.html` **before** `<script src="js/utils.js"></script>`.

### 5. Generate & Inspect the Hero Image (Default)

Unless the user opted out or supplied an existing image:

1. Read [references/image-style.md](./references/image-style.md) for the editorial food-blog guidelines and prompt template.
2. Generate a single portrait (`3:4` or `4:5`) image depicting the dish's actual ingredients, textures, cuts, colors, and garnishes.
3. Save it to `images/<slug>.<ext>` matching the file's actual format (`.jpg`, `.png`, etc.).
4. Visually inspect the generated image to confirm it accurately matches the recipe ingredients and style guidelines with no text, watermarks, or logos. Regenerate if anything is noticeably off.
5. Link it via `image: "images/<slug>.<ext>"` in `recipes/<slug>.js`.

### 6. Verify & Summarize

1. Run the repository checks:
   ```bash
   npm run validate && npm test && npm run lint && npm run format:check
   ```
2. Fix any errors or warnings (description length > 65 chars, unmapped category, invalid tag, missing script or image reference, lint/format issues).
3. Only start a server or inspect the card/modal in a browser if the user explicitly requests it.
4. Provide a concise summary listing:
   - Files created/modified (`recipes/<slug>.js`, `index.html`, `images/<slug>.<ext>`)
   - Assigned `id`, `slug`, `category`, and `tags`
   - Any inferred defaults or assumptions
   - Hero image inspection outcome
   - Validation/test/lint/format results
