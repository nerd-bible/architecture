# format

## Document

The document format's job is to:

1. store documents and their metadata
2. be partially loadable
3. be canonical

These formats were attempted:

1. HTML, great for diffs and plain text editing, difficult to partially load,
   not canonical
2. JSON, 2x faster than HTML to load, canonical with zod, containers (arrays,
   objects, strings) partially loadable given byte offset
3. CBOR, ~50% smaller than JSON, canonical extension, containers (arrays,
   objects, strings) partially loadable given byte offset
4. CBOR fork with element start/stop delimiters. Decided against because
   escaping the delimiters in metadata and node parameters types is complex AND
   we usually just want to partially load the top-most parent

Ultimately #3 was chosen.

### CBOR vs JSON

Ran test with `import { encode, decode } from "cbor-x@5.9.2";` on BSB:

```
cbor-x
size: 15809843 serial: 81.86ms, deserial: 51.07ms

json
size: 16696906 serial: 69.99ms, deserial: 40.26ms
```

While it does save ~5% disk space, extra time and complexity not worth it.

## Index format

The index format's job is to:

1. Store index of documents and their references
2. Store inverted index of interesting document tokens
3. Store mapping between bytes and Wordgard pos

I descended into madness for a month. Here's what I learned:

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

[1]: https://kaikki.org/dictionary/rawdata.html
[2]: https://www.gutenberg.org/cache/epub/29765/pg29765.txt
[3]: https://compromise.cool/
[4]: https://spacy.io/
[5]: https://huggingface.co/learn/llm-course/chapter6/5
[6]: https://github.com/martianmartina/TreeTokenizer/tree/main
[7]: https://www.vennify.ai/fine-tune-grammar-correction/
[8]: https://aclanthology.org/2026.codi-1.27.pdf
