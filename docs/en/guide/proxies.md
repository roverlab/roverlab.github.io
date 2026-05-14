# Proxies

The Proxies page is where you select nodes and run latency tests.

## Switching Nodes

1. Click the group tabs at the top (e.g., `PROXIES`, `Auto Select`)
2. Click the node card you want to use
3. The selected node will be highlighted

Node selection behavior varies by group type:

| Group Type | Behavior | Description |
|------------|----------|-------------|
| Selector | Manual node selection | You decide which node to use |
| URLTest | Auto-selects the lowest-latency node | Auto-tests and picks the best on group switch |

!!! tip "URLTest Groups"
    URLTest groups automatically test and select the lowest-latency node. You can still manually switch, but the next test may switch back to the optimal node.

## Latency Test

Click the **Test** button to run a concurrent latency test on all visible nodes.

Results are color-coded:

| Color | Latency | Description |
|-------|---------|-------------|
| Green | < 200ms | Low latency — recommended |
| Yellow | 200 ~ 500ms | Medium latency |
| Red | > 500ms or timeout | High latency or unavailable |

## Search Nodes

Click the search icon and enter a node name keyword to search across all groups.

## Sort & Layout

You can sort by default order, latency (low to high), or name (alphabetical). Use the top-right menu to switch between:

- **View style** — Tabs / List
- **Layout density** — Relaxed / Standard / Compact
- **Card size** — Standard / Compact / Minimal
