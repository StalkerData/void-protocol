# VOID PROTOCOL

**Tactical Interface Suite for VS Code**

Void Protocol is a comprehensive collection of high-performance themes designed for long coding sessions. From the radioactive decay of the Exclusion Zone to the deep silence of the abyss, this suite offers optimized semantic highlighting, ergonomic contrast, and distinct visual hierarchies.

![Void Protocol Preview](img/img1.png)

## 📡 The Protocol Manifest (Theme Families)

This extension is not just a random pack; it is organized into four distinct visual families, each serving a specific purpose and lighting condition. Most themes come in two variants: **Plain** (No font styles, pure color) and **Styled** (Italics, bolds, and underlines for semantic depth).

### ☢️ 1. Zone Family (S.T.A.L.K.E.R. Inspired)
*Original design inspired by the atmosphere of "Shadow of Chernobyl".*
*   **Concept:** Industrial decay, radioactive neon, and rusted metal.
*   **Palette:** Charcoal Grey background (`#181A1B`) with Toxic Green, Rust Orange, and Blood Red accents.
*   **Themes:**
    *   `Zone Shadow`: Brutalist, flat, distraction-free.
    *   `Zone Anomaly`: Rich text styles for deep immersion.

### 🌑 2. Silence Family (Easy Eyes)
*Evolved from the "Adonis" architecture.*
*   **Concept:** Deep space and soft nebulas. Low contrast backgrounds with pastel neon syntax to reduce eye strain during night shifts.
*   **Themes:**
    *   `Silence Dark` / `Styled`: The balanced standard.
    *   `Silence Deep` / `Styled`: Darker, higher contrast.
    *   `Silence Abyss` / `Styled`: A cold, deep blue void background.

### 💥 3. Emission Family (High Fidelity)
*A 9-color evolution of the classic Adonis palette.*
*   **Concept:** Psychic energy explosion. A richer color spectrum that differentiates between Classes, Types, Properties, and Variables with surgical precision.
*   **Themes:**
    *   `Emission`: Pure color logic.
    *   `Emission Styled`: Full semantic hierarchy with font styles.

### ⚠️ 4. Radiation Family (High Contrast)
*Restoration of the "Julia / Monokai Vibrant" legacy.*
*   **Concept:** Maximum visibility. Sharp, vibrant colors (Neon Green, Hot Pink) on a dark background. Perfect for bright rooms or projectors.
*   **Themes:**
    *   `Radiation`: The classic vibrant look, modernized for Python/Julia.
    *   `Radiation Styled`: Enhanced with modern semantic font styles.

## 📸 Visuals With Theme Shadow 

| Anomaly Theme | Shadow Theme |
| :---: | :---: |
| ![Anomaly Theme](img/img2.png) | ![Shadow Theme](img/img3.png) |

## 🔧 Recommended Settings

To get the full "Void Protocol" experience, especially with the **Styled** variants, we recommend enabling semantic highlighting in your `settings.json`:

```json
"editor.semanticHighlighting.enabled": true,
"editor.tokenColorCustomizations": {
    "textMateRules": []
}
```
---
## ⚖️ Credits & Attribution

**Void Protocol** is a mix of original designs and heavily modernized forks of open-source projects. We believe in giving credit where it is due.

*   **The Zone Family** is an original creation by the Void Protocol team.
*   **The Silence & Emission Families** are evolved forks based on the **Adonis Theme** by [Saeed Nazari](https://marketplace.visualstudio.com/items?itemName=saeed-nazari.adonis-theme).
*   **The Radiation Family** is an evolved fork based on **Julia Color Themes** by [Cameron Bieganek](https://github.com/CameronBieganek/julia-color-themes).

## 📄 License

This project is licensed under the **MIT License**.

*   Original Adonis Theme: MIT License.
*   Original Julia Color Themes: MIT License.
*   Void Protocol modifications and new themes: MIT License.
---