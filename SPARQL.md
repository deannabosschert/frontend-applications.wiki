# Query's
Hieronder de queries behorende bij het huidige concept en concept_v1.

## Huidig concept
### Fotografiecollectie Indonesië.
Binnen de componenten wordt deze query opgedeeld naar de inhoud (foto's/dia's/negatieven/kleurbeelden)

 ```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
           PREFIX dc: <http://purl.org/dc/elements/1.1/>
           PREFIX dct: <http://purl.org/dc/terms/>
           PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
           PREFIX edm: <http://www.europeana.eu/schemas/edm/>
           PREFIX foaf: <http://xmlns.com/foaf/0.1/>


           SELECT ?cho ?title ?location ?type ?img
           WHERE {
          	<https://hdl.handle.net/20.500.11840/termmaster7745> skos:narrower* ?place .
          	?place skos:prefLabel ?location .
       	    VALUES ?type { "Foto" "foto" "Negatief" "negatief" "Glasnegatief" "glasnegatief" "Dia" "dia" "Kleurendia" "kleurendia" "Lichtbeeld" "lichtbeeld"}
          	?cho dct:spatial ?place ;
            dc:type ?type ;
            dc:title ?title .
            ?cho edm:isShownBy ?img .
          	FILTER langMatches(lang(?title), "ned")
          }
            LIMIT 30
```
           



## Query van origineel concept (v1)
De woorden 'zwart' en 'wit' heb ik na te veel hits, uiteindelijk uit de query gelaten. 
### Query voor de 50 woorden in titel

```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
PREFIX dc: <http://purl.org/dc/elements/1.1/> 
PREFIX dct: <http://purl.org/dc/terms/> 
PREFIX skos: <http://www.w3.org/2004/02/skos/core#> 
PREFIX edm: <http://www.europeana.eu/schemas/edm/> 
PREFIX foaf: <http://xmlns.com/foaf/0.1/> 
SELECT * WHERE { 
 ?cho dc:title ?title . 
 OPTIONAL { ?cho dc:description ?desc .} 
 FILTER (CONTAINS (?title, "Aboriginal") OR
         CONTAINS (?title, "Afkomst") OR
         CONTAINS (?desc, "Allochtoon") OR
         CONTAINS (?title, "Barbaar") OR
   		 CONTAINS (?title, "Bediende") OR
         CONTAINS (?title, "Berber") OR
   		 CONTAINS (?title, "Blank") OR
         CONTAINS (?title, "Bombay") OR
   		 CONTAINS (?title, "Bosneger") OR
         CONTAINS (?title, "Derde Wereld") OR
   		 CONTAINS (?title, "Dwerg") OR
         CONTAINS (?title, "Eskimo") OR
   		 CONTAINS (?title, "Etniciteit") OR
         CONTAINS (?title, "Exotisch") OR
   		 CONTAINS (?title, "Gay") OR
         CONTAINS (?title, "Gekleurd") OR
   		 CONTAINS (?title, "Halfbloed") OR
         CONTAINS (?title, "Handicap") OR
   		 CONTAINS (?title, "Hermafrodiet") OR
         CONTAINS (?title, "Homo") OR
   		 CONTAINS (?title, "Hottentot") OR
         CONTAINS (?title, "Inboorling") OR
   		 CONTAINS (?title, "Indiaan") OR
         CONTAINS (?title, "Indisch") OR
   		 CONTAINS (?title, "Indo") OR
         CONTAINS (?title, "Inheems") OR
   		 CONTAINS (?title, "Inlander") OR
         CONTAINS (?title, "Islamiet") OR
   		 CONTAINS (?title, "Jappenkampen") OR
         CONTAINS (?title, "Kaffer") OR
   		 CONTAINS (?title, "Kaukasisch") OR
         CONTAINS (?title, "Koelie") OR
   		 CONTAINS (?title, "Koppensneller") OR
         CONTAINS (?title, "Marron") OR
   		 CONTAINS (?title, "Medicijnman") OR
         CONTAINS (?title, "Mohammedaan") OR
   		 CONTAINS (?title, "Mongool") OR
         CONTAINS (?title, "Moor") OR
   		 CONTAINS (?title, "Mulat") OR
         CONTAINS (?title, "Neger") OR
   		 CONTAINS (?title, "Ontdekken") OR
         CONTAINS (?title, "Oriëntaals") OR
         CONTAINS (?title, "Oriëntaal") OR
   		 CONTAINS (?title, "Politionele actie") OR
         CONTAINS (?title, "Primitief") OR
   		 CONTAINS (?title, "Pygmee") OR
         CONTAINS (?title, "Queer") OR
   		 CONTAINS (?title, "Ras") OR
         CONTAINS (?title, "Roots") OR
   		 CONTAINS (?title, "Slaaf") OR
         CONTAINS (?title, "Stam") OR
   		 CONTAINS (?title, "Traditioneel") OR
       	 CONTAINS (?title, "Trans") OR
         CONTAINS (?title, "Westers") OR
   		 CONTAINS (?title, "Wit") OR
         CONTAINS (?title, "Zigeuner") OR
   		 CONTAINS (?title, "Zwart")
 )
}
```

