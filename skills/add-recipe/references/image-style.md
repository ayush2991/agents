# Generating Recipe Hero Images

When generating hero images for `culinary-canvas` recipes, follow the editorial food-blog aesthetic established in `images/` (for example, `images/sweet-potato-pulusu.jpg`, `images/egg-curry.png`, and `images/palak-matar-dal.jpg`).

## Style Guidelines

- **Orientation:** Portrait (`3:4` or `4:5` aspect ratio).
- **Photography style:** High-quality, rich editorial food blog photography with warm natural window side-lighting and a shallow depth of field.
- **Dish presentation (foreground):**
  - Serve in a rustic speckled stoneware ceramic bowl or deep earthenware dish.
  - Depict the dish accurately using the recipe's actual ingredients, textures, cuts, and colors (e.g., exact vegetable shapes, skin colors, broth glossiness, and visible tempering/garnishes).
  - Add subtle wisps of steam for hot dishes.
- **Setting & props:**
  - Dark, rustic weathered wooden table.
  - Optionally include a small complementary side (such as steamed white rice) or a rustic spoon partially visible at the edge.
- **Background raw ingredients:**
  - Softly out of focus, but clearly recognizable raw ingredients from the recipe arranged naturally behind the hero bowl (whole produce, halved aromatics, small stoneware dishes of spices/pastes, fresh herbs).
- **Clean output:** No text, watermarks, or logos.

## Prompt Template

```text
Generate a single high-quality food photography image for a recipe blog in portrait orientation (3:4 or 4:5 aspect ratio).

Subject: <Recipe Name> (<short dish description>).
- Hero dish in the foreground: A rustic speckled stoneware ceramic bowl or deep earthenware serving bowl filled with <exact description of dish texture, broth/sauce color, main ingredients, and cuts>.
- Visible finishing touches on top: <tempering, spices, herbs, garnishes>. Subtle wisps of steam rising from the hot dish (if served hot).
- Surface & mood: Dark rustic weathered wooden table, warm natural window side-lighting, shallow depth of field, rich editorial food blog photography style.
- Background (softly out of focus, clearly recognizable raw ingredients): <list key raw ingredients, produce, spices, pastes, and herbs from the recipe>. Optionally include a small side bowl (e.g., rice) or rustic spoon partially visible at the edge.

Do not include any text, watermarks, or logos.
```

## Saving & Inspection Checklist

1. Save the generated image in `images/<slug>.<ext>` (matching the file's actual extension, e.g., `.jpg` or `.png`).
2. Inspect the generated image before finishing to confirm:
   - Ingredients, cuts, and colors match the recipe accurately.
   - Portrait orientation, warm side-lighting, and rustic stoneware aesthetic match the gallery.
   - No text, watermarks, or logos appear.
3. Link it via `image: "images/<slug>.<ext>"` in `recipes/<slug>.js`.
