# philosophy

Users should be able to edit annotated rich text documents:

- in >99% of active browsers
- with accurate search
- offline
- that are easily shareable
- that are freely licensed

## from a website

Leave the 99 for the last 1% of browsers. Target 2017 where big useful features
were introduced that are difficult to polyfill.

## offline

Use service workers where supported (2018).

## easily referenceable, quickly searchable

Search should be:

1. correct
2. flexible
3. fast

### lexical

- Q: jordan river
- A: jordan NEAR 1 river, jordan, river

- Q: jordan riv*
- A: jordan NEAR 1 riv*, jordan, riv*

- Q: jordan -river
- A: jordan NOT ENCLOSES river

- Q: speaking
- A: speaking, speak, spoke, spoken, (archaic) spake, speakest, speaketh,
  spokest

- Q: quickly went
- A: quickly NEAR 1 went, quick NEAR 2 went

### typos

- Q: speking, speakign
- A: speaking

### phonetic

- Q: youfraytees
- A: Euphrates

### semantic

- Q: kids go
- A: Let the little **children** **come** to me

- Q: blew up
- A: exploded, destroyed, maimed, killed, inflated, exeaggerated, enlarged,
  became popular, lost temper, got angry, got fat

## shareable

Should hide implementation details and "just work" via local network, bluetooth,
or trusted brokers.

## freely licensed

BSD0 or CC-* with MIT and Apache deps.
