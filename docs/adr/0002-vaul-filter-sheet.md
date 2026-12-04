# 0002. Vaul for the mobile filter sheet

## Status

Accepted

## Context

The hikes list filter UI on phones needs a bottom sheet with swipe-to-dismiss, backdrop fade, and focus trap/restore. The previous custom sheet had none of those gestures and used history `pushState` / `popstate` for open/close.

## Decision

Use [Vaul](https://vaul.emilkowal.ski/) (MIT) for the mobile filter sheet only (`<800px`). Keep the inline filters at `≥800px`. Do not drive open/close through browser history; Apply/Clear still update the filter query via `router.replace`.

## Alternatives

Hand-rolled drag/scroll/dismiss and focus management would recreate work Vaul already ships. Silk and similar paid/drawer kits add weight and licensing overhead we do not need for a single-height sheet.

## Consequences

We take a small dependency (`vaul`, which pulls `@radix-ui/react-dialog`). Sheet enter/exit and overlay fade follow Vaul defaults instead of the old `sheet-up` / `sheet-fade` keyframes. Styling stays Trailbook cream/forest via classNames on Vaul primitives.
