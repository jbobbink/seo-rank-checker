# Changelog

Users of the plugin only receive changes when its version number goes up, so every entry here corresponds to one new version.

## 1.0.3 (2026-12-27)

- Claude plugin directory: commands and file names taken out of the README, this changelog and the skills. The README describes signing in instead of listing commands and names the skills without a command prefix; the skills tell the user to reconnect GSC Wizard instead of naming a command. No change to what the skills do or to the server.

## 1.0.2 (2026-12-27)

- Claude plugin directory: the repository now holds one image, the listing icon, which moves to `.claude-plugin/` where the directory expects it. The second copy of the icon is removed, the Cursor manifest no longer points at an image, and the README's Add to Cursor button is now a plain link. No change to the skills or the server.

## 1.0.1 (2026-11-17)

- Cursor plugin manifest, so the repository can be listed on cursor.directory. The skills and the server are unchanged.
- README: an "Add to Cursor" button for the server alone (removed again in 1.0.3).

## 1.0.0 (2026-11-17)

- Initial release, connected to the Rank Checker endpoint `https://mcp.gscwizard.com/mcp/rank-checker` and its nine tools: `list_sites`, `get_account_info`, `list_rank_keyword_sets`, `get_rank_keyword_data`, `add_rank_keywords`, `remove_rank_keywords`, `get_ranking_changes`, `query_top_queries` and `get_query_performance`.
- Four guided skills: track-keywords, rank-report, rank-drops and prune-keywords.
