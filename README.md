# Kravio

A simple, minimalist chargeable weight calculator for students and small businesses. Compare shipping methods side by side in seconds — no external libraries, single-file HTML/CSS/JS.

**Live:** [https://canareloral.github.io/kravio/](https://canareloral.github.io/kravio/)

## Features

- **Side-by-side comparison:** Air cargo (÷6000), DHL Express (÷5000), and Sea LCL (CBM / W/M) in one view
- **Multi-box support:** Add different box sizes and quantities to calculate total actual weight, volume (m³), and chargeable weight
- **Optional cost estimator:** Enter your own unit rate (per kg, lb, or W/M) in EUR (€), USD ($), or GBP (£)
- **Metric & Imperial units:** Supports cm/kg and in/lb (divisors: air 166, DHL Express 139)
- **Copy result:** Copy a formatted summary of your calculation to the clipboard with one click
- **Calculation history:** Saves your last 5 calculations locally in the browser (`localStorage`)
- **Bilingual & theme persistence:** English (EN) and Lithuanian (LT) support with Dark/Light mode, both saved automatically
- **Responsive design:** Clean two-column layout on desktop, mobile-friendly on phones

## Formulas

- **Air cargo:** `L × W × H (cm) ÷ 6000` — total volumetric weight of the shipment is compared with total actual weight; the higher value is billed.
- **DHL Express:** `L × W × H (cm) ÷ 5000` — compared box by box, then summed.
- **Sea LCL:** Volume in `m³ (CBM)` is compared with weight in metric tonnes (`1000 kg = 1 tonne`). The higher value is the revenue ton (**W/M**).
- **Imperial divisors (`in/lb`):** Air cargo `÷ 166`, DHL Express `÷ 139`.

*Estimates only. Carriers may round up, apply minimum charges, or use a different divisor. Always confirm with your carrier.*

## Built with

HTML, CSS, JavaScript, GitHub Pages. Built with AI assistance while learning to code.
