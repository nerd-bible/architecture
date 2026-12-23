# model

Documents are inseperable content:

- Rich text adhering to a schema (`.nb`)
  - Metadata + [Wordgard](https://wordgard.net/docs/guide/#h-documents) model
  - Can have reference elements that point to the same or other documents.
- Interpretation of rich text document (`.interp.nb`)
  - Flexible span tagging scheme refers to document by position
- Map of spans in one document to another (`.map.nb`)

## rich text

The Wordgard model is what **must** be used in the editor and supports
positional references. As such it's logical to use for indexing and storage as
well. This is what it looks like:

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

Documents are "inseperable content." That means content that users can highlight
in and usually want to see together. It makes little sense to highlight between
books, but some sense to highlight between chapters, so books are documents.

Interpretations, source maps, and translations are seperable content and also
documents.

### references

Two kinds: document ID and position.

#### document id

Documents ids are uuidv4s that live in their metadata.

```ts
type DocId = string;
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

## interpretation, notes, map

```ts
type Span = {
	fromPos: number;
	fromLen: number;
	toPos: number;
	toLen: number;
	extra: any;
};
type Base = {
	id: DocId; // each note ele in a document generates one of these
	fromDoc: DocId;
	toDoc: DocId;
	spans: Span[];
};
type Interpretation = Base & {
	type: "interpretation";
};
type Note = Base & {
	type: "note";
	extra: {
		cssClasses: string[];
	};
};
type SourceMap = Base & {
	type: "sourcemap",
};
```
