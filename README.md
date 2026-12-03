# gUFO-MathML Core

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/mathml#`. Turtle prefix `mathml`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.

## Edition

MathML Core, W3C Candidate Recommendation Snapshot, 24 June 2025. Pinned at `references/CR-mathml-core-20250624.html` (`https://www.w3.org/TR/2025/CR-mathml-core-20250624/`). Encoding stops at that date. The clause map is `docs/clause-map.md`. The spine imports gUFO and markup only and declares no domain class.

The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. `gufo-harness-html` is already a test dependency. A PDF edition adds `com.hiltonroscoe.gufo:gufo-harness-pdf` and is not part of that comparison.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `mathml:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Event-B

Read with `skills/eventb-spec-reading/SKILL.md` against MathML Core, Candidate Recommendation Snapshot, 24 June 2025, under `references/`. `ontology/clauses.ttl` has no leaves and `ontology/coverage.ttl` has no entries. The spine `https://hiltonroscoe.com/ns/gufo/mathml#` is the only reasoned module, and it declares no domain class, so no clause has a declaring document. Each sentence is recorded against that IRI.

`gufo-markup` `main` at `ae845411f87cdc6988e77c43f369ccbaedc8d140` stays in OWL. This ontology imports markup and does not import a markup theory. `gufo-xml1.0` `main` at `7cf79420a84b4269eefcb16cccf55d3fd5778bee` has its own machines. `gufo-xmlns` `main` at `99cafa6f9882303ca8b7ffde4c960d61aa04e51f` has none. This spine imports neither ontology, so those results stay where they are. A carrier would be a class declared on the spine or in gUFO or markup. A CSS box, a CSS value, a DOM node, an HTML focusable, an SVG extension claim, a Unicode character, and an OpenType glyph are classes of documents named in clause H, and this spine does not import those documents. `https://hiltonroscoe.com/ns/gufo/svg2#` is a different document from the cited SVG 1.0. MathML 3.0 2nd Edition, MathML 2.0, MathML 1.01, and the MathML 4.0 Editor's Draft are not the pin.

No sentence is a transition on a class in that closure. A layout step produces a box or a glyph. Replacing that product with a Boolean phase would drop the value the edition calculates. There is no `eventb/` directory, no Camille text, and no coverage registry. The OWL modules are the whole formalization, so this repository generates no proof obligations.

