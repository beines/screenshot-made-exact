<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Project rules (MesaFlow AI)

- Screens live in `src/modules/<module>/`; route files in `src/routes/` only wire head, search params and the module's page. Why: the product is built one module at a time.
- Operational math lives in pure functions under `src/lib/operations/` and never imports AI code; a future AI layer reads their results. Why: calculations must be auditable apart from the model.
- All restaurant data flows through `src/modules/shared/` (types, `demo-data.ts`, reducer, provider). Types mirror future database rows, so moving to Lovable Cloud replaces the data source, not the screens.
- State transitions stay in the pure reducer `restaurant-state.ts`: no clock reads or random ids (SSR-safe). Times are "HH:mm" strings stamped from the state's demo clock.
- Sidebar entries for modules not built yet are plain text with "Em breve", never links or buttons.