### Query voor de 50 woorden in description

```PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
PREFIX dc: <http://purl.org/dc/elements/1.1/> 
PREFIX dct: <http://purl.org/dc/terms/> 
PREFIX skos: <http://www.w3.org/2004/02/skos/core#> 
PREFIX edm: <http://www.europeana.eu/schemas/edm/> 
PREFIX foaf: <http://xmlns.com/foaf/0.1/> 
SELECT * WHERE { 
 ?cho dc:title ?desc . 
 OPTIONAL { ?cho dc:description ?desc .} 
 FILTER (CONTAINS (?desc, "Aboriginal") OR
         CONTAINS (?desc, "Afkomst") OR
         CONTAINS (?desc, "Allochtoon") OR
         CONTAINS (?desc, "Barbaar") OR
   	 CONTAINS (?desc, "Bediende") OR
         CONTAINS (?desc, "Berber") OR
   	 CONTAINS (?desc, "Blank") OR
         CONTAINS (?desc, "Bombay") OR
   	 CONTAINS (?desc, "Bosneger") OR
         CONTAINS (?desc, "Derde Wereld") OR
   	 CONTAINS (?desc, "Dwerg") OR
         CONTAINS (?desc, "Eskimo") OR
   	 CONTAINS (?desc, "Etniciteit") OR
         CONTAINS (?desc, "Exotisch") OR
   	 CONTAINS (?desc, "Gay") OR
         CONTAINS (?desc, "Gekleurd") OR
   	 CONTAINS (?desc, "Halfbloed") OR
         CONTAINS (?desc, "Handicap") OR
   	 CONTAINS (?desc, "Hermafrodiet") OR
         CONTAINS (?desc, "Homo") OR
   	 CONTAINS (?desc, "Hottentot") OR
         CONTAINS (?desc, "Inboorling") OR
   	 CONTAINS (?desc, "Indiaan") OR
         CONTAINS (?desc, "Indisch") OR
   	 CONTAINS (?desc, "Indo") OR
         CONTAINS (?desc, "Inheems") OR
   	 CONTAINS (?desc, "Inlander") OR
         CONTAINS (?desc, "Islamiet") OR
   	 CONTAINS (?desc, "Jappenkampen") OR
         CONTAINS (?desc, "Kaffer") OR
   	 CONTAINS (?desc, "Kaukasisch") OR
         CONTAINS (?desc, "Koelie") OR
   	 CONTAINS (?desc, "Koppensneller") OR
         CONTAINS (?desc, "Marron") OR
   	 CONTAINS (?desc, "Medicijnman") OR
         CONTAINS (?desc, "Mohammedaan") OR
   	 CONTAINS (?desc, "Mongool") OR
         CONTAINS (?desc, "Moor") OR
   	 CONTAINS (?desc, "Mulat") OR
         CONTAINS (?desc, "Neger") OR
   	 CONTAINS (?desc, "Ontdekken") OR
         CONTAINS (?desc, "Oriëntaals") OR
         CONTAINS (?desc, "Oriëntaal") OR
   	 CONTAINS (?desc, "Politionele actie") OR
         CONTAINS (?desc, "Primitief") OR
   	 CONTAINS (?desc, "Pygmee") OR
         CONTAINS (?desc, "Queer") OR
   	 CONTAINS (?desc, "Ras") OR
         CONTAINS (?desc, "Roots") OR
   	 CONTAINS (?desc, "Slaaf") OR
         CONTAINS (?desc, "Stam") OR
         CONTAINS (?desc, "Traditioneel") OR
       	 CONTAINS (?desc, "Trans") OR
         CONTAINS (?desc, "Westers") OR
         CONTAINS (?desc, "Zigeuner")
 )
}
```