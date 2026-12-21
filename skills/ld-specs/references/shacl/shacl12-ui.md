---
title: "SHACL 1.2 User Interfaces"
source: https://w3c.github.io/data-shapes/shacl12-ui/
family: shacl
version: "1.2"
fetched: 2026-12-21
---

# SHACL 1.2 User Interfaces

> Generating user interfaces from shapes.

## Contents

- SHACL Specifications
- Document Outline
- 1 Introduction
  - 1.1 Scope
  - 1.2 Terminology
  - 1.3 Document Conventions
- 2 RDF Abstract Model Compatibility
- 3 Getting Started with SHACL UI
  - 3.1 Data Graph Only
  - 3.2 Adding a Shapes Graph
  - 3.3 Computed Resource Labels
  - 3.4 Nested Resource Forms
  - 3.5 Summary and Next Steps
- 4 Rendering Concepts
  - 4.1 SHACL Renderer
    - 4.1.1 Focus Node and Node Shape Resolution
  - 4.2 Node UI Component
  - 4.3 Property UI Component
  - 4.4 Combining Shapes
  - 4.5 Global Configuration
  - 4.6 Messages
    - 4.6.1 Declaring Alerts
    - 4.6.2 Message Anchoring
    - 4.6.3 Message Severity
- 5 Scoring System
  - 5.1 Introduction
  - 5.2 Score Conventions
  - 5.3 Validation Function
  - 5.4 Matcher Function
  - 5.5 Score Function
    - 5.5.1 Processing
  - 5.6 Accept Function
  - 5.7 Widget Matcher Validation
- 6 Widget Selection
- 7 Widgets
  - 7.1 Editors
  - 7.2 Viewers
- 8 Core Constraints
- 9 Property Paths
  - 9.1 View Mode
    - 9.1.1 Predicate and Inverse Paths
    - 9.1.2 Complex Paths
  - 9.2 Edit Mode
    - 9.2.1 Predicate and Inverse Paths
    - 9.2.2 Alternative Paths
    - 9.2.3 Other Complex Paths
- 10 Label and Language Resolution
  - 10.1 Language Resolution
  - 10.2 Label Resolution
    - 10.2.1 Label Property Resolution
    - 10.2.2 Property Labels
    - 10.2.3 Value Node Labels
    - 10.2.4 Local Name Resolution
- 11 Patterns
  - 11.1 Root Shapes and Entry-Point Forms
  - 11.2 Conditional Shape Selection
  - 11.3 Enumerations, Select Lists, and Autocomplete
    - 11.3.1 Fetching values from named graphs
  - 11.4 Grouping, Ordering, and Layout Hints
  - 11.5 Hiding Shapes and Property Groups
  - 11.6 Read-only Shapes and Property Groups
  - 11.7 Role-Based Shapes
  - 11.8 Default Namespace and Local Name Generation
  - 11.9 Form Messages and Error Handling
- 12 Search Query
  - 12.1 shui:searchQuery
  - 12.2 Validation of Search Query Results
- 13 Suggested Values
  - 13.1 shui:suggestedValues
- 14 Built-in Widgets
  - 14.1 Editors
    - 14.1.1 shui:AutoCompleteEditor
    - 14.1.2 shui:BlankNodeEditor
    - 14.1.3 shui:BooleanEditor
    - 14.1.4 shui:DatePickerEditor
    - 14.1.5 shui:DateTimePickerEditor
    - 14.1.6 shui:DetailsEditor
    - 14.1.7 shui:EnumSelectEditor
    - 14.1.8 shui:InstancesSelectEditor
    - 14.1.9 shui:IRIEditor
    - 14.1.10 shui:NumberFieldEditor
    - 14.1.11 shui:RichTextEditor
    - 14.1.12 shui:SubClassEditor
    - 14.1.13 shui:TextAreaEditor
    - 14.1.14 shui:TextAreaWithLangEditor
    - 14.1.15 shui:TextFieldEditor
    - 14.1.16 shui:TextFieldWithLangEditor
  - 14.2 Viewers
    - 14.2.1 shui:BlankNodeViewer
    - 14.2.2 shui:DetailsViewer
    - 14.2.3 shui:HTMLViewer
    - 14.2.4 shui:HyperlinkViewer
    - 14.2.5 shui:ImageViewer
    - 14.2.6 shui:IRIViewer
    - 14.2.7 shui:LabelViewer
    - 14.2.8 shui:LangStringViewer
    - 14.2.9 shui:LiteralViewer
    - 14.2.10 shui:ValueTableViewer
- 15 Property Roles
  - 15.1 Role Annotation
  - 15.2 Built-in Property Roles
    - 15.2.1 shui:LabelRole
    - 15.2.2 shui:DepictionRole
    - 15.2.3 shui:ClassificationRole
    - 15.2.4 shui:DescriptionRole
    - 15.2.5 shui:IconRole
  - 15.3 Definitions
    - 15.3.1 shui:PropertyRole Class
    - 15.3.2 shui:propertyRole Property
- 16 Registries
  - 16.1 Community Widget Registry
- 17 Summary of Syntax Rules from this Specification
- 18 Security Considerations
- 19 Privacy Considerations
- 20 Internationalization Considerations
- 21 Summary of SHACL Core Syntax to SHACL UI Index

---

This specification describes Shapes Constraint Language (SHACL) User
Interfaces.

SHACL, the Shapes Constraint Language, is a language for describing the
structure of RDF graphs. SHACL may be used for a variety of purposes
such as validating, inferencing, modeling domains, generating
ontologies to inform other agents, building user interfaces, generating
code, and integrating data.

SHACL UI defines a complementary vocabulary and rendering model for
generating user interfaces from SHACL shapes. It introduces UI-specific
concepts and processing rules for determining widgets, resolving labels,
and grouping and ordering the components used to view and edit RDF
resources.

