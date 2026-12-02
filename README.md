# gUFO-XPath 2.0 mapping

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/xpath20#`. Turtle prefix `xpath20`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.


## Edition

The pinned edition is XML Path Language (XPath) 2.0 (Second Edition), W3C Recommendation 14 December 2010, in `references/REC-xpath20-20101214.html`. This repository maps that edition onto XPath 3.1 and XDM 3.1. It does not restate those classes. `ontology/dl-signature.ttl` declares `xdm:FunctionItem` and states no axiom of that class. The clause map is `docs/clause-map.md`. The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`.


```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `xpath20:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.


```
references/REC-xpath20-20101214.html   Second Edition, 14 December 2010
ontology/foundational.ttl      spine. Imports gUFO, markup, and the signature module. No domain class
ontology/dl-signature.ttl      declares xdm:FunctionItem. States no axiom of that class
ontology/deltas.ttl            classes whose 2.0 axiom is false of the 3.1 or XDM class
ontology/alignment.ttl         markup:alignsWith, naming that axiom
ontology/references.ttl        citation records. Imports the citation vocabulary
ontology/clauses.ttl           leaf manifest
ontology/coverage.ttl          one Coverage- entry per leaf
ontology/extracted-manifest.txt  re-extraction of the pinned HTML
ontology/provisions.tsv        requirement rows from that extraction
cq/foundational-cq.ttl         competency questions the gate executes
docs/clause-map.md             clause decisions, written before the axioms
eventb/expression-processing/  analysis then evaluation, Camille text
eventb/expression-processing-coverage.ttl
tests are under src/test/java
```

## Event-B

The closure document for the processing events is `ontology/deltas.ttl`, `https://hiltonroscoe.com/ns/gufo/xpath20#deltas`. That document imports gUFO and `https://hiltonroscoe.com/ns/gufo/markup#`. XPath 3.1, XDM, the datatype ontology, the formal semantics, the function library, the infoset, and serialization stay citations in `ontology/references.ttl`. A sentence whose value belongs to one of those ontologies is recorded, because this closure does not import it.

`gufo-markup` has no Event-B model. Its README on main records that the middle ontology stays in OWL. This development uses `markup:FormalLanguage` as the OWL parent of the two language classes. It does not refine a markup event.

`eventb/expression-processing/` is the analysis-then-evaluation development. `xpath20:StaticAnalysis` is enabled from the idle phase and ends analyzed or failed. `xpath20:Evaluation` is enabled only from the analyzed phase and ends done. The concrete machine glues `phase = failed` to a flag. The flag is machine state. `xpath20:hasResult` stays the functional link to `xpath20:Sequence`. The registry is `eventb/expression-processing-coverage.ttl`. It imports `https://hiltonroscoe.com/ns/gufo/eventb-coverage#` and does not import the deltas module. The reasoned modules do not import that vocabulary.

The Rodin job discharges the proof obligations of that development. It is a separate check from the ontology gate.

Write the clause map before adding a class. Generation declares no domain class. Do not fill the empty spine with a `gufo:Kind` of `gufo:Object`. For each construct that also exists in another ontology, record import, subclass, alignment, citation, or a shared third ontology in the module comment before the axiom. Modules of this specification import one another. Do not add classes to another specification's namespace.

Each later phase is one module, one A-box, one catalog, and one gate test. A normative production is encoded, or recorded with a rationale that names an expressivity limit.
