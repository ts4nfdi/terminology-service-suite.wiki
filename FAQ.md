**Note:** This FAQ is not a comprehensive dictionary but a starting point to explore key terms and concepts related to terminology services and ontologies. It also serves as a practical guide on how to use terminology services and what kind of information can be retrieved. This is a work in progress and will evolve throughout the project as needs and understanding grow.

**General questions**  
* [What is the difference between vocabulary, terminology and ontology?](#what-is-the-difference-between-vocabulary-terminology-and-ontology)
* [What’s the difference between a terminology framework (like OLS or SKOSMOS) and a terminology service (like TIB terminology service or ZB MED terminology service)?](#whats-the-difference-between-a-terminology-framework-like-ols-or-skosmos-and-a-terminology-service-like-tib-terminology-service-or-zb-med-terminology-service)
* [What’s the difference between terminology frameworks like OLS, SKOSMOS, and OntoPortal?](#whats-the-difference-between-terminology-frameworks-like-ols-skosmos-and-ontoportal)
* [What’s the difference between OWL and SKOS?](#whats-the-difference-between-owl-and-skos)

**Accessing ontology information**  
* [How can we display additional information about an ontology?](#how-can-we-display-additional-information-about-an-ontology)
* [What if a concept appears in more than one ontology? How do we know the "original" one?](#what-if-a-concept-appears-in-more-than-one-ontology-how-do-we-know-the-original-one)
* [Can we identify the defining ontology directly from the concept IRI?](#can-we-identify-the-defining-ontology-directly-from-the-concept-iri)
* [Can we link to the terminology UI directly from a concept or ontology?](#can-we-link-to-the-terminology-ui-directly-from-a-concept-or-ontology)
* [How can we find the corresponding landing page for the ontology?](#how-can-we-find-the-corresponding-landing-page-for-the-ontology)
* [Why doesn't the API directly link to the UI of the ontology?](#why-doesnt-the-api-directly-link-to-the-ui-of-the-ontology)
* [Are ontologies always accessible via the frontend if they exist in the corresponding backend?](#are-ontologies-always-accessible-via-the-frontend-if-they-exist-in-the-corresponding-backend)
* [How can we present more detailed metadata about an ontology?](#how-can-we-present-more-detailed-metadata-about-an-ontology)



#### What is the difference between vocabulary, terminology and ontology?

There are different definitions for each of these terms, but a simple description would be
Vocabulary: A list of terms, often with definitions.
Terminology: A specialised vocabulary used in a particular domain.
Ontology: A structured representation of concepts and their relationships - it goes beyond terms to model meaning, hierarchy and logic.
Thesaurus: A vocabulary of synonyms and broader/narrower term relationships.
Taxonomy: A hierarchical classification (like a tree)
Knowledge graph: A network of entities and relationships, often based on ontologies.

The term terminology is widely used and often also represents ontologies and other forms of vocabularies used in terminology services.


#### What’s the difference between a terminology framework (like OLS or SKOSMOS) and a terminology service (like TIB terminology service or ZB MED terminology service)?

A terminology framework is the underlying software for managing and providing access to ontologies. A terminology service is a specific implementation of such a framework by an institution, offering access to selected vocabularies through a customized interface and API.

#### What’s the difference between terminology frameworks like OLS, SKOSMOS, and OntoPortal?

The main differences lie in technology, supported formats, and use cases:
OLS (Ontology Lookup Service): Focused on OWL ontologies; widely used in life sciences.  
SKOSMOS: Designed for SKOS vocabularies; used in libraries, cultural heritage, and multilingual contexts.  
OntoPortal: Supports multiple formats (OWL, SKOS); suited for federated ontology portals like BioPortal.  

#### What’s the difference between OWL and SKOS?

OWL (Web Ontology Language): Used for complex ontologies with rich semantics, logic, and reasoning capabilities.  
SKOS (Simple Knowledge Organization System): Used for simpler structures like thesauri, taxonomies, or classification schemes — focused on labeling and hierarchical relations.

#### How can we display additional information about an ontology?
Use the `/api/ontologies/{ontology_id}` endpoint or the OntologyInfoWidget to retrieve metadata like homepage, publisher, and license.

#### What if a concept appears in more than one ontology? How do we know the "original" one?
In some cases, you can use the `is_defining_ontology=true` flag via the `/api/terms` endpoint. However:
- This info may not be present for all concepts.
- It’s not guaranteed that the defining ontology is available in the current backend.
- The best practice is to use the ontology that the term is listed under, not necessarily the one that originally defined it.

#### Can we identify the defining ontology directly from the concept IRI?
No, the defining ontology isn't directly linked to the IRI in the API. You can try checking via `/api/terms` and look for the is_defining_ontology property, but this is not always reliable.

#### Can we link to the terminology UI directly from a concept or ontology?

#### How can we find the corresponding landing page for the ontology?
The API does not directly provide a link to the UI. However, if the ontology exists in the corresponding UI backend, you can construct the URL manually. Example for the TIB Terminology Service and the terminology UBERON: `https://terminology.tib.eu/ts/ontologies/uberon?lang=en`

#### Why doesn't the API directly link to the UI of the ontology?
Because the backend and UI are separate systems. The API provides data, but not UI-related URLs. You'll need to handle this manually. We're working on a solution: https://github.com/ts4nfdi/terminology-service-suite/issues/248 

#### Are ontologies always accessible via the frontend if they exist in the corresponding backend?
Yes, this is true for the OLS based systems TIB Terminology Service, NFDI4Health Terminology Service and EBI Terminology Service. As long as the ontology is available in the backend, its landing page can be accessed at the frontend using the structured URL format above.

#### How can we present more detailed metadata about an ontology?
Use the OntologyInfoWidget. It can fetch data from the API (e.g., homepage, license, publisher):
Example: https://api.terminology.tib.eu/api/ontologies/uberon