| Clause | Reading |
|---|---|
| Abstract, Status, Contents | Front matter. No construct. |
| 1 | Non-normative. The introduction records shortcomings of MathML 3 and leaves the MathML 4 feature split open. That edition is not the pin, and the passage names no after-state. |
| 2.1 | The Core element names, the unknown-element complement, and the grouping, scripted, and radical groupings are names present together. The attribute list is the same kind of inventory. The spine declares none of those names. |
| 2.1.1 | Other MathML content sits inside one `math` element. The `display` attribute selects the CSS `display` and `math-style` values in the user-agent stylesheet; an absent or invalid value is the inline case of that same stylesheet. The laid-out product is a math content box. CSS Display is not imported. `alttext` has no observable behavior in this edition, so it has no after-state. |
| 2.1.2 | `unsigned-integer` and `boolean` are restrictions of CSS and string values. CSS Values and Units is not imported. The types are present with the attributes that use them. |
| 2.1.3 | The global attribute names may appear on every MathML element. They are an inventory. `displaystyle` and `scriptlevel` are specified in 2.1.6. Event-handler attributes are the HTML event-handler attributes. HTML is not imported. |
| 2.1.4 | `id`, `class`, `style`, `data-*`, `autofocus`, `nonce`, and `tabindex` have the HTML syntax and meaning. `dir` is a presentational hint for the CSS `direction` property. HTML and CSS are not imported. |
| 2.1.5 | `mathcolor`, `mathbackground`, and `mathsize` are presentational hints for CSS `color`, `background-color`, and `font-size`. The mapped value is a CSS property. CSS is not imported. |
| 2.1.6 | `displaystyle` hints `math-style` (`true` to `normal`, `false` to `compact`). `scriptlevel` hints `math-depth`. The user-agent stylesheet carries the rest of the adjustment. The values are CSS properties. CSS is not imported. |
| 2.1.7 | `intent` and `arg` are reserved names. This edition defines no observable behavior for them, and it leaves a later definition open. MathML 4 is not the pin. The passage has no after-state. |
| 2.2.1 | Mixing with HTML and SVG is defined in those specifications. Claiming support for the MathML namespace while evaluating SVG `requiredExtensions` is an SVG evaluation. HTML and SVG 1.0 are not imported. |
| 2.2.2 | Required CSS support, the `display: contents` rule, the user-agent stylesheet, and the properties that have no effect on math boxes are rules about CSS computed style. Line breaking and the alignment properties are ignored. A future treatment of those properties is left open. CSS is not imported. |
| 2.2.3 | Dynamic attribute changes keep the visual rendering aligned with the DOM tree. The product of that update is the rendering, and the tree is a DOM tree. DOM and CSS are not imported. `MathMLElement` is an interface for script, defined with HTML mixins. Moving that interface into HTML is an open issue and has no after-state. |
| 2.2.4 | Text layout reads the `USE_TYPO_METRICS` flag of the Open Font Format OS/2 table. That format is not imported, and the metrics are font metrics. |
| 2.2.5 | Focus uses the HTML focus model and the Selectors focus pseudo-classes. Embedded content joins the sequential focus order of the owner HTML document. HTML and Selectors Level 3 are not imported. The focusables are present together in that document. |
| 3.1.1 | A MathML box carries inline metrics, baselines, an optional italic correction, and an optional top accent attachment, taken from CSS and from CSS Writing Modes. Child offsets relate boxes that are present once those metrics exist. CSS 2.1 and CSS Writing Modes are not imported. The ink-ascent definition is an open issue and has no single after-state. |
| 3.1.2 | Each element has a math content box. The algorithm calculates min-content and max-content sizes, lays out in-flow children, then sizes and offsets, then absolutely positioned boxes, then block size, then the padding, border, and margin boxes. Each product is a CSS box. CSS Display, CSS 2.1, and CSS Positioned Layout are not imported. Stretch-size constraints are parameters of that same box. What inline and block percentages resolve against is an open issue and has no single after-state. |
| 3.1.3 | An anonymous `mrow` box has no DOM element and is laid out by the `mrow` algorithm. The wrapper and the child boxes are present together for that layout. The product is a box. DOM and CSS are not imported. |
| 3.1.4 | An element whose computed `display` is `block math` or `inline math` generates a stacking context. In-flow children paint in the CSS block order, and extra graphical items paint after text and background. CSS 2.1 is not imported. The painted items are present together. |
| 3.2 | A token is the smallest unit of notation that carries meaning. The categories are a classification of elements present together. Token content may include HTML phrasing elements. HTML is not imported. The spine declares no token class. |
| 3.2.1 | `mtext` denotes commentary text and accepts the global attributes. Its layout is 3.2.1.1. |
| 3.2.1.1 | When computed `display` is `block math` or `inline math`, the math content box takes the inline size and the ink baselines of its text. Otherwise CSS lays the element out. The product is a box. CSS is not imported. |
| 3.2.2 | `mi` is an identifier token. A single character uses the `math-auto` transform in 4.2. The product of layout is a box, and the transformed character is a Unicode character. CSS and Unicode are not imported. |
| 3.2.3 | `mn` is a numeric token. Its layout product is a box. CSS is not imported. |
| 3.2.4 | `mo` carries the operator attributes. `fence` and `separator` have no observable behavior in this edition, so those two attributes have no after-state. Dictionary defaults for them are the static tables in appendix B. The remaining attributes feed the operator box in 3.2.4.3. CSS is not imported. |
| 3.2.4.1 | An embellished operator is a core operator wrapped by elements that are present with it. That is a shape of co-existing elements. The spine declares no operator class. |
| 3.2.4.2 | The operator dictionary is a static table of spacing, stretch, and size properties. The rows are present together. A lookup during layout supplies values to the operator box. The table is not a phase, and the box is a CSS box. |
| 3.2.4.3 | Operator layout produces the operator box, including a stretch to a target size when a stretch constraint is in force. The product is that box, and the stretched glyph is an OpenType construction from clause 5. CSS and the Open Font Format are not imported. |
| 3.2.5 | `mspace` produces a space box from its attributes. The product is a box. CSS is not imported. |
| 3.2.5.1 | Space-like elements are a classification of elements present together. The definition does not replace a value. |
| 3.2.6 | `ms` is a string literal. Quote marks come from CSS pseudo-elements in the user-agent stylesheet. The product is a box. CSS is not imported. |
| 3.3.1 | `mrow` groups in-flow children that are present together. Its layout is 3.3.1.2. |
| 3.3.1.1 | The block-axis stretch algorithm lays out the non-stretchy children, then lays out or relayouts the stretchy embellished operators to the resulting ink ascent and descent. An existing stretch constraint lays out the one embellished child and ends the algorithm. The product is the laid-out margin boxes. CSS is not imported. Ending the algorithm does not disable a later event of a class in the closure. |
| 3.3.1.2 | When computed `display` is not `block math` or `inline math`, CSS lays the row out. Otherwise the algorithm sets spacing and offsets and produces the row's math content box. CSS is not imported. |
| 3.3.2 | `mfrac` lays out a numerator and a denominator with a fraction bar whose thickness is `linethickness`. The children are present together. The product is a box. |
| 3.3.2.1 | A nonzero line thickness places the bar and the two child boxes around the math axis. The product is that box. CSS is not imported. |
| 3.3.2.2 | A zero line thickness places the same two child boxes with no bar. The product is that box. CSS is not imported. |
| 3.3.3 | `msqrt` and `mroot` place a radical symbol around the radicand. The symbol and the base are present together. The product is a box, and the symbol is a glyph. |
| 3.3.3.1 | The radical symbol is a stretched glyph from the operator and MATH-table rules. The Open Font Format is not imported. |
| 3.3.3.2 | Square-root layout places the symbol and the radicand box. CSS and the Open Font Format are not imported. |
| 3.3.3.3 | A root with an index places the index box beside the symbol and the radicand. The kerning around the index positions boxes that the algorithm has already measured. The product is a box. CSS is not imported. |
| 3.3.4 | `mstyle` uses the `mrow` layout. The element and its children are present together. The product is a box. CSS is not imported. |
| 3.3.5 | `merror` uses the `mrow` layout and a user-agent border and background. The element and its contents are present together. The highlight is a CSS rule. It does not disable a later event, and it is not `markup:Violation`. CSS is not imported. |
| 3.3.6 | `mpadded` renders its in-flow content at a size and position given by `width`, `height`, `depth`, `lspace`, and `voffset`. Each attribute value is a CSS length-percentage. |
| 3.3.6.1 | The inner box and the requested parameters are inputs of 3.3.6.2. CSS Values and Units is not imported. |
| 3.3.6.2 | The layout writes the requested size and offsets onto the content box. The product is that box. CSS is not imported. |
| 3.3.7 | `mphantom` uses the layout of its content and paints nothing. The content box still occupies its size. Visibility is a paint property of that box. CSS is not imported. |
| 3.4.1 | `msub`, `msup`, and `msubsup` take a base and one or two scripts. The children are present together. The layouts are 3.4.1.2 through 3.4.1.4. |
| 3.4.1.1 | The child roles are base, subscript, and superscript. That is a shape of co-existing children. |
| 3.4.1.2 | Subscript layout places the base box and the subscript box. CSS is not imported. |
| 3.4.1.3 | Superscript layout places the base box and the superscript box. CSS is not imported. |
| 3.4.1.4 | The combined script layout places the base, the subscript, and the superscript. CSS is not imported. |
| 3.4.2 | `munder`, `mover`, and `munderover` take a base and one or two limits. The children are present together. The layouts are 3.4.2.3 through 3.4.2.5. |
| 3.4.2.1 | The child roles are base, underscript, and overscript. That is a shape of co-existing children. |
| 3.4.2.2 | The inline-axis stretch algorithm relayouts stretchy embellished operators to a target inline size. The product is the laid-out boxes. CSS is not imported. |
| 3.4.2.3 | Underscript layout places the base box and the underscript box. CSS is not imported. |
| 3.4.2.4 | Overscript layout places the base box and the overscript box. CSS is not imported. |
| 3.4.2.5 | The combined limit layout places the base, the underscript, and the overscript. CSS is not imported. |
| 3.4.3 | `mmultiscripts` places a base with prescripts and postscripts. The script pairs are an order of children present together. |
| 3.4.3.1 | The layout places those boxes, including the prescript separator. The product is a box. CSS is not imported. |
| 3.4.4 | Script layout adjusts `displaystyle`, `scriptlevel`, and `math-shift` on the script children. The adjusted values are CSS properties. CSS is not imported. |
| 3.5 | Tabular markup is `mtable`, `mtr`, and `mtd`. The rows and entries are present together. |
| 3.5.1 | `mtable` uses the CSS table display values. CSS Display is not imported. |
| 3.5.2 | `mtr` uses the CSS table-row display value. CSS Display is not imported. |
| 3.5.3 | `mtd` uses the CSS table-cell display value and generates an anonymous `mrow` for its children. CSS and the DOM are not imported. |
| 3.6 | `actiontype` and `selection` have no observable behavior in this edition, so they have no after-state. The default layout is the `mrow` layout of the first child, and the user-agent stylesheet hides the other children. The toggle behavior belongs to MathML 3, which is not the pin. CSS is not imported. |
| 3.7 | `semantics` lays out as `mrow` and the stylesheet renders only the first child. The annotations are present with the annotated expression. `annotation` and `annotation-xml` lay out as `mtext`. `encoding` has no observable behavior, so it has no after-state. Author CSS that reveals another annotation is outside this edition's determined result. CSS is not imported. |
| 4.1 | `display: block math` and `display: inline math` are new CSS display values. On a non-MathML element they compute to `block flow` and `inline flow`. On `mtable`, `mtr`, and `mtd` they compute to the CSS table values. An unknown MathML element uses the `mrow` layout. The computed value is a CSS value. CSS Display is not imported. |
| 4.2 | `text-transform: math-auto` converts a single character that appears in the original column of C.1 to the italic column. The product is a character. Unicode is not imported, and the informative XML entity-names note is not an import of `https://hiltonroscoe.com/ns/gufo/xml-entity-names#`. |
| 4.3 | `math-style` is `normal` or `compact`. The two values are a CSS enumeration. CSS is not imported. |
| 4.4 | `math-shift` is `normal` or `compact`, initially `normal`, and inherited. The value is a CSS property. CSS is not imported. |
| 4.5 | `math-depth` is `auto-add`, `add` of an integer, or an integer, and it determines `font-size` when that property's specified value is `math`. The computed size is a CSS value. CSS is not imported. |
| 5 | The OpenType MATH table supplies layout constants and glyph data to the layout algorithms. The Open Font Format is cited and is not imported. This repository has no local text of that standard. |
| 5.1 | `MathConstants` is a static table of font metrics. The constants are present together. The Open Font Format is not imported. |
| 5.2 | `MathGlyphInfo` is a static table of per-glyph italic correction and accent attachment. The Open Font Format is not imported. |
| 5.3 | `MathVariants` describes size variants and assemblies for stretchy glyphs. The records are font data. The Open Font Format is not imported. |
| 5.3.1 | A glyph part is an extender exactly when its flags set the extender bit. An assembly is horizontal exactly when it comes from the horizontal construction offsets. Those are equivalences on records present together. The Open Font Format is not imported. |
| 5.3.2 | The preferred inline size of a vertically stretched glyph is the maximum advance width of its constructions. Shaping to a target size uses a variant or an assembly and exits with success, or exits with failure when the font has no construction. The product is a glyph from the MATH table, or that failure. The Open Font Format is not imported. The failure is an algorithm exit. It is not `markup:Violation`, and it does not disable a later event of a class in the closure. |
| A | The user-agent stylesheet is a static set of CSS rules, present together, including `font-size: math`, the math `display` values, and `writing-mode: horizontal-tb`. CSS is not imported. The sheet is not a phase. |
| B.1, B.2 | The operator dictionary and its human-readable copy are the same static table. The rows are present together. A layout lookup reads a row. The table is not a phase. |
| B.3 | Combining and non-combining equivalences are a static character table. The characters are present together. Unicode is not imported. |
| B.4 | Non-normative. A user agent may stretch from Unicode assemblies when the font has no MATH variants table. The edition permits that fallback and does not require it, so the passage has no single after-state. Unicode and the Open Font Format are not imported. |
| C, C.1 | Non-normative. Mathematical alphanumeric symbols are Unicode characters. Chancery versus Roundhand may use a variation selector or an OpenType alternate; the edition states both and chooses neither, so that choice has no single after-state. The italic mapping is the table clause 4.2 consults. Unicode and the Open Font Format are not imported. |
| D | Non-normative acknowledgments. No construct. |
| E | Non-normative. A user agent may refuse MathML event-handler scripts, may cap glyph-assembly size, and should sanitize MATH tables. Each of those is optional, so the section has no single after-state. HTML and SVG links stay in those specifications, which are not imported. |
| F | Non-normative. A user agent may taint a canvas that embeds MathML through SVG. The edition permits the measure and does not require it, so the passage has no single after-state. HTML is not imported. |
| G | RFC 2119 words keep the meaning in RFC 2119, and this edition does not write them in uppercase. `markup:RequirementLevel` and `markup:Bcp14CaseRule` stay in markup, which has no Event-B model. The sample advisement illustrates advisement styling. Examples and notes are non-normative. The clause names no before-state and no after-state. |
| H.1 | Each normative reference names a document. Naming it does not import its classes. CSS Cascade, CSS Display, CSS Positioned Layout, CSS Text, CSS Values and Units, CSS Writing Modes, CSS 2.1, the DOM Standard, the HTML Standard, the Open Font Format, RFC 2119, Selectors Level 3, and SVG 1.0 stay unimported. |
| H.2 | The informative bibliography names MathML 3, MathML 4, TeX, the OpenType math notes, CSS Fonts, and Houdini. Those documents are not the pin and are not imported. |

## Layout

```
references/                    pinned edition (PDF files are gitignored)
ontology/foundational.ttl      Phase 1 spine. Imports gUFO and markup. No domain class yet
ontology/foundational-abox.ttl Phase 1 examples. Empty until the first class
ontology/clauses.ttl           leaf manifest, empty until the clause map
ontology/coverage.ttl          one Coverage- entry per leaf, none yet
ontology/extracted-manifest.txt  re-extraction of references/, absent until an edition is pinned
ontology/provisions.tsv        requirement rows from that extraction
cq/                            competency-question catalogs the gate executes
docs/clause-map.md             clause to phase map, written before any class
tests are under src/test/java
skills/ontology-inconsistency-triage/
ci/gate.ps1
```

Write the clause map before adding a class. Generation declares no domain class. Do not fill the empty spine with a `gufo:Kind` of `gufo:Object`. For each construct that also exists in another ontology, record import, subclass, alignment, citation, or a shared third ontology in the module comment before the axiom. Modules of this specification import one another. Do not add classes to another specification's namespace.

Each later phase is one module, one A-box, one catalog, and one gate test. A normative production is encoded, or recorded with a rationale that names an expressivity limit.
