Read 'AGENTS.md' before starting.

We're adding the design system and UI primitive components

Install and configure `shadcn/ui`

Add these shadcn components:
- Button
- Card
- Dialog
- Input
- Tabs
- Textarea
- ScrollArea

Do not modify the generated `components/ui/*` files after installation

Also install `lucide-react`

Create `libs/utils.ts` with a reusable `cn()` heleper for merging Tailwind Classes

Ensure all components match the existing dark theme in `globals.css`

### Check when done
- all components import without errors
- `cn()` works properly
- No defualt Light Styling appears