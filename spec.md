# Reversible Meaning Representation (RMR)

Version 0.2, draft for review. What is new: [Changes since 0.1](#changes-since-01).

RMR is an open representation of what a text means, made so that the text can
be written again from it: in the language it came from, or in another one.

```
text --analyze--> RMR --generate--> text
```

That sets the rule for what belongs in it. If a sentence cannot be written
again because something is missing, the representation is incomplete, and what
is missing is added. Reversibility is a goal that is measured (see
[Measuring reversibility](#measuring-reversibility)), not a promise that every
sentence comes back word for word.

RMR does not depend on any program or programming language: any analyzer may
write it and any generator may read it. It has two written forms with the same
content, [JSON and KBB](#json-and-kbb).

## Two layers

| Layer | Holds | Who needs it |
|-------|-------|--------------|
| **Meaning** | what is said: the things, what happens, who does what, when, whether it is denied | every reader |
| **Expression** | how it was said: order, voice, what was left unsaid, the words of the source language | a generator that wants to stay close to the original |

Everything in the expression layer is inside an object named `expression`, on
the node it is about. This gives RMR its basic property:

> **Delete every `expression` object, and what is left is the meaning.**

Two sentences that mean the same in two languages should have the same
meaning layer, and may differ in their expression.

Inside `expression`, an object named `source` holds what only makes sense in
the language that was read: its words, its prepositions, its contractions. A
generator of another language must ignore `source`. It may use the rest of
`expression`: that a phrase opened the sentence, for example, can be kept in
many languages.

## Example

English "I like music" and Spanish "Me gusta la música" are built differently:
in Spanish the music is the subject, and it takes an article. Their meaning
layer is the same. This is the Spanish sentence, as JSON
and as KBB:

<!-- example: gusta -->
```json
{
  "rmr": "0.2",
  "sentences": [
    {
      "text": "Me gusta la música.",
      "language": "es",
      "entities": [
        {
          "id": "entity1",
          "type": "pronoun",
          "concept": { "label": "I" },
          "person": 1,
          "number": "singular",
          "expression": { "source": { "word": "me" } }
        },
        {
          "id": "entity2",
          "type": "noun",
          "concept": { "label": "music", "sense": "music.n.01", "ili": "i73566", "class": "communication" },
          "number": "singular",
          "expression": { "source": { "word": "música", "determiner": "la" } }
        }
      ],
      "events": [
        {
          "id": "event1",
          "concept": { "label": "like", "sense": "like.v.02", "ili": "i30622", "class": "emotion" },
          "tense": "present",
          "arguments": [
            { "role": "experiencer", "slot": "subject", "ref": "entity1" },
            { "role": "stimulus", "slot": "object", "ref": "entity2" }
          ],
          "expression": { "source": { "word": "gustar" } }
        }
      ]
    }
  ]
}
```

The same as KBB:

```
rmr: rmr="0.2"
  sentences
    sentence1: text="Me gusta la música.", language=es
      entities
        entity1: type=pronoun, person=1, number=singular
          concept: label=I
          expression
            source: word=me
        entity2: type=noun, number=singular
          concept: label=music, sense="music.n.01", ili=i73566, class=communication
          expression
            source: word=música, determiner=la
      events
        event1: tense=present
          concept: label=like, sense="like.v.02", ili=i30622, class=emotion
          arguments
            argument1: role=experiencer, slot=subject, ref=entity1
            argument2: role=stimulus, slot=object, ref=entity2
          expression
            source: word=gustar
```

And this is the English one:

<!-- example: like -->
```json
{
  "rmr": "0.2",
  "sentences": [
    {
      "text": "I like music.",
      "language": "en",
      "entities": [
        {
          "id": "entity1",
          "type": "pronoun",
          "concept": { "label": "I" },
          "person": 1,
          "number": "singular"
        },
        {
          "id": "entity2",
          "type": "noun",
          "concept": { "label": "music", "sense": "music.n.01", "ili": "i73566", "class": "communication" },
          "number": "singular"
        }
      ],
      "events": [
        {
          "id": "event1",
          "concept": { "label": "like", "sense": "like.v.02", "ili": "i30622", "class": "emotion" },
          "tense": "present",
          "arguments": [
            { "role": "experiencer", "slot": "subject", "ref": "entity1" },
            { "role": "stimulus", "slot": "object", "ref": "entity2" }
          ]
        }
      ]
    }
  ]
}
```

The same as KBB:

```
rmr: rmr="0.2"
  sentences
    sentence1: text="I like music.", language=en
      entities
        entity1: type=pronoun, person=1, number=singular
          concept: label=I
        entity2: type=noun, number=singular
          concept: label=music, sense="music.n.01", ili=i73566, class=communication
      events
        event1: tense=present
          concept: label=like, sense="like.v.02", ili=i30622, class=emotion
          arguments
            argument1: role=experiencer, slot=subject, ref=entity1
            argument2: role=stimulus, slot=object, ref=entity2
```

## JSON and KBB

RMR is written as JSON (`rmr.json`) or as KBB (`rmr.kbb`), the indented text
form of a knowledge base in NLP++, which is shorter and easier to read. Either
can be made from the other:

| JSON | KBB |
|------|-----|
| the outermost object | the line `rmr` |
| an object | a line with its name, indented two spaces more than the line it belongs to |
| `"tense": "present"` | `tense=present` on the line of its object, after `:`, with `, ` between attributes |
| an object in a list | a line named by the kind and its number: `sentence1`, `argument2` |
| `"id": "entity1"` | the name of the line |
| a list of values, `["progressive", "perfect"]` | `[progressive,perfect]` |

In KBB a value that holds a space or punctuation is in double quotes. The
order of attributes means nothing in either form.

## General rules

1. **Do not guess.** An attribute the analyzer cannot decide is left out.
   Absent means "not known or not applicable", never "no". See
   [What silence means](#what-silence-means).
2. **`text` is for people.** It holds the original sentence for comparison. A
   generator must not read it.
3. **Ids** are `entity1`, `entity2` ... and `event1`, `event2` ..., numbered in
   each sentence in the order of the list, with no gap. `ref` holds the id of an entity or an
   event of the same sentence.
4. **The order of a list** says nothing but the ids, except that events are
   listed in the order they stood in the text.
5. **Unknown attributes are ignored** by a reader, so a later version can add
   to an earlier one.
6. **What could not be placed is said.** Words the analyzer found no place for
   go in the sentence's `unplaced`, and are not dropped silently.

## Concepts

Whatever has a word meaning (an entity, an event, a state, a modifier)
carries a `concept`:

| Attribute | Value |
|-----------|-------|
| `ili` | the concept's identifier in the [Collaborative Interlingual Index](https://github.com/globalwordnet/cili), which belongs to no language |
| `sense` | the name of the same concept in Princeton WordNet 3.0 (`music.n.01`) |
| `label` | an English word for it. See [Labels](#labels). |
| `class` | the broad kind WordNet puts the sense in: `person`, `artifact`, `motion`, `emotion` |
| `name` | 1 where the word is a proper name. See [Names](#names). |

`ili` is what identifies the concept; `sense` and `label` let people read it.
Where there is no `ili`, as with pronouns, names and words WordNet lacks, the
`label` is all there is. English is used for labels because one language had
to be chosen, and nothing should be concluded from it.

## Sentence

| Attribute | Layer | Value |
|-----------|-------|-------|
| `text` | none | the original sentence |
| `language` | none | the language it was read from, as an ISO 639-1 code |
| `entities`, `events` | meaning | the nodes of the sentence |
| `modifiers`, `relations` | meaning | what belongs to the sentence as a whole: a greeting, a formula ("Thank you for coming") |
| `question` | meaning | 1 where a sentence with no event asks something ("And you?"). Elsewhere `mood` says it: see [Questions](#questions). |
| `unplaced` | none | words with no place found |

## Entities

An entity is what is talked about: a thing, a person, a time, a group.

| Attribute | Layer | Value |
|-----------|-------|-------|
| `type` | meaning | `noun`, `pronoun`, `number`, `date`, `group` |
| `concept` | meaning | see [Concepts](#concepts) |
| `proper_name` | meaning | a name that goes with a common noun ("Doctor **Reyes**") |
| `definite` | meaning | 1 where the hearer is taken to know which one, 0 where not. See [Definiteness](#definiteness). |
| `determiner` | meaning | the English label of a determiner that says more than `definite`: `this`, `that`, `other`. Never a possessive. |
| `quantifier` | meaning | the English label: `many`, `each`, `several` |
| `quantity` | meaning | the number counted, in figures |
| `time` | meaning | on a `date`: what the time says. See [Times](#times) |
| `number` | meaning | `singular`, `plural`. See [Number and person](#number-and-person). |
| `person` | meaning | 1, 2, 3, on a personal pronoun only |
| `person_options` | meaning | the persons it could be, where the text does not decide |
| `gender` | meaning | on a pronoun: `masculine`, `feminine`, `neuter`. The grammatical gender of a noun is not meaning and goes in `source`. |
| `animate` | meaning | 1 for a person or animal |
| `negated` | meaning | 1 for "no", "none" ("**no** answer") |
| `interrogative` | meaning | 1 for what is asked about |
| `nominal` | meaning | 1 where a quality stands for those who have it ("the rich") |
| `degree` | meaning | the degree of that quality ("the **most** important") |
| `members`, `conjunction` | meaning | on a group: a list of objects that each have a `ref`; and `and`, `or` ... |
| `possessor` | meaning | the id of an entity. See [Possessors](#possessors). |
| `appositive` | meaning | the id of an entity |
| `relative`, `complement` | meaning | the id of an event: "the girl **who sang**", "the decision **to leave**" |
| `modifiers`, `relations` | meaning | see below |

| In `expression` | Value |
|-----------------|-------|
| `unsaid` | 1 for an entity the text implies and does not name: the "you" of an order, the subject Spanish drops |
| `standalone` | 1 for a phrase that stands with no event |
| `verb_person` | 3 where the person spoken to is given a verb in the third person: *você*, *usted*. Their `person` is 2. |
| `article_dropped` | 1 where the article was said and English has none there: *no domingo*, "on Sunday"; *La Navidad*, "Christmas" |
| `source.word` | the word as it was read, by its lemma |
| `source.determiner` | the determiner as it was read |
| `source.dropped_determiner` | an article English does not say there: *la* in *La Navidad* |
| `source.quantity` | the number as it was read, where that was in words |
| `source.gender` | the grammatical gender of the noun |
| `source.number` | `plural` where the word is plural and the thing is one: *os Estados Unidos*. See [Number and person](#number-and-person). |
| `source.quantifier`, `source.conjunction` | the quantifier, and the conjunction of a group, as they were read |

### Times

"Last year" is not a word that can be looked up, and each language says it in
its own way: *no ano passado*, *el año pasado*. An entity of type `date`
therefore has an object `time` that says what the expression means:

| Attribute | Value |
|-----------|-------|
| `frame` | how the time is placed: `last`, `next`, `this`, `that`, `every`, `all`, `ago`; `following`, counted from a time told of and not from now ("**the next** day"); or a day named from now: `yesterday`, `today`, `tomorrow`, `tonight` |
| `unit` | the English label of the unit that is framed: `year`, `week`, `night`, `summer` |
| `weekday` | 1 (Monday) to 7 (Sunday) |
| `month`, `day`, `year` | in figures: the month 1 to 12, the day of the month, the year |
| `part` | the part of the day: `morning`, `afternoon`, `evening`, `night` |

| English | `time` | Beside it |
|---------|--------|-----------|
| last year | `frame=last, unit=year` | |
| on Monday morning | `weekday=1, part=morning` | |
| on Mondays | `frame=every, weekday=1` | |
| August 30, 2022 | `month=8, day=30, year=2022` | |
| three weeks ago | `frame=ago, unit=week` | `quantity=3` |
| every two weeks | `frame=every, unit=week` | `quantity=2` |
| many years ago | `frame=ago, unit=year` | `quantifier=many` |

The units counted are the `quantity` or the `quantifier` of the entity. The
preposition is on the relation, as for any other entity; a generator uses the
one its language has for that time. Where an analyzer cannot take a time apart
it leaves `time` out, and the `label` of the `concept` holds the words.

## Events

An event is what happens or what holds.

| Attribute | Layer | Value |
|-----------|-------|-------|
| `concept` | meaning | see [Concepts](#concepts) |
| `state` | meaning | what is said of the subject ("is **happy**"): an object with its own `concept` and `degree` |
| `existential` | meaning | 1 for "there is ..." |
| `prefix` | meaning | the English label of a word that goes before the verb and narrows it ("**double** check") |
| `tense` | meaning | `present`, `past`, `future`, `conditional` |
| `aspect` | meaning | a list: `progressive`, `perfect`, `imperfective`, `resultative`. See [Aspect](#aspect). |
| `mood` | meaning | `imperative`, `interrogative`; absent for a statement |
| `modal` | meaning | `can`, `may`, `must`, `should`, and no other. See [Modals](#modals). |
| `negated` | meaning | 1 |
| `negator` | meaning | the English label, where it says more than "not": `never` |
| `polite` | meaning | 1 for a request marked as polite |
| `reflexive` | meaning | 1 where the one who acts is the one acted on |
| `arguments` | meaning | who and what takes part: see [Arguments](#arguments) |
| `impersonal` | meaning | 1 where nobody and nothing is the subject ("It rained") |
| `complement` | meaning | the id of the event that completes this one ("wants **to learn**"). See [Complements](#complements). |
| `coordinate`, `conjunction` | meaning | the id of the event this one is joined to, and `and`, `but`, `or` ... |
| `connective` | meaning | the English label of a conjunction that opens the sentence and joins it to nothing in it ("**So** we left") |
| `relative_label` | meaning | the English preposition of a relative clause ("the day **on** which we met") |
| `modifiers`, `relations` | meaning | see below |

| In `expression` | Value |
|-----------------|-------|
| `voice` | `passive`; absent for active. It does not change who did what. |
| `form` | `infinitive`, `gerund`, `participle`, on a verb with no tense |
| `subject` | `after`: the subject stood after the verb. `unsaid`: it was not repeated from the clause before |
| `presentative` | 1 for "Here is ..." |
| `support` | the verb says little and its object says what happens ("**make** a decision"): 1 where it is the noun's usual verb, 2 where it is another |
| `support_side` | `give` or `take`: which side of the event the subject is on |
| `support_sided` | 1 where the noun has a verb for the other side too |
| `complementizer` | the English label of the word that opened a clause used as a complement: `that`, `what` |
| `relative_word` | the English label of the word that opened a relative clause, where it was not plain "that": `who`, `which`, `where`, `whose`, `when` |
| `object_marked` | 1 where the verb marks its object with a preposition: "listen **to**", *gostar **de*** |
| `source.word` | the verb as it was read, by its lemma |
| `source.object_mark`, `source.recipient_mark`, `source.complement_mark` | the preposition the verb took, where the analyzer kept it |
| `source.recipient_clitic` | a pronoun that repeated the recipient (***le** dio el libro a Juan*) |
| `source.modal`, `source.negator`, `source.complementizer`, `source.conjunction`, `source.connective`, `source.relative_label`, `source.relative_word` | those words as they were read: `relative_word` = *donde*, *cujo*, *el cual* |
| `source.subjunctive` | 1 where the verb was in the subjunctive |
| `source.periphrastic` | 1 where the future was said with an auxiliary |
| `source.pronominal` | 1 where the verb is a word of its own with its pronoun (*quejarse*) |
| `source.contracted`, `source.negator_contracted` | 1 for "it's", "don't" |
| `source.clitic` | `after`: the pronoun leaned on the end of the verb (*verlo*) |
| `source.bare` | 1 for a relative clause with no pronoun ("the letter she wrote") |

### Arguments

Each argument is an object:

| Attribute | Value |
|-----------|-------|
| `ref` | the id of an entity, or of an event where a clause fills the place |
| `role` | what part it plays. Left out where not known. |
| `slot` | where it stands beside the English verb of the `label`, said in the active: `subject`, `object`, `indirect`, `pivot` (the subject of "be", what exists), `attribute` (what "be" says it is) |

**`role` is the meaning; `slot` is a support.** "John broke the window" and
"The window broke" have the window in different slots, and in the same role,
`undergoer`. A generator needs `slot` wherever the role is not known, so this version
keeps both. `slot` depends on English, and the intention is to remove it when
roles are complete.

## Relations

A relation ties an entity or an event to whatever holds it, and is said in
English with a preposition or a conjunction.

| Attribute | Layer | Value |
|-----------|-------|-------|
| `ref` | meaning | the id of an entity or event |
| `role` | meaning | what the relation says, from the list below |
| `label` | meaning | the English preposition or conjunction: `before`, `because`. It is finer than the role: "under" and "on" are both `place`. |
| `governor` | meaning | what the relation belongs to, where that is not the event as a whole: the `slot` of an argument (`object`, `pivot`), or `verb` |

| In `expression` | Value |
|-----------------|-------|
| `fronted` | 1 where it stood before the subject |
| `comma` | 1 where a comma set it off |
| `governed` | 1 where the preposition has no meaning of its own and is fixed by the word before it ("afraid **of**") |
| `source.word` | the preposition or conjunction as it was read |

## Roles

One list serves arguments and relations. The first group is the set of general
participant roles of [Uniform Meaning Representation](https://github.com/umr4nlp/umr-guidelines),
used here under the same names so that data can move between the two.

| Group | Roles |
|-------|-------|
| Participants and circumstances, from UMR | `actor`, `undergoer`, `theme`, `recipient`, `force`, `causer`, `experiencer`, `stimulus`, `instrument`, `companion`, `material`, `source`, `place`, `start`, `goal`, `affectee`, `cause`, `manner`, `reason`, `purpose`, `temporal`, `extent` |
| Also from UMR | `topic`, `part`, `path`, `direction`, `duration`, `frequency`, `condition`, `concession` |
| Added by RMR | `comparison` ("taller **than Ana**") |

`other-role` of UMR is not used: a role that is not known is left out.

## Modifiers

| Attribute | Layer | Value |
|-----------|-------|-------|
| `concept` | meaning | see [Concepts](#concepts) |
| `kind` | meaning | `adj`, `noun`, `num`, `adv`, `verb`, `time`, `predicative`, `interjection` |
| `degree` | meaning | `more`, `most`, `less`, `least`, `equal`, `very`, `enough`, or another English label |
| `conjunction` | meaning | what joins it to the one before |

| In `expression` | Value |
|-----------------|-------|
| `place` | `before`, `front`, `end`, where it was not in the place its language usually gives it |
| `comma` | 1 where a comma set it off |
| `source.word` | the word as it was read |

## One way to write it

Two analyzers that understood the same thing should write the same thing. Where
a language offers several ways to say something, or this format several places
to put it, the rules here choose one.

### What silence means

A language makes its speakers say some things and lets them leave out others.
English "I knew" does not say whether the knowing went on; Portuguese
*conhecia* does. Portuguese *você* is one person; English "you" may be several.

1. An attribute is in the meaning layer if it says something about the world
   or about what the speaker wants. What only follows from the grammar of the
   language goes in `source`.
2. An analyzer writes such an attribute where **its** language says it, and
   leaves it out where it does not. It does not write what another language
   would have said.
3. When two documents are compared, an attribute that only one of them has is
   **unsaid** in the other. That is not a contradiction. Two different values
   are.
4. A generator whose language has to say what the document leaves out chooses
   for itself, and the choice is its own, not part of the meaning it was given.

So the meaning layers of a sentence and its translation should not
**contradict** each other. They are equal only where both languages say the
same amount.

### Possessors

A possessive word is a `possessor` that points to an entity, never a
`determiner`. For "my knee", *meu joelho*, *mi rodilla*:

```
entity1: type=pronoun, person=1, number=singular
  concept: label=I
entity2: type=noun, number=singular, possessor=entity1
  concept: label=knee
```

- The possessor is an entity of its own even where the same person is already
  in the sentence ("**I** hurt **my** knee" has two). Who is who is not
  recorded in this version.
- `definite` is left out beside a `possessor`, which already says which one,
  except for 0: "**a** friend of mine".
- Where the word does not decide whose (*su*: his, her, its, their, your), the
  entity has `person_options`, and no `label`, `person`, `number` or `gender`.
- The possessive is on what it belongs to: in "my sister's friends" the
  possessor of "sister" is `I`, and that of "friends" is "sister".
- Where the language does not say whose (*Me duele la cabeza*, "My head
  hurts"), no `possessor` is written.

### Number and person

- `number` is written on every noun, names included, and on every personal
  pronoun and demonstrative, wherever the text says it. `singular` is written
  too: left out, it would mean "not known".
- `number` counts the things and not the endings of the word: "the scissors",
  "the United States" and *os Estados Unidos* are `singular`. So is what is not
  counted, "music". With a `quantity` above one it is `plural`. That such a
  word takes a plural verb (*Los Estados Unidos **son***) is said by
  `source.number`.
- `person` is only for the personal pronouns: I, you, he, she, it, we, they. A
  noun, "this", "something" or "who" has none.

### Definiteness

`definite` is about the hearer, not about the article. Where the article does
not say which one, `definite` is left out and the article goes in
`source.determiner`:

- a kind or a substance in general: *Me gusta **la** música*;
- a name: ***o** Tom*, "**the** United States".

### Questions

`mood` = `interrogative` is on the event that is asked about, and `question` is
not written beside it.

- Events joined by `coordinate` each have it, if each is asked.
- A clause inside the sentence does not: in "Do you know who came?" only "know"
  is `interrogative`. The entity "who" has `interrogative` = 1.
- What is asked for has `interrogative` = 1, in both kinds of clause.

### Modals

`modal` has one of four values, and the time is in `tense`, so that a form such
as "could" is taken apart:

| English | Portuguese, Spanish | `modal` | `tense` |
|---------|---------------------|---------|---------|
| can find | *pode*, *puede encontrar* | `can` | `present` |
| could not find (and did not) | *não pôde*, *no pudo encontrar* | `can` | `past` |
| could find (if ...) | *poderia*, *podría encontrar* | `can` | `conditional` |
| may, might rain | *pode ser que chova*, *puede que llueva* | `may` | `present` |
| must go | *deve*, *debe ir* | `must` | `present` |
| should go | *deveria*, *debería ir* | `should` | `present` |
| should have gone | *deveria ter ido*, *debería haber ido* | `should` | `present`, with `aspect` = `[perfect]` |
| would go | *iria*, *iría* | none | `conditional` |

- Where the text does not decide which "could" it is, `tense` is left out.
- *puede que* is `may`. *poder* before a verb is `may` only where the text
  shows that it means "perhaps"; otherwise it is `can`.
- "have to", *ter que*, *tener que*, "need to" and "be able to" are not modals
  here. They are events with a `complement`, since "You do not have to go" and
  "You must not go" differ. The `label` of the first three is `have to`.
- "going to", *vai*, *va a* before a verb are `tense` = `future`.

### Complements

A clause is a `complement` where the word before it asks for it, and a
`relation` where the word that opens it says something of its own.

| | Written as |
|---|---|
| "says **that he knows**", *dice **que sabe*** | `complement` of "say" |
| "happy **to play**", *felizes **por jogarem***, *felices **de jugar*** | `complement` of the event that holds the `state` |
| "the decision **to leave**" | `complement` of the entity "decision", whatever the verb is |
| "**To govern** is not easy" | an argument, `slot` = `subject` |
| "came **to help**", "left **because** it rained", "**if** he comes" | `relation`, with its `label` |
| "too proud **to accept**" | `relation`, `label` = `to` |

The test: "that", "to", *que*, *de* add nothing by themselves, while "because",
"if", "before", and "to" in the sense of "in order to" do. A linking word that
adds nothing is never the `label` of a relation: it goes in `complementizer` or
`source.complement_mark`.

### Aspect

An analyzer writes an aspect only where a form of its language marks it:

| Value | Says | Marked by |
|-------|------|-----------|
| `progressive` | it is under way at that time | "is singing", *está cantando* |
| `perfect` | it is over before that time and still matters to it | "has sung", *había cantado* |
| `imperfective` | it is seen from inside, as going on or repeated, with no end told | *cantava*, *cantaba*, "used to sing" |
| `resultative` | a state left by something that happened | *está quebrado*, *está roto* |

The English simple past marks none of them: "knew" has no `aspect`.

The subjunctive follows, nearly always, from the word it depends on. It is not
a `mood`: it goes in `source.subjunctive`.

### Names

- The `label` of a name is the name as it was read. "Mary" and *Maria* are two
  labels: whether they are one person is not for the analyzer to say.
- A name with an `ili`, as countries and big cities have, takes the English
  name as its `label`: *Estados Unidos* is `United States`.
- To compare two documents, a table of names that correspond may be used, if
  that is reported.

### Labels

- **Where there is an `ili`, it alone says which concept it is.** Two documents
  with the same `ili` agree, whatever the `label`. The `label` is then the
  English word closest to the one read ("kiss", even if the name in `sense` is
  `snog`).
- Where there is none, the `label` is all there is, so for the words of grammar
  it comes from this list:

| Kind | Labels |
|------|--------|
| personal pronouns | `I`, `you`, `he`, `she`, `it`, `we`, `they`, whatever their place in the sentence ("me" is `I`) |
| demonstratives | `this`, `that`; "these" and "those" are the same with `number` = `plural` |
| question words | `who`, `what`, `which`, `where`, `when`, `why`, `how`, `how much`, `how many` |
| indefinites | `someone`, `something`, `anyone`, `anything`, `everyone`, `everything`, `no one`, `nothing`, `one`; "somebody" is `someone` |

- `which` is for a choice among things that were named or are at hand; what is
  open is `what`: *Qual é o seu nome?*, "What is your name?".
- A label of several words has spaces, not underscores: `point of view`.
- A verb and its particle are one label where they are one sense: `give up`,
  `get up`. A preposition the verb only takes is not in it: "listen to" is
  `listen`, and "come to the meeting" is `come` with a relation `to`.
- A word of the source language is never a `label`. If no English word is
  found, the `label` is left out and the word is in `source.word`.

## Measuring reversibility

A round trip reads a sentence into RMR and writes it again in the same
language, without looking at `text`. Every sentence is its own expected
answer. A system that claims to support RMR should report two figures on
sentences it was not built on:

| Figure | Generator reads | Shows |
|--------|-----------------|-------|
| **Full** | both layers | how much of the sentence RMR and the system keep |
| **Meaning only** | the meaning layer | what the expression layer is worth |

Report exact matches, and a similarity measure such as chrF. A sentence that
says the same in other words is a failure of the first and not of the second.

The figures measure the analyzer, the generator and the representation
together. To see what one attribute is worth, take it out and compare.

## Measuring across languages

A second measurement asks whether two languages lead to the same meaning.
Read a sentence and its translation, delete every `expression`, and compare
what is left, statement by statement. For attributes, report three figures
apart from each other: the same value, **unsaid** in one of the two, and
**contradicted**. Give the same figures for sentences that are not translations
of each other, since any two sentences share something.

## Conformance

An RMR document

1. is a JSON object, or its KBB form, with `rmr`, the version, and `sentences`;
2. follows [One way to write it](#one-way-to-write-it);
3. numbers its ids as [above](#general-rules), and has no `ref` that leads nowhere;
4. uses only the listed values where this document gives a closed list;
5. keeps what belongs to the expression layer inside `expression`.

A generator conforms if it does not read `text`, and does not read `source`
when it writes a language other than the sentence's `language`.

## Not covered in 0.2

- **Who is who.** That "she" is the woman of the sentence before, or that "my"
  is the "I" of the same sentence, is not recorded.
- **Scope.** "Every girl did not sing" has two readings, and RMR does not say
  which.
- **Modality** is one of four English labels, not a scale of certainty or
  obligation. "She must go" and "She must be tired" are written alike.
- **A time line.** Events have a tense, and may have a [time](#times), but are
  not placed in order.

## Open questions

1. **`slot`** depends on English. Is it acceptable until roles are complete?
2. **`tense` and `aspect`** use names of our own. Should they follow Universal
   Dependencies? The names do not match one for one: its `Perf` is the
   perfective, not the English perfect.
3. **Voice** is treated as expression. In some languages the passive also says
   what the sentence is about, which may be meaning.
4. **Support verbs**: UMR drops the verb of "make a decision" and keeps the
   decision as the event. RMR keeps both.
5. **Is the split right for languages unlike English, Portuguese and
   Spanish?** It has not been tried on one.
6. **The subjunctive** can be meaning: *busco un libro que tenga dibujos* is any
   book with pictures, *que tiene dibujos* a certain one. Is `definite` enough
   for that?
7. **`governor`** on a relation says what [a relation on the entity
   itself](#entities) could say. Should it go, as `complement_governor` did?
8. **What is not counted** ("furniture", *muebles*) is `singular` in one language
   and `plural` in another. Should `number` be left out there?

## Changes since 0.1

| | 0.1 | 0.2 |
|---|-----|-----|
| Possessive | `determiner` = `my`, or `possessor` | `possessor` only |
| `person` | on any entity | on personal pronouns only |
| `number` | not said when to write it | on every noun, personal pronoun and demonstrative, `singular` too |
| `definite` | not said for names and kinds | left out there, and beside a `possessor` |
| Question | `question`, `mood`, or both | `mood`; `question` only with no event |
| `modal` | any English label | `can`, `may`, `must`, `should`, with the time in `tense` |
| Completing clause | `complement` or a relation "that" | `complement` |
| `complement_governor` | on the event | removed: the `complement` is on the entity it belongs to |
| `subjunctive` | a `mood` | `source.subjunctive` |
| `aspect` | names only | each value defined; written only where it is marked |
| `source.number` | not there | the grammatical number, where it is not that of the thing |
| `source.relative_word` | not there | the word that opened a relative clause, as it was read |
| `label` | "an English word" | a list for the words of grammar; spaces, no underscores; `ili` decides |
| Absent attribute | "not known or not applicable" | the same, and "unsaid" is told from "contradicted" when comparing |

A document in 0.1 can be turned into 0.2 from what it holds, except where 0.1
left something out.

## Credits

Role names come from the UMR guidelines. Concept identifiers come from the
Collaborative Interlingual Index (CC BY 4.0) and sense names from Princeton
WordNet 3.0.

## License

© 2026 Conceptual Systems. This document is licensed under
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
(CC BY 4.0).
