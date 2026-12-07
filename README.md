<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-nfl</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-nfl/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-nfl/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-nfl/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-nfl?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/nfl/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-nfl</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

NFL scores, standings, box scores, play-by-play and player statistics as ordinary DuckDB
tables, fetched on demand from ESPN's public endpoints, [nflverse](https://github.com/nflverse/nflverse-data)
release files (CC-BY 4.0) for historical analytics such as EPA and win probability, and
[Sleeper](https://docs.sleeper.com/) for the current season and week. It needs no
credentials and does not rehost or persist any dataset.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/nfl/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'nfl' AS nfl (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-nfl@v0.3.1 vgi-nfl'
);

-- ESPN lists all 32 NFL franchises.
SELECT count(*) AS teams FROM nfl.main.teams;

-- Current standings contain one row for each of the 32 teams in 8
-- divisions.
SELECT count(*) = 32 AND count(DISTINCT division) = 8 AS complete
FROM nfl.main.current_standings;

-- The 2025 season opened with Philadelphia beating Dallas 24-20.
SELECT away_score, home_score, winner_abbreviation
FROM nfl.main.scoreboard(2025, 1)
WHERE game_id = '401772510';
```

## Documentation

- **[Orchard: vgi-nfl](https://query.farm/products/orchard/connectors/nfl/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/nfl/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm

### Discover team codes

```sql
SELECT team_abbreviation, team_name FROM nfl.main.teams ORDER BY team_abbreviation;
```

The `teams` table describes current ESPN franchises. ESPN functions accept its
`team_abbreviation` values, ignoring case, plus these aliases:

| Input | ESPN code |
| --- | --- |
| LA, STL | LAR |
| WAS | WSH |
| OAK | LV |
| SD | LAC |

Those aliases resolve to current franchises; they do not select a historical
season. NFLverse functions use their dataset's codes, including LA/WAS instead
of ESPN's LAR/WSH. To discover them, omit the optional team filter for the selected
season and query distinct values of that dataset's team column. Historical codes
can vary by dataset and year. The worker normalizes specific source aliases in
snap counts and Next Gen Stats, but does not apply ESPN's alias map to every
NFLverse filter.
