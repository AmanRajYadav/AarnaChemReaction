# Aarna's Chemical Formula Builder

An interactive, single-file web game for learning the **valency criss-cross method** to write the formulae of ionic compounds (NCERT Class 10, Chapter 1 ions).

**▶ Play it:** https://amanrajyadav.github.io/AarnaChemReaction/

## How to play
1. Pick a **cation** and an **anion** from the dropdowns (or hit **Random pair**).
2. The valency of each ion is **hidden** (`?`) — recall it yourself.
3. Type your predicted formula (e.g. `Al2(SO4)3`) and press **Check & Criss-Cross**.
4. Watch the hidden charges reveal and cross over into subscripts, then see the
   ions bond into the compound. Score points and build a streak.

## The three rules it teaches
1. A subscript of **1** is never written.
2. Equal valencies **cancel** down (e.g. 2 & 2 → 1).
3. A polyatomic group (OH, NO₃, SO₄, CO₃) with a subscript > 1 gets **brackets**.

## Ions included
- **Cations:** Na⁺, K⁺, Mg²⁺, Ca²⁺, Ba²⁺, Zn²⁺, Pb²⁺, Al³⁺
- **Anions:** Cl⁻, OH⁻, O²⁻, SO₄²⁻, NO₃⁻, CO₃²⁻

## Running locally
It's a single self-contained file — just open `index.html` in any modern browser.
No build step or dependencies (web fonts load from Google Fonts when online).

## Tech
Plain HTML, CSS, and vanilla JavaScript. Animations use the Web Animations API and SVG.
