# Financial Industry Business Ontology (FIBO) at a glance

![Financial Industry Business Ontology (FIBO) overview: Foundations; Business and commerce; Instruments and markets; Lifecycle and data](overview.svg)

Drawn from FIBO 2026 Q3, EDM Council. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Foundations | Agreements and law (182), Agents and organizations (77), Places and dates (562), Accounting and other foundations (1,276) |
| Business and commerce | Business Entities (924), Financial Business and Commerce (9,824) |
| Instruments and markets | Securities (1,218), Derivatives (399), Loans (332), Indices and Indicators (695) |
| Lifecycle and data | Market Data (146), Corporate Actions and Events (146), Business Process (405), ACTUS contract terms (238) |

## Relationships on the map

- Securities → `has currency` → Accounting and other foundations
- Financial Business and Commerce → `is played by` → Business Entities
- Financial Business and Commerce → `involves` → Accounting and other foundations
- Derivatives → `has notional amount` → Accounting and other foundations
- Loans → `refers to` → Accounting and other foundations
- Business Process → `requires` → Securities
- Loans → `has contractual element` → Agreements and law
- Securities → `is legally recorded in` → Business Entities

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