This specification is published by the [Data Shapes Working Group](https://www.w3.org/groups/wg/data-shapes).

### SHACL Specifications

This specification is part of the SHACL 1.2 family of specifications. See the [SHACL 1.2 Overview](https://w3c.github.io/data-shapes/shacl12-overview/) for a more detailed introduction to them.

The specifications are as follows:

**Working Drafts:**

[shacl12-core]

defines the Core of SHACL

[shacl12-node-expr]

defines expressions used to derive focus nodes and value nodes in SHACL

[shacl12-sparql]

defines SPARQL-related extensions of SHACL

[shacl12-inference-rules]

defines SHACL's framework of rule-based inference

[shacl12-profiling]

defines the use of SHACL for profiling data, including SHACL data

[shacl12-ui]

defines SHACL's use for User Interface generation

[sparql12-rl]

defines a Datalog-style rules language for RDF that can be used with SHACL 1.2 Inference Rules

**Editor's Drafts:**

[SHACL 1.2 Overview](https://w3c.github.io/data-shapes/shacl12-overview/)

overviews the set of SHACL specifications

[SHACL 1.2 Compact Syntax](https://w3c.github.io/data-shapes/shacl12-cs/)

defines an RDF syntax for expressing SHACL concepts

Implementers can partially check their level of conformance with the above specifications by testing themselves
with the test cases each presents, linked to in their metadata.
Note, however, that passing all the tests in a test suite does not imply complete conformance to the specifications,
it only implies that the implementation conforms to the aspects tested by the test suite.

### Document Outline

Content.

### Introduction

RDF applications commonly provide user interfaces that allow users to view and edit RDF resources.
SHACL Core, together with vocabularies such as DASH, has often been used for this purpose by
describing the structure, constraints, labels, and presentation-relevant metadata associated with
RDF data.

SHACL User Interfaces are defined by this specification as a complementary vocabulary and rendering model for
generating user interfaces from SHACL shapes. It introduces UI-specific
concepts and processing rules for determining widgets, resolving labels,
and grouping and ordering the components used to view and edit RDF
resources.

Existing SHACL shapes and RDF data can be used to generate functional forms without additional
SHACL UI annotations. SHACL UI annotations allow authors to provide more specific rendering
information, enabling implementations to generate more tailored and consistent forms.
The goal is to improve interoperability between SHACL-based form generation systems
by defining common behavior across implementations.

This specification is intended for RDF application developers, RDF data editors, and authors of SHACL
shapes who wish to generate forms for their data.

#### Scope

The scope of this specification is limited to form rendering for viewing and editing RDF resources
using SHACL Core concepts such as shapes, constraints, and property paths. It defines processing
behavior for label and language resolution, field grouping and ordering, and widget determination
for value nodes.

This specification does not define the visual styling of the user interface, including the styling of individual widgets or the form as a whole.
Although it addresses some presentation-adjacent aspects, such as field grouping through `sh:PropertyGroup` and label handling, it defines how these are processed rather than how they are displayed.

This specification also does not define broader application-level user interface features such as search, filtering, or navigation.
It does not define a protocol for updating data stores, nor does it define form submission handling, validation behavior, or error handling.
Accessibility requirements for implementations and rendered interfaces are also out of scope, though implementations are encouraged to follow relevant accessibility guidelines.

#### Terminology

Link to definitions and concepts from other docs, such as SHACL Core, RDF 1.2, etc.

Terminology used throughout this specification is taken from several
sources:

[SHACL 1.2 Core](https://w3c.github.io/data-shapes/shacl12-core/) specification

technical terms for SHACL and RDF, the latter from
[rdf12-concepts]

The SHACL & RDF terms include: *[binding](https://www.w3.org/TR/shacl/#dfn-binding)* , *[blank node](https://www.w3.org/TR/shacl/#dfn-blank-node)* , *[conformance](https://www.w3.org/TR/shacl/#dfn-conforms)* , *[constraint](https://www.w3.org/TR/shacl/#dfn-constraint)* , *[constraint component](https://www.w3.org/TR/shacl/#dfn-constraint-component)* , *[data graph](https://www.w3.org/TR/shacl/#dfn-data-graph)* , *[datatype](https://www.w3.org/TR/shacl/#dfn-datatype)* , *[deactivated](https://www.w3.org/TR/shacl/#dfn-deactivated)* , *[failure](https://www.w3.org/TR/shacl/#dfn-failure)* , *[focus node](https://www.w3.org/TR/shacl/#dfn-focus-node)* , *[RDF graph](https://www.w3.org/TR/shacl/#dfn-rdf-graph)* , *[ill-formed](https://www.w3.org/TR/shacl/#dfn-ill-formed)* , *[IRI](https://www.w3.org/TR/shacl/#dfn-iri)* , *[literal](https://www.w3.org/TR/shacl/#dfn-literal)* , *[local name](https://www.w3.org/TR/shacl/#dfn-local-name)* , *[member](https://www.w3.org/TR/shacl/#dfn-members)* , *[node](https://www.w3.org/TR/shacl/#dfn-node)* , *[node expression](https://w3c.github.io/data-shapes/shacl12-core/#dfn-node-expression)* , *[node shape](https://www.w3.org/TR/shacl/#dfn-node-shape)* , *[object](https://www.w3.org/TR/shacl/#dfn-object)* , *[output node](https://w3c.github.io/data-shapes/shacl12-core/#dfn-output-nodes)* , *[parameter](https://www.w3.org/TR/shacl/#dfn-parameters)* , *[pre-binding](https://www.w3.org/TR/shacl/#pre-binding)* , *[predicate](https://www.w3.org/TR/shacl/#dfn-predicate)* , *[property path](https://www.w3.org/TR/shacl/#dfn-shacl-property-path)* , *[property shape](https://www.w3.org/TR/shacl/#dfn-property-shape)* , *[RDF term](https://www.w3.org/TR/shacl/#dfn-rdf-term)* , *[SHACL instance](https://www.w3.org/TR/shacl/#dfn-shacl-instance)* , *[SHACL list](https://www.w3.org/TR/shacl/#dfn-shacl-list)* , *[SHACL subclass](https://www.w3.org/TR/shacl/#dfn-shacl-subclass)* , *[shape](https://www.w3.org/TR/shacl/#dfn-shape)* , *[shapes graph](https://www.w3.org/TR/shacl/#dfn-shapes-graph)* , *[solution](https://www.w3.org/TR/shacl/#dfn-solution)* , *[subject](https://www.w3.org/TR/shacl/#dfn-subject)* , *[target](https://www.w3.org/TR/shacl/#dfn-target)* , *[triple](https://www.w3.org/TR/shacl/#dfn-rdf-triple)* , *[validation](https://www.w3.org/TR/shacl/#dfn-validation)* , *[validation report](https://www.w3.org/TR/shacl/#dfn-validation-report)* , *[validation result](https://www.w3.org/TR/shacl/#dfn-validation-results)* , *[validator](https://www.w3.org/TR/shacl/#dfn-validators)* , *[value](https://www.w3.org/TR/shacl/#dfn-value)* , *[value node](https://www.w3.org/TR/shacl/#dfn-value-nodes)* , *§4.5 Global Configuration* .

Language Resolution

*Language Resolution* is the process of determining and ordering the
values associated with a given subject-predicate pair, prioritizing the preferred or most relevant language
value for display.

Label Property Resolution

*Label Property Resolution* is the process of determining and ordering the
label property IRIs for label resolution, prioritizing the preferred or most relevant property
IRI for retrieval. It generates a default IRI when no suitable value exists.

Label Resolution

*Label Resolution* is the process of selecting the most appropriate
display label for an RDF resource, or generating a fallback value when no suitable value exists. It
applies to both value nodes and properties identified by `sh:path`, the latter of which is commonly used to label form elements.

The process includes label property resolution and language resolution, and considers labeling-related annotations from the shapes graph, data graph, application environment, and user preferences, to determine the best label for UI presentation.

#### Document Conventions

Within this specification, the following namespace prefix definitions
are used:

| Prefix    | Namespace                                     |
| --------- | --------------------------------------------- |
| `foaf:`   | `http://xmlns.com/foaf/0.1/`                  |
| `rdf:`    | `http://www.w3.org/1999/02/22-rdf-syntax-ns#` |
| `rdfs:`   | `http://www.w3.org/2000/01/rdf-schema#`       |
| `schema:` | `http://schema.org/`                          |
| `sh:`     | `http://www.w3.org/ns/shacl#`                 |
| `shnex:`  | `http://www.w3.org/ns/shacl-node-expr#`       |
| `shui:`   | `http://www.w3.org/ns/shacl-ui/`              |
| `shuic:`  | `http://www.w3.org/ns/shacl-ui-community/`    |
| `skos:`   | `http://www.w3.org/2004/02/skos/core#`        |
| `sparql:` | `http://www.w3.org/ns/sparql#`                |
| `xsd:`    | `http://www.w3.org/2001/XMLSchema#`           |
| `ex:`     | `http://example.com/ns#`                      |
| `dct:`    | `http://purl.org/dc/terms/`                   |

Within this specification, the following JSON-LD context is used:

```
{
  "@context": {
    "foaf": "http://xmlns.com/foaf/0.1/",
    "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "schema": "http://schema.org/",
    "sh": "http://www.w3.org/ns/shacl#",
    "shnex": "http://www.w3.org/ns/shacl-node-expr#",
    "shui": "http://www.w3.org/ns/shacl-ui/",
    "shuic": "http://www.w3.org/ns/shacl-ui-community/",
    "skos": "http://www.w3.org/2004/02/skos/core#",
    "sparql": "http://www.w3.org/ns/sparql#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "ex": "http://example.com/ns#",
    "dct": "http://purl.org/dc/terms/"
  }
}
```

Note that the URI of the graph defining the SHACL vocabulary itself is
equivalent to the namespace above, i.e., it includes the `#`. References to the SHACL vocabulary, e.g., via `owl:imports` should include the `#`.

The [Turtle serialization of the SHACL UI vocabulary](https://w3c.github.io/data-shapes/shacl12-vocabularies/shacl-ui.ttl) contains the complete SHACL UI vocabulary.

Throughout the specification, color-coded boxes containing RDF graphs
in Turtle and JSON-LD will appear. The color and title of a box
indicate whether it is a Shapes graph, a Data graph, or something
else. The Turtle specification fragments use the prefix bindings given
above. The JSON-LD specification fragments use the context given
above. Only the Turtle specifications will have parts highlighted.

\# This box represents an input shapes graph
ex:s ex:p ex:o .

```
// This box represents an input shapes graph
```

```
{
  "@id": "ex:s",
  "ex:p": {
    "@id": "ex:o"
  }
}
```

\# This box represents an input data graph.
## When highlighting is used in the examples:
## Elements highlighted in blue are focus nodes ex:Bob a ex:Person .
## Elements highlighted in red are focus nodes that fail validation ex:Alice a ex:Person .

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

\# This box represents an input scoring graph

```
// This box represents an input scoring graph
```

\# This box represents an output results graph

```
// This box represents an output results graph
```

Grey boxes such as this include syntax rules that apply to the shapes graph.

`true` denotes the RDF term `"true"^^xsd:boolean`. `false` denotes the RDF
term `"false"^^xsd:boolean`.

TODO: define conformance criteria for SHACL UI implementations.

### RDF Abstract Model Compatibility

At the time of writing, RDF 1.2 is a Working Draft. This section will be reviewed and updated when RDF 1.2 becomes a W3C Recommendation.

SHACL Renderers implementing this specification MUST support RDF 1.1 and SHOULD support RDF 1.2. When RDF 1.2 is supported, and unless
stated otherwise in this document, implementations SHOULD prefer RDF 1.2 syntax and data model features over their RDF 1.1 counterparts.

When RDF 1.2 is supported, wherever this specification refers to `rdf:langString`, a SHACL Renderer also accepts an `rdf:dirLangString` value in its place. This acceptance is a SHACL UI convenience that applies to widget selection and form
input only; it does not establish an RDF subtype relationship between the two datatypes, whose value spaces (and lexical spaces) are
disjoint. Validation via `sh:datatype` remains strict: the value a widget writes back MUST conform to the datatype declared
for the property, and a property shape that admits both datatypes for validation expresses this using a list of datatypes, for example `sh:datatype ( rdf:langString rdf:dirLangString )`.

### Getting Started with SHACL UI

This section introduces the basics of SHACL UI through a simple example.
By the end, you will understand how a SHACL Renderer uses SHACL Core
concepts to generate user interface forms, and how SHACL UI annotations
can tailor those forms to your use case.

One goal of SHACL UI is to provide users with a simple way to generate
usable forms from a shapes graph and a data graph. This allows SHACL
shapes authors who are not necessarily software developers to inspect
how their shapes are interpreted as user interface forms, gather
feedback from collaborators, and prototype ideas without requiring
extensive software development effort.

#### Data Graph Only

Let's start with defining a simple data graph that we'll use
throughout this section.
> **Example:**
>
> ex:TimBL a schema:Person ;
> schema:honorificPrefix "Sir" ;
> schema:givenName "Tim" ;
> schema:additionalName "John" ;
> schema:familyName "Berners-Lee" ;
> schema:birthDate "1955-06-08"^^xsd:date ;
> .
>
> The data graph describes Sir Tim Berners-Lee using the schema.org
> vocabulary.

With just the data graph, we have enough information for a SHACL
Renderer to generate a simple editable form.

![A diagram of ex:TimBL as a form in a SHACL Renderer.](https://w3c.github.io/data-shapes/shacl12-ui/images/diagrams/shacl-renderer-data-graph.drawio.svg)

There are a few SHACL UI concepts working together to render this
form. First, the labels in the form for the resource name and its
properties use Label Resolution to generate human-readable
labels. Second, the §5 Scoring System determines the most suitable editor widgets to render, selecting `shui:DatePickerEditor` (§14.1.4) for the birth date field and `shui:TextFieldEditor` (§14.1.15) for
the remaining fields.

Here is how the SHACL Renderer applies the SHACL UI concepts in this
editable form:

- The resource `ex:TimBL` is displayed as **Tim B L**.
- The resource's properties are inherently unordered, so the
  application has chosen to display them alphabetically.
  In the next example, we will use SHACL annotations to define a more
  logical ordering.
- Given that the value of the birth date field is an `xsd:date`, the Scoring System has determined that the `shui:DatePickerEditor` widget is the most appropriate.
  Note that date widgets may display the ISO 8601 lexical value `1955-06-08` using localized date formatting. For
  example, an application configured for Australian users may choose
  to display the value as `08-06-1955`.
- All other values are `xsd:string`, so the Scoring System
  has selected `shui:TextFieldEditor` as the most
  suitable widget for them.

#### Adding a Shapes Graph

Now that we've seen how a SHACL Renderer can produce an editable form
from only a data graph, let's see how adding a shapes graph that
targets the resource affects the result.
> **Example:**
>
> ex:PersonShape a sh:NodeShape ;
> sh:targetClass schema:Person ;
> sh:property [
> sh:path schema:honorificPrefix ;
> sh:datatype xsd:string ; sh:order 0 ; sh:group ex:PersonShapeNameGroup ; sh:maxCount 1 ; ],
> [
> sh:path schema:givenName ;
> sh:datatype xsd:string ; sh:order 1 ; sh:group ex:PersonShapeNameGroup ; sh:minCount 1 ; sh:maxCount 1 ; ],
> [
> sh:path schema:additionalName ;
> sh:datatype xsd:string ; sh:order 2 ; sh:group ex:PersonShapeNameGroup ; ],
> [
> sh:path schema:familyName ;
> sh:datatype xsd:string ; sh:order 3 ; sh:group ex:PersonShapeNameGroup ; sh:minCount 1 ; sh:maxCount 1 ; ],
> [
> sh:path schema:birthDate ;
> sh:datatype xsd:date ; sh:order 4 ; sh:maxCount 1 ; ] ;
> .
>
> ex:PersonShapeNameGroup a sh:PropertyGroup ; sh:order 0 ; rdfs:label "Name" ; .
>
> This shapes graph contains a single node shape that targets the `schema:Person` class. The node shape defines nested
> property shapes with datatype constraints, cardinality constraints,
> and display ordering hints using `sh:order` and `sh:group`.

With both the data graph and shapes graph provided to the SHACL
Renderer, the editable form can use shape constraints for input
validation; see the related §4.6.2 Message Anchoring section. The renderer also uses `sh:group` and `sh:order` annotations to
control the form layout, as defined in the related §11.4 Grouping, Ordering, and Layout Hints pattern. In this example, the name-related properties
are grouped into a **Name** section and ordered
according to their `sh:order` values, while the birth
date is rendered separately because it does not belong to a group.

The same shape also introduces simple cardinality constraints. `sh:minCount 1` marks the given name and family name as
required fields, while `sh:maxCount 1` tells the renderer
that those fields and the birth date should be edited as single values.
Properties without `sh:minCount` remain optional, and
properties without `sh:maxCount 1` may be rendered with
controls for adding more than one value.

![A diagram of ex:TimBL as a form in a SHACL Renderer.](https://w3c.github.io/data-shapes/shacl12-ui/images/diagrams/shacl-renderer-shapes-graph-01.drawio.svg)

#### Computed Resource Labels

The data graph for a person contains enough information to derive a
more meaningful label. Instead of rendering the resource as **Tim B L** using local name resolution, the shapes graph
can define a node expression that computes an `rdfs:label` value from properties of the `schema:Person` instance.
Label Resolution then uses that computed value as the resource's
label.
> **Example:**
>
> ex:PersonShape a sh:NodeShape ;
> sh:targetClass schema:Person ;
> sh:property [
> sh:path schema:honorificPrefix ;
> sh:datatype xsd:string ;
> sh:order 0 ;
> sh:group ex:PersonShapeNameGroup ;
> sh:maxCount 1 ;
> ],
> [
> sh:path schema:givenName ;
> sh:datatype xsd:string ;
> sh:order 1 ;
> sh:group ex:PersonShapeNameGroup ;
> sh:minCount 1 ;
> sh:maxCount 1 ;
> ],
> [
> sh:path schema:additionalName ;
> sh:datatype xsd:string ;
> sh:order 2 ;
> sh:group ex:PersonShapeNameGroup ;
> ],
> [
> sh:path schema:familyName ;
> sh:datatype xsd:string ;
> sh:order 3 ;
> sh:group ex:PersonShapeNameGroup ;
> sh:minCount 1 ;
> sh:maxCount 1 ;
> ],
> [
> sh:path schema:birthDate ;
> sh:datatype xsd:date ;
> sh:order 4 ;
> sh:maxCount 1 ;
> ], [ sh:path rdfs:label ; sh:values [ sparql:concat ( [ shnex:pathValues schema:honorificPrefix ] " " [ shnex:pathValues schema:givenName ] " " [ shnex:pathValues schema:familyName ] ) ] ; ] ; . ex:PersonShapeNameGroup a sh:PropertyGroup ;
> sh:order 0 ;
> rdfs:label "Name" ;
> .
>
> This shapes graph now contains a new property shape with a node
> expression to compute the value for `rdfs:label`.

Note that `schema:honorificPrefix` has no `sh:minCount`, so it is
optional. The `rdfs:label` node expression should therefore handle
missing values. For brevity, this example assumes that
`schema:honorificPrefix` is always present.

The rendered form now uses the computed `rdfs:label` as
the resource label, so the resource is displayed by its full name
rather than its local name.

![A diagram of ex:TimBL as a form in a SHACL Renderer.](https://w3c.github.io/data-shapes/shacl12-ui/images/diagrams/shacl-renderer-shapes-graph-02.drawio.svg)

#### Nested Resource Forms

RDF data commonly contains relationships between resources. So far,
we have shown how a SHACL Renderer generates a form for a single
resource. In some cases, however, editing a resource is easier when
the form also includes contextual information from related resources.
The following example demonstrates this pattern.
> **Example:**
>
> ex:TimBL a schema:Person ;
> schema:honorificPrefix "Sir" ;
> schema:givenName "Tim" ;
> schema:additionalName "John" ;
> schema:familyName "Berners-Lee" ;
> schema:birthDate "1955-06-08"^^xsd:date ; schema:affiliation ex:W3C ; .
>
> ex:W3C a schema:Organization ; schema:name "World Wide Web Consortium"@en , "Consorcio World Wide Web"@es ; schema:foundingDate "1994-10-01"^^xsd:date ; schema:url <https://www.w3.org> ; .
>
> The data graph describes Sir Tim Berners-Lee and the W3C using the
> schema.org vocabulary. Because the organization name is
> language-tagged, Language Resolution can select the most
> appropriate label for the user's locale.

![A diagram of ex:TimBL as a form in a SHACL Renderer.](https://w3c.github.io/data-shapes/shacl12-ui/images/diagrams/shacl-renderer-timbl-w3c.drawio.svg)

When rendering the form for the resource `ex:TimBL`, a
property shape for `schema:affiliation` can identify the
value as an IRI using `sh:nodeKind sh:IRI`. Without an
explicit details-editor preference, the Scoring System can then render
the value using a `shui:IRIEditor` (§14.1.9), allowing the
user to reference another resource without displaying its properties.
However, it can be useful to show the `ex:W3C` resource
nested in the same view. To do this, we can configure the same
property shape to prefer the details editor.
> **Example:**
>
> ex:PersonShape a sh:NodeShape ;
> sh:targetClass schema:Person ;
> sh:property [
> sh:path schema:honorificPrefix ;
> sh:datatype xsd:string ;
> sh:order 0 ;
> sh:group ex:PersonShapeNameGroup ;
> sh:maxCount 1 ;
> ],
> [
> sh:path schema:givenName ;
> sh:datatype xsd:string ;
> sh:order 1 ;
> sh:group ex:PersonShapeNameGroup ;
> sh:minCount 1 ;
> sh:maxCount 1 ;
> ],
> [
> sh:path schema:additionalName ;
> sh:datatype xsd:string ;
> sh:order 2 ;
> sh:group ex:PersonShapeNameGroup ;
> ],
> [
> sh:path schema:familyName ;
> sh:datatype xsd:string ;
> sh:order 3 ;
> sh:group ex:PersonShapeNameGroup ;
> sh:minCount 1 ;
> sh:maxCount 1 ;
> ],
> [
> sh:path schema:birthDate ;
> sh:datatype xsd:date ;
> sh:order 4 ;
> sh:maxCount 1 ;
> ],
> [
> sh:path rdfs:label ;
> sh:values [
> sparql:concat (
> [ shnex:pathValues schema:honorificPrefix ]
> " "
> [ shnex:pathValues schema:givenName ]
> " "
> [ shnex:pathValues schema:familyName ]
> )
> ] ;
> ], [ sh:path schema:affiliation ; sh:nodeKind sh:IRI ; shui:editor shui:DetailsEditor ; ] ; .
>
> ex:PersonShapeNameGroup a sh:PropertyGroup ;
> sh:order 0 ;
> rdfs:label "Name" ;
> .
>
> This shapes graph now contains a new property shape for `schema:affiliation` with an IRI node kind constraint and
> a preference for the `shui:DetailsEditor` (§14.1.6) widget.

With the new property shape, the SHACL Renderer now nests the `ex:W3C` resource in the same form as the `ex:TimBL` resource.

![A diagram of ex:TimBL as a form in a SHACL Renderer.](https://w3c.github.io/data-shapes/shacl12-ui/images/diagrams/shacl-renderer-timbl-w3c-nested.drawio.svg)

#### Summary and Next Steps

This section has shown that a data graph and a SHACL Renderer are
enough to produce a usable editable form. Adding a shapes graph,
including constraints also used in ordinary SHACL validation,
allows the SHACL Renderer to use those semantics to produce more
meaningful forms.

We have only briefly touched on cardinality constraints. Other useful
but more complex topics include logical constraints and using [Dynamic SHACL](https://w3c.github.io/data-shapes/shacl12-node-expr/#dfn-dynamic-shacl) to populate the values for the enum and autocomplete editors.
You can find these in the §11 Patterns section.

### Rendering Concepts

Add conceptual model diagram on rendering concepts and how they relate
to each other as well as other concepts such as widgets.

This section explains the UI concepts and how they work together.

#### SHACL Renderer

A *SHACL Renderer* is software that processes SHACL shapes and data and dynamically generates a user-interface using one
or more node UI components. Implementations may add supplementary UI elements, such as a submit
button to save changes, controls to toggle between edit and view modes, selectors for focus node and node shape, or visualizations of validation report messages.

They may also provide:

- State management for editing, viewing, and tracking data changes
- Widget management, including widget selection strategies
- An interface to interact with the data layer

A SHACL Renderer operates on a data graph, a shapes graph, and optionally a focus node and a set of node shapes. It performs Focus Node and Node Shape Resolution and
generates a Node UI Component for each resulting pair.

A SHACL Renderer SHOULD let the user reach every Node UI Component, either by rendering it directly
or by navigation. How the Node UI Components are presented is not defined by this specification.
Support for a missing focus node, missing node shapes, or both, is OPTIONAL.

##### Focus Node and Node Shape Resolution

*Focus Node and Node Shape Resolution* determines a set of pairs of a focus node and a set
of node shapes, from a data graph, a shapes graph, and optionally a focus node and a set of node shapes. Targets are as defined in the [Targets](https://w3c.github.io/data-shapes/shacl12-core/#targets) section of [SHACL-CORE]. The pairs are:

- If both a focus node and a set of node shapes are given, the single pair of the two.
- If only a set of node shapes is given, one pair for each focus node in their targets, with those given node shapes that have the focus node in their targets.
- If only a focus node is given, the single pair of the focus node and the node shapes in the shapes graph that have the focus node in their targets and are not deactivated for it. This set of node shapes can be empty.
- If neither is given, one pair for each focus node in the targets of a node shape in the shapes graph that is not deactivated for it, with those node shapes that have the focus node in their targets and are not deactivated for it.

#### Node UI Component

A *Node UI Component* is generated from a single focus node and a set of node shapes. It contains one property UI component for each distinct property path of the property shapes of these node shapes. A SHACL Renderer MAY also generate Property UI Components for other properties of the focus node in the data graph.

#### Property UI Component

A *Property UI Component* is a combination of constraints across zero or more property shapes that share the same focus node and property path.
A Property UI Component can contain nested Node UI Components, each with a value node as
its focus node, for example when the value is rendered with `shui:DetailsEditor` (§14.1.6) or `shui:DetailsViewer` (§14.2.2).

#### Combining Shapes

A Node UI Component or Property UI Component is ill-formed if the shapes it combines,
taken together as a single shape, violate a syntax rule of [SHACL-CORE] or of this specification. For
example, a Property UI Component that combines property shapes with different values for `sh:maxCount`, `sh:group`, or `sh:order` is ill-formed. The
behavior of a SHACL Renderer for an ill-formed component is undefined.

A SHACL Renderer can still resolve some of these conflicts, for example by using the highest `sh:minCount`, the lowest `sh:maxCount`, the lowest `sh:order`, only the
members that are in every `sh:in` list, or by requiring a value to match every `sh:pattern`.

#### Global Configuration

A shapes graph may contain a SHACL instance of the class `shui:Configuration` to define global configuration properties for rendering the UI. `sh:Graph` is a SHACL subclass of `shui:Configuration`.
The following properties can be defined for a `shui:Configuration` instance.

Parameters:

| Property                  | Summary and Syntax Rules                                                                                                                                                                                 |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `shui:defaultNamespace`   | The default namespace used to construct fresh user-added nodes. The value of `shui:defaultNamespace` is a Literal whose value is a valid IRI.                                                            |
| `shui:languagePreference` | The language selection for displaying labels in widgets. The value of `shui:languagePreference` is a well-formed SHACL list where all members are language tags. The preferred language is determined according to the order of priority in the list from beginning (highest) to end (lowest). An empty literal (`""`) represents no language, i.e., a string literal with no language tag. |
| `shui:timeZone`           | The time zone used to construct new terms with datatype `xsd:dateTime`. The value of `shui:timeZone` is of datatype `xsd:string` and SHOULD be an IANA time-zone identifier.                             |
| `shui:labelPreference`    | The label properties used to determine the labels to display in widgets and labels to represent node values in the widgets. The value of `shui:labelPreference` is a well-formed SHACL list where all members are [SHACL Property Paths](https://w3c.github.io/data-shapes/shacl12-core/#property-paths). The preferred label property is determined according to the order of priority in the list from beginning (highest) to end (lowest). |
| `shui:readOnlyGraph`      | The graphs that contain read-only triples. The value of `shui:readOnlyGraph` is a well-formed SHACL list where all members are IRIs. Triples contained in a read-only graph cannot be edited, e.g. because they were inferred by a reasoner. A SHACL Renderer MUST respect the read-only state of triples, indicate it accordingly in the user interface and thereby distinguish editable data from read-only data. |
| `shui:defaultOrder`       | The effective order assumed for property shapes and property groups that do not specify `sh:order`, as defined in §11.4 Grouping, Ordering, and Layout Hints. The value of `shui:defaultOrder` is of datatype `xsd:decimal` or `xsd:integer`, which are the datatypes that `sh:order` permits. Where it is absent, a property shape or property group without `sh:order` has no effective order. |

> **Example:**
>
> ex:config a shui:Configuration ;
> shui:defaultNamespace "http://example.com/ns#" ;
> shui:languagePreference ("" "en" "de") ;
> shui:timeZone "Europe/Vienna" ;
> shui:labelPreference (skos:prefLabel dct:title rdfs:label) ;
> shui:defaultOrder 0 .

#### Messages

A *message* is a human-readable text with a severity, which a SHACL Renderer presents in
association with a part of the rendered user interface, called its anchor. Messages originate from validation results, from alerts declared in the shapes graph, or from
the application itself.
The text of a message is selected according to §10.1 Language Resolution.

##### Declaring Alerts

An *alert* is a message that is declared in the shapes graph and presented independent of validation.
A property shape or node shape declares an alert with its values for `shui:alert`.
The severity of the alert is its value for `shui:alertSeverity`, or `sh:Info` if it has none.
A value for `sh:severity` does not affect the alert, as it only applies to validation results.

Values of `shui:alert` are literals with datatype `xsd:string`, `rdf:langString`, `rdf:dirLangString`, or `rdf:HTML`.
A subject has at most one value for `shui:alertSeverity`, which is an IRI.

A subject SHOULD NOT have more than one value for `shui:alert` with the same language tag,
nor multiple values with datatype `xsd:string`.

The default severity is `sh:Info`, as an alert without a severity is most likely meant to inform.
Several alerts for one property UI component can be declared with several property shapes with the same property path, as in the example Alerts declared on property shapes.
Values of datatype `rdf:HTML` are subject to the §18 Security Considerations.

The mockups in the examples of this section and of §4.6.2 Message Anchoring show one possible
presentation of messages, in which a dashed outline marks the anchor of each message.
How and where a SHACL Renderer presents messages is up to the implementation.
> **Example:**
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:property ex:EmailShape, ex:EmailDeadlineShape .
>
> ex:EmailShape
> a sh:PropertyShape ;
> sh:path schema:email ;
> sh:description "The address we use to contact you."@en ;
> shui:alert "Use your work address where possible."@en, "Gebruik waar mogelijk je werkadres."@nl .
>
> ex:EmailDeadlineShape
> a sh:PropertyShape ;
> sh:path schema:email ;
> shui:alert "This field becomes mandatory in 2027."@en, "Dit veld wordt verplicht in 2027."@nl ;
> shui:alertSeverity sh:Warning .
>
> Both property shapes have the same path, so their alerts are presented with the same property UI component,
> an informative alert and a warning, each in one language.
> The description is not an alert. A renderer may for example present it as help text with the field.
>
> ![Mockup of a form in which the email field shows an informative message and a warning above its value, and its description as help text below it](https://w3c.github.io/data-shapes/shacl12-ui/images/messages/alerts-property-shape.svg)
> **Example:**
>
> ex:PersonShape
> a sh:NodeShape ;
> shui:alert "Records in this dataset are reviewed quarterly."@en .
>
> The alert is presented with every node UI component derived from `ex:PersonShape`, with severity `sh:Info`.
>
> ![Mockup of a form with an informative message at the top of the person](https://w3c.github.io/data-shapes/shacl12-ui/images/messages/alerts-node-shape.svg)

##### Message Anchoring

An alert declared on a property shape is anchored to every rendered property UI component derived from that shape.
An alert declared on a node shape is anchored to every rendered node UI component derived from that shape.
An alert is presented whenever its anchor is rendered, unless its severity is not presented according to §4.6.3 Message Severity.

A SHACL Renderer SHOULD anchor a validation result `r` with focus node `f` as follows, using the first step that applies:

1. If `r` has a value `p` for `sh:resultPath`,
   and at least one rendered property UI component for focus node `f` has a property path such that it and `p` are [equivalent paths](https://w3c.github.io/data-shapes/shacl12-core/#dfn-equivalent-paths),
   then each such property UI component.
   If `r` also has a value `v` for `sh:value`, and such a property UI component renders `v` using its own instance of a `shui:SingleViewer` or `shui:SingleEditor`,
   then the message is anchored to that widget instance instead of the property UI component.
   If several property UI components match, a SHACL Renderer MAY use `sh:sourceShape` of `r` to select among them.
2. Otherwise, if at least one node UI component for focus node `f` is rendered,
   then each such node UI component.
3. Otherwise, the form.

A SHACL Renderer MAY summarise or filter validation results anchored to the form.
A SHACL Renderer MAY anchor the values of `sh:detail` of `r` following the same steps.

The message of a validation result has the values of `sh:resultMessage` as its text and the
value of `sh:resultSeverity` as its severity.

The following examples assume a form for the focus node `ex:alice` with a property UI component for `schema:email`.
> **Example:**
>
> [] a sh:ValidationResult ;
> sh:focusNode ex:alice ;
> sh:resultPath schema:email ;
> sh:value "alice(at)example.org" ;
> sh:sourceConstraintComponent sh:PatternConstraintComponent ;
> sh:resultSeverity sh:Violation ;
> sh:resultMessage "Not a valid email address."@en .
>
> The property UI component for `schema:email` renders the value with its own single-valued widget,
> so the message is anchored to that widget (step 1). If the values were rendered by a `shui:MultiViewer` such as `shui:ValueTableViewer`, there would be no such widget and the message would be anchored to the property UI component.
>
> ![Mockup of a form in which the second email value shows a violation directly below its field](https://w3c.github.io/data-shapes/shacl12-ui/images/messages/anchoring-value.svg)
> **Example:**
>
> [] a sh:ValidationResult ;
> sh:focusNode ex:alice ;
> sh:resultPath schema:email ;
> sh:sourceConstraintComponent sh:MinCountConstraintComponent ;
> sh:resultSeverity sh:Violation ;
> sh:resultMessage "At least one email address is required."@en .
>
> The result has a focus node and a path but no value, so the message is anchored to the property UI component for `schema:email` (step 1).
>
> ![Mockup of a form in which the email field without values shows a violation](https://w3c.github.io/data-shapes/shacl12-ui/images/messages/anchoring-property.svg)
> **Example:**
>
> [] a sh:ValidationResult ;
> sh:focusNode ex:alice ;
> sh:sourceConstraintComponent sh:XoneConstraintComponent ;
> sh:resultSeverity sh:Warning ;
> sh:resultMessage "A person must match exactly one of the contact shapes."@en .
>
> The result has no path, so the message is anchored to the node UI component for `ex:alice` (step 2).
> Results of `sh:closed` usually end up here as well, since their path typically does not match any rendered property UI component.
>
> ![Mockup of a form in which a warning is shown at the top of the person](https://w3c.github.io/data-shapes/shacl12-ui/images/messages/anchoring-node.svg)
> **Example:**
>
> [] a sh:ValidationResult ;
> sh:focusNode ex:acme ;
> sh:resultPath schema:name ;
> sh:sourceConstraintComponent sh:MinCountConstraintComponent ;
> sh:resultSeverity sh:Violation ;
> sh:resultMessage "The employer record is missing a name."@en .
>
> The focus node `ex:acme` is referenced from the form but not rendered, so the message is anchored to the form (step 3)
> rather than being dropped. The same applies to blank nodes in a validation report that was produced from a different copy of the data,
> as they do not match any rendered node.
>
> ![Mockup of a form in which a violation about the employer is shown at the top of the form](https://w3c.github.io/data-shapes/shacl12-ui/images/messages/anchoring-form.svg)
> **Example:**
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:property [
> sh:path [ sh:inversePath ex:parent ] ;
> sh:name "children"@en ;
> sh:maxCount 10 ;
> ] .
>
> [] a sh:ValidationResult ;
> sh:focusNode ex:alice ;
> sh:resultPath [ sh:inversePath ex:parent ] ;
> sh:sourceConstraintComponent sh:MaxCountConstraintComponent ;
> sh:resultSeverity sh:Violation ;
> sh:resultMessage "At most 10 children can be listed."@en .
>
> Since the path of the property shape is a blank node, the `sh:resultPath` is a [deep copy](https://w3c.github.io/data-shapes/shacl12-core/#results-path) of it, i.e. a different blank node.
> The two are [equivalent paths](https://w3c.github.io/data-shapes/shacl12-core/#dfn-equivalent-paths), so the message is anchored to the
> property UI component for the inverse path (step 1).
> Comparing the blank nodes themselves would never find a match.

##### Message Severity

A SHACL Renderer SHOULD present messages with severity `sh:Info`, `sh:Warning` and `sh:Violation`, and SHOULD NOT present messages with severity `sh:Trace` or `sh:Debug` unless requested by the user.
A SHACL Renderer presents messages with a severity it does not recognise in the same way as messages with severity `sh:Info`.

### Scoring System

#### Introduction

When generating user interfaces, it is often necessary to determine the most suitable user interface *widget* (e.g., a text input, a date picker, a checkbox) for a given value or SHACL constraint.
To achieve this, SHACL UI defines a scoring system built on top of SHACL's validation process,
providing a flexible and extensible mechanism that implementers and applications can use to determine which widgets are applicable.

Common use cases for the scoring system include:

- **Selecting widgets based on the types of value nodes** — for
  example, preferring a Date Picker widget when the value is a literal
  of type `xsd:date`.
- **Selecting widgets based on the shape's constraints** — for
  example, prefer a Boolean Select widget when the shape requires a
  boolean value via a `sh:datatype` constraint.

The scoring graph is populated with instances of `shui:WidgetMatcher`. A
`shui:WidgetMatcher` associates a widget (via `shui:widget`) with the
conditions under which it applies, expressed as SHACL shapes referenced through
`shui:shapesGraphShape` (validated against the shape node in the shapes graph)
and `shui:dataGraphShape` (validated against the focus node in the data graph).

An implementation MUST NOT select or offer a widget that it does not implement.
When a widget that the implementation does not implement matches, or when no
widget matches, the implementation MUST report this to the application. How
these reports are handled or presented is left to the application.
Two kinds of matcher are defined:

- **`shui:WidgetScore`** — a matcher that additionally carries a
  `shui:score`. When its shapes match, its widget is recorded with that score
  by the §5.5 Score Function.
- **`shui:WidgetAcceptMatcher`** — a matcher used by the §5.6 Accept Function to decide whether a
  widget is applicable at all. A widget without a `shui:WidgetAcceptMatcher` is
  accepted unconditionally.

The §5.5 Score Function is the entry point to the scoring system.
It combines both kinds of matcher: a widget is returned only if one of its `shui:WidgetScore` instances
matches and the widget is accepted according to its `shui:WidgetAcceptMatcher` instances.

A shape can also pin a widget with `shui:editor` or `shui:viewer`. How pinned widgets and the scoring system
together determine the widget for a value node is described in §6 Widget Selection.

#### Score Conventions

A `shui:score` is any `xsd:integer` or `xsd:decimal`. The §5.5 Score Function simply orders widgets by descending score. The absolute value of a score has no meaning of its own.

The built-in widgets nevertheless follow a small set of conventional *bands*, described below, so that the
relative order of widgets is predictable. Third-party widget authors SHOULD reuse these bands so that their
widgets interleave with the built-in ones as intended. A widget that should win over a built-in in some situation
uses a score in the same band as, or a higher band than, that built-in.

Scores are compared **globally** across the whole scoring graph, not per widget. Two widgets whose
matching `shui:WidgetScore` instances carry the same score are ordered lexicographically by the Unicode code point
values of their `shui:widget` IRIs, as defined in the §5.5 Score Function.
A band is therefore a shared frame of reference, not a guarantee of a unique position.

| Band   | Meaning                                                                                                                                                                                                  |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **30** | Native match: the value's datatype or node kind is exactly what the widget is designed for and the widget is the canonical choice for such values — for example an `xsd:string` value for a text field, an `xsd:date` value for a date picker, or a blank node for the blank-node viewer. |
| **20** | Strong but secondary match: a good fit for the value or shape that is not the single canonical widget for it — for example a text area for an arbitrary string, or a widget selected from the value's datatype where a more specific widget may also apply. |
| **10** | Shape-constraint match: the shape constrains the datatype or node kind (for example with `sh:datatype` or `sh:nodeKind`) even though the value itself may be absent or not yet of that type.             |
| **1**  | Last-resort fallback: the widget can technically present or edit the value but is rarely the best choice. It is offered so that some widget is always available.                                         |
| **0**  | Applicable but discouraged: the widget is included for completeness or manual override and should never be chosen as the default.                                                                        |

The built-in widgets occasionally use an intermediate score, such as `5`, to break a tie between two widgets that
would otherwise share a band. Such values are fine-tuning between the bands above and are not themselves bands.

To declare that a widget is *not* applicable under some condition, give the widget a
`shui:WidgetAcceptMatcher` whose shapes match the applicable case, rather than a `shui:WidgetScore` with a low or
negative score.

#### Validation Function

The validation function used by the §5.4 Matcher Function to validate the focus node against a list of shape nodes.

Inputs:

- **Focus node** — The node to validate.
- **Target graph** — The RDF graph containing the focus node.
- **Shape node** — The SHACL shape IRI.
- **Shapes graph** — RDF graph containing the list of SHACL shapes.

Steps:

1. If **shape node** is empty, return `true`.
2. If the **focus node** is not a literal and is not a subject in the **target
   graph**, return `false`.
3. Validate the **focus node** according to standard SHACL validation with the following:
   - **Focus node** as **focus node**.
   - **Target graph** as **data graph**.
   - **Shape node** as **shape node**.
   - **Shapes graph** as **shapes graph**.
4. If the validation produces violations, return `false`.
5. If the validation conforms, return `true`.

If any SHACL validation fails due to malformed shapes, the validation function should log a warning and return `false`.
Shape validation errors should not cause the Matcher function to fail.

#### Matcher Function

The matcher function used by the §5.5 Score Function and
the §5.6 Accept Function to validate whether a widget score
applies to a given focus node and shape node.

Inputs:

- **Focus node** — The node to validate. Optional.
- **Data graph** — The RDF graph containing the focus node.
- **Shape node** — The SHACL shape IRI.
- **Shapes graph** — The RDF graph containing the list of SHACL shapes.
- **Scoring graph** — The RDF graph containing the `shui:WidgetMatcher` definitions
  (`shui:WidgetScore` and `shui:WidgetAcceptMatcher`).
- **Matcher node** — The RDF node containing the widget matcher definition, an instance of
  `shui:WidgetMatcher` (for example a `shui:WidgetScore` or a `shui:WidgetAcceptMatcher`).

Steps:

1. If no **focus node** is given, a value for the `shui:dataGraphShape` property
   is present, and no value for the `shui:shapesGraphShape` is present, return `false`.
2. Call the validation function with the following:
   - **Shape node** as **focus node**.
   - **Shapes graph** as **target graph**.
   - The value of the `shui:shapesGraphShape` property of **matcher node** as **shape node**.
   - **Scoring graph** as **shapes graph**.
3. If the function returns `false`, return `false`.
4. If no focus node is given, return `true`.
5. Call the validation function with the following:
   - **Focus node** as **focus node**.
   - **Data graph** as **target graph**.
   - The value of the `shui:dataGraphShape` property of **matcher node** as **shape node**.
   - **Scoring graph** as **shapes graph**.
6. If the function returns `false`, return `false`.
7. Otherwise, return `true`.

#### Score Function

The score function determines which widgets should be used for a given combination of a focus node and a
shape node. It is the entry point to the scoring system: it returns the widgets whose `shui:WidgetScore` matches and that are accepted according to their `shui:WidgetAcceptMatcher` instances, ordered from best to worst match.

Inputs:

- **Focus node** — The node to validate. Optional.
- **Data graph** — The RDF graph containing the focus node.
- **Shape node** — The SHACL shape IRI.
- **Shapes graph** — The RDF graph containing the list of SHACL shapes.
- **Scoring graph** — The RDF graph containing the `shui:WidgetMatcher` definitions
  (`shui:WidgetScore` and `shui:WidgetAcceptMatcher`).

Output:

- An ordered sequence of **widget results**, sorted by descending `shui:score` so that
  the best match comes first. The sequence is empty if no widget matches and is accepted.

A **widget result** holds the `shui:widget` of a matching `shui:WidgetScore`,
the IRI of that `shui:WidgetScore`, and its `shui:score`.

Steps:

1. Initialize an empty ordered sequence `results`.
2. Collect instances of `shui:WidgetScore` in the **scoring graph**, sorted by `shui:score` in descending order and then lexicographically by the Unicode codepoint values of `shui:widget`.
3. For each instance `S` of type `shui:WidgetScore`, in that order
   1. Call the matcher function with the following:
      - **Focus node** as **focus node**.
      - **Data graph** as **data graph**.
      - **Shape node** as **shape node**.
      - **Shapes graph** as **shapes graph**.
      - `S` as **matcher node**.
      - **Scoring graph** as **scoring graph**.
   2. If the matcher function returns `false`, continue with the next instance.
   3. Call the accept function with the following:
      - **Focus node** as **focus node**.
      - **Data graph** as **data graph**.
      - **Shape node** as **shape node**.
      - **Shapes graph** as **shapes graph**.
      - The `shui:widget` of `S` as **widget node**.
      - **Scoring graph** as **scoring graph**.
   4. If the accept function returns `false`, continue with the next instance.
   5. Let `R` be the widget result with the following:
      - The `shui:widget` of `S`.
      - The IRI of `S`.
      - The `shui:score` of `S`.
   6. Record the widget score by appending `R` to `results`.
4. Return `results`.

A caller that only needs the best matching widget takes the first result of the sequence.
The order of the results is fixed by the `shui:score` values and `shui:widget` IRIs alone,
which are known before any widget matcher is evaluated. The score function therefore does not need to evaluate
every widget matcher in order to produce its first result, and implementations MAY produce `results` lazily — for example as an iterator or a generator — evaluating the matchers for each `shui:WidgetScore` only when the caller requests the next result. Only the matchers up to and including the first accepted widget then
have to be evaluated: if the best scoring widget is rejected by its `shui:WidgetAcceptMatcher`, the next
best is evaluated, and so on. Because widget matchers are evaluated independently of one another, lazy and eager
evaluation produce the same sequence.

Several `shui:WidgetScore` instances may share the same `shui:widget`, in which case the accept
function is called more than once for that widget with the same inputs. The accept function is deterministic for a
given focus node and shape node, so implementations MAY evaluate it once per widget and reuse the result.

The sequence returned by the score function can be empty, for example when no value is present yet and the shape
node declares no constraints from which a suitable widget can be derived. This mostly affects editing, since an
existing value usually provides enough information to select a widget for viewing it. This specification
deliberately does not define a fallback widget for this case. How a renderer handles it is left to the
implementation, which may for instance take into account how familiar its intended users are with RDF.

##### Processing

The score function MUST raise an error and terminate the algorithm in the following scenarios:

- Any mandatory inputs are missing.
- Widget Score instances are malformed.

#### Accept Function

The accept function used by the §5.5 Score Function and by §6 Widget Selection to check if a widget is applicable.

Inputs:

- **Focus node** — The node to validate. Optional.
- **Data graph** — The RDF graph containing the focus node.
- **Shape node** — The SHACL shape IRI.
- **Shapes graph** — The RDF graph containing the list of SHACL shapes.
- **Widget node** — The IRI of the widget to check acceptance for.
- **Scoring graph** — The RDF graph containing the `shui:WidgetMatcher` definitions
  (`shui:WidgetScore` and `shui:WidgetAcceptMatcher`).

Steps:

1. Find the `shui:WidgetAcceptMatcher` instance `M` with a matching `shui:widget` value.
2. If no such instance `M` exists, return `true`.
3. If no **focus node** is given and `M` has no value for the
   `shui:shapesGraphShape` property, return `true`.
4. Call the matcher function with the following:
   - **Focus node** as **focus node**.
   - **Data graph** as **data graph**.
   - **Shape node** as **shape node**.
   - **Shapes graph** as **shapes graph**.
   - `M` as **matcher node**.
   - **Scoring graph** as **scoring graph**.
5. Return the return value of the matcher function.

A `shui:WidgetAcceptMatcher` rejects a widget for values it can't handle. Without a focus node, for example
when a new value is entered, only its `shui:shapesGraphShape` is checked.

#### Widget Matcher Validation

Widget matchers are malformed if they fail to validate against the [matcher validation shapes graph](https://w3c.github.io/data-shapes/shacl12-ui/widgets/score-validator.ttl). That graph defines two shapes:

- `shui:ScoreShape` targets `shui:WidgetScore`. A well-formed `shui:WidgetScore` has exactly one
  `shui:widget` (an IRI), exactly one `shui:score` (an `xsd:decimal` or `xsd:integer`), and any
  `shui:dataGraphShape` or `shui:shapesGraphShape` it declares references a valid node.
- `shui:AcceptMatcherShape` targets `shui:WidgetAcceptMatcher`. A well-formed
  `shui:WidgetAcceptMatcher` has exactly one `shui:widget` (an IRI), no `shui:score`, and any
  `shui:dataGraphShape` or `shui:shapesGraphShape` it declares references a valid node.

### Widget Selection

A shape can pin a widget with `shui:editor` or `shui:viewer`. A shape has at most one value for `shui:editor`
and at most one for `shui:viewer`.

If a shape pins a widget, the SHACL Renderer MUST check for each value node whether it implements
the pinned widget and whether the pinned widget is accepted, using the §5.6 Accept Function. If both hold, the SHACL Renderer MUST
select the pinned widget for that value node, and no widget score can rank above it.

If the SHACL Renderer doesn't implement the pinned widget, or the pinned widget is not accepted, the SHACL Renderer MUST NOT use it for that value node. The SHACL Renderer SHOULD then select a
widget with the §5 Scoring System, as if the shape didn't pin a widget. If the SHACL Renderer doesn't fall back to the scoring system, it MUST report that the value can't be shown or
edited with the pinned widget, to the end user or to the application that uses the SHACL Renderer.

If a shape doesn't pin a widget, the SHACL Renderer MUST select a widget with the scoring system. The
widget with the highest score SHOULD be selected.

A SHACL Renderer MAY use the scoring system to offer the end user alternative widgets for a value node, including when the pinned widget is selected. The pinned widget remains the selected widget
until the end user chooses another one. Since multiple score entries may reference the same widget, a
post-processing step SHOULD be performed to normalize the score results (for example, by aggregating or
de-duplicating entries by widget) before presenting the widget choices to the end user.

### Widgets

TODO: consider moving this section under "SHACL UI Concepts".

#### Editors

The following sub-sections enumerate the currently defined instances of `shui:Editor` from the SHACL UI namespace.
Property shapes can pin the editor for their values using `shui:editor`.
If no such value has been specified, the system should pick a suitable default editor based on the §5 Scoring System outlined for each widget, as described in §6 Widget Selection.

#### Viewers

The following sub-sections enumerate the currently defined instances of `shui:Viewer` from the SHACL UI namespace.
Property shapes can pin the viewer for their values using `shui:viewer`.
If no such value has been specified, the system should pick a suitable default viewer based on the §5 Scoring System outlined for each widget, as described in §6 Widget Selection.

Most viewers render a single RDF value on the screen, typically as a single widget.
Form editors offer buttons to edit individual values and to add or delete values.
However, some viewers need to take more complete control over how multiple values of a property at a focus node are rendered.
The only example of such a viewer in SHACL UI is `shui:ValueTableViewer` (§14.2.10), which displays
all values of a property as an HTML table.
In such cases, the notions of generic add and delete buttons do not apply.
Such viewers are called *Multi Viewers* and are declared instances of `shui:MultiViewer` instead of `shui:SingleViewer`.
The equivalent classes for editors are `shui:MultiEditor` and `shui:SingleEditor`.

### Core Constraints

TODO: This section may not be needed if we decide to fold in the use of different constraints for common form scenarios under the Patterns section.

### Property Paths

[SHACL Property Paths](https://w3c.github.io/data-shapes/shacl12-core/#property-paths) can be used to render a SHACL shape as a
user interface.
Property paths define how data values are accessed or modified relative to a focus node.

The following subsections outline the scenarios in which SHACL UI implementations are expected to
support different kinds of property paths for viewing and editing operations.

#### View Mode

In view mode, property paths are used to retrieve and display data values associated with a shape.
A SHACL UI implementation must provide mechanisms to resolve these paths for visualization.

##### Predicate and Inverse Paths

SHACL UI implementations MUST support both [predicate paths](https://w3c.github.io/data-shapes/shacl12-core/#property-path-predicate) and [inverse paths](https://w3c.github.io/data-shapes/shacl12-core/#property-path-inverse) in view mode.
This ensures that values reachable via simple forward or inverse relationships can be displayed to
the user.

The following example illustrates how predicate and inverse paths are used in view mode to access
and display values, either directly from the focus node or through incoming relationships from other
nodes.
> **Example:**
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:property [
> sh:path foaf:name ;
> sh:name "Name" ;
> sh:datatype xsd:string ;
> ] ;
> sh:property [
> sh:path [ sh:inversePath ex:member ] ;
> sh:name "Department" ;
> ] .
>
> ex:alice a ex:Person ;
> foaf:name "Alice" .
>
> ex:researchDept a ex:Department ;
> ex:member ex:alice ;
> rdfs:label "Research Department" .
>
> A SHACL UI could display the person’s `foaf:name` as text and list departments that
> reference the person via `ex:member`.

##### Complex Paths

SHACL UI implementations SHOULD support other complex property paths besides [inverse paths](https://w3c.github.io/data-shapes/shacl12-core/#property-path-inverse) in view mode as well.
These complex paths include [sequence paths](https://w3c.github.io/data-shapes/shacl12-core/#property-path-sequence), [alternative paths](https://w3c.github.io/data-shapes/shacl12-core/#property-path-alternative), [zero-or-more paths](https://w3c.github.io/data-shapes/shacl12-core/#property-path-zero-or-more), [one-or-more paths](https://w3c.github.io/data-shapes/shacl12-core/#property-path-one-or-more),
and [zero-or-one paths](https://w3c.github.io/data-shapes/shacl12-core/#property-path-zero-or-one) as defined in SHACL
Core.

Support for these complex paths is recommended, but optional, and can be left out in cases where the implementation aims
to provide symmetry between view and edit modes, and such paths are not supported in edit mode.

The following examples illustrate a sequence path and an alternative path, both of which may be used
for richer data traversal in view mode.
> **Example:**
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:property [
> sh:path ( ex:address ex:cityName ) ;
> sh:name "City" ;
> sh:datatype xsd:string ;
> ] .
>
> ex:BookShape
> a sh:NodeShape ;
> sh:property [
> sh:path [
> sh:alternativePath ( dct:title rdfs:label )
> ] ;
> sh:name "Title" ;
> sh:datatype xsd:string ;
> ] .
>
> ex:alice a ex:Person ;
> ex:address ex:aliceAddress .
>
> ex:aliceAddress ex:cityName "Ghent" .
>
> ex:book1 a ex:Book ;
> dct:title "Linked Data Design" .
>
> A SHACL UI could display Alice’s city as "Ghent" by traversing the `ex:address` node,
> and display the title of `ex:book1` as “Linked Data Design”.

#### Edit Mode

In edit mode, property paths determine how changes to data and the creation of new data are applied
through the user interface.

##### Predicate and Inverse Paths

SHACL UI implementations MUST support [predicate paths](https://w3c.github.io/data-shapes/shacl12-core/#property-path-predicate) and [inverse paths](https://w3c.github.io/data-shapes/shacl12-core/#property-path-inverse) in edit mode.
This allows users to modify data linked by simple properties or inverse properties.

The following example illustrates how predicate and inverse paths can be used in edit mode to modify
a person’s name and manage their membership in departments.
> **Example:**
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:property [
> sh:path foaf:name ;
> sh:name "Name" ;
> sh:datatype xsd:string ;
> ] ;
> sh:property [
> sh:path [ sh:inversePath ex:member ] ;
> sh:name "Department" ;
> sh:class ex:Department ;
> ] .
>
> ex:bob a ex:Person ;
> foaf:name "Bob" .
>
> ex:engDept a ex:Department ;
> ex:member ex:bob ;
> rdfs:label "Engineering Department" .
>
> A SHACL UI might render a text input for `foaf:name` and a selector for the
> departments.
> Editing inverse paths requires the UI to ensure consistent updates on the related nodes.

##### Alternative Paths

SHACL UI implementations SHOULD support [alternative paths](https://w3c.github.io/data-shapes/shacl12-core/#property-path-alternative) in edit mode.
This enables editing where a shape can constrain multiple potential properties, and the UI can allow
users to choose which alternative to use when entering or modifying data.

When editing existing or newly created statements, the UI SHOULD provide a mechanism to update the
predicate to one of the enumerated paths in the `sh:alternativePath` list, but only if
those paths are either [predicate paths](https://w3c.github.io/data-shapes/shacl12-core/#property-path-predicate) or [inverse paths](https://w3c.github.io/data-shapes/shacl12-core/#property-path-inverse). This restriction is necessary
because the object of `sh:alternativePath` is a SHACL list that may contain any valid
property path expression, including complex path types that are not generally feasible to edit
directly through a user interface.

Although redundant, SHACL permits nesting of `sh:alternativePath` expressions.
Such nesting simply flattens to a single list of predicate or inverse paths and does not alter the
effective set of alternatives available for editing.

The following example illustrates how an alternative path can be used in edit mode to allow a book's
title to be provided through either `dct:title` or `rdfs:label`.
> **Example:**
>
> ex:BookShape
> a sh:NodeShape ;
> sh:property [
> sh:path [
> sh:alternativePath ( dct:title rdfs:label )
> ] ;
> sh:name "Title" ;
> sh:datatype xsd:string ;
> ] .
>
> ex:book2 a ex:Book ;
> rdfs:label "Semantic Web Foundations" .
>
> A SHACL UI could show the existing title “Semantic Web Foundations” and allow the user to choose
> whether
> to edit it via `dct:title` or `rdfs:label`.

##### Other Complex Paths

SHACL UI implementations MAY support the other complex paths (i.e., [sequence paths](https://w3c.github.io/data-shapes/shacl12-core/#property-path-sequence), [zero-or-more paths](https://w3c.github.io/data-shapes/shacl12-core/#property-path-zero-or-more), [one-or-more paths](https://w3c.github.io/data-shapes/shacl12-core/#property-path-one-or-more), and [zero-or-one paths](https://w3c.github.io/data-shapes/shacl12-core/#property-path-zero-or-one))
in edit mode.

Implementers are encouraged to support these when their use cases require advanced
data navigation or editing patterns, but such support is not mandatory as the complexity of editing
through these paths may not be feasible in all user interface contexts.

Supporting complex property paths in edit mode introduces challenges related to ambiguity and the
generation of intermediate data structures. Even when a path is used for view-only purposes,
implementations must ensure that restrictions are in place to prevent ambiguous traversal results.
SHACL property paths allow navigation across multiple steps in a graph, which can lead to
situations where a single value is reachable through multiple distinct paths.
> **Example:**
>
> The following shape and data graph illustrate how a node can be reachable via a complex path
> expression, making editing operations ambiguous.
>
> ex:CompoundThingShape
> a sh:NodeShape ;
> sh:property [
> sh:path [
> sh:zeroOrMorePath ex:hasPart
> ] ;
> sh:name "All Descendant Parts" ;
> sh:description "Traverses all parts and sub-parts using a zero-or-more path of hasPart relationships." ;
> ] .
>
> ex:compounded-thing
> ex:hasPart ex:part-a ;
> ex:hasPart ex:part-b .
>
> ex:part-a
> ex:hasPart ex:screw .
>
> ex:part-b
> ex:hasPart ex:screw .
>
> In this example, the node `ex:screw` can be reached from `ex:compounded-thing` through two distinct paths:
>
> - `ex:compounded-thing → ex:hasPart → ex:part-a → ex:hasPart → ex:screw`
> - `ex:compounded-thing → ex:hasPart → ex:part-b → ex:hasPart → ex:screw`
> This illustrates why editing along complex property paths is non-trivial: it can be unclear
> which intermediate nodes or triples correspond to a user’s intended modification.

### Label and Language Resolution

UI literals — such as labels, descriptions, and other human-readable strings required for
rendering a user interface — are selected based on language tags. This section defines how
an application determines which language to use when multiple language-tagged literals are
available for a given property.

#### Language Resolution

When selecting a UI literal, the preferred language is determined according to the following order of
priority. Each option itself provides an ordered list of languages where earlier entries are preferred over
later ones:

1. A list of languages selected in the application. How this language preference list is configured or
   expressed is up to the implementation. Possible approaches include but are not limited to:
   - A UI feature that allows the user to select a preferred display language or languages priorities.
   - A global configuration using the property `shui:languagePreference`.
2. The list of preferred languages declared in the user's browser, as expressed through the `Accept-Language` HTTP header or the `navigator.languages` Web API. These SHOULD be
   used as the default values when no application-level language preference has been configured.

Language tags are matched according to the basic filtering scheme defined in [RFC4647] section 3.3.1.
In particular, a language tag such as `en-US` SHOULD be considered a match for a preferred
language of `en`.

If no literal matching the preferred language is available, implementations MAY fall back to a literal in
another available language (or without a declared language) or apply the label resolution fallback strategy as defined for the relevant context.

#### Label Resolution

Label resolution determines the most appropriate human-readable string to display for an
RDF resource in a user interface. This section defines the algorithm for determining that
label, considering annotations in the shapes graph, values in the data graph,
and fallback strategies when no suitable label is found.

Label resolution is applied in two contexts:

- **Property labels**: the label used for the field or column heading of a property UI component, derived from the property shape or from the predicate
  identified by `sh:path`.
- **Value node labels**: the label used to represent a value node (e.g.,
  an IRI or blank node) when it appears in a UI form or list.

##### Label Property Resolution

Label property resolution (i.e., determining the label properties for retrieving label values) is done according to the preferred property IRIs listed in the global configuration property `shui:labelPreference`.
Preferred labels default to `sh:name` for Property Labels and `rdfs:label` for Value Node Labels.

##### Property Labels

To determine the label for a property UI component whose property shape has
a `sh:path` pointing to a property path *P*, implementations MUST
apply the following steps in order, stopping at the first step that yields a result:

1. If the property shape has one or more values for the configured property path for
   properties determined by label property resolution, select the best
   matching value using language resolution.
   If a match is found, use that literal as the label.
2. If *P* is a predicate IRI and the data graph contains one or more triples with properties determined by label property resolution and with subject *P*, select
   the best matching value using language resolution.
   If a match is found, use that literal as the label.
3. If *P* is a predicate IRI and the shapes graph contains one or more triples with properties determined by label property resolution and with subject *P*, select
   the best matching value using language resolution.
   If a match is found, use that literal as the label.
4. If *P* is a predicate IRI, use the local name resolution of *P* as the label.
5. Otherwise, an implementation-specific translation algorithm should be applied to convert the complex property path *P* into a human-readable string representation.

##### Value Node Labels

To determine the label for a single value node *V*, implementations MUST
apply the following steps in order, stopping at the first step that yields a result:

1. If *V* is a literal, use its lexical form as the label.
2. If the applicable node shape for *V* contains a property shape whose `sh:path` is annotated with `shui:propertyRole shui:LabelRole`, retrieve the values of that path from
   the data graph for subject *V*. Select the best matching value using language resolution.
   If a match is found, use that literal as the label.
3. If the data graph contains one or more values for the configured property path for
   the value node determined by label property resolution for *V*,
   select the best matching value using language resolution.
   If a match is found, use that literal as the label.
4. If the shapes graph contains one or more values for the configured property path for
   the value node determined by label property resolution for *V*,
   select the best matching value using language resolution.
   If a match is found, use that literal as the label.
5. If *V* is an IRI, use the local name resolution of *V* as the
   label.
6. If *V* is a blank node, use an implementation-specific placeholder string
   (e.g., an empty string or an identifier derived from the blank node identifier) as
   the label.

##### Local Name Resolution

To determine the label for an IRI, the local name *L* of the IRI SHOULD be
used; this process is called *local name resolution*. Implementations SHOULD transform
the local name into a human-friendly form, for example, by splitting camel case identifiers into words.
> **Example:**
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:targetClass ex:Person ;
> sh:property [
> sh:path foaf:firstName ;
> sh:name "First Name"@en ;
> sh:name "Vorname"@de ;
> ] ;
> sh:property [
> sh:path ex:employer ;
> sh:name "Employer"@en ;
> sh:class ex:Organization ;
> ] .
>
> ex:alice a ex:Person ;
> foaf:firstName "Alice" ;
> ex:employer ex:acme .
>
> ex:acme a ex:Organization ;
> rdfs:label "ACME Corp"@en ;
> rdfs:label "ACME GmbH"@de .
>
> When rendering with a German language preference, the `foaf:firstName` field
> label is resolved to `"Vorname"@de` from `sh:name`. The label
> for the value node `ex:acme` is resolved to `"ACME GmbH"@de` from `rdfs:label` in the data graph.
> **Example:**
>
> ex:BookShape
> a sh:NodeShape ;
> sh:targetClass ex:Book ;
> sh:property [
> sh:path dct:creator ;
> ] .
>
> ex:book1 a ex:Book ;
> dct:creator ex:author1 .
>
> Since the property shape for `dct:creator` has no `sh:name` and
> no `rdfs:label` is available for the `dct:creator` predicate,
> the label falls back to the local name `"creator"`, which a renderer might
> display as `"Creator"` after capitalizing the first letter. The value node `ex:author1` has no `rdfs:label` in the data graph, so its label
> falls back to the local name `"author1"`. A renderer might further transform
> this by splitting on the digit boundary and capitalizing, yielding `"Author 1"`.

### Patterns

Add common UI form patterns here, e.g., error handling and validation, conditional rendering, etc. For each section, clearly state whether it's normative or informative and describe its use case.

TODO: consider removing the explicit "patterns" section and move these topics under §3 Getting Started with SHACL UI

#### Root Shapes and Entry-Point Forms

TODO: Add a pattern describing how applications choose the initial node shape and focus node for rendering.
This pattern should explain that applications may nominate one or more root node shapes for entry-point forms.

#### Conditional Shape Selection

Add a pattern for conditional or dynamic sub-forms. Consider how the following constraints would work here. sh:class, sh:node, sh:or, sh:qualifiedValueShape.

#### Enumerations, Select Lists, and Autocomplete

Add a pattern for select widgets. This should cover common sources for option lists: sh:in, class-based instance selection,
SKOS concepts, node expressions, and implementation-provided query services. It should distinguish static enumerations from dynamic lookups.

Some of the UI meetings have discussed using node expressions, dynamic SHACL, and SPARQL with the SERVICE clause.

Static enumerations based on `sh:in` are rendered by the EnumSelectEditor (§14.1.7),
while dynamic lookups of class instances are rendered by the AutoCompleteEditor (§14.1.1).
Non-constraining suggestions can be provided with `shui:suggestedValues` (§13).
> **Issue:**

##### Fetching values from named graphs
> **Issue:**

#### Grouping, Ordering, and Layout Hints

*This section is normative, except for the part explicitly marked as non-normative below.*

SHACL Renderers MUST determine the presentation order of property shapes and
property groups using the value of `sh:order`. At each level of rendering,
property groups and ungrouped property shapes MUST be treated as members of a single
ordered sequence. A property shape that specifies `sh:group` is not a member
of that sequence; it is rendered inside the referenced property group, where its `sh:order` determines its position relative to the other members of that group.

A property shape has at most one value for `sh:group`. A property shape or
property group has at most one value for `sh:order`.

A property group may specify a value for `shui:parentGroup` to indicate that it is
nested inside another property group. A property group MUST have at most one value for `shui:parentGroup`, and that value MUST be a `sh:PropertyGroup`.
A renderer that supports nested property groups MUST render a nested property group inside its parent property group and
not as a member of any other sequence. Within the parent group, the nested property groups
and the property shapes of that group are treated as members
of a single ordered sequence. The same ordering rules MUST be applied recursively at each
level of nesting. A renderer that does not support nested property groups MUST ignore `shui:parentGroup`, so that each property shape is rendered
in the property group it specifies, and property groups that contain no property shapes directly are not rendered. If the chain of `shui:parentGroup` values of a property group leads back to itself, renderers
MUST ignore the `shui:parentGroup` values of all property groups in that cycle.

Renderers SHOULD expose the structure of nested property groups in their output, for example
by rendering each property group as a distinct element that can be identified by the IRI of
the property group, or by another stable identifier if it is a blank node, so that the
layout of a form or view can be controlled with technologies such as CSS.
> **Example:**
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:property [
> sh:path ex:firstName ;
> sh:order 0 ;
> sh:group ex:NameGroup ;
> ] ;
> sh:property [
> sh:path ex:lastName ;
> sh:order 1 ;
> sh:group ex:NameGroup ;
> ] ;
> sh:property [
> sh:path ex:birthDate ;
> sh:order 1 ;
> sh:group ex:PersonalGroup ;
> ] .
>
> ex:PersonalGroup
> a sh:PropertyGroup ;
> rdfs:label "Personal details"@en ;
> sh:order 0 .
>
> ex:NameGroup
> a sh:PropertyGroup ;
> rdfs:label "Name"@en ;
> shui:parentGroup ex:PersonalGroup ;
> sh:order 0 .
>
> A renderer renders the group "Personal details" containing first the nested group "Name",
> with the fields for `ex:firstName` and `ex:lastName`, followed by the
> field for `ex:birthDate`. Using CSS, the nested group "Name" could for example
> be laid out horizontally so that the first and last name appear side by side.

The *effective order* of a property shape or
property group is the value of its `sh:order`. Where `sh:order` is not
specified, the effective order is the value of `shui:defaultOrder` in the global configuration, if present. Otherwise, the property shape or property group has
no effective order.

Renderers MUST order the members of an ordered sequence by the ascending numeric value of
their effective order. Members that have no effective order SHOULD be placed
after all members that have one.

The global configuration property `shui:defaultOrder` declares the effective order assumed for property shapes and property groups that do not
specify `sh:order`. Its value is a literal with datatype `xsd:decimal` or `xsd:integer`, which are the datatypes that `sh:order` permits.

Renderers SHOULD apply a deterministic tie-breaking algorithm whenever two or more members of
an ordered sequence have the same effective order, or whenever two or more members
have no effective order. Renderers SHOULD apply the following tie-breaking algorithm:

1. Members are ordered by their resolved label, as determined by label resolution.
2. Members that have the same resolved label are ordered lexicographically by the identifier
   of the resource on which the `sh:order` is defined, that is, its IRI or blank
   node identifier.

Renderers MAY use an alternative tie-breaking algorithm.

*The remainder of this section is non-normative.*

Deterministic interoperability is guaranteed only when all property groups and property
shapes participating in an ordered sequence explicitly specify `sh:order`, or
when the shapes graph declares `shui:defaultOrder`.

Presenting property shapes and property groups without `sh:order` last reflects
the behaviour of existing renderers, which append properties that carry no ordering hint to
the end of the form. Shape authors who prefer a numeric default can declare one explicitly
with `shui:defaultOrder`. Setting `shui:defaultOrder 0`, for example,
allows authors to assign negative `sh:order` values to elements that should
always be rendered before otherwise unordered elements, while positive values can be used to
position elements after them. Because the global configuration is part of the shapes graph, this choice travels with the shapes, so interoperability across
implementations is preserved.

The following example illustrates the interpretation of a missing `sh:order` value.
> **Example:**
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:property ex:description ;
> sh:property ex:identifier ;
> sh:property ex:name .
>
> ex:description
> sh:path dct:description ;
> sh:order 5 .
>
> ex:identifier
> sh:path ex:id ;
> sh:order -10 .
>
> ex:name
> sh:path rdfs:label .
>
> No `shui:defaultOrder` is declared, so `ex:name` has no effective
> order and is rendered last. The properties are rendered in the order `ex:identifier` (effective order -10), `ex:description` (effective
> order 5), and `ex:name`.
> **Example:**
>
> ex:config
> a shui:Configuration ;
> shui:defaultOrder 0 .
>
> Adding this global configuration to the previous shapes graph gives `ex:name` an effective order of 0, so the properties are rendered in the order `ex:identifier`, `ex:name`, `ex:description`. This
> demonstrates that assigning a negative `sh:order` value allows a property to be
> rendered before properties that rely on the declared default.
> **Issue:**
> **Issue:**

#### Hiding Shapes and Property Groups

*This section is normative, except for the part explicitly marked as non-normative below.*

The property `shui:hidden` indicates that a shape or property group is not
presented to the user. It has no effect on validation. A shape or property group
can have at most one value for `shui:hidden`. The value is a node expression that must have either `true` or `false` as its only output node.

Let `expr` be the value of `shui:hidden` in a shape or property
group, and let the focus node be the focus node of the node UI component that is
being rendered. If `evalExpr(expr, data graph, focus node, {})` produces `true` as its only output node, the shape or property group is called *hidden*. A property shape that has no value for `shui:hidden` is also hidden if its value for `sh:group` is a hidden property group. Likewise, a property group that has no value for `shui:hidden` is also hidden if its value for `shui:parentGroup` is a hidden property group. A value for `shui:hidden` on the property shape or
property group itself takes precedence over the one of its (parent) property group.

Unless the user explicitly requests to see hidden shapes, a renderer MUST NOT present a hidden shape to the user. A renderer MUST NOT allow the user to edit the values of a hidden shape. This
applies to a property UI component if any of the property shapes it is generated
from is hidden, or has a value for `sh:node` that is a hidden node shape.

For a hidden property group, the group itself, such as its heading or surrounding
container, is not presented. If a property shape of a hidden property group is not hidden because of its own value for `shui:hidden`, such as `shui:hidden false`, it is presented as if it did not specify `sh:group`.
Likewise, if a nested property group of a hidden property group is not hidden because of its own value for `shui:hidden`, it is presented as if it did not specify `shui:parentGroup`.

*The remainder of this section is non-normative.*

A typical use of `shui:hidden` is a value that must conform to the shapes but that
users should not see, such as an internal identifier managed by the application.
> **Example:**
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:property [
> sh:path ex:name ;
> sh:minCount 1 ;
> ] ;
> sh:property [
> sh:path ex:internalId ;
> sh:minCount 1 ; shui:hidden true ; ] .
>
> Only the `ex:name` field is presented, but every person must still have an `ex:internalId`.

Hiding a property group also hides its property shapes. A property shape can still be
presented by setting `shui:hidden false` on it, for example to show only some fields
of a group in a compact version of a form.
> **Example:**
>
> ex:AddressGroup
> a sh:PropertyGroup ;
> rdfs:label "Address" ; shui:hidden true ; .
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:property [
> sh:path ex:street ;
> sh:group ex:AddressGroup ;
> ] ;
> sh:property [
> sh:path ex:city ;
> sh:group ex:AddressGroup ; shui:hidden false ; ] .
>
> The `Address` group and the `ex:street` field are not presented. The `ex:city` field is presented on its own, outside of any group.

Implementations may offer a way for the user to explicitly request to see hidden shapes, for
example for debugging.

Because hidden shapes are still validated, a form can fail validation because of a value the
user cannot see. Renderers are recommended to report such validation results somewhere
visible, for example at the level of the form.

#### Read-only Shapes and Property Groups

*This section is normative, except for the part explicitly marked as non-normative below.*

The property `shui:readOnly` indicates that the values of a shape or
property group are not editable by the user. They can be displayed and are subject to validation. A shape or property group can have at most one value for `shui:readOnly`. The value is a node expression that must have either `true` or `false` as its only output node.

Let `expr` be the value of `shui:readOnly` in a shape or
property group, and let the focus node be the focus node of the node UI component that is being rendered. If `evalExpr(expr, data graph, focus node, {})` produces `true` as its only output node, the shape or property group is called *read-only*.
A property shape that has no value for `shui:readOnly` is also read-only if its value for `sh:group` is a read-only property group. Likewise, a property
group that has no value for `shui:readOnly` is also read-only if its value for `shui:parentGroup` is a read-only property group. A value for `shui:readOnly` on the property shape or property group itself takes precedence over
the one of its (parent) property group.

A renderer MUST NOT allow the user to add, edit or remove the values of a read-only shape.
This applies to a property UI component if any of the property shapes it is generated from
is read-only, or has a value for `sh:node` that is a read-only node shape.

*The remainder of this section is non-normative.*

A typical use of `shui:readOnly` is a value that is informational to the user and that
must conform to the shapes, such as an internal identifier managed by the application. Another
use case is role-based editing, where certain users are permitted to edit a value while others are not.
As a node expression is unaware of the current user, this is determined by the application, for example,
by using different shapes graphs for different user roles.

Because read-only shapes are still validated, a form can fail validation because of a value
the user cannot add or change. Renderers are recommended to report such validation results clearly, so that the user knows the problem cannot be fixed from the form.
> **Example:**
>
> ex:PersonShape
> a sh:NodeShape ;
> sh:property [
> sh:path ex:name ;
> sh:minCount 1 ;
> ] ;
> sh:property [
> sh:path ex:employeeId ;
> sh:minCount 1 ;
> sh:datatype xsd:string ; shui:readOnly true ; ] .
>
> In this example, values of `ex:employeeId` are rendered in both view and edit mode,
> but the renderer doesn’t offer an editor for them. Users can’t add, change or delete these values.
> The constraints still apply: `sh:minCount 1` and `sh:datatype xsd:string` are validated as usual, and validation results for this property are shown to the user. This differs
> from `shui:hidden`, where the values aren’t rendered at all.

`shui:readOnly` only restricts what the renderer lets people edit. It does not restrict the data graph.
Values can still be changed through other means, such as an API or a direct graph update, which is why validation
still applies.

#### Role-Based Shapes

The section should explain that a single shapes graph may contain shapes used for different purposes, and implementations may need to
distinguish validation shapes and UI rendering shapes.

#### Default Namespace and Local Name Generation

We may need a more broader set of patterns documented for creating, updating, and deleting data via SHACL UI.
> **Issue:**

#### Form Messages and Error Handling

*This section is non-normative.* How a SHACL Renderer anchors validation results and other messages to the rendered user interface, and which severities it presents,
is defined in §4.6 Messages.

The pattern should describe when and where validation runs, and how renderers may handle submission errors.
> **Issue:**

### Search Query

This section defines `shui:searchQuery`, an optional property of a property shape that lets shape authors provide a dedicated SPARQL `SELECT` query for retrieving candidate
value nodes from live, user-provided search input, for example within an AutoCompleteEditor (§14.1.1).

#### shui:searchQuery

A well-formed value of `shui:searchQuery` is a literal of datatype `xsd:string`, appearing directly on a property shape, and containing a SPARQL `SELECT` query conforming to the constraints below. A property shape has at most
one value for `shui:searchQuery`.

When an end user enters or changes search input for a property rendered with a widget that consumes
candidate value nodes, a SHACL Renderer that supports `shui:searchQuery` MUST evaluate the query given by `shui:searchQuery` to retrieve the candidate value nodes offered to the user, except where a
fallback to `sh:in` is permitted as described below.

Prior to evaluating `shui:searchQuery`, a SHACL Renderer MUST *substitute* each occurrence of the following variables in the query string with a SPARQL string literal holding the variable's value, escaped
according to the SPARQL grammar so that the value cannot alter the structure of the query.
Substitution, rather than pre-binding, is used so that the values also reach query patterns
that are evaluated elsewhere, such as inside a `SERVICE` clause.

| Variable      | Description                                                                                                                                                                                              |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `$searchTerm` | An `xsd:string` literal containing the current search input entered by the end user.                                                                                                                     |
| `$language`   | An `xsd:string` literal containing the BCP47 language tag identifying the user's current language preference, as determined by the language resolution mechanism (§10.1). Only the first entry of the language preference list is considered. If the language preference list is empty, the value is the empty string `""`. |

Implementations MAY substitute additional implementation-specific variables in the same way. Queries MAY
also provide additional projected bindings.

Using the [prefix handling rules](https://w3c.github.io/data-shapes/shacl12-sparql/#sparql-prefixes), the SPARQL query derived
from the value of `shui:searchQuery` MUST project at least one variable in its `SELECT` clause. A SHACL Renderer depends on the first variable of the `SELECT` clause's projection,
which represents the matching IRIs or literals for each candidate value node. The query MAY include a `LIMIT` or `OFFSET` solution modifier; if present, the renderer MAY use it to limit the number of candidate value nodes
returned to the user.

A property shape with a `shui:searchQuery` signals that a live search widget is
appropriate for that property, even without an explicit `shui:editor` statement. Accordingly, the
presence of `shui:searchQuery` raises the AutoCompleteEditor (§14.1.1)'s
score, as described in its Score rules.

This specification does not define how §15 Property Roles, such as `shui:LabelRole` (§15.2.1), are resolved or auto-injected into the search query. Renderers MAY combine
value filtering and label retrieval in a single query, using the additional bindings beyond the first
described above, or retrieve them via different mechanisms.
> **Example:**
>
> ex:TaskShape
> a sh:NodeShape ;
> sh:targetClass ex:Task ;
> sh:property [
> sh:name "Assignee" ;
> sh:path ex:assignee ;
> sh:class ex:Person ; shui:searchQuery """
> PREFIX ex: <http://example.com/>
> PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
> PREFIX text: <http://jena.apache.org/text#>
> SELECT DISTINCT ?value WHERE {
> ?value text:query (rdfs:label $searchTerm) .
> ?value a ex:Person ;
> rdfs:label ?label .
> FILTER (langMatches(lang(?label), $language))
> }
> """ ;
> ] .
>
> As the user types into the AutoCompleteEditor (§14.1.1) rendered for `ex:TaskShape`'s `Assignee` property, the renderer substitutes the typed text for `$searchTerm` and the current language for `$language`, then evaluates `shui:searchQuery` to query a local full-text index of `ex:Person` instances
> by their `rdfs:label`, keeping only persons that have a label in the user's language.

A property shape's permissible value nodes can also be computed dynamically using a [select expression](https://w3c.github.io/data-shapes/shacl12-sparql/#SelectExpression) (`sh:select`) inside `sh:in`, possibly including a SPARQL `SERVICE` clause against an external endpoint, as
described in [Dynamic SHACL](https://w3c.github.io/data-shapes/shacl12-node-expr/#dfn-dynamic-shacl). Such a [select expression](https://w3c.github.io/data-shapes/shacl12-sparql/#SelectExpression) resolves the
full candidate set and cannot be parameterized with a user's live search input. A `shui:searchQuery`, by contrast, receives the search input and can use vendor-specific full-text
search extensions to match it.

When a property shape combines `sh:in` with `shui:searchQuery`, a SHACL Renderer
that supports `shui:searchQuery` evaluates `shui:searchQuery` instead of the `sh:in` [select expression](https://w3c.github.io/data-shapes/shacl12-sparql/#SelectExpression) while the user is searching.
Before the user has entered any search input, the renderer MAY offer the candidates given by `sh:in` instead of evaluating `shui:searchQuery` with an empty `$searchTerm`.
The renderer MAY also fall back to the `sh:in` select expression when evaluation of `shui:searchQuery` fails. A renderer that does not support `shui:searchQuery` but does
support Dynamic SHACL uses the `sh:in` select expression as usual.
> **Example:**
>
> ex:BookShape
> a sh:NodeShape ;
> sh:targetClass ex:Book ;
> sh:property [
> sh:name "Author" ;
> sh:path dct:creator ;
> sh:in [
> sh:select """
> PREFIX ex: <http://example.com/>
> SELECT ?value WHERE {
> SERVICE <http://example.com/sparql> {
> ?value a ex:Person .
> }
> }
> """ ;
> ] ; shui:searchQuery """
> PREFIX ex: <http://example.com/>
> PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
> PREFIX text: <http://jena.apache.org/text#>
> SELECT DISTINCT ?value WHERE {
> SERVICE <http://example.com/sparql> {
> ?value text:query (rdfs:label $searchTerm) .
> ?value a ex:Person ;
> rdfs:label ?label .
> FILTER (langMatches(lang(?label), $language))
> }
> }
> """ ;
> ] .
>
> As the user types into the AutoCompleteEditor (§14.1.1) rendered for `ex:BookShape`'s `Author` property, the renderer substitutes the typed text for `$searchTerm` and the current language for `$language`, then evaluates `shui:searchQuery` to query the Apache Jena Text index via the `SERVICE` clause.
> If the renderer does not support `shui:searchQuery` but does support Dynamic SHACL,
> the baseline `sh:select` query is used instead, returning all instances of `ex:Person`.

#### Validation of Search Query Results

Shape authors SHOULD write `shui:searchQuery` so that its result set, for any given `$searchTerm`, is a subset of the value nodes permitted by the constraints on the property shape. A `shui:searchQuery` that returns value nodes outside that set risks
offering end users candidate values that do not conform to the property shape.

A SHACL Renderer MAY validate the value nodes returned by `shui:searchQuery` against the
constraints of the property shape before offering them to the end user, for example using one of the
approaches described below. Value nodes that pass validation are offered as candidates; value nodes that
fail it MUST NOT be offered. If no validation is performed, or it cannot be completed, all returned value
nodes are offered. A value node selected by the end user
becomes a value of the property and is subject to the same validation as any other value, so any
non-conformance is reported through the regular validation results.

When `shui:searchQuery` retrieves value nodes from a remote endpoint, for example through a `SERVICE` clause, the triples about those value nodes are often not in the local data graph. Constraints that depend on such triples, such as `sh:class`, can then report
violations for value nodes that are in fact permitted. In that case, shape authors SHOULD express the
permitted value nodes using `sh:in` with a [select expression](https://w3c.github.io/data-shapes/shacl12-sparql/#SelectExpression) that queries the same endpoint, as in
the federated example above, instead of such constraints. A SHACL Renderer can then validate the returned
value nodes by evaluating that select expression with an added `VALUES` clause that restricts
its projected variable to those value nodes, together with the constraints that do not depend on remote
triples, such as `sh:nodeKind` or `sh:pattern`. Otherwise, the renderer can validate
the returned value nodes directly against the constraints of the property shape.

### Suggested Values

This section defines `shui:suggestedValues`, an optional property of a property shape that lets shape authors provide suggested values to be offered to the end user by a widget.
Suggested values help users fill in common or recommended values quickly, without restricting
the set of values that may be entered.

#### shui:suggestedValues

A well-formed value of `shui:suggestedValues` is a SHACL list, appearing directly on a property shape, whose members are IRIs or literals. Each member represents one
suggested value. A property shape has at most one value for `shui:suggestedValues`.
SHACL Renderers SHOULD ignore ill-formed values of `shui:suggestedValues` and list members that
are neither IRIs nor literals.

Support for `shui:suggestedValues` is optional. When rendering a widget for a property whose property shape has a value for `shui:suggestedValues`, a SHACL Renderer SHOULD offer the
members of the list to the end user as suggestions. A renderer that offers suggestions SHOULD present them
in the order of the list. A suggestion does not constrain the values that may be entered: `shui:suggestedValues` has no effect on validation, and the end user remains free to enter
values that are not among the suggestions.

When displaying a suggested value that is an IRI, a SHACL Renderer SHOULD display a label determined
by §10.2 Label Resolution rather than the IRI itself. When the suggested values
include language-tagged literals, a SHACL Renderer SHOULD use §10.1 Language Resolution to determine which of them to offer.

Shape authors SHOULD choose suggested values that are a subset of the value nodes permitted by the other
constraints on the property shape (such as `sh:class`, `sh:datatype`, or `sh:in`). A suggested value outside that set risks offering end users values that do not
conform to the property shape. A suggestion does not relax any constraint of the property shape. When an end user selects a suggested value that does not conform, it leads to the
same validation results as any other value that does not conform. A SHACL Renderer MAY leave out
suggestions that it knows would violate the constraints of the property shape, for example because `sh:maxCount` has already been reached.

Suggested values can be used with any widget that lets end users choose or enter values. For example, an AutoCompleteEditor (§14.1.1) could list the suggested values before the end user
has entered any search input, and a text field editor (§14.1.15) could offer them as quick choices. These widgets
are only examples; this specification does not limit which widgets may use suggested values.
> **Example:**
>
> ex:Person-nationality
> a sh:PropertyShape ;
> sh:path ex:nationality ;
> sh:class ex:Country ;
> sh:nodeKind sh:IRI ;
> shui:editor shui:AutoCompleteEditor ; shui:suggestedValues ( ex:Netherlands ex:Belgium ex:Germany ) .
>
> A renderer that supports `shui:suggestedValues` could offer `ex:Netherlands`, `ex:Belgium`, and `ex:Germany`, in that order, as quick choices for the nationality of a person,
> while still allowing the end user to search for and select any other instance of `ex:Country`.

### Built-in Widgets

This section enumerates the *built-in* widgets defined in the SHACL UI namespace. Additional
widgets may be defined by the community; see §16 Registries.

For each widget, the conditions under **Accept matcher** are expressed with a `shui:WidgetAcceptMatcher`,
and the conditions under **Score** with a `shui:WidgetScore`.

#### Editors

The following subsections enumerate the currently built-in instances of `shui:Editor` from the
SHACL UI namespace.

##### shui:AutoCompleteEditor

**Accept matcher:** Offered only if there is no value or the value is an IRI.

**Score:**

- `20` if the property has `shui:searchQuery`.
- `10` if the property has a `sh:nodeKind sh:IRI` and a `sh:class` constraint.

**Rendering:** An auto-complete field to enter the label of instances of the class specified for the property.
For example, if the `sh:class` of the property is `ex:Country` and the user starts
typing "Nig", then "Niger" and "Nigeria" would show up as possible choices.

![Example of a rendered AutoCompleteEditor](https://w3c.github.io/data-shapes/shacl12-ui/images/editors/AutoCompleteEditor.png)

```
ex:Person-bornIn
	a sh:PropertyShape ;
	sh:path ex:bornIn ;
	sh:class ex:Country ;
	...
```

Implementations may want to also support the combination of `sh:class` with `sh:node`
constraints to further narrow the set of valid values.
In this case, the component would filter out any instances of the class that do not conform to the specified node shape.
In the following example, the auto-complete would only show countries that have `true` as their value
for `ex:sovereign`.

```
ex:Person-bornIn
	a sh:PropertyShape ;
	sh:path ex:bornIn ;
	sh:class ex:Country ;
	sh:node [
		sh:property [
			sh:path ex:sovereign ;
			sh:hasValue true ;
		]
	] ; ...
```

##### shui:BlankNodeEditor

**Accept matcher:** Offered only if there is no value or the value is a blank node.

**Score:**

- `1` if the value is a blank node.

**Rendering:** A read-only editor that displays the blank node, similar to §14.2.1 shui:BlankNodeViewer,
yet allows the surrounding user interface to at least provide a delete button.

##### shui:BooleanEditor

**Accept matcher:** Offered only if there is no value or the value is an `xsd:boolean` literal.

**Score:**

- `20` if the value is an `xsd:boolean` literal.
- `10` if the property has a `sh:datatype xsd:boolean` constraint.

**Rendering:** A widget for editing boolean values, typically rendered as a checkbox, toggle switch, or select dropdown
offering true and false, and, where the property is optional, optionally an additional control state
representing the absence of a value.

The exact rendering of the `BooleanEditor` may vary between implementations depending on the complexity and
requirements of the use case. In particular, implementations should carefully distinguish between optional
and required boolean properties: for optional properties, the absence of a value is semantically different
from the value `false`, and an implementation may therefore render a select dropdown with three choices
(e.g., `true`, `false`, and `none`) where `none` represents no value; for required properties, where a value
must always be present, a checkbox or toggle switch may be appropriate. Implementations may choose the most
suitable rendering approach, provided this semantic distinction is preserved.

![Example of a BooleanEditor rendered as select dropdown](https://w3c.github.io/data-shapes/shacl12-ui/images/editors/BooleanSelectEditor.png)

```
ex:Person-married
	a sh:PropertyShape ;
	sh:path ex:married ;
	sh:datatype xsd:boolean ;
	...
```

##### shui:DatePickerEditor

**Accept matcher:** Offered only if there is no value or the value is an `xsd:date` literal.

**Score:**

- `20` if the value is an `xsd:date` literal.
- `10` if the property has a `sh:datatype xsd:date` constraint.

**Rendering:** A calendar-like date picker.

![Example of a rendered DatePickerEditor](https://w3c.github.io/data-shapes/shacl12-ui/images/editors/DatePickerEditor.png)

```
ex:Person-dateOfBirth
	a sh:PropertyShape ;
	sh:path ex:dateOfBirth ;
	sh:datatype xsd:date ;
	...
```

##### shui:DateTimePickerEditor

**Accept matcher:** Offered only if there is no value or the value is an `xsd:dateTime` literal.

**Score:**

- `20` for `xsd:dateTime` literals.
- `10` if the property has a `sh:datatype xsd:dateTime` constraint.

**Rendering:** A calendar-like date picker including a time selector.

![Example of a rendered DateTimePickerEditor](https://w3c.github.io/data-shapes/shacl12-ui/images/editors/DateTimePickerEditor.png)

```
ex:Customer-lastVisitTime
	a sh:PropertyShape ;
	sh:path ex:lastVisitTime ;
	sh:datatype xsd:dateTime ;
	...
```

##### shui:DetailsEditor

**Accept matcher:** Offered only if there is no value or the value is an IRI or a blank node.

**Score:**

- `0` if the value is an IRI or a blank node.

**Rendering:** Typically rendered as a nested form that allows editing the properties of the value node inline within the surrounding form.
The fields of the nested form are determined by the shape that applies to the value node.
This shape may be specified explicitly (e.g., via `sh:node` or other mechanisms that associate a shape with the value),
or implicitly via constraints such as `sh:class`.
Alternatively, nested fields may be defined directly on the surrounding property shape using `sh:property`.

When rendered as a nested form, the implementation recursively evaluates the applicable shape of the value node
and renders its declared property shapes as sub-fields.
Implementations may alternatively render the details in a separate dialog or dedicated view,
provided that the editing semantics remain equivalent.

This editor is particularly useful for blank nodes or tightly coupled resources
that are typically created and edited only in the context of their parent resource.
However, it may also be used for IRIs referencing other resources.

![Example of a rendered DetailsEditor](https://w3c.github.io/data-shapes/shacl12-ui/images/editors/DetailsEditor.png)

```
ex:Product
	a owl:Class ;
	a sh:NodeShape ;
	rdfs:label "Product" ;
	rdfs:subClassOf owl:Thing ;
	sh:property ex:Product-weight .

ex:Product-weight
	a sh:PropertyShape ;
	sh:path ex:weight ;
	shui:editor shui:DetailsEditor ;
	shui:viewer shui:DetailsViewer ;
	sh:description "A blank node with a numeric field and a unit which is one of the QUDT mass units." ;
	sh:maxCount 1 ;
	sh:name "weight" ;
	sh:node ex:ValueWithWeight ;
	sh:nodeKind sh:BlankNode .

ex:ValueWithWeight
	a sh:NodeShape ;
	rdfs:label "Value with weight" ;
	sh:property ex:ValueWithWeight-numericValue ;
	sh:property ex:ValueWithWeight-unit .

ex:ValueWithWeight-numericValue
	a sh:PropertyShape ;
	sh:path ex:numericValue ;
	sh:datatype xsd:decimal ;
	sh:maxCount 1 ;
	sh:minCount 1 ;
	sh:name "numeric value" .

ex:ValueWithWeight-unit
	a sh:PropertyShape ;
	sh:path ex:unit ;
	sh:class <http://qudt.org/schema/qudt/Unit> ;
	sh:maxCount 1 ;
	sh:minCount 1 ;
	sh:name "unit" ;
	sh:node [
		rdfs:label "Permissible values must have quantity kind Mass." ;
		sh:property [
			sh:path <http://qudt.org/schema/qudt/hasQuantityKind> ;
			sh:hasValue <http://qudt.org/vocab/quantitykind/Mass> ;
		] ;
	] .
```

This widget requires that the surrounding property (`ex:weight`, above) declares `sh:nodeKind sh:BlankNode`
and also has a `sh:node` constraint that points at a node shape that declares the properties that shall be editable.

##### shui:EnumSelectEditor

**Accept matcher:** Offered only if the property has a `sh:in` constraint.

**Score:**

- `30` if the property has a `sh:in` constraint.

**Rendering:** A drop-down editor for enum fields (based on the `sh:in` list, in that order).

![Example of a rendered EnumSelectEditor](https://w3c.github.io/data-shapes/shacl12-ui/images/editors/EnumSelectEditor.png)

```
ex:AustralianAddressShape-addressRegion
	a sh:PropertyShape ;
	sh:path schema:addressRegion ;
	sh:in ( "ACT" "NSW" "NT" "QLD" "SA" "TAS" "VIC" "WA" ) ;
	...
```

##### shui:InstancesSelectEditor

**Accept matcher:** Offered only if the property has a `sh:class` constraint and, if there is a value, the value is an IRI.

**Score:**

- `0` if the property has a `sh:class` constraint.

**Rendering:** A drop-down editor for all instances of the target class (based on `sh:class` of the property).
Typically only used for classes that have few instances.

```
ex:Person-homeCountry
	a sh:PropertyShape ;
	sh:path ex:homeCountry ;
	sh:class ex:Country ;
	shui:editor shui:InstancesSelectEditor ;
	...
```

##### shui:IRIEditor

**Accept matcher:** Offered only if there is no value or the value is an IRI.

**Score:**

- `20` if the value is an IRI, and the property has a `sh:nodeKind sh:IRI` and no `sh:class` constraint.
- `10` if the property has a `sh:nodeKind sh:IRI` constraint and no `sh:class` constraint.
- `0` if the value is an IRI.

**Rendering:** An input field to enter the IRI of a resource, e.g., as value of `rdfs:seeAlso` or to enter the URL of an image on the web.

![Example of a rendered IRIEditor](https://w3c.github.io/data-shapes/shacl12-ui/images/editors/IRIEditor.png)

```
ex:Thing-seeAlso
	a sh:PropertyShape ;
	sh:path rdfs:seeAlso ;
	sh:nodeKind sh:IRI ;
	shui:editor shui:IRIEditor ;
	...
```

##### shui:NumberFieldEditor

**Accept matcher:** Offered only if there is no value or the value is an `xsd:decimal`, `xsd:integer`, `xsd:double`, or `xsd:float` literal.

**Score:**

- `20` if the value is an `xsd:decimal`, `xsd:integer`, `xsd:double`, or `xsd:float` literal.
- `10` if the property has a `sh:datatype xsd:decimal`, `xsd:integer`, `xsd:double`, or `xsd:float`
  constraint.

**Rendering:** An input field to enter numeric values. The field should only allow entering valid numeric values according
to the specified datatype. If no `sh:datatype` constraint is specified, `xsd:decimal` is assumed to be the
default numeric datatype.

```
ex:Product-price
    a sh:PropertyShape ;
    sh:path ex:price ;
    sh:datatype xsd:decimal ;
    shui:editor shui:NumberFieldEditor ;
    ...
```

##### shui:RichTextEditor

**Accept matcher:** Offered only if there is no value or the value is an `rdf:HTML` literal.

**Score:**

- `20` if the value is an `rdf:HTML` literal.
- `10` if the property has a `sh:datatype rdf:HTML` constraint.

**Rendering:** A rich text editor to enter the lexical value of a literal and a drop-down to select language.
The selected language is stored in the HTML `lang` attribute of the root node in the HTML DOM tree.

![Example of a rendered RichTextEditor](https://w3c.github.io/data-shapes/shacl12-ui/images/editors/RichTextEditor.png)

```
ex:Concept-definition
	a sh:PropertyShape ;
	sh:path skos:definition ;
	sh:datatype rdf:HTML ;
	...
```

##### shui:SubClassEditor

**Accept matcher:** Offered only if there is no value or the value is an IRI.

**Score:** None. This widget is only selected when a shape pins it.

**Rendering:** This can be an auto-complete widget to select a class, a class hierarchy widget, or a combination thereof.
The permissible values are a given class or its subclasses, defaulting to `rdfs:Resource`.
This is typically used with `sh:rootClass` to allow the user to select a subclass of the given root class.

```
ex:Drug-impactedCell
	a sh:PropertyShape ;
	sh:path ex:impactedCell ;
	sh:rootClass obo:CL_0000000 ;
	shui:editor shui:SubClassEditor ;
	...
```

##### shui:TextAreaEditor

**Accept matcher:** Offered only if the property does not have a `sh:singleLine true` constraint.

**Score:**

- `30` if the value is an `xsd:string` literal and the property has a `sh:singleLine false` constraint.
- `20` if the value is an `xsd:string` literal.
- `5` if the property has `xsd:string` among the permissible datatypes.
- `0` if the property has a `sh:singleLine false` constraint.
- ~~0 otherwise.~~

**Rendering:** A multi-line text area to enter the value of a literal.

![Example of a rendered TextAreaEditor](https://w3c.github.io/data-shapes/shacl12-ui/images/editors/TextAreaEditor.png)

```
ex:Country-description
	a sh:PropertyShape ;
	sh:path ex:description ;
	sh:datatype xsd:string ;
	sh:singleLine false ;
	...
```

##### shui:TextAreaWithLangEditor

**Accept matcher:** Offered only if the property does not have a `sh:singleLine true` constraint.

**Score:**

- `30` if the value is an `rdf:langString` or `rdf:dirLangString` literal and the property has a `sh:singleLine false` constraint.
- `20` if the value is an `rdf:langString` or `rdf:dirLangString` literal.
- `5` if the property has `rdf:langString` or `rdf:dirLangString` among the permissible datatypes.
- `0` if the property has `xsd:string` among the permissible datatypes.

**Rendering:** A multi-line text area to enter the value of a literal and a drop-down to select a language.
For an `rdf:dirLangString` value, it also provides a base-direction selector.

![Example of a rendered TextAreaWithLangEditor](https://w3c.github.io/data-shapes/shacl12-ui/images/editors/TextAreaWithLangEditor.png)

```
ex:Country-description
	a sh:PropertyShape ;
	sh:path ex:description ;
	sh:datatype rdf:langString ;
	sh:singleLine false ;
	...
```

##### shui:TextFieldEditor

**Accept matcher:** Offered only if the property does not have a `sh:singleLine false` constraint.

**Score:**

- `30` if the value is an `xsd:string` literal.
- `10` if the property has `xsd:string` among the permissible datatypes.
- `0` if the property has a custom datatype (not from `xsd` or `rdf` namespaces but for example `geo:wktLiteral`), or if the property has a `sh:nodeKind sh:Literal` constraint.

**Rendering:** An input field to enter the value of a literal, without the ability to change language or datatype.

![Example of a rendered TextFieldEditor](https://w3c.github.io/data-shapes/shacl12-ui/images/editors/TextFieldEditor.png)

```
ex:Country-code
	a sh:PropertyShape ;
	sh:path ex:code ;
	sh:datatype xsd:string ;
	...
```

##### shui:TextFieldWithLangEditor

**Accept matcher:** Offered only if the property does not have a `sh:singleLine false` constraint.

**Score:**

- `30` if the value is an `rdf:langString` or `rdf:dirLangString` literal.
- `10` if the property has `rdf:langString` or `rdf:dirLangString` among the permissible datatypes.
- `1` if the property has `xsd:string` among the permissible datatypes.

**Rendering:** A single-line input field to enter the value of a literal and a drop-down to select language,
which is mandatory unless `xsd:string` is among the permissible datatypes.
For an `rdf:dirLangString` value, it also provides a base-direction selector.

![Example of a rendered TextFieldWithLangEditor](https://w3c.github.io/data-shapes/shacl12-ui/images/editors/TextFieldWithLangEditor.png)

```
ex:Concept-prefLabel
	a sh:PropertyShape ;
	sh:path skos:prefLabel ;
	sh:datatype rdf:langString ;
	...
```

#### Viewers

The following subsections enumerate the currently built-in instances of `shui:Viewer` from the SHACL UI namespace.

##### shui:BlankNodeViewer

**Accept matcher:** Offered only if there is no value or the value is a blank node.

**Score:**

- `1` if the value is a blank node.

**Rendering:** A human-readable label of the blank node.
For example, if the blank node is an OWL restriction, then Manchester Syntax could be used.
If the blank node is a SPIN RDF expression, then a SPARQL string could be produced.
This rendering may include hyperlinks to other resources that can be reached from the blank node.

##### shui:DetailsViewer

**Accept matcher:** Offered only if there is no value or the value is an IRI or a blank node.

**Score:**

- `0` if the value is an IRI or a blank node.

**Rendering:** Displays the details of the value node as a nested, form-like structure within the surrounding view.
The properties shown are determined by the shape that applies to the value node.
This may be specified explicitly (e.g., via `sh:node` or other mechanisms that associate a shape with the value),
inferred via constraints such as `sh:class`,
or defined directly as nested `sh:property` declarations on the property shape.

When rendered as a nested display, the implementation recursively evaluates the applicable shape
and presents its property shapes as structured subsections of the parent form.
Implementations may vary in layout and visual styling,
but the logical grouping and recursive traversal of the applicable shape SHOULD be preserved.

##### shui:HTMLViewer

**Accept matcher:** Offered only if there is no value or the value is an `rdf:HTML` or `xsd:string` literal.

**Score:**

- `20` if the value is an `rdf:HTML` literal.

**Rendering:** The literal parsed into HTML DOM elements.
Hyperlinks in the HTML may get redirected to select resources within the same application.
Also displays the language if the HTML has a `lang` attribute on its root DOM element.

##### shui:HyperlinkViewer

**Accept matcher:** Offered only if there is no value or the value is an `xsd:anyURI` or `xsd:string` literal.

**Score:**

- `20` if the value is an `xsd:anyURI` literal.
- `0` if the value is an `xsd:string` literal.

**Rendering:** A clickable hyperlink to the specified URI/URL.

##### shui:ImageViewer

**Score:**

- `20` if the value is an IRI or a literal that has a case-insensitive recognized image file extension ending such as `.png`, `.jpg`, `.jpeg`, `.gif`, or `.svg`.

**Rendering:** The image at the given URL, using `\<img>` in HTML.

##### shui:IRIViewer

**Accept matcher:** Offered only if there is no value or the value is an IRI.

**Score:**

- `1` if the value is an IRI.

**Rendering:** As a hyperlink to that IRI.
Also includes other ways of interacting with the IRI, such as opening a nested summary display.

##### shui:LabelViewer

**Accept matcher:** Offered only if there is no value or the value is an IRI.

**Score:**

- `10` if the value is an IRI.

**Rendering:** As a hyperlink to that URI based on the display label of the resource.
The display label is typically based on the most suitable `rdfs:label` or
`skos:prefLabel` for the current user, based on their language preferences.
Also includes other ways of interacting with the URI, such as opening a nested summary display.

##### shui:LangStringViewer

**Score:**

- `20` if the value is an `rdf:langString` or `rdf:dirLangString` literal.

**Rendering:** As the text plus a language indicator (flag or language tag).
For an `rdf:dirLangString` value, the base direction is applied to the rendered text and indicated as well.

##### shui:LiteralViewer

**Score:**

- `1` if the value is a literal.

**Rendering:** The lexical form of the value.

##### shui:ValueTableViewer

This is a Multi Viewer.

**Score:** None. This widget is only selected when a shape pins it.

**Rendering:** All values of the property at the focus node are rendered into a single (HTML) table that can be scrolled
and paged independently of the rest of the form.
Each value becomes one row.
The columns of the table are derived from the node shape specified using `sh:node` for the property,
in the order specified using `sh:order`, as defined in §11.4 Grouping, Ordering, and Layout Hints.

![Example of a rendered ValueTableViewer](https://w3c.github.io/data-shapes/shacl12-ui/images/viewers/ValueTableViewer.png)

In this example, we have used a `sh:values` rule to infer the values of the first column.
In this case, the values are simply pointing back to the focus node of each row, using `sh:this`.
Note that `sh:targetClass` is needed to get this inference correctly.

```
skos:Concept
    sh:property ex:Concept-broader-inverse .

ex:Concept-broader-inverse
    a sh:PropertyShape ;
    sh:path [ sh:inversePath skos:broader ] ;
    sh:group skos:HierarchicalRelationships ;
    sh:name "narrower (table)" ;
    shui:viewer shui:ValueTableViewer ;
    sh:node ex:ConceptTableShape .

ex:ConceptTableShape
    a sh:NodeShape ;
    sh:targetClass skos:Concept ;
    rdfs:comment "A node shape defining the columns for a shui:ValueTableViewer." ;
    rdfs:label "Concept table shape" ;
    sh:property ex:ConceptTableShape-self ;
    sh:property ex:ConceptTableShape-type ;
    sh:property ex:ConceptTableShape-altLabel .

ex:ConceptTableShape-self
    a sh:PropertyShape ;
    sh:path ex:self ;
    sh:description "This column is used to render the (narrower) concept itself." ;
    sh:name "narrower concept" ;
    sh:nodeKind sh:IRI ;
    sh:order "0"^^xsd:decimal ;
    sh:values sh:this .

ex:ConceptTableShape-type
    a sh:PropertyShape ;
    sh:path rdf:type ;
    sh:description "The second column shows the type of each value." ;
    sh:name "type" ;
    sh:nodeKind sh:IRI ;
    sh:order "1"^^xsd:decimal .

ex:ConceptTableShape-altLabel
    a sh:PropertyShape ;
    sh:path skos:altLabel ;
    sh:description "The third column shows the alternative labels." ;
    sh:name "alt labels" ;
    sh:datatype ( xsd:string rdf:langString ) ;
    sh:order "2"^^xsd:decimal .
```

### Property Roles

RDF resources commonly use properties to specify labels, descriptions, and other information needed for rendering, which user-interface engines depend on to render structured content.
However, the vocabularies defining these properties vary across domains and communities. To ensure consistent interpretation, property shapes can
be annotated with explicit roles for elements such as labels, descriptions, and other rendering properties.

This section introduces Property Roles for annotating SHACL property shapes, along with several built-in property roles defined in the SHUI namespace.
Property Roles are defined in the SHUI namespace and define the class `shui:PropertyRole` and the property `shui:propertyRole`.

#### Role Annotation

Property roles can be annotated on property shapes by using the `shui:propertyRole` predicate with a property role instance as its value.
SHACL Renderers MAY use such annotations to drive the way specific user-interface elements are displayed.

Several property shapes that apply to the same focus node can be annotated with the same property role.
For roles that render all values, such as `shui:ClassificationRole` (§15.2.3), all of these property shapes contribute values,
and the order in which their values are displayed is left to the implementation.
For roles that render a single value, such as `shui:LabelRole` (§15.2.1), this specification does not define which of these
property shapes takes precedence, and this is left to the implementation.

Implementations can document how they make this choice. A SHACL Renderer can, for example, prefer the property shape of the node shape whose target class is closest to the type of the focus node in the
class hierarchy, so that a shape for `ex:Dog` takes precedence over a shape for `ex:Animal`. For labels, it can also prefer the
property shape whose `sh:path` comes first in `shui:labelPreference` of the §4.5 Global Configuration, which §10.2 Label Resolution already uses.

The example below illustrates a property shape annotated with `shui:LabelRole` (§15.2.1). This informs user-interfaces that the shape's value nodes
represent human-readable labels for resources.
> **Example:**
>
> ex:Label a sh:PropertyShape ;
> sh:path skos:prefLabel ;
> shui:propertyRole shui:LabelRole ;
> .
>
> This example illustrates a property shape annotated with `shui:LabelRole` (§15.2.1).
> This informs user-interfaces that the shape's value nodes represent human-readable labels for resources.

#### Built-in Property Roles

The following sections define the instances of `shui:PropertyRole` in the SHUI namespace. Additional property roles can be defined in other namespaces.

##### shui:LabelRole

The `shui:LabelRole` is used to identify properties whose values serve as human-readable display labels.
Common examples of display label predicates include `rdfs:label`, `skos:prefLabel`, and `schema:name`.

When displaying a resource, SHACL Renderers SHOULD apply Label Resolution to the values of these properties and render a single label.

![Example of a selected resource rendered with its display label instead of its IRI](https://w3c.github.io/data-shapes/shacl12-ui/images/property-roles/label-role.png)

##### shui:DepictionRole

Properties marked with the property role `shui:DepictionRole` provide images that depict the individual resource, such as a photo of a person.
Common examples include `schema:image` and `foaf:depiction`. These depictions SHOULD be distinct for each resource.
Values SHOULD be IRIs or literals with datatype `xsd:anyURI` or `xsd:string` that hold the URL of an image,
with a case-insensitive recognized image file extension ending such as `.png`, `.jpg`, `.jpeg`, `.gif`, or `.svg`.

SHACL Renderers SHOULD render a single depiction for a resource. When multiple values are available, the selection
of the depiction to render is left to the implementation.

Depictions are typically rendered larger than icons and are not constrained to a square box. In contrast to `shui:IconRole` (§15.2.5), a depiction is expected to be specific to the individual resource rather than shared across instances.

![Example of a selected resource rendered with its depiction as a thumbnail next to its label](https://w3c.github.io/data-shapes/shacl12-ui/images/property-roles/label-and-depiction-roles.png)

> **Example:**
>
> ex:PersonImage a sh:PropertyShape ;
> sh:path schema:image ;
> sh:nodeKind sh:IRI ;
> sh:description "An image of the item." ;
> sh:name "image" ;
> shui:propertyRole shui:DepictionRole ;
> .
>
> This example illustrates a property shape directly annotated with `shui:DepictionRole`, indicating that its values are URLs of
> images that depict the resource.

##### shui:ClassificationRole

Properties marked with the property role `shui:ClassificationRole` indicate the kind or group that the resource belongs to.
Common examples of classification predicates include `rdf:type`, `skos:inScheme`, and `schema:category`.
User interfaces commonly render classification values near a resource's label, for example as a type badge.

SHACL Renderers SHOULD render all classification values of a resource.

![Example of classification values rendered as badges next to the label of a selected resource](https://w3c.github.io/data-shapes/shacl12-ui/images/property-roles/classification-role.png)

> **Example:**
>
> ex:PersonType a sh:PropertyShape ;
> sh:path rdf:type ;
> sh:nodeKind sh:IRI ;
> sh:description "The type of the resource." ;
> sh:name "type" ;
> shui:propertyRole shui:ClassificationRole ;
> .
>
> This example illustrates a property shape directly annotated with `shui:ClassificationRole`, indicating that its `rdf:type` values
> classify the resource.
> **Example:**
>
> ex:ConceptScheme a sh:PropertyShape ;
> sh:path skos:inScheme ;
> sh:nodeKind sh:IRI ;
> sh:description "The concept scheme that the concept belongs to." ;
> sh:name "scheme" ;
> shui:propertyRole shui:ClassificationRole ;
> .
>
> This example illustrates a property shape annotated with `shui:ClassificationRole`, indicating that its `skos:inScheme` values classify a SKOS concept by the concept scheme it belongs to.

##### shui:DescriptionRole

Properties marked with the property role `shui:DescriptionRole` provide textual descriptions that typically summarize or introduce the resource.
Common examples include `rdfs:comment`, `skos:definition`, and `schema:description`.
Values SHOULD have datatype `xsd:string`, `rdf:langString`, `rdf:dirLangString`, or `rdf:HTML`.

SHACL Renderers SHOULD render a single description for a resource, selected using §10.1 Language Resolution when multiple language-tagged values are available. When multiple candidate values remain, the selection of the description to render
is left to the implementation.

![Example of a list of countries rendered as cards, each showing a short description below its label](https://w3c.github.io/data-shapes/shacl12-ui/images/property-roles/description-role.png)

> **Example:**
>
> ex:Comment a sh:PropertyShape ;
> sh:path rdfs:comment ;
> sh:name "comments" ;
> sh:description "The comments of this resource, possibly in multiple languages." ;
> sh:datatype ( xsd:string rdf:langString rdf:dirLangString rdf:HTML ) ;
> shui:propertyRole shui:DescriptionRole ;
> .
>
> This example illustrates a property shape directly annotated with `shui:DescriptionRole`, indicating that its values are
> textual descriptions of the resource.

##### shui:IconRole

Properties marked with the property role `shui:IconRole` produce small images that may be displayed next to a resource's label,
for example in the corner of a card or to the left of a label in a tree view. Instances of the same class often share the same icon, which
may be computed using `sh:values` or supplied via `sh:defaultValue`.

Common examples include `schema:logo` and `foaf:logo`. Values SHOULD be IRIs or literals with datatype `xsd:anyURI` or `xsd:string` that hold the URL of an image, with a case-insensitive recognized image file extension ending such as `.png`, `.jpg`, `.jpeg`, `.gif`, or `.svg`.

SHACL Renderers SHOULD render a single icon for a resource.

Icons are typically rendered at small sizes and are often reused across many resources. Scalable formats such as SVG are therefore
usually a good choice. In contrast to `shui:DepictionRole` (§15.2.2), icon values are not expected to be distinct per resource.

![Example of a list of islands, each rendered with a small icon to the left of its label](https://w3c.github.io/data-shapes/shacl12-ui/images/property-roles/icon-role.png)

> **Example:**
>
> ex:IslandShape
> a sh:NodeShape ;
> sh:targetClass ex:Island ;
> sh:property ex:Island-icon .
>
> ex:Island-icon
> a sh:PropertyShape ;
> sh:path ex:islandIcon ;
> sh:name "island icon" ;
> sh:nodeKind sh:IRI ;
> sh:maxCount 1 ;
> sh:defaultValue <https://example.org/icons/island.svg> ;
> shui:propertyRole shui:IconRole ;
> .
>
> This example uses `sh:defaultValue` so that every instance of `ex:Island` without its own `ex:islandIcon` value is represented by the same icon.

#### Definitions

##### shui:PropertyRole Class

The class of roles that a property shape may take with respect to its focus nodes. It is not required, but recommended, that roles
defined in other namespaces subclass `shui:PropertyRole`.

##### shui:propertyRole Property

The property used to annotate property shapes with roles. Its value is an instance of `shui:PropertyRole`.

### Registries

SHACL UI is designed to be extensible. Beyond the §14 Built-in Widgets,
additional widgets may be published in community-maintained *registries* that continue to
evolve after this specification has been published and the Working Group's charter has ended.

#### Community Widget Registry

The [community widget registry](https://github.com/w3c/shacl-resources/tree/main/shacl-ui) collects additional viewers and editors that extend the built-in widgets. It is
hosted in the `shacl-ui/` directory of the [w3c/shacl-resources](https://github.com/w3c/shacl-resources) repository, where it is
documented and maintained independently of this specification. Registered widgets are instances
of the widget classes (§7) defined here, identified in the `shuic` namespace (`http://www.w3.org/ns/shacl-ui-community/`) to keep them separate from the built-in `shui` namespace. Adding a widget requires no change to this specification.

Other extension points, such as §15 Property Roles, may be organized
into registries following the same approach.

### Summary of Syntax Rules from this Specification

### Security Considerations

SHACL UI shares the security considerations of [SHACL Core](https://w3c.github.io/data-shapes/shacl12-core/#security) and, where SPARQL-based features are used, [SHACL-SPARQL](https://w3c.github.io/data-shapes/shacl12-sparql/#security).
The shapes graph, the scoring graph, and the data graph together determine what is rendered, which
widgets are used, and which queries are evaluated, so any of these graphs from an untrusted source,
for example submitted by end users, is a risk in itself.

SHACL UI does not define access control. Not rendering a property does not protect its values; access
has to be enforced in the data layer.

`rdf:HTML` literals, rendered by the HTMLViewer (§14.2.3), the RichTextEditor (§14.1.11), and the `shui:DescriptionRole` (§15.2.4), can inject
scripts or event handlers when inserted as is. IRIs turned into links, for example by the HyperlinkViewer (§14.2.4), can use schemes such as `javascript:`.
Common mitigations are sanitizing HTML, sandboxing, restricting IRI schemes, and a Content Security
Policy [CSP3].

Search input is substituted as escaped string literals and cannot alter the structure of a `shui:searchQuery`. The query itself, and [select expressions](https://w3c.github.io/data-shapes/shacl12-sparql/#SelectExpression), can contain a `SERVICE` clause that sends requests to arbitrary endpoints. Implementations can restrict the
endpoints that may be queried or route requests through a proxy.

Shapes graphs from third parties can be used for denial of service: queries, complex property paths,
node expressions, and recursive forms can cause excessive computation, and search queries may be
evaluated on every keystroke. Implementations can limit this
with timeouts, result limits, and debouncing.

Implementations may support widgets beyond the §14 Built-in Widgets. How such
custom widgets are loaded is up to the implementation, which is responsible for doing so safely, for
example by only loading widgets that are trusted and necessary. Their matchers can also be
computationally heavy and lead to denial of service.

### Privacy Considerations

A SHACL Renderer does not itself collect data about the end user or their interactions, persist
state across sessions, or access device sensors. It displays and edits the data handed to it by the
application. The data graph may contain
personally identifiable information; applications are advised to pass only the data the end user needs
and is allowed to see, and to take applicable regulations such as [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj) into account.

Some features disclose information to third parties:

- A `shui:searchQuery` sends the search input, as it is typed, and the preferred language
  to the endpoint evaluating it and to any endpoint in a `SERVICE` clause.
- The ImageViewer (§14.2.5), the `shui:DepictionRole` (§15.2.2) and `shui:IconRole` (§15.2.5), and rendered HTML may load resources from IRIs in the data graph, revealing
  the end user's IP address and viewing time to whoever controls the IRI. Implementations can load
  such resources only after a user action, or through a proxy.
- Identifiers of new resources derived from user input, such as a name, can expose personal information
  even after that input has changed.

This specification does not require revealing the use of assistive technology.

### Internationalization Considerations

TODO

### Summary of SHACL Core Syntax to SHACL UI Index

This section enumerates the SHACL Core syntax elements and links to their corresponding SHACL UI representations.

|                                               | Section used                                                                                                |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Shapes                                        | |
| sh:NodeShape                                  |                                                                                                             |
| sh:PropertyShape                              |                                                                                                             |
| Constraint Components                         | |
| Value Type Constraint Components              | |
| sh:class                                      |                                                                                                             |
| sh:datatype                                   |                                                                                                             |
| sh:nodeKind                                   |                                                                                                             |
| Cardinality Constraint Components             | |
| sh:minCount                                   |                                                                                                             |
| sh:maxCount                                   |                                                                                                             |
| Value Range Constraint Components             | |
| sh:minExclusive                               |                                                                                                             |
| sh:minInclusive                               |                                                                                                             |
| sh:maxExclusive                               |                                                                                                             |
| sh:maxInclusive                               |                                                                                                             |
| String-based Constraint Components            | |
| sh:minLength                                  |                                                                                                             |
| sh:maxLength                                  |                                                                                                             |
| sh:pattern                                    |                                                                                                             |
| sh:singleLine                                 |                                                                                                             |
| sh:languageIn                                 |                                                                                                             |
| sh:uniqueLang                                 |                                                                                                             |
| List Constraint Components                    | |
| sh:memberShape                                |                                                                                                             |
| sh:minListLength                              |                                                                                                             |
| sh:maxListLength                              |                                                                                                             |
| sh:uniqueMembers                              |                                                                                                             |
| Property Pair Constraint Components           | |
| sh:equals                                     |                                                                                                             |
| sh:disjoint                                   |                                                                                                             |
| sh:subsetOf                                   |                                                                                                             |
| sh:lessThan                                   |                                                                                                             |
| sh:lessThanOrEquals                           |                                                                                                             |
| Logical Constraint Components                 | |
| sh:not                                        |                                                                                                             |
| sh:and                                        |                                                                                                             |
| sh:or                                         |                                                                                                             |
| sh:xone                                       |                                                                                                             |
| Shape-based Constraint Components             | |
| sh:node                                       |                                                                                                             |
| sh:property                                   |                                                                                                             |
| sh:someValue                                  |                                                                                                             |
| sh:qualifiedValueShape                        |                                                                                                             |
| sh:qualifiedMinCount                          |                                                                                                             |
| sh:qualifiedMaxCount                          |                                                                                                             |
| sh:reifierShape                               |                                                                                                             |
| sh:reificationRequired                        |                                                                                                             |
| Other Constraint Components                   | |
| sh:closed                                     |                                                                                                             |
| sh:ignoredProperties                          |                                                                                                             |
| sh:hasValue                                   |                                                                                                             |
| sh:in                                         |                                                                                                             |
| sh:rootClass                                  |                                                                                                             |
| Non-Validating Property Shape Characteristics | |
| sh:order                                      | §11.4 Grouping, Ordering, and Layout Hints |
| sh:group                                      | §11.4 Grouping, Ordering, and Layout Hints |
| sh:PropertyGroup                              | §11.4 Grouping, Ordering, and Layout Hints |
