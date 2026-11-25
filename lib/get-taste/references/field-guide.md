# Field-guide editing

## Select and connect the knowledge

Read across the research material before choosing an outline. Identify the
concepts, phenomena, explanatory links, and measurement distinctions that best
orient a reader entering the field, and let those drive selection rather than
allocating space by report length or research order.

Merge overlapping material into one clear explanation. Retain a concrete case
when it illuminates several ideas at once; drop cases that merely repeat it.
Preserve cross-level and cross-subfield connections even when that means cutting
long lists of isolated details.

Let the content determine the structure. Use tables for side-by-side methods or
terminology comparisons, and connected prose for developmental or mechanistic
arguments. Merge sections doing the same explanatory work and separate distinct
questions. Example guides calibrate editorial judgment, not required chapters.

## Write knowledge that conveys judgment

Explain what concepts mean and how practitioners use them. Connect theory to
phenomena and, where helpful, to data or model operations. Include equations
when they clarify a quantity or mechanism, defining variables, units, and
assumptions—and use standard Markdown math delimiters (`$...$` and `$$...$$`).
A few well-chosen analyses teach more than an exhaustive catalog of metrics.

Teach habits of reasoning and crisp prose by example: state what a decoder
predicts, which conditions were held out, and how the result bears on the
question, rather than repeating disclaimers that classification does not prove
mechanism. Concrete distinctions—such as an estimator versus its target
quantity, or within-person change versus a between-group contrast—carry real
explanatory weight.

Use established disciplinary terminology and define terms at first substantive
use. A compact terminology table helps disambiguate overloaded words. Name
quantities and comparisons explicitly, and mark invented illustrations as such.
Avoid repetitive boilerplate contrasts ("X is not Y", "are distinct questions")
and meta-commentary about the guide itself ("this note helps agents...").

Keep observations, source interpretations, and synthesis distinguishable.
Attribute consequential claims, explain substantive disagreements, and qualify
conclusions where interpretation depends on assumptions. Exploratory findings
belong where informative without being overstated or buried under generic
caveats.

Make the guide self-contained, including essential prerequisites. A project may
motivate the guide, but its local files, implementation plan, and history do not
belong in reusable domain knowledge.

## Apply the editorial budget

Follow the language and body-word budget in [SKILL.md](../SKILL.md) (or any
explicit user override). Count tables and substantive captions toward body
length, and count the bibliography separately. Compress and prioritize before
requesting more space, and keep explanations in the main text rather than
overflowing into appendices. A concise, cohesive guide needs no padding.

## Select and format references

Cite sources that anchor key claims and serve as strong reading entry points.
Prefer a focused set of reviews and landmark empirical or methodological works
over carrying forward every reference from intermediate reports. Keep the
bibliography lean, with no unsupported claims and no unrelated papers bundled
into one entry.

Format citations as Markdown footnotes under a bibliography heading such as
`## References` or `## Selected references`. Include author surnames, year,
linked title, italicized venue or publisher, and a brief relevance note. List up
to four surnames; for five or more, use the first surname followed by `et al.`.

```markdown
[^key]: Surname, Surname & Surname (Year). [Title](DOI-or-stable-URL).
    *Publication*. Brief reading or scientific contribution.
```

Verify metadata, author order, titles, and footnote links before delivery. A
guide synthesized from returned reports may cite their sources without implying
fresh reading of every original paper, provided uncertain claims are checked.
Report material access limits in the handoff, and place scientific
qualifications directly beside the claims they affect.

## Edit the completed guide

Read through for flow, precision, and economy—not just coverage. Verify that key
terms are clearly defined, examples earn their space, headings track the
argument, and technical details serve the field's questions. Cut repeated setup
and filler without flattening scientific distinctions. Validate length and
footnotes as specified in `SKILL.md`, then deliver.
