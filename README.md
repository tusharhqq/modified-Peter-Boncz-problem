# Modified Peter Boncz Problem — DuckDB Submission

## Files

- `solution.sql` — DuckDB solution that creates the three result tables
- `csv_tables/before/` — input tables (`like.csv`, `dislike.csv`, and `friend.csv`)
- `csv_tables/after/` — generated result tables (`myfriendlikes.csv`, `myfrienddislikes.csv`, and `ishouldlike.csv`)
- `README.md` — method, example, results, and reproduction instructions

## Database system

DuckDB was used. No indexes are created.

## Method

1. Expand each friendship into both directions because either `(p1, p2)` or `(p2, p1)` denotes a friendship.
2. Combine likes and dislikes into an `opinion` table.
3. Join friends to their likes and dislikes, using anti-joins to remove artists on which the user already has an opinion.
4. Recommend an artist when the user neither likes nor dislikes the artist, at least one friend likes it, and no friend dislikes it.

## Homework example

### Before

`like(person, artist)`

| person | artist |
|---|---|
| u1 | a1 |
| u1 | a2 |
| u1 | a3 |
| u2 | a3 |
| u2 | a4 |

`dislike(person, artist)`

| person | artist |
|---|---|
| u3 | a4 |

`friend(person1, person2)`

| person1 | person2 |
|---|---|
| u1 | u2 |
| u3 | u1 |

### After

`myfriendlikes(u1, u2, artist)`

| u1 | u2 | artist |
|---|---|---|
| u1 | u2 | a4 |
| u2 | u1 | a1 |
| u2 | u1 | a2 |
| u3 | u1 | a1 |
| u3 | u1 | a2 |
| u3 | u1 | a3 |

`myfrienddislikes(u1, u2, artist)`

| u1 | u2 | artist |
|---|---|---|
| u1 | u3 | a4 |

`ishouldlike(u1, artist)`

| u1 | artist |
|---|---|
| u2 | a1 |
| u2 | a2 |
| u3 | a1 |
| u3 | a2 |
| u3 | a3 |

`(u1, a4)` is not in `ishouldlike` because u3 is a friend of u1 and dislikes a4.

## Full-data run

### Input tables

| Table | Rows |
|---|---:|
| `like` | 150,000 |
| `dislike` | 150,000 |
| `friend` | 750,000 |

### Result tables

| Table | Rows |
|---|---:|
| `myfriendlikes` | 7,174,700 |
| `myfrienddislikes` | 6,963,890 |
| `ishouldlike` | 2,196,781 |

Observed locally:

- CSV loading: 0.173 seconds
- Solution execution: 0.892 seconds
- Loading and solution combined: 1.071 seconds

The solution was therefore comfortably below the two-minute limit. Validation found no output rows involving an artist on which the user already had an opinion, no recommendation opposed by a friend, no recommendation without a liking friend, and no duplicate result rows.

## Reproduce the full-data run

From this directory, load the provided input CSV files and run the solution:

```bash
duckdb submission.duckdb <<'SQL'
CREATE OR REPLACE TABLE "like" AS
SELECT person, artist
FROM read_csv('csv_tables/before/like.csv', header = true);

CREATE OR REPLACE TABLE dislike AS
SELECT person, artist
FROM read_csv('csv_tables/before/dislike.csv', header = true);

CREATE OR REPLACE TABLE friend AS
SELECT person1, person2
FROM read_csv('csv_tables/before/friend.csv', header = true);

.read solution.sql

SELECT count(*) AS myfriendlikes_rows FROM myfriendlikes;
SELECT count(*) AS myfrienddislikes_rows FROM myfrienddislikes;
SELECT count(*) AS ishouldlike_rows FROM ishouldlike;
SQL
```

The counts should match the result-table counts above. The corresponding full CSV outputs are already included in `csv_tables/after/`.
