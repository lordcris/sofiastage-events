# SofiaStage Events

The `sofiastage` MCP server gives read-only access to the public cultural-event listings of
[sofiastage.com](https://sofiastage.com/): theatre, dance, music, children's and other events in Sofia
and other Bulgarian cities.

## Using the tools

- `search_events` finds upcoming events. It covers Sofia by default; set `scope` to `all` or pass a
  `city` for other cities. It filters by date range, local start time, venue, title, performer,
  editorial collection, category group and children's flag, and pages with a cursor.
- `get_event` returns one event by its `show_stable_id`, the canonical event identity.
- `search_catalog` looks up cities, venues, production titles, performers, editorial collections and
  categories. Use `kind: "all"` for mixed results.
- `get_performer` and `get_editorial` return a profile with its upcoming events.

## Data notes

- Dates and times are in the Europe/Sofia timezone. Resolve "today", "tonight" or "this weekend" in
  that timezone before searching.
- Most names and titles are in Bulgarian. Searches accept Cyrillic or Latin transliteration.
- Ticket and event links are informational pages of the venue or organizer. The server cannot book
  tickets, start checkout or confirm availability; tell the user to check the linked page.
- No account or API key is needed.

Documentation: https://api.sofiastage.com/docs · Support: https://api.sofiastage.com/support
