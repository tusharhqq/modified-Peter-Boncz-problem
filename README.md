# Modified Peter Boncz Problem

A DuckDB SQL solution for deriving friend opinions and artist recommendations from an undirected social graph.

## Semantics

Given:

- `like(person, artist)`
- `dislike(person, artist)`
- `friend(person1, person2)` — friendship is symmetric

`solution.sql` creates:

- `myfriendlikes(u1, u2, artist)` — artists liked by `u1`'s friend `u2` on which `u1` has no opinion
- `myfrienddislikes(u1, u2, artist)` — artists disliked by `u1`'s friend `u2` on which `u1` has no opinion
- `ishouldlike(u1, artist)` — artists liked by at least one friend and disliked by none, excluding artists `u1` already likes or dislikes

The query normalizes friendships in both directions, unions likes and dislikes into an opinion relation, then uses anti-joins to exclude existing and conflicting opinions.

Before tables: 
like 150,000 rows; 
dislike 150,000 rows; 
friend 750,000 rows.

After tables: 
ishouldlike 2,196,781 rows;
myfriendlikes 7,174,700 rows;
myfrienddislikes 6,963,890 rows.

## Run

```bash
duckdb submission.duckdb <<'SQL'
CREATE TABLE "like" AS FROM read_csv('csv_tables/before/like.csv', header = true);
CREATE TABLE dislike AS FROM read_csv('csv_tables/before/dislike.csv', header = true);
CREATE TABLE friend AS FROM read_csv('csv_tables/before/friend.csv', header = true);
.read solution.sql
SQL
```

Inputs are in `csv_tables/before/`; reference outputs are in `csv_tables/after/`. On the included data (1.05M input rows), the solution completes in under one second locally, excluding CSV loading.
