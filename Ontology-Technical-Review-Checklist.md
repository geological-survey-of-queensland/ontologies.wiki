## 1. Validate the ontology syntax
1. Validate that the ontology RDF file is in the correct TTL syntax. Using http://ttl.summerofcode.be/  

## 2. Verify that the ontology name is appropriate
1. Verify that the ontology name reflects the ontology content.
2. Use only plain English words. 
3. If the ontology is about GSQ-only concepts, then the name must start with "GSQ",  
  e.g. `GSQ Geological Administrative Features Ontology`.
4. If the vocabulary is about universal concepts, then do not prefix with "GSQ",  
  e.g. `SWEET Geological Features Profile Ontology`.

## 3. Validate the ontology URI
1. Verify that the vocabulary URI is structured like this:  
  'http://' + `namespace` + '/' `ID`  
    * Where `namespace` is the Linked data Working Group Definitional Item namespace, `http://linked.data.gov.au/def/`   
        e.g. `http://linked.data.gov.au/def/geoadminfeatures`  
2. The vocab `ID` within its URI must be:  
    * All lower case ASCII characters - letters and numbers only  
    * No spaces - use hyphens in place of spaces or just no spaces 
  e.g. `geoadminfeatures`  
3. Validate that the ontology URI _does not_ have a trailing slash.  

## 4. Validate the RDF prefix
1. Validate that a RDF prefix is declared for the ontology and is in the format:  
'@prefix ' + `prefix` + ' : ' + '<' + `ontology-URI` + '/> .'  
  e.g. `@prefix geoaf: <http://linked.data.gov.au/def/geoadminfeatures/> .`  
2. Verify that the prefix is letters only and as short as possible (max 8 characters)  
3. The prefix declaration must use the ontology URL with a trailing slash.  

## 5. owl:Ontology metadata
1. The ontology must include one and only one `owl:Ontology` declaration.  
2. The `owl:Ontology` must be described in the form:  
```
<ontology-URI> a owl:Ontology ;
    skos:prefLabel "GSQ Geological Administrative Features Ontology"@en ;
    skos:definition "This ontology describes classes of geospatial feature relevant to the administrative duties of the Geological Survey of Queensland...."@en ;
    dcterms:created "2019-12-04"^^xsd:date ;
    dcterms:modified "2020-01-08"^^xsd:date ;
    dcterms:creator [
        ...
    ] ;
    dcterms:publisher <http://linked.data.gov.au/org/gsq> ;
    sdo:codeRepository <https://github.com/geological-survey-of-queensland/gsq-geoadmin-features-ont> ;

    [additional-properties] 
.
```

3. First line - the ontology URI in '<...>' followed by ` a owl:Ontology ;`
4. Second line - Ontology Title:  
    * The `title` must be of the form:  
  'skos:prefLabel "' + `title` + '"@en ;'  
  e.g. `skos:prefLabel "GSQ Geological Administrative Features Ontology"@en ;`  
    * The `title` must be in *proper* case (every word starts with a capital).  
5. Third line - Definition:  
    * The `definition` must be of the form:  
  'skos:definition "' + `definition` + '"@en ;'  
    * Use plain English to describe the content of the vocabulary. 
    * triple qoutes may be used (''') to allow for line breaks
    * Simple Markdown may be used within descriptions as the documentation tools can turn that into HTML 
6. Fourth line - Created & Modified:  
    * The `dcterms:created` & `dcterms:modified` date must be the date that the vocabulary was created.  
    * The `dcterms:created` & `dcterms:modified` must be of the form:  
  'dcterms:created "' + `date` + '"^^xsd:date .'  
  e.g. dcterms:created "2019-03-06"^^xsd:date .  
    * The date format must be in the form `YYYY-MM-DD`.   
    * Note: You may use a `dateTime` instead of a `date` in the form `YYY-MM-DDTHH:MM:SS^^xsd:dateTime`  
7. `dcterms:creator` & `dcterms:publisher`
    * May be a single URI, e.g. <http://linked.data.gov.au/org/gsq> (GSQ) or <https://orcid.org/0000-0002-8742-7730> (Nicholas Car) 
    * May also be a Blank Node within `[...]`. The `dcterms:publisher` should almost always be GSQ.
    * You may see more info further down in the ontology about the `dcterms:creator` or `dcterms:publisher`
8. Code Reposotory
    * The property `sdo:codeRepository` must be used to indicate the URI of the code repository housing the ontology. As per the example above, this is most likely a GSQ GitHub repository URI
9. Additional properties:
    * Additional properties may be present after the five lines. Allowed properties are:  
    1. `skos:historyNote` - describing the history of the ontology  
    2. `dcterms:source` - describing the source of the ontology  
    3. `dcterms:creator` - identifying the person that created the ontology

## 6. Validate the Class Hierarchy
It is beyond this short checklist to detail all the check sensible for ensuring a good ontology however it's likely that the ontology will present a class hierarchy and domain experts but with limited OWL ontology skills should check that the class hierarchy makes *prima facie* sense to their domain expertise. 

Class hierarchy testing can usually be done quite well by simple asking: "Is each member of a subset also a member of the superset?". For example, if the hierarchy has `<Mammal> rdfs:subClassOf <Animal>`, is every `<Mammal>` truly and `<Animal>` (yes)!

## 7. Validate Class metadata
Ensure that each class in the ontology is documented in a manner similar to the Concepts in a vocabulary, that is with a:

* a class statement
    * either `<...> rdf:type owl:Class ;` or `prefix:ClassName a owl:Class ;` 
    * by convention, Class URIs ID parts start with a capital and use CamelCase, e.g. `.../LithodemicFeature`
* subclass declarations
    * if the class is a subclass of any other (they almost always are), then it should include `<...> rdfs:subClassOf <...> ;`
    * it may be a sub class of multiple other classes
* a name
    * `skos:prefLabel` - and Classes conventionally use *proper* case (all words start with a capital)
* a definition
    * a `skos:definition`, if the class is defined in this ontology, as opposed to being reused from another ontology
    * Aristotelian definitions are best: "A X is a type of Y that is.." e.g., for <Mammal> "A Mammal is an Animal that is characterized by a covering of hair on the skin and, in the female, milk-producing mammary glands for nourishing the young"

e.g. (from the *GSQ Geological Administrative Features Ontology*)

```
geoaf:Block rdf:type owl:Class ;
    rdfs:subClassOf geoaf:AdministrativeFeature ;
    skos:definition "A Block is an administrative division of the State of Queensland that is used for tenure management. A Block is defined as five minutes of latitude by five minutes of longitude. Blocks are grouped by 1:1,000,000 map sheet areas, the names of which provide the containing Blocks with a four letter prefix (e.g. Clermont 1:1,000,000 provides CLER). Each sheet area contains 3456 Blocks, with the Blocks numbered between 1 and 3456 inclusive. A Block is divided into 25 Sub-Blocks."@en ;
    skos:prefLabel "Block" .
```



