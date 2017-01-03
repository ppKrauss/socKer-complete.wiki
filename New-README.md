A complete "social kernel" database and back-end, to be implemented with with relational-JSON persistence (with [PostgreSQL 9.6+](https://www.postgresql.org/docs/current/static/functions-json.html)) and some "Agile Framework" (as Django, Spring, CakePHP, etc.); based on **[socKer-simple](https://github.com/ppKrauss/socKer-simple)**.

-----

It is a model to be used as core at any  [CRM](https://en.wikipedia.org/wiki/Customer_relationship_management)-like system... With precise information and a [RDF semantic](https://en.wikipedia.org/wiki/Resource_Description_Framework). The basic entities are defined in [SchemaOrg](https://schema.org/):

* **_Agent_**: a generalization of [sc:Person](https://schema.org/Person), [sc:Organization](https://schema.org/Organization), [foaf:Group](http://xmlns.com/foaf/spec/#term_Group), and others, as  [foaf:Agent](http://xmlns.com/foaf/spec/#term_Agent) definition. <br>The specializations (eg. Person) can be implicit in a attribute, or explicit when implementing some relevant relation in the system.  

* **_ContactThing_**: a generic [sc:Thing](https://schema.org/Thing) that can be a [sc:Place](https://schema.org/Place) (its [sc:PostalAddress](https://schema.org/PostalAddress)), a [wd:telecommunication](https://www.wikidata.org/wiki/Q418) device (its eletronic address like telephone number or e-mail string), or other. All _ContactThing_ have an standard address (an [wd:URI](https://www.wikidata.org/wiki/Q61694))  and (optional to informe) an [wd:owner](https://www.wikidata.org/wiki/Q16869121).

* **_ContactPoint_**: a [sc:ContactPoint](https://schema.org/ContactPoint), linking _Agent_ with _ContactThing_.

* **_AgentsRelation_**: an *Agent-Agent* relationship, to hold stable and usual metadata about any kind of relations (Person-Organization, Person-Person, etc.). 

The main enhances about previous didactic [socKer-simple](https://github.com/ppKrauss/socKer-simple)  are:

* generalization of _ContactPoint_, for postal adress and others.
* add agent-agent relationships (_AgentsRelation_) that enhance the informations of the catalogue. 
* add secondary relations: _AgentsRelation_'s _ContanctPoint_ for special cases (eg. [foaf:workplaceHomepage](http://xmlns.com/foaf/spec/#term_workplaceHomepage) as a _TelecomPoint_ of a Person-Organization relation); Place-ContactPoint relations as [ch:areaServed](https://schema.org/areaServed) (or [sc:validIn](https://schema.org/validIn), [sc:geographicArea](https://schema.org/geographicArea), etc.), extended for Place-Place relations (eg. [sc:containedInPlace](https://schema.org/containedInPlace)).

## The model

[![](https://yuml.me/381b3cf8)](https://yuml.me/381b3cf8)

LEGEND: _isa_ and _ispart_ in the class-inheritances denotes "is a" and "is part of" forms. A digit after it, as "isa2", is a label for group the childs. The indications "dj" and "ov" in a group, as "isa1dj" indicates that childs are disjoint or overlaped sets. Similarly "of" in cardinality is a label for "participation group", and can be "of1", "of2", "of1dj", "of1ov", etc.


See [build1.sql](src/build1.sql) 

## Examples and use
Some illustration...

### Agents

...

### ContactPoints
...

### Agent-Agent relationships 
Modeled as _AgentsRelation_ class:

Relation type | *rule* examples (of SchemaOrg)
------------ | -------------
Organization-Organization      | [subOrganization](https://schema.org/subOrganization), [LocalBusiness](https://schema.org/LocalBusiness), [sponsor](https://schema.org/sponsor), ...
Organization-Person   | [founder](https://schema.org/founder), [employee](https://schema.org/employee), [sponsor](https://schema.org/sponsor), [affiliation](https://schema.org/affiliation), ...
Person-Person | [children](https://schema.org/children), ...
Agent-Agent | [follows](https://schema.org/follows), ...

## Objective
To develop a simple framework for

 * Stable and curated data. 
 
 * [Digital preservation](https://en.wikipedia.org/wiki/Digital_preservation) of original data (like [LOCKSS](https://en.wikipedia.org/wiki/LOCKSS)) and subsequent data processing (like *git commit* or [Mediawiki's page history](https://en.wikipedia.org/wiki/Help:Page_history)).

 * Complete mappeding:  [Object-Relational mapping](https://en.wikipedia.org/wiki/Object-relational_mapping) and [semantic mapping](https://en.wikipedia.org/wiki/Ontology_alignment). 

 * Back-end and "data in bulk", not for end users.

Incrementally,  implementing this model

