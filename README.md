# 🌸 Dog Knowledge Graph & Semantic Data Pipeline

> *A semantic knowledge graph for modeling dogs, breeds, traits, health, training, and lineage — built using OWL, SHACL, RML, and SPARQL.*

---

## 🧠 Overview

This project implements a **complete end-to-end semantic data system** that:
- Models a rich domain using **OWL ontologies**
- Converts structured CSV data into RDF using **RML mappings**
- Validates data integrity using **SHACL**
- Enables expressive querying and reasoning via **SPARQL**
- Interlinks entities with the **Linked Open Data (LOD) cloud**

The result is a **queryable, extensible knowledge graph** that supports reasoning, validation, enrichment, and analytics.

---

## 🐶 Domain Model (Ontology)

The ontology defines structured relationships between:

### Core Entities
- **Dog**
- **Breed**
- **Organization**
- **Country**
- **MedicalHealth**
- **PhysicalTraits**
- **Food**
- **Training**

### Hierarchical Modeling
- Physical traits are organized into subclasses:
  - `Coat`
  - `Size` → `Small`, `Medium`, `Big`
  - `Role` (activity / purpose)

Inheritance ensures that subclasses automatically gain parent semantics without redundant relationships.

---

## 🔗 Relationships & Semantics

### Object Properties
- `hasBreed`, `isBreedOf` (inverse)
- `hasOrigin`
- `recognizedBy`
- `hasHealthIssue`
- `hasTraits`
- `eats`, `hasTrained`
- `ancestorOf`, `descendantOf` (transitive)
- `relatedBreed` (symmetric)

### Datatype Properties
- `hasName` (functional, exactly one)
- `inBreedGroup`
- Trait descriptors and literal attributes

These properties enable both **structural reasoning** and **human-readable metadata**.

---

## 🔐 Logical Constraints (OWL)

The ontology encodes business rules using OWL restrictions, including:
- Every dog **must have exactly one breed**
- Every dog **must have exactly one name**
- Every breed **must be recognized by at least one organization**

OWL enables inference but does **not** validate data correctness — validation is handled separately using SHACL.

---

## ✅ Data Validation with SHACL

SHACL shapes enforce data quality rules at ingestion time:
- Mandatory attributes (e.g. dog name, breed)
- Cardinality constraints
- Type validation for object relationships
- Graceful handling of optional properties

This ensures that incoming RDF data **conforms to the ontology** before being accepted into the graph.

---

## 🔄 Data Ingestion & Mapping (RML)

CSV datasets are transformed into RDF using **RML mappings**:
- One mapping per entity type (`Dog`, `Breed`)
- Deterministic IRI generation using templates
- Join conditions used to merge multiple datasets
- Clear separation of **entities (IRIs)** vs **literals**

This pipeline allows structured data to be **cleanly lifted into a semantic graph**.

---

## 🌍 Linked Open Data Integration

Entities are interlinked with external knowledge bases using `owl:sameAs`, including:
- **DBpedia**
- **Wikidata**

This enables:
- Semantic enrichment
- External validation
- Interoperability with the global LOD cloud

---

## 🔍 Querying & Reasoning (SPARQL)

The knowledge graph supports expressive SPARQL queries such as:
- Dog profiles (name, breed, origin, health)
- Breed analytics by country
- Lineage traversal using transitive properties
- Aggregations and groupings
- External link discovery
- Graph construction using `CONSTRUCT`

Queries support optional data, aggregation, ordering, and reasoning-aware traversal.

---

## 🧩 Architecture Summary

```text
CSV Data
   ↓
RML Mapping
   ↓
RDF Triples
   ↓
OWL Ontology (Semantics & Reasoning)
   ↓
SHACL (Validation)
   ↓
GraphDB
   ↓
SPARQL Queries & Analytics

