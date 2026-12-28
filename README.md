# Reversible Meaning Representation (RMR)

RMR is an open representation of what a text means, made so that the text can
be written again from it: in the language it came from, or in another one.

```
text --analyze--> RMR --generate--> text
```

**[Read the specification](spec.md)**: version 0.1, a draft for review. Names
may still change.

- **Two layers.** The meaning, and how it was said. Everything about how it was
  said is inside objects named `expression`. Delete them, and what is left is
  the meaning.
- **Concepts that belong to no language.** A word sense is identified by its
  number in the [Interlingual Index](https://github.com/globalwordnet/cili).
- **Two written forms**, JSON and KBB (the text form of an NLP++ knowledge
  base), with the same content.
- **No particular program needed.** Any analyzer may write it and any generator
  may read it.

## Comments

The specification ends with [open questions](spec.md#open-questions). Answers,
problems and sentences it cannot represent are welcome as
[issues](https://github.com/VisualText/rmr/issues), above all from languages
unlike English, Portuguese and Spanish.

## Using it in NLP++

The [VisualText](https://github.com/VisualText) help has a
[page on RMR](https://github.com/VisualText/visualtext-files/blob/main/Help/markdown/vscode/rmr.md)
that shows how an NLP++ analyzer writes and reads it.

## License

[Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0). You may
share and adapt the specification, also commercially, if you give credit to
Conceptual Systems and say what you changed. Programs that read or write RMR need no
permission.
