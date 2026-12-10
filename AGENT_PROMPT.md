# Using or Extending `nen-icons` with an AI Agent

Paste the prompt below into your coding agent to adopt `nen-icons` or author matching custom icons that pass the exact same visual and geometric checks.

```text
Use the NEN Studio Icon Pack (`nen-icons`, https://github.com/wrong-nebula/nen-icons, live specimen at https://icons.wrong.systems):
- 256 icons across 14 creative-software categories (512 SVGs total: `rounded/` and `sharp/`).
- Pure single-color `currentColor` monochrome — zero `stroke-opacity`, zero `fill-opacity`, zero grays, zero `stroke-dasharray`.
- Optional GPU-composited interruptible CSS micro-motion in `studio-icons-motion.css` + typed `<StudioIcon />` component in `StudioIcons.tsx`.

If you need to add or modify an icon in this pack, install and follow the `icon-design` skill by Jaksen Charles (@Jaksenc):
https://github.com/Jaksenc/icon-design

Contract for every new or edited icon:
1. `viewBox="0 0 24 24"`, optical safe area `2..22`, `stroke-width="2"`, `fill="none"`, `stroke="currentColor"`.
2. Ship both variants with matching metaphor and weight:
   - `rounded/<id>.svg`: `stroke-linecap="round"`, `stroke-linejoin="round"`.
   - `sharp/<id>.svg`: `stroke-linecap="square"`, `stroke-linejoin="miter"` (or `"bevel"` on acute tips), `stroke-linecap="butt"` on interior seams.
3. Pure monochrome `currentColor` only (no opacity, no grays, no dashes).
4. Keep icons static by default in dense toolbars; opt into micro-motion (`animate="hover"` or `animate="active"`) only on purposeful interactive controls (`cubic-bezier(0.23, 1, 0.32, 1)`, `<240ms`, transform-only, fine-pointer gated, `prefers-reduced-motion` safe).
5. Run `icon_tool.py check icons.json` and `icon_tool.py audit . --strict --use-size 16` and inspect rendered output on both dark and light surfaces at 48px and 16px before shipping.
```
