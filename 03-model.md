# model

Documents are inseperable content:

- Rich text adhering to scripture or note schema (`.nb`)
  - Use [Wordgard](https://wordgard.net/docs/guide/#h-documents) model since
    that's the editor we're currently using.
  - Can have reference elements that point to the same or other documents.
- Interpretation of rich text document (`.interp.nb`)
  - Flexible span tagging scheme
- Map of spans in one document to another (`.map.nb`)

## rich text

The Wordgard model is what **must** be used in the editor and supports
positional references. As such it's logical to also use it for indexing and
storage. This is what it looks like:

```ts
type Doc = Plot[];
type Mark = {
	tag: string;
	param: any;
};
type Leaf = Mark & {
	marks: Mark[];
};
type Plot = Leaf & {
	children: Plot[] | Leaf[];
};
```

We stick to this model but still have to deal with schemas, segmentation,
references, annotations, indexing and searching.

### segmentation

because they're needed for reference identity. Interpretations are seperable
content and so are source maps and translations.

### references

Two kinds: document ID and position.

#### document id

Documents live on the user's filesystem and are addressed by their file path and
an optional commit hash. Book references are resolved to paths based on a corpus
index and language.

As such, documents should generally NOT move paths.

A user file tree might look like this:

```
├── corpus.nbindex
└── corpus (git repo, public or private)
    ├── .gitmodules
    ├── bsb (submodule)
    │   ├── eng
    │   │   ├── gen.map.nb
    │   │   └── gen.nb (scripture)
    │   └── hbo
    │       ├── gen.interp.nb
    │       └── gen.nb (scripture)
    ├── public (submodule, optional if repo is private)
    │   ├── note-group.nb
    │   └── sermon-note.nb
    ├── friend1-corpus (submodule)
    │   ├── .gitmodules
    │   ├── bsb (hoisted from ../bsb)
    │   ├── note-group.nb
    │   └── sermon-note.nb
    ├── friend2-corpus (submodule)
    │   ├── .gitmodules
    │   ├── bsb (hoisted from ../bsb)
    │   └── public (submodule, optional to split public/private content)
    │       ├── note-group.nb
    │       └── sermon-note.nb
    ├── note-group.nb
    └── sermon-note.nb
```

#### document positions

Wordgard references are UTF-16 positions where Plots have an extra position
before and after. We extend that for Biblical references:

```ts
type Book = 'gen' | 'exo' | ...; // Paratext IDs
type C = { chapter: string };
type CV = C & { verse: string };
type Ref = C | CV | { from: number, to: number };
```

To facilitate fast [search](./03-search.md) a `.nbindex` file is used. This also
stores which files reference each other and for every stale referenced file a
`ChangeSet` for mapping annotations' positions. The user can optionally choose
to update stale references to save some compute at the cost of storage.

## interpretation

Interpretations are tabular documents:
```tsv
uuid|span|dim1|dim2|dim3
```

As such they can be ingested into the index.
