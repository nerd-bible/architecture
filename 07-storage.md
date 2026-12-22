# storage

Storage has a unique problem: we need to version documents and cross references
between their spans. Finally, it needs to work in a web browser (OPFS or
IndexedDB).

There's a couple options:

## 1. Relational database

### Identification

A UUID or unique string alias can identify documents.

### Indexing

The upside of storing document content in the relational database is that the
index and content are never out of sync. Also in some cases, like
cross-references, the index **is** the content!

I considered a bunch of SQL databases which promised collaborative features.
Unfortunately, they all failed:

### sqlite

Storing documents in SQLite isn't ideal because its linked paging model doesn't
allow reads partway through the file. Also, since pages aren't contiguous, each
page must be `memcpy`ed out, temporarily requiring twice as much RAM.

Diffing databases for collaboration isn't great for version control.

### dolt

Dolt is a SQLite fork with Git features. It's built using Prolly trees.

It doesn't have a WASM build compatible with [wa-sqlite](3), but I was able to
fork it and get one working.

There are still issues:

- Not good at storing documents
  - Shredding requires using fractional index as ID -- which is contentless but
    treated as content
    - Even without ID, diffing and merging become difficult
  - Not shredding has same partial read problem as SQLite
- Unstable format
- Write-only vibe-coded C is not maintainable
  - Leaves us at the mercy of LLMs and vendor
- A commit's minimum disk size is 4KB
- Lacking submodules
  - Can use `CREATE VIEW AS db1.tab1 UNION ALL db2.tab1...`

### turso

Turso started as a SQLite rewrite in Rust called "libsql." They later expanded
the project's scope to make more money in a project called "Limbo," confusingly
later renamed "Turso." These are open source. While libsql is stable, Turso is
not. Limbo will be unmaintained in favor of Turso.

Turso provides a server-authoratative sync solution and sells cloud services
based around that. Unfortunately its server implementation is closed-source and
currently hardcoded to a last-write-wins strategy (2026-10). It has a server
implementation that is open-source, but it's only partial and "not
production-ready."

The final nail in the coffin is that it was recently acquired by a Postgres SaaS
company which wants to focus Turso on Agentic databases. Too bad our users
aren't agents.

### custom

I considered building a novel custom database that supports decentralized sync
and strong document references. I started reading and quickly learned that it's
hard:

- https://cstack.github.io/db_tutorial/parts/part7.html
- https://github.com/cstack/db_tutorial/blob/master/db.c
- https://blobs.duckdb.org/slides/DiDi.pdf
- https://arpitbhayani.me/blogs/join-algorithms

Documents could be content addressed with a facility for storing small diffs
until it's worth writing new content addresses.

I currently don't have time to implement such a storage layer, but this is the
ideal solution combined with an intuitive query layer (better than SQL) and free
public host.

## 2. Filesystem

Filesystems are more avaialable than SQLite. Git is readily available for sync
and many public hosts exist. Web ports already exist for Git.

### Identification

Documents can be logically addressed via a path and content addressed via an
optional commit hash.

### Indexing

Users are interested in searching documents and viewing their annotations.
Search requires a inverted index mapping document ids to positions. Viewing
annotations requires writing the precise location of references between files
for partial document loading.

For the user tree in [model](../06-model):

#### Documents

```psv
path|lang|book
bsb/eng/gen.nb|eng|gen
bsb/hbo/gen.nb|hbo|gen

reftype|from|to
mention|note-group.nb|bsb/eng/gen.nb
mention|sermon-note.nb|bsb/eng/gen.nb
sourcemap|bsb/eng/gen.map.nb|bsb/eng/gen.nb
interpretation|bsb/hbo/gen.inter.nb|bsb/hbo/gen.nb
```

- lazy loading
- query interface that supports joins
- persisted in OPFS/indexeddb, localstorage
- synced across tabs
- live updates
- framework agnostic

Table { select() { }

    selectLive() {
    }

    update() {
    }

    delete() {
    }

}

[1]: https://github.com/dolthub/doltlite
[2]: https://github.com/tursodatabase/turso
[3]: https://github.com/rhashimoto/wa-sqlite/
