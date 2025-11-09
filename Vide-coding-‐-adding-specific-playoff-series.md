
### 1. Update `ps_cli.py` – add `--series`

At the top (near other imports), no change needed.

In your `argparse` setup, add:

```python
parser.add_argument(
    "--series",
    nargs="+",
    choices=["WC", "DS", "LCS", "WS"],
    help=(
        "Limit to specific postseason series. "
        "WC=Wild Card, DS=Division Series, LCS=League Championship Series, WS=World Series. "
        "Implied postseason; overrides --postseason/--regular."
    ),
)
```

Right after parsing args (after `args = parser.parse_args()`), define a mapping from these friendly codes to Statcast `game_type` codes:

```python
SERIES_MAP = {
    "WC": ["F"],   # Wild Card
    "DS": ["D"],   # Division Series
    "LCS": ["L"],  # League Championship
    "WS": ["W"],   # World Series
}

series_types = None
if args.series:
    series_types = []
    for s in args.series:
        series_types.extend(SERIES_MAP[s])
```

When you fetch pitcher data (where you currently call your `fetch_pitcher_statcast` or `pyb.statcast_pitcher`), **do NOT** filter for postseason/regular there yet beyond date window.

Immediately **after** you have `df_player` from Statcast, apply filters in this order:

```python
# Filter by series / postseason / regular
if series_types:
    # Specific series requested → override other flags
    df_player = df_player[df_player["game_type"].isin(series_types)]
elif args.postseason:
    df_player = df_player[df_player["game_type"].isin(["F", "D", "L", "W"])]
elif args.regular:
    df_player = df_player[df_player["game_type"] == "R"]
```

Team filter stays as you already have it (after this block).

Build a nice `season_label` including series if present. Where you currently construct `season_label`, update like this:

```python
label_bits = []

if args.season:
    label_bits.append(f"{args.season} Season")

if series_types:
    # Pretty series names
    pretty = {
        "WC": "Wild Card",
        "DS": "Division Series",
        "LCS": "League Championship Series",
        "WS": "World Series",
    }
    chosen = [pretty[s] for s in args.series]
    label_bits.append(" / ".join(chosen))
elif args.postseason:
    label_bits.append("Postseason Only")
elif args.regular:
    label_bits.append("Regular Season Only")

# Add explicit dates if set
if args.start_date or args.end_date:
    label_bits.append(f"({start} – {end})")

season_label = " ".join(label_bits) if label_bits else None
```

Then call `pitching_dashboard` like you already do, just make sure you pass `df=df_player` and the league table you’ll build next:

```python
league_df = load_or_build_league_grouped(
    start,
    end,
    cache_path=args.league_cache,
    postseason_only=bool(args.postseason and not series_types),
    regular_only=bool(args.regular and not series_types),
    series_types=series_types,
)

fig = pitching_dashboard(
    pitcher_id=pitcher_id,
    df=df_player,
    df_statcast_group=league_df,
    season_label=season_label,
)
```

### 2. Update `pitching_summary_lib.py` – teach league loader about series

Find your **final** `load_or_build_league_grouped` (the one currently taking `postseason_only` and `regular_only`) and change the signature to:

```python
def load_or_build_league_grouped(
    start_date: str,
    end_date: str,
    cache_path: str = "statcast_grouped_cache.csv",
    postseason_only: bool = False,
    regular_only: bool = False,
    series_types: Optional[list[str]] = None,
) -> pd.DataFrame:
```

Inside, after you’ve fetched `df_all = pyb.statcast(start_date, end_date)` and checked for empties, replace the old postseason/regular filter block with:

```python
if "game_type" in df_all.columns:
    if series_types:
        df_all = df_all[df_all["game_type"].isin(series_types)]
    elif postseason_only:
        df_all = df_all[df_all["game_type"].isin(["F", "D", "L", "W"])]
    elif regular_only:
        df_all = df_all[df_all["game_type"] == "R"]
```

Rest of the function (flags, grouping, caching) stays as-is.

---

Once you do those two edits:

* `--series WC` will give just Wild Card.
* `--series DS LCS` will combine Divisional + LCS.
* These series filters apply both to the pitcher’s line and the league-average coloring.
* `--series` overrides `--postseason` / `--regular` cleanly.

