---
name: intertron-ui
description: "Use when adding or modifying screens, drawers, filters, inputs, selectors, menus, dialogs, tables, or any visual UI in Informe Operativo. Applies the project's corporate Fabric dashboard design system."
---

# Informe Operativo UI

This is the project-specific visual foundation for Informe Operativo. Apply it together with `app-design/SKILL.md` before creating or changing UI in `packages/frontend/src`.

## Visual direction

- Tone: corporate operational dashboard: clear, dense, calm, and focused on decisions.
- Signature detail: orange interaction accents against white surfaces and zinc text.
- Typography: `Plus Jakarta Sans`, already loaded and exposed through `font-sans`, `font-base`, and `font-heading`.
- Rhythm: use the 4px spacing tokens from `global.css` (`gap-200`, `p-400`, `p-500`, `p-600`, and similar) instead of arbitrary spacing.
- Avoid introducing a new visual language, purple gradients, decorative blobs, or browser-default controls.

## Approved visual language

### Palette

- Page and neutral surfaces: `bg-zinc-50`, `bg-white`, `bg-slate-*` where the surrounding component already uses slate.
- Primary text: `text-zinc-800` or `text-zinc-900`.
- Secondary text and labels: `text-zinc-500` or `text-slate-500`.
- Borders: `border-zinc-200`, `border-zinc-300`, or the existing semantic border tokens.
- Action and focus accent: `orange-600` / `#d97706`; hover uses `orange-700`, and soft selection uses `orange-50`.
- Do not add one-off colors. If a needed semantic color is missing from `global.css`, add the token there before using it.

### Dimensions and shape

- Standard interactive control: `min-h-10` or `h-10`, `rounded-lg`, compact horizontal padding, and `text-300`.
- Labels: uppercase, compact, medium weight, and light tracking, normally `text-200` with `tracking-[0.08em]`.
- Cards and sections: `rounded-xl`, subtle border, white surface, and `shadow-sm`.
- Popovers and menus: white surface, `rounded-lg`, thin border, `shadow-lg`, and bounded height with `max-h-60`.
- Calendar popovers: `rounded-2xl`, `shadow-2xl`, and enough padding to keep the calendar breathable.
- Drawers: full height, right aligned, `max-w-md`, white surface, left border, and `shadow-2xl`.

## Reusable controls

### Selectors and listboxes

Use `FilterSelect` for simple option selectors instead of introducing a native `<select>` or duplicating a custom listbox. It defines the project pattern:

- Button trigger with `aria-haspopup="listbox"`, `aria-expanded`, and a Lucide `ChevronDown`.
- Chevron rotates while the menu is open and the trigger receives an orange focus ring.
- Menu is positioned below the trigger with `z-20`, `mt-2`, `max-h-60`, `rounded-lg`, `border-zinc-200`, `bg-white`, and `shadow-lg`.
- Options use `rounded-md`, compact vertical padding, `text-300`, `hover:bg-zinc-50`, and `bg-orange-50` for the highlighted option.
- The active option uses `font-semibold`; the empty option must be explicit, such as `Todas las areas` or `Todos los estados`.
- Support pointer selection, outside-click dismissal, `Escape`, `ArrowUp`, `ArrowDown`, `Home`, `End`, and `Enter`.
- Preserve dependent-filter rules: changing a parent selection clears children that are no longer valid.

### Date controls

Use `DatePickerPopover` for date filters. It must keep dates in local calendar time, show `DD/MM/YYYY`, and use the calendar icon in the trigger.

- The month header has only `ChevronLeft` and `ChevronRight` navigation.
- Do not render a non-functional month/year dropdown chevron.
- Selected dates use `bg-orange-600 text-white`; today uses a soft orange surface.
- Keep `Hoy` and `Limpiar` actions visible and keyboard accessible.

## Drawers

- Every lateral filter screen must reuse `FilterDrawer`; do not duplicate its overlay, panel, header, or footer markup.
- Use the exact glass overlay `bg-zinc-900/40 backdrop-blur-sm` and close on overlay click and `Escape`.
- Header: title at the left and a visible icon-only close action at the right.
- The close action is only a `ChevronRight` icon with `h-6 w-6` inside a touch target; never render the word `Cerrar` in the drawer header.
- Body: `overflow-y-auto`, `p-500`, and a vertical `gap-400` rhythm.
- Group every control as label plus field; keep labels above controls.
- Footer: separated with a top border, right aligned on wider screens, with `Restablecer` first and the orange `Actualizar` action second using a refresh icon.
- Keep the drawer usable at narrow widths with `w-full max-w-md`; never allow controls or menus to force horizontal overflow.

## Component and accessibility rules

- Prefer an existing project component over a new near-duplicate. Add a reusable primitive when a pattern appears in two or more screens.
- Use Lucide icons for actions. Icon-only buttons require an accessible `aria-label`.
- Every form control needs a visible or screen-reader label, a visible focus state, and an intentional disabled state.
- Interactive menus must expose the correct ARIA role and selection state.
- Keep text inside stable control dimensions; truncate long selected values rather than expanding the layout.
- Handle loading, empty, and error states without replacing real data with invented values.
- Preserve the authenticated Fabric shell and existing data contracts when adding screens.

## Delivery checklist for new UI

1. Read this skill, `app-design/SKILL.md`, and the relevant existing component before editing.
2. Reuse `global.css` tokens and `FilterSelect` / `DatePickerPopover` where applicable.
3. Check desktop and narrow drawer layouts, including long labels and option lists.
4. Verify keyboard navigation, focus visibility, outside click, and `Escape` behavior.
5. Run focused diagnostics/tests first, then the applicable frontend typecheck, build, lint, and test commands.