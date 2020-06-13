# Overview

Velcom uses a SQLite database to store data that is not already stored in any of
the tracked git repositories.

The database schema consists of the following seven tables:

- `repository`
  - Used to store basic information about tracked repositories
- `tracked_branch`
  - Used to store which branches of a stored repository are tracked
- `known_commit`
  - Used to store information about commits, especially their status in the queue
- `run`
  - Used to store general information about benchmark runs
- `run_measurement`
  - Used to store information about an individual mesaurement from a certain run
- `run_measurement_value`
  - Used to store single measurement values collected from a measurement
- `repo_token`
  - Used to store authorization tokens for each repository

# Each table in detail

## `repository`

Stores basic information about tracked repositories.

```sql
CREATE TABLE repository
(
    id         CHAR(36) PRIMARY KEY  NOT NULL,
    name       TEXT                  NOT NULL,
    remote_url TEXT                  NOT NULL
);
```

## `tracked_branch`

Stores which branches of a stored repository are tracked.

```sql
CREATE TABLE tracked_branch
(
    repo_id     CHAR(36) NOT NULL,
    branch_name TEXT     NOT NULL,

    PRIMARY KEY (repo_id, branch_name),
    FOREIGN KEY (repo_id) REFERENCES repository (id) ON DELETE CASCADE
);
```

## `known_commit`

Stores information about commits that were found by the `Listener`.

The `status` field can only have one of the following values:
- `0`, which means that the commit does not need to be benchmarked
- `1`, which means that the commit still needs to be benchmarked, or it is currently being benchmarked
- `2`, which also means that the commit still needs to be benchmarked,
or that it is currently being benchmarked, but that the
commit was manually prioritized (i.e. manually (re-)added to the queue)

```sql
CREATE TABLE known_commit
(
    repo_id     CHAR(36)  NOT NULL,
    hash        CHAR(40)  NOT NULL,
    status      INTEGER   NOT NULL,
    update_time TIMESTAMP NOT NULL,
    insert_time TIMESTAMP NOT NULL,

    PRIMARY KEY (repo_id, hash),
    FOREIGN KEY (repo_id) REFERENCES repository (id) ON DELETE CASCADE
);
```

## `run`

Stores general information about benchmark runs.

```sql
CREATE TABLE run
(
    id            CHAR(36) PRIMARY KEY NOT NULL,
    repo_id       CHAR(36)             NOT NULL,
    commit_hash   CHAR(40)             NOT NULL,
    start_time    TIMESTAMP            NOT NULL,
    stop_time     TIMESTAMP            NOT NULL,
    error_message TEXT,

    FOREIGN KEY (repo_id, commit_hash) REFERENCES known_commit (repo_id, hash) ON DELETE CASCADE
);
```

## `run_measurement`

Stores information about an individual measurement from a certain run.
If the `error_message` field is null, no `run_measurement_value`
entries associated with this measurement exist.

To simplify queries, the columns `metric` and `benchmark` are stored in a
more flattened structure, unlike the way they are stored in the actual
output of the benchmark script, where they are managed in a tree-like structure.

The `interpretation` field can only have one of the following values:
- `NEUTRAL`, which means that a value of this measurement can be better or worse compared to any other value of this measurement, regardless of whether or not it is greater or lesser than the other value.
- `LESS_IS_BETTER`, meaning that a value of this measurement is better than another, if it is lesser than the other value.
- `MORE_IS_BETTER`, which means that a value of this measurement is better than another, if it is greater than the other value.

```sql
CREATE TABLE run_measurement
(
    id             CHAR(36) PRIMARY KEY NOT NULL,
    run_id         CHAR(36)             NOT NULL,
    benchmark      TEXT                 NOT NULL,
    metric         TEXT                 NOT NULL,
    unit           TEXT,
    interpretation TEXT,
    error_message  TEXT,

    FOREIGN KEY (run_id) REFERENCES run (id) ON DELETE CASCADE
);
```

## `run_measurement_value`

Stores single measurement values collected from a measurement.

```sql
CREATE TABLE run_measurement_value
(
    measurement_id CHAR(36) NOT NULL,
    value          DOUBLE   NOT NULL,

    FOREIGN KEY (measurement_id) REFERENCES run_measurement (id) ON DELETE CASCADE
);
```

## `repo_token`

Stores authorization tokens for each repository.

The field `hash_algo` describes which algorithm was used to hash the
original token. This information is then used, when a new hashing algorithm is
implemented, to update all stored tokens with their new digest, generated
by the new hashing algorithm. Since this can only be done when an authorization
is attempted (so that the real token is known), old entries in this table can
not be updated right away when the new hashing algorithm is implemented.

The field `token` does not contain the real token, but its
digest instead.

```sql
CREATE TABLE repo_token
(
    repo_id   CHAR(36) PRIMARY KEY NOT NULL,
    token     TEXT                 NOT NULL,
    hash_algo INTEGER              NOT NULL,

    FOREIGN KEY (repo_id) REFERENCES repository (id) ON DELETE CASCADE
);
```