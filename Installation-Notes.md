## Installation Notes - Linux and Mac

### Postgres Location

If your machine has multiple Postgres installations, specify the path to [pg_config](https://www.postgresql.org/docs/current/app-pgconfig.html) with:

```sh
export PG_CONFIG=/Library/PostgreSQL/19/bin/pg_config
```

Then re-run the installation instructions (run `make clean` before `make` if needed). If `sudo` is needed for `make install`, use:

```sh
sudo --preserve-env=PG_CONFIG make install
```

A few common paths on Mac are:

- EDB installer - `/Library/PostgreSQL/19/bin/pg_config`
- Homebrew (arm64) - `/opt/homebrew/opt/postgresql@19/bin/pg_config`
- Homebrew (x86-64) - `/usr/local/opt/postgresql@19/bin/pg_config`

Note: Replace `19` with your Postgres server version

### Missing Header

If compilation fails with `fatal error: postgres.h: No such file or directory`, make sure Postgres development files are installed on the server.

For Ubuntu and Debian, use:

```sh
sudo apt install postgresql-server-dev-19
```

Note: Replace `19` with your Postgres server version

### Missing SDK

If compilation fails and the output includes `warning: no such sysroot directory` on Mac, your Postgres installation points to a path that no longer exists.

```sh
pg_config --cppflags
```

Reinstall Postgres to fix this.

## Installation Notes - Windows

### Missing Header

If compilation fails with `Cannot open include file: 'postgres.h': No such file or directory`, make sure `PGROOT` is correct.

### Mismatched Architecture

If compilation fails with `error C2196: case value '4' already used`, make sure you’re using the `x64 Native Tools Command Prompt`. Then run `nmake /F Makefile.win clean` and re-run the installation instructions.

### Missing Symbol

If linking fails with `unresolved external symbol float_to_shortest_decimal_bufn` with Postgres 17.0-17.2, upgrade to Postgres 17.3+.

### Permissions

If installation fails with `Access is denied`, re-run the installation instructions as an administrator.

## Additional Installation Methods

### Docker

Get the [Docker image](https://hub.docker.com/r/pgvector/pgvector) with:

```sh
docker pull pgvector/pgvector:pg19-trixie
```

This adds pgvector to the [Postgres image](https://hub.docker.com/_/postgres) (replace `19` with your Postgres server version, and run it the same way).

Supported tags are:

- `pg19-trixie`, `1.0.0-pg19-trixie`, `pg19`, `1.0.0-pg19`
- `pg18-trixie`, `1.0.0-pg18-trixie`, `pg18`, `1.0.0-pg18`
- `pg17-trixie`, `1.0.0-pg17-trixie`, `pg17`, `1.0.0-pg17`
- `pg16-trixie`, `1.0.0-pg16-trixie`, `pg16`, `1.0.0-pg16`
- `pg15-trixie`, `1.0.0-pg15-trixie`, `pg15`, `1.0.0-pg15`
- `pg19-bookworm`, `1.0.0-pg19-bookworm`
- `pg18-bookworm`, `1.0.0-pg18-bookworm`
- `pg17-bookworm`, `1.0.0-pg17-bookworm`
- `pg16-bookworm`, `1.0.0-pg16-bookworm`
- `pg15-bookworm`, `1.0.0-pg15-bookworm`

You can also build the image manually:

```sh
git clone --branch v1.0.0 https://github.com/pgvector/pgvector.git
cd pgvector
docker build --pull --build-arg PG_MAJOR=19 -t myuser/pgvector .
```

If you increase `maintenance_work_mem`, make sure `--shm-size` is at least that size to avoid an error with parallel HNSW index builds.

```sh
docker run --shm-size=1g ...
```

### Homebrew

With Homebrew Postgres, you can use:

```sh
brew install pgvector
```

Note: This only adds it to the `postgresql@19` and `postgresql@18` formulas

### PGXN

Install from the [PostgreSQL Extension Network](https://pgxn.org/dist/vector) with:

```sh
pgxn install vector
```

### APT

Debian and Ubuntu packages are available from the [PostgreSQL APT Repository](https://wiki.postgresql.org/wiki/Apt). Follow the [setup instructions](https://wiki.postgresql.org/wiki/Apt#Quickstart) and run:

```sh
sudo apt install postgresql-19-pgvector
```

Note: Replace `19` with your Postgres server version

### Yum

RPM packages are available from the [PostgreSQL Yum Repository](https://yum.postgresql.org/). Follow the [setup instructions](https://www.postgresql.org/download/linux/redhat/) for your distribution and run:

```sh
sudo yum install pgvector_19
# or
sudo dnf install pgvector_19
```

Note: Replace `19` with your Postgres server version

### pkg

Install the FreeBSD package with:

```sh
pkg install postgresql18-pgvector
```

or the port with:

```sh
cd /usr/ports/databases/pgvector
make install
```

### APK

Install the Alpine package with:

```sh
apk add postgresql-pgvector
```

### conda-forge

With Conda Postgres, install from [conda-forge](https://anaconda.org/conda-forge/pgvector) with:

```sh
conda install -c conda-forge pgvector
```

This method is [community-maintained](https://github.com/conda-forge/pgvector-feedstock) by [@mmcauliffe](https://github.com/mmcauliffe)

### Postgres.app

Download the [latest release](https://postgresapp.com/downloads.html).

## Hosted Postgres

pgvector is available on [these providers](https://github.com/pgvector/pgvector/issues/54).

## Upgrading

[Install](#installation) the latest version (use the same method as the original installation). Then in each database you want to upgrade, run:

```sql
ALTER EXTENSION vector UPDATE;
```

You can check the version in the current database with:

```sql
SELECT extversion FROM pg_extension WHERE extname = 'vector';
```

## Upgrade Notes

### 1.0

#### HNSW

pgvector 1.0 enables iterative index scans by default for HNSW. Unfortunately, this can cause a performance regression for queries with a distance filter due to the [current behavior](https://www.postgresql.org/message-id/flat/CAOdR5yGUoMQ6j7M5hNUXrySzaqZVGf_Ne%2B8fwZMRKTFxU1nbJg%40mail.gmail.com) of the Postgres executor.

```sql
SELECT id FROM items WHERE embedding <-> '[1,2,3]' < 5 ORDER BY embedding <-> '[1,2,3]' LIMIT 5;
```

Before upgrading, update these queries to use a materialized CTE and place the distance filter outside of it

```sql
WITH nearest_items AS MATERIALIZED (
    SELECT id, embedding <-> '[1,2,3]' AS distance FROM items ORDER BY distance LIMIT 5
) SELECT id FROM nearest_items WHERE distance < 5 ORDER BY distance;
```

Or you can disable iterative index scans by default

```sql
ALTER DATABASE dbname SET hnsw.iterative_scan = off;
```

#### IVFFlat

The default number of probes is now `sqrt(lists)` to provide better recall when not set. You can restore the previous value if needed with:

```sql
ALTER DATABASE dbname SET ivfflat.probes = 1;
```

#### I/O

Indexes now support asynchronous I/O. For best performance, make sure `effective_io_concurrency` is [set correctly](#tuning) for your hardware.

```sql
SHOW effective_io_concurrency;
```

#### Docker

Docker tags now use Trixie by default to match the [Postgres image](https://hub.docker.com/_/postgres). Tags for Bookworm are [still supported](#docker).

## Thanks

Thanks to:

- [PASE: PostgreSQL Ultra-High-Dimensional Approximate Nearest Neighbor Search Extension](https://dl.acm.org/doi/pdf/10.1145/3318464.3386131)
- [Faiss: A Library for Efficient Similarity Search and Clustering of Dense Vectors](https://github.com/facebookresearch/faiss)
- [Using the Triangle Inequality to Accelerate k-means](https://cdn.aaai.org/ICML/2003/ICML03-022.pdf)
- [k-means++: The Advantage of Careful Seeding](https://theory.stanford.edu/~sergei/papers/kMeansPP-soda.pdf)
- [Concept Decompositions for Large Sparse Text Data using Clustering](https://www.cs.utexas.edu/users/inderjit/public_papers/concept_mlj.pdf)
- [Efficient and Robust Approximate Nearest Neighbor Search using Hierarchical Navigable Small World Graphs](https://arxiv.org/pdf/1603.09320)

## History

View the [changelog](https://github.com/pgvector/pgvector/blob/master/CHANGELOG.md)

## Contributing

Everyone is encouraged to help improve this project. Here are a few ways you can help:

- [Report bugs](https://github.com/pgvector/pgvector/issues)
- Fix bugs and [submit pull requests](https://github.com/pgvector/pgvector/pulls)
- Write, clarify, or fix documentation
- Suggest or add new features

To get started with development:

```sh
git clone https://github.com/pgvector/pgvector.git
cd pgvector
make
make install
```

To run all tests:

```sh
make installcheck        # regression tests
make prove_installcheck  # TAP tests
```

To run single tests:

```sh
make installcheck REGRESS=functions                            # regression test
make prove_installcheck PROVE_TESTS=test/t/001_ivfflat_wal.pl  # TAP test
```

To enable assertions:

```sh
make clean && PG_CFLAGS="-DUSE_ASSERT_CHECKING" make && make install
```

To enable benchmarking:

```sh
make clean && PG_CFLAGS="-DHNSW_BENCH -DIVFFLAT_BENCH" make && make install
```

To show memory usage:

```sh
make clean && PG_CFLAGS="-DHNSW_MEMORY -DIVFFLAT_MEMORY" make && make install
```

To get k-means metrics:

```sh
make clean && PG_CFLAGS="-DIVFFLAT_KMEANS_DEBUG" make && make install
```

Resources for contributors

- [Extension Building Infrastructure](https://www.postgresql.org/docs/current/extend-pgxs.html)
- [Index Access Method Interface Definition](https://www.postgresql.org/docs/current/indexam.html)
- [Generic WAL Records](https://www.postgresql.org/docs/current/generic-wal.html)
