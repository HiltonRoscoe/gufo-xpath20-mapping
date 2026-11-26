# XPath 2.0 Second Edition, alignment to XPath 3.1

Pin: XML Path Language (XPath) 2.0 (Second Edition), W3C Recommendation 14 December 2010, in `references/REC-xpath20-20101214.html`.
Namespace: `https://hiltonroscoe.com/ns/gufo/xpath20#`. Prefix: `xpath20`.

This is a mapping. It is not a second XPath language. `tracks` is empty and this item owns no citation-graph IRIs. The XPath 2.0 editions roll up under gufo-xpath31. Classes of XPath 3.1 are not redeclared. XDM classes are not restated. `ontology/dl-signature.ttl` declares `xdm:FunctionItem` and states no axiom of that class.

The spine imports gUFO and `https://hiltonroscoe.com/ns/gufo/markup#`. It also imports `https://hiltonroscoe.com/ns/gufo/xpath20#dl-signature`. It does not import the coverage vocabulary or the citation vocabulary.

## Modeled editions read from the pins

| Ontology | Pin | Edition string |
|---|---|---|
| `https://hiltonroscoe.com/ns/gufo/xpath31#` | `79d121dc5f70b133af6bcdb95d25af9c63d07fcf` | XML Path Language (XPath) 3.1, W3C Recommendation 21 March 2017 |
| `https://hiltonroscoe.com/ns/gufo/xdm#` | `0347265648c9e1944aefffd180132b10e2f08540` | XQuery and XPath Data Model 3.1, W3C Recommendation 21 March 2017 |

The XPath 3.1 citation record on that same XDM IRI also writes `XQuery and XPath Data Model 3.1, 21 March 2017`. Neither XDM string is the Second Edition of 14 December 2010.

## Reference rows

Written before any axiom. The cited edition is the bibliographic entry. The strings match only for the same document, edition, and date.

| Document | Cited edition | Modeled edition | Row |
|---|---|---|---|
| This recommendation | XML Path Language (XPath) 2.0 (Second Edition), 14 December 2010 | XML Path Language (XPath) 3.1, W3C Recommendation 21 March 2017 | Editions differ. Not an import. Not a subclass. Same construct uses the existing IRI. A false owner axiom is a new class and `markup:alignsWith`. |
| XDM | XQuery 1.0 and XPath 2.0 Data Model (XDM) (Second Edition), 14 December 2010 | XQuery and XPath Data Model 3.1, W3C Recommendation 21 March 2017 | Editions differ. Not an import. Node kinds use `xdm:` IRIs. The item axiom is false of `xdm:Item`. |
| XML Schema | XML Schema, Parts 0, 1, and 2 (Second Edition), 28 October 2004 | W3C XML Schema Definition Language (XSD) 1.1 Part 2: Datatypes, 5 April 2012 | Editions differ. Not an import. `xsddt:AtomicValue` is used where no false axiom is named. Types are not redeclared. |
| Functions and Operators | XQuery 1.0 and XPath 2.0 Functions and Operators (Second Edition), 14 December 2010 | no repository; owner `https://hiltonroscoe.com/ns/gufo/xpath-functions#` | Not imported. Constructor functions and operator tables are recorded. The rationale names that owner. |
| Formal Semantics | XQuery 1.0 and XPath 2.0 Formal Semantics (Second Edition), 14 December 2010 | none | Citation. Inference rules are not OWL axioms. |
| Infoset | XML Information Set, 24 October 2001 | XML Information Set (Second Edition), 4 February 2004 | Editions differ. Not imported. Construction stays `xdm:InfosetConstruction` and is not redeclared. |
| XML 1.0 or XML 1.1 | the pair is left open by section 1 | XML 1.0 Fifth Edition, 26 November 2008 | The entry is an alternative, so it is not one modeled edition. Not imported. No document class is declared. |
| XPath 1.0 | XML Path Language (XPath) Version 1.0, 16 November 1999 | XPath 1.0, 16 November 1999 | The incorporated language is 2.0. Not imported. Compatibility mode is `xpath20:CompatibilityMode`, aligned with `xpath31:CompatibilityMode`, because the 3.1 mode inheres in `xpath31:XPathProcessor`. |

## Same construct

No owner axiom is false of the class. The mapping uses the existing IRI. It does not declare a second class and it does not subclass.

| Clause | IRI |
|---|---|
| 2.1.1 | `xpath31:StaticContext`, `xpath31:StaticBaseUri` |
| 2.1.2 | `xpath31:DynamicContext`, `xpath31:Focus` |
| 2 | `xdm:Node` and the seven node kinds, `xdm:ExpandedQName`, `xdm:untyped`, `xdm:untypedAtomic`, `xsddt:AtomicValue` |
| 2.3.1 | `xpath31:StaticError`, `xpath31:DynamicError`, `xpath31:TypeError` |
| 2.4.1 | `xdm:precedes` |
| 2.4.2 | `xpath31:Atomization` |
| 2.4.6 | `xpath31:RelativeUriResolution` |
| 3.1.1 | `xpath31:Literal` |
| 3.1.2 | `xpath31:VariableReference` |
| 3.1.4 | `xpath31:ContextItemExpression` |
| 3.1.5 | `xpath31:FunctionCall` |
| 3.2 | `xpath31:PathExpression` |
| 3.2.1 | `xpath31:Step` |
| 3.2.1.1 | `xpath31:Axis` |
| 3.2.1.2 | `xpath31:NodeTest`, `xpath31:NameTest`, `xpath31:KindTest` |
| 3.2.2 | `xpath31:Predicate` |
| 3.3.1 | `xpath31:SequenceExpression` |
| 3.3.2 | `xpath31:FilterExpression` |
| 3.3.3 | `xpath31:NodeCombination` |
| 3.4 | `xpath31:ArithmeticExpression` |
| 3.5 | `xpath31:ComparisonExpression`, `xpath31:ValueComparison`, `xpath31:GeneralComparison`, `xpath31:NodeComparison` |
| 3.6 | `xpath31:LogicalExpression` |
| 3.7 | `xpath31:ForExpression`, `xpath31:VariableBinding` |
| 3.8 | `xpath31:ConditionalExpression` |
| 3.9 | `xpath31:QuantifiedExpression` |
| 3.10.1 | `xpath31:InstanceOfExpression` |
| 3.10.2 | `xpath31:CastExpression` |
| 3.10.3 | `xpath31:CastableExpression` |
| 3.10.5 | `xpath31:TreatExpression` |

