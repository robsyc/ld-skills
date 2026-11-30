---
title: "SHACL 1.2 Core"
source: https://www.w3.org/TR/shacl12-core/
family: shacl
version: "1.2"
status: W3C Working Draft
spec_date: 2026-11-26
fetched: 2026-11-30
---

# SHACL 1.2 Core

> Core constraint components for RDF validation.

## Contents

- Abstract
- SHACL Specifications
- Document Outline
- 1 Introduction
  - 1.1 Terminology
  - 1.2 Document Conventions
  - 1.3 Conformance
  - 1.4 Relationship between SHACL and RDFS inferencing
- 2 Getting Started with SHACL Core
  - 2.1 Use Case
  - 2.2 Our Sample Data (Data Graph)
  - 2.3 Writing the Shapes and Classes (Shapes Graph)
  - 2.4 Running the Validation (Validation Report)
  - 2.5 Syntactic Variations of Shapes and Classes
  - 2.6 Introducing some SHACL Terminology
- 3 Shapes and Constraints
  - 3.1 Shapes
    - 3.1.1 Constraints, Parameters and Constraint Components
    - 3.1.2 Focus Nodes
    - 3.1.3 Targets
    - 3.1.4 Declaring the Severity of a Shape or Constraint
    - 3.1.5 Declaring Messages for a Shape or Constraint
    - 3.1.6 Deactivating Shapes and Constraints
    - 3.1.7 Conditional Shapes (sh:condition)
  - 3.2 Node Shapes
  - 3.3 Property Shapes
- 4 SHACL Property Paths
  - 4.1 Predicate Paths
  - 4.2 Sequence Paths
  - 4.3 Alternative Paths
  - 4.4 Inverse Paths
  - 4.5 Zero-Or-More Paths
  - 4.6 One-Or-More Paths
  - 4.7 Zero-Or-One Paths
- 5 Node Expressions
  - 5.1 IRI Expressions
  - 5.2 Literal Expressions
- 6 Validation and Graphs
  - 6.1 Shapes Graph
  - 6.2 Data Graph
  - 6.3 Results Graph
  - 6.4 Graph for rdfs:subClassOf Triples
  - 6.5 Linking data graphs to shapes graphs (sh:shapesGraph)
  - 6.6 Linking shapes graphs to data graphs (sh:dataGraph)
  - 6.7 Validation
    - 6.7.1 Failures
    - 6.7.2 Handling of Ill-formed Shapes Graphs
    - 6.7.3 Handling of Recursive Shapes
  - 6.8 Conformance Checking
    - 6.8.1 Conforms To Shapes Graph (sh:conformsToShapesGraph)
  - 6.9 Validation Report
    - 6.9.1 Validation Report (sh:ValidationReport)
    - 6.9.2 Validation Result (sh:ValidationResult)
    - 6.9.3 Validation Details (sh:ShapeAssignment)
    - 6.9.4 Value Nodes
  - 6.10 Core Constraint Components
    - 6.10.1 Value Type Constraint Components
    - 6.10.2 Cardinality Constraint Components
    - 6.10.3 Value Range Constraint Components
    - 6.10.4 String-based Constraint Components
    - 6.10.5 List Constraint Components
    - 6.10.6 Property Pair Constraint Components
    - 6.10.7 Logical Constraint Components
    - 6.10.8 Shape-based Constraint Components
    - 6.10.9 Other Constraint Components
  - 6.11 Non-Validating Shape Characteristics
    - 6.11.1 sh:name and sh:description
    - 6.11.2 sh:intent
    - 6.11.3 sh:agentInstruction
    - 6.11.4 sh:codeIdentifier
    - 6.11.5 sh:codeType
    - 6.11.6 sh:unit
    - 6.11.7 sh:order
    - 6.11.8 sh:group
- 6.12 Appendix
  - 6.12 Summary of SHACL Syntax Rules
  - 6.13 SHACL Shapes to Validate Shapes Graphs
  - 6.14 Summary of SHACL Core Validators
  - 6.15 Security and Privacy Considerations
  - 6.16 Index
    - 6.16.1 Terms defined by this specification
    - 6.16.2 Terms defined by reference
  - 6.18 Changes between the original SHACL Core and SHACL 1.2 Core
- A References
  - A.1 Normative references
  - A.2 Informative references

---

### Abstract

This document defines the Core of SHACL.

SHACL, the Shapes Constraint Language, is a language for describing the structure of RDF graphs.
SHACL can be used to define classes and the properties that instances of these classes can have.
More general than classes and instances, SHACL introduces the notion of shapes
that can formally specify constraints on the structure of RDF nodes and edges.
SHACL shapes are themselves represented in RDF graphs called shapes graphs.
The RDF graphs that are described by a shapes graph are called data graphs.

SHACL may be used for a variety of purposes such as
validating, inferencing, modeling domains, generating ontologies to inform other agents,
building user interfaces, generating code, and integrating data.

### SHACL Specifications

This specification is part of the SHACL 1.2 family of specifications. See the [SHACL 1.2 Overview](https://w3c.github.io/data-shapes/shacl12-overview/) for a more detailed introduction to them.

The specifications are as follows:

**Working Drafts:**

[SHACL 1.2 Core](https://www.w3.org/TR/shacl12-core/)

defines the Core of SHACL

[SHACL 1.2 Node Expressions](https://www.w3.org/TR/shacl12-node-expr/)

defines expressions used to derive focus nodes and value nodes in SHACL

[SHACL 1.2 SPARQL-Related Features](https://www.w3.org/TR/shacl12-sparql/)

defines SPARQL-related extensions of SHACL

[SHACL 1.2 Inference Rules](https://www.w3.org/TR/shacl12-inference-rules/)

defines SHACL's framework of rule-based inference

[SHACL 1.2 Profiling](https://www.w3.org/TR/shacl12-profiling/)

defines the use of SHACL for profiling data, including SHACL data

[SHACL 1.2 User Interfaces](https://www.w3.org/TR/shacl12-ui/)

defines SHACL's use for User Interface generation

[SPARQL 1.2 RL](https://www.w3.org/TR/sparql12-rl/)

defines a Datalog-style rules language for RDF that can be used with SHACL 1.2 Inference Rules

**Editor's Drafts:**

[SHACL 1.2 Overview](https://w3c.github.io/data-shapes/shacl12-overview/)

overviews the set of SHACL specifications

[SHACL 1.2 Compact Syntax](https://w3c.github.io/data-shapes/shacl12-cs/)

defines an RDF syntax for expressing SHACL concepts
> **Note:**
>
> > **Note:**
> >
> > Note
>
> Implementers can partially check their level of conformance with the above specifications by testing themselves
> with the test cases each presents, linked to in their metadata.
> Note, however, that passing all the tests in a test suite does not imply complete conformance to the specifications,
> it only implies that the implementation conforms to the aspects tested by the test suite.

### Document Outline

The introduction includes a §1.1 Terminology section.

2. Getting Started with SHACL Core (§2) introduces SHACL Core informally, using an example.

3. Shapes and Constraints (§3) and 4. SHACL Property Paths (§4) cover SHACL shapes and constraints, as well as property paths.

5. Node Expressions (§5) introduces node expressions, while 6. Validation and Graphs (§6) defines validation in SHACL.

6.10 Core Constraint Components (§6.10) defines the built-in SHACL Core constraint components, and 6.11 Non-Validating Shape Characteristics (§6.11) discusses non-validating properties.

The syntax of SHACL is RDF.
The examples in this document use Turtle [rdf12-turtle] and JSON-LD [json-ld].
Other RDF serializations such as RDF/XML may be used in practice.
The reader should be familiar with basic RDF concepts [rdf12-concepts] such as triples.

### 1. Introduction

This document specifies the Core of SHACL (Shapes Constraint Language), a language for describing and validating RDF graphs.
This section introduces SHACL with an overview of the key terminology and an example to illustrate basic concepts.

#### 1.1 Terminology

Throughout this document, the following terminology is used.

Terminology that is linked to portions of RDF 1.2 Concepts and Abstract
Syntax is used in SHACL as defined there. Terminology that is linked to
portions of SPARQL 1.2 Query Language is used in SHACL as defined there. A
single linkage is sufficient to provide a definition for all occurrences of a
particular term in this document.

Definitions are complete within this document, i.e., if there is no rule to
make some situation true in this document then the situation is false.

Basic RDF Terminology

This document uses the terms *[RDF graph](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-graph)*, *[RDF triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple)*, *[IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri)*, *[literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal)*, *[datatype](https://www.w3.org/TR/rdf12-concepts/#dfn-datatype)*, *[base direction](https://www.w3.org/TR/rdf12-concepts/#dfn-base-direction)*, *[blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node)*, *[triple term](https://www.w3.org/TR/rdf12-concepts/#dfn-triple-term)*, *[reifier](https://www.w3.org/TR/rdf12-concepts/#dfn-reifier)*, *[node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node)* of an RDF graph, *[RDF term](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-term)*, *[subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject)*, *[predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate)*, and *[object](https://www.w3.org/TR/rdf12-concepts/#dfn-object)* of RDF triples
as defined in RDF 1.2 Concepts and Abstract Syntax [rdf12-concepts]. *Language tags* are defined as in [BCP47].

Property Value and Path

A *property* is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).
An [RDF term](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-term) `n` has a *value* `v` for property `p` in an [RDF graph](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-graph) if there is an [RDF triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) in the graph
with [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) `n`, [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate) `p`, and [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) `v`.
The phrase "Every value of P in graph G ..." means "Every object of a triple in G with predicate P ...".
(In this document, the verbs *specify* or *declare* are sometimes used to express the fact that an RDF term has values for a given predicate in a graph.)
*SPARQL property paths* are defined as in [SPARQL 1.2](https://www.w3.org/TR/sparql12-query/#pp-language).
An RDF term `n` has value `v` for SPARQL property path expression `p` in an RDF graph `G` if there is a [solution mapping](https://www.w3.org/TR/sparql12-query/#defn_sparqlSolutionMapping) in the result of the SPARQL query `SELECT ?s ?o WHERE { ?s p' ?o }` on `G` that binds `?s` to `n` and `?o` to `v`, where `p'` is SPARQL surface syntax for `p`.

SHACL Lists

A *SHACL list* in an RDF graph `G` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) or a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is either `rdf:nil` (provided that `rdf:nil` has no value for either `rdf:first` or `rdf:rest`), or has exactly one value for the property `rdf:first` in `G` and exactly one value for the property `rdf:rest` in `G` that is also a SHACL list in `G`,
and the list does not have itself as a value of the property path `rdf:rest+` in `G`.
The *members* of any SHACL list except `rdf:nil` in an RDF
graph `G` consist of its value for `rdf:first` in `G` followed by
the members in `G` of its value for `rdf:rest` in `G`.
The SHACL list `rdf:nil` has no members in any RDF graph.

SHACL Subclass, SHACL Superclass

A [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) `Sub` in an [RDF graph](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-graph) is a *SHACL subclass* of another [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) `Super` in the [graph](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-graph) if there is a sequence of [triples](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) in the [graph](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-graph) each with predicate `rdfs:subClassOf` such that the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of the first [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) is `Sub`,
the [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) of the last triple is `Super`, and the [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) of each [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) except the last is the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of the next.
If `Sub` is a SHACL subclass of `Super` in an [RDF graph](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-graph) then `Super` is a *SHACL superclass* of `Sub` in the [graph](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-graph).

SHACL Type

The *SHACL types* of an [RDF term](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-term) in an [RDF graph](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-graph) is the set of its values for `rdf:type` in the [graph](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-graph) as well as the SHACL superclasses of these values in the [graph](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-graph).
Note that some SHACL implementations can be parameterized so that the `rdfs:subClassOf` triples
that determine the SHACL subclasses may be queried from the shapes graph in addition to the data graph.
See 6.4 Graph for rdfs:subClassOf Triples (§6.4).

SHACL Class

[Nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) in an [RDF graph](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-graph) that are subclasses, superclasses, or types of [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) in the [graph](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-graph) are referred to as *SHACL class*.

SHACL Class Instance

A [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) `n` in an [RDF graph](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-graph) `G` is a *SHACL instance* of a SHACL class `C` in `G` if one of the SHACL types of `n` in `G` is `C`.

Deep Copy

For a [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) `n` in a [graph](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-graph) `sourceGraph`,
the *deep copy* of `n` in a [graph](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-graph) `targetGraph` is `n` in `targetGraph` plus, if `n` is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node),
any [triples](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) from `sourceGraph` that can be reached by transitively traversing
the [blank nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that appear in the [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) position of a triple that can be reached
starting with `n` as the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject). This is similar to
the [Concise Bounded Description](https://www.w3.org/submissions/CBD/), but without reification.

#### 1.2 Document Conventions

Within this document, the following namespace prefix definitions are used:

| Prefix  | Namespace                                     |
| ------- | --------------------------------------------- |
| `owl:`  | `http://www.w3.org/2002/07/owl#`              |
| `rdf:`  | `http://www.w3.org/1999/02/22-rdf-syntax-ns#` |
| `rdfs:` | `http://www.w3.org/2000/01/rdf-schema#`       |
| `sh:`   | `http://www.w3.org/ns/shacl#`                 |
| `xsd:`  | `http://www.w3.org/2001/XMLSchema#`           |
| `ex:`   | `http://example.com/ns#`                      |

Within this document, the following JSON-LD context is used:

```
{
  "@context": {
    "owl": "http://www.w3.org/2002/07/owl#",
    "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "sh": "http://www.w3.org/ns/shacl#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "ex": "http://example.com/ns#"
  }
}
```

Note that the URI of the graph defining the SHACL vocabulary itself is equivalent to
the namespace above, i.e., it includes the `#`.
References to the SHACL vocabulary, e.g., via `owl:imports` should include the `#`.

Throughout the document, color-coded boxes containing RDF graphs in Turtle, JSON-LD and SHACL-C will appear.
These fragments of Turtle documents use the prefix bindings given above.
The JSON-LD document fragments use the context given above.
Only the Turtle documents may highlight certain parts. *The SHACL-C specification is unstable - SHACL-C document fragments in this document are informative*

\# This box represents an input shapes graph

<s> ex:p <o> .

```
// This box represents an input shapes graph
```

```
{
	"@id": "s",
	"ex:p": {
		"@id": "o"
	}
}
```

\# This box represents an input data graph.
## When highlighting is used in the examples:

## Elements highlighted in blue are focus nodes ex:Bob a ex:Person .

## Elements highlighted in red are focus nodes that fail validation
ex:Alice a ex:Person .

```
// This box represents an input data graph
```

```
{
	"@graph": [
		{
			"@id": "ex:Alice",
			"@type": "ex:Person"
		},
		{
			"@id": "ex:Bob",
			"@type": "ex:Person"
		}
	]
}
```

\# This box represents an output results graph

```
// This box represents an output results graph
```

```
{}
```

Grey boxes such as this include syntax rules that apply to the shapes graph.

`true` denotes the RDF term `"true"^^xsd:boolean`. `false` denotes the RDF term `"false"^^xsd:boolean`.

#### 1.3 Conformance

As well as sections marked as non-normative, all authoring guidelines, diagrams, examples, and notes in this specification are non-normative. Everything else in this specification is normative.

The key words *MAY*, *MUST*, *MUST NOT*, *SHOULD*, and *SHOULD NOT* in this document
are to be interpreted as described in [BCP 14](https://www.rfc-editor.org/info/bcp14) [RFC2119] [RFC8174]
when, and only when, they appear in all
capitals, as shown here.

This document defines the **SHACL Core** language, also referred to as just **SHACL**.
This specification describes conformance criteria for:

- **SHACL Core processors** as processors that support validation with the SHACL Core Language

This document includes syntactic rules that shapes and other nodes need to fulfill in the shapes graph (and, for a few properties such as `sh:shapesGraph`, in the data graph).
These rules are typically of the form *A shape must have...* or *The values of X are literals* or *All objects of triples with predicate P must be IRIs*.
The complete list of these rules can be found in the appendix (§6.12).
Nodes that violate any of these rules are called *ill-formed*.
Nodes that violate none of these rules are called *well-formed*.

A shapes graph is well-formed if all of the following conditions hold:

1. It contains no ill-formed nodes (i.e., all nodes satisfy the syntax rules mentioned above).
2. Its import closure (as determined by transitively following [`owl:imports`](https://www.w3.org/TR/owl2-syntax/#Imports) statements)
   satisfies the constraints defined by [Section 3.4](https://www.w3.org/TR/owl2-syntax/#Imports) of the OWL 2 syntax specification [owl2-syntax], namely that it does not contain two shapes graphs where:
   - they are different versions of the same series
     (i.e., they share the same shapes graph IRI but have different [`owl:versionIRI`](https://www.w3.org/TR/owl2-syntax/#Ontology_IRI_and_Version_IRI) values), or
   - one contains an `owl:incompatibleWith` annotation whose value is equal to
     either the shapes graph IRI or the `owl:versionIRI` of the other.

A shapes graph that is not well-formed is ill-formed.

#### 1.4 Relationship between SHACL and RDFS inferencing

SHACL uses the RDF and RDFS vocabularies, but full RDFS inferencing is not required.

However, SHACL processors *MAY* operate on RDF graphs that include entailments [sparql12-entailment],
whether pre-computed before being submitted to a SHACL processor or performed on the fly as
part of SHACL processing (without modifying either data graph or shapes graph).
To support processing of entailments, SHACL includes the property `sh:entailment` to indicate the inferencing that is required
by a given shapes graph.

The values of the property `sh:entailment` are IRIs. Common values for this property are covered by [sparql12-entailment].

SHACL implementations *MAY*, but are not required to, support entailment regimes.
If a shapes graph contains any [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) with the [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate) `sh:entailment` and [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) `E` and the SHACL processor does not support `E` as an entailment regime for the given data graph,
then the processor *MUST* signal a failure.
Otherwise, the SHACL processor *MUST* provide the entailments for all of the values of `sh:entailment` in the shapes graph,
and any inferred triples *MUST* be returned by all queries against the data graph during the validation process.

### 2. Getting Started with SHACL Core

*This section is non-normative.*

In this section, we will walk you through a simple example that introduces the basics of SHACL Core.
You will learn to describe how your data should look, and how a SHACL processor checks whether your data meets that description.

#### 2.1 Use Case

Imagine you have a set of entities (Alice, Bob, Calvin) and you want explain to a computer or another human that

1. there is a class called `ex:Person` that is the type of these entities
2. every instance of `ex:Person` has at most one Social Security Number (SSN), and that SSN needs to be a properly formatted text (like `123-45-6789`)
3. every instance of `ex:Person` can work for one or more companies, but those companies must be typed as a `ex:Company` in your data
4. no other properties are allowed for an `ex:Person`, other than the SSN (`ex:ssn`), the work affiliation (`ex:worksFor`), and the mandatory typing (`rdf:type`)

#### 2.2 Our Sample Data (Data Graph)

Here is the data we want to describe and validate:
> **Example:**
>
> Example 1: Sample Instance Data
>
> ex:Alice a ex:Person ;
> ex:ssn "987-65-432A" . # SSN has a typo or bad format
>
> ex:Bob a ex:Person ;
> ex:ssn "123-45-6789", "124-35-6789" . # Two SSNs (too many)
>
> ex:Calvin a ex:Person ;
> ex:birthDate "1971-07-07"^^xsd:date ; # Extra birthDate
> ex:worksFor ex:UntypedCompany . # Untyped company
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"@type": "ex:Person",
> 			"ex:ssn": "987-65-432A"
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"@type": "ex:Person",
> 			"ex:ssn": [
> 				"123-45-6789",
> 				"124-35-6789"
> 			]
> 		},
> 		{
> 			"@id": "ex:Calvin",
> 			"@type": "ex:Person",
> 			"ex:birthDate": {
> 				"@type": "xsd:date",
> 				"@value": "1971-07-07"
> 			},
> 			"ex:worksFor": {
> 				"@id": "ex:UntypedCompany"
> 			}
> 		}
> 	]
> }
> ```
>
> **What is wrong here?**
>
> - **Alice** has an SSN — but it does not match the correct pattern.
> - **Bob** has two SSNs, but we only allow one.
> - **Calvin** works for something called `ex:UntypedCompany`,
>   but that entity is not labeled as an `ex:Company`.
>   Furthermore, Calvin has an `ex:birthDate`, which we do not allow in our data.

#### 2.3 Writing the Shapes and Classes (Shapes Graph)

Here is a self-contained example of how to represent our domain of interest.
In SHACL terminology, this is called a shapes graph, but you can also think
of this as a *domain model* or an *ontology*.
> **Example:**
>
> Example 2: Classes and Shapes to describe our domain of interest
>
> ex:Person
> a rdfs:Class ; # or owl:Class
> rdfs:subClassOf rdfs:Resource ; # or owl:Thing
> rdfs:label "Person"@en ;
> rdfs:comment "A human being."@en ;
> .
> ex:PersonShape
> a sh:NodeShape ;
> rdfs:label "Person shape"@en ;
> rdfs:comment "A shape that applies to all instances of Person."@en ;
> sh:targetClass ex:Person ;
> sh:property ex:PersonShape-ssn ;
> sh:property ex:PersonShape-worksFor ;
> sh:closed true ; # No other properties are allowed
> sh:ignoredProperties ( rdf:type ) ; # except for rdf:type
> .
> ex:PersonShape-ssn
> a sh:PropertyShape ;
> sh:path ex:ssn ; # The values of ex:ssn are valid if:
> sh:maxCount 1 ; # there is at most one SSN
> sh:datatype xsd:string ; # the value must be a string
> sh:pattern "^\\\d{3}-\\\d{2}-\\\d{4}$" ; # the value must look like "123-45-6789"
> sh:name "social security number"@en ;
> sh:description "A person's unique identifier in the US."@en ;
> .
> ex:PersonShape-worksFor
> a sh:PropertyShape ;
> sh:path ex:worksFor ; # The values of ex:worksFor are valid if:
> sh:nodeKind sh:IRI ; # they are IRIs (and, e.g., not literals)
> sh:class ex:Company ; # they are instances of Company
> sh:name "works for"@en ;
> sh:description "The companies that a person works for."@en ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Person",
> 			"@type": "rdfs:Class",
> 			"rdfs:comment": {
> 				"@language": "en",
> 				"@value": "A human being."
> 			},
> 			"rdfs:label": {
> 				"@language": "en",
> 				"@value": "Person"
> 			},
> 			"rdfs:subClassOf": {
> 				"@id": "rdfs:Resource"
> 			}
> 		},
> 		{
> 			"@id": "ex:PersonShape",
> 			"@type": "sh:NodeShape",
> 			"rdfs:comment": {
> 				"@language": "en",
> 				"@value": "A shape that applies to all instances of Person."
> 			},
> 			"rdfs:label": {
> 				"@language": "en",
> 				"@value": "Person shape"
> 			},
> 			"sh:closed": {
> 				"@type": "xsd:boolean",
> 				"@value": "true"
> 			},
> 			"sh:ignoredProperties": {
> 				"@list": [
> 					{
> 						"@id": "rdf:type"
> 					}
> 				]
> 			},
> 			"sh:property": [
> 				{
> 					"@id": "ex:PersonShape-ssn"
> 				},
> 				{
> 					"@id": "ex:PersonShape-worksFor"
> 				}
> 			],
> 			"sh:targetClass": {
> 				"@id": "ex:Person"
> 			}
> 		},
> 		{
> 			"@id": "ex:PersonShape-ssn",
> 			"@type": "sh:PropertyShape",
> 			"sh:datatype": {
> 				"@id": "xsd:string"
> 			},
> 			"sh:description": {
> 				"@language": "en",
> 				"@value": "A person's unique identifier in the US."
> 			},
> 			"sh:maxCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:name": {
> 				"@language": "en",
> 				"@value": "social security number"
> 			},
> 			"sh:path": {
> 				"@id": "ex:ssn"
> 			},
> 			"sh:pattern": "^\\d{3}-\\d{2}-\\d{4}$"
> 		},
> 		{
> 			"@id": "ex:PersonShape-worksFor",
> 			"@type": "sh:PropertyShape",
> 			"sh:class": {
> 				"@id": "ex:Company"
> 			},
> 			"sh:description": {
> 				"@language": "en",
> 				"@value": "The companies that a person works for."
> 			},
> 			"sh:name": {
> 				"@language": "en",
> 				"@value": "works for"
> 			},
> 			"sh:nodeKind": {
> 				"@id": "sh:IRI"
> 			},
> 			"sh:path": {
> 				"@id": "ex:worksFor"
> 			}
> 		}
> 	]
> }
> ```
>
> **Let us break that down:**
>
> - `sh:targetClass ex:Person` means "apply this constraint to all people".
> - The first `sh:property` definition declares that:
>   * SSNs are strings (`sh:datatype xsd:string`),
>   * Only one is allowed (`sh:maxCount 1`),
>   * And it must follow the typical U.S. SSN format (`sh:pattern "^\d{3}-\d{2}-\d{4}$"`).
> - The second `sh:property` definition declares that:
>   * If someone has a `ex:worksFor` property, its value must be an IRI and point to something that's a `ex:Company`.
> - `sh:closed true` means no properties beyond those listed are allowed (except any that are explicitly ignored).
> - `sh:ignoredProperties ( rdf:type )` lets `rdf:type` slip through even though it's not in the allowed property list.

#### 2.4 Running the Validation (Validation Report)

When we run SHACL validation on our data graph using our shapes graph, the validator checks each Person against the constraints that we wrote.

In plain English, here is what it finds:

- **Alice**: SSN does not match the expected pattern (`987-65-432A` has a letter where a digit should be).
- **Bob**: Has more than one SSN (two values found, but `sh:maxCount` says only one is allowed).
- **Calvin**:
  * Works for something (`ex:UntypedCompany`) that is not declared as a `ex:Company`.
  * Has an extra property `ex:birthDate` that is not allowed by the shape.

Here is what a SHACL validation report for this example might look like (simplified for readability):
> **Example:**
>
> Example 3: Output produced by a SHACL validation engine
>
> [ a sh:ValidationReport ;
> sh:conforms false ;
> sh:result
> [ a sh:ValidationResult ;
> sh:resultSeverity sh:Violation ;
> sh:focusNode ex:Alice ;
> sh:resultPath ex:ssn ;
> sh:value "987-65-432A" ;
> sh:sourceConstraintComponent sh:PatternConstraintComponent ;
> sh:sourceShape ex:PersonShape-ssn ;
> sh:resultMessage "Value does not match pattern \\"^\\\d{3}-\\\d{2}-\\\d{4}$\\""@en
> ] ,
> [ a sh:ValidationResult ;
> sh:resultSeverity sh:Violation ;
> sh:focusNode ex:Bob ;
> sh:resultPath ex:ssn ;
> sh:sourceConstraintComponent sh:MaxCountConstraintComponent ;
> sh:sourceShape ex:PersonShape-ssn ;
> sh:resultMessage "More than 1 values"@en ;
> ] ,
> [ a sh:ValidationResult ;
> sh:resultSeverity sh:Violation ;
> sh:focusNode ex:Calvin ;
> sh:resultPath ex:worksFor ;
> sh:value ex:UntypedCompany ;
> sh:sourceConstraintComponent sh:ClassConstraintComponent ;
> sh:sourceShape ex:PersonShape-worksFor ;
> sh:resultMessage "Value does not have class ex:Company"@en ;
> ] ,
> [ a sh:ValidationResult ;
> sh:resultSeverity sh:Violation ;
> sh:focusNode ex:Calvin ;
> sh:resultPath ex:birthDate ;
> sh:value "1971-07-07"^^xsd:date ;
> sh:sourceConstraintComponent sh:ClosedConstraintComponent ;
> sh:sourceShape ex:PersonShape ;
> sh:resultMessage "Predicate is not allowed (closed shape)"@en ;
> ]
> ] .

**How to read the report:**

- `sh:ValidationReport` is the overall report, with `sh:conforms false` meaning that there was at least one violation.
- Each `sh:ValidationResult` is one problem found:
  * `sh:resultSeverity` — tells you how serious the problem is. In this example, all issues are `sh:Violation` (the highest and default severity).
  * `sh:focusNode` — the data node that failed.
  * `sh:resultPath` — the property involved.
  * `sh:value` — the actual value that triggered the failure.
  * `sh:sourceConstraintComponent` — which kind of constraint was broken (max count, pattern, class, etc.).
  * `sh:sourceShape` — the shape that defined the constraint.
  * `sh:resultMessage` — a human-readable explanation.

#### 2.5 Syntactic Variations of Shapes and Classes

While SHACL is primarily designed to represent shapes, it also borrows terms and concepts such as `rdfs:Class` and `rdfs:subClassOf` from the RDF Schema namespace.
Some people prefer to keep those concepts separate, as shown in the original example above
which had separate entities for `ex:Person` and `ex:PersonShape`.
However, it is also possible to couple them more closely together, and use `sh:ShapeClass` to declare both a class and a shape at the same time.

Furthermore, sometimes you will see property shapes declared as [blank nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) instead of [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).
This is a more compact notation, but it means that the property shape cannot easily be referenced from
the outside; for example, if some other graph wants to reuse a node shape but deactivate a property shape.

The following Turtle example shows these two syntactic variations in action.
> **Example:**
>
> Example 4: A more compact representation of the shapes graph
>
> ex:Person
> a sh:ShapeClass ; # or rdfs:Class, sh:NodeShape
> rdfs:subClassOf rdfs:Resource ; # or owl:Thing
> rdfs:label "Person"@en ;
> rdfs:comment "A human being."@en ;
> sh:property [
> sh:path ex:ssn ; # The values of ex:ssn are valid if:
> sh:maxCount 1 ; # there is at most one SSN
> sh:datatype xsd:string ; # the value must be a string
> sh:pattern "^\\\d{3}-\\\d{2}-\\\d{4}$" ; # the value must look like "123-45-6789"
> sh:name "social security number"@en ;
> sh:description "A person's unique identifier in the US."@en ;
> ] ;
> sh:property [
> sh:path ex:worksFor ; # The values of ex:worksFor are valid if:
> sh:nodeKind sh:IRI ; # they are IRIs (so, e.g., not literals)
> sh:class ex:Company ; # they are instances of Company
> sh:name "works for"@en ;
> sh:description "The companies that a person works for."@en ;
> ] ;
> sh:closed true ; # No other properties are allowed
> sh:ignoredProperties ( rdf:type ) ; # except for rdf:type
> .
>
> ```
> {
> 	"@id": "ex:Person",
> 	"@type": "sh:ShapeClass",
> 	"rdfs:comment": {
> 		"@language": "en",
> 		"@value": "A human being."
> 	},
> 	"rdfs:label": {
> 		"@language": "en",
> 		"@value": "Person"
> 	},
> 	"rdfs:subClassOf": {
> 		"@id": "rdfs:Resource"
> 	},
> 	"sh:closed": {
> 		"@type": "xsd:boolean",
> 		"@value": "true"
> 	},
> 	"sh:ignoredProperties": {
> 		"@list": [
> 			{
> 				"@id": "rdf:type"
> 			}
> 		]
> 	},
> 	"sh:property": [
> 		{
> 			"sh:datatype": {
> 				"@id": "xsd:string"
> 			},
> 			"sh:description": {
> 				"@language": "en",
> 				"@value": "A person's unique identifier in the US."
> 			},
> 			"sh:maxCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:name": {
> 				"@language": "en",
> 				"@value": "social security number"
> 			},
> 			"sh:path": {
> 				"@id": "ex:ssn"
> 			},
> 			"sh:pattern": "^\\d{3}-\\d{2}-\\d{4}$"
> 		},
> 		{
> 			"sh:class": {
> 				"@id": "ex:Company"
> 			},
> 			"sh:description": {
> 				"@language": "en",
> 				"@value": "The companies that a person works for."
> 			},
> 			"sh:name": {
> 				"@language": "en",
> 				"@value": "works for"
> 			},
> 			"sh:nodeKind": {
> 				"@id": "sh:IRI"
> 			},
> 			"sh:path": {
> 				"@id": "ex:worksFor"
> 			}
> 		}
> 	]
> }
> ```

#### 2.6 Introducing some SHACL Terminology

We can use the shape declarations above to introduce some of the formal terminology used by SHACL.
This may help you read the remainder of this specification.

The target for the shape `ex:PersonShape` is the set of all SHACL instances of the class `ex:Person`.
This is specified using the property `sh:targetClass`.
During the validation, these target nodes become focus nodes for the shape.
The shape `ex:PersonShape` is a node shape, which means that it applies to the focus nodes.
It declares constraints on the focus nodes, for example using the parameters `sh:closed` and `sh:ignoredProperties`.
The node shape also declares two other constraints with the property `sh:property`,
and each of these is backed by a property shape.
These property shapes declare additional constraints using parameters such as `sh:datatype` and `sh:maxCount`.

Some of the property shapes specify parameters from multiple constraint components in order to
restrict multiple aspects of the property values.
For example, in the property shape for `ex:ssn`, parameters from three constraint components are used.
The parameters of these constraint components are `sh:datatype`, `sh:pattern` and `sh:maxCount`.
For each focus node the property values of `ex:ssn` will be validated against all three components.

### 3. Shapes and Constraints

*The following introduction is non-normative.*

The following informal diagram provides an overview of some of the key classes in the SHACL vocabulary.
Each box represents a class.
The boxes under the class name list a small subset of the frequently used properties
that instances of these classes may have, together with their value types.
The arrows indicate `rdfs:subClassOf` triples.

sh:Shape (§3.1)

sh:targetClass (§3.1.3.2) : rdfs:Class

sh:targetNode (§3.1.3.1) : any

sh:targetObjectsOf (§3.1.3.5) : rdf:Property

sh:targetSubjectsOf (§3.1.3.4) : rdf:Property

sh:name (§6.11.1) : xsd:string or rdf:dirLangString or rdf:langString

sh:description : text

sh:deactivated (§3.1.6) : xsd:boolean

sh:condition (§3.1.7) : sh:Shape

sh:message (§3.1.5) : text

sh:severity (§3.1.4) : sh:Severity

![Class Diagram Arrows](https://www.w3.org/TR/shacl12-core/images/Class-Diagram-Arrows.svg)

sh:NodeShape (§3.2)

**Constraint parameters (§3.1.1)**, for example:

sh:closed (§6.10.9.1) : xsd:boolean or sh:ByTypes

§6.10.7.3 sh:or, §6.10.7.2 sh:and, §6.10.7.4 sh:xone : rdf:List

§6.10.7.1 sh:not : sh:Shape

§6.10.8.2 sh:property : sh:PropertyShape

sh:PropertyShape (§3.3)

**Constraint parameters (§3.1.1)**, for example:

§6.10.2.1 sh:minCount, §6.10.2.2 sh:maxCount : xsd:integer

§6.10.4.1 sh:minLength, §6.10.4.2 sh:maxLength : xsd:integer

§6.10.1.1 sh:class, §6.10.1.2 sh:datatype : rdfs:Resource or rdf:List of rdfs:Resources

§6.10.8.1 sh:node : sh:NodeShape

sh:defaultValue : any

sh:values : any

§6.11.8 sh:group : sh:PropertyGroup

sh:path (§3.3) : rdfs:Resource

The [Turtle serialization of the SHACL vocabulary](https://www.w3.org/ns/shacl.ttl) contains the complete SHACL vocabulary.

#### 3.1 Shapes

A *shape* is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) or [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) `s` that fulfills at least one of the following conditions in the shapes graph:

- `s` is a SHACL instance of `sh:NodeShape` or `sh:PropertyShape`.
- `s` is [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of a triple that has `sh:targetClass`, `sh:targetNode`, `sh:targetObjectsOf`, `sh:targetSubjectsOf` or `sh:targetWhere` as [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate).
- `s` is [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of a triple that has a parameter as [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate).
- `s` is a value of a shape-expecting, non-list-taking parameter such as `sh:node`,
  or a member of a SHACL list that is a value of a shape-expecting and list-taking parameter such as `sh:or`.
- `s` is a value of `sh:condition`.

Note that the definition above does not include all of the syntax rules of well-formed shapes.
Those are found throughout the document and summarized in Appendix 6.12 Summary of SHACL Syntax Rules (§6.12).
For example, shapes that have [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) as values for `sh:targetClass` are ill-formed.

Informally, a shape determines how to validate a focus node based on the values of properties and other characteristics of the focus node.
For example, shapes can declare the condition that a focus node be an IRI or that a focus node has a particular value for a property and also a minimum number of values for the property.

The SHACL Core language defines two types of shapes:

- shapes about the focus node itself, called node shapes
- shapes about the values of a particular property or path for the focus node, called property shapes

`sh:Shape` is the SHACL superclass of those two shape types in the SHACL vocabulary.
Its subclasses `sh:NodeShape` and `sh:PropertyShape` can be used as SHACL type of node and property shapes, respectively.

##### 3.1.1 Constraints, Parameters and Constraint Components

Shapes can declare constraints using the parameters of constraint components.

A *constraint component* is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).
Each constraint component has one or more *mandatory parameters*, each of which is a property.
Each constraint component has zero or more *optional parameters*, each of which is a property.
The *parameters* of a constraint component are its mandatory parameters plus its optional parameters.

For example, the component `sh:MinCountConstraintComponent` declares the parameter `sh:minCount` to represent the restriction
that a [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) has at least a minimum number of values for a	particular property.

For a constraint component `C` with mandatory parameters `p1`, ... `pn`,
a shape `s` in a shapes graph `SG` *declares* a *constraint* that has *kind* `C` with mandatory parameter values `<p1,v1>`, ... `<pn,vn>` in `SG` when `s` has `vi` as a value for `pi` in `SG`.
For constraint components with optional parameters, the constraint declaration consists of the values that the shape has for all mandatory and optional parameters of that component.

Some constraint components declare only a single parameter.
For example `sh:ClassConstraintComponent` (§6.10.1.1) has the single parameter `sh:class`.
These parameters may be used multiple times in the same shape,
and each value of such a parameter declares an individual constraint.
The interpretation of such declarations is conjunction, i.e. all constraints apply.
The following example specifies that the values of `ex:customer` have to be SHACL instances of both `ex:Customer` and `ex:Person`.
> **Example:**
>
> Example 5: An example of how a constraint component is used
>
> ex:InvoiceShape
> a sh:NodeShape ;
> sh:property ex:InvoiceShape-customer ;
> .
> ex:InvoiceShape-customer
> a sh:PropertyShape ;
> sh:path ex:customer ;
> sh:class ex:Customer ;
> sh:class ex:Person ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:InvoiceShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:InvoiceShape-customer"
> 			}
> 		},
> 		{
> 			"@id": "ex:InvoiceShape-customer",
> 			"@type": "sh:PropertyShape",
> 			"sh:class": [
> 				{
> 					"@id": "ex:Customer"
> 				},
> 				{
> 					"@id": "ex:Person"
> 				}
> 			],
> 			"sh:path": {
> 				"@id": "ex:customer"
> 			}
> 		}
> 	]
> }
> ```

Some constraint components such as `sh:PatternConstraintComponent` (§6.10.4.3) declare more than one parameter.
Shapes that have more than one value for any of the parameters of such components are ill-formed.

One way to bypass this syntax rule is to spread the constraints across multiple (property) shapes, as illustrated in the following example.
> **Example:**
>
> Example 6: An example of how constraints can be spread across multiple shapes
>
> ex:MultiplePatternsShape
> a sh:NodeShape ;
> sh:property [
> sh:path ex:name ;
> sh:pattern "^Start" ;
> sh:flags "i" ;
> ] ;
> sh:property [
> sh:path ex:name ;
> sh:pattern "End$" ;
> ] .
>
> ```
> {
> 	"@id": "ex:MultiplePatternsShape",
> 	"@type": "sh:NodeShape",
> 	"sh:property": [
> 		{
> 			"sh:flags": "i",
> 			"sh:path": {
> 				"@id": "ex:name"
> 			},
> 			"sh:pattern": "^Start"
> 		},
> 		{
> 			"sh:path": {
> 				"@id": "ex:name"
> 			},
> 			"sh:pattern": "End$"
> 		}
> 	]
> }
> ```

Constraint components are associated with *validators*, which provide instructions (for example expressed via SPARQL queries)
on how the parameters are used to validate data.
Validating an [RDF term](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-term) against a shape involves validating the term against each constraint where the
shape has values for all mandatory parameters of the component of the constraint,
using the validators associated with the respective component.

The list of constraint components included in SHACL Core is described in 6.10 Core Constraint Components (§6.10).
SHACL-SPARQL can be used to declare additional [constraint components based on SPARQL](https://www.w3.org/TR/shacl12-sparql/#sparql-constraint-components).

##### 3.1.2 Focus Nodes

An [RDF term](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-term) that is validated against a shape using the triples from a data graph is called a *focus node*.

*The remainder of this section is non-normative.*

The set of focus nodes for a shape may be identified as follows:

- specified in a shape using target declarations
- specified in any constraint that references a shape in parameters of shape-expecting constraint parameters (e.g. `sh:node`)
- specified as explicit input to the SHACL processor for validating a specific RDF term against a shape

##### 3.1.3 Targets

*Target declarations* of a shape in a shapes graph are [triples](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) with the shape as the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) and certain properties described in this document
(e.g., `sh:targetClass`) as [predicates](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate).
Furthermore, sh:shape (§3.1.3.7) [triples](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) can declare targets in the data graph.
Target declarations can be used to produce focus nodes for a shape.
The *target* of a target declaration is the set of RDF terms produced
by applying the rules described in the remainder of this section to the data graph.
The *target of a shape* is the union of all RDF terms produced by the individual targets that are declared for the shape.

SHACL Core includes the following kinds of targets:

- node targets (§3.1.3.1)
- class-based targets (§3.1.3.2) (including implicit class-based targets (§3.1.3.3))
- subjects-of targets (§3.1.3.4)
- objects-of targets (§3.1.3.5)
- where targets (§3.1.3.6)
- explicit shape targets (§3.1.3.7)

*The remainder of this introduction is non-normative.*

RDF terms produced by targets are not required to exist as nodes in the data graph.
Targets of a shape are ignored whenever a focus node is provided directly as input to the validation process for that shape.
This includes the cases where the shape is a value of one of the shape-expecting constraint parameters (such as `sh:node`) and
a focus node is determined during the validation of the corresponding constraint component (such as `sh:NodeConstraintComponent`).
In such cases, the provided focus node does not need to be in the target of the shape.

###### 3.1.3.1 Node targets (sh:targetNode)

A *node target* is specified using the `sh:targetNode` predicate. Each value of `sh:targetNode` in a shape is a well-formed node expression.

TEXTUAL DEFINITION

If `s` is a shape in a shapes graph `SG` and `s` has value `expr` for `sh:targetNode` in `SG`,
then the output nodes of `evalExpr(expr, data graph, s, {})` are targets for the data graph `DG` as focus graph.

*The remainder of this section is non-normative.*

With the example data below, only `ex:Alice` is the target of the provided shape:
> **Example:**
>
> Example 7: An example of a node target
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:targetNode ex:Alice .
>
> ```
> {
> 	"@id": "ex:PersonShape",
> 	"@type": "sh:NodeShape",
> 	"sh:targetNode": {
> 		"@id": "ex:Alice"
> 	}
> }
> ```
>
> ex:Alice a ex:Person .
> ex:Bob a ex:Person .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"@type": "ex:Person"
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"@type": "ex:Person"
> 		}
> 	]
> }
> ```

###### 3.1.3.2 Class-based Targets (sh:targetClass)

A *class target* is specified with the `sh:targetClass` predicate. Each value of `sh:targetClass` in a shape is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).

TEXTUAL DEFINITION

If `s` is a shape in a shapes graph `SG` and `s` has value `c` for `sh:targetClass` in `SG` then the set of SHACL instances of `c` in a data graph `DG` is a target from `DG` for `s` in `SG`.

*The remainder of this section is non-normative.*
> **Example:**
>
> Example 8: An example of a class-based target
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:targetClass ex:Person .
>
> ```
> {
> 	"@id": "ex:PersonShape",
> 	"@type": "sh:NodeShape",
> 	"sh:targetClass": {
> 		"@id": "ex:Person"
> 	}
> }
> ```
>
> ex:Alice a ex:Person . ex:Bob a ex:Person .
> ex:NewYork a ex:Place .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"@type": "ex:Person"
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"@type": "ex:Person"
> 		},
> 		{
> 			"@id": "ex:NewYork",
> 			"@type": "ex:Place"
> 		}
> 	]
> }
> ```

In this example, only `ex:Alice` and `ex:Bob` are focus nodes.
Note that, according to the SHACL instance definition, all the `rdfs:subClassOf` declarations needed to walk the class hierarchy need to exist in the data graph.
However, the `ex:Person a rdfs:Class` triple is not required to exist in either graphs.

In the following example, the selected focus node is only `ex:Who`.
> **Example:**
>
> Example 9: An example of a class-based target with subclassing
>
> ex:Doctor rdfs:subClassOf ex:Person . ex:Who a ex:Doctor .
> ex:House a ex:Nephrologist .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Doctor",
> 			"rdfs:subClassOf": {
> 				"@id": "ex:Person"
> 			}
> 		},
> 		{
> 			"@id": "ex:House",
> 			"@type": "ex:Nephrologist"
> 		},
> 		{
> 			"@id": "ex:Who",
> 			"@type": "ex:Doctor"
> 		}
> 	]
> }
> ```

Note that the `rdfs:subClassOf` triples may be queried from the shapes graph (see 6.4 Graph for rdfs:subClassOf Triples (§6.4)) in which case the `rdfs:subClassOf` triple
from the example above would not be required to be in the data graph.

###### 3.1.3.3 Implicit Class Targets and sh:ShapeClass

Informally, if a shape is also declared to be a class in the shapes graph then
all SHACL instances of this class are a target for the shape.

If `s` is a SHACL instance of `sh:NodeShape` or `sh:PropertyShape` in an RDF graph `G` and `s` is also a SHACL instance of `rdfs:Class` in `G` and `s` is not an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) then `s` is an ill-formed shape in `G`.

TEXTUAL DEFINITION

If `s` is a SHACL instance of `sh:NodeShape` or `sh:PropertyShape` in a shapes graph `SG` and `s` is also a SHACL instance of `rdfs:Class` in `SG` then the set of SHACL instances of `s` in a data graph `DG` is a target from `DG` for `s` in `SG`.

The SHACL namespace includes a dedicated class `sh:ShapeClass` that can serve as a syntactic shortcut for the implicit class targets pattern.

TEXTUAL DEFINITION

The class `sh:ShapeClass` is an `rdfs:subClassOf` of both `sh:NodeShape` and `rdfs:Class`.
If `s` is a SHACL instance of `sh:ShapeClass` in a shapes graph `SG` then the set of SHACL instances of `s` in a data graph `DG` is a target from `DG` for `s` in `SG`.

Please keep in mind that `sh:ShapeClass` may not be understood to be a subclass of `rdfs:Class` by some SHACL-unaware implementations.
It is therefore recommended (but not required) that graphs that use `sh:ShapeClass` include an `owl:imports sh:` statement.

*The remainder of this section is non-normative.*

In the following example, `ex:Alice` is a focus node, because it is a SHACL instance of `ex:Person` which is both a class and a shape in the shapes graph.
> **Example:**
>
> Example 10: An example of an implicit class target
>
> ex:Person **a rdfs:Class**, sh:NodeShape .
>
> ```
> {
> 	"@id": "ex:Person",
> 	"@type": [
> 		"rdfs:Class",
> 		"sh:NodeShape"
> 	]
> }
> ```
>
> ex:Alice a ex:Person .
> ex:NewYork a ex:Place .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"@type": "ex:Person"
> 		},
> 		{
> 			"@id": "ex:NewYork",
> 			"@type": "ex:Place"
> 		}
> 	]
> }
> ```

In the following variation of the example above, `ex:Person` is declared as an instance of `sh:ShapeClass`,
with the same interpretation.
> **Example:**
>
> Example 11: An example of an implicit class target using sh:ShapeClass
>
> ex:Person **a sh:ShapeClass** .
>
> ```
> {
> 	"@id": "ex:Person",
> 	"@type": "sh:ShapeClass"
> }
> ```

###### 3.1.3.4 Subjects-of targets (sh:targetSubjectsOf)

A *subjects-of target* is specified with the predicate `sh:targetSubjectsOf`. The values of `sh:targetSubjectsOf` in a shape are [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).

TEXTUAL DEFINITION

If `s` is a shape in a shapes graph `SG` and `s` has value `p` for `sh:targetSubjectsOf` in `SG` then the set of nodes in a
data graph `DG` that are [subjects](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of triples in `DG` with [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate) `p` is a target from `DG` for `s` in `SG`.

*The remainder of this section is non-normative.*
> **Example:**
>
> Example 12: An example of a subjects-of target
>
> ex:TargetSubjectsOfExampleShape
> a sh:NodeShape ;
> sh:targetSubjectsOf ex:knows .
>
> ```
> {
> 	"@id": "ex:TargetSubjectsOfExampleShape",
> 	"@type": "sh:NodeShape",
> 	"sh:targetSubjectsOf": {
> 		"@id": "ex:knows"
> 	}
> }
> ```
>
> ex:Alice ex:knows ex:Bob .
> ex:Bob ex:livesIn ex:NewYork .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"ex:knows": {
> 				"@id": "ex:Bob"
> 			}
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"ex:livesIn": {
> 				"@id": "ex:NewYork"
> 			}
> 		}
> 	]
> }
> ```

In the example above, only `ex:Alice` is validated against the given shape,
because it is the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of a [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) that has `ex:knows` as its [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate).

###### 3.1.3.5 Objects-of targets (sh:targetObjectsOf)

An *objects-of target* is specified with the predicate `sh:targetObjectsOf`. The values of `sh:targetObjectsOf` in a shape are [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).

TEXTUAL DEFINITION

If `s` is a shape in a shapes graph `SG` and `s` has value `p` for `sh:targetObjectsOf` in `SG` then the set of nodes in a
data graph `DG` that are [objects](https://www.w3.org/TR/rdf12-concepts/#dfn-object) of triples in `DG` with [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate) `p` is a target from `DG` for `s` in `SG`.

*The remainder of this section is non-normative.*
> **Example:**
>
> Example 13: An example of an objects-of target
>
> ex:TargetObjectsOfExampleShape
> a sh:NodeShape ;
> sh:targetObjectsOf ex:knows .
>
> ```
> {
> 	"@id": "ex:TargetObjectsOfExampleShape",
> 	"@type": "sh:NodeShape",
> 	"sh:targetObjectsOf": {
> 		"@id": "ex:knows"
> 	}
> }
> ```
>
> ex:Alice ex:knows ex:Bob .
> ex:Bob ex:livesIn ex:NewYork .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"ex:knows": {
> 				"@id": "ex:Bob"
> 			}
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"ex:livesIn": {
> 				"@id": "ex:NewYork"
> 			}
> 		}
> 	]
> }
> ```

In the example above, only `ex:Bob` is validated against the given shape,
because it is the [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) of a [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) that has `ex:knows` as its [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate).

###### 3.1.3.6 Where Targets (sh:targetWhere)

A *where target* is specified with the `sh:targetWhere` predicate. Each value of `sh:targetWhere` in a shape is a well-formed shape.

TEXTUAL DEFINITION

If `s` is a shape in a shapes graph `SG` and `s` has value `w` for `sh:targetWhere` in `SG` then the set of [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) in a data graph `DG` that conform to `w` is a target from `DG` for `s` in `SG`.

*The remainder of this section is non-normative.*
> **Example:**
>
> Example 14: An example of a where target
>
> ex:AdultPerson
> a sh:NodeShape ;
> sh:targetWhere [
> sh:class ex:Person ;
> sh:property [
> sh:path ex:age ;
> sh:minCount 1 ;
> sh:minInclusive 18 ;
> ] ;
> ] ;
> sh:property [
> sh:path ex:votedFor ;
> sh:class ex:Person ;
> sh:minCount 1 ;
> sh:maxCount 1 ;
> ] .
>
> ```
> {
> 	"@id": "ex:AdultPerson",
> 	"@type": "sh:NodeShape",
> 	"sh:property": {
> 		"sh:class": {
> 			"@id": "ex:Person"
> 		},
> 		"sh:maxCount": {
> 			"@type": "xsd:integer",
> 			"@value": "1"
> 		},
> 		"sh:minCount": {
> 			"@type": "xsd:integer",
> 			"@value": "1"
> 		},
> 		"sh:path": {
> 			"@id": "ex:votedFor"
> 		}
> 	},
> 	"sh:targetWhere": {
> 		"sh:class": {
> 			"@id": "ex:Person"
> 		},
> 		"sh:property": {
> 			"sh:minCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:minInclusive": {
> 				"@type": "xsd:integer",
> 				"@value": "18"
> 			},
> 			"sh:path": {
> 				"@id": "ex:age"
> 			}
> 		}
> 	}
> }
> ```
>
> ex:Alice a ex:Person .
>
> ex:Bob a ex:Person ;
> ex:age 21 .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"@type": "ex:Person"
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"@type": "ex:Person",
> 			"ex:age": {
> 				"@type": "xsd:integer",
> 				"@value": "21"
> 			}
> 		}
> 	]
> }
> ```

In this example, only `ex:Bob` is a focus node of `ex:AdultPerson` because he conforms to the two constraints defined by the `sh:targetWhere` shape.
Based on the `sh:class` constraint, he is a SHACL instance of `ex:Person` and his `ex:age` is 18 or greater.
However, as the `ex:AdultPerson` shape states that all adults must have one value for `ex:votedFor`, `ex:Bob` does not conform to `ex:AdultPerson`.
> **Note:**
>
> > **Note:**
> >
> > Note
>
> Note that `sh:targetWhere` can be interpreted as a "definition" providing
> necessary and sufficient conditions for a shape.
> It can therefore potentially be used for "classification" tasks, e.g., to collect all nodes
> that fulfill a given set of conditions.
> **Note:**
>
> > **Note:**
> >
> > Note
>
> As a word of caution, performance of the computation of where targets can differ between implementations.
> In the worst case, an engine will need to iterate over all nodes in the data graph to filter them one-by-one.

###### 3.1.3.7 Explicit shape targets (sh:shape)

An *explicit shape target* is specified using the `sh:shape` predicate. Each value of `sh:shape` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).

TEXTUAL DEFINITION

If `s` is a shape in a shapes graph and `n` is a [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) in the data graph.
If `n` has value `s` for `sh:shape` in the data graph,
then `n` is a target for `s`.

*The remainder of this section is non-normative.*
> **Note:**
>
> > **Note:**
> >
> > Note
>
> `sh:shape` is different from `sh:targetNode`, although both can be used to
> link individual nodes with shapes. `sh:shape` points from a specific [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) node to an [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) shape.
> Furthermore, while the `sh:targetNode` triples are queried from the shapes graph,
> the `sh:shape` triples are expected in the data graph.

With the example data below, only `ex:Alice` is the target of the provided shape:
> **Example:**
>
> Example 15: An example of an explicit shape target using sh:shape
>
> ex:PersonShape
> a sh:NodeShape .
>
> ```
> {
> 	"@id": "ex:PersonShape",
> 	"@type": "sh:NodeShape"
> }
> ```
>
> ex:Alice a ex:Person ;
> sh:shape ex:PersonShape .
>
> ex:Bob a ex:Person .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"@type": "ex:Person",
> 			"sh:shape": {
> 				"@id": "ex:PersonShape"
> 			}
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"@type": "ex:Person"
> 		}
> 	]
> }
> ```

##### 3.1.4 Declaring the Severity of a Shape or Constraint

Shapes can have at most one value for the property `sh:severity` in the shapes graph. Each value of `sh:severity` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).

In addition to declaring severities per shape, the property `sh:severity` can also be used
on a [reifier](https://www.w3.org/TR/rdf12-concepts/#dfn-reifier) for a triple where the shape is the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) and one of the parameters of the constraint is the [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate).

Let `T` be the set of [triples](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) that represent a constraint in a shape.
A shapes graph can specify at most one value for the property `sh:severity` in the [reifiers](https://www.w3.org/TR/rdf12-concepts/#dfn-reifier) of the [triples](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) in `T`.

A value of `sh:severity` is called a *severity*.
SHACL includes the IRIs listed in the table below to represent severities.
These are declared in the SHACL vocabulary as SHACL instances of `sh:Severity`.

| Severity       | Description                                                            |
| -------------- | ---------------------------------------------------------------------- |
| `sh:Trace`     | A trace message that is not a constraint violation.                    |
| `sh:Debug`     | A debug message that is not a constraint violation.                    |
| `sh:Info`      | A non-critical constraint violation indicating an informative message. |
| `sh:Warning`   | A non-critical constraint violation indicating a warning.              |
| `sh:Violation` | A constraint violation.                                                |

*The remainder of this section is non-normative.*

The validation process handles the values of `sh:severity` according to conformance checking.
Additionally, user interface tools may use the values to categorize validation results.
The values of `sh:severity` are used by SHACL processors to populate the `sh:resultSeverity` field of
validation results, see section on severity in validation results (§6.9.2.8).
Any IRI can be used as a severity.

For every shape and constraint, `sh:Violation` is the default if `sh:severity` is unspecified.
The following example illustrates this.
> **Example:**
>
> Example 16: An example of declaring severities for shapes and constraints
>
> ex:MyShape
> a sh:NodeShape ;
> sh:targetNode ex:MyInstance ;
> sh:property ex:MyShape-myProperty1 ;
> sh:property ex:MyShape-myProperty2 ;
> .
> ex:MyShape-myProperty1
> # Violations of sh:minCount and sh:datatype are produced as warnings
> a sh:PropertyShape ;
> sh:path ex:myProperty ;
> sh:minCount 1 ;
> sh:datatype xsd:string ;
> sh:severity sh:Warning ;
> .
> ex:MyShape-myProperty2
> # The default severity here is sh:Violation
> a sh:PropertyShape ;
> sh:path ex:myProperty ;
> sh:maxLength 10 ;
> sh:message "Too many characters"@en ;
> sh:message "Zu viele Zeichen"@de ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:MyShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": [
> 				{
> 					"@id": "ex:MyShape-myProperty1"
> 				},
> 				{
> 					"@id": "ex:MyShape-myProperty2"
> 				}
> 			],
> 			"sh:targetNode": {
> 				"@id": "ex:MyInstance"
> 			}
> 		},
> 		{
> 			"@id": "ex:MyShape-myProperty1",
> 			"@type": "sh:PropertyShape",
> 			"sh:datatype": {
> 				"@id": "xsd:string"
> 			},
> 			"sh:minCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:path": {
> 				"@id": "ex:myProperty"
> 			},
> 			"sh:severity": {
> 				"@id": "sh:Warning"
> 			}
> 		},
> 		{
> 			"@id": "ex:MyShape-myProperty2",
> 			"@type": "sh:PropertyShape",
> 			"sh:maxLength": {
> 				"@type": "xsd:integer",
> 				"@value": "10"
> 			},
> 			"sh:message": [
> 				{
> 					"@language": "en",
> 					"@value": "Too many characters"
> 				},
> 				{
> 					"@language": "de",
> 					"@value": "Zu viele Zeichen"
> 				}
> 			],
> 			"sh:path": {
> 				"@id": "ex:myProperty"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:MyInstance
> ex:myProperty "http://toomanycharacters"^^xsd:anyURI .
>
> ```
> {
> 	"@id": "ex:MyInstance",
> 	"ex:myProperty": {
> 		"@type": "xsd:anyURI",
> 		"@value": "http://toomanycharacters"
> 	}
> }
> ```
>
> [
> a sh:ValidationReport ;
> sh:conforms false ;
> sh:result [
> a sh:ValidationResult ;
> sh:resultSeverity sh:Warning ;
> sh:focusNode ex:MyInstance ;
> sh:resultPath ex:myProperty ;
> sh:value "http://toomanycharacters"^^xsd:anyURI ;
> sh:sourceConstraintComponent sh:DatatypeConstraintComponent ;
> sh:sourceShape ex:MyShape-myProperty1 ;
> ] ,
> [
> a sh:ValidationResult ;
> sh:resultSeverity sh:Violation ;
> sh:focusNode ex:MyInstance ;
> sh:resultPath ex:myProperty ;
> sh:value "http://toomanycharacters"^^xsd:anyURI ;
> sh:resultMessage "Too many characters"@en ;
> sh:resultMessage "Zu viele Zeichen"@de ;
> sh:sourceConstraintComponent sh:MaxLengthConstraintComponent ;
> sh:sourceShape ex:MyShape-myProperty2 ;
> ]
> ] .
>
> ```
> {
> 	"@type": "sh:ValidationReport",
> 	"sh:conforms": {
> 		"@type": "xsd:boolean",
> 		"@value": "false"
> 	},
> 	"sh:result": [
> 		{
> 			"@type": "sh:ValidationResult",
> 			"sh:focusNode": {
> 				"@id": "ex:MyInstance"
> 			},
> 			"sh:resultPath": {
> 				"@id": "ex:myProperty"
> 			},
> 			"sh:resultSeverity": {
> 				"@id": "sh:Warning"
> 			},
> 			"sh:sourceConstraintComponent": {
> 				"@id": "sh:DatatypeConstraintComponent"
> 			},
> 			"sh:sourceShape": {
> 				"@id": "ex:MyShape-myProperty1"
> 			},
> 			"sh:value": {
> 				"@type": "xsd:anyURI",
> 				"@value": "http://toomanycharacters"
> 			}
> 		},
> 		{
> 			"@type": "sh:ValidationResult",
> 			"sh:focusNode": {
> 				"@id": "ex:MyInstance"
> 			},
> 			"sh:resultMessage": [
> 				{
> 					"@language": "en",
> 					"@value": "Too many characters"
> 				},
> 				{
> 					"@language": "de",
> 					"@value": "Zu viele Zeichen"
> 				}
> 			],
> 			"sh:resultPath": {
> 				"@id": "ex:myProperty"
> 			},
> 			"sh:resultSeverity": {
> 				"@id": "sh:Violation"
> 			},
> 			"sh:sourceConstraintComponent": {
> 				"@id": "sh:MaxLengthConstraintComponent"
> 			},
> 			"sh:sourceShape": {
> 				"@id": "ex:MyShape-myProperty2"
> 			},
> 			"sh:value": {
> 				"@type": "xsd:anyURI",
> 				"@value": "http://toomanycharacters"
> 			}
> 		}
> 	]
> }
> ```

The following example is a variation of the shapes graph above, but using reification to
specify the severity of individual constraints:
> **Example:**
>
> Example 17: An example of declaring severities for shapes and constraints using reification
>
> ex:MyShape
> a sh:NodeShape ;
> sh:targetNode ex:MyInstance ;
> sh:property ex:MyShape-myProperty1 ;
> sh:property ex:MyShape-myProperty2 ;
> .
> ex:MyShape-myProperty1
> a sh:PropertyShape ;
> sh:path ex:myProperty ;
> sh:minCount 1 {| sh:severity sh:Info |} ;
> sh:datatype xsd:string {| sh:severity sh:Warning |} ;
> .
> ex:MyShape-myProperty2
> # The default severity here is sh:Violation
> a sh:PropertyShape ;
> sh:path ex:myProperty ;
> sh:maxLength 10 ;
> sh:message "Too many characters"@en ;
> sh:message "Zu viele Zeichen"@de ;
> .

##### 3.1.5 Declaring Messages for a Shape or Constraint

Shapes can have values for the property `sh:message`. The values of `sh:message` are [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) with [datatype](https://www.w3.org/TR/rdf12-concepts/#dfn-datatype) `xsd:string`, `rdf:dirLangString`, `rdf:langString`, or `rdf:HTML`. A subject should neither have more than one value for `sh:message` with the same language tag,
nor multiple values with datatype `xsd:string`.

If a shape has at least one value for `sh:message` in the shapes graph, then
all validation results produced as a result of the shape will have exactly these messages
as their value of `sh:resultMessage`, i.e. the values will be copied from the shapes graph
into the results graph.

In addition to declaring messages per shape, the property `sh:message` can also be used
on a [reifier](https://www.w3.org/TR/rdf12-concepts/#dfn-reifier) for a triple where the shape is the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) and one of the parameters of the constraint is the [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate).

*The remainder of this section is non-normative.*

See the section on `sh:resultMessage` in the validation results (§6.9.2.7) on further details on how the values of `sh:resultMessage` are populated.

The example from the previous section uses this mechanism to supply the second validation result
with two messages.
The following example is a variation where the message is declared using reification.
> **Example:**
>
> Example 18: An example of declaring messages for shapes and constraints using reification
>
> ex:MyShape
> a sh:NodeShape ;
> sh:targetNode ex:MyInstance ;
> sh:property ex:MyShape-myProperty ;
> .
> ex:MyShape-myProperty
> a sh:PropertyShape ;
> sh:path ex:myProperty ;
> sh:maxLength 10 {|
> sh:message "Too many characters"@en ;
> sh:message "Zu viele Zeichen"@de
> |}
> .

##### 3.1.6 Deactivating Shapes and Constraints

Shapes can have at most one value for the property `sh:deactivated`. The value of `sh:deactivated` is a node expression that must have either `true` or `false` as the (only) output node.

Let `expr` be the value of `sh:deactivated` in a shape.
If `evalExpr(expr, data graph, focus node, {})` produces `true` as its only output node, the shape is called *deactivated*.
Deactivated shapes are ignored during validation.

In addition to deactivating all constraints for a shape, it is also possible to deactivate individual constraints.
This is done using reification.

A [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) that has a shape as [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject),
a parameter (such as `sh:minCount`) as [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate) can have at most one [reifier](https://www.w3.org/TR/rdf12-concepts/#dfn-reifier) with a value for the property `sh:deactivated`.

Let `expr` be the value of `sh:deactivated` in a [reifier](https://www.w3.org/TR/rdf12-concepts/#dfn-reifier) on a [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) that has shape [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) and a parameter as [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate).
If `evalExpr(expr, data graph, focus node, {})` produces `true` as its only output node, the constraints that use the [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) are called *deactivated constraints*.
Deactivated constraints are ignored during validation.

*The remainder of this section is non-normative.*

In SHACL Core, the only valid values for `sh:deactivated` are the constant literal node expressions (§5.2) `true` and `false`.

Use cases of this feature include shape reuse and debugging.
In scenarios where shapes from other graphs or files are imported into a given shapes graph, `sh:deactivated` can be set to `true` in the local shapes graph for imported shapes
to exclude shapes that do not apply in the current application context.
This makes it possible to reuse SHACL graphs developed by others even if you disagree with certain assumptions made by the original authors.
If a shape author anticipates that a shape may need to be disabled or modified by others, it is a good practice to use [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) instead of [blank nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) for the actual shapes. For example, a property shape for the property `ex:name` at the shape `ex:PersonShape` may have the IRI `ex:PersonShape-name`.
Another typical use case of `sh:deactivated` is during the development and testing of shapes, to (temporarily) disable certain shapes.

The following example illustrates the use of `sh:deactivated` to deactivate a shape.
In cases where shapes are imported from other graphs, the `sh:deactivated true` triple would be in the importing graph.
> **Example:**
>
> Example 19: Deactivating a property shape
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:targetClass ex:Person ;
> sh:property ex:PersonShape-name .
>
> ex:PersonShape-name
> a sh:PropertyShape ;
> sh:path ex:name ;
> sh:minCount 1 ;
> sh:deactivated true .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:PersonShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:PersonShape-name"
> 			},
> 			"sh:targetClass": {
> 				"@id": "ex:Person"
> 			}
> 		},
> 		{
> 			"@id": "ex:PersonShape-name",
> 			"@type": "sh:PropertyShape",
> 			"sh:deactivated": {
> 				"@type": "xsd:boolean",
> 				"@value": "true"
> 			},
> 			"sh:minCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:path": {
> 				"@id": "ex:name"
> 			}
> 		}
> 	]
> }
> ```
>
> With the following data, no constraint violation will be reported even though the instance does not have any value for `ex:name`.
>
> ex:JohnDoe a ex:Person .
>
> ```
> {
> 	"@id": "ex:JohnDoe",
> 	"@type": "ex:Person"
> }
> ```

The following variation uses reification to deactivate just the `sh:minCount` constraint without affecting other constraints at the same property shape.
> **Example:**
>
> Example 20: Deactivating individual constraints using reification
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:targetClass ex:Person ;
> sh:property ex:PersonShape-name .
>
> ex:PersonShape-name
> a sh:PropertyShape ;
> sh:path ex:name ;
> sh:minCount 1 {| sh:deactivated true |} ;
> sh:maxCount 1 .

##### 3.1.7 Conditional Shapes (sh:condition)

A shape may have values for the property `sh:condition` to specify shapes that a focus node needs to conform to before it is validated against the constraints of the shape.
These values are called the *conditions* of the shape.
Both node shapes and property shapes can have conditions.

The values of `sh:condition` in a shape must be well-formed shapes.

A focus node *meets the conditions* of a shape if and only if it conforms to each of the conditions of the shape.
In particular, every focus node meets the conditions of a shape that has no values for `sh:condition`.
A shape is ignored during the validation of a focus node that does not meet its conditions:
the validation results of that focus node against the shape are empty, and therefore
the focus node conforms to the shape.

If the conformance checking of a focus node against a condition of a shape produces a failure, then the validation of the focus node against the shape *MUST* also produce a failure.

If a condition `C` is a SHACL instance of both `sh:NodeShape` and `rdfs:Class`,
then the focus node also needs to conform to the SHACL superclasses of `C` that are SHACL instances of both `sh:NodeShape` and `rdfs:Class`.
This is similar to how implicit class targets (§3.1.3.3) are interpreted.

The conditions of a shape are always checked against the focus node, also for property shapes,
where the constraints apply to the value nodes.
The conditions apply regardless of how the focus node was produced: they apply to the target nodes of a shape that declares its own targets as well as to the nodes that are validated
against the shape through shape-expecting parameters such as `sh:node` or `sh:property`,
and to the nodes for which conformance checking against the shape is performed in any other way.
The validation results that are produced while checking the conditions are not validation results of the shape.

*The remainder of this section is non-normative.*

Conditions express constraints that only apply to some of the focus nodes,
without the need to state the condition a second time in negated form, as would be needed
when the same intent is expressed using `sh:or` (§6.10.7.3) and `sh:not` (§6.10.7.1).
The validation results are those of the conditional shape itself, including its `sh:message` (§3.1.5) and `sh:severity` (§3.1.4).

A focus node conforms to a deactivated shape.
Therefore, deactivated conditions have no effect.
As with all conformance checking, the set of disallowed severity levels of the surrounding
validation process applies to the conditions too: by default a focus node does not meet a
condition that produces a validation result with severity `sh:Warning`.

Conditions do not change the targets of a shape.
They also do not affect the features of shapes that are not about validation,
for example the `sh:values` (§3.3) of a property shape.

Conditions also have no impact on `sh:closed` (§6.10.9.1):
the property of a property shape that is a value of `sh:property` is among the allowed
properties of a closed shape even for focus nodes that do not meet the conditions of that property shape.
> **Note:**
>
> > **Note:**
> >
> > Note
>
> The property `sh:condition` is also used by SHACL Inference Rules [shacl12-inference-rules]
> to state the shapes that focus nodes need to conform to before a rule is executed on them.

The following example illustrates the use of `sh:condition` at a node shape that declares its own target.
The postal code is only required for addresses in the US.
> **Example:**
>
> Example 21: A conditional node shape with a target
>
> ex:USAddressShape
> a sh:NodeShape ;
> sh:targetClass ex:Address ;
> sh:condition [
> sh:property [
> sh:path ex:country ;
> sh:hasValue "US" ;
> ] ;
> ] ;
> sh:property [
> sh:path ex:postalCode ;
> sh:minCount 1 ;
> sh:message "Postal code is required for US addresses." ;
> ] .
>
> ex:ValidUSAddress
> a ex:Address ;
> ex:country "US" ;
> ex:postalCode "12345" .
>
> ex:InvalidUSAddress a ex:Address ;
> ex:country "US" .
>
> ex:OtherAddress # Does not meet the condition, so the postal code is not required
> a ex:Address ;
> ex:country "DE" .

Conditions can also be used at shapes that are nested within other shapes.
In the following example, the condition is stated at a property shape and applies to
each address that is a value of `ex:address`, because those addresses are the focus nodes
of that property shape.
> **Example:**
>
> Example 22: A conditional property shape nested in another shape
>
> ex:LocalBusinessShape
> a sh:NodeShape ;
> sh:targetClass ex:LocalBusiness ;
> sh:property [
> sh:path ex:address ;
> sh:minCount 1 ;
> sh:node [
> a sh:NodeShape ;
> sh:property [
> sh:condition [
> sh:property [
> sh:path ex:country ;
> sh:hasValue "US" ;
> ] ;
> ] ;
> sh:path ex:postalCode ;
> sh:minCount 1 ;
> sh:message "Postal code is required for US addresses." ;
> ] ;
> ] ;
> ] .
>
> ex:ValidBusiness
> a ex:LocalBusiness ;
> ex:address [ ex:country "DE" ] ;
> ex:address [ ex:country "US" ; ex:postalCode "12345" ] .
>
> ex:InvalidBusiness a ex:LocalBusiness ;
> ex:address [ ex:country "US" ] .

The same can be expressed with a conditional node shape, which is useful if the condition applies to
multiple constraints:
> **Example:**
>
> Example 23: A conditional node shape nested in another shape
>
> ex:LocalBusinessShape
> a sh:NodeShape ;
> sh:targetClass ex:LocalBusiness ;
> sh:property [
> sh:path ex:address ;
> sh:minCount 1 ;
> sh:node [
> sh:condition [
> sh:property [
> sh:path ex:country ;
> sh:hasValue "US" ;
> ] ;
> ] ;
> sh:property [
> sh:path ex:postalCode ;
> sh:minCount 1 ;
> ] ;
> sh:property [
> sh:path ex:state ;
> sh:minCount 1 ;
> ] ;
> ] ;
> ] .

#### 3.2 Node Shapes

A *node shape* is a shape in the shapes graph that
is not the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of a [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) with `sh:path` as its [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate).
It is recommended, but not required, for a node shape to be declared as a SHACL instance of `sh:NodeShape`. SHACL instances of `sh:NodeShape` cannot have a value for the property `sh:path`.

Informally, node shapes specify constraints that need to be met with respect to focus nodes.
In contrast to property shapes they primarily apply to the focus node itself, not to its property values.

#### 3.3 Property Shapes

A *property shape* is a shape in the shapes graph that is the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of a [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) that has `sh:path` as its [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate). A shape has at most one value for `sh:path`. The value of `sh:path` in a property shape is a well-formed SHACL property path.

It is recommended, but not required, for a property shape to be declared as a SHACL instance of `sh:PropertyShape`. SHACL instances of `sh:PropertyShape` have one value for the property `sh:path`.

A property shape has at most one value for the property `sh:values` and this value is a well-formed node expression. A property shape has at most one value for the property `sh:defaultValue` and this value is a well-formed node expression. A property shape can only have values for `sh:values` and/or `sh:defaultValue` when its value for `sh:path` is a Predicate Path (§4.1).

Informally, property shapes specify constraints that need to be met with respect to the [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) that can be reached from the focus node by following the property or other SHACL property path specified using `sh:path`,
together with the nodes produced by evaluating the node expression specified using `sh:values`.
If there are no such nodes, the node expression specified using `sh:defaultValue` is evaluated instead.
See 6.9.4.2 Value Nodes of Property Shapes (§6.9.4.2) for the exact definition.

Note that SHACL Core only defines constant node expressions ([IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) and [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal)),
so that in SHACL Core, `sh:values` and `sh:defaultValue` can only produce constant values.
Extensions such as [shacl12-node-expr] and [shacl12-sparql] define further kinds of node expressions.

Note that the definitions of well-formed property shapes and node shapes make these two sets of nodes disjoint.

The following example illustrates some syntax variations of property shapes.
> **Example:**
>
> Example 24: Some syntax variations of property shapes
>
> ex:ExampleNodeShapeWithPropertyShapes
> a sh:NodeShape ;
> sh:property [ # Example "inline" property shape as blank node
> sh:path ex:email ;
> sh:name "e-mail"@en ;
> sh:description "We need at least one email value"@en ;
> sh:minCount 1 ;
> ] ;
> sh:property ex:ExampleNodeShapeWithPropertyShapes-knows-email ;
> .
> ex:ExampleNodeShapeWithPropertyShapes-knows-email
> a sh:PropertyShape ;
> sh:path (ex:knows ex:email) ;
> sh:name "Friend's e-mail"@en ;
> sh:description "We need at least one email for everyone you know"@en ;
> sh:minCount 1 ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:ExampleNodeShapeWithPropertyShapes",
> 			"@type": "sh:NodeShape",
> 			"sh:property": [
> 				{
> 					"sh:description": {
> 						"@language": "en",
> 						"@value": "We need at least one email value"
> 					},
> 					"sh:minCount": {
> 						"@type": "xsd:integer",
> 						"@value": "1"
> 					},
> 					"sh:name": {
> 						"@language": "en",
> 						"@value": "e-mail"
> 					},
> 					"sh:path": {
> 						"@id": "ex:email"
> 					}
> 				},
> 				{
> 					"@id": "ex:ExampleNodeShapeWithPropertyShapes-knows-email"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:ExampleNodeShapeWithPropertyShapes-knows-email",
> 			"@type": "sh:PropertyShape",
> 			"sh:description": {
> 				"@language": "en",
> 				"@value": "We need at least one email for everyone you know"
> 			},
> 			"sh:minCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:name": {
> 				"@language": "en",
> 				"@value": "Friend's e-mail"
> 			},
> 			"sh:path": {
> 				"@list": [
> 					{
> 						"@id": "ex:knows"
> 					},
> 					{
> 						"@id": "ex:email"
> 					}
> 				]
> 			}
> 		}
> 	]
> }
> ```

### 4. SHACL Property Paths

Property paths can be used at `sh:path` (§3.3) to derive the value nodes of a property shape.

SHACL includes RDF terms to represent the following subset of SPARQL property paths: `PredicatePath`, `InversePath`, `SequencePath`, `AlternativePath`, `ZeroOrMorePath`, `OneOrMorePath` and `ZeroOrOnePath`.

The following sub-sections provide syntax rules of well-formed SHACL property paths together with mapping rules to [SPARQL 1.2 property paths](https://www.w3.org/TR/sparql12-query/#pp-language).
These rules define the *path mapping* `path(p,G)` in an RDF graph `G` of an RDF term `p` that is a SHACL property path in `G`.
Two SHACL property paths are considered *equivalent paths* when they map to the exact same SPARQL property paths.
A *complex path* is a SHACL property path that is not an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri), i.e., any SHACL property path other than a predicate path.

A node in an RDF graph is a well-formed *SHACL property path* `p` if it satisfies exactly one of the syntax rules in the following sub-sections. A node `p` is not a well-formed SHACL property path if `p` is a blank node and any path mappings of `p` directly or transitively reference `p`.

The following example illustrates some valid SHACL property paths, together with their SPARQL 1.2 equivalents.
> **Example:**
>
> Example 25: Some valid property path expressions and their SPARQL 1.2 equivalents
>
> \# SPARQL Property path: ex:parent
> ex:SomeClass-predicateExample
> sh:path ex:parent .
>
> # SPARQL Property path: ^ex:parent
> ex:SomeClass-inversePathExample
> sh:path [
> sh:inversePath ex:parent
> ] .
>
> # SPARQL Property path: ex:parent/ex:firstName
> ex:SomeClass-sequencePathExample
> sh:path (
> ex:parent
> ex:firstName
> ) .
>
> # SPARQL Property path: rdf:type/rdfs:subClassOf*
> ex:SomeClass-complexPathExample
> sh:path (
> rdf:type
> [ sh:zeroOrMorePath rdfs:subClassOf ]
> ) .
>
> # SPARQL Property path: ex:father|ex:mother
> ex:SomeClass-alternativePathExample
> sh:path [
> sh:alternativePath ( ex:father ex:mother )
> ] .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:SomeClass-alternativePathExample",
> 			"sh:path": {
> 				"sh:alternativePath": {
> 					"@list": [
> 						{
> 							"@id": "ex:father"
> 						},
> 						{
> 							"@id": "ex:mother"
> 						}
> 					]
> 				}
> 			}
> 		},
> 		{
> 			"@id": "ex:SomeClass-complexPathExample",
> 			"sh:path": {
> 				"@list": [
> 					{
> 						"@id": "rdf:type"
> 					},
> 					{
> 						"sh:zeroOrMorePath": {
> 							"@id": "rdfs:subClassOf"
> 						}
> 					}
> 				]
> 			}
> 		},
> 		{
> 			"@id": "ex:SomeClass-inversePathExample",
> 			"sh:path": {
> 				"sh:inversePath": {
> 					"@id": "ex:parent"
> 				}
> 			}
> 		},
> 		{
> 			"@id": "ex:SomeClass-predicateExample",
> 			"sh:path": {
> 				"@id": "ex:parent"
> 			}
> 		},
> 		{
> 			"@id": "ex:SomeClass-sequencePathExample",
> 			"sh:path": {
> 				"@list": [
> 					{
> 						"@id": "ex:parent"
> 					},
> 					{
> 						"@id": "ex:firstName"
> 					}
> 				]
> 			}
> 		}
> 	]
> }
> ```

#### 4.1 Predicate Paths

A *predicate path* is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).

If `p` is a predicate path, then `path(p,G)` is
a SPARQL `PredicatePath` with `p` as `iri`.

#### 4.2 Sequence Paths

A *sequence path* is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is a SHACL list with at least two members and each member is a well-formed SHACL property path.

If `p` is a sequence path in `G` with list members `v1`, `v2`, ..., `vn`,
then `path(p,G)` is a SPARQL `SequencePath` of `path(v1,G)` as `elt1`, and the results of the path mapping of the list node of `v2` as `elt2`.

Informal note: the [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) in such a SHACL list should not have values for
other properties beside `rdf:first` and `rdf:rest`.

#### 4.3 Alternative Paths

An *alternative path* is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is the subject of exactly one triple in `G`.
This triple has `sh:alternativePath` as predicate, `L` as object,
and `L` is a SHACL list with at least two members and each member of `L` is a well-formed SHACL property path.

If `p` is an alternative path in `G`,
then, for the members of its SHACL list `L`: `v1`, `v2`, ..., `vn`, `path(p,G)` is a SPARQL `AlternativePath` with `path(v1,G)` as `elt1` followed by an `AlternativePath` for `v2` as `elt2`, ..., up to `path(vn,G)`.

#### 4.4 Inverse Paths

An *inverse path* is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of exactly one [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) in `G`.
This triple has `sh:inversePath` as predicate, and the [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) `v` is a well-formed SHACL property path.

If `p` is an inverse path in `G`, then `path(p,G)` is a
SPARQL `InversePath` with `path(v,G)` as its `elt`.

#### 4.5 Zero-Or-More Paths

A *zero-or-more path* is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of exactly one [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) in `G`.
This triple has `sh:zeroOrMorePath` as [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate), and the [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) `v` is a well-formed SHACL property path.

If `p` is a zero-or-more path in `G`, then `path(p,G)` is a
SPARQL `ZeroOrMorePath` with `path(v,G)` as its `elt`.

#### 4.6 One-Or-More Paths

A *one-or-more path* is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of exactly one [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) in `G`.
This triple has `sh:oneOrMorePath` as [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate), and the [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) `v` is a well-formed SHACL property path.

If `p` is a one-or-more path in `G`, then `path(p,G)` is a
SPARQL `OneOrMorePath` with `path(v,G)` as its `elt`.

#### 4.7 Zero-Or-One Paths

A *zero-or-one path* is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of exactly one [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) in `G`.
This triple has `sh:zeroOrOnePath` as [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate), and the [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) `v` is a well-formed SHACL property path.

If `p` is a zero-or-one path in `G`, then `path(p,G)` is a
SPARQL `ZeroOrOnePath` with `path(v,G)` as its `elt`.

### 5. Node Expressions

This section introduces the concept of node expressions.
SHACL Core supports node expressions in the following features:

- At `sh:values` and `sh:defaultValue` (§3.3) to derive the value nodes of a property shape.
- At `sh:targetNode` (§3.1.3.1) to dynamically compute the targets of a shape.
- At `sh:deactivated` (§3.1.6) to deactivate certain shapes under specific conditions.

Readers who are only interested in SHACL Core can typically skip this section.
Given that Core only supports constant IRIs and literals as node expressions, the use cases of node expressions
are identical to traditional use of SHACL Core.

TEXTUAL DEFINITION

A *node expression* is a [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) that follows the syntax rules of exactly one *node expression function*.
Each node expression function has an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) as its *function name*.

EVALUATION OF NODE EXPRESSIONS

The *evaluation* of a node expression is defined as a function `evalExpr(expr, focusGraph, focusNode, scope) -> outputNodes` where

- `expr` is a node expression in a shapes graph.
  During evaluation, the engine can access [triples](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) related to `expr` in the shapes graph.
- `focusGraph` is a [graph](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-graph), called the *focus graph*. This is the default query graph for the evaluation of the node expression.
- `focusNode` is a [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node), called the *input focus node*. This variable may have no value.
- `scope` is a map from (key) [terms](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-term) to individual (value) [terms](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-term).
  The empty map is written as `{}`.

The result of the evaluation of a node expression is a list of [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) (possibly empty and with duplicates) called the *output nodes*.
The evaluation may also result in an *evaluation failure*.

The SHACL Core specification defines only the node expression functions of the next two subsections.
[shacl12-node-expr] provides more background on the general design of node expressions and includes a comprehensive
library of node expression functions.
Other specifications such as [shacl12-sparql] introduce additional functions, using [blank nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node).
Therefore node expressions serve as an extension point of SHACL.

#### 5.1 IRI Expressions

A node expression that is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) is called an *IRI expression* with the function name `sh:IRIExpression`.

A node in an RDF graph is a well-formed IRI expression if it is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).

EVALUATION OF IRI EXPRESSIONS

The output nodes of an IRI expression are the list consisting of exactly the node expression itself:

`evalExpr(expr, focusGraph, focusNode, scope) -> [expr]`

#### 5.2 Literal Expressions

A node expression that is a [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) is called a *literal expression* with the function name `sh:LiteralExpression`.

A node in an RDF graph is a well-formed literal expression if it is a [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal).

EVALUATION OF LITERAL EXPRESSIONS

The output nodes of a literal expression are the list consisting of exactly the node expression itself:

`evalExpr(expr, focusGraph, focusNode, scope) -> [expr]`

### 6. Validation and Graphs

Validation takes a data graph and a shapes graph as input and produces
a validation report containing the results of the validation. Conformance checking is a simplified version of validation, producing a boolean result.
A system that is capable of performing validation is called a *processor*,
and the verb *processing* is sometimes used to refer to the validation process.

SHACL defines an RDF Validation Report Vocabulary that can be used by processors that produce validation reports as RDF results graphs.
This specification uses the SHACL results vocabulary for the normative definitions of the validators associated with the constraint components.
Only SHACL implementations that can produce all the mandatory properties of the Validation Report Vocabulary are standards-compliant.

#### 6.1 Shapes Graph

A *shapes graph* is an [RDF graph](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-graph) in the role of providing shapes and related information
to a SHACL validation process so that a data graph can be validated against the shapes.

The `sh:ShapesGraph` class *MAY* be used as an `rdf:type` of the [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) of a graph that is acting in the role of a shapes graph.
The graph type classes (such as `sh:DataGraph` and `sh:ShapesGraph`)
represent roles that are not mutually exclusive; a single graph *MAY* be typed with more than one of these classes.

The shapes graph for a given validation may be the result of combining multiple shapes graphs,
for example through `owl:imports` or `sh:shapesGraph`.
However it is constructed, the shapes graph used for validation *MUST* remain fixed during the validation process.
See 6.7 Validation (§6.7) for further details.

*The remainder of this section is non-normative.*

Shapes graphs can be reusable validation modules that can be cross-referenced with the predicate [`owl:imports`](https://www.w3.org/TR/owl2-syntax/#Imports).
As a pre-validation step, SHACL processors should extend the originally provided shapes graph by transitively following and importing all referenced shapes graphs through the [`owl:imports`](https://www.w3.org/TR/owl2-syntax/#Imports) predicate.
When resolving an imported IRI, if the retrieved graph contains a triple with the imported IRI as the object of [`owl:versionIRI`](https://www.w3.org/TR/owl2-syntax/#Ontology_IRI_and_Version_IRI),
the processor should treat the subject of that triple as the shapes graph IRI of the imported graph
for the purpose of following further `owl:imports` statements.
Formally, processors should use the property path `^owl:versionIRI?/owl:imports` iteratively
to resolve imports, so that version IRIs can be used to import versioned shapes graphs.

In the following example, the shapes graph imports `<http://example.com/shapes/company/v2>`.
When the processor retrieves the graph at that IRI,
it finds that IRI declared as the `owl:versionIRI` of `<http://example.com/shapes/company>`.
The processor then uses `<http://example.com/shapes/company>` to identify that graph
when following further `owl:imports` statements, in this case importing `<http://example.com/shapes/base>`.
> **Example:**
>
> Example 26: Importing a versioned shapes graph using owl:versionIRI
>
> \# Shapes graph that imports a versioned shapes module
> <http://example.com/shapes/myapp>
> owl:imports <http://example.com/shapes/company/v2> .
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:targetClass ex:Person ;
> sh:property [
> sh:path ex:worksFor ;
> sh:class ex:Company ;
> ] .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:PersonShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"sh:class": {
> 					"@id": "ex:Company"
> 				},
> 				"sh:path": {
> 					"@id": "ex:worksFor"
> 				}
> 			},
> 			"sh:targetClass": {
> 				"@id": "ex:Person"
> 			}
> 		},
> 		{
> 			"@id": "http://example.com/shapes/myapp",
> 			"owl:imports": {
> 				"@id": "http://example.com/shapes/company/v2"
> 			}
> 		}
> 	]
> }
> ```
>
> \# Graph retrieved from <http://example.com/shapes/company/v2>
> <http://example.com/shapes/company>
> owl:versionIRI <http://example.com/shapes/company/v2> ;
> owl:imports <http://example.com/shapes/base> .
>
> ex:CompanyShape
> a sh:NodeShape ;
> sh:targetClass ex:Company ;
> sh:property [
> sh:path ex:name ;
> sh:minCount 1 ;
> sh:datatype xsd:string ;
> ] .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:CompanyShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"sh:datatype": {
> 					"@id": "xsd:string"
> 				},
> 				"sh:minCount": {
> 					"@type": "xsd:integer",
> 					"@value": "1"
> 				},
> 				"sh:path": {
> 					"@id": "ex:name"
> 				}
> 			},
> 			"sh:targetClass": {
> 				"@id": "ex:Company"
> 			}
> 		},
> 		{
> 			"@id": "http://example.com/shapes/company",
> 			"owl:imports": {
> 				"@id": "http://example.com/shapes/base"
> 			},
> 			"owl:versionIRI": {
> 				"@id": "http://example.com/shapes/company/v2"
> 			}
> 		}
> 	]
> }
> ```

The resulting graph forms the immutable shapes graph for validation.
> **Note:**
>
> > **Note:**
> >
> > Note
>
> When using `owl:versionIRI` to import versioned shapes graphs, care should be taken to
> avoid importing incompatible versions. In particular, the import closure of a shapes graph *SHOULD NOT* contain two graphs that are different versions of the same series, or where one
> declares `owl:incompatibleWith` the other. Such a shapes graph is considered ill-formed. See the definition of well-formed shapes graphs for details.

In addition to shape declarations, the shapes graph may contain additional information for the SHACL processor such as `sh:entailment` statements.

#### 6.2 Data Graph

Any RDF graph can be a *data graph*.

The `sh:DataGraph` class *MAY* be used as an `rdf:type` of the [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) of a graph that is acting as a data graph.
The graph type classes (such as `sh:DataGraph` and `sh:ShapesGraph`)
represent roles that are not mutually exclusive; a single graph *MAY* be typed with more than one of these classes.
For example, a shapes graph *MAY* also play the role of a data graph when the shapes themselves will be validated.

*The remainder of this section is non-normative.*

A data graph is one of the inputs to the SHACL processor for validation.
SHACL processors treat it as a general RDF graph and makes no assumption about its nature.
For example, it can be an in-memory graph or a named graph from an RDF dataset or a SPARQL endpoint.

SHACL can be used with RDF graphs that are obtained by any means, e.g. from the file system, HTTP requests, or [RDF datasets](https://www.w3.org/TR/rdf12-concepts/#section-dataset).
SHACL makes no assumptions about whether a graph contains triples that are entailed from the graph under any RDF entailment regime.

The data graph is expected to include all the ontology axioms related to the data and especially all the `rdfs:subClassOf` triples in order for SHACL to correctly identify class targets and validate Core SHACL constraints.
> **Note:**
>
> > **Note:**
> >
> > Note
>
> `owl:imports` in the data graph is not enacted, in order to avoid uncontrolled increase of validation work. If you want to validate
> several related ontologies, pass all of them to the SHACL processor (together or one by one), do not rely on `owl:imports` links.
> **Note:**
>
> > **Note:**
> >
> > Note
>
> While SHACL does not enact `owl:imports` in the data graph, data graph maintainers should remain aware of applications that do rely
> on `owl:imports` behavior as an import directive. In particular, some applications may be syntactically reliant on the direct
> presence of `X a owl:Ontology .` such that `X owl:imports Y .` will process the `owl:imports` statement as a
> directive to load `Y`. See [OWL 2 Web Ontology Language Mapping to RDF Graphs, Section 3.1.1](https://www.w3.org/TR/owl2-mapping-to-rdf/#Resolving_Included_RDF_Graphs) for further detail. Hence, when using statements of the form `X a sh:DataGraph .`, `X a owl:Ontology .` should also be included.

#### 6.3 Results Graph

A *results graph* is an RDF graph that is the output of a validation.

A results graph *MUST* contain a validation report and *MAY* contain other elements defined in [SHACL 1.2 Profiling's vocabulary](https://www.w3.org/TR/shacl12-profiling/#vocabulary).
> **Note:**
>
> > **Note:**
> >
> > Note
>
> All the element of [SHACL 1.2 Profiling](https://www.w3.org/TR/shacl12-profiling/)'s vocabulary are contained within SHACL namespace so no additional
> RDF resources are needed for its elements beyond those already required for SHACL 1.2 Core.

#### 6.4 Graph for rdfs:subClassOf Triples

Some features of SHACL (such as 6.10.1.1 sh:class (§6.10.1.1), 3.1.3.2 Class-based Targets (sh:targetClass) (§3.1.3.2), and 3.1.3.3 Implicit Class Targets and sh:ShapeClass (§3.1.3.3)) rely on the notion
of SHACL type to determine whether a [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) is a SHACL instance of a given class.
By default, this is determined by looking up `rdfs:subClassOf` and `rdf:type` [triples](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) in the data graph.
However, this is insufficient in some cases, as `rdfs:subClassOf` triples are often stored as part
of the class and/or shape definitions and not the instance data.

SHACL processors *SHOULD* offer a parameter `subClassOfInShapesGraph` that, if set to `true`,
should alter the definition of SHACL Type so that the `rdfs:subClassOf` triples are queried
from the shapes graph in addition to the data graph.
The `rdf:type` triples are always expected to be in the data graph.

#### 6.5 Linking data graphs to shapes graphs (sh:shapesGraph)

A data graph can include triples used to suggest one or more graphs to a SHACL processor with the predicate `sh:shapesGraph`. Every value of `sh:shapesGraph` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) representing a graph that *SHOULD* be included into the shapes graph used to validate the data graph.
The value of `sh:shapesGraph` may be a value of [`owl:versionIRI`](https://www.w3.org/TR/owl2-syntax/#Ontology_IRI_and_Version_IRI),
so the same strategy of resolving a shapes graph IRI from a version IRI, described for Shapes Graphs (§6.1), applies here.

In the following example, a SHACL processor *SHOULD* use the union of `ex:graph-shapes1` and `ex:graph-shapes2` graphs (and their `owl:imports`) as the shapes graph when validating the given graph.
> **Example:**
>
> Example 27: Using sh:shapesGraph to link to shapes graphs from a data graph
>
> <http://example.com/myDataGraph>
> a sh:DataGraph ;
> sh:shapesGraph ex:graph-shapes1 ;
> sh:shapesGraph ex:graph-shapes2 .
>
> ```
> {
> 	"@id": "http://example.com/myDataGraph",
> 	"@type": "sh:DataGraph",
> 	"sh:shapesGraph": [
> 		{
> 			"@id": "ex:graph-shapes1"
> 		},
> 		{
> 			"@id": "ex:graph-shapes2"
> 		}
> 	]
> }
> ```

#### 6.6 Linking shapes graphs to data graphs (sh:dataGraph)

A shapes graph can include triples used to suggest one or more data graphs to a SHACL processor with the predicate `sh:dataGraph`. Every value of `sh:dataGraph` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) representing a graph that the shapes graph is intended to validate.
A SHACL processor *MAY* use these values to determine the data graph when none is provided explicitly.
Unlike for `sh:shapesGraph`, `owl:imports` statements in the graphs referenced by `sh:dataGraph` are not followed,
consistent with the treatment of `owl:imports` in data graphs (§6.2).

In the following example, the shapes graph states that it is intended to validate the data graph `ex:bridges-2026`.
> **Example:**
>
> Example 28: Using sh:dataGraph to link to a data graph from a shapes graph
>
> <http://example.com/myShapesGraph>
> a sh:ShapesGraph ;
> sh:dataGraph ex:bridges-2026 .
>
> ```
> {
> 	"@id": "http://example.com/myShapesGraph",
> 	"@type": "sh:ShapesGraph",
> 	"sh:dataGraph": {
> 		"@id": "ex:bridges-2026"
> 	}
> }
> ```

#### 6.7 Validation

*Validation* is a mapping from some input
to validation results, as defined in the following paragraphs.

*Validation of a data graph against a shapes graph:* Given a data graph and a shapes graph,
the validation results are the union of results of the validation of the data graph against all shapes in the shapes graph.

*Validation of a data graph against a shape:* Given a data graph and a shape in the shapes graph,
the validation results are the union of the results of the validation of all focus nodes that are in the target of the shape in the data graph.

*Validation of a focus node against a shape:* Given a focus node in the data graph and a shape in the shapes graph,
the validation results are the union of the results of the validation of the focus node against all constraints declared by the shape, unless the shape has been deactivated or the focus node does not meet the conditions of the shape,
in which cases the validation results are empty.

*Validation of a focus node against a constraint:* Given a focus node in the data graph and a constraint of kind `C` in the shapes graph,
the validation results are defined by the validators of the constraint component `C`.
These validators typically take as input the focus node, the specific values of the parameters of `C` of the constraint in the shapes graph, and the value nodes of the shape that declares the constraint.

During validation, the data graph and the shapes graph *MUST* remain immutable, i.e. both graphs at the end of the validation *MUST* be identical to the graph at the beginning of validation.
SHACL processors *MUST NOT* change the graphs that they use to construct the shapes graph or the data graph,
even if these graphs are part of an RDF store that allows changes to its stored graphs.
SHACL processors *MAY* store the graphs that they create, such as a graph containing validation results,
and this operation *MAY* change existing graphs in an RDF store, but not any of the graphs that were used to construct the shapes graph or the data graph.
SHACL processing is thus idempotent.

##### 6.7.1 Failures

Validation and conformance checking can result in a *failure*.
For example, a particular SHACL processor might allow recursive shapes but report a failure
if it detects a loop within the data.
Failures can also be reported due to resource exhaustion.
Failures are signalled through implementation-specific channels.

##### 6.7.2 Handling of Ill-formed Shapes Graphs

If the shapes graph contains ill-formed nodes, then the result of the validation process is *undefined*.
A SHACL processor *SHOULD* produce a failure in this case.
See also 6.9.1.4 Syntax Checking of Shapes Graph (sh:shapesGraphWellFormed) (§6.9.1.4).

##### 6.7.3 Handling of Recursive Shapes

The following properties are the so-called *shape-expecting constraint parameters* in SHACL Core:

- §6.10.7.2 sh:and
- §6.10.7.1 sh:not
- §6.10.7.3 sh:or
- §6.10.8.2 sh:property
- sh:qualifiedValueShape (§6.10.8.4)
- §6.10.8.1 sh:node
- §6.10.5.1 sh:memberShape
- sh:reifierShape (§6.10.8.5)
- §6.10.8.3 sh:someValue
- §6.10.7.4 sh:xone

The following properties are the so-called *list-taking constraint parameters* in SHACL Core:

- §6.10.7.2 sh:and
- sh:ignoredProperties (§6.10.9.1)
- §6.10.9.3 sh:in
- §6.10.4.5 sh:languageIn
- §6.10.7.3 sh:or
- §6.10.7.4 sh:xone

In addition, `sh:class`, `sh:datatype`, `sh:nodeKind`, `sh:rootClass` and `sh:uniqueValuesFor` are list-taking constraint parameters when their value is a SHACL list.

A shape `s1` in an RDF graph `G` *refers* to shape `s2` in `G` if it has `s2` as value for some non-list-taking,
shape-expecting parameter of some constraint component or `s2` as a member of
the value for some list-taking, shape-expecting parameter of some constraint component,
or if it has `s2` as value for `sh:targetWhere` or `sh:condition`.
A shape in an RDF graph `G` is a *recursive shape* in `G` if it is related to
itself by the transitive closure of the refers relationship in `G`.

The validation with recursive shapes is not defined in SHACL and is left to SHACL processor implementations.
For example, SHACL processors may support recursion scenarios or produce a failure when they detect recursion.

*The remainder of this section is non-normative.*

The recursion policy above has been selected to support a large variety of implementation strategies.
By leaving recursion undefined, implementations may choose to not support recursion so that they
can issue a static set of SPARQL queries (against SPARQL end points) without having to support cycles.
The Working Group is aware that other implementations may support recursion and that some shapes graphs may
rely on these specific characteristics.
The expectation is that future work, for example in W3C Community Groups, will lead to the definition
of specific dialects of SHACL where recursion is well-defined.

#### 6.8 Conformance Checking

A focus node *conforms* to a shape if and only if
the set of results of the validation of the focus node against the shape does not contain any validation results with a severity level of the set of disallowed levels and no failure has been reported by it.

The set of disallowed severity levels is determined by the validation process that the conformance checking is part of,
see 6.9.1.2 Conformance-Disallow Set (`sh:conformanceDisallows`) (§6.9.1.2).
The same set applies to the validation itself and to all conformance checks performed during it, including nested ones.
> **Note:**
>
> > **Note:**
> >
> > Note
>
> By default the set of disallowed severity levels includes `sh:Warning` and `sh:Info`.
> For example, a value node does not conform to the shape of `sh:node` if the validation against that shape
> produces a validation result with severity `sh:Warning`.

*Conformance checking* produces `true` if and only if a given focus node conforms to a given shape, and `false` otherwise.

Note that all shape-expecting constraint parameters of SHACL Core
rely on conformance checking, and so do the conditions of shapes.
In these cases, the validation results used to determine the outcome of conformance checking are
separated from those of the surrounding validation process and typically do not end up in the same validation report
(except perhaps as values of `sh:detail` (§6.9.2.6)).

##### 6.8.1 Conforms To Shapes Graph (sh:conformsToShapesGraph)

A data graph *MAY* use the property `sh:conformsToShapesGraph` to indicate that it conforms to a given shapes graph.
The value is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) identifying the shapes graph.
This property has `rdfs:domain sh:DataGraph` and `rdfs:range sh:ShapesGraph`.
> **Note:**
>
> > **Note:**
> >
> > Note
>
> See the [Conforms To Shapes Graph](https://www.w3.org/TR/shacl12-profiling/#prop-conformstoshapesgraph) section of SHACL 1.2 Profiling for further details on the use of this property.

#### 6.9 Validation Report

The *validation report* is the result of the validation process that reports the conformance and the set of all *validation results*.
The validation report is described with the SHACL *Validation Report Vocabulary* as defined in this section.
This vocabulary defines the RDF properties to represent structural information that may provide guidance on how to identify or fix violations in the data graph.

SHACL-compliant processors *MUST* be capable of returning a results graph containing a validation report with all required validation results described in this specification.
SHACL-compliant processors *MAY* support optional arguments that make it possible to limit the number of returned results.
This flexibility is for example needed in some large-scale dataset validation use cases.

The following graph represents an example of a validation report for the validation of a data graph that conforms to a shapes graph.
> **Example:**
>
> Example 29: Example of a validation report for a conforming data graph
>
> [ a sh:ValidationReport ;
> sh:conforms true ;
> sh:conformanceDisallows sh:Violation ;
> sh:result [
> a sh:ValidationResult ;
> sh:resultSeverity sh:Warning ;
> sh:focusNode ex:Bob ;
> sh:resultPath ex:age ;
> sh:value "twenty two"@en ;
> sh:resultMessage "ex:age expects a literal of datatype xsd:integer."@en ;
> sh:sourceConstraintComponent sh:DatatypeConstraintComponent ;
> sh:sourceShape ex:PersonShape-age ;
> ]
> ] .
>
> ```
> {
> 	"@type": "sh:ValidationReport",
> 	"sh:conformanceDisallows": {
> 		"@id": "sh:Violation"
> 	},
> 	"sh:conforms": {
> 		"@type": "xsd:boolean",
> 		"@value": "true"
> 	},
> 	"sh:result": {
> 		"@type": "sh:ValidationResult",
> 		"sh:focusNode": {
> 			"@id": "ex:Bob"
> 		},
> 		"sh:resultMessage": {
> 			"@language": "en",
> 			"@value": "ex:age expects a literal of datatype xsd:integer."
> 		},
> 		"sh:resultPath": {
> 			"@id": "ex:age"
> 		},
> 		"sh:resultSeverity": {
> 			"@id": "sh:Warning"
> 		},
> 		"sh:sourceConstraintComponent": {
> 			"@id": "sh:DatatypeConstraintComponent"
> 		},
> 		"sh:sourceShape": {
> 			"@id": "ex:PersonShape-age"
> 		},
> 		"sh:value": {
> 			"@language": "en",
> 			"@value": "twenty two"
> 		}
> 	}
> }
> ```

The following graph represents an example of a validation report for the validation of a data graph that does not conform to a shapes graph.
Note that the specific value of `sh:resultMessage` is not mandated by SHACL and considered implementation-specific.
> **Example:**
>
> Example 30: Example of a validation report for a non-conforming data graph
>
> [ a sh:ValidationReport ;
> sh:conforms false ;
> sh:conformanceDisallows sh:Violation ;
> sh:result [
> a sh:ValidationResult ;
> sh:resultSeverity sh:Violation ;
> sh:focusNode ex:Bob ;
> sh:resultPath ex:age ;
> sh:value "twenty two"@en ;
> sh:resultMessage "ex:age expects a literal of datatype xsd:integer."@en ;
> sh:sourceConstraintComponent sh:DatatypeConstraintComponent ;
> sh:sourceShape ex:PersonShape-age ;
> ]
> ] .
>
> ```
> {
> 	"@type": "sh:ValidationReport",
> 	"sh:conformanceDisallows": {
> 		"@id": "sh:Violation"
> 	},
> 	"sh:conforms": {
> 		"@type": "xsd:boolean",
> 		"@value": "false"
> 	},
> 	"sh:result": {
> 		"@type": "sh:ValidationResult",
> 		"sh:focusNode": {
> 			"@id": "ex:Bob"
> 		},
> 		"sh:resultMessage": {
> 			"@language": "en",
> 			"@value": "ex:age expects a literal of datatype xsd:integer."
> 		},
> 		"sh:resultPath": {
> 			"@id": "ex:age"
> 		},
> 		"sh:resultSeverity": {
> 			"@id": "sh:Violation"
> 		},
> 		"sh:sourceConstraintComponent": {
> 			"@id": "sh:DatatypeConstraintComponent"
> 		},
> 		"sh:sourceShape": {
> 			"@id": "ex:PersonShape-age"
> 		},
> 		"sh:value": {
> 			"@language": "en",
> 			"@value": "twenty two"
> 		}
> 	}
> }
> ```

A validation report *MAY* optionally provide information on shape assignments to focus nodes.
The following graph represents an example of a validation report for the validation of a data graph that provides shape assignment information.
> **Example:**
>
> Example 31: Example of a validation report providing shape assignment information
>
> [ a sh:ValidationReport ;
> sh:conforms true ;
> sh:nodeAssignmentCount 1 ;
> sh:assignment [
> a sh:ShapeAssignment ;
> sh:focusNode ex:Bob ;
> sh:sourceShape ex:PersonShape-age ;
> ]
> ] .

SHACL-compliant processors *MAY* be capable of returning a results graph containing a validation report linked to additional items described in [SHACL 1.2 Profiling's vocabulary](https://www.w3.org/TR/shacl12-profiling/#vocabulary).

##### 6.9.1 Validation Report (sh:ValidationReport)

The result of a validation process is an RDF graph with exactly one SHACL instance of `sh:ValidationReport`.
> **Note:**
>
> > **Note:**
> >
> > Note
>
> See the [Validation Report](https://www.w3.org/TR/shacl12-profiling/#cls-validationreport) section of SHACL 1.2 Profiling for further details of expanded results of validation that contain a instance of `sh:ValidationReport` and details of the inputs to validation and validation system details.

###### 6.9.1.1 Conforms (sh:conforms)

Each SHACL instance of `sh:ValidationReport` in the results graph has exactly one value for the property `sh:conforms` and the value is of datatype `xsd:boolean`.
It represents the outcome of the conformance checking.

###### 6.9.1.2 Conformance-Disallow Set (`sh:conformanceDisallows`)

Each validation process uses a set of disallowed severity levels, the conformance-disallow set.
The default set consists of `sh:Violation`, `sh:Warning`, and `sh:Info`.
A validation engine *MAY* provide mechanisms to customize this set.

Each SHACL instance of `sh:ValidationReport` in the results graph *MAY* have one or more values
for the property `sh:conformanceDisallows`. All values of `sh:conformanceDisallows` *MUST* be IRIs.
If the validation process has used a set other than the default set, then the values of `sh:conformanceDisallows` *MUST* be exactly the members of that set.
If there are no values for `sh:conformanceDisallows`, then the default set has been used.

Presence of any `sh:ValidationResult` with a severity level in the set of
disallowed severity levels *MUST* result in a `sh:conforms` value
of `false` on the associated `sh:ValidationReport` instance.

###### 6.9.1.3 Result (sh:result)

For every validation result that is produced by a validation process
(except those mentioned in the context of conformance checking),
the SHACL instance of `sh:ValidationReport` in the results graph has a value for the property `sh:result`.
Each value of `sh:result` is a SHACL instance of the class `sh:ValidationResult`.

###### 6.9.1.4 Syntax Checking of Shapes Graph (sh:shapesGraphWellFormed)

SHACL validation engines are not strictly required to check whether the shapes graph is well-formed.
Implementations that do perform such checks (e.g., when the shapes graph is installed in the system,
or before or during the validation) *SHOULD* use the property `sh:shapesGraphWellFormed` to inform the
consumer of the validation report about this fact.
If a SHACL instance of `sh:ValidationReport` in the results graph has `true` as the value for `sh:shapesGraphWellFormed` then the processor was certain that the shapes graph that was used for the validation process is well-formed.

###### 6.9.1.5 Used Data Graph (sh:usedDataGraph)

A SHACL instance of `sh:ValidationReport` in the results graph *MAY* have a value for the property `sh:usedDataGraph`.
The value is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) that identifies the data graph that was validated by the processor to produce the report.
The version IRI of a data graph *MAY* also be used as a value for this property.

###### 6.9.1.6 Used Shapes Graph (sh:usedShapesGraph)

A SHACL instance of `sh:ValidationReport` in the results graph *MAY* have a value for the property `sh:usedShapesGraph`.
The value is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) that identifies the shapes graph that was used by the processor during the validation process.
The version IRI of a shapes graph *MAY* also be used as a value for this property.

###### 6.9.1.7 Used Configuration (sh:usedConfiguration)

A SHACL instance of `sh:ValidationReport` in the results graph *MAY* have a value for the property `sh:usedConfiguration`.
The value is an instance of `sh:ProcessorConfiguration` describing the state and settings of the processor that produced the report.
SHACL processors *MUST NOT* alter their validation behavior based on the contents of a `sh:ProcessorConfiguration` instance.

###### 6.9.1.8 Processor Configuration (sh:ProcessorConfiguration)

`sh:ProcessorConfiguration` is the class of processor configurations.
Instances of this class describe the state and settings of a SHACL processor at the time it produced a validation report.
The properties of `sh:ProcessorConfiguration` instances are not defined by this specification.
> **Note:**
>
> > **Note:**
> >
> > Note
>
> Implementations are free to define whatever properties they need on instances of this class, such as processor name, processor version,
> maximum recursion depth, or other runtime parameters.

###### 6.9.1.9 Node Assignment Count (sh:nodeAssignmentCount)

A validation report *MAY* contain one value for the property `sh:nodeAssignmentCount`.
The value *MUST* be equal to the total number of shape assignments of a shape to a focus node declared or produced by a target declaration (§3.1.3).

For example, target declarations of `sh:targetNode` (§3.1.3.1) directly specify the target nodes,
whereas the target nodes of a `sh:targetClass` (§3.1.3.2) target declaration are the SHACL instances of the specified class.

###### 6.9.1.10 Assignment (sh:assignment)

A validation report *MAY* contain values for the property `sh:assignment`.
If it does, it *MUST* provide one value for every pair of shape and focus node declared or produced by a target declaration (§3.1.3).
Each value of `sh:assignment` is a SHACL instance of the class `sh:ShapeAssignment`.

##### 6.9.2 Validation Result (sh:ValidationResult)

SHACL defines `sh:ValidationResult` as a subclass of `sh:AbstractResult` to report individual SHACL validation results.
SHACL implementations may use other SHACL subclasses of `sh:AbstractResult`, for example,
to report successfully completed constraint checks or accumulated results.

All the properties described in the remaining sub-sections of this section can be specified in a `sh:ValidationResult`.
The properties `sh:focusNode`, `sh:resultSeverity` and `sh:sourceConstraintComponent` are the only properties that are mandatory for all validation results.

###### 6.9.2.1 Focus node (sh:focusNode)

Each validation result has exactly one value for the property `sh:focusNode` that is equal to the focus node that has caused the result.
This is the focus node that was validated when the validation result was produced.

###### 6.9.2.2 Path (sh:resultPath)

Validation results may have a value for the property `sh:resultPath` pointing at a well-formed SHACL property path.
For results produced by a property shape, this SHACL property path is equivalent to the value of `sh:path` of the shape,
unless stated otherwise.
If the `sh:path` `p` is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node), then the `sh:resultPath` is a deep copy of `p` in the results graph.

###### 6.9.2.3 Value (sh:value)

Validation results may include, as a value of the property `sh:value`,
at most one RDF term that has caused the result.
The textual definitions of the validators of the SHACL Core components specify how this
value is constructed - often they are the value nodes that have violated a constraint.

###### 6.9.2.4 Source (sh:sourceShape)

Validation results may include, as the only value of the property `sh:sourceShape`,
the shape that the given `sh:focusNode` was validated against.

###### 6.9.2.5 Constraint Component (sh:sourceConstraintComponent)

Validation results have exactly one value for the property `sh:sourceConstraintComponent` and this value is the [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) of the constraint component that caused the result.
For example, results produced due to a violation of a constraint based on a value of `sh:minCount` would have the source constraint component `sh:MinCountConstraintComponent`.

###### 6.9.2.6 Details (sh:detail)

The property `sh:detail` may link a (parent) result with one or more SHACL instances of `sh:AbstractResult` that can provide further details about the cause of the (parent) result.
Depending on the capabilities of the SHACL processor, this may for example include violations of
constraints that have been evaluated as part of conformance checking via `sh:node`.

###### 6.9.2.7 Message (sh:resultMessage)

Validation results may have values for the property `sh:resultMessage`,
for example to communicate additional textual details to humans.
While `sh:resultMessage` may have multiple values, there should not be two values with the same language tag.
These values are produced by a validation engine based on the values of `sh:message` of the constraints
in the shapes graph, see Declaring Messages for a Shape (§3.1.5).
Messages declared using reification have precedence over those declared at the surrounding shape.
In cases where a constraint does not have any values for `sh:message` in the shapes graph the
SHACL processor *MAY* automatically generate other values for `sh:resultMessage`.

###### 6.9.2.8 Severity (sh:resultSeverity)

Each validation result has exactly one value for the property `sh:resultSeverity`, and this value is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).
The value is determined by the following rules (in order):

1. the value of `sh:severity` (§3.1.4) at a [reifier](https://www.w3.org/TR/rdf12-concepts/#dfn-reifier) of any of the [triples](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) containing the parameters of the constraint that caused the result
2. the value of `sh:severity` (§3.1.4) of the shape in the shapes graph that caused the result
3. defaulting to `sh:Violation` if no `sh:severity` has been specified for the shape or constraint.

##### 6.9.3 Validation Details (sh:ShapeAssignment)

SHACL defines `sh:ShapeAssignment` to report individual assigmments of a focus node to a shape.
Each instance of `sh:ShapeAssignment` *MUST* have exactly one value for the property `sh:focusNode` and exactly one value for the property `sh:sourceShape`. `sh:ShapeAssignment` is disjoint with `sh:ValidationResult`.

###### 6.9.3.1 Incomplete Data

A data graph may intentionally contain only part of the information about some of its [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node),
for example when it links to "external" resources that are outside of the domain of interest,
or to nodes whose remaining [triples](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) have not yet been entered but are expected to be entered later.
SHACL defines two properties that can be used in the data graph to declare such nodes as incomplete:

- `sh:incomplete` states whether the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) is incomplete (`true`) or complete (`false`). The values of `sh:incomplete` are [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) with datatype `xsd:boolean`.
- `sh:incompleteURIStart` with the value `true` declares that all nodes with an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) that starts with the IRI
  of the subject are incomplete (except the subject itself), unless stated otherwise via `sh:incomplete false`. The values of `sh:incompleteURIStart` are [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) with datatype `xsd:boolean`. The [subjects](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of [triples](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) with predicate `sh:incompleteURIStart` are [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).

The *incompleteness values* of a [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) `n` are the values of `sh:incomplete` for `n` in the data graph, together with the value nodes for `n` as focus node of each property shape `p` in the shapes graph that has `sh:incomplete` as its value for `sh:path`,
where `n` is in the target of the shape `p` or in the target of the shape of a shape that has `p` as a value for `sh:property`.
This makes it possible to declare [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) as incomplete in the shapes graph, using `sh:values` or `sh:defaultValue` (see 6.9.4.2 Value Nodes of Property Shapes (§6.9.4.2)).

A [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) `n` is *incomplete* if `false` is not among the incompleteness values of `n` and at least one of the following conditions is met:

1. `true` is among the incompleteness values of `n`.
2. `n` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) that starts with, but is not equal to, the [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) of any [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) that has `true` as its only value of `sh:incompleteURIStart` in the data graph.

In particular, a [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) that has both `true` and `false` among its incompleteness values is *not* incomplete.

[Literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) are never incomplete.

The presence of incomplete nodes does *not* modify the validation results,
including the value of `sh:conforms` in the validation report.

*The remainder of this section is non-normative.*

SHACL-based tools *MAY* use the incomplete data triples to change the *presentation* of
validation results that are caused by incomplete data.
In particular, a tool *MAY*:

- Visually hide or downgrade violations of `sh:minCount` for incomplete focus nodes
- Visually hide violations of `sh:class` for incomplete value nodes

The above list is not exhaustive.
Other examples include `sh:node` and `sh:qualifiedMinCount`.

In the following example, `ex:Bob` is declared as incomplete using `sh:incomplete`,
because his email address has not been entered yet.
Both `ex:Bob` and `ex:Carla` violate the `sh:minCount` constraint, but a tool may elect to hide the violation for `ex:Bob` while the one for `ex:Carla` gets rendered normally.
> **Example:**
>
> Example 32: Example of the use of sh:incomplete
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:targetClass ex:Person ;
> sh:property [
> sh:path ex:email ;
> sh:minCount 1 ;
> ] .
>
> ```
> {
> 	"@id": "ex:PersonShape",
> 	"@type": "sh:NodeShape",
> 	"sh:property": {
> 		"sh:minCount": {
> 			"@type": "xsd:integer",
> 			"@value": "1"
> 		},
> 		"sh:path": {
> 			"@id": "ex:email"
> 		}
> 	},
> 	"sh:targetClass": {
> 		"@id": "ex:Person"
> 	}
> }
> ```
>
> ex:Alice
> a ex:Person ;
> ex:email "alice@example.org" .
>
> ex:Bob a ex:Person ;
> sh:incomplete true .
>
> ex:Carla a ex:Person .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"@type": "ex:Person",
> 			"ex:email": "alice@example.org"
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"@type": "ex:Person",
> 			"sh:incomplete": {
> 				"@type": "xsd:boolean",
> 				"@value": "true"
> 			}
> 		},
> 		{
> 			"@id": "ex:Carla",
> 			"@type": "ex:Person"
> 		}
> 	]
> }
> ```

In the following example, the data graph links to companies that are described in another graph.
It uses `sh:incompleteURIStart` to declare all [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) of these companies as incomplete,
so that the missing `rdf:type` [triples](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) are not necessarily displayed as `sh:class` violations
to an end user.
The violation for `ex:Alice` may therefore be hidden.
The violation for `ex:Bob` is displayed normally, because his employer has been declared as complete using `sh:incomplete false`. `ex:Carla` conforms, because her employer is stated to be an `ex:Company`.
> **Example:**
>
> Example 33: Example of the use of sh:incompleteURIStart
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:targetClass ex:Person ;
> sh:property [
> sh:path ex:worksFor ;
> sh:class ex:Company ;
> ] .
>
> ```
> {
> 	"@id": "ex:PersonShape",
> 	"@type": "sh:NodeShape",
> 	"sh:property": {
> 		"sh:class": {
> 			"@id": "ex:Company"
> 		},
> 		"sh:path": {
> 			"@id": "ex:worksFor"
> 		}
> 	},
> 	"sh:targetClass": {
> 		"@id": "ex:Person"
> 	}
> }
> ```
>
> @prefix comp: <http://example.org/companies/> .
>
> comp: sh:incompleteURIStart true .
>
> ex:Alice a ex:Person ;
> ex:worksFor comp:ACME .
>
> ex:Bob a ex:Person ;
> ex:worksFor comp:Globex .
>
> comp:Globex
> sh:incomplete false .
>
> ex:Carla
> a ex:Person ;
> ex:worksFor comp:Initech .
>
> comp:Initech
> a ex:Company .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"@type": "ex:Person",
> 			"ex:worksFor": {
> 				"@id": "http://example.org/companies/ACME"
> 			}
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"@type": "ex:Person",
> 			"ex:worksFor": {
> 				"@id": "http://example.org/companies/Globex"
> 			}
> 		},
> 		{
> 			"@id": "ex:Carla",
> 			"@type": "ex:Person",
> 			"ex:worksFor": {
> 				"@id": "http://example.org/companies/Initech"
> 			}
> 		},
> 		{
> 			"@id": "http://example.org/companies/",
> 			"sh:incompleteURIStart": {
> 				"@type": "xsd:boolean",
> 				"@value": "true"
> 			}
> 		},
> 		{
> 			"@id": "http://example.org/companies/Globex",
> 			"sh:incomplete": {
> 				"@type": "xsd:boolean",
> 				"@value": "false"
> 			}
> 		},
> 		{
> 			"@id": "http://example.org/companies/Initech",
> 			"@type": "ex:Company"
> 		}
> 	]
> }
> ```
> **Note:**
>
> > **Note:**
> >
> > Note
>
> The subject of `sh:incompleteURIStart` itself is *not* included in the set of incomplete IRIs.
> **Note:**
>
> > **Note:**
> >
> > Note
>
> The IRIs are compared as strings, so that for example a subject `<http://example.org/comp>` would also apply to `<http://example.org/company/X>`.
> It is therefore recommended to use subjects that end with a separator such as `/` or `#`, like a namespace.

In the following example, the shapes graph declares all persons with the status `ex:WorkInProgress` as incomplete.
The property shape with `sh:path sh:incomplete` has no constraints, but its `sh:values` produces the value node `true` for each focus node of `ex:WorkInProgressShape`, which makes `true` one of its incompleteness values.
Both `ex:Dave` and `ex:Erin` violate the `sh:minCount` constraint, but a tool may elect to hide the violation for `ex:Dave`.
> **Example:**
>
> Example 34: Example of declaring incomplete nodes in the shapes graph
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:targetClass ex:Person ;
> sh:property [
> sh:path ex:email ;
> sh:minCount 1 ;
> ] .
>
> ex:WorkInProgressShape
> a sh:NodeShape ;
> sh:targetWhere [
> sh:path ex:status ;
> sh:hasValue ex:WorkInProgress ;
> ] ;
> sh:property [
> sh:path sh:incomplete ;
> sh:values true ;
> ] .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:PersonShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"sh:minCount": {
> 					"@type": "xsd:integer",
> 					"@value": "1"
> 				},
> 				"sh:path": {
> 					"@id": "ex:email"
> 				}
> 			},
> 			"sh:targetClass": {
> 				"@id": "ex:Person"
> 			}
> 		},
> 		{
> 			"@id": "ex:WorkInProgressShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"sh:path": {
> 					"@id": "sh:incomplete"
> 				},
> 				"sh:values": {
> 					"@type": "xsd:boolean",
> 					"@value": "true"
> 				}
> 			},
> 			"sh:targetWhere": {
> 				"sh:hasValue": {
> 					"@id": "ex:WorkInProgress"
> 				},
> 				"sh:path": {
> 					"@id": "ex:status"
> 				}
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Dave a ex:Person ;
> ex:status ex:WorkInProgress .
>
> ex:Erin a ex:Person ;
> ex:status ex:Published .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Dave",
> 			"@type": "ex:Person",
> 			"ex:status": {
> 				"@id": "ex:WorkInProgress"
> 			}
> 		},
> 		{
> 			"@id": "ex:Erin",
> 			"@type": "ex:Person",
> 			"ex:status": {
> 				"@id": "ex:Published"
> 			}
> 		}
> 	]
> }
> ```
> **Note:**
>
> > **Note:**
> >
> > Note
>
> With `sh:values`, an explicit `sh:incomplete false` in the data graph still takes precedence,
> because `false` is then also among the incompleteness values.
> Using `sh:defaultValue true` instead would add `true` only for focus nodes that have no value for `sh:incomplete` in the data graph.
> Declaring incompleteness in the shapes graph requires that the SHACL processor supports `sh:values` and `sh:defaultValue`.

##### 6.9.4 Value Nodes

The validators of most constraint components use the concept of *value nodes*, which is defined by the following two sub-sections.

###### 6.9.4.1 Value Nodes of Node Shapes

For node shapes the value nodes are the individual focus nodes, forming a set with exactly one member.

###### 6.9.4.2 Value Nodes of Property Shapes

For property shapes with a value for `sh:path` `p` the
set of value nodes is produced by the following steps:

1. Add all [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) in the data graph that can be reached from the focus node with the path mapping of `p`.
2. If `e` is the value of `sh:values` at the property shape,
   then add the output nodes of `evalExpr(e, data graph, focus node, {})`.
3. If the set is still empty and `d` is the value of `sh:defaultValue` at the property shape,
   then add the output nodes of `evalExpr(d, data graph, focus node, {})`.

#### 6.10 Core Constraint Components

This section defines the built-in SHACL Core constraint components that *MUST* be supported by all SHACL Core processors.
The definition of each constraint component contains its IRI as well as a table of its parameters.
Unless stated otherwise, all these parameters are mandatory parameters.
Shapes that violate any of the syntax rules enumerated in those parameter tables are ill-formed.

Each constraint component also includes a textual definition, which describes the validator associated with the component.
These textual definitions refer to the values of the parameters in the constraint by variables of the form `$paramName` where `paramName` is the part of the parameter's [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) after the `sh:` namespace.
For example, the textual definition of `sh:ClassConstraintComponent` refers to the value of `sh:class` using the variable `$class`.
In SHACL Core, the term *parameter value* means the value of a parameter,
i.e. the [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) of the [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) in the shapes graph where the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) is the shape and the [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate) is the parameter (such as `sh:class`).
> **Issue:**
>
> > **Issue:**
> >
> > Issue 1
>
> At the time of writing, the intent of the WG is to define a dialect of SHACL outside of SHACL Core in which the term parameter value also allows node expressions.
> Note that not all constraint components use the term parameter value but instead refer to the term value.
> For example, the values of `sh:node` cannot ever be node expressions, because this would complicate
> the handling of blank nodes.
> Node expressions beyond the constant IRIs and literals of SHACL Core are defined in [shacl12-node-expr].

Note that these validators define the *only* validation results that are being produced by the component.
Furthermore, the validators always produce *new* result nodes, i.e. when the textual definition states that
"...there is a validation result..." then this refers to a distinct new node in a results graph.

*The remainder of this section is non-normative.*

The choice of constraint components that were included into the SHACL Core was made based on
the requirements collected by the [shacl-ucr] document.
Special attention was paid to the balance between trying to cover as many common use cases as possible
and keeping the size of the Core language manageable.
Not all use cases can be expressed by the Core language alone.
Instead, SHACL-SPARQL [shacl12-sparql] provides an extension mechanism.
It is expected that additional reusable libraries of constraint components will be maintained by third parties.

Unless stated otherwise, the Core constraint components can be used both in property shapes and node shapes.
Some constraint parameters have syntax rules attached to them that would make node shapes that use these parameters ill-formed.
Examples of this include `sh:minCount` which is only supported for property shapes.

##### 6.10.1 Value Type Constraint Components

The constraint components in this section have in common that they can be used to restrict the type of value nodes.
Note that it is possible to represent multiple value type alternatives using §6.10.7.3 sh:or.

###### 6.10.1.1 sh:class

The condition specified by `sh:class` is that each value node is a SHACL instance of the given type(s).

Constraint Component IRI: `sh:ClassConstraintComponent`

Parameters:

| Property   | Summary and Syntax Rules                                                                                                                                                                                 |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:class` | The type of all value nodes. The values of `sh:class` in a shape are either [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) or [blank nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that are well-formed SHACL lists where all members are [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri). |

TEXTUAL DEFINITION

Let `$class` be a parameter value for `sh:class`.
Let `classes` be a set of [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) so that
when `$class` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) then the set only consists of exactly that IRI,
and when `$class` is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) SHACL list then the set consists of
exactly the members of the list.

For each value node that is either a [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal), or a non-literal that is not a SHACL instance of any of the `classes` in the data graph,
there is a validation result with the value node as `sh:value`.

*The remainder of this section is non-normative.*

Note that multiple values for `sh:class` are interpreted as a conjunction,
i.e., the values need to be SHACL instances of all of them.
Use lists for union semantics.
> **Example:**
>
> Example 35: Example of the use of sh:class
>
> ex:ClassExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:Bob, ex:Alice, ex:Carol ;
> sh:property ex:ClassExampleShape-address ;
> .
> ex:ClassExampleShape-address
> a sh:PropertyShape ;
> sh:path ex:address ;
> sh:class ex:PostalAddress ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:ClassExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:ClassExampleShape-address"
> 			},
> 			"sh:targetNode": [
> 				{
> 					"@id": "ex:Bob"
> 				},
> 				{
> 					"@id": "ex:Alice"
> 				},
> 				{
> 					"@id": "ex:Carol"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:ClassExampleShape-address",
> 			"@type": "sh:PropertyShape",
> 			"sh:class": {
> 				"@id": "ex:PostalAddress"
> 			},
> 			"sh:path": {
> 				"@id": "ex:address"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Alice a ex:Person .
> ex:Bob ex:address [ a ex:PostalAddress ; ex:city ex:Berlin ] . ex:Carol ex:address [ ex:city ex:Cairo ] .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"@type": "ex:Person"
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"ex:address": {
> 				"@type": "ex:PostalAddress",
> 				"ex:city": {
> 					"@id": "ex:Berlin"
> 				}
> 			}
> 		},
> 		{
> 			"@id": "ex:Carol",
> 			"ex:address": {
> 				"ex:city": {
> 					"@id": "ex:Cairo"
> 				}
> 			}
> 		}
> 	]
> }
> ```

The following example illustrates the list-based syntax for `sh:class`,
meaning that the values of the property `ex:pet` must be either cats or dogs.
> **Example:**
>
> Example 36: Example of the use of sh:class with a list value
>
> ex:ClassListExampleShape
> a sh:NodeShape ;
> sh:targetClass ex:Person ;
> sh:property ex:ClassListExampleShape-pet ;
> .
> ex:ClassListExampleShape-pet
> a sh:PropertyShape ;
> sh:path ex:pet ;
> sh:class ( ex:Cat ex:Dog ) ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:ClassListExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:ClassListExampleShape-pet"
> 			},
> 			"sh:targetClass": {
> 				"@id": "ex:Person"
> 			}
> 		},
> 		{
> 			"@id": "ex:ClassListExampleShape-pet",
> 			"@type": "sh:PropertyShape",
> 			"sh:class": {
> 				"@list": [
> 					{
> 						"@id": "ex:Cat"
> 					},
> 					{
> 						"@id": "ex:Dog"
> 					}
> 				]
> 			},
> 			"sh:path": {
> 				"@id": "ex:pet"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Tessie a ex:Cat .
> ex:Rusty a ex:Dog .
> ex:Fluffy a ex:Unicorn .
>
> ex:Alice a ex:Person ; ex:pet ex:Tessie, ex:Rusty .
> ex:Bob a ex:Person ; ex:pet ex:Fluffy .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"@type": "ex:Person",
> 			"ex:pet": [
> 				{
> 					"@id": "ex:Tessie"
> 				},
> 				{
> 					"@id": "ex:Rusty"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"@type": "ex:Person",
> 			"ex:pet": {
> 				"@id": "ex:Fluffy"
> 			}
> 		},
> 		{
> 			"@id": "ex:Fluffy",
> 			"@type": "ex:Unicorn"
> 		},
> 		{
> 			"@id": "ex:Rusty",
> 			"@type": "ex:Dog"
> 		},
> 		{
> 			"@id": "ex:Tessie",
> 			"@type": "ex:Cat"
> 		}
> 	]
> }
> ```

###### 6.10.1.2 sh:datatype

`sh:datatype` specifies a condition to be satisfied with regards to the datatype of each value node.

Constraint Component IRI: `sh:DatatypeConstraintComponent`

Parameters:

| Property      | Summary and Syntax Rules                                                                                                                                                                                 |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:datatype` | The allowed datatype(s) of all value nodes (e.g., `xsd:integer`). A shape has at most one value for `sh:datatype`. The value of `sh:datatype` in a shape is either an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) or a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is a well-formed SHACL list where all members are [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri). |

TEXTUAL DEFINITION

Let `$datatype` be a parameter value for `sh:datatype`.
Let `datatypes` be a set of [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) so that
when `$datatype` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) then the set only consists of exactly that IRI,
and when `$datatype` is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) SHACL list then the set consists of
exactly the members of the list.

For each value node that is not a [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal), or is a [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) with a datatype that matches none of the `datatypes`,
there is a validation result with the value node as `sh:value`.

The datatype of a literal is determined following the [datatype](https://www.w3.org/TR/sparql12-query/#func-datatype) function of SPARQL 1.2.
A [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) matches a datatype if the [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal)'s datatype has the same [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) and, for the datatypes supported by SPARQL 1.2, is not an [ill-typed](https://www.w3.org/TR/rdf12-concepts/#section-Graph-Literal) literal.

*The remainder of this section is non-normative.*

The values of `sh:datatype` are typically [datatypes](https://www.w3.org/TR/rdf12-concepts/#dfn-datatype), such as `xsd:string`.
> **Example:**
>
> Example 37: Shape with an IRI as sh:datatype property constraint
>
> ex:DatatypeExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:Alice, ex:Bob, ex:Carol ;
> sh:property ex:DatatypeExampleShape-age ;
> .
> ex:DatatypeExampleShape-age
> a sh:PropertyShape ;
> sh:path ex:age ;
> sh:datatype xsd:integer ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:DatatypeExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:DatatypeExampleShape-age"
> 			},
> 			"sh:targetNode": [
> 				{
> 					"@id": "ex:Alice"
> 				},
> 				{
> 					"@id": "ex:Bob"
> 				},
> 				{
> 					"@id": "ex:Carol"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:DatatypeExampleShape-age",
> 			"@type": "sh:PropertyShape",
> 			"sh:datatype": {
> 				"@id": "xsd:integer"
> 			},
> 			"sh:path": {
> 				"@id": "ex:age"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Alice ex:age "23"^^xsd:integer . ex:Bob ex:age "twenty two" . ex:Carol ex:age "23"^^xsd:int .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"ex:age": {
> 				"@type": "xsd:integer",
> 				"@value": "23"
> 			}
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"ex:age": "twenty two"
> 		},
> 		{
> 			"@id": "ex:Carol",
> 			"ex:age": {
> 				"@type": "xsd:int",
> 				"@value": "23"
> 			}
> 		}
> 	]
> }
> ```

The following example illustrates the list-based syntax, meaning that all values of `rdfs:label` must be either `xsd:string` or `rdf:langString`.
> **Example:**
>
> Example 38: Shape with a list of IRIs as sh:datatype property constraint
>
> ex:TextExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:Estonia, ex:GreatBritain ;
> sh:property ex:TextExampleShape-label ;
> .
> ex:TextExampleShape-label
> a sh:PropertyShape ;
> sh:path rdfs:label ;
> sh:datatype ( xsd:string rdf:langString ) ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:TextExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:TextExampleShape-label"
> 			},
> 			"sh:targetNode": [
> 				{
> 					"@id": "ex:Estonia"
> 				},
> 				{
> 					"@id": "ex:GreatBritain"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:TextExampleShape-label",
> 			"@type": "sh:PropertyShape",
> 			"sh:datatype": {
> 				"@list": [
> 					{
> 						"@id": "xsd:string"
> 					},
> 					{
> 						"@id": "rdf:langString"
> 					}
> 				]
> 			},
> 			"sh:path": {
> 				"@id": "rdfs:label"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Estonia rdfs:label "Estonia", "Estland"@de . ex:GreatBritain rdfs:label "Great Britain", "<b>Great</b> Britain"^^rdf:HTML .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Estonia",
> 			"rdfs:label": [
> 				"Estonia",
> 				{
> 					"@language": "de",
> 					"@value": "Estland"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:GreatBritain",
> 			"rdfs:label": [
> 				"Great Britain",
> 				{
> 					"@type": "rdf:HTML",
> 					"@value": "<b>Great</b> Britain"
> 				}
> 			]
> 		}
> 	]
> }
> ```

###### 6.10.1.3 sh:nodeKind

`sh:nodeKind` specifies a condition to be satisfied by the RDF node kind of each value node.

Constraint Component IRI: `sh:NodeKindConstraintComponent`

Parameters:

| Property      | Summary and Syntax Rules                                                                                                                                                                                 |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:nodeKind` | The node kind (IRI, blank node, literal, triple term, or combination of these) of all value nodes. A shape has at most one value for `sh:nodeKind`. The value of `sh:nodeKind` in a shape is either an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) or a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is a well-formed SHACL list where all members are [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri). If the values of `sh:nodeKind` are IRIs, then the values of `sh:nodeKind` in a shape are one of the following seven instances of the class `sh:NodeKind`: `sh:BlankNode`, `sh:IRI`, `sh:Literal`, `sh:BlankNodeOrIRI`, `sh:BlankNodeOrLiteral`, `sh:IRIOrLiteral`, and `sh:TripleTerm`. If the values of `sh:nodeKind` are well-formed SHACL lists, then members of those lists in a shape are one of the following four instances of the class `sh:NodeKind`: `sh:BlankNode`, `sh:IRI`, `sh:Literal`, and `sh:TripleTerm`. |

TEXTUAL DEFINITION

Let `$nodeKind` be a parameter value for `sh:nodeKind`.
Let `nodeKinds` be a set of [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) so that
when `$nodeKind` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) then the set only consists of exactly that IRI,
and when `$nodeKind` is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) SHACL list then the set consists of
exactly the members of the list.

For each value node that matches none of the `nodeKinds`,
there is a validation result with the value node as `sh:value`.
Any [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) matches only `sh:IRI`, `sh:BlankNodeOrIRI` and `sh:IRIOrLiteral`.
Any [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) matches only `sh:BlankNode`, `sh:BlankNodeOrIRI` and `sh:BlankNodeOrLiteral`.
Any [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) matches only `sh:Literal`, `sh:BlankNodeOrLiteral` and `sh:IRIOrLiteral`.
Any [triple term](https://www.w3.org/TR/rdf12-concepts/#dfn-triple-term) matches only `sh:TripleTerm`.

*The remainder of this section is non-normative.*

The following example states that all values of `ex:knows` need to be IRIs, at any subject.
> **Example:**
>
> Example 39: Example of the use of sh:nodeKind with an IRI value
>
> ex:NodeKindExampleShape
> a sh:NodeShape ;
> sh:targetObjectsOf ex:knows ;
> sh:nodeKind sh:IRI .
>
> ```
> {
> 	"@id": "ex:NodeKindExampleShape",
> 	"@type": "sh:NodeShape",
> 	"sh:nodeKind": {
> 		"@id": "sh:IRI"
> 	},
> 	"sh:targetObjectsOf": {
> 		"@id": "ex:knows"
> 	}
> }
> ```
>
> ex:Bob ex:knows ex:Alice .
> ex:Alice ex:knows "Bob" .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"ex:knows": "Bob"
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"ex:knows": {
> 				"@id": "ex:Alice"
> 			}
> 		}
> 	]
> }
> ```

The following example illustrates the list-based syntax, meaning that all values of `ex:knows` need to be IRIs or blank nodes, at any subject.
> **Example:**
>
> Example 40: Example of the use of sh:nodeKind with a list of IRIs as value
>
> ex:NodeKindExampleShape
> a sh:NodeShape ;
> sh:targetObjectsOf ex:knows ;
> sh:nodeKind ( sh:BlankNode sh:IRI ) .
>
> ```
> {
> 	"@id": "ex:NodeKindExampleShape",
> 	"@type": "sh:NodeShape",
> 	"sh:nodeKind": {
> 		"@list": [
> 			{
> 				"@id": "sh:BlankNode"
> 			},
> 			{
> 				"@id": "sh:IRI"
> 			}
> 		]
> 	},
> 	"sh:targetObjectsOf": {
> 		"@id": "ex:knows"
> 	}
> }
> ```
>
> ex:Bob ex:knows ex:Alice .
> ex:Bob ex:knows _:john .
> ex:Alice ex:knows "Bob" .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"ex:knows": "Bob"
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"ex:knows": [
> 				{
> 					"@id": "ex:Alice"
> 				},
> 				{
> 					"@id": "_:b1"
> 				}
> 			]
> 		}
> 	]
> }
> ```

##### 6.10.2 Cardinality Constraint Components

The following constraint components represent restrictions on the number of value nodes for the given focus node.

###### 6.10.2.1 sh:minCount

`sh:minCount` specifies the minimum number of value nodes that satisfy the condition.
If the minimum cardinality value is 0 then this constraint is always satisfied and so may be omitted.

Constraint Component IRI: `sh:MinCountConstraintComponent`

Parameters:

| Property      | Summary and Syntax Rules                                                                                                                                                                                 |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:minCount` | The minimum cardinality. Node shapes cannot have any value for `sh:minCount`. A property shape has at most one value for `sh:minCount`. The values of `sh:minCount` in a property shape are literals with datatype `xsd:integer`. |

TEXTUAL DEFINITION

Let `$minCount` be a parameter value for `sh:minCount`.
If the number of value nodes is less than `$minCount`,
there is a validation result.

*The remainder of this section is non-normative.*
> **Example:**
>
> Example 41: Example of the use of sh:minCount
>
> ex:MinCountExampleShape
> a sh:PropertyShape ;
> sh:targetNode ex:Alice, ex:Bob ;
> sh:path ex:name ;
> sh:minCount 1 .
>
> ```
> {
> 	"@id": "ex:MinCountExampleShape",
> 	"@type": "sh:PropertyShape",
> 	"sh:minCount": {
> 		"@type": "xsd:integer",
> 		"@value": "1"
> 	},
> 	"sh:path": {
> 		"@id": "ex:name"
> 	},
> 	"sh:targetNode": [
> 		{
> 			"@id": "ex:Alice"
> 		},
> 		{
> 			"@id": "ex:Bob"
> 		}
> 	]
> }
> ```
>
> ex:Alice ex:name "Alice" . ex:Bob ex:givenName "Bob"@en .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"ex:name": "Alice"
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"ex:givenName": {
> 				"@language": "en",
> 				"@value": "Bob"
> 			}
> 		}
> 	]
> }
> ```

###### 6.10.2.2 sh:maxCount

`sh:maxCount` specifies the maximum number of value nodes that satisfy the condition.

Constraint Component IRI: `sh:MaxCountConstraintComponent`

Parameters:

| Property      | Summary and Syntax Rules                                                                                                                                                                                 |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:maxCount` | The maximum cardinality. Node shapes cannot have any value for `sh:maxCount`. A property shape has at most one value for `sh:maxCount`. The values of `sh:maxCount` in a property shape are literals with datatype `xsd:integer`. |

TEXTUAL DEFINITION

Let `$maxCount` be a parameter value for `sh:maxCount`.
If the number of value nodes is greater than `$maxCount`,
there is a validation result.

*The remainder of this section is non-normative.*
> **Example:**
>
> Example 42: Example of the use of sh:maxCount
>
> ex:MaxCountExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:Bob, ex:Alice ;
> sh:property ex:MaxCountExampleShape-birthDate ;
> .
> ex:MaxCountExampleShape-birthDate
> a sh:PropertyShape ;
> sh:path ex:birthDate ;
> sh:maxCount 1 ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:MaxCountExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:MaxCountExampleShape-birthDate"
> 			},
> 			"sh:targetNode": [
> 				{
> 					"@id": "ex:Bob"
> 				},
> 				{
> 					"@id": "ex:Alice"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:MaxCountExampleShape-birthDate",
> 			"@type": "sh:PropertyShape",
> 			"sh:maxCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:path": {
> 				"@id": "ex:birthDate"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Bob ex:birthDate "May 5th 1990" . ex:Alice ex:birthDate "July 1st 1992", "1992-07-01" .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"ex:birthDate": [
> 				"July 1st 1992",
> 				"1992-07-01"
> 			]
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"ex:birthDate": "May 5th 1990"
> 		}
> 	]
> }
> ```

##### 6.10.3 Value Range Constraint Components

The following constraint components specify value range conditions to be satisfied by value nodes that are comparable
via operators such as `<`, `<=`, `>` and `>=`.
The following example illustrates a typical use case of these constraint components.
> **Example:**
>
> Example 43: Example of a numeric range constraint
>
> ex:NumericRangeExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:Bob, ex:Alice, ex:Ted ;
> sh:property ex:NumericRangeExampleShape-age ;
> .
> ex:NumericRangeExampleShape-age
> a sh:PropertyShape ;
> sh:path ex:age ;
> sh:minInclusive 0 ;
> sh:maxInclusive 150 ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:NumericRangeExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:NumericRangeExampleShape-age"
> 			},
> 			"sh:targetNode": [
> 				{
> 					"@id": "ex:Bob"
> 				},
> 				{
> 					"@id": "ex:Alice"
> 				},
> 				{
> 					"@id": "ex:Ted"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:NumericRangeExampleShape-age",
> 			"@type": "sh:PropertyShape",
> 			"sh:maxInclusive": {
> 				"@type": "xsd:integer",
> 				"@value": "150"
> 			},
> 			"sh:minInclusive": {
> 				"@type": "xsd:integer",
> 				"@value": "0"
> 			},
> 			"sh:path": {
> 				"@id": "ex:age"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Bob ex:age 23 . ex:Alice ex:age 220 . ex:Ted ex:age "twenty one"@en .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"ex:age": {
> 				"@type": "xsd:integer",
> 				"@value": "220"
> 			}
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"ex:age": {
> 				"@type": "xsd:integer",
> 				"@value": "23"
> 			}
> 		},
> 		{
> 			"@id": "ex:Ted",
> 			"ex:age": {
> 				"@language": "en",
> 				"@value": "twenty one"
> 			}
> 		}
> 	]
> }
> ```

###### 6.10.3.1 sh:minExclusive

`sh:minExclusive` specifies the minimum exclusive value that each value node must be greater than.

Constraint Component IRI: `sh:MinExclusiveConstraintComponent`

Parameters:

| Property          | Summary and Syntax Rules                                                                                                                                                                            |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:minExclusive` | The minimum exclusive value. The values of `sh:minExclusive` in a shape are [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal). A shape has at most one value for `sh:minExclusive`. |

TEXTUAL DEFINITION

Let `$minExclusive` be a parameter value for `sh:minExclusive`.
For each value node `v` where the SPARQL expression `$minExclusive < v` does not return `true`,
there is a validation result with `v` as `sh:value`.

*The remainder of this section is non-normative.*

There is a validation result if the value node cannot be compared to the specified range,
for example when someone compares a string with an integer.

###### 6.10.3.2 sh:minInclusive

`sh:minInclusive` specifies the minimum inclusive value that each value node must be greater than or equal to.

Constraint Component IRI: `sh:MinInclusiveConstraintComponent`

Parameters:

| Property          | Summary and Syntax Rules                                                                                                                                                                            |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:minInclusive` | The minimum inclusive value. The values of `sh:minInclusive` in a shape are [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal). A shape has at most one value for `sh:minInclusive`. |

TEXTUAL DEFINITION

Let `$minInclusive` be a parameter value for `sh:minInclusive`.
For each value node `v` where the SPARQL expression `$minInclusive <= v` does not return `true`,
there is a validation result with `v` as `sh:value`.

###### 6.10.3.3 sh:maxExclusive

`sh:maxExclusive` specifies the maximum exclusive value that each value node must be less than.

Constraint Component IRI: `sh:MaxExclusiveConstraintComponent`

Parameters:

| Property          | Summary and Syntax Rules                                                                                                                                                                            |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:maxExclusive` | The maximum exclusive value. The values of `sh:maxExclusive` in a shape are [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal). A shape has at most one value for `sh:maxExclusive`. |

TEXTUAL DEFINITION

Let `$maxExclusive` be a parameter value for `sh:maxExclusive`.
For each value node `v` where the SPARQL expression `$maxExclusive > v` does not return `true`,
there is a validation result with `v` as `sh:value`.

###### 6.10.3.4 sh:maxInclusive

`sh:maxInclusive` specifies the maximum inclusive value that each value node must be less than or equal to.

Constraint Component IRI: `sh:MaxInclusiveConstraintComponent`

Parameters:

| Property          | Summary and Syntax Rules                                                                                                                                                                            |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:maxInclusive` | The maximum inclusive value. The values of `sh:maxInclusive` in a shape are [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal). A shape has at most one value for `sh:maxInclusive`. |

TEXTUAL DEFINITION

Let `$maxInclusive` be a parameter value for `sh:maxInclusive`.
For each value node `v` where the SPARQL expression `$maxInclusive >= v` does not return `true`,
there is a validation result with `v` as `sh:value`.

##### 6.10.4 String-based Constraint Components

The constraint components in this section have in common that they specify conditions
on the string representation of value nodes.

###### 6.10.4.1 sh:minLength

`sh:minLength` specifies the minimum string length of each value node that satisfies the condition.
This can be applied to any [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) and [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri), but not to [blank nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node).

Constraint Component IRI: `sh:MinLengthConstraintComponent`

Parameters:

| Property       | Summary and Syntax Rules                                                                                                                                |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:minLength` | The minimum length. The values of `sh:minLength` in a shape are literals with datatype `xsd:integer`. A shape has at most one value for `sh:minLength`. |

TEXTUAL DEFINITION

Let `$minLength` be a parameter value for `sh:minLength`.
For each value node `v` where the length (as defined by the [SPARQL STRLEN function](https://www.w3.org/TR/sparql12-query/#func-strlen))
of the string representation of `v` (as defined by the [SPARQL str function](https://www.w3.org/TR/sparql12-query/#func-str))
is less than `$minLength`, or where `v` is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node),
there is a validation result with `v` as `sh:value`.

*The remainder of this section is non-normative.*

Note that if the value of `sh:minLength` is 0 then there is no restriction on the
string length but the constraint is still violated if the value node is a blank node.

###### 6.10.4.2 sh:maxLength

`sh:maxLength` specifies the maximum string length of each value node that satisfies the condition.
This can be applied to any [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) and [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri), but not to [blank nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node).

Constraint Component IRI: `sh:MaxLengthConstraintComponent`

Parameters:

| Property       | Summary and Syntax Rules                                                                                                                                |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:maxLength` | The maximum length. The values of `sh:maxLength` in a shape are literals with datatype `xsd:integer`. A shape has at most one value for `sh:maxLength`. |

TEXTUAL DEFINITION

Let `$maxLength` be a parameter value for `sh:maxLength`.
For each value node `v` where the length (as defined by the [SPARQL STRLEN function](https://www.w3.org/TR/sparql12-query/#func-strlen))
of the string representation of `v` (as defined by the [SPARQL str function](https://www.w3.org/TR/sparql12-query/#func-str))
is greater than `$maxLength`, or where `v` is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node),
there is a validation result with `v` as `sh:value`.

*The remainder of this section is non-normative.*
> **Example:**
>
> Example 44: Example of the use of sh:minLength and sh:maxLength
>
> ex:PasswordExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:Bob, ex:Alice ;
> sh:property ex:PasswordExampleShape-password ;
> .
> ex:PasswordExampleShape-password
> a sh:PropertyShape ;
> sh:path ex:password ;
> sh:minLength 8 ;
> sh:maxLength 10 ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:PasswordExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:PasswordExampleShape-password"
> 			},
> 			"sh:targetNode": [
> 				{
> 					"@id": "ex:Bob"
> 				},
> 				{
> 					"@id": "ex:Alice"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:PasswordExampleShape-password",
> 			"@type": "sh:PropertyShape",
> 			"sh:maxLength": {
> 				"@type": "xsd:integer",
> 				"@value": "10"
> 			},
> 			"sh:minLength": {
> 				"@type": "xsd:integer",
> 				"@value": "8"
> 			},
> 			"sh:path": {
> 				"@id": "ex:password"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Bob ex:password "123456789" . ex:Alice ex:password "1234567890ABC" .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"ex:password": "1234567890ABC"
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"ex:password": "123456789"
> 		}
> 	]
> }
> ```

###### 6.10.4.3 sh:pattern

`sh:pattern` specifies a regular expression that each value node matches to satisfy the condition.

Constraint Component IRI: `sh:PatternConstraintComponent`

Parameters:

| Property     | Summary and Syntax Rules                                                                                                                                                                                 |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:pattern` | A regular expression that all value nodes need to match. The values of `sh:pattern` in a shape are literals with datatype `xsd:string`. The values of `sh:pattern` in a shape are valid pattern arguments for the [SPARQL REGEX function](https://www.w3.org/TR/sparql12-query/#func-regex). |
| `sh:flags`   | An optional string of flags, interpreted as in [SPARQL 1.2 REGEX](https://www.w3.org/TR/sparql12-query/#func-regex). The values of `sh:flags` in a shape are literals with datatype `xsd:string`.        |

TEXTUAL DEFINITION

Let `$pattern` be a parameter value for `sh:pattern`.
Let `$flags` be a parameter value for `sh:flags`.
For each value node that is a blank node or
where the string representation (as defined by the [SPARQL str function](https://www.w3.org/TR/sparql12-query/#func-str))
does not match the regular expression `$pattern` (as defined by the [SPARQL REGEX function](https://www.w3.org/TR/sparql12-query/#func-regex)),
there is a validation result with the value node as `sh:value`.
If `$flags` has a value then the matching *MUST* follow the definition of the 3-argument variant of the SPARQL REGEX function, using `$flags` as third argument.

*The remainder of this section is non-normative.*
> **Example:**
>
> Example 45: Example of the use of sh:pattern and sh:flags
>
> ex:PatternExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:Bob, ex:Alice, ex:Carol ;
> sh:property ex:PatternExampleShape-bCode ;
> .
> ex:PatternExampleShape-bCode
> a sh:PropertyShape ;
> sh:path ex:bCode ;
> sh:pattern "^B" ; # starts with 'B'
> sh:flags "i" ; # Ignore case
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:PatternExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:PatternExampleShape-bCode"
> 			},
> 			"sh:targetNode": [
> 				{
> 					"@id": "ex:Bob"
> 				},
> 				{
> 					"@id": "ex:Alice"
> 				},
> 				{
> 					"@id": "ex:Carol"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:PatternExampleShape-bCode",
> 			"@type": "sh:PropertyShape",
> 			"sh:flags": "i",
> 			"sh:path": {
> 				"@id": "ex:bCode"
> 			},
> 			"sh:pattern": "^B"
> 		}
> 	]
> }
> ```
>
> ex:Bob ex:bCode "b101" .
> ex:Alice ex:bCode "B102" . ex:Carol ex:bCode "C103" .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"ex:bCode": "B102"
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"ex:bCode": "b101"
> 		},
> 		{
> 			"@id": "ex:Carol",
> 			"ex:bCode": "C103"
> 		}
> 	]
> }
> ```

###### 6.10.4.4 sh:singleLine
> **Issue:**
>
> > **Issue:**
> >
> > Issue 2
>
> This feature is "at risk" pending a WG resolution on this (and similar) convenience features.
> The WG is not sure yet where to draw the lines between features that should go into Core versus some other document.
> Originally discussed as [Issue 177](https://github.com/w3c/data-shapes/issues/177).

When set to `true`, `sh:singleLine` specifies that the value nodes must not contain line breaks.
In addition to constraint validation, this information can be exploited by user interface builders to select between (single-lined) text fields and (multi-lined) text areas.

Constraint Component IRI: `sh:SingleLineConstraintComponent`

Parameters:

| Property        | Summary and Syntax Rules                                                                                                                                                  |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:singleLine` | `true` to activate this constraint. The values of `sh:singleLine` in a shape are literals with datatype `xsd:boolean`. A shape has at most one value for `sh:singleLine`. |

TEXTUAL DEFINITION

Let `$singleLine` be a parameter value for `sh:singleLine`.
If `$singleLine` is `true`, then, for each value node that is a literal where the lexical form contains
any of the characters U+000A (line feed), U+000B (vertical tab), U+000C (form feed) or U+000D (carriage return),
there is a validation result.

*The remainder of this section is non-normative.*
> **Example:**
>
> Example 46: Example of the use of sh:singleLine
>
> In this example, the valid target nodes of the shape can only contain single-lined values for `rdfs:label`.
> The values of `rdfs:comment` are explicitly allowed to contain line breaks, indicating to form builders that
> those values should be edited in a multi-line (text area) input widget.
>
> ex:SingleLineExampleShape
> a sh:NodeShape ;
> sh:property ex:SingleLineExampleShape-label ;
> sh:property ex:SingleLineExampleShape-comment ;
> .
> ex:SingleLineExampleShape-label
> a sh:PropertyShape ;
> sh:path rdfs:label ;
> sh:datatype xsd:string ;
> sh:singleLine true ;
> .
> ex:SingleLineExampleShape-comment
> a sh:PropertyShape ;
> sh:path rdfs:comment ;
> sh:datatype ( xsd:string rdf:dirLangString rdf:langString ) ;
> sh:singleLine false ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:SingleLineExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": [
> 				{
> 					"@id": "ex:SingleLineExampleShape-label"
> 				},
> 				{
> 					"@id": "ex:SingleLineExampleShape-comment"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:SingleLineExampleShape-comment",
> 			"@type": "sh:PropertyShape",
> 			"sh:datatype": {
> 				"@list": [
> 					{
> 						"@id": "xsd:string"
> 					},
> 					{
> 						"@id": "rdf:dirLangString"
> 					},
> 					{
> 						"@id": "rdf:langString"
> 					}
> 				]
> 			},
> 			"sh:path": {
> 				"@id": "rdfs:comment"
> 			},
> 			"sh:singleLine": {
> 				"@type": "xsd:boolean",
> 				"@value": "false"
> 			}
> 		},
> 		{
> 			"@id": "ex:SingleLineExampleShape-label",
> 			"@type": "sh:PropertyShape",
> 			"sh:datatype": {
> 				"@id": "xsd:string"
> 			},
> 			"sh:path": {
> 				"@id": "rdfs:label"
> 			},
> 			"sh:singleLine": {
> 				"@type": "xsd:boolean",
> 				"@value": "true"
> 			}
> 		}
> 	]
> }
> ```

###### 6.10.4.5 sh:languageIn

The condition specified by `sh:languageIn` is that the allowed language tags for each value node are limited by a given list of language tags.

Constraint Component IRI: `sh:LanguageInConstraintComponent`

Parameters:

| Property        | Summary and Syntax Rules                                                                                                                                                                                 |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:languageIn` | A list of basic language ranges as per [BCP47]. Each value of `sh:languageIn` in a shape is a SHACL list. Each member of such a list is a literal with datatype `xsd:string`. A shape has at most one value for `sh:languageIn`. |

TEXTUAL DEFINITION

Let `$languageIn` be a value of `sh:languageIn`.
For each value node that is either not a [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) or that does not have a language tag
matching any of the basic language ranges that are the members of `$languageIn` following the filtering schema defined by the [SPARQL langMatches](https://www.w3.org/TR/sparql12-query/#func-langMatches) function,
there is a validation result with the value node as `sh:value`.

*The remainder of this section is non-normative.*

The following example shape states that all values of `ex:prefLabel` can be either in English or Māori.
> **Example:**
>
> Example 47: Example of the use of sh:languageIn
>
> ex:NewZealandLanguagesShape
> a sh:NodeShape ;
> sh:targetNode ex:Mountain, ex:Berg ;
> sh:property ex:NewZealandLanguagesShape-prefLabel ;
> .
> ex:NewZealandLanguagesShape-prefLabel
> a sh:PropertyShape ;
> sh:path ex:prefLabel ;
> sh:languageIn ( "en" "mi" ) ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:NewZealandLanguagesShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:NewZealandLanguagesShape-prefLabel"
> 			},
> 			"sh:targetNode": [
> 				{
> 					"@id": "ex:Mountain"
> 				},
> 				{
> 					"@id": "ex:Berg"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:NewZealandLanguagesShape-prefLabel",
> 			"@type": "sh:PropertyShape",
> 			"sh:languageIn": {
> 				"@list": [
> 					"en",
> 					"mi"
> 				]
> 			},
> 			"sh:path": {
> 				"@id": "ex:prefLabel"
> 			}
> 		}
> 	]
> }
> ```
>
> From the example instances, `ex:Berg` will lead to constraint violations for all
> of its labels.
>
> ex:Mountain
> ex:prefLabel "Mountain"@en ;
> ex:prefLabel "Hill"@en-nz ;
> ex:prefLabel "Maunga"@mi .
>
> ex:Berg ex:prefLabel "Berg" ;
> ex:prefLabel "Berg"@de ;
> ex:prefLabel ex:BergLabel .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Berg",
> 			"ex:prefLabel": [
> 				"Berg",
> 				{
> 					"@language": "de",
> 					"@value": "Berg"
> 				},
> 				{
> 					"@id": "ex:BergLabel"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:Mountain",
> 			"ex:prefLabel": [
> 				{
> 					"@language": "en",
> 					"@value": "Mountain"
> 				},
> 				{
> 					"@language": "en-nz",
> 					"@value": "Hill"
> 				},
> 				{
> 					"@language": "mi",
> 					"@value": "Maunga"
> 				}
> 			]
> 		}
> 	]
> }
> ```

###### 6.10.4.6 sh:uniqueLang

The property `sh:uniqueLang` is set to `true` to specify that no pair of value nodes may use the same language tag, including considering the text direction, if present.

Constraint Component IRI: `sh:UniqueLangConstraintComponent`

Parameters:

| Property        | Summary and Syntax Rules                                                                                                                                                                                 |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:uniqueLang` | `true` to activate this constraint. The values of `sh:uniqueLang` in a shape are literals with datatype `xsd:boolean`. A property shape has at most one value for `sh:uniqueLang`. Node shapes cannot have any value for `sh:uniqueLang`. |

TEXTUAL DEFINITION

Let `$uniqueLang` be a parameter value for `sh:uniqueLang`.
If `$uniqueLang` is `true` then for each non-empty language tag that is used by at least two value nodes,
there is a validation result.
For value nodes of [datatype](https://www.w3.org/TR/rdf12-concepts/#dfn-datatype) `rdf:dirLangString`,
the [base direction](https://www.w3.org/TR/rdf12-concepts/#dfn-base-direction) is included in the uniqueness condition,
e.g., `"1"@ar--rtl` and `"1"@ar--ltr` are different,
as is the pair `"1"@ar--rtl` and `"1"@ar`.

*The remainder of this section is non-normative.*
> **Example:**
>
> Example 48: Example of the use of sh:uniqueLang
>
> ex:UniqueLangExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:Alice, ex:Bob ;
> sh:property ex:UniqueLangExampleShape-label ;
> .
> ex:UniqueLangExampleShape-label
> a sh:PropertyShape ;
> sh:path ex:label ;
> sh:uniqueLang true ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:UniqueLangExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:UniqueLangExampleShape-label"
> 			},
> 			"sh:targetNode": [
> 				{
> 					"@id": "ex:Alice"
> 				},
> 				{
> 					"@id": "ex:Bob"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:UniqueLangExampleShape-label",
> 			"@type": "sh:PropertyShape",
> 			"sh:path": {
> 				"@id": "ex:label"
> 			},
> 			"sh:uniqueLang": {
> 				"@type": "xsd:boolean",
> 				"@value": "true"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Alice
> ex:label "Alice" ;
> ex:label "Alice"@en ;
> ex:label "Alice"@fr .
>
> ex:Bob ex:label "Bob"@en ;
> ex:label "Bobby"@en .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"ex:label": [
> 				"Alice",
> 				{
> 					"@language": "en",
> 					"@value": "Alice"
> 				},
> 				{
> 					"@language": "fr",
> 					"@value": "Alice"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"ex:label": [
> 				{
> 					"@language": "en",
> 					"@value": "Bob"
> 				},
> 				{
> 					"@language": "en",
> 					"@value": "Bobby"
> 				}
> 			]
> 		}
> 	]
> }
> ```

##### 6.10.5 List Constraint Components

The constraint components in this section apply to value nodes that are SHACL lists.
They specify conditions on the structure, length, and members of SHACL lists.

###### 6.10.5.1 sh:memberShape

`sh:memberShape` specifies that all members of SHACL list value nodes must conform to the given node shape.

Constraint Component IRI: `sh:MemberShapeConstraintComponent`

Parameters:

| Property         | Summary and Syntax Rules                                                                                                                                                                                 |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:memberShape` | The shape that all members of the SHACL list must conform to. The values of `sh:memberShape` must be well-formed node shapes. |

TEXTUAL DEFINITION

Let `$memberShape` be a parameter value for `sh:memberShape`.
Each value node `v` must be a SHACL list - if `v` is not a SHACL list there is a validation result with `v` as `sh:value`.
If any member `m` of the SHACL list `v` does not conform to `$memberShape`, there is a validation result with `v` as `sh:value`.

*The remainder of this section is non-normative.*

Each member `m` of a value node `v` that does not conform to the `$memberShape` should be reported as a separate `sh:detail` in the validation result for `v`.
If `v` is not a valid SHACL list, this should be reported as a top-level validation result and validation of individual members should not be attempted.

Examples of how to generate `sh:detail`s in validation results can be found in the test cases for `sh:memberShape` in the SHACL test suite: [memberShape-001.ttl](https://w3c.github.io/data-shapes/shacl12-test-suite/tests/core/node/memberShape-001.ttl).

In the following example, all values of the property `ex:speakerOrder` must be SHACL lists with members that are IRIs.
> **Example:**
>
> Example 49: Example of the use of sh:memberShape
>
> ex:AgendaShape
> a sh:NodeShape ;
> sh:targetClass ex:Agenda ;
> sh:property ex:AgendaShape-speakerOrder ;
> .
> ex:AgendaShape-speakerOrder
> a sh:PropertyShape ;
> sh:path ex:speakerOrder ;
> sh:memberShape [
> sh:nodeKind sh:IRI ;
> ] ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:AgendaShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:AgendaShape-speakerOrder"
> 			},
> 			"sh:targetClass": {
> 				"@id": "ex:Agenda"
> 			}
> 		},
> 		{
> 			"@id": "ex:AgendaShape-speakerOrder",
> 			"@type": "sh:PropertyShape",
> 			"sh:memberShape": {
> 				"sh:nodeKind": {
> 					"@id": "sh:IRI"
> 				}
> 			},
> 			"sh:path": {
> 				"@id": "ex:speakerOrder"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:agenda1 a ex:Agenda ;
> ex:speakerOrder ( ex:Alice ex:Bob ex:Charlie ) .
>
> ex:agenda2 a ex:Agenda ;
> ex:speakerOrder ( ex:Alice ex:Bob "Charlie" ) .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:agenda1",
> 			"@type": "ex:Agenda",
> 			"ex:speakerOrder": {
> 				"@list": [
> 					{
> 						"@id": "ex:Alice"
> 					},
> 					{
> 						"@id": "ex:Bob"
> 					},
> 					{
> 						"@id": "ex:Charlie"
> 					}
> 				]
> 			}
> 		},
> 		{
> 			"@id": "ex:agenda2",
> 			"@type": "ex:Agenda",
> 			"ex:speakerOrder": {
> 				"@list": [
> 					{
> 						"@id": "ex:Alice"
> 					},
> 					{
> 						"@id": "ex:Bob"
> 					},
> 					"Charlie"
> 				]
> 			}
> 		}
> 	]
> }
> ```

###### 6.10.5.2 sh:minListLength

`sh:minListLength` specifies the minimum number of members that SHACL list value nodes must have.

Constraint Component IRI: `sh:MinListLengthConstraintComponent`

Parameters:

| Property           | Summary and Syntax Rules                                                                                                                                                                                 |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:minListLength` | The minimum number of members in the SHACL list. The values of `sh:minListLength` in a shape are literals with datatype `xsd:integer`. The values of `sh:minListLength` in a shape are integers greater than or equal to 0. A shape has at most one value for `sh:minListLength`. |

TEXTUAL DEFINITION

Let `$minListLength` be a parameter value for `sh:minListLength`.
Each value node `v` must be a SHACL list - if `v` is not a SHACL list there is a validation result with `v` as `sh:value`.
If the number of members in a list `v` is less than `$minListLength`,
there is a validation result with `v` as `sh:value`.

*The remainder of this section is non-normative.*

In the following example, all values of the property `ex:skills` must be SHACL lists with at least 1 member.
Additional test cases for `sh:minListLength` can be found in the SHACL test suite: [minListLength-001.ttl](https://w3c.github.io/data-shapes/shacl12-test-suite/tests/core/node/minListLength-001.ttl).
> **Example:**
>
> Example 50: Example of the use of sh:minListLength
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:targetClass ex:Person ;
> sh:property ex:PersonShape-skills ;
> .
> ex:PersonShape-skills
> a sh:PropertyShape ;
> sh:path ex:skills ;
> sh:minListLength 1 ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:PersonShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:PersonShape-skills"
> 			},
> 			"sh:targetClass": {
> 				"@id": "ex:Person"
> 			}
> 		},
> 		{
> 			"@id": "ex:PersonShape-skills",
> 			"@type": "sh:PropertyShape",
> 			"sh:minListLength": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:path": {
> 				"@id": "ex:skills"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:person1 a ex:Person ;
> ex:skills ( "programming" "design" ) .
>
> ex:person2 a ex:Person ;
> ex:skills () .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:person1",
> 			"@type": "ex:Person",
> 			"ex:skills": {
> 				"@list": [
> 					"programming",
> 					"design"
> 				]
> 			}
> 		},
> 		{
> 			"@id": "ex:person2",
> 			"@type": "ex:Person",
> 			"ex:skills": {
> 				"@list": []
> 			}
> 		}
> 	]
> }
> ```

###### 6.10.5.3 sh:maxListLength

`sh:maxListLength` specifies the maximum number of members that SHACL list value nodes must have.

Constraint Component IRI: `sh:MaxListLengthConstraintComponent`

Parameters:

| Property           | Summary and Syntax Rules                                                                                                                                                                                 |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:maxListLength` | The maximum number of members in the SHACL list. The values of `sh:maxListLength` in a shape are literals with datatype `xsd:integer`. The values of `sh:maxListLength` in a shape are integers greater than or equal to 0. A shape has at most one value for `sh:maxListLength`. |

TEXTUAL DEFINITION

Let `$maxListLength` be a parameter value for `sh:maxListLength`.
Each value node `v` must be a SHACL list - if `v` is not a SHACL list there is a validation result with `v` as `sh:value`.
If the number of members in the list `v` is greater than `$maxListLength`,
there is a validation result with `v` as `sh:value`.

*The remainder of this section is non-normative.*

In the following example, all values of the property `ex:hobbies` must be SHACL lists with at most 2 members.
Additional test cases for `sh:maxListLength` can be found in the SHACL test suite: [maxListLength-001.ttl](https://w3c.github.io/data-shapes/shacl12-test-suite/tests/core/node/maxListLength-001.ttl).
> **Example:**
>
> Example 51: Example of the use of sh:maxListLength
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:targetClass ex:Person ;
> sh:property ex:PersonShape-hobbies ;
> .
> ex:PersonShape-hobbies
> a sh:PropertyShape ;
> sh:path ex:hobbies ;
> sh:maxListLength 2 ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:PersonShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:PersonShape-hobbies"
> 			},
> 			"sh:targetClass": {
> 				"@id": "ex:Person"
> 			}
> 		},
> 		{
> 			"@id": "ex:PersonShape-hobbies",
> 			"@type": "sh:PropertyShape",
> 			"sh:maxListLength": {
> 				"@type": "xsd:integer",
> 				"@value": "2"
> 			},
> 			"sh:path": {
> 				"@id": "ex:hobbies"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:person1 a ex:Person ;
> ex:hobbies ( "reading" "writing" ) .
>
> ex:person2 a ex:Person ;
> ex:hobbies ( "reading" "writing" "swimming" ) .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:person1",
> 			"@type": "ex:Person",
> 			"ex:hobbies": {
> 				"@list": [
> 					"reading",
> 					"writing"
> 				]
> 			}
> 		},
> 		{
> 			"@id": "ex:person2",
> 			"@type": "ex:Person",
> 			"ex:hobbies": {
> 				"@list": [
> 					"reading",
> 					"writing",
> 					"swimming"
> 				]
> 			}
> 		}
> 	]
> }
> ```

###### 6.10.5.4 sh:uniqueMembers

`sh:uniqueMembers` specifies whether SHACL list value nodes must have unique members.

Constraint Component IRI: `sh:UniqueMembersConstraintComponent`

Parameters:

| Property           | Summary and Syntax Rules                                                                                                                                                                                 |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:uniqueMembers` | A boolean that specifies whether the members of the SHACL list must be unique. The values of `sh:uniqueMembers` in a shape are literals with datatype `xsd:boolean`. A shape has at most one value for `sh:uniqueMembers`. |

TEXTUAL DEFINITION

Let `$uniqueMembers` be a parameter value for `sh:uniqueMembers`.
Each value node `v` must be a SHACL list - if `v` is not a SHACL list there is a validation result with `v` as `sh:value`.
If `$uniqueMembers` is `true` and the list `v` has duplicate members,
there is a validation result with `v` as `sh:value`.

*The remainder of this section is non-normative.*

Each duplicate member `m` of a list `v` should be reported as a separate `sh:detail` in the validation result for `v`.
If the list `v` is not a valid SHACL list, this should be reported as a top-level validation result and validation of unique membership should not be attempted.

Examples of how to generate `sh:detail`s in validation results can be found in the test cases for `sh:uniqueMembers` in the SHACL test suite: [uniqueMembers-001.ttl](https://w3c.github.io/data-shapes/shacl12-test-suite/tests/core/node/uniqueMembers-001.ttl).

In the following example, all values of the property `ex:preferences` must be SHACL lists with members that have unique values within each SHACL list.
> **Example:**
>
> Example 52: Example of the use of sh:uniqueMembers
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:targetClass ex:Person ;
> sh:property ex:PersonShape-preferences ;
> .
> ex:PersonShape-preferences
> a sh:PropertyShape ;
> sh:path ex:preferences ;
> sh:uniqueMembers true ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:PersonShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:PersonShape-preferences"
> 			},
> 			"sh:targetClass": {
> 				"@id": "ex:Person"
> 			}
> 		},
> 		{
> 			"@id": "ex:PersonShape-preferences",
> 			"@type": "sh:PropertyShape",
> 			"sh:path": {
> 				"@id": "ex:preferences"
> 			},
> 			"sh:uniqueMembers": {
> 				"@type": "xsd:boolean",
> 				"@value": "true"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:person1 a ex:Person ;
> ex:preferences ( "coffee" "tea" ) .
>
> ex:person2 a ex:Person ;
> ex:preferences ( "coffee" "tea" "coffee" "tea" "tea" ) .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:person1",
> 			"@type": "ex:Person",
> 			"ex:preferences": {
> 				"@list": [
> 					"coffee",
> 					"tea"
> 				]
> 			}
> 		},
> 		{
> 			"@id": "ex:person2",
> 			"@type": "ex:Person",
> 			"ex:preferences": {
> 				"@list": [
> 					"coffee",
> 					"tea",
> 					"coffee",
> 					"tea",
> 					"tea"
> 				]
> 			}
> 		}
> 	]
> }
> ```

##### 6.10.6 Property Pair Constraint Components

The constraint components in this section specify conditions on the sets of value nodes in relation to other properties or property paths. `sh:lessThan` and `sh:lessThanOrEquals` can only be used by property shapes.

###### 6.10.6.1 sh:equals

`sh:equals` specifies the condition that the set of all value nodes is equal to the set of [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) that can be reached from the focus node via the SHACL property path that is specified using `sh:equals`.

Constraint Component IRI: `sh:EqualsConstraintComponent`

Parameters:

| Property    | Summary and Syntax Rules                                                                                                                                                                                 |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:equals` | The property path to compare with. The values of `sh:equals` in a shape are well-formed SHACL property paths. |

TEXTUAL DEFINITION

Let `$equals` be a value of `sh:equals`, and `$path` be the SHACL property path represented by `$equals` in the shapes graph.
Let `$otherNodes` be the set of [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) that can be reached from the focus node via `$path`.
For each value node that does not exist in `$otherNodes`,
there is a validation result with the value node as `sh:value`.
For each [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) in `$otherNodes` that is not one of the value nodes,
there is a validation result with that [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) as `sh:value`.

*The remainder of this section is non-normative.*

The following example illustrates the use of `sh:equals` in a shape to specify
that certain focus nodes need to have the same set of values for `ex:firstName` and `ex:givenName`.
> **Example:**
>
> Example 53: Shape with sh:equals between two IRI properties
>
> ex:EqualExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:Bob, ex:Carol ;
> sh:property ex:EqualExampleShape-firstName ;
> .
> ex:EqualExampleShape-firstName
> a sh:PropertyShape ;
> sh:path ex:firstName ;
> sh:equals ex:givenName ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:EqualExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:EqualExampleShape-firstName"
> 			},
> 			"sh:targetNode": [
> 				{
> 					"@id": "ex:Bob"
> 				},
> 				{
> 					"@id": "ex:Carol"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:EqualExampleShape-firstName",
> 			"@type": "sh:PropertyShape",
> 			"sh:equals": {
> 				"@id": "ex:givenName"
> 			},
> 			"sh:path": {
> 				"@id": "ex:firstName"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Bob
> ex:firstName "Bob" ;
> ex:givenName "Bob" .
>
> ex:Carol ex:firstName "Carol" ;
> ex:givenName "Caroline" .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Bob",
> 			"ex:firstName": "Bob",
> 			"ex:givenName": "Bob"
> 		},
> 		{
> 			"@id": "ex:Carol",
> 			"ex:firstName": "Carol",
> 			"ex:givenName": "Caroline"
> 		}
> 	]
> }
> ```

The following example shows that SHACL property paths can be used both as values
of `sh:path` and `sh:equals`.
> **Example:**
>
> Example 54: Shape with sh:equals between two paths
>
> ex:Person
> a sh:ShapeClass ;
> sh:property ex:Person-spouseShouldBeTattoo .
>
> ex:Person-spouseShouldBeTattoo
> a sh:PropertyShape ;
> sh:severity sh:Warning ;
> sh:path ( ex:spouse ex:name ) ;
> sh:equals ( ex:tattoo ex:text ) .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Person",
> 			"@type": "sh:ShapeClass",
> 			"sh:property": {
> 				"@id": "ex:Person-spouseShouldBeTattoo"
> 			}
> 		},
> 		{
> 			"@id": "ex:Person-spouseShouldBeTattoo",
> 			"@type": "sh:PropertyShape",
> 			"sh:equals": {
> 				"@list": [
> 					{
> 						"@id": "ex:tattoo"
> 					},
> 					{
> 						"@id": "ex:text"
> 					}
> 				]
> 			},
> 			"sh:path": {
> 				"@list": [
> 					{
> 						"@id": "ex:spouse"
> 					},
> 					{
> 						"@id": "ex:name"
> 					}
> 				]
> 			},
> 			"sh:severity": {
> 				"@id": "sh:Warning"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Alice
> a ex:Person ;
> ex:name "Alice" .
>
> ex:Bob
> a ex:Person ;
> ex:name "Bob" ;
> ex:spouse ex:Alice ;
> ex:tattoo ex:BobsTattoo .
>
> ex:BobsTattoo
> ex:drawing "heart" ;
> ex:text "Alice" .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"@type": "ex:Person",
> 			"ex:name": "Alice"
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"@type": "ex:Person",
> 			"ex:name": "Bob",
> 			"ex:spouse": {
> 				"@id": "ex:Alice"
> 			},
> 			"ex:tattoo": {
> 				"@id": "ex:BobsTattoo"
> 			}
> 		},
> 		{
> 			"@id": "ex:BobsTattoo",
> 			"ex:drawing": "heart",
> 			"ex:text": "Alice"
> 		}
> 	]
> }
> ```
>
> In this example, warnings would be reported if Bob had
> a spouse with a different name than his tattoo, or vice versa.
> No warning would be produced if Bob has neither spouse nor tattoo, or
> has both and their names and texts match exactly the same set of nodes.

###### 6.10.6.2 sh:disjoint

`sh:disjoint` specifies the condition that the set of value nodes is disjoint with the set of [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) that can be reached from the focus node via the SHACL property path that is the value of `sh:disjoint`.

Constraint Component IRI: `sh:DisjointConstraintComponent`

Parameters:

| Property      | Summary and Syntax Rules                                                                                                                                                                                 |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:disjoint` | The property path to compare the values with. The values of `sh:disjoint` in a shape are well-formed SHACL property paths. |

TEXTUAL DEFINITION

Let `$disjoint` be a parameter value of `sh:disjoint`, and `$path` be the SHACL property path represented by `$disjoint` in the shapes graph.
Let `$otherNodes` be the set of [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) that can be reached from the focus node via `$path`.
For each value node that is also in `$otherNodes`,
there is a validation result with the value node as `sh:value`.

*The remainder of this section is non-normative.*

The following example illustrates the use of `sh:disjoint` in a shape to specify
that certain focus nodes cannot share any values for `ex:prefLabel` and `ex:altLabel`.
> **Example:**
>
> Example 55: Shape with sh:disjoint between two IRI properties
>
> ex:DisjointExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:USA, ex:Germany ;
> sh:property ex:DisjointExampleShape-prefLabel ;
> .
> ex:DisjointExampleShape-prefLabel
> a sh:PropertyShape ;
> sh:path ex:prefLabel ;
> sh:disjoint ex:altLabel ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:DisjointExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:DisjointExampleShape-prefLabel"
> 			},
> 			"sh:targetNode": [
> 				{
> 					"@id": "ex:USA"
> 				},
> 				{
> 					"@id": "ex:Germany"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:DisjointExampleShape-prefLabel",
> 			"@type": "sh:PropertyShape",
> 			"sh:disjoint": {
> 				"@id": "ex:altLabel"
> 			},
> 			"sh:path": {
> 				"@id": "ex:prefLabel"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:USA
> ex:prefLabel "USA" ;
> ex:altLabel "United States" .
>
> ex:Germany ex:prefLabel "Germany" ;
> ex:altLabel "Germany" .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Germany",
> 			"ex:altLabel": "Germany",
> 			"ex:prefLabel": "Germany"
> 		},
> 		{
> 			"@id": "ex:USA",
> 			"ex:altLabel": "United States",
> 			"ex:prefLabel": "USA"
> 		}
> 	]
> }
> ```

###### 6.10.6.3 sh:subsetOf

`sh:subsetOf` specifies the condition that all value nodes must *also* be reachable
from the focus node via the SHACL property path that is specified using `sh:subsetOf`.

Constraint Component IRI: `sh:SubsetOfConstraintComponent`

Parameters:

| Property      | Summary and Syntax Rules                                                                                                                                                                                 |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:subsetOf` | The property path to compare with. The values of `sh:subsetOf` in a shape are well-formed SHACL property paths. |

TEXTUAL DEFINITION

Let `$subsetOf` be a value of `sh:subsetOf`, and `$path` be the SHACL property path represented by `$subsetOf` in the shapes graph.
Let `$otherNodes` be the set of [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) that can be reached from the focus node via `$path`.
For each value node that does not exist in `$otherNodes`,
there is a validation result with the value node as `sh:value`.

*The remainder of this section is non-normative.*

The following example illustrates the use of `sh:subsetOf` in a shape to specify
that the favorite child of a person must be among the actual children.
> **Example:**
>
> Example 56: Shape with sh:subsetOf between two IRI properties
>
> ex:ParentShape
> a sh:NodeShape ;
> sh:targetNode ex:Bob, ex:Carol ;
> sh:property ex:ParentShape-favoriteChild ;
> .
> ex:ParentShape-favoriteChild
> a sh:PropertyShape ;
> sh:path ex:favoriteChild ;
> sh:subsetOf ex:child ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:ParentShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:ParentShape-favoriteChild"
> 			},
> 			"sh:targetNode": [
> 				{
> 					"@id": "ex:Bob"
> 				},
> 				{
> 					"@id": "ex:Carol"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:ParentShape-favoriteChild",
> 			"@type": "sh:PropertyShape",
> 			"sh:path": {
> 				"@id": "ex:favoriteChild"
> 			},
> 			"sh:subsetOf": {
> 				"@id": "ex:child"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Bob
> ex:child "Calvin" ;
> ex:child "Donald" ;
> ex:favoriteChild "Calvin" .
>
> ex:Carol ex:child "Emma" ;
> ex:favoriteChild "Frank" .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Bob",
> 			"ex:child": [
> 				"Calvin",
> 				"Donald"
> 			],
> 			"ex:favoriteChild": "Calvin"
> 		},
> 		{
> 			"@id": "ex:Carol",
> 			"ex:child": "Emma",
> 			"ex:favoriteChild": "Frank"
> 		}
> 	]
> }
> ```

###### 6.10.6.4 sh:lessThan

`sh:lessThan` specifies the condition that each value node is smaller than all
the [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) that can be reached from the focus node via the SHACL property path that is the value of `sh:lessThan`.

Constraint Component IRI: `sh:LessThanConstraintComponent`

Parameters:

| Property      | Summary and Syntax Rules                                                                                                                                                                                 |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:lessThan` | The property path to compare the values with. The values of `sh:lessThan` in a shape are well-formed SHACL property paths. Node shapes cannot have any value for `sh:lessThan`. |

TEXTUAL DEFINITION

Let `$lessThan` be a value of `sh:lessThan`, and `$path` be the SHACL property path represented by `$lessThan` in the shapes graph.
Let `$otherNodes` be the set of [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) that can be reached from the focus node via `$path`.
For each pair of a value node and a member of `$otherNodes` where the first value is not less than the second value (based on SPARQL's `<` operator)
or where the two values cannot be compared,
there is a validation result with the value node as `sh:value`.

*The remainder of this section is non-normative.*

The following example illustrates the use of `sh:lessThan` in a shape to specify
that all values of `ex:startDate` are "before" the values of `ex:endDate`.
> **Example:**
>
> Example 57: Shape with sh:lessThan between two IRI properties
>
> ex:LessThanExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:Project1, ex:Project2 ;
> sh:property ex:LessThanExampleShape-startDate ;
> .
> ex:LessThanExampleShape-startDate
> a sh:PropertyShape ;
> sh:path ex:startDate ;
> sh:lessThan ex:endDate ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:LessThanExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:LessThanExampleShape-startDate"
> 			},
> 			"sh:targetNode": [
> 				{
> 					"@id": "ex:Project1"
> 				},
> 				{
> 					"@id": "ex:Project2"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:LessThanExampleShape-startDate",
> 			"@type": "sh:PropertyShape",
> 			"sh:lessThan": {
> 				"@id": "ex:endDate"
> 			},
> 			"sh:path": {
> 				"@id": "ex:startDate"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Project1
> ex:startDate "2024-01-15"^^xsd:date ;
> ex:endDate "2024-06-30"^^xsd:date .
>
> ex:Project2 ex:startDate "2024-09-01"^^xsd:date ;
> ex:endDate "2024-09-01"^^xsd:date .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Project1",
> 			"ex:endDate": {
> 				"@type": "xsd:date",
> 				"@value": "2024-06-30"
> 			},
> 			"ex:startDate": {
> 				"@type": "xsd:date",
> 				"@value": "2024-01-15"
> 			}
> 		},
> 		{
> 			"@id": "ex:Project2",
> 			"ex:endDate": {
> 				"@type": "xsd:date",
> 				"@value": "2024-09-01"
> 			},
> 			"ex:startDate": {
> 				"@type": "xsd:date",
> 				"@value": "2024-09-01"
> 			}
> 		}
> 	]
> }
> ```

###### 6.10.6.5 sh:lessThanOrEquals

`sh:lessThanOrEquals` specifies the condition that each value node is smaller than or equal to
all the [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) that can be reached from the focus node via the SHACL property path that is the value of `sh:lessThanOrEquals`.

Constraint Component IRI: `sh:LessThanOrEqualsConstraintComponent`

Parameters:

| Property              | Summary and Syntax Rules                                                                                                                                                                                 |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:lessThanOrEquals` | The property path to compare the values with. The values of `sh:lessThanOrEquals` in a shape are well-formed SHACL property paths. Node shapes cannot have any value for `sh:lessThanOrEquals`. |

TEXTUAL DEFINITION

Let `$lessThanOrEquals` be a value of `sh:lessThanOrEquals`, and `$path` be the SHACL property path represented by `$lessThanOrEquals` in the shapes graph.
Let `$otherNodes` be the set of [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) that can be reached from the focus node via `$path`.
For each pair of a value node and a member of `$otherNodes` where the first value is not less than or equal to the second value (based on SPARQL's `<=` operator)
or where the two values cannot be compared,
there is a validation result with the value node as `sh:value`.

*The remainder of this section is non-normative.*

The following example illustrates the use of `sh:lessThanOrEquals` in a shape to specify
that the values of `ex:startDate` are not after the values of `ex:endDate`.
Unlike with `sh:lessThan`, a project may end on the day it starts.
> **Example:**
>
> Example 58: Shape with sh:lessThanOrEquals between two IRI properties
>
> ex:LessThanOrEqualsExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:Project2, ex:Project3 ;
> sh:property ex:LessThanOrEqualsExampleShape-startDate ;
> .
> ex:LessThanOrEqualsExampleShape-startDate
> a sh:PropertyShape ;
> sh:path ex:startDate ;
> sh:lessThanOrEquals ex:endDate ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:LessThanOrEqualsExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:LessThanOrEqualsExampleShape-startDate"
> 			},
> 			"sh:targetNode": [
> 				{
> 					"@id": "ex:Project2"
> 				},
> 				{
> 					"@id": "ex:Project3"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:LessThanOrEqualsExampleShape-startDate",
> 			"@type": "sh:PropertyShape",
> 			"sh:lessThanOrEquals": {
> 				"@id": "ex:endDate"
> 			},
> 			"sh:path": {
> 				"@id": "ex:startDate"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Project2
> ex:startDate "2024-09-01"^^xsd:date ;
> ex:endDate "2024-09-01"^^xsd:date .
>
> ex:Project3 ex:startDate "2024-12-01"^^xsd:date ;
> ex:endDate "2024-11-01"^^xsd:date .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Project2",
> 			"ex:endDate": {
> 				"@type": "xsd:date",
> 				"@value": "2024-09-01"
> 			},
> 			"ex:startDate": {
> 				"@type": "xsd:date",
> 				"@value": "2024-09-01"
> 			}
> 		},
> 		{
> 			"@id": "ex:Project3",
> 			"ex:endDate": {
> 				"@type": "xsd:date",
> 				"@value": "2024-11-01"
> 			},
> 			"ex:startDate": {
> 				"@type": "xsd:date",
> 				"@value": "2024-12-01"
> 			}
> 		}
> 	]
> }
> ```

##### 6.10.7 Logical Constraint Components

The constraint components in this section implement the common logical operators *and*, *or* and *not*, as well as a variation of *exclusive or*.

###### 6.10.7.1 sh:not

`sh:not` specifies the condition that each value node cannot conform to a given shape.
This is comparable to negation and the logical "not" operator.

Constraint Component IRI: `sh:NotConstraintComponent`

Parameters:

| Property | Summary and Syntax Rules                                                                                                                                                                   |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `sh:not` | The shape to negate. The values of `sh:not` in a shape must be well-formed shapes. |

TEXTUAL DEFINITION

Let `$not` be a value of `sh:not`.
For each value node `v`:
A failure *MUST* be produced if the conformance checking of `v` against
the shape `$not` produces a failure.
Otherwise, if `v` conforms to the shape `$not`,
there is a validation result with `v` as `sh:value`.

*The remainder of this section is non-normative.*

The following example illustrates the use of `sh:not` in a shape to specify the condition
that certain focus nodes cannot have any value of `ex:property`.
> **Example:**
>
> Example 59: Shape with sh:not to specify that certain focus nodes cannot have any value of a property
>
> ex:NotExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:InvalidInstance1 ;
> sh:not [
> a sh:PropertyShape ;
> sh:path ex:property ;
> sh:minCount 1 ;
> ] .
>
> ```
> {
> 	"@id": "ex:NotExampleShape",
> 	"@type": "sh:NodeShape",
> 	"sh:not": {
> 		"@type": "sh:PropertyShape",
> 		"sh:minCount": {
> 			"@type": "xsd:integer",
> 			"@value": "1"
> 		},
> 		"sh:path": {
> 			"@id": "ex:property"
> 		}
> 	},
> 	"sh:targetNode": {
> 		"@id": "ex:InvalidInstance1"
> 	}
> }
> ```
>
> ex:InvalidInstance1 ex:property "Some value" .
>
> ```
> {
> 	"@id": "ex:InvalidInstance1",
> 	"ex:property": "Some value"
> }
> ```

###### 6.10.7.2 sh:and

`sh:and` specifies the condition that each value node conforms to all provided shapes.
This is comparable to conjunction and the logical "and" operator.

Constraint Component IRI: `sh:AndConstraintComponent`

Parameters:

| Property | Summary and Syntax Rules                                                                                                                                                                                 |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:and` | A SHACL list of shapes to validate the value nodes against. Each value of `sh:and` in a shape is a SHACL list. Each member of such list must be a well-formed shape. |

TEXTUAL DEFINITION

Let `$and` be a value of `sh:and`.
For each value node `v`:
A failure *MUST* be produced if the conformance checking of `v` against any of the members of `$and` produces a failure.
Otherwise, if `v` does not conform to each member of `$and`,
there is a validation result with `v` as `sh:value`.

*The remainder of this section is non-normative.*

Note that although `sh:and` has a SHACL list of shapes as its value,
the order of those shapes does not impact the validation results.
For implementations that use shortcut evaluation semantics, the order may impact the efficiency of validation.
It is recommended to put earlier in the list constraints that are easier to evaluate, or are more likely to fail.

The following example illustrates the use of `sh:and` in a shape to specify the condition
that certain focus nodes have exactly one value of `ex:property`.
This is achieved via the conjunction of a separate named shape (`ex:SuperShape`) which specifies
the minimum count, and a property shape that additionally specifies the maximum count.
As shown here, `sh:and` can be used to implement a specialization mechanism between shapes.
> **Example:**
>
> Example 60: Example of the use of sh:and
>
> ex:SuperShape
> a sh:NodeShape ;
> sh:property [
> sh:path ex:property ;
> sh:minCount 1 ;
> ] ;
> .
> ex:ExampleAndShape
> a sh:NodeShape ;
> sh:targetNode ex:ValidInstance, ex:InvalidInstance ;
> sh:and (
> ex:SuperShape
> [
> sh:path ex:property ;
> sh:maxCount 1 ;
> ]
> ) ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:ExampleAndShape",
> 			"@type": "sh:NodeShape",
> 			"sh:and": {
> 				"@list": [
> 					{
> 						"@id": "ex:SuperShape"
> 					},
> 					{
> 						"sh:maxCount": {
> 							"@type": "xsd:integer",
> 							"@value": "1"
> 						},
> 						"sh:path": {
> 							"@id": "ex:property"
> 						}
> 					}
> 				]
> 			},
> 			"sh:targetNode": [
> 				{
> 					"@id": "ex:ValidInstance"
> 				},
> 				{
> 					"@id": "ex:InvalidInstance"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:SuperShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"sh:minCount": {
> 					"@type": "xsd:integer",
> 					"@value": "1"
> 				},
> 				"sh:path": {
> 					"@id": "ex:property"
> 				}
> 			}
> 		}
> 	]
> }
> ```
>
> ex:ValidInstance
> ex:property "One" .
>
> # Invalid: more than one property
> ex:InvalidInstance ex:property "One" ;
> ex:property "Two" .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:InvalidInstance",
> 			"ex:property": [
> 				"One",
> 				"Two"
> 			]
> 		},
> 		{
> 			"@id": "ex:ValidInstance",
> 			"ex:property": "One"
> 		}
> 	]
> }
> ```

###### 6.10.7.3 sh:or

`sh:or` specifies the condition that each value node conforms to at least one of the provided shapes.
This is comparable to disjunction and the logical "or" operator.

Constraint Component IRI: `sh:OrConstraintComponent`

Parameters:

| Property | Summary and Syntax Rules                                                                                                                                                                                 |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:or`  | A SHACL list of shapes to validate the value nodes against. Each value of `sh:or` in a shape is a SHACL list. Each member of such list must be a well-formed shape. |

TEXTUAL DEFINITION

Let `$or` be a value of `sh:or`.
For each value node `v`:
A failure *MUST* be produced if the conformance checking of `v` against any of the members of `$or` produces a failure.
Otherwise, if `v` conforms to none of the members of `$or` there is a validation result with `v` as `sh:value`.

*The remainder of this section is non-normative.*

Note that although `sh:or` has a SHACL list of shapes as its value,
the order of those shapes does not impact the validation results.
For implementations that use shortcut evaluation semantics, the order may impact the efficiency of validation.
It is recommended to put earlier in the list constraints that are easier to evaluate, or are more likely to succeed.

The following example illustrates the use of `sh:or` in a shape to specify the condition
that certain focus nodes have at least one value of `ex:firstName` or at least one value of `ex:givenName`.
> **Example:**
>
> Example 61: Example of the use of sh:or
>
> ex:OrConstraintExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:Bob ;
> sh:or (
> [
> sh:path ex:firstName ;
> sh:minCount 1 ;
> ]
> [
> sh:path ex:givenName ;
> sh:minCount 1 ;
> ]
> ) ;
> .
>
> ```
> {
> 	"@id": "ex:OrConstraintExampleShape",
> 	"@type": "sh:NodeShape",
> 	"sh:or": {
> 		"@list": [
> 			{
> 				"sh:minCount": {
> 					"@type": "xsd:integer",
> 					"@value": "1"
> 				},
> 				"sh:path": {
> 					"@id": "ex:firstName"
> 				}
> 			},
> 			{
> 				"sh:minCount": {
> 					"@type": "xsd:integer",
> 					"@value": "1"
> 				},
> 				"sh:path": {
> 					"@id": "ex:givenName"
> 				}
> 			}
> 		]
> 	},
> 	"sh:targetNode": {
> 		"@id": "ex:Bob"
> 	}
> }
> ```
>
> ex:Bob ex:firstName "Robert" .
>
> ```
> {
> 	"@id": "ex:Bob",
> 	"ex:firstName": "Robert"
> }
> ```

The next example shows how `sh:or` can be used in a property shape to state that the values of
the given property `ex:address` may be either literals with datatype `xsd:string` or SHACL instances of the class `ex:Address`.
> **Example:**
>
> Example 62: Example of the use of sh:or in a property shape
>
> ex:PersonAddressShape
> a sh:NodeShape ;
> sh:targetClass ex:Person ;
> sh:property ex:PersonAddressShape-address ;
> .
> ex:PersonAddressShape-address
> a sh:PropertyShape ;
> sh:path ex:address ;
> sh:or (
> [
> sh:datatype xsd:string ;
> ]
> [
> sh:class ex:Address ;
> ]
> )
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:PersonAddressShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:PersonAddressShape-address"
> 			},
> 			"sh:targetClass": {
> 				"@id": "ex:Person"
> 			}
> 		},
> 		{
> 			"@id": "ex:PersonAddressShape-address",
> 			"@type": "sh:PropertyShape",
> 			"sh:or": {
> 				"@list": [
> 					{
> 						"sh:datatype": {
> 							"@id": "xsd:string"
> 						}
> 					},
> 					{
> 						"sh:class": {
> 							"@id": "ex:Address"
> 						}
> 					}
> 				]
> 			},
> 			"sh:path": {
> 				"@id": "ex:address"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Bob ex:address "123 Prinzengasse, Vaduz, Liechtenstein" .
>
> ```
> {
> 	"@id": "ex:Bob",
> 	"ex:address": "123 Prinzengasse, Vaduz, Liechtenstein"
> }
> ```

Note that all constraints in SHACL get ANDed for execution. Consider the following example:
> **Example:**
>
> Example 63: Example of the use of sh:or to specify a condition that is a conjunction of disjunctions
>
> ex:shapeRoot a sh:NodeShape;
> sh:or
> (ex:shapeA ex:shapeB),
> (ex:shapeC ex:shapeD).
>
> ```
> {
> 	"@id": "ex:shapeRoot",
> 	"@type": "sh:NodeShape",
> 	"sh:or": [
> 		{
> 			"@list": [
> 				{
> 					"@id": "ex:shapeA"
> 				},
> 				{
> 					"@id": "ex:shapeB"
> 				}
> 			]
> 		},
> 		{
> 			"@list": [
> 				{
> 					"@id": "ex:shapeC"
> 				},
> 				{
> 					"@id": "ex:shapeD"
> 				}
> 			]
> 		}
> 	]
> }
> ```

The correct interpretation is (`shapeA` OR `shapeB`) AND (`shapeC` OR `shapeD`).
The target nodes need to conform to `shapeA` or `shapeB`, and then also `shapeC` or `shapeD`.

###### 6.10.7.4 sh:xone

`sh:xone` specifies the condition that each value node conforms to *exactly one* of the provided shapes.

Constraint Component IRI: `sh:XoneConstraintComponent`

Parameters:

| Property  | Summary and Syntax Rules                                                                                                                                                                                 |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:xone` | A SHACL list of shapes to validate the value nodes against. Each value of `sh:xone` in a shape is a SHACL list. Each member of such list must be a well-formed shape. Each such list **SHOULD** have at least one member. |

TEXTUAL DEFINITION

Let `$xone` be a value of `sh:xone`.
For each value node `v` let `N` be the number of the shapes that are members of `$xone` where `v` conforms to the shape.
A failure *MUST* be produced if the conformance checking of `v` against any of the members produces a failure.
Otherwise, if `N` is not exactly `1`,
there is a validation result with `v` as `sh:value`.

*The remainder of this section is non-normative.*

Note that although `sh:xone` has a SHACL list of shapes as its value,
the order of those shapes does not impact the validation results.

The following example illustrates the use of `sh:xone` in a shape to specify the condition
that certain focus nodes must either have a value for `ex:fullName` or values for `ex:firstName` and `ex:lastName`, but not both.
> **Example:**
>
> Example 64: Example of the use of sh:xone to specify that exactly one of two alternatives must hold
>
> ex:XoneConstraintExampleShape
> a sh:NodeShape ;
> sh:targetClass ex:Person ;
> sh:xone (
> [
> sh:property [
> sh:path ex:fullName ;
> sh:minCount 1 ;
> ]
> ]
> [
> sh:property [
> sh:path ex:firstName ;
> sh:minCount 1 ;
> ] ;
> sh:property [
> sh:path ex:lastName ;
> sh:minCount 1 ;
> ]
> ]
> ) ;
> .
>
> ```
> {
> 	"@id": "ex:XoneConstraintExampleShape",
> 	"@type": "sh:NodeShape",
> 	"sh:targetClass": {
> 		"@id": "ex:Person"
> 	},
> 	"sh:xone": {
> 		"@list": [
> 			{
> 				"sh:property": {
> 					"sh:minCount": {
> 						"@type": "xsd:integer",
> 						"@value": "1"
> 					},
> 					"sh:path": {
> 						"@id": "ex:fullName"
> 					}
> 				}
> 			},
> 			{
> 				"sh:property": [
> 					{
> 						"sh:minCount": {
> 							"@type": "xsd:integer",
> 							"@value": "1"
> 						},
> 						"sh:path": {
> 							"@id": "ex:firstName"
> 						}
> 					},
> 					{
> 						"sh:minCount": {
> 							"@type": "xsd:integer",
> 							"@value": "1"
> 						},
> 						"sh:path": {
> 							"@id": "ex:lastName"
> 						}
> 					}
> 				]
> 			}
> 		]
> 	}
> }
> ```
>
> ex:Bob a ex:Person ;
> ex:firstName "Robert" ;
> ex:lastName "Coin" .
>
> ex:Carla a ex:Person ;
> ex:fullName "Carla Miller" .
>
> ex:Dory a ex:Person ;
> ex:firstName "Dory" ;
> ex:lastName "Dunce" ;
> ex:fullName "Dory Dunce" .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Bob",
> 			"@type": "ex:Person",
> 			"ex:firstName": "Robert",
> 			"ex:lastName": "Coin"
> 		},
> 		{
> 			"@id": "ex:Carla",
> 			"@type": "ex:Person",
> 			"ex:fullName": "Carla Miller"
> 		},
> 		{
> 			"@id": "ex:Dory",
> 			"@type": "ex:Person",
> 			"ex:firstName": "Dory",
> 			"ex:fullName": "Dory Dunce",
> 			"ex:lastName": "Dunce"
> 		}
> 	]
> }
> ```

##### 6.10.8 Shape-based Constraint Components

The constraint components in this section can be used to specify complex conditions
by validating the value nodes against certain shapes.

###### 6.10.8.1 sh:node

`sh:node` specifies the condition that each value node conforms to the given node shape.

Constraint Component IRI: `sh:NodeConstraintComponent`

Parameters:

| Property  | Summary and Syntax Rules                                                                                                                                                                                 |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:node` | The node shape that all value nodes need to conform to. The values of `sh:node` in a shape must be well-formed node shapes. |

TEXTUAL DEFINITION

Let `$node` be a value of `sh:node`.
For each value node `v`:
A failure *MUST* be produced if the conformance checking of `v` against `$node` produces a failure.
Otherwise, if `v` does not conform to `$node`,
there is a validation result with `v` as `sh:value`.

*The remainder of this section is non-normative.*

The following example illustrates the use of `sh:node` in property shapes.
All values of the property `ex:address` must fulfill the
constraints expressed by the shape `ex:AddressShape`.
> **Example:**
>
> Example 65: Example of sh:node in a property shape
>
> ex:AddressShape
> a sh:NodeShape ;
> sh:property ex:AddressShape-postalCode ;
> .
> ex:AddressShape-postalCode
> a sh:PropertyShape ;
> sh:path ex:postalCode ;
> sh:datatype xsd:string ;
> sh:maxCount 1 ;
> .
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:targetClass ex:Person ;
> sh:property ex:PersonShape-address ;
> .
> ex:PersonShape-address
> a sh:PropertyShape ;
> sh:path ex:address ;
> sh:minCount 1 ;
> sh:node ex:AddressShape ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:AddressShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:AddressShape-postalCode"
> 			}
> 		},
> 		{
> 			"@id": "ex:AddressShape-postalCode",
> 			"@type": "sh:PropertyShape",
> 			"sh:datatype": {
> 				"@id": "xsd:string"
> 			},
> 			"sh:maxCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:path": {
> 				"@id": "ex:postalCode"
> 			}
> 		},
> 		{
> 			"@id": "ex:PersonShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:PersonShape-address"
> 			},
> 			"sh:targetClass": {
> 				"@id": "ex:Person"
> 			}
> 		},
> 		{
> 			"@id": "ex:PersonShape-address",
> 			"@type": "sh:PropertyShape",
> 			"sh:minCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:node": {
> 				"@id": "ex:AddressShape"
> 			},
> 			"sh:path": {
> 				"@id": "ex:address"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Bob a ex:Person ;
> ex:address ex:BobsAddress .
>
> ex:BobsAddress
> ex:postalCode "1234" .
>
> ex:Reto a ex:Person ;
> ex:address ex:RetosAddress .
>
> ex:RetosAddress
> ex:postalCode 5678 .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Bob",
> 			"@type": "ex:Person",
> 			"ex:address": {
> 				"@id": "ex:BobsAddress"
> 			}
> 		},
> 		{
> 			"@id": "ex:BobsAddress",
> 			"ex:postalCode": "1234"
> 		},
> 		{
> 			"@id": "ex:Reto",
> 			"@type": "ex:Person",
> 			"ex:address": {
> 				"@id": "ex:RetosAddress"
> 			}
> 		},
> 		{
> 			"@id": "ex:RetosAddress",
> 			"ex:postalCode": {
> 				"@type": "xsd:integer",
> 				"@value": "5678"
> 			}
> 		}
> 	]
> }
> ```
>
> [
> a sh:ValidationReport ;
> sh:conforms false ;
> sh:result [
> a sh:ValidationResult ;
> sh:resultSeverity sh:Violation ;
> sh:focusNode ex:Reto ;
> sh:resultPath ex:address ;
> sh:value ex:RetosAddress ;
> sh:resultMessage "Value does not conform to shape ex:AddressShape."@en ;
> sh:sourceConstraintComponent sh:NodeConstraintComponent ;
> sh:sourceShape ex:PersonShape-address ;
> ] ;
> ] .
>
> ```
> {
> 	"@type": "sh:ValidationReport",
> 	"sh:conforms": {
> 		"@type": "xsd:boolean",
> 		"@value": "false"
> 	},
> 	"sh:result": {
> 		"@type": "sh:ValidationResult",
> 		"sh:focusNode": {
> 			"@id": "ex:Reto"
> 		},
> 		"sh:resultMessage": {
> 			"@language": "en",
> 			"@value": "Value does not conform to shape ex:AddressShape."
> 		},
> 		"sh:resultPath": {
> 			"@id": "ex:address"
> 		},
> 		"sh:resultSeverity": {
> 			"@id": "sh:Violation"
> 		},
> 		"sh:sourceConstraintComponent": {
> 			"@id": "sh:NodeConstraintComponent"
> 		},
> 		"sh:sourceShape": {
> 			"@id": "ex:PersonShape-address"
> 		},
> 		"sh:value": {
> 			"@id": "ex:RetosAddress"
> 		}
> 	}
> }
> ```

The following example illustrates the use of `sh:node` in node shapes.
> **Example:**
>
> Example 66: Example of sh:node in node shapes
>
> ex:PostalCodeShape
> a sh:NodeShape ;
> rdfs:label "Postal code"@en ;
> rdfs:comment "General constraints for postal codes around the world."@en ;
> sh:datatype xsd:string ;
> sh:minLength 3 ;
> .
> ex:AustralianPostalCode
> a sh:NodeShape ;
> rdfs:label "Postal code (Australia)"@en ;
> rdfs:comment "Constraints that specialize those from ex:PostalCodeShape."@en ;
> sh:intent "Australian postal codes consist of 4 digits."@en ;
> sh:pattern "^\\\d{4}$" ;
> sh:minLength 4 ;
> sh:maxLength 4 ; **sh:node ex:PostalCodeShape** ;
> .
> ex:USZipCode
> a sh:NodeShape ;
> rdfs:label "Zip code (USA)"@en ;
> rdfs:comment "Constraints that specialize those from ex:PostalCodeShape."@en ;
> sh:intent "US zip codes are either 5 digits or 5 plus 4 with a dash in between."@en ;
> sh:pattern "^\\\d{5}(-\\\d{4})?$" ;
> sh:minLength 5 ;
> sh:maxLength 10 ; **sh:node ex:PostalCodeShape** ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:AustralianPostalCode",
> 			"@type": "sh:NodeShape",
> 			"rdfs:comment": {
> 				"@language": "en",
> 				"@value": "Constraints that specialize those from ex:PostalCodeShape."
> 			},
> 			"rdfs:label": {
> 				"@language": "en",
> 				"@value": "Postal code (Australia)"
> 			},
> 			"sh:intent": {
> 				"@language": "en",
> 				"@value": "Australian postal codes consist of 4 digits."
> 			},
> 			"sh:maxLength": {
> 				"@type": "xsd:integer",
> 				"@value": "4"
> 			},
> 			"sh:minLength": {
> 				"@type": "xsd:integer",
> 				"@value": "4"
> 			},
> 			"sh:node": {
> 				"@id": "ex:PostalCodeShape"
> 			},
> 			"sh:pattern": "^\\d{4}$"
> 		},
> 		{
> 			"@id": "ex:PostalCodeShape",
> 			"@type": "sh:NodeShape",
> 			"rdfs:comment": {
> 				"@language": "en",
> 				"@value": "General constraints for postal codes around the world."
> 			},
> 			"rdfs:label": {
> 				"@language": "en",
> 				"@value": "Postal code"
> 			},
> 			"sh:datatype": {
> 				"@id": "xsd:string"
> 			},
> 			"sh:minLength": {
> 				"@type": "xsd:integer",
> 				"@value": "3"
> 			}
> 		},
> 		{
> 			"@id": "ex:USZipCode",
> 			"@type": "sh:NodeShape",
> 			"rdfs:comment": {
> 				"@language": "en",
> 				"@value": "Constraints that specialize those from ex:PostalCodeShape."
> 			},
> 			"rdfs:label": {
> 				"@language": "en",
> 				"@value": "Zip code (USA)"
> 			},
> 			"sh:intent": {
> 				"@language": "en",
> 				"@value": "US zip codes are either 5 digits or 5 plus 4 with a dash in between."
> 			},
> 			"sh:maxLength": {
> 				"@type": "xsd:integer",
> 				"@value": "10"
> 			},
> 			"sh:minLength": {
> 				"@type": "xsd:integer",
> 				"@value": "5"
> 			},
> 			"sh:node": {
> 				"@id": "ex:PostalCodeShape"
> 			},
> 			"sh:pattern": "^\\d{5}(-\\d{4})?$"
> 		}
> 	]
> }
> ```
>
> This example defines a general base shape for postal codes and two specializations
> for specific countries.
> The base constraints such as `sh:datatype xsd:string` and `sh:minLength 3` apply to all postal codes.
> The property `sh:node` is used to link the narrower shapes to the broader shape,
> similar to how `rdfs:subClassOf` is used to link a subclass with a superclass.

See 6.7.3 Handling of Recursive Shapes (§6.7.3) on the handling of recursive shapes in SHACL.

###### 6.10.8.2 sh:property

`sh:property` can be used to specify that each value node has a given property shape.

Constraint Component IRI: `sh:PropertyConstraintComponent`

Parameters:

| Property      | Summary and Syntax Rules                                                                                                                                                                                 |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:property` | A property shape that all value nodes need to have. Each value of `sh:property` in a shape must be a well-formed property shape. |

TEXTUAL DEFINITION

Let `$property` be a value of `sh:property`.
For each value node `v`:
A failure *MUST* be produced if the validation of `v` as focus node against the property shape `$property` produces a failure.
Otherwise, the validation results are the results of validating `v` as focus node against the property shape `$property`.

*The remainder of this section is non-normative.*

Note that there is an important difference between `sh:property` and `sh:node`:
If a value node is violating the constraint, then there is only a single validation result for `sh:node` for this value node,
with `sh:NodeConstraintComponent` as its `sh:sourceConstraintComponent`.
On the other hand side, there may be any number of validation results for `sh:property`, and these
will have the individual constraint components of the constraints in the property shape as their values of `sh:sourceConstraintComponent`.

Like with all other validation results, each time a property shape is reached via `sh:property`,
a validation engine *MUST* produce *fresh* validation result nodes.
This includes cases where the same focus node is validated against the same property shape although it is reached via different paths in the shapes graph.

###### 6.10.8.3 sh:someValue

`sh:someValue` specifies the condition that at least one value node conforms to the given shape.

Constraint Component IRI: `sh:SomeValueConstraintComponent`

Parameters:

| Property       | Summary and Syntax Rules                                                                                                                                                                                 |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:someValue` | The shape that at least one of the value nodes needs to conform to. The values of `sh:someValue` in a shape must be well-formed shapes. |

TEXTUAL DEFINITION

Let `$someValue` be a value of `sh:someValue`.
A failure *MUST* be produced if the conformance checking of any value node against `$someValue` produces a failure, unless at least one of the value nodes conforms to `$someValue`.
Otherwise, if none of the value nodes conforms to `$someValue`,
there is a validation result.

*The remainder of this section is non-normative.*

Note that implementations may stop processing value nodes once one of the value nodes has conformed.
Since the order of nodes in the set of value nodes is undefined, there is no guarantee that any node is
reached that would cause a failure.
Therefore, to make processing predictable, failures are silently ignored unless all value nodes have been visited without success.

In the following example, any nodes that conform to `ex:DuckFarmerShape` need to have at least one value
for `ex:tendsAnimal` that is a SHACL instance of `ex:Duck`.
> **Example:**
>
> Example 67: Example of the use of sh:someValue
>
> ex:DuckFarmerShape
> a sh:NodeShape ;
> sh:property ex:DuckFarmerShape-tendsAnimal ;
> .
> ex:DuckFarmerShape-tendsAnimal
> a sh:PropertyShape ;
> sh:path ex:tendsAnimal ;
> sh:someValue [
> sh:class ex:Duck ;
> ] ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:DuckFarmerShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:DuckFarmerShape-tendsAnimal"
> 			}
> 		},
> 		{
> 			"@id": "ex:DuckFarmerShape-tendsAnimal",
> 			"@type": "sh:PropertyShape",
> 			"sh:path": {
> 				"@id": "ex:tendsAnimal"
> 			},
> 			"sh:someValue": {
> 				"sh:class": {
> 					"@id": "ex:Duck"
> 				}
> 			}
> 		}
> 	]
> }
> ```

`sh:someValue` can be regarded as syntactic sugar for a combination of `sh:qualifiedValueShape` and `sh:qualifiedMinCount 1`.

Also note that `sh:someValue` mostly makes sense when used in property shapes.
In node shapes, `sh:someValue` is equivalent to using `sh:node` or `sh:property`.

###### 6.10.8.4 sh:qualifiedValueShape, sh:qualifiedMinCount, sh:qualifiedMaxCount

`sh:qualifiedValueShape` specifies the condition that a specified number of value nodes conforms to the given shape.
Each `sh:qualifiedValueShape` can have: one value for `sh:qualifiedMinCount`, one value for `sh:qualifiedMaxCount`, or one value for each, at the same [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject).

Constraint Component IRIs: `sh:QualifiedMinCountConstraintComponent`, `sh:QualifiedMaxCountConstraintComponent`

Parameters:

| Property                          | Summary and Syntax Rules                                                                                                                                                                                 |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:qualifiedValueShape`          | The shape that the specified number of value nodes needs to conform to. The values of `sh:qualifiedValueShape` in a shape must be well-formed shapes. Node shapes cannot have any value for `sh:qualifiedValueShape`. This is a mandatory parameter of `sh:QualifiedMinCountConstraintComponent` and `sh:QualifiedMaxCountConstraintComponent`. |
| `sh:qualifiedValueShapesDisjoint` | This is an optional parameter of `sh:QualifiedMinCountConstraintComponent` and `sh:QualifiedMaxCountConstraintComponent`. If set to `true` then (for the counting) the value nodes must not conform to any of the sibling shapes. The values of `sh:qualifiedValueShapesDisjoint` in a shape are literals with datatype `xsd:boolean`. |
| `sh:qualifiedMinCount`            | The minimum number of value nodes that conform to the shape. The values of `sh:qualifiedMinCount` in a shape are literals with datatype `xsd:integer`. This is a mandatory parameter of `sh:QualifiedMinCountConstraintComponent`. |
| `sh:qualifiedMaxCount`            | The maximum number of value nodes that can conform to the shape. The values of `sh:qualifiedMaxCount` in a shape are literals with datatype `xsd:integer`. This is a mandatory parameter of `sh:QualifiedMaxCountConstraintComponent`. |

TEXTUAL DEFINITION of Sibling Shapes

Let `Q` be a shape in shapes graph `G` that declares a qualified cardinality constraint
(by having values for `sh:qualifiedValueShape` and at least one of `sh:qualifiedMinCount` or `sh:qualifiedMaxCount`).
Let `ps` be the set of shapes in `G` that have `Q` as a value of `sh:property`.
If `Q` has `true` as a value for `sh:qualifiedValueShapesDisjoint` then
the set of *sibling shapes* for `Q` is defined as the set of all values of the SPARQL property path `sh:property/sh:qualifiedValueShape` for any shape in `ps` minus the value of `sh:qualifiedValueShape` of `Q` itself.
The set of sibling shapes is empty otherwise.

TEXTUAL DEFINITION of sh:qualifiedMinCount

Let `$qualifiedValueShape` be a value of `sh:qualifiedValueShape`.
Let `$qualifiedMinCount` be a parameter value for `sh:qualifiedMinCount`.
Let `C` be the number of value nodes `v` where `v` conforms to `$qualifiedValueShape` and where `v` does not conform to any of the sibling shapes for the *current* shape,
i.e. the shape that `v` is validated against and which has `$qualifiedValueShape` as its value for `sh:qualifiedValueShape`.
A failure *MUST* be produced if any of the said conformance checks produces a failure.
Otherwise, there is a validation result if `C` is less than `$qualifiedMinCount`.
The constraint component for `sh:qualifiedMinCount` is `sh:QualifiedMinCountConstraintComponent`.

TEXTUAL DEFINITION of sh:qualifiedMaxCount

Let `$qualifiedMaxCount` be a parameter value for `sh:qualifiedMaxCount`.
Let `C` be as defined for `sh:qualifiedMinCount` above.
A failure *MUST* be produced if any of the said conformance checks produces a failure.
Otherwise, there is a validation result if `C` is greater than `$qualifiedMaxCount`.
The constraint component for `sh:qualifiedMaxCount` is `sh:QualifiedMaxCountConstraintComponent`.

*The remainder of this section is non-normative.*

The following example shape can be used to specify the condition that the property `ex:parent` has exactly two values,
and at least one of them is female.
> **Example:**
>
> Example 68: Example of the use of sh:qualifiedValueShape, sh:qualifiedMinCount and sh:qualifiedMaxCount to specify qualified cardinality constraints
>
> ex:QualifiedValueShapeExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:QualifiedValueShapeExampleValidResource ;
> sh:property ex:QualifiedValueShapeExampleShape-parent ;
> .
> ex:QualifiedValueShapeExampleShape-parent
> a sh:PropertyShape ;
> sh:path ex:parent ;
> sh:minCount 2 ;
> sh:maxCount 2 ;
> sh:qualifiedValueShape [
> sh:path ex:gender ;
> sh:hasValue ex:female ;
> ] ;
> sh:qualifiedMinCount 1 ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:QualifiedValueShapeExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:QualifiedValueShapeExampleShape-parent"
> 			},
> 			"sh:targetNode": {
> 				"@id": "ex:QualifiedValueShapeExampleValidResource"
> 			}
> 		},
> 		{
> 			"@id": "ex:QualifiedValueShapeExampleShape-parent",
> 			"@type": "sh:PropertyShape",
> 			"sh:maxCount": {
> 				"@type": "xsd:integer",
> 				"@value": "2"
> 			},
> 			"sh:minCount": {
> 				"@type": "xsd:integer",
> 				"@value": "2"
> 			},
> 			"sh:path": {
> 				"@id": "ex:parent"
> 			},
> 			"sh:qualifiedMinCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:qualifiedValueShape": {
> 				"sh:hasValue": {
> 					"@id": "ex:female"
> 				},
> 				"sh:path": {
> 					"@id": "ex:gender"
> 				}
> 			}
> 		}
> 	]
> }
> ```
>
> ex:QualifiedValueShapeExampleValidResource
> ex:parent ex:John ;
> ex:parent ex:Jane .
>
> ex:John
> ex:gender ex:male .
>
> ex:Jane
> ex:gender ex:female .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Jane",
> 			"ex:gender": {
> 				"@id": "ex:female"
> 			}
> 		},
> 		{
> 			"@id": "ex:John",
> 			"ex:gender": {
> 				"@id": "ex:male"
> 			}
> 		},
> 		{
> 			"@id": "ex:QualifiedValueShapeExampleValidResource",
> 			"ex:parent": [
> 				{
> 					"@id": "ex:John"
> 				},
> 				{
> 					"@id": "ex:Jane"
> 				}
> 			]
> 		}
> 	]
> }
> ```

The following example illustrates the use of `sh:qualifiedValueShapesDisjoint` to express that a hand must have at most 5 values of `ex:digit` (expressed using `sh:maxCount`),
and exactly one of them must be an instance of `ex:Thumb` while exactly 4 of them must be an instance of `ex:Finger` but thumbs and fingers must be disjoint.
In other words, on a hand, none of the fingers can also be counted as the thumb.
> **Example:**
>
> Example 69: Example of the use of sh:qualifiedValueShapesDisjoint
>
> ex:HandShape
> a sh:NodeShape ;
> sh:targetClass ex:Hand ;
> sh:property [
> sh:path ex:digit ;
> sh:maxCount 5 ;
> ] ;
> sh:property [
> sh:path ex:digit ;
> sh:qualifiedValueShape [ sh:class ex:Thumb ] ;
> sh:qualifiedValueShapesDisjoint true ;
> sh:qualifiedMinCount 1 ;
> sh:qualifiedMaxCount 1 ;
> ] ;
> sh:property [
> sh:path ex:digit ;
> sh:qualifiedValueShape [ sh:class ex:Finger ] ;
> sh:qualifiedValueShapesDisjoint true ;
> sh:qualifiedMinCount 4 ;
> sh:qualifiedMaxCount 4 ;
> ] ;
> .
>
> ```
> {
> 	"@id": "ex:HandShape",
> 	"@type": "sh:NodeShape",
> 	"sh:property": [
> 		{
> 			"sh:maxCount": {
> 				"@type": "xsd:integer",
> 				"@value": "5"
> 			},
> 			"sh:path": {
> 				"@id": "ex:digit"
> 			}
> 		},
> 		{
> 			"sh:path": {
> 				"@id": "ex:digit"
> 			},
> 			"sh:qualifiedMaxCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:qualifiedMinCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:qualifiedValueShape": {
> 				"sh:class": {
> 					"@id": "ex:Thumb"
> 				}
> 			},
> 			"sh:qualifiedValueShapesDisjoint": {
> 				"@type": "xsd:boolean",
> 				"@value": "true"
> 			}
> 		},
> 		{
> 			"sh:path": {
> 				"@id": "ex:digit"
> 			},
> 			"sh:qualifiedMaxCount": {
> 				"@type": "xsd:integer",
> 				"@value": "4"
> 			},
> 			"sh:qualifiedMinCount": {
> 				"@type": "xsd:integer",
> 				"@value": "4"
> 			},
> 			"sh:qualifiedValueShape": {
> 				"sh:class": {
> 					"@id": "ex:Finger"
> 				}
> 			},
> 			"sh:qualifiedValueShapesDisjoint": {
> 				"@type": "xsd:boolean",
> 				"@value": "true"
> 			}
> 		}
> 	],
> 	"sh:targetClass": {
> 		"@id": "ex:Hand"
> 	}
> }
> ```

###### 6.10.8.5 sh:reifierShape, sh:reificationRequired

`sh:reifierShape` can be used to link a property shape with one or more node shapes.
Any [reifier](https://www.w3.org/TR/rdf12-concepts/#dfn-reifier) must conform to these node shapes.

Constraint Component IRI: `sh:ReifierShapeConstraintComponent`

Parameters:

| Property                 | Summary and Syntax Rules                                                                                                                                                                                 |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:reifierShape`        | The node shape that a reifier for this triple must conform to. The values of `sh:reifierShape` must be well-formed node shapes. If a value for `sh:reifierShape` is given, `sh:path` values are constrained to IRIs. |
| `sh:reificationRequired` | This is an optional parameter of `sh:ReifierShapeConstraintComponent`. If set to `true`, there must be at least one reification value for the focus node/path combination in the data graph. The values of `sh:reificationRequired` in a shape are literals with datatype `xsd:boolean`. |

TEXTUAL DEFINITION

Let `$reifierShape` be a value of `sh:reifierShape`,
let `$reificationRequired` be the value of `sh:reificationRequired` (if any),
and let `$path` be the value of `sh:path` of the property shape.
For each value node `v`, let `t` be the [triple term](https://www.w3.org/TR/rdf12-concepts/#dfn-triple-term) (focus node, `$path`, `v`),
and let the reifiers of `t` be the [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) `r` for which the data graph contains the [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) `r rdf:reifies t`.

For each reifier `r` of `t`, a failure *MUST* be produced if validating `r` as focus node against the node shape `$reifierShape` produces a failure.
Otherwise, for each reifier `r` of `t` that does not conform to `$reifierShape`,
there is a validation result with `v` as `sh:value`.

If `$reificationRequired` is `true` and `t` has no reifiers,
there is a validation result with `v` as `sh:value`.

*The remainder of this section is non-normative.*
> **Example:**
>
> Example 70: Example of sh:reifierShape and sh:reificationRequired
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:targetClass ex:Person ;
> sh:property ex:PersonShape-age ;
> .
> ex:PersonShape-age
> a sh:PropertyShape ;
> sh:path ex:age ;
> sh:datatype xsd:integer ;
> sh:minCount 1 ;
> sh:maxCount 1 ;
> sh:reifierShape ex:ProvenanceShape ;
> sh:reificationRequired true ;
> .
>
> ex:ProvenanceShape
> a sh:NodeShape ;
> sh:property ex:ProvenanceShape-date ;
> sh:property ex:ProvenanceShape-author ;
> .
> ex:ProvenanceShape-date
> a sh:PropertyShape ;
> sh:path ex:date ;
> sh:datatype xsd:date ;
> sh:minCount 1 ;
> sh:maxCount 1 ;
> .
> ex:ProvenanceShape-author
> a sh:PropertyShape ;
> sh:path ex:author ;
> sh:nodeKind sh:IRI ;
> sh:minCount 1 ;
> sh:maxCount 1 ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:PersonShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:PersonShape-age"
> 			},
> 			"sh:targetClass": {
> 				"@id": "ex:Person"
> 			}
> 		},
> 		{
> 			"@id": "ex:PersonShape-age",
> 			"@type": "sh:PropertyShape",
> 			"sh:datatype": {
> 				"@id": "xsd:integer"
> 			},
> 			"sh:maxCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:minCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:path": {
> 				"@id": "ex:age"
> 			},
> 			"sh:reificationRequired": {
> 				"@type": "xsd:boolean",
> 				"@value": "true"
> 			},
> 			"sh:reifierShape": {
> 				"@id": "ex:ProvenanceShape"
> 			}
> 		},
> 		{
> 			"@id": "ex:ProvenanceShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": [
> 				{
> 					"@id": "ex:ProvenanceShape-date"
> 				},
> 				{
> 					"@id": "ex:ProvenanceShape-author"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:ProvenanceShape-author",
> 			"@type": "sh:PropertyShape",
> 			"sh:maxCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:minCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:nodeKind": {
> 				"@id": "sh:IRI"
> 			},
> 			"sh:path": {
> 				"@id": "ex:author"
> 			}
> 		},
> 		{
> 			"@id": "ex:ProvenanceShape-date",
> 			"@type": "sh:PropertyShape",
> 			"sh:datatype": {
> 				"@id": "xsd:date"
> 			},
> 			"sh:maxCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:minCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:path": {
> 				"@id": "ex:date"
> 			}
> 		}
> 	]
> }
> ```
>
> In this example the shape `ex:PersonShape` states that all instances of `ex:Person` must reify its values of `ex:age` with a reifier that conforms to the shape `ex:ProvenanceShape`, i.e. it needs to specify an `ex:date` and an `ex:author`.
>
> ex:Bob
> a ex:Person ;
> ex:age 23 {|
> ex:date "2019-12-05"^^xsd:date ;
> ex:author ex:Claire
> |}
> .

##### 6.10.9 Other Constraint Components

This section enumerates Core constraint components that do not fit into the other categories.

###### 6.10.9.1 sh:closed, sh:ignoredProperties

The RDF data model offers a huge amount of flexibility.
Any node can in principle have values for any property.
However, in some cases it makes sense to specify conditions on which properties can be applied to nodes.
The SHACL Core language includes a property called `sh:closed` that can be used to
specify the condition that each value node has values only for those properties that have been explicitly enumerated via the property shapes specified for the shape via `sh:property`.

Constraint Component IRI: `sh:ClosedConstraintComponent`

Parameters:

| Property               | Summary and Syntax Rules                                                                                                                                                                                 |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:closed`            | Set to `true` to close the shape. The values of `sh:closed` in a shape are literals with datatype `xsd:boolean` or the [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) `sh:ByTypes`.                |
| `sh:ignoredProperties` | Optional SHACL list of properties that are also permitted in addition to those explicitly enumerated via `sh:property`. The values of `sh:ignoredProperties` in a shape must be SHACL lists. Each member of such a list must be an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri). |

TEXTUAL DEFINITION

Let `$closed` be a parameter value for `sh:closed`.
Let `$ignoredProperties` be a value for `sh:ignoredProperties`.

If `$closed` is `true` or `sh:ByTypes` and `P` is the set of properties defined below,
then there is a validation result for each [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) that has a value node as its [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) and a [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate) that is not in `P`.
If `$ignoredProperties` has a value then the properties enumerated as members of this SHACL list are also permitted for the value node.
The validation result *MUST* have the [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate) of the triple as its `sh:resultPath`,
and the [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) of the triple as its `sh:value`.

If `$closed` is `true`, then `P` is the set of [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) properties
that can be reached from the current shape via the SPARQL path `sh:property/sh:path`.

If `$closed` is `sh:ByTypes`, then `P` is the set of [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) properties
that can be reached from the value node via the following algorithm, plus `rdf:type`:

```
function collectProperties(S)
    add all IRI properties that can be reached from S via the SPARQL path
            sh:property/sh:path
    if S is a SHACL instance of rdfs:Class in the shapes graph {
        for each triple in the shapes graph matching (S rdfs:subClassOf ?o)
            collectProperties(?o)
        for each triple in the shapes graph matching (?s sh:targetClass S)
            collectProperties(?s)
    }
    if S is a SHACL instance of sh:NodeShape in the shapes graph
        for each triple in the shapes graph matching (S sh:node ?o)
            collectProperties(?o)

for each rdf:type T of the value node in the data graph
    collectProperties(T)
```

Note that implementations need to avoid infinite loops in the algorithm above by preventing
it from visiting the same `S` twice.

*The remainder of this section is non-normative.*

The following example illustrates the use of `sh:closed` in a shape to specify the condition
that certain focus nodes only have values for `ex:firstName` and `ex:lastName`.
The "ignored" property `rdf:type` would also be allowed.
> **Example:**
>
> Example 71: Example of the use of sh:closed and sh:ignoredProperties
>
> ex:ClosedShapeExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:Alice, ex:Bob ;
> sh:closed true ;
> sh:ignoredProperties (rdf:type) ;
> sh:property [
> sh:path ex:firstName ;
> ] ;
> sh:property [
> sh:path ex:lastName ;
> ] ;
> .
>
> ```
> {
> 	"@id": "ex:ClosedShapeExampleShape",
> 	"@type": "sh:NodeShape",
> 	"sh:closed": {
> 		"@type": "xsd:boolean",
> 		"@value": "true"
> 	},
> 	"sh:ignoredProperties": {
> 		"@list": [
> 			{
> 				"@id": "rdf:type"
> 			}
> 		]
> 	},
> 	"sh:property": [
> 		{
> 			"sh:path": {
> 				"@id": "ex:firstName"
> 			}
> 		},
> 		{
> 			"sh:path": {
> 				"@id": "ex:lastName"
> 			}
> 		}
> 	],
> 	"sh:targetNode": [
> 		{
> 			"@id": "ex:Alice"
> 		},
> 		{
> 			"@id": "ex:Bob"
> 		}
> 	]
> }
> ```
>
> ex:Alice
> ex:firstName "Alice" .
>
> ex:Bob ex:firstName "Bob" ;
> ex:middleInitial "J" .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"ex:firstName": "Alice"
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"ex:firstName": "Bob",
> 			"ex:middleInitial": "J"
> 		}
> 	]
> }
> ```

The use case for `sh:closed sh:ByTypes` includes properties that are declared
in superclasses of the types of the current value node (via `rdfs:subClassOf`),
as well as other shapes that are linked to those types via `sh:targetClass` and
the shapes that can be reached from one node shape to the other via `sh:node`.
Examples for `sh:ByTypes` can be found in the test case library: [closed-003.ttl](https://w3c.github.io/data-shapes/shacl12-test-suite/tests/core/node/closed-003.ttl), [closed-004.ttl](https://w3c.github.io/data-shapes/shacl12-test-suite/tests/core/node/closed-004.ttl).

###### 6.10.9.2 sh:hasValue

`sh:hasValue` specifies the condition that at least one value node is equal to the given RDF term.

Constraint Component IRI: `sh:HasValueConstraintComponent`

Parameters:

| Property      | Summary and Syntax Rules   |
| ------------- | -------------------------- |
| `sh:hasValue` | A specific required value. |

TEXTUAL DEFINITION

Let `$hasValue` be a parameter value for `sh:hasValue`.
If the RDF term `$hasValue` is not among the value nodes,
there is a validation result.

*The remainder of this section is non-normative.*
> **Example:**
>
> Example 72: Example of the use of sh:hasValue
>
> ex:StanfordGraduate
> a sh:NodeShape ;
> sh:targetNode ex:Alice, ex:Bob ;
> sh:property ex:StanfordGraduate-alumniOf ;
> .
> ex:StanfordGraduate-alumniOf
> a sh:PropertyShape ;
> sh:path ex:alumniOf ;
> sh:hasValue ex:Stanford ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:StanfordGraduate",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:StanfordGraduate-alumniOf"
> 			},
> 			"sh:targetNode": [
> 				{
> 					"@id": "ex:Alice"
> 				},
> 				{
> 					"@id": "ex:Bob"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:StanfordGraduate-alumniOf",
> 			"@type": "sh:PropertyShape",
> 			"sh:hasValue": {
> 				"@id": "ex:Stanford"
> 			},
> 			"sh:path": {
> 				"@id": "ex:alumniOf"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Alice
> ex:alumniOf ex:Harvard ;
> ex:alumniOf ex:Stanford .
>
> ex:Bob ex:alumniOf ex:Harvard .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Alice",
> 			"ex:alumniOf": [
> 				{
> 					"@id": "ex:Harvard"
> 				},
> 				{
> 					"@id": "ex:Stanford"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:Bob",
> 			"ex:alumniOf": {
> 				"@id": "ex:Harvard"
> 			}
> 		}
> 	]
> }
> ```

###### 6.10.9.3 sh:in

`sh:in` specifies the condition that each value node is a member of a provided SHACL list.

Constraint Component IRI: `sh:InConstraintComponent`

Parameters:

| Property | Summary and Syntax Rules                                                                                                                                                                                 |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:in`  | A SHACL list that has the allowed values as members. Each value of `sh:in` in a shape is a SHACL list. A shape has at most one value for `sh:in`. Each such list **SHOULD** have at least one member. |

TEXTUAL DEFINITION

Let `$in` be a value of `sh:in`.
For each value node that is not a member of `$in`,
there is a validation result with the value node as `sh:value`.

*The remainder of this section is non-normative.*

Note that matching of literals needs to be exact, e.g. `"04"^^xsd:byte` does not match `"4"^^xsd:integer`.
> **Example:**
>
> Example 73: Example of the use of sh:in
>
> ex:InExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:RainbowPony, ex:GrayPony ;
> sh:property ex:InExampleShape-color ;
> .
> ex:InExampleShape-color
> a sh:PropertyShape ;
> sh:path ex:color ;
> sh:in ( ex:Pink ex:Purple ) ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:InExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:InExampleShape-color"
> 			},
> 			"sh:targetNode": [
> 				{
> 					"@id": "ex:RainbowPony"
> 				},
> 				{
> 					"@id": "ex:GrayPony"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:InExampleShape-color",
> 			"@type": "sh:PropertyShape",
> 			"sh:in": {
> 				"@list": [
> 					{
> 						"@id": "ex:Pink"
> 					},
> 					{
> 						"@id": "ex:Purple"
> 					}
> 				]
> 			},
> 			"sh:path": {
> 				"@id": "ex:color"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:RainbowPony ex:color ex:Pink . ex:GrayPony ex:color ex:Gray .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:GrayPony",
> 			"ex:color": {
> 				"@id": "ex:Gray"
> 			}
> 		},
> 		{
> 			"@id": "ex:RainbowPony",
> 			"ex:color": {
> 				"@id": "ex:Pink"
> 			}
> 		}
> 	]
> }
> ```

###### 6.10.9.4 sh:rootClass

The condition specified by `sh:rootClass` is that each value node is the given class or a (transitive) subclass of that class.

Constraint Component IRI: `sh:RootClassConstraintComponent`

Parameters:

| Property       | Summary and Syntax Rules                                                                                                                                                                                 |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:rootClass` | The root(s) of the class hierarchy that all value nodes must belong to. The values of `sh:rootClass` in a shape are either [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) or [blank nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that are well-formed SHACL lists where all members are [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri). |

TEXTUAL DEFINITION

Let `$rootClass` be a parameter value for `sh:rootClass`.
Let `classes` be a set of [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) so that
when `$rootClass` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) then the set only consists of exactly that IRI,
and when `$rootClass` is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) SHACL list then the set consists of
exactly the members of the list.

For each value node that is either not an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri), or an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) that is neither equal to nor a SHACL subclass in the data graph of any of the `classes`,
there is a validation result with the value node as `sh:value`.

*The remainder of this section is non-normative.*

The `sh:rootClass` constraint is typically used with property shapes
that can have classes as their values (e.g., via `sh:class rdfs:Class`)
to restrict the allowed subclass hierarchy of value nodes.
The given class acts as the upper boundary of the permitted class hierarchy.
> **Example:**
>
> Example 74: Example of the use of sh:rootClass
>
> ex:RootClassExampleShape
> a sh:NodeShape ;
> sh:targetNode ex:Zoo ;
> sh:property ex:RootClassExampleShape-holds ;
> .
>
> ex:RootClassExampleShape-holds
> a sh:PropertyShape ;
> sh:path ex:holds ;
> sh:rootClass ex:Animal ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:RootClassExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:RootClassExampleShape-holds"
> 			},
> 			"sh:targetNode": {
> 				"@id": "ex:Zoo"
> 			}
> 		},
> 		{
> 			"@id": "ex:RootClassExampleShape-holds",
> 			"@type": "sh:PropertyShape",
> 			"sh:path": {
> 				"@id": "ex:holds"
> 			},
> 			"sh:rootClass": {
> 				"@id": "ex:Animal"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Animal a rdfs:Class .
> ex:Mammal rdfs:subClassOf ex:Animal .
> ex:Dog rdfs:subClassOf ex:Mammal .
> ex:Plant rdfs:subClassOf ex:Organism .
>
> ex:Zoo ex:holds ex:Dog ;
> ex:holds ex:Animal ;
> ex:holds ex:Plant .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Animal",
> 			"@type": "rdfs:Class"
> 		},
> 		{
> 			"@id": "ex:Dog",
> 			"rdfs:subClassOf": {
> 				"@id": "ex:Mammal"
> 			}
> 		},
> 		{
> 			"@id": "ex:Mammal",
> 			"rdfs:subClassOf": {
> 				"@id": "ex:Animal"
> 			}
> 		},
> 		{
> 			"@id": "ex:Plant",
> 			"rdfs:subClassOf": {
> 				"@id": "ex:Organism"
> 			}
> 		},
> 		{
> 			"@id": "ex:Zoo",
> 			"ex:holds": [
> 				{
> 					"@id": "ex:Animal"
> 				},
> 				{
> 					"@id": "ex:Dog"
> 				},
> 				{
> 					"@id": "ex:Plant"
> 				}
> 			]
> 		}
> 	]
> }
> ```

###### 6.10.9.5 sh:uniqueValuesFor

`sh:uniqueValuesFor` specifies the condition that the values of one or more specified properties of a value node must be unique within all target nodes of the current shape.

Constraint Component IRI: `sh:UniqueValuesForConstraintComponent`

Parameters:

| Property             | Summary and Syntax Rules                                                                                                                                                                                 |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:uniqueValuesFor` | An [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) of a property, or a SHACL list where each member is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) of a property. |

TEXTUAL DEFINITION

Let `$uniqueValuesFor` be a value of `sh:uniqueValuesFor` in shape `S`.
Let `$properties` be the set as follows:
If `$uniqueValuesFor` is an `IRI` then `$properties = { $uniqueValuesFor }`.
If `$uniqueValuesFor` is a SHACL list, then `$properties` is the set of the members of that list.
Let `$targetNodes` be the target nodes of `S`.
These are determined from the targets of `S` even if the focus node has been provided directly,
for example because `S` is a value of `sh:node`.
For each value node `V` for which there exists another [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) in `$targetNodes` that has exactly the same values for all properties in `$properties` as `V` there is a validation result.
No result is produced if `V` has no values for any of the properties in `$properties`.

*The remainder of this section is non-normative.*

Note that matching of literals needs to be exact, e.g. `"04"^^xsd:byte` does not match `"4"^^xsd:integer`.
Also note that `sh:uniqueValuesFor` does not prescribe the existence of these values, and is therefore
often combined with a `sh:minCount 1` constraint.
> **Example:**
>
> Example 75: Example of sh:uniqueValuesFor on a single property
>
> ex:SingleIdExampleShape
> a sh:NodeShape ;
> sh:targetClass ex:Record ;
> sh:property ex:SingleIdExampleShape-id ;
> sh:uniqueValuesFor ex:id ;
> .
> ex:SingleIdExampleShape-id
> a sh:PropertyShape ;
> sh:path ex:id ;
> sh:minCount 1 ;
> sh:maxCount 1 ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:SingleIdExampleShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": {
> 				"@id": "ex:SingleIdExampleShape-id"
> 			},
> 			"sh:targetClass": {
> 				"@id": "ex:Record"
> 			},
> 			"sh:uniqueValuesFor": {
> 				"@id": "ex:id"
> 			}
> 		},
> 		{
> 			"@id": "ex:SingleIdExampleShape-id",
> 			"@type": "sh:PropertyShape",
> 			"sh:maxCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:minCount": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:path": {
> 				"@id": "ex:id"
> 			}
> 		}
> 	]
> }
> ```
>
> ex:Record1
> a ex:Record ;
> ex:id "One" .
>
> ex:UnrelatedNode
> ex:id "One" .
>
> ex:Record2 a ex:Record ;
> ex:id "Two" .
>
> ex:Record3 a ex:Record ;
> ex:id "Two" .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Record1",
> 			"@type": "ex:Record",
> 			"ex:id": "One"
> 		},
> 		{
> 			"@id": "ex:Record2",
> 			"@type": "ex:Record",
> 			"ex:id": "Two"
> 		},
> 		{
> 			"@id": "ex:Record3",
> 			"@type": "ex:Record",
> 			"ex:id": "Two"
> 		},
> 		{
> 			"@id": "ex:UnrelatedNode",
> 			"ex:id": "One"
> 		}
> 	]
> }
> ```
>
> In this example, two constraint violations will be reported, for `ex:Record2` and `ex:Record3` because they have exactly the same values for `ex:id` and are in the target of the same shape.
>
> However, no violation is reported for `ex:id "One"` because `ex:UnrelatedNode` is not an instance
> of `ex:Record` and therefore not targeted by `ex:SingleIdExampleShape`.

Note that the computation of the target nodes depends only on the definition of the shape, e.g.
the `sh:targetClass` declaration of the shape that also holds the `sh:uniqueValuesFor` constraint.
> **Example:**
>
> Example 76: Example of sh:uniqueValuesFor on a pair of two properties
>
> ex:CombinedIdExampleShape
> a sh:NodeShape ;
> sh:targetClass ex:Concept ;
> sh:uniqueValuesFor ( ex:notation ex:inScheme ) ;
> .
>
> ```
> {
> 	"@id": "ex:CombinedIdExampleShape",
> 	"@type": "sh:NodeShape",
> 	"sh:targetClass": {
> 		"@id": "ex:Concept"
> 	},
> 	"sh:uniqueValuesFor": {
> 		"@list": [
> 			{
> 				"@id": "ex:notation"
> 			},
> 			{
> 				"@id": "ex:inScheme"
> 			}
> 		]
> 	}
> }
> ```
>
> ex:Concept1
> a ex:Concept ;
> ex:notation "123" ;
> ex:inScheme ex:Scheme1 .
>
> ex:Concept2
> a ex:Concept ;
> ex:notation "123" ;
> ex:inScheme ex:Scheme2 .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Concept1",
> 			"@type": "ex:Concept",
> 			"ex:inScheme": {
> 				"@id": "ex:Scheme1"
> 			},
> 			"ex:notation": "123"
> 		},
> 		{
> 			"@id": "ex:Concept2",
> 			"@type": "ex:Concept",
> 			"ex:inScheme": {
> 				"@id": "ex:Scheme2"
> 			},
> 			"ex:notation": "123"
> 		}
> 	]
> }
> ```
>
> In the example above, no violations are reported because none of the focus nodes of the shape
> have the same combination of the two specified properties.

#### 6.11 Non-Validating Shape Characteristics

*This section is non-normative.*

While the previous sections introduced properties that represent validation conditions,
this section covers properties that are ignored by SHACL processors.
The use of these so-called *non-validating properties* is entirely optional and is not subject to formal interpretation contracts.
They may be used for purposes such as form building, code generation or predictable printing of RDF files.

##### 6.11.1 sh:name and sh:description

Shapes may have one or more values for `sh:name` to provide a human-readable name for the shape's defining characteristic,
i.e. the property path in the case of a property shape,
or the kind of resource targeted by a node shape:

- For property shapes, `sh:name` names the property path.
- For node shapes, `sh:name` names what the shape's targets have in common,
  i.e. the kind of resource described by the shape's constraints.

> **Example:**
>
> Example 77: A simple example of sh:name
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:name "Person" ;
> rdfs:label "Person shape v3.2" ;
> sh:targetClass ex:Person .
>
> ```
> {
> 	"@id": "ex:PersonShape",
> 	"@type": "sh:NodeShape",
> 	"rdfs:label": "Person shape v3.2",
> 	"sh:name": "Person",
> 	"sh:targetClass": {
> 		"@id": "ex:Person"
> 	}
> }
> ```
> **Note:**
>
> > **Note:**
> >
> > Note
>
> `sh:name` and other label properties (`rdfs:label`, `skos:prefLabel`, etc.) are complementary.
> Other label properties name the shape resource itself. `sh:name` is not intended to name the shape resource, but rather
> the shape's defining characteristic, as described above.
> **Example:**
>
> Example 78: An example distinguishing rdfs:label for the shape from sh:name for what it characterizes
>
> ex:SocialNetworkParticipantShape
> a sh:NodeShape ;
> sh:targetClass ex:Person ;
> sh:targetSubjectsOf ex:knows ;
> sh:targetObjectsOf ex:knows ;
>
> # The following name and describe the shape resource itself
> rdfs:label "Social Network Participant Shape" ;
> rdfs:comment "The constraints to apply to all participants in a social network." ;
>
> # The following name and describe the kind of resource the shape's constraints characterize
> sh:name "Social Network Participant" ;
> sh:description "A participant in a social network." .
>
> ```
> {
> 	"@id": "ex:SocialNetworkParticipantShape",
> 	"@type": "sh:NodeShape",
> 	"rdfs:comment": "The constraints to apply to all participants in a social network.",
> 	"rdfs:label": "Social Network Participant Shape",
> 	"sh:description": "A participant in a social network.",
> 	"sh:name": "Social Network Participant",
> 	"sh:targetClass": {
> 		"@id": "ex:Person"
> 	},
> 	"sh:targetObjectsOf": {
> 		"@id": "ex:knows"
> 	},
> 	"sh:targetSubjectsOf": {
> 		"@id": "ex:knows"
> 	}
> }
> ```

The values of `sh:name` are [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) with [datatype](https://www.w3.org/TR/rdf12-concepts/#dfn-datatype) `xsd:string`, `rdf:dirLangString`, or `rdf:langString`.

Similarly, shapes may have values for `sh:description` to provide a human-readable description of the same defining characteristic:

- For property shapes, a description of the property path in the given context.
- For node shapes, a description of the kind of resource described by the shape's constraints.

`sh:description` is not intended to describe the shape resource, but rather
the shape's defining characteristic.
The values of `sh:description` are [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) with [datatype](https://www.w3.org/TR/rdf12-concepts/#dfn-datatype) `xsd:string`, `rdf:dirLangString`, `rdf:langString`, or `rdf:HTML`.

Both `sh:name` and `sh:description` may have
multiple values, but should only have one value per language tag.

##### 6.11.2 sh:intent

Shapes may have values for `sh:intent` and those values should be [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) with [datatype](https://www.w3.org/TR/rdf12-concepts/#dfn-datatype) `xsd:string`, `rdf:langString` or `rdf:dirLangString`.

The property `sh:intent` provides a human-readable description of one or more intended
rules, assumptions, or constraints associated with a shape.

Unlike `rdfs:comment`, which may include general documentation or editorial text,
and unlike `sh:description`, which describes the meaning of a property value, `sh:intent` is specifically intended to capture individual rule-like statements that express
the intended semantics of a shape.

Multiple values of `sh:intent` may be provided to represent distinct intended rules.
Some of these rules may overlap with constraints that are already expressed formally using SHACL constraint components.
When a value of `sh:intent` represents semantics that are also represented formally in the same
shapes graph, the [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) of the `sh:intent` statement can be reified with the property value `sh:formalized true`.
However, like all non-validating properties, the presence or content of `sh:intent` does not affect SHACL validation or conformance.
> **Example:**
>
> Example 79: Examples of sh:intent at a node shape about parents
>
> ex:ParentShape
> a sh:NodeShape ;
> sh:targetObjectsOf ex:parent ;
> rdfs:comment "Represents individuals who have one or more (biological) children."@en ;
>
> sh:intent "A parent must be strictly older than each of their children."@en ;
> sh:intent "If the age of either the parent or child is unknown, the data should be treated as incomplete rather than valid."@en ;
> sh:intent "Age values are compared in years using the same reference date."@en ;
> .
>
> ```
> {
> 	"@id": "ex:ParentShape",
> 	"@type": "sh:NodeShape",
> 	"rdfs:comment": {
> 		"@language": "en",
> 		"@value": "Represents individuals who have one or more (biological) children."
> 	},
> 	"sh:intent": [
> 		{
> 			"@language": "en",
> 			"@value": "A parent must be strictly older than each of their children."
> 		},
> 		{
> 			"@language": "en",
> 			"@value": "If the age of either the parent or child is unknown, the data should be treated as incomplete rather than valid."
> 		},
> 		{
> 			"@language": "en",
> 			"@value": "Age values are compared in years using the same reference date."
> 		}
> 	],
> 	"sh:targetObjectsOf": {
> 		"@id": "ex:parent"
> 	}
> }
> ```
> **Example:**
>
> Example 80: Examples of sh:intent at a birth date property shape
>
> ex:Person-birthDate
> a sh:PropertyShape ;
> sh:path ex:birthDate ;
> sh:datatype xsd:date ;
> sh:maxCount 1 ;
> sh:description "The date on which the person was born."@en ;
>
> sh:intent "Each person has at most one birth date."@en {| sh:formalized true |} ;
> sh:intent "The birth date must not be in the future."@en ;
> sh:intent "The birth date should reflect the legal date of birth, not an estimated or approximate value."@en ;
> .
>
> In this example, the first `sh:intent` is already captured using `sh:maxCount`,
> in which case the textual description may have been created by a someone with less technical
> knowledge, or intentionally left as duplicate for agents that do not understand SHACL.
> The second `sh:intent` is difficult to express formally in SHACL
> (without, for example, using the SPARQL function `NOW`).
> The third `sh:intent` is impossible for a SHACL engine to verify.

##### 6.11.3 sh:agentInstruction

Shapes may have values for `sh:agentInstruction` and those values should be [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) with [datatype](https://www.w3.org/TR/rdf12-concepts/#dfn-datatype) `xsd:string`, `rdf:langString`, or `rdf:dirLangString`.

This property can be used to represent textual instructions that can be sent to a software agent
that understands natural language.
> **Example:**
>
> Example 81: Examples of sh:agentInstruction
>
> ex:FootballPlayer
> a sh:ShapeClass ;
> sh:agentInstruction "Don't confuse this with American Football or Rugby — this is about soccer."@en ;
> sh:agentInstruction "When populating instances of this class, look up matching values from Wikidata."@en ;
> sh:agentInstruction "Additional statistics can be found at the World Soccer Database."@en ;
> .
>
> ```
> {
> 	"@id": "ex:FootballPlayer",
> 	"@type": "sh:ShapeClass",
> 	"sh:agentInstruction": [
> 		{
> 			"@language": "en",
> 			"@value": "Don't confuse this with American Football or Rugby — this is about soccer."
> 		},
> 		{
> 			"@language": "en",
> 			"@value": "When populating instances of this class, look up matching values from Wikidata."
> 		},
> 		{
> 			"@language": "en",
> 			"@value": "Additional statistics can be found at the World Soccer Database."
> 		}
> 	]
> }
> ```
> **Note:**
>
> > **Note:**
> >
> > Note
>
> This property may be used, together with similar textual descriptions from `rdfs:comment`, `sh:description`, `rdfs:label`, `sh:name`, `sh:intent`, as well as `sh:message`,
> to instruct a software agent about the semantic interpretation of shapes.

##### 6.11.4 sh:codeIdentifier

Shapes may have one value for `sh:codeIdentifier` to suggest a name that can be used for a representation of the shape in APIs, query languages
and similar programmatic access.
The value of `sh:codeIdentifier` is a [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) with [datatype](https://www.w3.org/TR/rdf12-concepts/#dfn-datatype) `xsd:string` where the string matches the regular expression `^[a-zA-Z_][a-zA-Z0-9_]*$`.
> **Note:**
>
> > **Note:**
> >
> > Note
>
> A typical use case would be to generate GraphQL query
> schemas from shapes, mapping property shapes to GraphQL fields.
> By default such schema generators could use the local name of the `sh:path`, but it should use the `sh:codeIdentifier` if present.
> In the case of complex paths an explicit `sh:codeIdentifier` is strongly recommended.
> Similar requirements exist for API generators, for example in Java, JavaScript or Python.

##### 6.11.5 sh:codeType

Shapes may have one value for `sh:codeType` to suggest the type of the value nodes in a representation of the shape in APIs, query languages
and similar programmatic access.
The value of `sh:codeType` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) of a [datatype](https://www.w3.org/TR/rdf12-concepts/#dfn-datatype),
for example one of the XML Schema datatypes listed in [rdf12-concepts].

The constraints of a shape, such as `sh:datatype`, `sh:nodeKind` and `sh:class`,
describe the [terms](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-term) in the data graph,
while `sh:codeType` describes the type that code working with those terms should receive.
The value of `sh:codeType` does not need to be consistent with these constraints.
For example, a property shape may declare both `sh:nodeKind sh:IRI` and `sh:codeType xsd:string`.
Tools that would otherwise derive the type from the constraints should use the value of `sh:codeType` if present. `sh:codeType` applies to each value node individually and does not indicate
whether a single value or a collection of values is expected.
> **Note:**
>
> > **Note:**
> >
> > Note
>
> `sh:codeType` is needed when the constraints cannot express the type that code expects.
> For example, a property that holds a file location may accept both [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) and [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal),
> declared with `sh:nodeKind sh:IRIOrLiteral`, while code expects a string in both cases.
> Declaring `sh:datatype xsd:string` would cause validation results for every IRI value,
> whereas `sh:codeType xsd:string` leaves validation unaffected and tells code to receive a string. `sh:codeType` is independent of any specific programming language.
> Which native type represents a given datatype, and how a value node is converted into it,
> is left to the implementation.

##### 6.11.6 sh:unit

Shapes may have values for the property `sh:unit` to indicate a unit of
measure, currency or similar information about the value nodes.
The values of `sh:unit` can be either [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) with [datatype](https://www.w3.org/TR/rdf12-concepts/#dfn-datatype) `xsd:string` or `rdf:langString` or `rdf:dirLangString`, or [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).
SHACL 1.2 does not prescribe specific values for `sh:unit` because, at the time of writing (2026),
there was no official W3C standard to represent them uniformly, and multiple standards exist outside of the W3C.

For SHACL 1.2, the following recommendations are given:

- For units of measure a value of `sh:unit` may be an `xsd:string` [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) that exactly matches a code defined in [UCUM](http://ucum.org);
  for example, `sh:unit "cm"`.
- For currencies, a value of `sh:unit` may be an `xsd:string` [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) that exactly matches a code defined in [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html);
  for example, `sh:unit "AUD"`.
- A value of `sh:unit` may be an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) defined by the [QUDT](https://qudt.org/) or a similar units vocabulary;
  for example `sh:unit qudt:CentiM`.
- In addition to these canonical values, there may be additional language-tagged literals
  with abbreviations or display names that are commonly used in the selected language(s);
  for example, `"Zoll"@de` in addition to `"in"` for inches.

While these syntax rules are intentionally left flexible, specific applications may enforce more specific rules;
for example, by declaring a `sh:class qudt:Unit` constraint on the `sh:unit` property.

User interface tools based on SHACL can use the values of `sh:unit` to render values.
Depending on a user's locale such tools may even automatically convert between units,
or even allow data entry in units different than those that the actual values will be stored as.
> **Example:**
>
> Example 82: Example unit declarations in property shapes
>
> ex:Fridge
> a sh:ShapeClass ;
> sh:property ex:Fridge-height ;
> sh:property ex:Fridge-price ;
> .
> ex:Fridge-height
> a sh:PropertyShape ;
> sh:path ex:height ;
> sh:datatype xsd:decimal ;
> sh:unit "cm" ;
> .
> ex:Fridge-price
> a sh:PropertyShape ;
> sh:path ex:price ;
> sh:datatype xsd:decimal ;
> sh:unit "EUR" ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Fridge",
> 			"@type": "sh:ShapeClass",
> 			"sh:property": [
> 				{
> 					"@id": "ex:Fridge-height"
> 				},
> 				{
> 					"@id": "ex:Fridge-price"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:Fridge-height",
> 			"@type": "sh:PropertyShape",
> 			"sh:datatype": {
> 				"@id": "xsd:decimal"
> 			},
> 			"sh:path": {
> 				"@id": "ex:height"
> 			},
> 			"sh:unit": "cm"
> 		},
> 		{
> 			"@id": "ex:Fridge-price",
> 			"@type": "sh:PropertyShape",
> 			"sh:datatype": {
> 				"@id": "xsd:decimal"
> 			},
> 			"sh:path": {
> 				"@id": "ex:price"
> 			},
> 			"sh:unit": "EUR"
> 		}
> 	]
> }
> ```
>
> ex:SomeFridge
> a ex:Fridge ;
> ex:height 180.5 ;
> ex:price 999.95 ;
> .
>
> ```
> {
> 	"@id": "ex:SomeFridge",
> 	"@type": "ex:Fridge",
> 	"ex:height": {
> 		"@type": "xsd:decimal",
> 		"@value": "180.5"
> 	},
> 	"ex:price": {
> 		"@type": "xsd:decimal",
> 		"@value": "999.95"
> 	}
> }
> ```
>
> For this example, a user interface may render the height as
>
> `180.5 cm (71 in)`
>
> or, for US-based visitors, as
>
> `71 in (180.5 cm)`
> **Note:**
>
> > **Note:**
> >
> > Note
>
> While SHACL Core does not specify specific semantics for `sh:unit`, some
> SHACL-based extensions may use units for other purposes, including validation.
> For example, a shape could be defined that enforces a `sh:minInclusive 0` constraint on any literal for which the property declares `sh:unit "K"`.

The following variation of the example above uses a node shape to encapsulate
a reusable definition of "price in Euros" that includes the unit but also constraints
such as the minimum value.
> **Example:**
>
> Example 83: A node shape with a unit declaration
>
> ex:PriceEUR
> a sh:NodeShape ;
> sh:datatype xsd:decimal ;
> sh:minInclusive "0"^^xsd:decimal ;
> sh:unit "EUR" ;
> .
> ex:Fridge-price
> a sh:PropertyShape ;
> sh:path ex:price ;
> sh:node ex:PriceEUR ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:Fridge-price",
> 			"@type": "sh:PropertyShape",
> 			"sh:node": {
> 				"@id": "ex:PriceEUR"
> 			},
> 			"sh:path": {
> 				"@id": "ex:price"
> 			}
> 		},
> 		{
> 			"@id": "ex:PriceEUR",
> 			"@type": "sh:NodeShape",
> 			"sh:datatype": {
> 				"@id": "xsd:decimal"
> 			},
> 			"sh:minInclusive": {
> 				"@type": "xsd:decimal",
> 				"@value": "0"
> 			},
> 			"sh:unit": "EUR"
> 		}
> 	]
> }
> ```

##### 6.11.7 sh:order

Property shapes may have one value for the property `sh:order` to indicate the relative order of the property shape for purposes such as form building.
The values of `sh:order` are [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) with [datatype](https://www.w3.org/TR/rdf12-concepts/#dfn-datatype) `xsd:decimal` or `xsd:integer`. `sh:order` is not used for validation purposes.
If present at property shapes, the recommended use of `sh:order` is to sort the
property shapes in an ascending order in user interfaces, for example so that properties with smaller order are
placed above or to the start (left in left-to-right languages) of properties with larger order.
> **Note:**
>
> > **Note:**
> >
> > Note
>
> `sh:order` provides a general mechanism to specify the relative order of elements in a list.
> Although `sh:order` does not impact SHACL validation, it may be used with any type of
> subjects and carry stronger semantics in other specifications.

##### 6.11.8 sh:group

Property shapes may link to a SHACL instance of the class `sh:PropertyGroup` using the property `sh:group` to indicate that
the shape belongs to a group of related property shapes.
Each group may have additional triples that serve application purposes,
such as an `rdfs:label` for form building.
Groups may also have an `sh:order` property to indicate
the relative ordering of groups within the same form.

The following example illustrates the use of these various features together.
> **Example:**
>
> Example 84: Example of sh:order and sh:group for form building
>
> ex:PersonFormShape
> a sh:NodeShape ;
> sh:property ex:PersonFormShape-firstName ;
> sh:property ex:PersonFormShape-lastName ;
> sh:property ex:PersonFormShape-streetAddress ;
> sh:property ex:PersonFormShape-locality ;
> sh:property ex:PersonFormShape-postalCode ;
> .
> ex:PersonFormShape-firstName
> a sh:PropertyShape ;
> sh:path ex:firstName ;
> sh:name "first name"@en ;
> sh:description "The person's given name(s)"@en ;
> sh:order 0 ;
> sh:group ex:NameGroup ;
> .
> ex:PersonFormShape-lastName
> a sh:PropertyShape ;
> sh:path ex:lastName ;
> sh:name "last name"@en ;
> sh:description "The person's last name"@en ;
> sh:order 1 ;
> sh:group ex:NameGroup ;
> .
> ex:PersonFormShape-streetAddress
> a sh:PropertyShape ;
> sh:path ex:streetAddress ;
> sh:name "street address"@en ;
> sh:description "The street address including number"@en ;
> sh:order 11 ;
> sh:group ex:AddressGroup ;
> .
> ex:PersonFormShape-locality
> a sh:PropertyShape ;
> sh:path ex:locality ;
> sh:name "locality"@en ;
> sh:description "The city or town of the address"@en ;
> sh:order 12 ;
> sh:group ex:AddressGroup ;
> .
> ex:PersonFormShape-postalCode
> a sh:PropertyShape ;
> sh:path ex:postalCode ;
> sh:name "postal code"@en ;
> sh:name "zip code"@en-us ;
> sh:description "The postal code of the locality"@en ;
> sh:order 13 ;
> sh:group ex:AddressGroup ;
> .
>
> ex:NameGroup
> a sh:PropertyGroup ;
> sh:order 0 ;
> rdfs:label "Name"@en ;
> .
>
> ex:AddressGroup
> a sh:PropertyGroup ;
> sh:order 1 ;
> rdfs:label "Address"@en ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:AddressGroup",
> 			"@type": "sh:PropertyGroup",
> 			"rdfs:label": {
> 				"@language": "en",
> 				"@value": "Address"
> 			},
> 			"sh:order": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			}
> 		},
> 		{
> 			"@id": "ex:NameGroup",
> 			"@type": "sh:PropertyGroup",
> 			"rdfs:label": {
> 				"@language": "en",
> 				"@value": "Name"
> 			},
> 			"sh:order": {
> 				"@type": "xsd:integer",
> 				"@value": "0"
> 			}
> 		},
> 		{
> 			"@id": "ex:PersonFormShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": [
> 				{
> 					"@id": "ex:PersonFormShape-firstName"
> 				},
> 				{
> 					"@id": "ex:PersonFormShape-lastName"
> 				},
> 				{
> 					"@id": "ex:PersonFormShape-streetAddress"
> 				},
> 				{
> 					"@id": "ex:PersonFormShape-locality"
> 				},
> 				{
> 					"@id": "ex:PersonFormShape-postalCode"
> 				}
> 			]
> 		},
> 		{
> 			"@id": "ex:PersonFormShape-firstName",
> 			"@type": "sh:PropertyShape",
> 			"sh:description": {
> 				"@language": "en",
> 				"@value": "The person's given name(s)"
> 			},
> 			"sh:group": {
> 				"@id": "ex:NameGroup"
> 			},
> 			"sh:name": {
> 				"@language": "en",
> 				"@value": "first name"
> 			},
> 			"sh:order": {
> 				"@type": "xsd:integer",
> 				"@value": "0"
> 			},
> 			"sh:path": {
> 				"@id": "ex:firstName"
> 			}
> 		},
> 		{
> 			"@id": "ex:PersonFormShape-lastName",
> 			"@type": "sh:PropertyShape",
> 			"sh:description": {
> 				"@language": "en",
> 				"@value": "The person's last name"
> 			},
> 			"sh:group": {
> 				"@id": "ex:NameGroup"
> 			},
> 			"sh:name": {
> 				"@language": "en",
> 				"@value": "last name"
> 			},
> 			"sh:order": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			},
> 			"sh:path": {
> 				"@id": "ex:lastName"
> 			}
> 		},
> 		{
> 			"@id": "ex:PersonFormShape-locality",
> 			"@type": "sh:PropertyShape",
> 			"sh:description": {
> 				"@language": "en",
> 				"@value": "The city or town of the address"
> 			},
> 			"sh:group": {
> 				"@id": "ex:AddressGroup"
> 			},
> 			"sh:name": {
> 				"@language": "en",
> 				"@value": "locality"
> 			},
> 			"sh:order": {
> 				"@type": "xsd:integer",
> 				"@value": "12"
> 			},
> 			"sh:path": {
> 				"@id": "ex:locality"
> 			}
> 		},
> 		{
> 			"@id": "ex:PersonFormShape-postalCode",
> 			"@type": "sh:PropertyShape",
> 			"sh:description": {
> 				"@language": "en",
> 				"@value": "The postal code of the locality"
> 			},
> 			"sh:group": {
> 				"@id": "ex:AddressGroup"
> 			},
> 			"sh:name": [
> 				{
> 					"@language": "en",
> 					"@value": "postal code"
> 				},
> 				{
> 					"@language": "en-us",
> 					"@value": "zip code"
> 				}
> 			],
> 			"sh:order": {
> 				"@type": "xsd:integer",
> 				"@value": "13"
> 			},
> 			"sh:path": {
> 				"@id": "ex:postalCode"
> 			}
> 		},
> 		{
> 			"@id": "ex:PersonFormShape-streetAddress",
> 			"@type": "sh:PropertyShape",
> 			"sh:description": {
> 				"@language": "en",
> 				"@value": "The street address including number"
> 			},
> 			"sh:group": {
> 				"@id": "ex:AddressGroup"
> 			},
> 			"sh:name": {
> 				"@language": "en",
> 				"@value": "street address"
> 			},
> 			"sh:order": {
> 				"@type": "xsd:integer",
> 				"@value": "11"
> 			},
> 			"sh:path": {
> 				"@id": "ex:streetAddress"
> 			}
> 		}
> 	]
> }
> ```

A form building application may use the information above to display information as follows:

Name

| **first name:** | John |
| --------------- | ---- |
| **last name:**  | Doe  |

Address

| **street address:** | 123 Silverado Ave |
| ------------------- | ----------------- |
| **locality:**       | Cupertino         |
| **zip code:**       | 54321             |

Note that the same information would be generated by the following example,
which changes the order of the triples but not the `sh:order` values:
> **Example:**
>
> Example 85: Example of the use of sh:order and sh:group for form building
>
> ex:PersonFormShape
> a sh:NodeShape ;
> sh:property [
> sh:path ex:lastName ;
> sh:name "last name"@en ;
> sh:description "The person's last name"@en ;
> sh:order 1 ;
> sh:group ex:NameGroup ;
> ] ;
> sh:property [
> sh:path ex:firstName ;
> sh:name "first name"@en ;
> sh:description "The person's given name(s)"@en ;
> sh:order 0 ;
> sh:group ex:NameGroup ;
> ] ;
> sh:property [
> sh:path ex:postalCode ;
> sh:name "postal code"@en ;
> sh:name "zip code"@en-us ;
> sh:description "The postal code of the locality"@en ;
> sh:order 13 ;
> sh:group ex:AddressGroup ;
> ] ;
> sh:property [
> sh:path ex:streetAddress ;
> sh:name "street address"@en ;
> sh:description "The street address including number"@en ;
> sh:order 11 ;
> sh:group ex:AddressGroup ;
> ] ;
> sh:property [
> sh:path ex:locality ;
> sh:name "locality"@en ;
> sh:description "The city or town of the address"@en ;
> sh:order 12 ;
> sh:group ex:AddressGroup ;
> ] ;
> .
>
> ex:AddressGroup
> a sh:PropertyGroup ;
> sh:order 1 ;
> rdfs:label "Address"@en ;
> .
>
> ex:NameGroup
> a sh:PropertyGroup ;
> sh:order 0 ;
> rdfs:label "Name"@en ;
> .
>
> ```
> {
> 	"@graph": [
> 		{
> 			"@id": "ex:AddressGroup",
> 			"@type": "sh:PropertyGroup",
> 			"rdfs:label": {
> 				"@language": "en",
> 				"@value": "Address"
> 			},
> 			"sh:order": {
> 				"@type": "xsd:integer",
> 				"@value": "1"
> 			}
> 		},
> 		{
> 			"@id": "ex:NameGroup",
> 			"@type": "sh:PropertyGroup",
> 			"rdfs:label": {
> 				"@language": "en",
> 				"@value": "Name"
> 			},
> 			"sh:order": {
> 				"@type": "xsd:integer",
> 				"@value": "0"
> 			}
> 		},
> 		{
> 			"@id": "ex:PersonFormShape",
> 			"@type": "sh:NodeShape",
> 			"sh:property": [
> 				{
> 					"sh:description": {
> 						"@language": "en",
> 						"@value": "The person's last name"
> 					},
> 					"sh:group": {
> 						"@id": "ex:NameGroup"
> 					},
> 					"sh:name": {
> 						"@language": "en",
> 						"@value": "last name"
> 					},
> 					"sh:order": {
> 						"@type": "xsd:integer",
> 						"@value": "1"
> 					},
> 					"sh:path": {
> 						"@id": "ex:lastName"
> 					}
> 				},
> 				{
> 					"sh:description": {
> 						"@language": "en",
> 						"@value": "The person's given name(s)"
> 					},
> 					"sh:group": {
> 						"@id": "ex:NameGroup"
> 					},
> 					"sh:name": {
> 						"@language": "en",
> 						"@value": "first name"
> 					},
> 					"sh:order": {
> 						"@type": "xsd:integer",
> 						"@value": "0"
> 					},
> 					"sh:path": {
> 						"@id": "ex:firstName"
> 					}
> 				},
> 				{
> 					"sh:description": {
> 						"@language": "en",
> 						"@value": "The postal code of the locality"
> 					},
> 					"sh:group": {
> 						"@id": "ex:AddressGroup"
> 					},
> 					"sh:name": [
> 						{
> 							"@language": "en",
> 							"@value": "postal code"
> 						},
> 						{
> 							"@language": "en-us",
> 							"@value": "zip code"
> 						}
> 					],
> 					"sh:order": {
> 						"@type": "xsd:integer",
> 						"@value": "13"
> 					},
> 					"sh:path": {
> 						"@id": "ex:postalCode"
> 					}
> 				},
> 				{
> 					"sh:description": {
> 						"@language": "en",
> 						"@value": "The street address including number"
> 					},
> 					"sh:group": {
> 						"@id": "ex:AddressGroup"
> 					},
> 					"sh:name": {
> 						"@language": "en",
> 						"@value": "street address"
> 					},
> 					"sh:order": {
> 						"@type": "xsd:integer",
> 						"@value": "11"
> 					},
> 					"sh:path": {
> 						"@id": "ex:streetAddress"
> 					}
> 				},
> 				{
> 					"sh:description": {
> 						"@language": "en",
> 						"@value": "The city or town of the address"
> 					},
> 					"sh:group": {
> 						"@id": "ex:AddressGroup"
> 					},
> 					"sh:name": {
> 						"@language": "en",
> 						"@value": "locality"
> 					},
> 					"sh:order": {
> 						"@type": "xsd:integer",
> 						"@value": "12"
> 					},
> 					"sh:path": {
> 						"@id": "ex:locality"
> 					}
> 				}
> 			]
> 		}
> 	]
> }
> ```
> **Note:**
>
> > **Note:**
> >
> > Note
>
> For predicates that accept literals of type `xsd:string`, `rdf:langString`, `rdf:dirLangString`, or `rdf:HTML`, users should avoid `xsd:string` in favor of `rdf:langString` or `rdf:dirLangString`.
> Using language tags and, where appropriate, directionality markers is recommended to support internationalization and correctly handle bidirectional text.

### Appendix

#### 6.12 Summary of SHACL Syntax Rules

This section enumerates all normative syntax rules of SHACL.
This section is automatically generated from other parts of this spec and hyperlinks are provided back
into the prose if the context of the rule is unclear.
Nodes that violate these rules in a shapes graph are ill-formed.
A few rules, such as those for `sh:shapesGraph` and `sh:shape`, apply to triples in the data graph instead.
Rules that are stated using **SHOULD** are recommendations:
nodes that only violate such rules are not ill-formed, but processors may report a warning.
A few rules, such as those for `sh:incomplete` and `sh:incompleteURIStart`, apply to triples in the data graph instead.

| Syntax Rule Id                                                                                                                 | Syntax Rule Text                                                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SHACL-list                                                       | A SHACL list in an RDF graph `G` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) or a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is either `rdf:nil` (provided that `rdf:nil` has no value for either `rdf:first` or `rdf:rest`), or has exactly one value for the property `rdf:first` in `G` and exactly one value for the property `rdf:rest` in `G` that is also a SHACL list in `G`, and the list does not have itself as a value of the property path `rdf:rest+` in `G`. |
| entailment-nodeKind                                     | The values of the property `sh:entailment` are IRIs.                                                                                                    |
| shape                                                                 | A shape is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) or [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) `s` that fulfills at least one of the following conditions in the shapes graph: `s` is a SHACL instance of `sh:NodeShape` or `sh:PropertyShape`. `s` is [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of a triple that has `sh:targetClass`, `sh:targetNode`, `sh:targetObjectsOf`, `sh:targetSubjectsOf` or `sh:targetWhere` as [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate). `s` is [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of a triple that has a parameter as [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate). `s` is a value of a shape-expecting, non-list-taking parameter such as `sh:node`, or a member of a SHACL list that is a value of a shape-expecting and list-taking parameter such as `sh:or`. `s` is a value of `sh:condition`. |
| multiple-parameters                                     | Some constraint components such as `sh:PatternConstraintComponent` (§6.10.4.3) declare more than one parameter. Shapes that have more than one value for any of the parameters of such components are ill-formed. |
| targetNode-nodeKind                                     | Each value of `sh:targetNode` in a shape is a well-formed node expression.                   |
| targetClass-nodeKind                                   | Each value of `sh:targetClass` in a shape is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).                                                                                                    |
| implicit-targetClass-nodeKind                 | If `s` is a SHACL instance of `sh:NodeShape` or `sh:PropertyShape` in an RDF graph `G` and `s` is also a SHACL instance of `rdfs:Class` in `G` and `s` is not an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) then `s` is an ill-formed shape in `G`. |
| targetSubjectsOf-nodeKind                         | The values of `sh:targetSubjectsOf` in a shape are [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).                                               |
| targetObjectsOf-nodeKind                           | The values of `sh:targetObjectsOf` in a shape are [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).                                                |
| targetWhere-node                                           | Each value of `sh:targetWhere` in a shape is a well-formed shape.                                |
| shape-nodeKind                                               | Each value of `sh:shape` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).                                                                    |
| severity-maxCount                                         | Shapes can have at most one value for the property `sh:severity` in the shapes graph.           |
| severity-nodeKind                                         | Each value of `sh:severity` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).                                                                                                                  |
| severity-reifier-maxCount                         | Let `T` be the set of [triples](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) that represent a constraint in a shape. A shapes graph can specify at most one value for the property `sh:severity` in the [reifiers](https://www.w3.org/TR/rdf12-concepts/#dfn-reifier) of the [triples](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) in `T`. |
| message-datatype                                           | The values of `sh:message xsd:string` are [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) with [datatype](https://www.w3.org/TR/rdf12-concepts/#dfn-datatype), `rdf:dirLangString`, `rdf:langString`, or `rdf:HTML`. |
| deactivated-maxCount                                   | Shapes can have at most one value for the property `sh:deactivated`.                                                                                                                                     |
| deactivated-datatype                                   | The value of `sh:deactivated` is a node expression that must have either `true` or `false` as the (only) output node. |
| deactivated-reifier-maxCount                   | A [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) that has a shape as [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject), a parameter (such as `sh:minCount`) as [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate) can have at most one [reifier](https://www.w3.org/TR/rdf12-concepts/#dfn-reifier) with a value for the property `sh:deactivated`. |
| condition-node                                               | The values of `sh:condition` in a shape must be well-formed shapes. |
| NodeShape-path-maxCount                             | SHACL instances of `sh:NodeShape` cannot have a value for the property `sh:path`.             |
| PropertyShape                                                 | A property shape is a shape in the shapes graph that is the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of a [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) that has `sh:path` as its [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate). |
| path-maxCount                                                 | A shape has at most one value for `sh:path`.                                                                                                            |
| path-node                                                         | The value of `sh:path` in a property shape is a well-formed SHACL property path. |
| PropertyShape-path-minCount                     | SHACL instances of `sh:PropertyShape` have one value for the property `sh:path`.              |
| path-values                                                     | A property shape has at most one value for the property `sh:values` and this value is a well-formed node expression. |
| path-defaultValue                                         | A property shape has at most one value for the property `sh:defaultValue` and this value is a well-formed node expression. |
| path-values-iri                                             | A property shape can only have values for `sh:values` and/or `sh:defaultValue` when its value for `sh:path` is a Predicate Path (§4.1). |
| path-metarule                                                 | A node in an RDF graph is a well-formed SHACL property path `p` if it satisfies exactly one of the syntax rules in the following sub-sections. |
| path-non-recursive                                       | A node `p` is not a well-formed SHACL property path if `p` is a blank node and any path mappings of `p` directly or transitively reference `p`.   |
| path-predicate                                               | A predicate path is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).                                                                   |
| path-sequence                                                 | A sequence path is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is a SHACL list with at least two members and each member is a well-formed SHACL property path. |
| path-alternative                                           | An alternative path is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is the subject of exactly one triple in `G`. This triple has `sh:alternativePath` as predicate, `L` as object, and `L` is a SHACL list with at least two members and each member of `L` is a well-formed SHACL property path. |
| path-inverse                                                   | An inverse path is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of exactly one [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) in `G`. This triple has `sh:inversePath v` as predicate, and the [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) is a well-formed SHACL property path. |
| path-zero-or-more                                         | A zero-or-more path is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of exactly one [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) in `G`. This triple has `sh:zeroOrMorePath v` as [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate), and the [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) is a well-formed SHACL property path. |
| path-one-or-more                                           | A one-or-more path is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of exactly one [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) in `G`. This triple has `sh:oneOrMorePath v` as [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate), and the [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) is a well-formed SHACL property path. |
| path-zero-or-one                                           | A zero-or-one path is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is the [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of exactly one [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) in `G`. This triple has `sh:zeroOrOnePath v` as [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate), and the [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) is a well-formed SHACL property path. |
| IRIExpression-syntax                                   | A node in an RDF graph is a well-formed IRI expression if it is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri). |
| LiteralExpression-syntax                           | A node in an RDF graph is a well-formed literal expression if it is a [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal). |
| shapesGraph-nodeKind                                   | Every value of `sh:shapesGraph` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri)                                                              |
| dataGraph-nodeKind                                       | Every value of `sh:dataGraph` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri)                                                                |
| incomplete-datatype                                     | The values of `sh:incomplete` are [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) with datatype `xsd:boolean`.                        |
| incompleteURIStart-datatype                     | The values of `sh:incompleteURIStart` are [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) with datatype `xsd:boolean`.                |
| incompleteURIStart-subject                       | The [subjects](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) of [triples](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) with predicate `sh:incompleteURIStart` are [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri). |
| class-nodeKind                                               | The values of `sh:class` in a shape are either [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) or [blank nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that are well-formed SHACL lists where all members are [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri). |
| datatype-maxCount                                         | A shape has at most one value for `sh:datatype`.                                                                                                                                                         |
| datatype-nodeKind                                         | The value of `sh:datatype` in a shape is either an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) or a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is a well-formed SHACL list where all members are [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri). |
| nodeKind-maxCount                                         | A shape has at most one value for `sh:nodeKind`.                                                                                                                                                         |
| nodeKind-nodeKind                                         | The value of `sh:nodeKind` in a shape is either an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) or a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that is a well-formed SHACL list where all members are [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri). |
| nodeKind-in                                                     | If the values of `sh:nodeKind` are IRIs, then the values of `sh:nodeKind` in a shape are one of the following seven instances of the class `sh:NodeKind`: `sh:BlankNode`, `sh:IRI`, `sh:Literal`, `sh:BlankNodeOrIRI`, `sh:BlankNodeOrLiteral`, `sh:IRIOrLiteral`, and `sh:TripleTerm`. If the values of `sh:nodeKind` are well-formed SHACL lists, then members of those lists in a shape are one of the following four instances of the class `sh:NodeKind`: `sh:BlankNode`, `sh:IRI`, `sh:Literal`, and `sh:TripleTerm`. |
| minCount-scope                                               | Node shapes cannot have any value for `sh:minCount`.                                                                                               |
| minCount-maxCount                                         | A property shape has at most one value for `sh:minCount`.                                                                                      |
| minCount-datatype                                         | The values of `sh:minCount` in a property shape are literals with datatype `xsd:integer`.                                                                                                                |
| maxCount-scope                                               | Node shapes cannot have any value for `sh:maxCount`.                                                                                               |
| maxCount-maxCount                                         | A property shape has at most one value for `sh:maxCount`.                                                                                      |
| maxCount-datatype                                         | The values of `sh:maxCount` in a property shape are literals with datatype `xsd:integer`.                                                                                                                |
| minExclusive-nodeKind                                 | The values of `sh:minExclusive` in a shape are [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal).                                                                                        |
| minExclusive-maxCount                                 | A shape has at most one value for `sh:minExclusive`.                                                                                                                                                     |
| minInclusive-nodeKind                                 | The values of `sh:minInclusive` in a shape are [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal).                                                                                        |
| minInclusive-maxCount                                 | A shape has at most one value for `sh:minInclusive`.                                                                                                                                                     |
| maxExclusive-nodeKind                                 | The values of `sh:maxExclusive` in a shape are [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal).                                                                                        |
| maxExclusive-maxCount                                 | A shape has at most one value for `sh:maxExclusive`.                                                                                                                                                     |
| maxInclusive-nodeKind                                 | The values of `sh:maxInclusive` in a shape are [literals](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal).                                                                                        |
| maxInclusive-maxCount                                 | A shape has at most one value for `sh:maxInclusive`.                                                                                                                                                     |
| minLength-datatype                                       | The values of `sh:minLength` in a shape are literals with datatype `xsd:integer`.                                                                                                                        |
| minLength-maxCount                                       | A shape has at most one value for `sh:minLength`.                                                                                                                                                        |
| maxLength-datatype                                       | The values of `sh:maxLength` in a shape are literals with datatype `xsd:integer`.                                                                                                                        |
| maxLength-maxCount                                       | A shape has at most one value for `sh:maxLength`.                                                                                                                                                        |
| pattern-datatype                                           | The values of `sh:pattern` in a shape are literals with datatype `xsd:string`.                                                                                                                           |
| pattern-regex                                                 | The values of `sh:pattern` in a shape are valid pattern arguments for the [SPARQL REGEX function](https://www.w3.org/TR/sparql12-query/#func-regex).                                                     |
| flags-datatype                                               | The values of `sh:flags` in a shape are literals with datatype `xsd:string`.                                                                                                                             |
| singleLine-datatype                                     | The values of `sh:singleLine` in a shape are literals with datatype `xsd:boolean`.                                                                                                                       |
| singleLine-maxCount                                     | A shape has at most one value for `sh:singleLine`.                                                                                                                                                       |
| languageIn-node                                             | Each value of `sh:languageIn` in a shape is a SHACL list.                                                                                          |
| languageIn-members-datatype                     | Each member of such a list is a literal with datatype `xsd:string`.                                                                                   |
| languageIn-maxCount                                     | A shape has at most one value for `sh:languageIn`.                                                                                                                                                       |
| uniqueLang-datatype                                     | The values of `sh:uniqueLang` in a shape are literals with datatype `xsd:boolean`.                                                                                                                       |
| uniqueLang-maxCount                                     | A property shape has at most one value for `sh:uniqueLang`.                                                                                                                                              |
| uniqueLang-scope                                           | Node shapes cannot have any value for `sh:uniqueLang`.                                                                                             |
| memberShape-node                                           | The values of `sh:memberShape` must be well-formed node shapes.                             |
| minListLength-datatype                               | The values of `sh:minListLength` in a shape are literals with datatype `xsd:integer`.                                                                                                                    |
| minListLength-minInclusive                       | The values of `sh:minListLength` in a shape are integers greater than or equal to 0.                                                                                                                     |
| minListLength-maxCount                               | A shape has at most one value for `sh:minListLength`.                                                                                                                                                    |
| maxListLength-datatype                               | The values of `sh:maxListLength` in a shape are literals with datatype `xsd:integer`.                                                                                                                    |
| maxListLength-minInclusive                       | The values of `sh:maxListLength` in a shape are integers greater than or equal to 0.                                                                                                                     |
| maxListLength-maxCount                               | A shape has at most one value for `sh:maxListLength`.                                                                                                                                                    |
| uniqueMembers-datatype                               | The values of `sh:uniqueMembers` in a shape are literals with datatype `xsd:boolean`.                                                                                                                    |
| uniqueMembers-maxCount                               | A shape has at most one value for `sh:uniqueMembers`.                                                                                                                                                    |
| equals-nodeKind                                             | The values of `sh:equals` in a shape are well-formed SHACL property paths.         |
| disjoint-nodeKind                                         | The values of `sh:disjoint` in a shape are well-formed SHACL property paths.       |
| subsetOf-nodeKind                                         | The values of `sh:subsetOf` in a shape are well-formed SHACL property paths.       |
| lessThan-nodeKind                                         | The values of `sh:lessThan` in a shape are well-formed SHACL property paths.       |
| lessThan-scope                                               | Node shapes cannot have any value for `sh:lessThan`.                                                                                               |
| lessThanOrEquals-nodeKind                         | The values of `sh:lessThanOrEquals` in a shape are well-formed SHACL property paths. |
| lessThanOrEquals-scope                               | Node shapes cannot have any value for `sh:lessThanOrEquals`.                                                                                       |
| not-node                                                           | The values of `sh:not` in a shape must be well-formed shapes.                                    |
| and-node                                                           | Each value of `sh:and` in a shape is a SHACL list.                                                                                                 |
| and-members-node                                           | Each member of such list must be a well-formed shape. |
| or-node                                                             | Each value of `sh:or` in a shape is a SHACL list.                                                                                                  |
| or-members-node                                             | Each member of such list must be a well-formed shape. |
| xone-node                                                         | Each value of `sh:xone` in a shape is a SHACL list.                                                                                                |
| xone-members-node                                         | Each member of such list must be a well-formed shape. |
| xone-minListLength                                       | Each such list **SHOULD** have at least one member.                                                                                                   |
| node-node                                                         | The values of `sh:node` in a shape must be well-formed node shapes.                         |
| property-node                                                 | Each value of `sh:property` in a shape must be a well-formed property shape.            |
| someValue-shape                                             | The values of `sh:someValue` in a shape must be well-formed shapes.                              |
| qualifiedValueShape-node                           | The values of `sh:qualifiedValueShape` in a shape must be well-formed shapes.                    |
| qualifiedValueShape-scope                         | Node shapes cannot have any value for `sh:qualifiedValueShape`.                                                                                    |
| qualifiedValueShapesDisjoint-datatype | The values of `sh:qualifiedValueShapesDisjoint` in a shape are literals with datatype `xsd:boolean`.                                                                                                     |
| qualifiedMinCount-datatype                       | The values of `sh:qualifiedMinCount` in a shape are literals with datatype `xsd:integer`.                                                                                                                |
| qualifiedMaxCount-datatype                       | The values of `sh:qualifiedMaxCount` in a shape are literals with datatype `xsd:integer`.                                                                                                                |
| reifierShape-node                                         | The values of `sh:reifierShape` must be well-formed node shapes. If a value for `sh:reifierShape` is given, `sh:path` values are constrained to IRIs. |
| reificationRequired-datatype                   | The values of `sh:reificationRequired` in a shape are literals with datatype `xsd:boolean`.                                                                                                              |
| closed-datatype                                             | The values of `sh:closed` in a shape are literals with datatype `xsd:boolean sh:ByTypes` or the [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).                                                    |
| ignoredProperties-node                               | The values of `sh:ignoredProperties` in a shape must be SHACL lists.                                                                               |
| ignoredProperties-members-nodeKind       | Each member of such a list must be an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri).                                                           |
| in-node                                                             | Each value of `sh:in` in a shape is a SHACL list.                                                                                                  |
| in-maxCount                                                     | A shape has at most one value for `sh:in`.                                                                                                                                                               |
| in-minListLength                                           | Each such list **SHOULD** have at least one member.                                                                                                   |
| rootClass-nodeKind                                       | The values of `sh:rootClass` in a shape are either [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) or [blank nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) that are well-formed SHACL lists where all members are [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri). |
| uniqueValuesFor-node                                   | An [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) of a property, or a SHACL list where each member is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) of a property. |

#### 6.13 SHACL Shapes to Validate Shapes Graphs

*This section is non-normative.*

The SHACL 1.2 Overview's [SHACL-SHACL Appendix](https://w3c.github.io/data-shapes/shacl12-overview/#shacl-shacl) [shacl12-overview]
describes SHACL graphs that can be used to validate other SHACL Shapes graphs and thus may enforce many of the syntactic
constraints related to RDF data aiming to conform to the various SHACL specifications.

The SHACL-SHACL shapes graphs are available per specification and also as a bundled 'union'	at [http://www.w3.org/ns/shacl-shacl](https://www.w3.org/ns/shacl-shacl), as indicated in
the Overview's appendix.

#### 6.14 Summary of SHACL Core Validators

This section enumerates all normative validators of SHACL Core.
This section is automatically generated from other parts of this spec and hyperlinks are provided back
into the prose if the context of the validator is unclear.

| Validators by Constraint Component                                                                                                                                                                       |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| sh:ClassConstraintComponent: Let `$class` be a parameter value for `sh:class`. Let `classes` be a set of [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) so that when `$class` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) then the set only consists of exactly that IRI, and when `$class` is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) SHACL list then the set consists of exactly the members of the list. For each value node that is either a [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal), or a non-literal that is not a SHACL instance of any of the `classes` in the data graph, there is a validation result with the value node as `sh:value`. |
| sh:DatatypeConstraintComponent: Let `$datatype` be a parameter value for `sh:datatype`. Let `datatypes` be a set of [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) so that when `$datatype` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) then the set only consists of exactly that IRI, and when `$datatype` is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) SHACL list then the set consists of exactly the members of the list. For each value node that is not a [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal), or is a [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) with a datatype that matches none of the `datatypes`, there is a validation result with the value node as `sh:value`. The datatype of a literal is determined following the [datatype](https://www.w3.org/TR/sparql12-query/#func-datatype) function of SPARQL 1.2. A [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) matches a datatype if the [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal)'s datatype has the same [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) and, for the datatypes supported by SPARQL 1.2, is not an [ill-typed](https://www.w3.org/TR/rdf12-concepts/#section-Graph-Literal) literal. |
| sh:NodeKindConstraintComponent: Let `$nodeKind` be a parameter value for `sh:nodeKind`. Let `nodeKinds` be a set of [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) so that when `$nodeKind` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) then the set only consists of exactly that IRI, and when `$nodeKind` is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) SHACL list then the set consists of exactly the members of the list. For each value node that matches none of the `nodeKinds`, there is a validation result with the value node as `sh:value`. Any [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) matches only `sh:IRI`, `sh:BlankNodeOrIRI` and `sh:IRIOrLiteral`. Any [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) matches only `sh:BlankNode`, `sh:BlankNodeOrIRI` and `sh:BlankNodeOrLiteral`. Any [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) matches only `sh:Literal`, `sh:BlankNodeOrLiteral` and `sh:IRIOrLiteral`. Any [triple term](https://www.w3.org/TR/rdf12-concepts/#dfn-triple-term) matches only `sh:TripleTerm`. |
| sh:MinCountConstraintComponent: Let `$minCount` be a parameter value for `sh:minCount`. If the number of value nodes is less than `$minCount`, there is a validation result. |
| sh:MaxCountConstraintComponent: Let `$maxCount` be a parameter value for `sh:maxCount`. If the number of value nodes is greater than `$maxCount`, there is a validation result. |
| sh:MinExclusiveConstraintComponent: Let `$minExclusive` be a parameter value for `sh:minExclusive v`. For each value node where the SPARQL expression `$minExclusive < v` does not return `true`, there is a validation result with `v` as `sh:value`. |
| sh:MinInclusiveConstraintComponent: Let `$minInclusive` be a parameter value for `sh:minInclusive v`. For each value node where the SPARQL expression `$minInclusive <= v` does not return `true`, there is a validation result with `v` as `sh:value`. |
| sh:MaxExclusiveConstraintComponent: Let `$maxExclusive` be a parameter value for `sh:maxExclusive v`. For each value node where the SPARQL expression `$maxExclusive > v` does not return `true`, there is a validation result with `v` as `sh:value`. |
| sh:MaxInclusiveConstraintComponent: Let `$maxInclusive` be a parameter value for `sh:maxInclusive v`. For each value node where the SPARQL expression `$maxInclusive >= v` does not return `true`, there is a validation result with `v` as `sh:value`. |
| sh:MinLengthConstraintComponent: Let `$minLength` be a parameter value for `sh:minLength v`. For each value node where the length (as defined by the [SPARQL STRLEN function](https://www.w3.org/TR/sparql12-query/#func-strlen)) of the string representation of `v` (as defined by the [SPARQL str function](https://www.w3.org/TR/sparql12-query/#func-str)) is less than `$minLength`, or where `v` is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node), there is a validation result with `v` as `sh:value`. |
| sh:MaxLengthConstraintComponent: Let `$maxLength` be a parameter value for `sh:maxLength v`. For each value node where the length (as defined by the [SPARQL STRLEN function](https://www.w3.org/TR/sparql12-query/#func-strlen)) of the string representation of `v` (as defined by the [SPARQL str function](https://www.w3.org/TR/sparql12-query/#func-str)) is greater than `$maxLength`, or where `v` is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node), there is a validation result with `v` as `sh:value`. |
| sh:PatternConstraintComponent: Let `$pattern` be a parameter value for `sh:pattern`. Let `$flags` be a parameter value for `sh:flags`. For each value node that is a blank node or where the string representation (as defined by the [SPARQL str function](https://www.w3.org/TR/sparql12-query/#func-str)) does not match the regular expression `$pattern` (as defined by the [SPARQL REGEX function](https://www.w3.org/TR/sparql12-query/#func-regex)), there is a validation result with the value node as `sh:value`. If `$flags` has a value then the matching *MUST* follow the definition of the 3-argument variant of the SPARQL REGEX function, using `$flags` as third argument. |
| sh:SingleLineConstraintComponent: Let `$singleLine` be a parameter value for `sh:singleLine`. If `$singleLine` is `true`, then, for each value node that is a literal where the lexical form contains any of the characters U+000A (line feed), U+000B (vertical tab), U+000C (form feed) or U+000D (carriage return), there is a validation result. |
| sh:LanguageInConstraintComponent: Let `$languageIn` be a value of `sh:languageIn`. For each value node that is either not a [literal](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-literal) or that does not have a language tag matching any of the basic language ranges that are the members of `$languageIn` following the filtering schema defined by the [SPARQL langMatches](https://www.w3.org/TR/sparql12-query/#func-langMatches) function, there is a validation result with the value node as `sh:value`. |
| sh:UniqueLangConstraintComponent: Let `$uniqueLang` be a parameter value for `sh:uniqueLang`. If `$uniqueLang` is `true rdf:dirLangString` then for each non-empty language tag that is used by at least two value nodes, there is a validation result. For value nodes of [datatype](https://www.w3.org/TR/rdf12-concepts/#dfn-datatype), the [base direction](https://www.w3.org/TR/rdf12-concepts/#dfn-base-direction) is included in the uniqueness condition, e.g., `"1"@ar--rtl` and `"1"@ar--ltr` are different, as is the pair `"1"@ar--rtl` and `"1"@ar`. |
| sh:MemberShapeConstraintComponent: Let `$memberShape` be a parameter value for `sh:memberShape v`. Each value node must be a SHACL list - if `v` is not a SHACL list there is a validation result with `v` as `sh:value`. If any member `m v` of the SHACL list does not conform to `$memberShape`, there is a validation result with `v` as `sh:value`. |
| sh:MinListLengthConstraintComponent: Let `$minListLength` be a parameter value for `sh:minListLength v`. Each value node must be a SHACL list - if `v` is not a SHACL list there is a validation result with `v` as `sh:value`. If the number of members in a list `v` is less than `$minListLength`, there is a validation result with `v` as `sh:value`. |
| sh:MaxListLengthConstraintComponent: Let `$maxListLength` be a parameter value for `sh:maxListLength v`. Each value node must be a SHACL list - if `v` is not a SHACL list there is a validation result with `v` as `sh:value`. If the number of members in the list `v` is greater than `$maxListLength`, there is a validation result with `v` as `sh:value`. |
| sh:UniqueMembersConstraintComponent: Let `$uniqueMembers` be a parameter value for `sh:uniqueMembers v`. Each value node must be a SHACL list - if `v` is not a SHACL list there is a validation result with `v` as `sh:value`. If `$uniqueMembers` is `true` and the list `v` has duplicate members, there is a validation result with `v` as `sh:value`. |
| sh:EqualsConstraintComponent: Let `$equals` be a value of `sh:equals`, and `$path` be the SHACL property path represented by `$equals` in the shapes graph. Let `$otherNodes` be the set of [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) that can be reached from the focus node via `$path`. For each value node that does not exist in `$otherNodes`, there is a validation result with the value node as `sh:value`. For each [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) in `$otherNodes` that is not one of the value nodes, there is a validation result with that [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) as `sh:value`. |
| sh:DisjointConstraintComponent: Let `$disjoint` be a parameter value of `sh:disjoint`, and `$path` be the SHACL property path represented by `$disjoint` in the shapes graph. Let `$otherNodes` be the set of [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) that can be reached from the focus node via `$path`. For each value node that is also in `$otherNodes`, there is a validation result with the value node as `sh:value`. |
| sh:SubsetOfConstraintComponent: Let `$subsetOf` be a value of `sh:subsetOf`, and `$path` be the SHACL property path represented by `$subsetOf` in the shapes graph. Let `$otherNodes` be the set of [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) that can be reached from the focus node via `$path`. For each value node that does not exist in `$otherNodes`, there is a validation result with the value node as `sh:value`. |
| sh:LessThanConstraintComponent: Let `$lessThan` be a value of `sh:lessThan`, and `$path` be the SHACL property path represented by `$lessThan` in the shapes graph. Let `$otherNodes` be the set of [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) that can be reached from the focus node via `$path`. For each pair of a value node and a member of `$otherNodes` where the first value is not less than the second value (based on SPARQL's `<` operator) or where the two values cannot be compared, there is a validation result with the value node as `sh:value`. |
| sh:LessThanOrEqualsConstraintComponent: Let `$lessThanOrEquals` be a value of `sh:lessThanOrEquals`, and `$path` be the SHACL property path represented by `$lessThanOrEquals` in the shapes graph. Let `$otherNodes` be the set of [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) that can be reached from the focus node via `$path`. For each pair of a value node and a member of `$otherNodes` where the first value is not less than or equal to the second value (based on SPARQL's `<=` operator) or where the two values cannot be compared, there is a validation result with the value node as `sh:value`. |
| sh:NotConstraintComponent: Let `$not` be a value of `sh:not v`. For each value node: A failure *MUST* be produced if the conformance checking of `v` against the shape `$not` produces a failure. Otherwise, if `v` conforms to the shape `$not`, there is a validation result with `v` as `sh:value`. |
| sh:AndConstraintComponent: Let `$and` be a value of `sh:and v`. For each value node: A failure *MUST* be produced if the conformance checking of `v` against any of the members of `$and` produces a failure. Otherwise, if `v` does not conform to each member of `$and`, there is a validation result with `v` as `sh:value`. |
| sh:OrConstraintComponent: Let `$or` be a value of `sh:or v`. For each value node: A failure *MUST* be produced if the conformance checking of `v` against any of the members of `$or` produces a failure. Otherwise, if `v` conforms to none of the members of `$or` there is a validation result with `v` as `sh:value`. |
| sh:XoneConstraintComponent: Let `$xone` be a value of `sh:xone v`. For each value node let `N` be the number of the shapes that are members of `$xone` where `v` conforms to the shape. A failure *MUST* be produced if the conformance checking of `v` against any of the members produces a failure. Otherwise, if `N` is not exactly `1`, there is a validation result with `v` as `sh:value`. |
| sh:NodeConstraintComponent: Let `$node` be a value of `sh:node v`. For each value node: A failure *MUST* be produced if the conformance checking of `v` against `$node` produces a failure. Otherwise, if `v` does not conform to `$node`, there is a validation result with `v` as `sh:value`. |
| sh:PropertyConstraintComponent: Let `$property` be a value of `sh:property v`. For each value node: A failure *MUST* be produced if the validation of `v` as focus node against the property shape `$property v` produces a failure. Otherwise, the validation results are the results of validating as focus node against the property shape `$property`. |
| sh:SomeValueConstraintComponent: Let `$someValue` be a value of `sh:someValue`. A failure *MUST* be produced if the conformance checking of any value node against `$someValue` produces a failure, unless at least one of the value nodes conforms to `$someValue`. Otherwise, if none of the value nodes conforms to `$someValue`, there is a validation result. |
| sh:QualifiedMinCountConstraintComponent: Let `$qualifiedValueShape` be a value of `sh:qualifiedValueShape`. Let `$qualifiedMinCount` be a parameter value for `sh:qualifiedMinCount`. Let `C v` be the number of value nodes where `v` conforms to `$qualifiedValueShape` and where `v` does not conform to any of the sibling shapes for the *current* shape, i.e. the shape that `v` is validated against and which has `$qualifiedValueShape` as its value for `sh:qualifiedValueShape`. A failure *MUST* be produced if any of the said conformance checks produces a failure. Otherwise, there is a validation result if `C` is less than `$qualifiedMinCount`. The constraint component for `sh:qualifiedMinCount` is `sh:QualifiedMinCountConstraintComponent`. |
| sh:QualifiedMaxCountConstraintComponent: Let `$qualifiedMaxCount` be a parameter value for `sh:qualifiedMaxCount`. Let `C` be as defined for `sh:qualifiedMinCount` above. A failure *MUST* be produced if any of the said conformance checks produces a failure. Otherwise, there is a validation result if `C` is greater than `$qualifiedMaxCount`. The constraint component for `sh:qualifiedMaxCount` is `sh:QualifiedMaxCountConstraintComponent`. |
| sh:ReifierShapeConstraintComponent: Let `$reifierShape` be a value of `sh:reifierShape`, let `$reificationRequired` be the value of `sh:reificationRequired` (if any), and let `$path` be the value of `sh:path v` of the property shape. For each value node, let `t` be the [triple term](https://www.w3.org/TR/rdf12-concepts/#dfn-triple-term) (focus node, `$path`, `v`), and let the reifiers of `t r` be the [nodes](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) for which the data graph contains the [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple). For each reifier `r` of `t`, a failure *MUST* be produced if validating `r $reifierShape` as focus node against the node shape produces a failure. Otherwise, for each reifier `r` of `t` that does not conform to `$reifierShape`, there is a validation result with `v` as `sh:value`. If `$reificationRequired` is `true` and `t` has no reifiers, there is a validation result with `v` as `sh:value`. |
| sh:ClosedConstraintComponent: Let `$closed` be a parameter value for `sh:closed`. Let `$ignoredProperties` be a value for `sh:ignoredProperties`. If `$closed` is `true` or `sh:ByTypes` and `P` is the set of properties defined below, then there is a validation result for each [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) that has a value node as its [subject](https://www.w3.org/TR/rdf12-concepts/#dfn-subject) and a [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate) that is not in `P`. If `$ignoredProperties` has a value then the properties enumerated as members of this SHACL list are also permitted for the value node. The validation result *MUST* have the [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate) of the triple as its `sh:resultPath`, and the [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) of the triple as its `sh:value`. If `$closed` is `true`, then `P` is the set of [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) properties that can be reached from the current shape via the SPARQL path `sh:property/sh:path`. If `$closed` is `sh:ByTypes`, then `P` is the set of [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) properties that can be reached from the value node via the following algorithm, plus `rdf:type`: `function collectProperties(S)     add all IRI properties that can be reached from S via the SPARQL path             sh:property/sh:path     if S is a SHACL instance of rdfs:Class in the shapes graph {         for each triple in the shapes graph matching (S rdfs:subClassOf ?o)             collectProperties(?o)         for each triple in the shapes graph matching (?s sh:targetClass S)             collectProperties(?s)     }     if S is a SHACL instance of sh:NodeShape in the shapes graph         for each triple in the shapes graph matching (S sh:node ?o)             collectProperties(?o)  for each rdf:type T of the value node in the data graph     collectProperties(T)` Note that implementations need to avoid infinite loops in the algorithm above by preventing it from visiting the same `S` twice. |
| sh:HasValueConstraintComponent: Let `$hasValue` be a parameter value for `sh:hasValue`. If the RDF term `$hasValue` is not among the value nodes, there is a validation result. |
| sh:InConstraintComponent: Let `$in` be a value of `sh:in`. For each value node that is not a member of `$in`, there is a validation result with the value node as `sh:value`. |
| sh:RootClassConstraintComponent: Let `$rootClass` be a parameter value for `sh:rootClass`. Let `classes` be a set of [IRIs](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) so that when `$rootClass` is an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) then the set only consists of exactly that IRI, and when `$rootClass` is a [blank node](https://www.w3.org/TR/rdf12-concepts/#dfn-blank-node) SHACL list then the set consists of exactly the members of the list. For each value node that is either not an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri), or an [IRI](https://www.w3.org/TR/rdf12-concepts/#dfn-iri) that is neither equal to nor a SHACL subclass in the data graph of any of the `classes`, there is a validation result with the value node as `sh:value`. |
| sh:UniqueValuesForConstraintComponent: Let `$uniqueValuesFor` be a value of `sh:uniqueValuesFor S` in shape. Let `$properties` be the set as follows: If `$uniqueValuesFor` is an `IRI` then `$properties = { $uniqueValuesFor }`. If `$uniqueValuesFor` is a SHACL list, then `$properties` is the set of the members of that list. Let `$targetNodes` be the target nodes of `S`. These are determined from the targets of `S` even if the focus node has been provided directly, for example because `S` is a value of `sh:node V`. For each value node for which there exists another [node](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-node) in `$targetNodes` that has exactly the same values for all properties in `$properties` as `V` there is a validation result. No result is produced if `V` has no values for any of the properties in `$properties`. |

#### 6.15 Security and Privacy Considerations

*This section is non-normative.*

Like most RDF-based technologies, SHACL processors may operate on graphs that are combined
from various sources. Some applications may have an open "linked data" architecture and dynamically
assemble RDF triples from sources that are outside of an organization's network of trust.
Since RDF allows anyone to add statements about any resource, triples may modify the originally
intended semantics of shape definitions or nodes in a data graph and thus lead to misleading results.
Protection against this scenario can be achieved by only using trusted
and verified RDF sources and eliminating the possibility that graphs are dynamically added via `owl:imports` and `sh:shapesGraph`.

In cases where users can access SHACL validation tools but not the underlying graphs, the validation
report may expose content that is considered private (e.g., as values of `sh:value` and `sh:resultMessage`).

#### 6.16 Index

##### 6.16.1 Terms defined by this specification

- alternative path §4.3
- class target §3.1.3.2
- complex path §4.
- conditions §3.1.7
- Conformance checking §6.8
- conforms §6.8
- constraint §3.1.1
- constraint component §3.1.1
- data graph §6.2
- deactivated §3.1.6
- deactivated constraints §3.1.6
- deep copy §1.1
- equivalent paths §4.
- evaluation §5.
- evaluation failure §5.
- explicit shape target §3.1.3.7
- failure §6.7.1
- focus graph §5.
- focus node §3.1.2
- function name §5.
- ill-formed §1.3
- incomplete §6.9.3.1
- incompleteness values §6.9.3.1
- input focus node §5.
- inverse path §4.4
- IRI expression §5.1
- kind §3.1.1
- Language tags §1.1
- list-taking constraint parameters §6.7.3
- literal expression §5.2
- mandatory parameters §3.1.1
- meets the conditions §3.1.7
- members §1.1
- node expression §5.
- node expression function §5.
- node shape §3.2
- node target §3.1.3.1
- non-validating properties §6.11
- objects-of target §3.1.3.5
- one-or-more path §4.6
- optional parameters §3.1.1
- output nodes §5.
- parameter value §6.10
- parameters §3.1.1
- path mapping §4.
- predicate path §4.1
- processing §6.
- processor §6.
- property §1.1
- property shape §3.3
- recursive shape §6.7.3
- refers §6.7.3
- results graph §6.3
- sequence path §4.2
- severity §3.1.4
- SHACL class §1.1
- SHACL instance §1.1
- SHACL list §1.1
- SHACL property path §4.
- SHACL subclass §1.1
- SHACL superclass §1.1
- SHACL types §1.1
- shape §3.1
- shape-expecting constraint parameters §6.7.3
- shapes graph §6.1
- sibling shapes §6.10.8.4
- SPARQL property paths §1.1
- subjects-of target §3.1.3.4
- target §3.1.3
- Target declarations §3.1.3
- target of a shape §3.1.3
- Validation §6.7
- Validation of a data graph against a shape: §6.7
- Validation of a data graph against a shapes graph: §6.7
- Validation of a focus node against a constraint: §6.7
- Validation of a focus node against a shape: §6.7
- validation report §6.9
- Validation Report Vocabulary §6.9
- validation results §6.9
- validators §3.1.1
- value §1.1
- value nodes §6.9.4
- well-formed §1.3
- where target §3.1.3.6
- zero-or-more path §4.5
- zero-or-one path §4.7

##### 6.16.2 Terms defined by reference

- [OWL2-MAPPING-TO-RDF] defines the following:
  * OWL 2 Web Ontology Language Mapping to RDF Graphs, Section 3.1.1
- [OWL2-SYNTAX] defines the following:
  * owl:imports
  * owl:versionIRI
- [RDF12-CONCEPTS] defines the following:
  * base direction
  * blank node
  * datatype
  * ill-typed
  * IRI
  * literal
  * node
  * object type
  * predicate
  * RDF datasets
  * RDF graph
  * RDF term
  * RDF triple
  * reifier
  * subject
  * triple term
- [SHACL12-OVERVIEW] defines the following:
  * SHACL-SHACL Appendix
- [SHACL12-PROFILING] defines the following:
  * Conforms To Shapes Graph
  * SHACL 1.2 Profiling's vocabulary
  * Validation Report
- [SHACL12-SPARQL] defines the following:
  * constraint components based on SPARQL
- [SPARQL12-QUERY] defines the following:
  * datatype
  * solution mapping
  * SPARQL 1.2
  * SPARQL langMatches
  * SPARQL REGEX function
  * SPARQL str function
  * SPARQL STRLEN function

#### 6.18 Changes between the original SHACL Core and SHACL 1.2 Core

*This section is non-normative.*

- Introduced node expressions as an extension point to dynamically compute lists of nodes. Generalized `sh:targetNode`, `sh:deactivated` and `sh:defaultValue`, and introduced `sh:values` to support node expressions.
- Added the new constraint component `sh:singleLine` (§6.10.4.4), see [Issue 177](https://github.com/w3c/data-shapes/issues/177)
- Added the new constraint component `sh:someValue` (§6.10.8.3), see [Issue 178](https://github.com/w3c/data-shapes/issues/178)
- Added the new class `sh:ShapeClass` for implicit class targets; see [Issue 212](https://github.com/w3c/data-shapes/issues/212)
- Moved SPARQL-based validators from Core to an Appendix of SHACL-SPARQL; see [Issue 271](https://github.com/w3c/data-shapes/issues/271)
- The §6.10.6 Property Pair Constraint Components now also support property paths as parameters; see [Issue 281](https://github.com/w3c/data-shapes/issues/281)
- Added new §6.10.5 List Constraint Components, see [Issue 391](https://github.com/w3c/data-shapes/issues/391) and [Issue 414](https://github.com/w3c/data-shapes/issues/414)
- Added the new value `sh:ByTypes` for `sh:closed` (§6.10.9.1); see [Issue 172](https://github.com/w3c/data-shapes/issues/172)
- The values of `sh:class` (§6.10.1.1) and `sh:datatype` (§6.10.1.2) can now also be lists, indicating a union of choices; see [Issue 160](https://github.com/w3c/data-shapes/issues/160)
- The values of `sh:nodeKind` (§6.10.1.3) can now also be lists, indicating a union of choices; see [Issue 407](https://github.com/w3c/data-shapes/issues/407)
- Added the new constraint component `sh:reifierShape` (§6.10.8.5); see [Issue 300](https://github.com/w3c/data-shapes/issues/300)
- Added parameter 6.4 Graph for rdfs:subClassOf Triples (§6.4) to look up rdfs:subClassOf triples in the union of the shapes graph and the data graph; see [Issue 185](https://github.com/w3c/data-shapes/issues/185)
- Generalized 6.11.7 sh:order (§6.11.7) to also allow xsd:integers; see [Issue 479](https://github.com/w3c/data-shapes/issues/479)
- Added new `sh:conformanceDisallows` property (§6.9.1.2) to the validation report; see [Issue 453](https://github.com/w3c/data-shapes/issues/453)
- Added annotation property 6.11.4 sh:codeIdentifier (§6.11.4); see [Issue 559](https://github.com/w3c/data-shapes/issues/559)
- Added the target types 3.1.3.6 Where Targets (sh:targetWhere) (§3.1.3.6) and 3.1.3.7 Explicit shape targets (sh:shape) (§3.1.3.7); see [Issue 517](https://github.com/w3c/data-shapes/issues/517)
- Added support for units and currencies 6.11.6 sh:unit (§6.11.6); see [Issue 709](https://github.com/w3c/data-shapes/issues/709)
- Added support for 6.11.3 sh:agentInstruction (§6.11.3) and 6.11.2 sh:intent (§6.11.2), see [Issue 725](https://github.com/w3c/data-shapes/issues/725)
- Added support for `rdf:dirLangString` to 6.10.4.6 sh:uniqueLang (§6.10.4.6), see [Issue 737](https://github.com/w3c/data-shapes/issues/737)
- Added the new constraint component `sh:rootClass` (§6.10.9.4), see [Issue 792](https://github.com/w3c/data-shapes/issues/792)
- Added the new constraint component `sh:subsetOf` (§6.10.6.3), see [Issue 786](https://github.com/w3c/data-shapes/issues/786)
- Added the graph types `sh:DataGraph` and `sh:ShapesGraph`; see [Issue 169](https://github.com/w3c/data-shapes/issues/169)
- Added the new constraint component `sh:uniqueValuesFor` (§6.10.9.5), see [Issue 661](https://github.com/w3c/data-shapes/issues/661)
- Added support for [`owl:versionIRI`](https://www.w3.org/TR/owl2-syntax/#Ontology_IRI_and_Version_IRI) in §6.1 Shapes Graph imports, and expanded the definition of well-formed shapes graphs to include import closure constraints from [owl2-syntax]; see [Issue 830](https://github.com/w3c/data-shapes/issues/830)
- Added the severities `sh:Trace` and `sh:Debug`, see 3.1.4 Declaring the Severity of a Shape or Constraint (§3.1.4)
- Individual constraints can now declare their own `sh:severity` (§3.1.4), `sh:message` (§3.1.5) and `sh:deactivated` (§3.1.6) using reification of the triples that hold their parameters
- Added the properties `sh:usedDataGraph` (§6.9.1.5), `sh:usedShapesGraph` (§6.9.1.6) and `sh:usedConfiguration` (§6.9.1.7) and the class `sh:ProcessorConfiguration` (§6.9.1.8) to the validation report
- Added the property `sh:conformsToShapesGraph` (§6.8.1) for data graphs
- Added the property `sh:condition` (§3.1.7) for shapes that only apply to the focus nodes that conform to given shapes
- Added the property `sh:dataGraph` (§6.6) to link shapes graphs to the data graphs they are intended to validate
- Added the node kind `sh:TripleTerm` to `sh:nodeKind` (§6.10.1.3)
- Added the new constraint component `sh:memberShape` (§6.10.5.1)
- Changed the meaning of `sh:name` and `sh:description` (§6.11.1): they now name and describe the defining characteristic of a shape, i.e. the property path of a property shape or the kind of resource targeted by a node shape, rather than the shape itself
- Added annotation property 6.11.5 sh:codeType (§6.11.5); see [Issue 1295](https://github.com/w3c/data-shapes/issues/1295)
- Added support for 6.9.3.1 Incomplete Data (§6.9.3.1); see [Issue 1299](https://github.com/w3c/data-shapes/issues/1299)

### A. References

#### A.1 Normative references

[BCP47]

[Tags for Identifying Languages](https://www.rfc-editor.org/info/bcp47). Addison Phillips; Mark Davis. IETF. September 2009. Best Current Practice. URL: <https://www.rfc-editor.org/info/bcp47>

[owl2-syntax]

[OWL 2 Web Ontology Language Structural Specification and Functional-Style Syntax (Second Edition)](https://www.w3.org/TR/owl2-syntax/). Boris Motik; Peter Patel-Schneider; Bijan Parsia. W3C. 11 December 2012. W3C Recommendation. URL: <https://www.w3.org/TR/owl2-syntax/>

[rdf12-concepts]

[RDF 1.2 Concepts and Abstract Data Model](https://www.w3.org/TR/rdf12-concepts/). Gregg Kellogg; Olaf Hartig; Pierre-Antoine Champin; Andy Seaborne. W3C. 16 November 2026. CRD. URL: <https://www.w3.org/TR/rdf12-concepts/>

[RFC2119]

[Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/info/rfc2119/). S. Bradner. IETF. March 1997. Best Current Practice. URL: <https://www.rfc-editor.org/info/rfc2119/>

[RFC8174]

[Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/info/rfc8174/). B. Leiba. IETF. May 2017. Best Current Practice. URL: <https://www.rfc-editor.org/info/rfc8174/>

[shacl-ucr]

[SHACL Use Cases and Requirements](https://www.w3.org/TR/shacl-ucr/). Simon Steyskal; Karen Coyle. W3C. 20 July 2017. W3C Working Group Note. URL: <https://www.w3.org/TR/shacl-ucr/>

[shacl12-node-expr]

[SHACL 1.2 Node Expressions](https://www.w3.org/TR/shacl12-node-expr/). Robert David; Holger Knublauch; Simon Steyskal. W3C. 16 November 2026. W3C Working Draft. URL: <https://www.w3.org/TR/shacl12-node-expr/>

[shacl12-profiling]

[SHACL 1.2 Profiling](https://www.w3.org/TR/shacl12-profiling/). Nicholas Car; Alexander Nelson; Yousouf Taghzouti; Scott Henninger; Matt Goldberg. W3C. 25 November 2026. W3C Working Draft. URL: <https://www.w3.org/TR/shacl12-profiling/>

[shacl12-sparql]

[SHACL 1.2 SPARQL-Related Features](https://www.w3.org/TR/shacl12-sparql/). Holger Knublauch; Matt Goldberg; Scott Henninger; Livio Robaldo. W3C. 19 November 2026. W3C Working Draft. URL: <https://www.w3.org/TR/shacl12-sparql/>

[sparql12-entailment]

[SPARQL 1.2 Entailment Regimes](https://www.w3.org/TR/sparql12-entailment/). Peter Patel-Schneider. W3C. 9 April 2026. W3C Working Draft. URL: <https://www.w3.org/TR/sparql12-entailment/>

[sparql12-query]

[SPARQL 1.2 Query Language](https://www.w3.org/TR/sparql12-query/). Olaf Hartig; Andy Seaborne; Ruben Taelman; Gregory Williams; Thomas Pellissier Tanon. W3C. 19 November 2026. W3C Working Draft. URL: <https://www.w3.org/TR/sparql12-query/>

#### A.2 Informative references

[json-ld]

[JSON-LD 1.0](https://www.w3.org/TR/json-ld/). Manu Sporny; Gregg Kellogg; Markus Lanthaler. W3C. 3 November 2020. W3C Recommendation. URL: <https://www.w3.org/TR/json-ld/>

[owl2-mapping-to-rdf]

[OWL 2 Web Ontology Language Mapping to RDF Graphs (Second Edition)](https://www.w3.org/TR/owl2-mapping-to-rdf/). Peter Patel-Schneider; Boris Motik. W3C. 11 December 2012. W3C Recommendation. URL: <https://www.w3.org/TR/owl2-mapping-to-rdf/>

[rdf12-turtle]

[RDF 1.2 Turtle](https://www.w3.org/TR/rdf12-turtle/). Gregg Kellogg; Andy Seaborne; Dominik Tomaszuk. W3C. 11 November 2026. W3C Working Draft. URL: <https://www.w3.org/TR/rdf12-turtle/>

[shacl12-core]

[SHACL 1.2 Core](https://www.w3.org/TR/shacl12-core/). Holger Knublauch; Thomas Bergwinkl; Yousouf Taghzouti; Jesse Wright. W3C. 24 November 2026. W3C Working Draft. URL: <https://www.w3.org/TR/shacl12-core/>

[shacl12-inference-rules]

[SHACL 1.2 Inference Rules](https://www.w3.org/TR/shacl12-inference-rules/). Holger Knublauch; Matt Goldberg; Scott Henninger; Livio Robaldo; Simon Steyskal. W3C. 23 November 2026. W3C Working Draft. URL: <https://www.w3.org/TR/shacl12-inference-rules/>

[shacl12-overview]

[SHACL 1.2 Overview](https://w3c.github.io/data-shapes/shacl12-overview/). W3C. W3C Editor's Draft. URL: <https://w3c.github.io/data-shapes/shacl12-overview/>

[shacl12-ui]

[SHACL 1.2 User Interfaces](https://www.w3.org/TR/shacl12-ui/). Edmond Chuc; Thomas Bergwinkl; Ieben Smessaert; Daniël Beeke. W3C. 20 November 2026. W3C Working Draft. URL: <https://www.w3.org/TR/shacl12-ui/>

[sparql12-rl]

[SPARQL 1.2 RL](https://www.w3.org/TR/sparql12-rl/). Robert David; David Habgood; Andy Seaborne; Simon Steyskal. W3C. 26 November 2026. W3C Working Draft. URL: <https://www.w3.org/TR/sparql12-rl/>

Permalink

**Referenced in:**

- Not referenced in this document.

Permalink

**Referenced in:**

- Not referenced in this document.

Permalink

**Referenced in:**

- § 1.1 Terminology (2) (3) (4) (5)
- § 1.4 Relationship between SHACL and RDFS inferencing
- § 2.6 Introducing some SHACL Terminology (2)
- § 3.1 Shapes (2) (3) (4) (5)
- § 3.1.1 Constraints, Parameters and Constraint Components (2) (3) (4) (5) (6)
- § 3.1.3.1 Node targets (sh:targetNode) (2)
- § 3.1.3.2 Class-based Targets (sh:targetClass)
- § 3.1.3.4 Subjects-of targets (sh:targetSubjectsOf) (2)
- § 3.1.3.5 Objects-of targets (sh:targetObjectsOf) (2)
- § 3.1.3.6 Where Targets (sh:targetWhere)
- § 3.1.3.7 Explicit shape targets (sh:shape) (2)
- § 3.1.4 Declaring the Severity of a Shape or Constraint (2)
- § 3.1.6 Deactivating Shapes and Constraints (2) (3)
- § 3.1.7 Conditional Shapes (sh:condition) (2)
- § 3.2 Node Shapes
- § 3.3 Property Shapes (2) (3) (4) (5) (6) (7) (8) (9)
- § 4.2 Sequence Paths
- § 6.5 Linking data graphs to shapes graphs (sh:shapesGraph)
- § 6.6 Linking shapes graphs to data graphs (sh:dataGraph)
- § 6.7 Validation
- § 6.7.3 Handling of Recursive Shapes (2) (3) (4)
- § 6.9.1.4 Syntax Checking of Shapes Graph (sh:shapesGraphWellFormed)
- § 6.9.2.2 Path (sh:resultPath)
- § 6.9.2.3 Value (sh:value)
- § 6.9.2.4 Source (sh:sourceShape)
- § 6.9.2.8 Severity (sh:resultSeverity) (2) (3)
- § 6.9.3.1 Incomplete Data (2) (3) (4) (5)
- § 6.9.4.2 Value Nodes of Property Shapes (2) (3)
- § 6.10 Core Constraint Components (2)
- § 6.10.4.5 sh:languageIn
- § 6.10.6.1 sh:equals
- § 6.10.6.2 sh:disjoint
- § 6.10.6.3 sh:subsetOf
- § 6.10.6.4 sh:lessThan (2) (3) (4)
- § 6.10.6.5 sh:lessThanOrEquals (2) (3) (4)
- § 6.10.7.1 sh:not
- § 6.10.7.2 sh:and
- § 6.10.7.3 sh:or
- § 6.10.7.4 sh:xone
- § 6.10.8.1 sh:node
- § 6.10.8.2 sh:property
- § 6.10.8.3 sh:someValue
- § 6.10.8.4 sh:qualifiedValueShape, sh:qualifiedMinCount, sh:qualifiedMaxCount (2) (3) (4) (5)
- § 6.10.8.5 sh:reifierShape, sh:reificationRequired (2) (3)
- § 6.10.9.1 sh:closed, sh:ignoredProperties (2)
- § 6.10.9.3 sh:in
- § 6.10.9.5 sh:uniqueValuesFor (2) (3) (4)
- § 6.11.1 sh:name and sh:description (2) (3) (4) (5)
- § 6.11.2 sh:intent
- § 6.11.3 sh:agentInstruction
- § 6.11.4 sh:codeIdentifier
- § 6.11.5 sh:codeType
- § 6.11.6 sh:unit
- § 6.11.7 sh:order
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4) (5) (6) (7) (8) (9) (10) (11) (12) (13) (14) (15) (16) (17) (18) (19) (20) (21) (22) (23) (24) (25) (26) (27) (28) (29)
- § 6.14 Summary of SHACL Core Validators (2) (3) (4) (5) (6) (7) (8) (9) (10) (11) (12) (13) (14) (15) (16) (17) (18) (19) (20) (21) (22) (23) (24) (25) (26)

Permalink

**Referenced in:**

- § 1.1 Terminology
- § 4. SHACL Property Paths
- § 6.10.8.4 sh:qualifiedValueShape, sh:qualifiedMinCount, sh:qualifiedMaxCount

Permalink

**Referenced in:**

- § 3.1 Shapes
- § 4.2 Sequence Paths (2)
- § 4.3 Alternative Paths
- § 6.7.3 Handling of Recursive Shapes
- § 6.10.1.1 sh:class (2)
- § 6.10.1.2 sh:datatype (2)
- § 6.10.1.3 sh:nodeKind (2)
- § 6.10.4.5 sh:languageIn
- § 6.10.7.2 sh:and (2) (3)
- § 6.10.7.3 sh:or (2) (3)
- § 6.10.7.4 sh:xone (2) (3)
- § 6.10.9.1 sh:closed, sh:ignoredProperties (2) (3)
- § 6.10.9.3 sh:in (2) (3)
- § 6.10.9.4 sh:rootClass (2)
- § 6.10.9.5 sh:uniqueValuesFor (2)
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4) (5) (6) (7) (8) (9) (10) (11) (12) (13) (14) (15)
- § 6.14 Summary of SHACL Core Validators (2) (3) (4) (5) (6)

Permalink

**Referenced in:**

- § 3.1 Shapes
- § 4.2 Sequence Paths (2)
- § 4.3 Alternative Paths
- § 6.7.3 Handling of Recursive Shapes
- § 6.10.1.1 sh:class
- § 6.10.1.2 sh:datatype
- § 6.10.1.3 sh:nodeKind
- § 6.10.4.5 sh:languageIn (2)
- § 6.10.7.2 sh:and (2) (3)
- § 6.10.7.3 sh:or (2) (3)
- § 6.10.7.4 sh:xone (2) (3) (4)
- § 6.10.9.1 sh:closed, sh:ignoredProperties (2)
- § 6.10.9.3 sh:in (2) (3) (4)
- § 6.10.9.4 sh:rootClass
- § 6.10.9.5 sh:uniqueValuesFor (2)
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4) (5) (6) (7) (8) (9) (10) (11) (12) (13) (14) (15)
- § 6.14 Summary of SHACL Core Validators (2) (3) (4) (5) (6) (7) (8) (9) (10)

Permalink

**Referenced in:**

- § 1.1 Terminology (2)
- § 6.9.2 Validation Result (sh:ValidationResult)
- § 6.10.9.4 sh:rootClass
- § 6.14 Summary of SHACL Core Validators

Permalink

**Referenced in:**

- § 1.1 Terminology
- § 3.1 Shapes
- § 3.1.7 Conditional Shapes (sh:condition)

Permalink

**Referenced in:**

- § 1.1 Terminology
- § 6.4 Graph for rdfs:subClassOf Triples (2)

Permalink

**Referenced in:**

- § 1.1 Terminology
- § 2.6 Introducing some SHACL Terminology
- § 3.1.3.3 Implicit Class Targets and sh:ShapeClass

Permalink

**Referenced in:**

- § 2.6 Introducing some SHACL Terminology
- § 3.1 Shapes
- § 3.1.1 Constraints, Parameters and Constraint Components
- § 3.1.3.2 Class-based Targets (sh:targetClass) (2)
- § 3.1.3.3 Implicit Class Targets and sh:ShapeClass (2) (3) (4) (5) (6) (7) (8) (9)
- § 3.1.3.6 Where Targets (sh:targetWhere)
- § 3.1.7 Conditional Shapes (sh:condition) (2)
- § 3.2 Node Shapes (2)
- § 3.3 Property Shapes (2)
- § 6.4 Graph for rdfs:subClassOf Triples
- § 6.9.1 Validation Report (sh:ValidationReport)
- § 6.9.1.3 Result (sh:result)
- § 6.9.1.9 Node Assignment Count (sh:nodeAssignmentCount)
- § 6.9.1.10 Assignment (sh:assignment)
- § 6.10.1.1 sh:class (2)
- § 6.10.7.3 sh:or
- § 6.10.8.3 sh:someValue
- § 6.11.8 sh:group
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4) (5)
- § 6.14 Summary of SHACL Core Validators

Permalink

**Referenced in:**

- § 6.9.2.2 Path (sh:resultPath)

Permalink

**Referenced in:**

- § 1.3 Conformance (2)
- § 3.1 Shapes
- § 3.1.1 Constraints, Parameters and Constraint Components
- § 3.1.3.3 Implicit Class Targets and sh:ShapeClass
- § 6.1 Shapes Graph
- § 6.7.2 Handling of Ill-formed Shapes Graphs
- § 6.10 Core Constraint Components (2)
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4)

Permalink

**Referenced in:**

- § 1.3 Conformance (2)
- § 3.1 Shapes
- § 3.1.3.6 Where Targets (sh:targetWhere)
- § 3.1.7 Conditional Shapes (sh:condition)
- § 3.3 Property Shapes (2) (3) (4)
- § 4. SHACL Property Paths (2) (3)
- § 4.2 Sequence Paths
- § 4.3 Alternative Paths
- § 4.4 Inverse Paths
- § 4.5 Zero-Or-More Paths
- § 4.6 One-Or-More Paths
- § 4.7 Zero-Or-One Paths
- § 5.1 IRI Expressions
- § 5.2 Literal Expressions
- § 6.1 Shapes Graph
- § 6.9.1.4 Syntax Checking of Shapes Graph (sh:shapesGraphWellFormed) (2)
- § 6.9.2.2 Path (sh:resultPath)
- § 6.10.1.1 sh:class
- § 6.10.1.2 sh:datatype
- § 6.10.1.3 sh:nodeKind
- § 6.10.5.1 sh:memberShape
- § 6.10.6.1 sh:equals
- § 6.10.6.2 sh:disjoint
- § 6.10.6.3 sh:subsetOf
- § 6.10.6.4 sh:lessThan
- § 6.10.6.5 sh:lessThanOrEquals
- § 6.10.7.1 sh:not
- § 6.10.7.2 sh:and
- § 6.10.7.3 sh:or
- § 6.10.7.4 sh:xone
- § 6.10.8.1 sh:node
- § 6.10.8.2 sh:property
- § 6.10.8.3 sh:someValue
- § 6.10.8.4 sh:qualifiedValueShape, sh:qualifiedMinCount, sh:qualifiedMaxCount
- § 6.10.8.5 sh:reifierShape, sh:reificationRequired
- § 6.10.9.4 sh:rootClass
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4) (5) (6) (7) (8) (9) (10) (11) (12) (13) (14) (15) (16) (17) (18) (19) (20) (21) (22) (23) (24) (25) (26) (27) (28) (29) (30) (31) (32) (33) (34)
- § 6.18 Changes between the original SHACL Core and SHACL 1.2 Core

Permalink

**Referenced in:**

- § 2.6 Introducing some SHACL Terminology (2)
- § 3.1.1 Constraints, Parameters and Constraint Components (2)
- § 3.1.2 Focus Nodes (2) (3) (4)
- § 3.1.3 Targets (2) (3) (4)
- § 3.1.3.1 Node targets (sh:targetNode)
- § 3.1.3.3 Implicit Class Targets and sh:ShapeClass
- § 3.1.3.6 Where Targets (sh:targetWhere)
- § 3.1.3.7 Explicit shape targets (sh:shape)
- § 3.1.4 Declaring the Severity of a Shape or Constraint (2)
- § 3.1.5 Declaring Messages for a Shape or Constraint
- § 3.1.6 Deactivating Shapes and Constraints (2) (3)
- § 3.1.7 Conditional Shapes (sh:condition) (2) (3) (4) (5)
- § 3.2 Node Shapes
- § 3.3 Property Shapes
- § 6.1 Shapes Graph
- § 6.7 Validation (2) (3) (4) (5) (6) (7) (8)
- § 6.8 Conformance Checking (2) (3)
- § 6.9.1.9 Node Assignment Count (sh:nodeAssignmentCount)
- § 6.9.1.10 Assignment (sh:assignment)
- § 6.9.2.4 Source (sh:sourceShape)
- § 6.9.2.8 Severity (sh:resultSeverity)
- § 6.9.3 Validation Details (sh:ShapeAssignment)
- § 6.9.3.1 Incomplete Data
- § 6.10 Core Constraint Components
- § 6.10.7.1 sh:not (2)
- § 6.10.7.2 sh:and
- § 6.10.7.3 sh:or
- § 6.10.7.4 sh:xone (2)
- § 6.10.8.1 sh:node
- § 6.10.8.3 sh:someValue (2) (3)
- § 6.10.8.4 sh:qualifiedValueShape, sh:qualifiedMinCount, sh:qualifiedMaxCount (2) (3) (4)
- § 6.10.9.5 sh:uniqueValuesFor (2) (3)
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4) (5) (6) (7) (8) (9) (10) (11) (12)
- § 6.14 Summary of SHACL Core Validators (2)

Permalink

**Referenced in:**

- § 2.6 Introducing some SHACL Terminology (2) (3)
- § 3.1.1 Constraints, Parameters and Constraint Components (2) (3) (4)
- § 6. Validation and Graphs
- § 6.7 Validation
- § 6.9.2.5 Constraint Component (sh:sourceConstraintComponent)
- § 6.10 Core Constraint Components (2)
- § 6.10.2 Cardinality Constraint Components
- § 6.10.8.4 sh:qualifiedValueShape, sh:qualifiedMinCount, sh:qualifiedMaxCount (2)
- § 6.14 Summary of SHACL Core Validators (2)

Permalink

**Referenced in:**

- § 3.1.1 Constraints, Parameters and Constraint Components (2) (3)
- § 6.10 Core Constraint Components
- § 6.10.8.4 sh:qualifiedValueShape, sh:qualifiedMinCount, sh:qualifiedMaxCount (2) (3)

Permalink

**Referenced in:**

- § 3.1.1 Constraints, Parameters and Constraint Components
- § 6.10.8.4 sh:qualifiedValueShape, sh:qualifiedMinCount, sh:qualifiedMaxCount
- § 6.10.8.5 sh:reifierShape, sh:reificationRequired

Permalink

**Referenced in:**

- § 2.6 Introducing some SHACL Terminology (2) (3)
- § 3.1 Shapes (2)
- § 3.1.1 Constraints, Parameters and Constraint Components (2)
- § 3.1.4 Declaring the Severity of a Shape or Constraint
- § 3.1.5 Declaring Messages for a Shape or Constraint
- § 3.1.6 Deactivating Shapes and Constraints (2)
- § 6.7 Validation
- § 6.9.2.8 Severity (sh:resultSeverity)
- § 6.10 Core Constraint Components (2)
- § 6.12 Summary of SHACL Syntax Rules (2) (3)

Permalink

**Referenced in:**

- § 2.6 Introducing some SHACL Terminology (2)
- § 3.1.1 Constraints, Parameters and Constraint Components (2) (3) (4)
- § 3.1.2 Focus Nodes
- § 3.1.4 Declaring the Severity of a Shape or Constraint (2)
- § 3.1.5 Declaring Messages for a Shape or Constraint
- § 3.1.7 Conditional Shapes (sh:condition) (2)
- § 6.7 Validation (2) (3)
- § 6.9.2.8 Severity (sh:resultSeverity)
- § 6.10.8.2 sh:property
- § 6.11.5 sh:codeType
- § 6.12 Summary of SHACL Syntax Rules

Permalink

**Referenced in:**

- § 6.7 Validation

Permalink

**Referenced in:**

- § 6. Validation and Graphs
- § 6.7 Validation (2)
- § 6.9.4 Value Nodes
- § 6.10 Core Constraint Components
- § 6.14 Summary of SHACL Core Validators

Permalink

**Referenced in:**

- § 1.2 Document Conventions
- § 2.6 Introducing some SHACL Terminology (2) (3)
- § 3.1 Shapes (2)
- § 3.1.2 Focus Nodes
- § 3.1.3 Targets
- § 3.1.6 Deactivating Shapes and Constraints (2)
- § 3.1.7 Conditional Shapes (sh:condition) (2) (3) (4)
- § 3.2 Node Shapes
- § 3.3 Property Shapes
- § 6.7 Validation (2) (3) (4) (5) (6)
- § 6.8 Conformance Checking (2) (3)
- § 6.9.1.9 Node Assignment Count (sh:nodeAssignmentCount)
- § 6.9.1.10 Assignment (sh:assignment)
- § 6.9.2.1 Focus node (sh:focusNode) (2)
- § 6.9.3 Validation Details (sh:ShapeAssignment)
- § 6.9.3.1 Incomplete Data (2) (3) (4)
- § 6.9.4.1 Value Nodes of Node Shapes
- § 6.9.4.2 Value Nodes of Property Shapes (2) (3)
- § 6.10.2 Cardinality Constraint Components
- § 6.10.6.1 sh:equals (2)
- § 6.10.6.2 sh:disjoint (2)
- § 6.10.6.3 sh:subsetOf (2)
- § 6.10.6.4 sh:lessThan (2)
- § 6.10.6.5 sh:lessThanOrEquals (2)
- § 6.10.8.2 sh:property (2) (3)
- § 6.10.8.5 sh:reifierShape, sh:reificationRequired (2)
- § 6.10.9.5 sh:uniqueValuesFor
- § 6.14 Summary of SHACL Core Validators (2) (3) (4) (5) (6) (7) (8) (9) (10)

Permalink

**Referenced in:**

- § 3.1.2 Focus Nodes
- § 3.1.3 Targets

Permalink

**Referenced in:**

- § 2.6 Introducing some SHACL Terminology
- § 3.1.3 Targets
- § 3.1.3.1 Node targets (sh:targetNode)
- § 3.1.3.2 Class-based Targets (sh:targetClass)
- § 3.1.3.3 Implicit Class Targets and sh:ShapeClass (2)
- § 3.1.3.4 Subjects-of targets (sh:targetSubjectsOf)
- § 3.1.3.5 Objects-of targets (sh:targetObjectsOf)
- § 3.1.3.6 Where Targets (sh:targetWhere)
- § 3.1.3.7 Explicit shape targets (sh:shape)
- § 3.1.7 Conditional Shapes (sh:condition) (2)
- § 6.7 Validation
- § 6.10.9.5 sh:uniqueValuesFor (2) (3) (4)
- § 6.14 Summary of SHACL Core Validators

Permalink

**Referenced in:**

- § 3.1.3 Targets
- § 6.9.3.1 Incomplete Data (2)

Permalink

**Referenced in:**

- Not referenced in this document.

Permalink

**Referenced in:**

- Not referenced in this document.

Permalink

**Referenced in:**

- Not referenced in this document.

Permalink

**Referenced in:**

- Not referenced in this document.

Permalink

**Referenced in:**

- § 3.1.3.6 Where Targets (sh:targetWhere)

Permalink

**Referenced in:**

- Not referenced in this document.

Permalink

**Referenced in:**

- § 3.1.4 Declaring the Severity of a Shape or Constraint

Permalink

**Referenced in:**

- § 3.1.7 Conditional Shapes (sh:condition)
- § 6.7 Validation

Permalink

**Referenced in:**

- Not referenced in this document.

Permalink

**Referenced in:**

- § 3.1.7 Conditional Shapes (sh:condition) (2) (3)
- § 6.8 Conformance Checking

Permalink

**Referenced in:**

- § 6.7 Validation

Permalink

**Referenced in:**

- § 2.6 Introducing some SHACL Terminology (2)
- § 3.1 Shapes
- § 3.1.7 Conditional Shapes (sh:condition)
- § 3.2 Node Shapes
- § 3.3 Property Shapes
- § 6.9.4.1 Value Nodes of Node Shapes
- § 6.10 Core Constraint Components (2)
- § 6.10.2.1 sh:minCount
- § 6.10.2.2 sh:maxCount
- § 6.10.4.6 sh:uniqueLang
- § 6.10.5.1 sh:memberShape (2)
- § 6.10.6.4 sh:lessThan
- § 6.10.6.5 sh:lessThanOrEquals
- § 6.10.8.1 sh:node (2) (3)
- § 6.10.8.3 sh:someValue
- § 6.10.8.4 sh:qualifiedValueShape, sh:qualifiedMinCount, sh:qualifiedMaxCount
- § 6.10.8.5 sh:reifierShape, sh:reificationRequired (2) (3) (4)
- § 6.11.6 sh:unit
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4) (5) (6) (7) (8) (9)
- § 6.14 Summary of SHACL Core Validators

Permalink

**Referenced in:**

- § 2.6 Introducing some SHACL Terminology (2) (3) (4)
- § 3.1 Shapes
- § 3.1.6 Deactivating Shapes and Constraints
- § 3.1.7 Conditional Shapes (sh:condition) (2) (3)
- § 3.2 Node Shapes
- § 3.3 Property Shapes (2) (3) (4) (5)
- § 6.9.2.2 Path (sh:resultPath)
- § 6.9.3.1 Incomplete Data (2)
- § 6.9.4.2 Value Nodes of Property Shapes (2) (3)
- § 6.10 Core Constraint Components (2)
- § 6.10.2.1 sh:minCount
- § 6.10.2.2 sh:maxCount
- § 6.10.6 Property Pair Constraint Components
- § 6.10.7.3 sh:or
- § 6.10.8.2 sh:property (2) (3) (4) (5) (6)
- § 6.10.8.3 sh:someValue
- § 6.10.8.5 sh:reifierShape, sh:reificationRequired (2)
- § 6.10.9.1 sh:closed, sh:ignoredProperties
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4) (5) (6) (7)
- § 6.14 Summary of SHACL Core Validators

Permalink

**Referenced in:**

- § 4.2 Sequence Paths
- § 6.9.4.2 Value Nodes of Property Shapes

Permalink

**Referenced in:**

- Not referenced in this document.

Permalink

**Referenced in:**

- § 6.11.4 sh:codeIdentifier

Permalink

**Referenced in:**

- § 3.3 Property Shapes (2)
- § 4. SHACL Property Paths
- § 6.9.2.2 Path (sh:resultPath) (2)
- § 6.10.6.1 sh:equals (2) (3) (4)
- § 6.10.6.2 sh:disjoint (2) (3)
- § 6.10.6.3 sh:subsetOf (2) (3)
- § 6.10.6.4 sh:lessThan (2) (3)
- § 6.10.6.5 sh:lessThanOrEquals (2) (3)
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4) (5) (6) (7)
- § 6.14 Summary of SHACL Core Validators (2) (3) (4) (5)

Permalink

**Referenced in:**

- § 4. SHACL Property Paths
- § 4.1 Predicate Paths
- § 6.12 Summary of SHACL Syntax Rules

Permalink

**Referenced in:**

- § 4.2 Sequence Paths
- § 6.12 Summary of SHACL Syntax Rules

Permalink

**Referenced in:**

- § 4.3 Alternative Paths
- § 6.12 Summary of SHACL Syntax Rules

Permalink

**Referenced in:**

- § 4.4 Inverse Paths
- § 6.12 Summary of SHACL Syntax Rules

Permalink

**Referenced in:**

- § 4.5 Zero-Or-More Paths
- § 6.12 Summary of SHACL Syntax Rules

Permalink

**Referenced in:**

- § 4.6 One-Or-More Paths
- § 6.12 Summary of SHACL Syntax Rules

Permalink

**Referenced in:**

- § 4.7 Zero-Or-One Paths
- § 6.12 Summary of SHACL Syntax Rules

Permalink

**Referenced in:**

- § 3.1.3.1 Node targets (sh:targetNode)
- § 3.1.6 Deactivating Shapes and Constraints
- § 3.3 Property Shapes (2) (3)
- § 5. Node Expressions (2) (3)
- § 5.1 IRI Expressions (2)
- § 5.2 Literal Expressions (2)
- § 6.10 Core Constraint Components (2)
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4)
- § 6.18 Changes between the original SHACL Core and SHACL 1.2 Core

Permalink

**Referenced in:**

- § 5. Node Expressions (2)

Permalink

**Referenced in:**

- § 5.1 IRI Expressions
- § 5.2 Literal Expressions

Permalink

**Referenced in:**

- Not referenced in this document.

Permalink

**Referenced in:**

- § 3.1.3.1 Node targets (sh:targetNode)

Permalink

**Referenced in:**

- Not referenced in this document.

Permalink

**Referenced in:**

- § 3.1.3.1 Node targets (sh:targetNode)
- § 3.1.6 Deactivating Shapes and Constraints (2) (3)
- § 5.1 IRI Expressions
- § 5.2 Literal Expressions
- § 6.9.4.2 Value Nodes of Property Shapes (2)
- § 6.12 Summary of SHACL Syntax Rules

Permalink

**Referenced in:**

- Not referenced in this document.

Permalink

**Referenced in:**

- § 5.1 IRI Expressions (2)
- § 6.12 Summary of SHACL Syntax Rules

Permalink

**Referenced in:**

- § 5.2 Literal Expressions (2)
- § 6.12 Summary of SHACL Syntax Rules

Permalink

**Referenced in:**

- § 6.9.1.4 Syntax Checking of Shapes Graph (sh:shapesGraphWellFormed)
- § 6.9.1.5 Used Data Graph (sh:usedDataGraph)
- § 6.9.1.6 Used Shapes Graph (sh:usedShapesGraph)
- § 6.9.1.7 Used Configuration (sh:usedConfiguration)
- § 6.9.1.8 Processor Configuration (sh:ProcessorConfiguration)

Permalink

**Referenced in:**

- Not referenced in this document.

Permalink

**Referenced in:**

- § 1.1 Terminology
- § 1.2 Document Conventions
- § 1.3 Conformance (2) (3)
- § 1.4 Relationship between SHACL and RDFS inferencing (2) (3) (4)
- § 2.3 Writing the Shapes and Classes (Shapes Graph)
- § 2.4 Running the Validation (Validation Report)
- § 3.1 Shapes
- § 3.1.1 Constraints, Parameters and Constraint Components
- § 3.1.3 Targets
- § 3.1.3.1 Node targets (sh:targetNode)
- § 3.1.3.2 Class-based Targets (sh:targetClass)
- § 3.1.3.3 Implicit Class Targets and sh:ShapeClass (2) (3) (4)
- § 3.1.3.7 Explicit shape targets (sh:shape) (2)
- § 3.1.4 Declaring the Severity of a Shape or Constraint (2)
- § 3.1.6 Deactivating Shapes and Constraints
- § 3.2 Node Shapes
- § 3.3 Property Shapes
- § 5. Node Expressions (2)
- § 6. Validation and Graphs
- § 6.1 Shapes Graph (2) (3) (4) (5) (6)
- § 6.2 Data Graph
- § 6.4 Graph for rdfs:subClassOf Triples
- § 6.5 Linking data graphs to shapes graphs (sh:shapesGraph) (2)
- § 6.6 Linking shapes graphs to data graphs (sh:dataGraph) (2)
- § 6.7 Validation (2) (3) (4) (5) (6) (7)
- § 6.7.2 Handling of Ill-formed Shapes Graphs
- § 6.8.1 Conforms To Shapes Graph (sh:conformsToShapesGraph) (2)
- § 6.9.1.4 Syntax Checking of Shapes Graph (sh:shapesGraphWellFormed) (2)
- § 6.9.1.6 Used Shapes Graph (sh:usedShapesGraph)
- § 6.9.2.8 Severity (sh:resultSeverity)
- § 6.9.3.1 Incomplete Data (2) (3) (4)
- § 6.10 Core Constraint Components
- § 6.10.6.1 sh:equals
- § 6.10.6.2 sh:disjoint
- § 6.10.6.3 sh:subsetOf
- § 6.10.6.4 sh:lessThan
- § 6.10.6.5 sh:lessThanOrEquals
- § 6.10.8.2 sh:property
- § 6.10.8.4 sh:qualifiedValueShape, sh:qualifiedMinCount, sh:qualifiedMaxCount
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4) (5)
- § 6.14 Summary of SHACL Core Validators (2) (3) (4) (5)

Permalink

**Referenced in:**

- § 1.1 Terminology
- § 1.3 Conformance
- § 1.4 Relationship between SHACL and RDFS inferencing (2) (3)
- § 2.4 Running the Validation (Validation Report)
- § 3.1.2 Focus Nodes
- § 3.1.3 Targets (2) (3)
- § 3.1.3.1 Node targets (sh:targetNode)
- § 3.1.3.2 Class-based Targets (sh:targetClass) (2)
- § 3.1.3.7 Explicit shape targets (sh:shape) (2) (3)
- § 3.1.6 Deactivating Shapes and Constraints (2)
- § 6. Validation and Graphs
- § 6.1 Shapes Graph
- § 6.2 Data Graph (2)
- § 6.4 Graph for rdfs:subClassOf Triples (2) (3)
- § 6.5 Linking data graphs to shapes graphs (sh:shapesGraph) (2)
- § 6.6 Linking shapes graphs to data graphs (sh:dataGraph) (2)
- § 6.7 Validation (2) (3) (4) (5) (6) (7)
- § 6.8.1 Conforms To Shapes Graph (sh:conformsToShapesGraph)
- § 6.9.1.5 Used Data Graph (sh:usedDataGraph)
- § 6.9.3.1 Incomplete Data (2) (3) (4) (5) (6) (7)
- § 6.9.4.2 Value Nodes of Property Shapes (2) (3)
- § 6.10.1.1 sh:class
- § 6.10.8.5 sh:reifierShape, sh:reificationRequired (2)
- § 6.10.9.4 sh:rootClass
- § 6.11.5 sh:codeType
- § 6.12 Summary of SHACL Syntax Rules (2)
- § 6.14 Summary of SHACL Core Validators (2) (3)

Permalink

**Referenced in:**

- § 6. Validation and Graphs
- § 6.3 Results Graph
- § 6.9 Validation Report (2)
- § 6.10 Core Constraint Components

Permalink

**Referenced in:**

- § 1.4 Relationship between SHACL and RDFS inferencing
- § 3.1.2 Focus Nodes
- § 3.1.7 Conditional Shapes (sh:condition) (2)
- § 6. Validation and Graphs
- § 6.1 Shapes Graph (2) (3)
- § 6.2 Data Graph
- § 6.3 Results Graph
- § 6.7 Validation (2) (3)
- § 6.7.1 Failures
- § 6.7.3 Handling of Recursive Shapes
- § 6.8 Conformance Checking (2)
- § 6.9 Validation Report
- § 6.9.1 Validation Report (sh:ValidationReport)
- § 6.9.1.2 Conformance-Disallow Set (sh:conformanceDisallows)
- § 6.9.1.3 Result (sh:result)
- § 6.9.1.4 Syntax Checking of Shapes Graph (sh:shapesGraphWellFormed)
- § 6.9.1.6 Used Shapes Graph (sh:usedShapesGraph)
- § 6.10.8.2 sh:property
- § 6.14 Summary of SHACL Core Validators

Permalink

**Referenced in:**

- Not referenced in this document.

Permalink

**Referenced in:**

- Not referenced in this document.

Permalink

**Referenced in:**

- Not referenced in this document.

Permalink

**Referenced in:**

- Not referenced in this document.

Permalink

**Referenced in:**

- § 1.4 Relationship between SHACL and RDFS inferencing
- § 3.1.7 Conditional Shapes (sh:condition) (2)
- § 6.7.2 Handling of Ill-formed Shapes Graphs
- § 6.8 Conformance Checking
- § 6.10.7.1 sh:not (2)
- § 6.10.7.2 sh:and (2)
- § 6.10.7.3 sh:or (2)
- § 6.10.7.4 sh:xone (2)
- § 6.10.8.1 sh:node (2)
- § 6.10.8.2 sh:property (2)
- § 6.10.8.3 sh:someValue (2)
- § 6.10.8.4 sh:qualifiedValueShape, sh:qualifiedMinCount, sh:qualifiedMaxCount (2) (3) (4)
- § 6.10.8.5 sh:reifierShape, sh:reificationRequired (2)
- § 6.14 Summary of SHACL Core Validators (2) (3) (4) (5) (6) (7) (8) (9) (10) (11) (12) (13) (14) (15) (16) (17) (18) (19) (20)

Permalink

**Referenced in:**

- § 3.1 Shapes (2)
- § 3.1.2 Focus Nodes
- § 3.1.3 Targets
- § 3.1.7 Conditional Shapes (sh:condition)
- § 6.12 Summary of SHACL Syntax Rules (2)

Permalink

**Referenced in:**

- § 3.1 Shapes (2)
- § 6.12 Summary of SHACL Syntax Rules (2)

Permalink

**Referenced in:**

- § 6.7.3 Handling of Recursive Shapes

Permalink

**Referenced in:**

- § 6.7.3 Handling of Recursive Shapes

Permalink

**Referenced in:**

- § 3.1.3.6 Where Targets (sh:targetWhere)
- § 3.1.7 Conditional Shapes (sh:condition) (2)
- § 6.8 Conformance Checking
- § 6.8.1 Conforms To Shapes Graph (sh:conformsToShapesGraph)
- § 6.9 Validation Report
- § 6.10.5.1 sh:memberShape
- § 6.10.7.1 sh:not (2)
- § 6.10.7.2 sh:and
- § 6.10.7.3 sh:or
- § 6.10.7.4 sh:xone
- § 6.10.8.1 sh:node
- § 6.10.8.3 sh:someValue
- § 6.10.8.4 sh:qualifiedValueShape, sh:qualifiedMinCount, sh:qualifiedMaxCount (2)
- § 6.10.8.5 sh:reifierShape, sh:reificationRequired
- § 6.14 Summary of SHACL Core Validators (2) (3) (4) (5) (6) (7) (8) (9) (10)

Permalink

**Referenced in:**

- § 3.1.4 Declaring the Severity of a Shape or Constraint
- § 3.1.7 Conditional Shapes (sh:condition) (2) (3)
- § 6. Validation and Graphs
- § 6.7.1 Failures
- § 6.9.1.1 Conforms (sh:conforms)
- § 6.10.7.1 sh:not
- § 6.10.7.2 sh:and
- § 6.10.7.3 sh:or
- § 6.10.7.4 sh:xone
- § 6.10.8.1 sh:node
- § 6.10.8.3 sh:someValue
- § 6.14 Summary of SHACL Core Validators (2) (3) (4) (5) (6)

Permalink

**Referenced in:**

- § 6. Validation and Graphs
- § 6.3 Results Graph
- § 6.9 Validation Report
- § 6.9.3.1 Incomplete Data

Permalink

**Referenced in:**

- § 3.1.5 Declaring Messages for a Shape or Constraint
- § 3.1.7 Conditional Shapes (sh:condition) (2) (3)
- § 6.7 Validation (2) (3) (4) (5) (6)
- § 6.8 Conformance Checking (2)
- § 6.9 Validation Report
- § 6.9.2 Validation Result (sh:ValidationResult)
- § 6.10.1.1 sh:class
- § 6.10.1.2 sh:datatype
- § 6.10.1.3 sh:nodeKind
- § 6.10.2.1 sh:minCount
- § 6.10.2.2 sh:maxCount
- § 6.10.3.1 sh:minExclusive
- § 6.10.3.2 sh:minInclusive
- § 6.10.3.3 sh:maxExclusive
- § 6.10.3.4 sh:maxInclusive
- § 6.10.4.1 sh:minLength
- § 6.10.4.2 sh:maxLength
- § 6.10.4.3 sh:pattern
- § 6.10.4.5 sh:languageIn
- § 6.10.4.6 sh:uniqueLang
- § 6.10.5.1 sh:memberShape (2) (3) (4)
- § 6.10.5.2 sh:minListLength (2)
- § 6.10.5.3 sh:maxListLength (2)
- § 6.10.5.4 sh:uniqueMembers (2) (3) (4)
- § 6.10.6.1 sh:equals (2)
- § 6.10.6.2 sh:disjoint
- § 6.10.6.3 sh:subsetOf
- § 6.10.6.4 sh:lessThan
- § 6.10.6.5 sh:lessThanOrEquals
- § 6.10.7.1 sh:not
- § 6.10.7.2 sh:and
- § 6.10.7.3 sh:or
- § 6.10.7.4 sh:xone
- § 6.10.8.1 sh:node
- § 6.10.8.3 sh:someValue
- § 6.10.8.4 sh:qualifiedValueShape, sh:qualifiedMinCount, sh:qualifiedMaxCount (2)
- § 6.10.8.5 sh:reifierShape, sh:reificationRequired (2)
- § 6.10.9.1 sh:closed, sh:ignoredProperties (2)
- § 6.10.9.2 sh:hasValue
- § 6.10.9.3 sh:in
- § 6.10.9.4 sh:rootClass
- § 6.10.9.5 sh:uniqueValuesFor
- § 6.14 Summary of SHACL Core Validators (2) (3) (4) (5) (6) (7) (8) (9) (10) (11) (12) (13) (14) (15) (16) (17) (18) (19) (20) (21) (22) (23) (24) (25) (26) (27) (28) (29) (30) (31) (32) (33) (34) (35) (36) (37) (38) (39) (40) (41) (42) (43) (44)

Permalink

**Referenced in:**

- § 6. Validation and Graphs (2)

Permalink

**Referenced in:**

- § 6.9.3.1 Incomplete Data (2) (3) (4) (5)

Permalink

**Referenced in:**

- § 6.9.3.1 Incomplete Data (2) (3) (4) (5) (6) (7) (8)

Permalink

**Referenced in:**

- § 3.1.7 Conditional Shapes (sh:condition)
- § 4. SHACL Property Paths
- § 6.7 Validation
- § 6.8 Conformance Checking
- § 6.9.2.3 Value (sh:value)
- § 6.9.3.1 Incomplete Data (2) (3)
- § 6.9.4.1 Value Nodes of Node Shapes
- § 6.9.4.2 Value Nodes of Property Shapes
- § 6.10.1.1 sh:class (2) (3)
- § 6.10.1.2 sh:datatype (2) (3)
- § 6.10.1.3 sh:nodeKind (2) (3)
- § 6.10.2 Cardinality Constraint Components
- § 6.10.2.1 sh:minCount (2)
- § 6.10.2.2 sh:maxCount (2)
- § 6.10.3.1 sh:minExclusive (2)
- § 6.10.3.2 sh:minInclusive (2)
- § 6.10.3.3 sh:maxExclusive (2)
- § 6.10.3.4 sh:maxInclusive (2)
- § 6.10.4 String-based Constraint Components
- § 6.10.4.1 sh:minLength (2)
- § 6.10.4.2 sh:maxLength (2)
- § 6.10.4.3 sh:pattern (2) (3)
- § 6.10.4.4 sh:singleLine (2)
- § 6.10.4.5 sh:languageIn (2) (3)
- § 6.10.4.6 sh:uniqueLang (2) (3)
- § 6.10.5 List Constraint Components
- § 6.10.5.1 sh:memberShape (2)
- § 6.10.5.2 sh:minListLength (2)
- § 6.10.5.3 sh:maxListLength (2)
- § 6.10.5.4 sh:uniqueMembers (2)
- § 6.10.6 Property Pair Constraint Components
- § 6.10.6.1 sh:equals (2) (3) (4)
- § 6.10.6.2 sh:disjoint (2) (3)
- § 6.10.6.3 sh:subsetOf (2) (3)
- § 6.10.6.4 sh:lessThan (2) (3)
- § 6.10.6.5 sh:lessThanOrEquals (2) (3)
- § 6.10.7.1 sh:not (2)
- § 6.10.7.2 sh:and (2)
- § 6.10.7.3 sh:or (2)
- § 6.10.7.4 sh:xone (2)
- § 6.10.8.1 sh:node (2)
- § 6.10.8.2 sh:property (2)
- § 6.10.8.3 sh:someValue (2) (3) (4) (5)
- § 6.10.8.4 sh:qualifiedValueShape, sh:qualifiedMinCount, sh:qualifiedMaxCount (2)
- § 6.10.8.5 sh:reifierShape, sh:reificationRequired
- § 6.10.9.1 sh:closed, sh:ignoredProperties (2)
- § 6.10.9.2 sh:hasValue (2)
- § 6.10.9.3 sh:in (2) (3)
- § 6.10.9.4 sh:rootClass (2) (3)
- § 6.10.9.5 sh:uniqueValuesFor (2)
- § 6.11.5 sh:codeType
- § 6.11.6 sh:unit
- § 6.14 Summary of SHACL Core Validators (2) (3) (4) (5) (6) (7) (8) (9) (10) (11) (12) (13) (14) (15) (16) (17) (18) (19) (20) (21) (22) (23) (24) (25) (26) (27) (28) (29) (30) (31) (32) (33) (34) (35) (36) (37) (38) (39) (40) (41) (42) (43) (44) (45) (46) (47) (48) (49) (50) (51) (52) (53) (54) (55)

Permalink

**Referenced in:**

- § 6.10 Core Constraint Components (2)
- § 6.10.1.1 sh:class
- § 6.10.1.2 sh:datatype
- § 6.10.1.3 sh:nodeKind
- § 6.10.2.1 sh:minCount
- § 6.10.2.2 sh:maxCount
- § 6.10.3.1 sh:minExclusive
- § 6.10.3.2 sh:minInclusive
- § 6.10.3.3 sh:maxExclusive
- § 6.10.3.4 sh:maxInclusive
- § 6.10.4.1 sh:minLength
- § 6.10.4.2 sh:maxLength
- § 6.10.4.3 sh:pattern (2)
- § 6.10.4.4 sh:singleLine
- § 6.10.4.6 sh:uniqueLang
- § 6.10.5.1 sh:memberShape
- § 6.10.5.2 sh:minListLength
- § 6.10.5.3 sh:maxListLength
- § 6.10.5.4 sh:uniqueMembers
- § 6.10.6.2 sh:disjoint
- § 6.10.8.4 sh:qualifiedValueShape, sh:qualifiedMinCount, sh:qualifiedMaxCount (2)
- § 6.10.9.1 sh:closed, sh:ignoredProperties
- § 6.10.9.2 sh:hasValue
- § 6.10.9.4 sh:rootClass
- § 6.14 Summary of SHACL Core Validators (2) (3) (4) (5) (6) (7) (8) (9) (10) (11) (12) (13) (14) (15) (16) (17) (18) (19) (20) (21) (22) (23) (24) (25)

Permalink

**Referenced in:**

- § 6.10.8.4 sh:qualifiedValueShape, sh:qualifiedMinCount, sh:qualifiedMaxCount (2)
- § 6.14 Summary of SHACL Core Validators

Permalink

**Referenced in:**

- § 6.11.2 sh:intent

Permalink

**Referenced in:**

- § 6.2 Data Graph

Permalink

**Referenced in:**

- § 1.3 Conformance (2)
- § 6.1 Shapes Graph (2)

Permalink

**Referenced in:**

- § 1.3 Conformance
- § 6.1 Shapes Graph
- § 6.5 Linking data graphs to shapes graphs (sh:shapesGraph)
- § 6.18 Changes between the original SHACL Core and SHACL 1.2 Core

Permalink

**Referenced in:**

- § 1.1 Terminology
- § 6.10.4.6 sh:uniqueLang
- § 6.14 Summary of SHACL Core Validators

Permalink

**Referenced in:**

- § 1.1 Terminology (2) (3) (4)
- § 2.5 Syntactic Variations of Shapes and Classes
- § 3.1 Shapes
- § 3.1.6 Deactivating Shapes and Constraints
- § 4.2 Sequence Paths
- § 4.3 Alternative Paths
- § 4.4 Inverse Paths
- § 4.5 Zero-Or-More Paths
- § 4.6 One-Or-More Paths
- § 4.7 Zero-Or-One Paths
- § 5. Node Expressions
- § 6.9.2.2 Path (sh:resultPath)
- § 6.10.1.1 sh:class (2)
- § 6.10.1.2 sh:datatype (2)
- § 6.10.1.3 sh:nodeKind (2) (3)
- § 6.10.4.1 sh:minLength (2)
- § 6.10.4.2 sh:maxLength (2)
- § 6.10.9.4 sh:rootClass (2)
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4) (5) (6) (7) (8) (9) (10) (11) (12)
- § 6.14 Summary of SHACL Core Validators (2) (3) (4) (5) (6) (7)

Permalink

**Referenced in:**

- § 1.1 Terminology
- § 3.1.5 Declaring Messages for a Shape or Constraint
- § 6.10.1.2 sh:datatype
- § 6.10.4.6 sh:uniqueLang
- § 6.11.1 sh:name and sh:description (2)
- § 6.11.2 sh:intent
- § 6.11.3 sh:agentInstruction
- § 6.11.4 sh:codeIdentifier
- § 6.11.5 sh:codeType
- § 6.11.6 sh:unit
- § 6.11.7 sh:order
- § 6.12 Summary of SHACL Syntax Rules
- § 6.14 Summary of SHACL Core Validators

Permalink

**Referenced in:**

- § 6.10.1.2 sh:datatype
- § 6.14 Summary of SHACL Core Validators

Permalink

**Referenced in:**

- § 1.1 Terminology (2) (3)
- § 2.5 Syntactic Variations of Shapes and Classes
- § 3.1 Shapes
- § 3.1.1 Constraints, Parameters and Constraint Components
- § 3.1.3.2 Class-based Targets (sh:targetClass)
- § 3.1.3.3 Implicit Class Targets and sh:ShapeClass
- § 3.1.3.4 Subjects-of targets (sh:targetSubjectsOf)
- § 3.1.3.5 Objects-of targets (sh:targetObjectsOf)
- § 3.1.3.7 Explicit shape targets (sh:shape)
- § 3.1.4 Declaring the Severity of a Shape or Constraint
- § 3.1.6 Deactivating Shapes and Constraints
- § 3.3 Property Shapes
- § 4. SHACL Property Paths
- § 4.1 Predicate Paths
- § 5. Node Expressions
- § 5.1 IRI Expressions (2)
- § 6.1 Shapes Graph
- § 6.2 Data Graph
- § 6.5 Linking data graphs to shapes graphs (sh:shapesGraph)
- § 6.6 Linking shapes graphs to data graphs (sh:dataGraph)
- § 6.8.1 Conforms To Shapes Graph (sh:conformsToShapesGraph)
- § 6.9.1.5 Used Data Graph (sh:usedDataGraph)
- § 6.9.1.6 Used Shapes Graph (sh:usedShapesGraph)
- § 6.9.2.5 Constraint Component (sh:sourceConstraintComponent)
- § 6.9.2.8 Severity (sh:resultSeverity)
- § 6.9.3.1 Incomplete Data (2) (3) (4) (5)
- § 6.10 Core Constraint Components
- § 6.10.1.1 sh:class (2) (3) (4)
- § 6.10.1.2 sh:datatype (2) (3) (4) (5)
- § 6.10.1.3 sh:nodeKind (2) (3) (4) (5)
- § 6.10.4.1 sh:minLength
- § 6.10.4.2 sh:maxLength
- § 6.10.9.1 sh:closed, sh:ignoredProperties (2) (3) (4)
- § 6.10.9.4 sh:rootClass (2) (3) (4) (5) (6)
- § 6.10.9.5 sh:uniqueValuesFor (2)
- § 6.11.5 sh:codeType (2)
- § 6.11.6 sh:unit (2)
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4) (5) (6) (7) (8) (9) (10) (11) (12) (13) (14) (15) (16) (17) (18) (19) (20) (21) (22) (23) (24) (25)
- § 6.14 Summary of SHACL Core Validators (2) (3) (4) (5) (6) (7) (8) (9) (10) (11) (12) (13) (14)

Permalink

**Referenced in:**

- § 1.1 Terminology
- § 3.1 Shapes
- § 3.1.5 Declaring Messages for a Shape or Constraint
- § 3.3 Property Shapes
- § 5.2 Literal Expressions (2)
- § 6.9.3.1 Incomplete Data (2) (3)
- § 6.10.1.1 sh:class
- § 6.10.1.2 sh:datatype (2) (3) (4)
- § 6.10.1.3 sh:nodeKind
- § 6.10.3.1 sh:minExclusive
- § 6.10.3.2 sh:minInclusive
- § 6.10.3.3 sh:maxExclusive
- § 6.10.3.4 sh:maxInclusive
- § 6.10.4.1 sh:minLength
- § 6.10.4.2 sh:maxLength
- § 6.10.4.5 sh:languageIn
- § 6.11.1 sh:name and sh:description (2)
- § 6.11.2 sh:intent
- § 6.11.3 sh:agentInstruction
- § 6.11.4 sh:codeIdentifier
- § 6.11.5 sh:codeType
- § 6.11.6 sh:unit (2) (3)
- § 6.11.7 sh:order
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4) (5) (6) (7) (8)
- § 6.14 Summary of SHACL Core Validators (2) (3) (4) (5) (6) (7)

Permalink

**Referenced in:**

- § 1.1 Terminology (2) (3) (4) (5) (6) (7)
- § 3.1.1 Constraints, Parameters and Constraint Components
- § 3.1.3.6 Where Targets (sh:targetWhere)
- § 3.1.3.7 Explicit shape targets (sh:shape)
- § 3.3 Property Shapes
- § 4.2 Sequence Paths
- § 5. Node Expressions (2) (3)
- § 6.4 Graph for rdfs:subClassOf Triples
- § 6.9.3.1 Incomplete Data (2) (3) (4) (5)
- § 6.9.4.2 Value Nodes of Property Shapes
- § 6.10.6.1 sh:equals (2) (3) (4)
- § 6.10.6.2 sh:disjoint (2)
- § 6.10.6.3 sh:subsetOf
- § 6.10.6.4 sh:lessThan (2)
- § 6.10.6.5 sh:lessThanOrEquals (2)
- § 6.10.8.5 sh:reifierShape, sh:reificationRequired
- § 6.10.9.5 sh:uniqueValuesFor
- § 6.14 Summary of SHACL Core Validators (2) (3) (4) (5) (6) (7) (8) (9)

Permalink

**Referenced in:**

- § 1.1 Terminology (2) (3) (4) (5)
- § 1.4 Relationship between SHACL and RDFS inferencing
- § 3.1.3.5 Objects-of targets (sh:targetObjectsOf) (2)
- § 3.1.3.7 Explicit shape targets (sh:shape)
- § 4.4 Inverse Paths
- § 4.5 Zero-Or-More Paths
- § 4.6 One-Or-More Paths
- § 4.7 Zero-Or-One Paths
- § 6.10 Core Constraint Components
- § 6.10.9.1 sh:closed, sh:ignoredProperties
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4)
- § 6.14 Summary of SHACL Core Validators

Permalink

**Referenced in:**

- § 1.1 Terminology (2)
- § 1.4 Relationship between SHACL and RDFS inferencing
- § 3.1 Shapes (2)
- § 3.1.3 Targets
- § 3.1.3.4 Subjects-of targets (sh:targetSubjectsOf) (2)
- § 3.1.3.5 Objects-of targets (sh:targetObjectsOf) (2)
- § 3.1.4 Declaring the Severity of a Shape or Constraint
- § 3.1.5 Declaring Messages for a Shape or Constraint
- § 3.1.6 Deactivating Shapes and Constraints (2)
- § 3.2 Node Shapes
- § 3.3 Property Shapes
- § 4.5 Zero-Or-More Paths
- § 4.6 One-Or-More Paths
- § 4.7 Zero-Or-One Paths
- § 6.10 Core Constraint Components
- § 6.10.9.1 sh:closed, sh:ignoredProperties (2)
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4) (5) (6) (7)
- § 6.14 Summary of SHACL Core Validators (2)

Permalink

**Referenced in:**

- § 6.2 Data Graph

Permalink

**Referenced in:**

- § 1.1 Terminology (2) (3) (4) (5) (6) (7) (8) (9) (10) (11) (12) (13) (14) (15)
- § 5. Node Expressions
- § 6.1 Shapes Graph

Permalink

**Referenced in:**

- § 1.1 Terminology (2) (3)
- § 3.1.1 Constraints, Parameters and Constraint Components
- § 3.1.2 Focus Nodes
- § 5. Node Expressions (2)
- § 6.11.5 sh:codeType

Permalink

**Referenced in:**

- § 1.1 Terminology (2) (3) (4) (5) (6)
- § 1.4 Relationship between SHACL and RDFS inferencing
- § 3.1.3 Targets (2)
- § 3.1.3.4 Subjects-of targets (sh:targetSubjectsOf)
- § 3.1.3.5 Objects-of targets (sh:targetObjectsOf)
- § 3.1.4 Declaring the Severity of a Shape or Constraint (2)
- § 3.1.6 Deactivating Shapes and Constraints (2) (3)
- § 3.2 Node Shapes
- § 3.3 Property Shapes
- § 4.4 Inverse Paths
- § 4.5 Zero-Or-More Paths
- § 4.6 One-Or-More Paths
- § 4.7 Zero-Or-One Paths
- § 5. Node Expressions
- § 6.4 Graph for rdfs:subClassOf Triples
- § 6.9.2.8 Severity (sh:resultSeverity)
- § 6.9.3.1 Incomplete Data (2) (3)
- § 6.10 Core Constraint Components
- § 6.10.8.5 sh:reifierShape, sh:reificationRequired
- § 6.10.9.1 sh:closed, sh:ignoredProperties
- § 6.11.2 sh:intent
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4) (5) (6) (7) (8) (9)
- § 6.14 Summary of SHACL Core Validators (2)

Permalink

**Referenced in:**

- § 1.1 Terminology
- § 3.1.4 Declaring the Severity of a Shape or Constraint (2)
- § 3.1.5 Declaring Messages for a Shape or Constraint
- § 3.1.6 Deactivating Shapes and Constraints (2)
- § 6.9.2.8 Severity (sh:resultSeverity)
- § 6.10.8.5 sh:reifierShape, sh:reificationRequired
- § 6.12 Summary of SHACL Syntax Rules (2)

Permalink

**Referenced in:**

- § 1.1 Terminology (2) (3) (4) (5)
- § 3.1 Shapes (2)
- § 3.1.3 Targets
- § 3.1.3.4 Subjects-of targets (sh:targetSubjectsOf) (2)
- § 3.1.3.7 Explicit shape targets (sh:shape)
- § 3.1.4 Declaring the Severity of a Shape or Constraint
- § 3.1.5 Declaring Messages for a Shape or Constraint
- § 3.1.6 Deactivating Shapes and Constraints (2)
- § 3.2 Node Shapes
- § 3.3 Property Shapes
- § 4.4 Inverse Paths
- § 4.5 Zero-Or-More Paths
- § 4.6 One-Or-More Paths
- § 4.7 Zero-Or-One Paths
- § 6.9.3.1 Incomplete Data (2) (3)
- § 6.10 Core Constraint Components
- § 6.10.8.4 sh:qualifiedValueShape, sh:qualifiedMinCount, sh:qualifiedMaxCount
- § 6.10.9.1 sh:closed, sh:ignoredProperties
- § 6.12 Summary of SHACL Syntax Rules (2) (3) (4) (5) (6) (7) (8) (9)
- § 6.14 Summary of SHACL Core Validators

Permalink

**Referenced in:**

- § 1.1 Terminology
- § 6.10.1.3 sh:nodeKind
- § 6.10.8.5 sh:reifierShape, sh:reificationRequired
- § 6.14 Summary of SHACL Core Validators (2)

Permalink

**Referenced in:**

- § 6.13 SHACL Shapes to Validate Shapes Graphs

Permalink

**Referenced in:**

- § 6.8.1 Conforms To Shapes Graph (sh:conformsToShapesGraph)

Permalink

**Referenced in:**

- § 6.3 Results Graph
- § 6.9 Validation Report

Permalink

**Referenced in:**

- § 6.9.1 Validation Report (sh:ValidationReport)

Permalink

**Referenced in:**

- § 3.1.1 Constraints, Parameters and Constraint Components

Permalink

**Referenced in:**

- § 6.10.1.2 sh:datatype
- § 6.14 Summary of SHACL Core Validators

Permalink

**Referenced in:**

- § 1.1 Terminology

Permalink

**Referenced in:**

- § 1.1 Terminology
- § 4. SHACL Property Paths

Permalink

**Referenced in:**

- § 6.10.4.5 sh:languageIn
- § 6.14 Summary of SHACL Core Validators

Permalink

**Referenced in:**

- § 6.10.4.3 sh:pattern (2) (3)
- § 6.12 Summary of SHACL Syntax Rules
- § 6.14 Summary of SHACL Core Validators

Permalink

**Referenced in:**

- § 6.10.4.1 sh:minLength
- § 6.10.4.2 sh:maxLength
- § 6.10.4.3 sh:pattern
- § 6.14 Summary of SHACL Core Validators (2) (3)

Permalink

**Referenced in:**

- § 6.10.4.1 sh:minLength
- § 6.10.4.2 sh:maxLength
- § 6.14 Summary of SHACL Core Validators (2)
