# Project Pulse implementation plan

## Summary

**Goal:** Give Mona a clear at-a-glance view of project ownership, status, recent activity, and priority through a polished, responsive Project Pulse dashboard.

Build it as a lightweight static app that renders project cards from JSON and opens through a VS Code launch configuration. Keep the implementation aligned with the repository brief and existing agent-team workflow; avoid unnecessary frameworks or dependencies.

## File assignments

| File | Owner | Assignment |
| --- | --- | --- |
| `app/index.html` | Coder | Create the semantic page structure, load the project data, render project cards, and show loading, empty, and error states. Use the exact title **Project Pulse**, reference the stylesheet and JSON data, and provide `.dashboard` and `.project-card` hooks. |
| `app/styles.css` | Designer | Style the responsive dashboard and cards, including readable hierarchy, status badges, priority treatment, focus states, and accessible contrast. Use `.dashboard` and `.project-card` as stable hooks. |
| `app/project-data.json` | Coder | Define a strict JSON `projects` array with multiple representative records. Each record must include `name`, `owner`, `status`, `recentActivity`, and `priority`. |
| `.vscode/launch.json` | Coder | Add strict JSON configuration named **Run Project Pulse Dashboard**, run `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app`, and open `http://localhost:%s/index.html`. |

## Responsibilities

- **Planner:** Confirm requirements, data shape, dependencies, edge cases, and validation; this plan does not implement files.
- **Designer:** Own the dashboard's visual direction and `app/styles.css`. Ensure responsive layout, clear information hierarchy, accessible contrast and focus, and status/priority cues that do not rely on color alone. Validate the styling against the actual markup and report tradeoffs.
- **Coder:** Own `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`. Implement JSON loading and card rendering with explicit loading, empty, and failure states; keep JSON and launch configuration strict and validate behavior.
- **Orchestrator:** Assign the file scopes, coordinate phases and integration, verify all file references and hooks agree, and report the integrated outcome.

## Implementation phases

1. **Confirm requirements and data contract.** Review `.github/project-pulse-brief.md`; settle the required project fields and consistent status/priority values. This must happen before implementing data rendering and final styling.
2. **Create the data and page structure.** Coder creates `app/project-data.json` and `app/index.html`. The HTML consumes the agreed fields, renders multiple `.project-card` elements within `.dashboard`, and handles loading, empty, malformed, or unavailable data.
3. **Style and integrate the dashboard.** Designer styles `app/styles.css` against the agreed hooks and markup. Coder integrates only as needed for behavior and coordinates any changes that could overlap Designer-owned CSS.
4. **Add the runnable-app configuration.** Coder creates `.vscode/launch.json` with the specified server command, working directory, name, and URL. The app files must exist before validating launch behavior.
5. **Integrate and validate.** Orchestrator confirms the data, HTML, CSS, and launch configuration agree, then validates the running dashboard and records any remaining limitations.

### Dependencies between files

- `app/index.html` fetches and renders `app/project-data.json`; its rendering logic depends on the JSON field names and shape agreed in Phase 1.
- `app/index.html` links to `app/styles.css` and supplies the `.dashboard` and `.project-card` hooks that the Designer styles. Final styling depends on those hooks and the resulting markup.
- `.vscode/launch.json` serves the `app/` directory, where `app/index.html`, `app/styles.css`, and `app/project-data.json` must be available. Validate the launch configuration after those app files exist.

### Parallel work decisions

- After the data contract and CSS hooks are agreed, Designer can work on `app/styles.css` while Coder prepares `app/project-data.json` and implements `app/index.html`; their file ownership is separate.
- Coder can prepare `.vscode/launch.json` independently once the `app/` working-directory and launch contract are settled, but test it only after the app files exist.
- Do not parallelize final styling against an unknown DOM structure or rendering against unsettled field names. Keep integration and final validation sequential after the separate work is ready.

## Edge cases

- Missing, malformed, or unavailable JSON must produce a clear error state rather than a blank dashboard.
- An empty `projects` array should have an informative empty state.
- Handle long project names, owner names, and activity text without breaking the layout.
- Use consistent status and priority values; make their meaning understandable without color alone.
- Support narrow screens and browser panels, visible keyboard focus, readable contrast, and reduced-motion or high-contrast preferences where relevant.
- Serve the app over HTTP; opening it directly through `file://` may prevent JSON loading.
- The launch server may find port 5500 occupied; surface the launch failure rather than implying the dashboard loaded.
- Ensure launch opens `index.html`, not a directory listing.

## Validation expectations

### Static checks

- `app/index.html` exists, has the exact title **Project Pulse**, references `styles.css` and `project-data.json`, and uses `.dashboard` and `.project-card`.
- `app/styles.css` defines `.dashboard` and `.project-card`, includes responsive layout and clear card treatment, and provides visible focus and accessible status/priority presentation.
- `app/project-data.json` parses as strict JSON, has a top-level `projects` array, and each record includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `.vscode/launch.json` parses as strict JSON and contains the exact launch name, command, working directory, and `serverReadyAction` URL specified above.

### Runtime checks

- Start the dashboard through the launch configuration and confirm it opens the frontend at `http://localhost:5500/index.html`.
- Confirm multiple project cards render with all required fields and that the layout adapts to narrow widths.
- Confirm reload works, and exercise empty data and JSON-load failure to verify useful states.

## Open questions

- Are status labels and priority values prescribed by the brief, or should the team agree on a small canonical set?
- Is an optional short project `summary` field useful, or should the data remain limited to the required fields?
- Are filters or sorting explicitly required? If not, leave them out of the initial implementation.