A path still selects nodes. The thirteen axes, including the namespace axis, are the same enumeration. A literal, a static function call, and a comparison do not gain a function item, a map, or an array in this edition. Those owner axioms stay true, so the classes stay the 3.1 IRIs.

The focus stays `xpath31:Focus`. A Second Edition context item is a node or an atomic value, and both are subclasses of `xdm:Item`, so `xpath31:contextItem` ranging over `xdm:Item` still holds. Atomization stays `xpath31:Atomization`. The sentence that a function item has no typed value does not say a Second Edition atomization atomizes a function item. A variable binding stays `xpath31:VariableBinding`. A sequence of nodes and atomic values is still an `xdm:Sequence`, so `xpath31:boundSequence` ranging over `xdm:Sequence` still holds. `xpath31:hasResult` ranging over `xdm:Sequence` still holds for an evaluation result.

## False owner axioms

Not an import and not a subclass. Each new class states `markup:alignsWith` in `ontology/alignment.ttl`. The citation comment names the same axiom.

| Clause | New class | Owner class | Axiom that is false of the owner class |
|---|---|---|---|
| 1 | `xpath20:XPath20Language` | `xpath31:XPath31Language` | The class is the language of the recommendation of 21 March 2017, and a different edition is a different language. |
| 1 | `xpath20:HostLanguage` | `xpath31:HostLanguage` | The host embeds XPath 3.1. This edition's host embeds XPath 2.0. |
| 2 | `xpath20:Item` | `xdm:Item` | An item is an atomic value or a node. `xdm:Item` is a node, a function item, or an atomic value. |
| 2 | `xpath20:Sequence` | `xdm:Sequence` | The XDM comment says a sequence may hold a function item. A Second Edition sequence's members are nodes and atomic values. |
| 2 and 3 | `xpath20:Expression` | `xpath31:Expression` | The value is a sequence of clause 2 items. The 3.1 class allows function items, maps, and arrays in the value. |
| 2.1.1 | `xpath20:CompatibilityMode` | `xpath31:CompatibilityMode` | The mode inheres in exactly one `xpath31:XPathProcessor`, and that processor evaluates XPath 3.1 expressions. |
| 2.2.3.1 | `xpath20:StaticAnalysis` | `xpath31:StaticAnalysis` | Analysis is of one expression of this edition. `xpath31:analyzes` ranges over `xpath31:Expression`. |
| 2.2.3.2 | `xpath20:Evaluation` | `xpath31:Evaluation` | `xpath31:evaluates` ranges over `xpath31:Expression`. A 2.0 evaluation evaluates a 2.0 expression, not an XPath 3.1 expression. |
| 2.5.3 | `xpath20:SequenceType` | `xpath31:SequenceType` | An item type is a kind test, `item()`, or an atomic type. The 3.1 class includes function tests, map tests, and array tests. |
| F | `xpath20:XPathProcessor` | `xpath31:XPathProcessor` | The processor evaluates XPath 3.1 expressions. |
| F.1 | `xpath20:StaticTypingFeature` | `xpath31:StaticTypingFeature` | The feature inheres in exactly one `xpath31:XPathProcessor`, and that processor evaluates XPath 3.1 expressions. |

`xpath20:SequenceType` is a `gufo:Type`. It `gufo:categorizes` `xpath20:Sequence`. `xpath20:ItemTest` is an instance of that type and a subclass of `xpath20:Sequence`. There is no local classifies property.

## Recorded

| Clause | Rationale |
|---|---|
| 2.2.1 | Construction is `xdm:InfosetConstruction`. The cited infoset is 24 October 2001, not the modeled Second Edition of 4 February 2004. The module does not import either ontology and does not declare a construction class. |
| 2.2.3 | Normalization and static type inference are the inference rules of the Formal Semantics recommendation of 14 December 2010. Those rules are not OWL class axioms. |
| 2.4.3 | The effective boolean value rules are a decision table. They are not a class hierarchy. |
| 2.5.1 | Schema types stay with `https://hiltonroscoe.com/ns/gufo/xsddt#`. The cited schema is the Second Edition of 28 October 2004. The modeled datatype edition is 5 April 2012. `xdm:untyped` and `xdm:untypedAtomic` stay in XDM. They are not redeclared. |
| 2.5.4 | Sequence type matching is a judgement. Encoding it as subclass would collapse item tests and kind tests that the grammar keeps distinct. |
| 3.10.4 | Constructor functions belong to `https://hiltonroscoe.com/ns/gufo/xpath-functions#`. That owner is not imported and the functions are not declared here. |
| 3.11.1 | `xpath31:MapConstructor` is only a 3.1 construct with no 2.0 delta. |

Let expressions, inline functions, named function references, dynamic calls, the string-concatenation operator, the simple map operator, lookup, and the arrow operator are the same kind of absence. They are not sections of the pinned edition. The recorded leaf for that absence is 3.11.1.
