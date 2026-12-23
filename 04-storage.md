# format

## Document

The document format's job is to:

1. map easily to Wordgard documents
2. be partially readable for searching large documents
3. be canonical for content addressing

These formats were attempted which map 1-1 with Wordgard:

| algo         | partial read | canonical |
| ------------ | ------------ | --------- |
| html         | YES          | NO        |
| JSON.parse   | BAD          | YES       |
| cbor-x@5.9.2 | YES          | YES       |

A CBOR fork with open/closing tags for elements was decided against because
escaping tags is complex AND usually just want to read the top-most parent. This
and HTML are rejected.

| algo         | size     | serializeMs | deserializeMs | streamable | custom types | offset storage              |
| ------------ | -------- | ----------- | ------------- | ---------- | ------------ | --------------------------- |
| html         | 20000000 | 120         | 80            | NO         | YES          | 2 bytes                     |
| JSON.parse   | 16696906 | 69.99       | 40.26         | SLOWLY     | NO           | 1 byte + compute OR 2 bytes |
| cbor-x@5.9.2 | 15809843 | 81.86       | 51.07         | YES        | YES          | 1 byte                      |

CBOR wins because it meets all three requiements and offers a lot of
flexibility. The extra serialization cost isn't too high.

### Aside: SQL format

This allows FK consistency and partial writes, but introduces new problems:

- a flat content model which must be mapped to Wordgard's
  - an irreplaceable tokenizer
- consistent fractional index generation for ordering
- only referencing positions before or after tokens
- custom canonical aggregation for content hashes

These problems are too great for too little value. Documents are small enough
that partial writes aren't that big of a problem.

### Storage

Document storage is mostly constrained by systems that are shareable from a
website and work offline (see [philosophy](01-philosophy)):

| format   | distributed | code size (gzip) | public hosts | private hosts | extra index |
| -------- | ----------- | ---------------- | ------------ | ------------- | ----------- |
| Turso    | NO          | 4.5MB            | 0            | 1             | NO          |
| Doltlite | YES         | 1.8MB + server   | 1            | Doltlab       | NO          |
| Git      | YES         | 72KB + index     | 10+          | Forgejo       | YES         |

Currently, Git wins.

There's room for a document-centric SQLite. Documents could be content addressed
with a facility for storing small diffs until it's worth writing new content
addresses. There's certainly a better query layer than Git commands and SQL to
be built.

- https://cstack.github.io/db_tutorial/parts/part7.html
- https://github.com/cstack/db_tutorial/blob/master/db.c
- https://blobs.duckdb.org/slides/DiDi.pdf
- https://arpitbhayani.me/blogs/join-algorithms

#### [Turso](https://github.com/tursodatabase/turso)

Turso provides a server-authoratative sync solution and sells cloud services
based around that. Unfortunately its server implementation is closed-source and
currently hardcoded to a last-write-wins strategy (2026-10). It has a server
implementation that is open-source, but it's only partial.

It does have the best WASM glue code and outperforms SQLite on small queries
because of that.

The final nail in the coffin is that it was recently acquired by a Postgres SaaS
company which wants to focus Turso on Agentic databases. Too bad our users
aren't agents.

#### [Doltlite](https://github.com/dolthub/doltlite)

Dolt is a SQLite fork with Git features. It's built using Prolly trees. It
doesn't have a WASM build compatible with
[wa-sqlite](https://github.com/rhashimoto/wa-sqlite/), but I was able to fork it
and get one working. There are still issues:

- Write-only vibe-coded C leaves us at the mercy of LLMs and vendor
  - Vendor support is amazing
- Needs extra intergration for
  [Git hosts](https://www.dolthub.com/blog/2026-02-13-announcing-git-remote-support-in-dolt/)
- Requires currently experimental
  [chunk store](https://github.com/dolthub/doltlite/pull/6356) for random access

#### Git + extra index

Git works well as a dumb content tracker for files. Git is readily available for
sync and many public hosts exist. A
[browser port exists](https://isomorphic-git.org/).

Git has features like notes, but unfortunately these are inadequate for
documents currently being edited and cannot hold binary data. It also cannot
index things like document ranges well nor handle full text search. For that
reason we need a separate index format.

This isn't necessarily a bad thing -- it's good for sharing files out of band
and public hosting.

## Index

The index format's job is to:

1. Store document metadata and their references
2. Store mapping between Wordgard pos and document byte offset
3. Store inverted index of interesting document tokens

A relational database is required to store references between documents. SQLite
is the defacto choice.

For this reason a SQLite index is used. It is synced to the FS whenever files
change.

### 1. Documents and references

Documents are identified by uuidv4 to decouple from file path. Local aliases,
including file paths, may be used.

This allows users to move document files around AND means we don't have to
detect it via a similarity score when syncing to the index.

If not included, the commit hash is assumed to be the same as the last blame of
the referer's file.

### 2. Store mapping between Wordgard pos and document byte offset

The database stores a mapping of Wordgard positions to byte offsets using a
method similar to [string-offsets](9). This is required for partial loads.

### 3. Store inverted index of interesting document tokens

NLP has many parts, is hard, and the ecosystem is fragmented by task. Here are
the tasks I'm interested in:

- Tokenizing, for smaller storage and faster search
  - Modern [BPE](5) is great at compressing, but bad at morphology. Methods like
    [TreeTokenizer](6) can better learn morphology for more accurate
    lemmatization, but are expensive. Finally, some cool meta tokens like
    language/script markers and capitalization markers can be used for better
    compression.
  - Generally each system (storage, lexical search, semantic search) has its own
    tokenizer. In the interest of accuracy and code size, I'd like to use one.
- Part of Speech tagging, for search
  - Also want to identify common phrases and idioms
- Lemmatizing, for search
  - Also to link to a lexicon like [Wiktionary](1) or a [Webster's 1913 fork](2)
    - Also for spellcheck and maybe a [grammar correction](7) model!
  - Pronunciation, for search
- Named Entity Resolution, for building a knowledge base
- Coreference resolution, for search
  - I.e. Peter went fishing. Then he (Peter) saw Jesus. Then he (Jesus) said,
    "Follow me."
  - As of 2026, still having [active improvements](8)

The closest thing to what I want is [compromise](3) or [spaCy ported to JS](4).
Compromise tends to be innaccurate and difficult to extend for NER and
coreference resolution. It also has a lot of hard-coded rules. spaCy has the
right idea with supporting ML models, but it's difficult to port to work in a
browser.

The right thing to do is to start from scratch and build a C API that can target
WASM. It should have functionality similar to spaCy and support ML models.

As for the inverted index, copy what [Planetscale](10) did to make search work
for span queries.

## client-side storage

There client also needs to globally store navigation, settings, and UI
translations. This should be through a similar interface to a SQL store:

- lazy loading
- persisted
- synced across tabs
- live updates
- framework agnostic

I researched for a few hours and tried TanstackDB, but it was bloated and
confusing. I ultimately settled on nanostores,

[1]: https://kaikki.org/dictionary/rawdata.html
[2]: https://www.gutenberg.org/cache/epub/29765/pg29765.txt
[3]: https://compromise.cool/
[4]: https://spacy.io/
[5]: https://huggingface.co/learn/llm-course/chapter6/5
[6]: https://github.com/martianmartina/TreeTokenizer/tree/main
[7]: https://www.vennify.ai/fine-tune-grammar-correction/
[8]: https://aclanthology.org/2026.codi-1.27.pdf
[9]: https://github.com/github/rust-gems/tree/main/crates/string-offsets
[10]: https://planetscale.com/blog/anatomy-of-a-postgres-search-engine
