---
title: Food
permalink: /guide/food/
---

[← User guide]({{ '/guide/' | relative_url }})

From version **0.6**, DailyFixer counts calories: snap your plate or say what you ate, and Today shows where you are.

## Where you are
The **Food** card on Today: "1,240 of 2,000 kcal · 760 left", a bar, and protein / carbs / fat when known. Tap it for the Food screen. Menu → **Hide from Today** turns the tracker off (Settings → Food turns it back on).

## Add food
| Way | How |
|---|---|
| Photo | camera button on the card → take or choose a photo → check the items → **Save** |
| Barcode (0.6.2) | barcode button on the card → point the camera at the code on the pack → pick the pack serving or 100 g, or type the grams → **Save**. See [Barcodes](#barcodes) |
| In words | **+** → "2 eggs, toast and a latte" → **Estimate** → check → **Save** |
| Quick add / voice | "burger 500 kcal", "овсянка 350 ккал", "баница 400 kcal"; with AI also "ate a burger", "съел борщ" |
| Without AI | **+** → "Oatmeal 350" (food and kcal), or tap a **recent food** chip |

Every item can be edited before saving: name, amount, kcal, protein / carbs / fat, and the meal (picked from the time of day). Undo right after saving.

Protein, carbs and fat take one decimal since 0.6.2: "12.5" or "12,5" (shown with the decimal sign of the app language). Calories and targets stay whole numbers.

## Barcodes {#barcodes}
From version **0.6.2**: the barcode button sits next to the camera on the Food card, in the add sheet and on the Food screen.

| | |
|---|---|
| Camera | finds EAN-13, EAN-8, UPC-A and UPC-E codes on the device; torch button for dark kitchens |
| **From photo** | a gallery photo with a barcode (Android, iPhone, Mac) |
| **Type the number** | the digits under the bars; the only way on Windows and Linux |
| Product screen | name, brand, values per 100 g; amount as the pack serving, 100 g or your grams; calories and protein / carbs / fat update as you type; meal; **Save** (Undo right after) |
| Product logged before | found in your own entries first ("From your earlier entries"), even offline; nothing is sent. Since 0.6.3 it shows the exact values per 100 g from the pack, also after a small portion (Nutella after 15 g: protein 6.3 g, not 6 g); if you corrected the entry, your numbers are used. A product logged on another device: values worked out from that entry |
| Not found / no connection | **Enter from label** (kcal and macros per 100 g from the pack), or describe it in words, or take a photo |

Product data comes from [Open Food Facts](https://world.openfoodfacts.org), a free database filled in by volunteers (shown as "Data: Open Food Facts (ODbL)"). Only the barcode digits are sent ([privacy]({{ '/privacy' | relative_url }})). Values on the pack win: if they differ, edit the entry.

## Photos and AI
Photos and estimates use the AI you set in Settings → AI ([Your own AI server]({{ '/guide/own-server/' | relative_url }}) works too):

| AI mode | Photos |
|---|---|
| Own key | Claude, OpenAI, Gemini (free tier) or Grok; not DeepSeek or OpenCode Zen |
| My server / Ollama | a model that can see images, for example `qwen2.5vl:7b`, chosen as the model in Settings → AI ([details]({{ '/guide/own-server/#food-photos' | relative_url }})) |
| Off / On-device | describe in words or type kcal |

The photo is shrunk, sent once to that engine and dropped; DailyFixer never stores it. Before the first photo to a cloud provider, the app tells you which one. Estimates can be off: check portions before saving.

## Daily target
Settings → Food → **Daily target**: type a number, or use the **Target calculator** (age, height, weight, activity, goal). Only the result is saved, not your body data. Protein, carbs and fat targets are optional.

## History and stats
Food screen → **Day**: entries by meal, ← → for other days; tap to edit, swipe to delete (Undo).
**Stats**: 7 or 30 days of bars against your target, average per day, days logged, days on target (±10 %), energy from protein / carbs / fat, most eaten foods.

No XP and no warnings: going over shows plainly ("120 kcal over").
