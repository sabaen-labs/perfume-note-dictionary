# Perfume note dictionary

People give the same perfume note many names. Perfume descriptions, reviews, shop pages and articles
can call one note *vanilla*, *vanille*, *Madagascar vanilla*, *vanilla absolute* or *vanilla pod*.
This dictionary shows which names stand for the same note.

It holds 2,522 note names, as they are found in English texts, sorted into 1,756 "canonical" notes.
For each name it also gives the reason why the name is in its note (or is a note of its own) and the
sources that support that decision.

Version 1.1.0, published by [SABAEN](https://sabaen.com/). The data is free to use
under [CC BY 4.0](LICENSE).

## What this is

The dictionary is a list of notes. Each note has:

- **one name that we use for it**, the *canonical name*. For the vanilla note, the canonical name
  is *vanilla*;
- **all the other names** that mean the same note, such as *vanille* or *vanilla pod*;
- **related names that are not the same note**, with the reason. For example, *vanillin* (a single
  fragrance chemical) and *Tahitian vanilla* (another vanilla plant) are separate notes, not
  part of *vanilla*;
- **how common each name is**, compared with the other names of the same note.

To compile the list, we analysed a wide range of sources: public fragrance databases, product
announcements, product reviews, industry news, research publications, raw-material catalogues, and
botanical and chemical databases.

## Uses

- **Count or compare notes** across many perfumes. Without the dictionary, *orris* and *iris* count
  as two notes. With it, they count as one, *iris*.
- **Search** for a note and also find the perfumes that use another name for it.
- **See which name is the usual one.** For example, *cashmere wood* and *cashmeran* name the same
  material, and *cashmere wood* is the more common name.
- **Check a decision.** Each decision follows written rules and records its reason and its
  sources, so anyone can see why two names are, or are not, the same note.

## How we decide that two names are the same note

Here a note means one smell material as perfumers know it. It can be:

- a natural raw material, such as rose or vetiver;
- a single fragrance chemical (a *molecule*), such as ambroxan;
- an *accord*: a blend of materials that perfumers treat as one smell, such as leather or sea
  notes.

Two names are the same note only if both of these are true:

1. **Same material.** Both names point to the same thing: the same plant and the same part of that
   plant, the same molecule, or the same accord.
2. **No separate smell.** The words that make the names different do not stand for a smell that
   the perfume trade treats as different. Nobody sells or describes that version as a separate
   material.

If we cannot show that both are true, the names stay two notes. A similar smell is never enough.
Lemon, lime and bergamot smell alike, but they come from three different citrus fruits, so they
are three notes. *Birch* in perfume means the smoky, leathery note of birch tar. *Birch leaf* comes
from another part of the tree, so it is a note of its own.

Some examples from the data:

| name | note | why |
|---|---|---|
| *Madagascar vanilla* | vanilla | it says where the vanilla comes from; the material is the same |
| *vanilla absolute* | vanilla | an absolute is one way to take the scent out of the plant; the material is the same |
| *orris* | iris | another name for the same material (the root of the iris plant) |
| *birch tar* | birch | a form of the same material; *birch* in perfume means this tar |
| *vanillin* | its own note | a single molecule, not the vanilla pod |
| *birch leaf* | its own note | another part of the plant, with another smell |

### Names that list two notes

Some names list two notes in one, such as *black and pink pepper*. Such a name counts as each of its
notes, and it appears under each of them. In this release, 11 names appear under two notes.

## How common each name is

For each name, the field `prevalence` says how often perfumes use this name, compared with the most
used name of the same note. We count this on a large collection of note lists in English.

The most used name of a note always has 100. The other names have a share of that. For the vanilla
note:

| name | `prevalence` |
|---|---|
| vanilla | 100 |
| vanille | 5 |
| madagascar vanilla | 4 |
| vanilla absolute | 2 |
| vanilla pod | 0.2 |

This means: for every 100 perfumes whose note list says *vanilla*, about 5 say *vanille* and about
0.2 say *vanilla pod*.

Some more points:

- Values from 1 to 100 are whole numbers. Values below 1 keep one significant digit (0.5, 0.04,
  0.009), so that no name shows 0.
- Prevalence compares the names of one note only. It does not compare one note with another, and it
  is not a share of all perfumes.
- In `names`, the names are in order of prevalence, highest first. If two names have exactly the
  same value, the canonical name comes first, then the other names in alphabetical order. The
  published numbers are rounded, so two names that show the same number are not always in
  alphabetical order.
- The canonical name is one of the names of the note, but not always the most used one. Under
  *cashmeran*, the name *cashmere wood* comes first.
- Prevalence can change in any release, because the collection of note lists grows.

## Why each name is where it is: the rules

Each name carries one or more rules in the field `rules`. A rule is a short fixed text that says
why the name is where it is. The rule texts below are the exact texts in the data, so a search
for them finds them.

### Rules on a canonical name

These rules say why a name is the one name we use for its note.

| rule text | what it means |
|---|---|
| Canonical name: the name kept for the group | the note has several names, and this is the one we use |
| No other name refers to the same note | the note has only this one name |

A canonical name can also carry, or carry instead, one of the rules from the
[`kept_apart` list](#reasons-in-kept_apart). That rule says why the note is separate from its
closest relative. For example, the canonical name *Tahitian vanilla* carries "Another species or
molecule, however similar the odour", because it comes from another vanilla plant than *vanilla*.

### Rules on the other names of a note

These rules say why a name belongs to its note.

| rule text | what it means | example |
|---|---|---|
| Spelling form of the same name: case, spacing, punctuation, hyphens, accents, ®/™ | the same name, written a little differently | *oak moss* → oakmoss |
| Singular or plural of the same name | one or many of the same thing | *juniper berries* → juniper |
| Misspelling of another name | a spelling mistake | *vanila* → vanilla |
| Another language or transliteration of the same note | the name in another language, or spelled the way another language spells it (*transliteration*) | *vanille* → vanilla |
| Established synonym: a common, botanical or trade name of the same material | another accepted name: an everyday name, the scientific plant name, or a trade name | *orris* → iris |
| Geographic origin or provenance of the same material | the name says where the material comes from | *Madagascar vanilla* → vanilla |
| Cultivar, variety or colour of the same species | a variety of the same plant (a *cultivar* is a variety bred by growers) | *blood orange* → orange |
| Grade or extraction form of the same material, such as an oil, absolute, essence, extract or butter | the name says how the scent was taken out of the plant | *vanilla absolute* → vanilla |
| A word that does not change the note, such as 'notes', 'accord', or the plant part the material is normally made from | an extra word that adds nothing | *vanilla pod* → vanilla, *cedarwood* → cedar |
| Marketing word on an accord or fantasy note, such as 'white', 'black', 'frosted', 'powdery' | a word for effect, not a different material | *white bergamot* → bergamot |
| Species of a note that stands for the whole genus | the note covers a group of related plants (a *genus*), and this name is one plant (a *species*) of it | *Atlas cedar* → cedar |
| One name that lists two or more notes: it counts as each of them | see [Names that list two notes](#names-that-list-two-notes) | *black and pink pepper* → black pepper and pink pepper |

### Reasons in `kept_apart`

The field `kept_apart` lists names that someone could take for the note, but that are separate
notes. The field `reason` says why.

| reason text | what it means | example |
|---|---|---|
| Another species or molecule, however similar the odour | another plant or another chemical, even if it smells alike | *lime* is apart from lemon |
| Another part of the plant, such as the flower, leaf or root | the same plant, but another part | *bergamot leaf* is apart from bergamot |
| Processing that changes the odour, such as smoking, roasting, candying or cooking | the material was treated in a way that changes its smell | *candied lemon* is apart from lemon |
| A general term and a specific member, or two general terms of different scope | one name is wide and the other is narrow, or both are wide but cover different things | *musk* is apart from animal notes |
| Same plant, but traded as a separate material with a different odour | the same plant gives two materials that perfumers buy and use separately | *neroli* is apart from orange blossom |
| An accord or concept that perfumery treats as its own category | perfumers treat it as a type of its own | *fougère accord* is apart from fern |
| A different material or thing, however close | a different note that none of the reasons above describes better | *ember* is apart from amber, *charcoal* from coal |

## Sources

The field `sources` holds links to pages that anyone can read:

- databases of plants and chemicals (World Flora Online, GRIN, PubChem);
- dictionaries (Wiktionary);
- catalogues of perfume raw materials (The Good Scents Company and suppliers);
- perfumery references.

A name whose rule needs no evidence, such as a misspelling or a plural, can have no source.

## Using the files

The rest of this page is a reference for users who would like to utilise the files in their own tools or code.

### The files

```
data/
  canonical_notes.json     The dictionary as one JSON document
  canonical_notes.sqlite   The same content as an SQLite database, one fact per row
```

Both files hold the same records. Either one can be used, as the tools require.

### Fields in the JSON file

`canonical_notes.json` has three keys: `version`, `licence` and `notes`. The key `notes` holds a
list with one record per note.

**A note**

| field | meaning |
|---|---|
| `canonical` | the canonical name: the one name we use for the note |
| `identity` | what the note is: the plant (scientific name) and plant part, the molecule, or the accord |
| `rationale` | a short explanation, in words, of which names the note covers and why |
| `confidence` | how sure we are of the decision: `high`, `medium` or `low` |
| `sources` | links that support the decision |
| `names` | every name of the note, the canonical name included (see below) |
| `kept_apart` | related names that are separate notes (see below) |

**A name** (in `names`)

| field | meaning |
|---|---|
| `name` | the note name, in lower case |
| `prevalence` | how often the name is used, compared with the most used name of the note (see [How common each name is](#how-common-each-name-is)) |
| `rules` | the rules that decided where this name goes, as text (see [the rules](#why-each-name-is-where-it-is-the-rules)) |
| `confidence` | how sure we are of the decision for this name: `high`, `medium` or `low` |
| `identity` | what the name refers to |
| `rationale` | a short explanation, in words, of why the name belongs to the note or is a note of its own |
| `sources` | links that support the decision; empty when the rule needs no source (a misspelling, a plural) |

**A related name that is a separate note** (in `kept_apart`)

| field | meaning |
|---|---|
| `related_name` | a name that someone could take for this note |
| `counts_as` | the note that the related name belongs to. Usually this is the name itself. For example, *cedar leaves* is apart from *cedar* and counts as *thuja* |
| `reason` | why it is a separate note, as rule texts; two or more texts are separated by "; " |

A shortened record:

```json
{
  "canonical": "bergamot",
  "identity": "Citrus bergamia, fruit peel",
  "rationale": "Bergamot is the oil expressed from the peel of Citrus bergamia. ...",
  "confidence": "high",
  "sources": ["https://www.thegoodscentscompany.com/data/es1618821.html"],
  "names": [
    {"name": "bergamot", "prevalence": 100, "rules": ["Canonical name: the name kept for the group"], ...},
    {"name": "calabrian bergamot", "prevalence": 3, "rules": ["Geographic origin or provenance of the same material"], ...},
    {"name": "white bergamot", "prevalence": 0.03, "rules": ["Marketing word on an accord or fantasy note, such as 'white', 'black', 'frosted', 'powdery'"], ...}
  ],
  "kept_apart": [
    {"related_name": "bergamot leaf", "counts_as": "bergamot leaf", "reason": "Another part of the plant, such as the flower, leaf or root"}
  ]
}
```

### Examples in Python, R and SQL

**Python**, from the JSON file:

```python
import json

with open("data/canonical_notes.json", encoding="utf-8") as file:
    dictionary = json.load(file)

canonicals_by_name = {}
for note in dictionary["notes"]:
    for name in note["names"]:
        canonicals_by_name.setdefault(name["name"], []).append(note["canonical"])

canonicals_by_name["vanilla absolute"]       # ['vanilla']
canonicals_by_name["orris"]                  # ['iris']
canonicals_by_name["black and pink pepper"]  # ['black pepper', 'pink pepper']
```

**R**, from the JSON file (with the package `jsonlite`):

```r
library(jsonlite)

dictionary <- fromJSON("data/canonical_notes.json", simplifyVector = FALSE)

canonicals_by_name <- do.call(rbind, lapply(dictionary$notes, function(note) {
  data.frame(name = vapply(note$names, function(name) name$name, character(1)),
             canonical = note$canonical)
}))

canonicals_by_name$canonical[canonicals_by_name$name == "vanilla absolute"]       # "vanilla"
canonicals_by_name$canonical[canonicals_by_name$name == "orris"]                  # "iris"
canonicals_by_name$canonical[canonicals_by_name$name == "black and pink pepper"]  # "black pepper" "pink pepper"
```

Names are in lower case, so other names must be changed to lower case before the lookup.

**SQL**, from the SQLite file:

```sql
-- The note that a name belongs to
SELECT canonical FROM names WHERE name = 'vanilla absolute';

-- All names of a note, most used first
SELECT name, prevalence FROM names WHERE canonical = 'vanilla' ORDER BY rank;

-- Why a name belongs to its note
SELECT rule FROM name_rules
WHERE canonical = 'vanilla' AND name = 'vanilla pod' ORDER BY position;

-- What is a separate note from a note, and why
SELECT related_name, counts_as, reason FROM kept_apart WHERE canonical = 'vanilla';
```

These queries run in the `sqlite3` command-line tool (`sqlite3 data/canonical_notes.sqlite`), in
Python and in R.

**Python**, with the module `sqlite3` from the standard library:

```python
import sqlite3

connection = sqlite3.connect("data/canonical_notes.sqlite")
names_of_vanilla = connection.execute(
    "SELECT name, prevalence FROM names WHERE canonical = ? ORDER BY rank", ("vanilla",)
).fetchall()
connection.close()

names_of_vanilla[:3]  # [('vanilla', 100.0), ('vanille', 5.0), ('madagascar vanilla', 4.0)]
```

**R**, with the packages `DBI` and `RSQLite`:

```r
library(DBI)

connection <- dbConnect(RSQLite::SQLite(), "data/canonical_notes.sqlite")
names_of_vanilla <- dbGetQuery(
  connection,
  "SELECT name, prevalence FROM names WHERE canonical = ? ORDER BY rank",
  params = list("vanilla")
)
dbDisconnect(connection)

head(names_of_vanilla, 3)
#                 name prevalence
# 1            vanilla        100
# 2            vanille          5
# 3 madagascar vanilla          4
```

The `?` in a query is a placeholder: the value comes from the second argument (`("vanilla",)` in
Python, `params` in R). Placeholders keep names with an apostrophe, such as *buddha's hand*, from
breaking the query.

### SQLite tables

The tables are linked by the column `canonical` (and the column `name`):

| table | one row per |
|---|---|
| `release` | key and value: `version`, `licence` |
| `notes` | note, with `identity`, `rationale`, `confidence` |
| `note_sources` | source link of a note, with its `position` |
| `names` | name of a note, with `rank` (1 = the most used name) and `prevalence` |
| `name_rules` | rule text of a name, with its `position` |
| `name_sources` | source link of a name, with its `position` |
| `kept_apart` | related name that is a separate note, with `counts_as` and `reason` |

## Versions

Each release has a git tag `vMAJOR.MINOR.PATCH`. The files of a release can be downloaded from its tag (GitHub page "Tags").

- **MAJOR** (the first number) goes up when an existing name moves to another note, or when a rule
  changes.
- **MINOR** (the second number) goes up when new names are added, or when texts are revised across
  the whole dictionary, and no existing name moves.
- **PATCH** (the third number) goes up when single texts or sources are corrected and every name stays
  in its note.

| version | date | changes |
|---|---|---|
| 1.1.0 | 2026-12-04 | The explanation texts no longer name the reference sites; the references stay in `sources` |
| 1.0.1 | 2026-12-03 | Three rule texts reworded as full phrases, without "…"; no name changes its note |
| 1.0.0 | 2026-12-03 | First public release: 1,756 canonical notes, 2,522 names |

## Accuracy, updates and corrections

We made every effort to make this list as complete and accurate as possible. It is nevertheless
provided as is, without any guarantee. SABAEN updates the list regularly as new information
becomes available (see [Versions](#versions)).

Corrections and additions are welcome as pull requests. Please give the reason for each change and
a source that supports it. Accepted changes appear in the next release.

## How to cite

> SABAEN (2026). *Perfume note dictionary*, version 1.1.0.
> https://github.com/sabaen-labs/perfume-note-dictionary

## Licence

The dictionary is released under the [Creative Commons Attribution 4.0 International licence
(CC BY 4.0)](LICENSE). It may be shared and changed for any purpose, also for commercial use, with
credit as shown in "How to cite". The code examples in this README may be copied without
conditions. The pages behind the source links belong to their owners.
