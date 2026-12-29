# Profile assets

Run `python3 scripts/generate_profile.py` to render `assets/deep-space/` from the committed public snapshot, or add `--refresh` to query GitHub first. The script checks `GH_TOKEN`, `GITHUB_TOKEN`, then the signed-in `gh` CLI. Use a public-data token for published snapshots. Neither README is generated.

The workflow is scheduled daily at 01:00 UTC (09:00 Asia/Shanghai). It also runs manually or on changes to the script, tests or workflow on `main`. Generated assets alone do not trigger another run.

## Data and privacy

- The annual atlas uses GitHub's rolling contribution calendar. Total contributions include more than commits. These numbers are not an all-branch commit log or a count of all private work. The 30-day chart and external streak card are no longer displayed.
- Repository counts and stars cover public, owned, non-fork repositories. Language percentages are based on code bytes in the `FEATURED` repositories, not language proficiency. Keep this list in sync with the project links in both READMEs.
- The snapshot contains aggregate activity and daily counts, not commit messages, hashes, authors or links. Both rendering modes strip legacy commit details and remove retired activity and trend files.
- The atlas renders one block per public calendar day directly from the snapshot. The height above the tile uses square-root scaling relative to the year's peak; color steps start at 1, 2, 4 and 8 contributions. Only the vertical position of each week moves, never its counts or column heights. Reduced-motion preferences, print and renderers without CSS animations get a still calendar. No third-party calendar renderer or separate token is needed.

## Layout and validation

Both READMEs use one native link per square tile. Keep the links in the same centered paragraph, each at `width="32%"`, so a fourth tile wraps onto the next row. To add a project, append its repository slug, title, stack, colors and two short captions to `PROJECTS`, then copy a tile link in both READMEs and update its URL, lowercase slug and alt text. Add an optional 144 × 128 illustration to `PROJECT_ART` by repository slug; otherwise the tile shows its initial. Regenerate the assets and run the tests. The narrow layout omits the tech stack. Contact details are published once near the top. The hero uses native SVG motion with a reduced-motion fallback. Legacy wave artwork is retained for compatibility.

Run `python3 -m unittest discover -s tests -v`. The workflow also parses every generated SVG as XML.
