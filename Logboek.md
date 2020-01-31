# Frontend Applications
## Week 1 (week 42)
### Maandag
* Kickoff; briefing, ronde in Tropenmuseum en gastcollege

### Dinsdag
* Repo instellen, project board aanmaken
* Node.js environment ingesteld met alle nodige files
* Ingelezen op vue en research document gemaakt
* Breakdown van node.js server gemaakt als uitleg

### Woensdag
* Concept uitgewerkt
* Concept-check bij Cindy
* Ingelezen op SPARQL + workshop van Ivo
* vanaf +-15:00 hoofdpijn

### Donderdag
* SPARQL-querys gemaakt
* JSON-file extracted
* Heel veel geslapen

### Vrijdag
* Wiki ingevuld
* Feedbackgesprek
* Nieuwe planning
* Vue.js codecademy tutorial
* Logboek aangemaakt

# VERVOLG
Het is vanaf hier vanwege ziekte niet meer gelukt het consistent bij te houden qua development (er gebeurde ook niet zo veel meer helaas). Ik ben voor de herkansing dan ook from scratch opnieuw begonnen.

Ik heb gekeken naar een korte tutorial op Medium (zie bronnen in readme) en ben hierna direct een geheel nieuwe applicatie gestart volgens het ‘hello world’-principe. Ik leer vrij langzaam en moet/wil eerst alles dmv een soort playground uitzoeken qua hoe alles werkt. 

Vervolgens ben ik ook maar weer gaan werken in branches en ‘duidelijke’ commits; tijdens project Pointer is mij dit erg goed bevallen en het is best fijn om eindelijk (tamelijk) logische workflow te hebben.
Hierna heb ik de applicatie direct automatisch laten deployen op master op Netlify zodat ik mij daar geen zorgen meer om hoefde te maken (en het checkt ook gelijk op conflicten ;) Hierbij heb ik ook gelijk m’n mappenstructuur bepaald; verdeeld in pages en componenten.

Next up; de data inladen. Ik heb eerst de data geprobeerd te extracten vanuit m’n query van mijn eerste concept maar na een volle twee dagen aan drama daarmee, heb ik er toch maar voor gekozen om een ‘standaardquery’ te gebruiken zodat ik verder kon met waar de opdracht daadwerkelijk over gaat: het leren werken met een framework. Ik kan het niet vaak genoeg zeggen maar ik heb echt een **** aan vastlopen op irrelevante dingen. Voortaan stel ik hier dan ook een tijdslimiet voor zodat ik niet koppig blijf hangen omdat ik ‘t maar wil oplossen.

Data inladen middels de loadData-function (gebaseerd op Laurens’ code; thanks!!) ging gelukkig wel vrij snel aangezien ik die al uitvoerig getest had tijdens functional programming. Zelfde geldt voor het cleanen van de data middels m’n prettifyArray-functie (is er tenminste nog _iets_ functional..).

Ik wilde de query heel graag middels een import inladen, maar op een of andere manier pakte ie die file maar niet dus heb ik besloten om dit maar in de component zelf te laten staan. (later heb ik nog 4x geprobeerd het alsnog te doen, maar werkte nog steeds niet). Prioriteiten. Denk dat ik het mss toch maar als een module moet inladen.

Hierna heb ik het eerste component uitgewerkt en een toggle toegevoegd waarmee ik de verschillende categories kan tonen. Deze had ik al alvorens ik met dit nieuwe concept begon, gemaakt (zie studieplan..) en werkte gelukkig prima.

Vervolgens wilde ik routing toevoegen; bleek minder makkelijk te zijn dan ik dacht maar is toch gelukt. Deels dan, want het is niet gelukt om dit op mijn toggle/selectedcomponent toe te passen ondanks dat ik ze als children van “/“ heb toegevoegd nog. Daarom heb ik een ‘info’-pagina gemaakt; zo kon ik het wel toepassen.

Ik heb nog geprobeerd om de categories meer functional te maken maar aangezien het niet lukte om de queries vanuit een apart bestand in te laden, heb ik dit tot aan dat punt maar functional gemaakt. Zodra ik ze wel kan inladen, hoef ik in principe alleen nog maar een `category.vue` te hebben en category=“lichtbeelden” mee te geven zodat alles rendert.

Application of subject matter

Data wordt ingeladen, de manier waarop data wordt weergeven kan veranderd worden middels de toggle. De aangebrachte veranderingen worden niet bij een handmatige reload van de pagina vastgehouden. Telt denkik niet dat technisch gezien data created wordt binnen de created()-hook?

Routing heb ik toegevoegd, maar alleen echt toegepast op de info-pagina. Verder zag ik er geen relevantie in om 't ergens anders ook te doen binnen dit concept.

Understanding

Ik heb m'n code zelfstandig bij elkaar geraapt (helaas, rip vooral voor SPARQL) en er vanaf het begin zo veel mogelijk structuur aan geprobeerd te brengen. Gaandeweg merkte ik steeds weer dat m'n initial structuur natuurlijk gewoon bagger is en ben ik 20 uur bezig met refactoren maar heb ik in ieder genoeg geleerd om te zeggen wát er ruk is en anders moet/kan. Moet natuurlijk gewoon netjes in aparte files zoals ik ook gepland had maar ivm MVP staat het nog op de 'TO DO'. Het fijnste van frameworks (in ieder geval Vue) vind ik zelf dat je de verschillende features veel makkelijker gescheiden kunt houden, ze ook veel gemakkelijker te hergebruiken zijn en dat het je performance natuurlijk upt. Scheelt wel als je niet bij elke input/change een volledige pagina hoeft te herladen.

Quality

Niet geheel verrassend maar mijn code is nou niet bepaald een technisch hoogstandje. Ik probeer tegenwoordig te gaan voor 'eerst focusen op dat het werkt, daarna refactoren' in plaats van extreem lang bezig te zijn met hetzelfde stukje code. Maar afgezien daarvan weet ik tegenwoordig gelukkig wel wanneer ik iets aan het typen ben dat er gewoon lelijk uitziet en veels te omslachtig/uitgebreid is, en hoe ik dit anders wil zien.

Ik heb daarnaast heel hard m'n best gedaan om zelf wat meer gewend te raken aan het gebruik van branches voor elke feature zodat ik minder 20 dingen tegelijk aan t doen ben en de kans significant kleiner is dat ik niet meer weet na welke commit ik m'n project stuk heb gemaakt.

Progress

Ik vind dit een lastige aangezien ik er ten opzichte van vorig jaar al echt superhard op vooruit ben gegaan; ik ben beter in staat om te weten waar ik moet beginnen, hoe ik m'n workflow kan structureren en ik heb überhaupt geleerd op technisch gebied probleemoplossend te leren werken. Helaas is m'n niveau feitelijk gezien niet hetzelfde als een andere vierdejaars en kom ik dan ook op wat 'mindere' momenten in een soort tweestrijd terecht betreft 'of ik dit wel moet doen/kan' maar het blijkt dat 'fake it till u make it' echt wonderen verricht voor m'n capaciteiten en dan gaat het weer dikke prima. Ik probeer dit dan ook vol te blijven houden en op dezelfde voet als de afgelopen paar weken door te gaan; met stijgende lijn. Ik kan nerdy gesprekken nu ook verrassend prima volgen en in meepraten #vindikleuk.

Application of subject matter

Data wordt ingeladen, de manier waarop data wordt weergeven kan veranderd worden middels de toggle. De aangebrachte veranderingen worden niet bij een handmatige reload van de pagina vastgehouden. Telt denkik niet dat technisch gezien data created wordt binnen de created()-hook?

Routing heb ik toegevoegd, maar alleen echt toegepast op de info-pagina. Verder zag ik er geen relevantie in om 't ergens anders ook te doen binnen dit concept.

Understanding

Ik heb m'n code zelfstandig bij elkaar geraapt (helaas, rip vooral voor SPARQL) en er vanaf het begin zo veel mogelijk structuur aan geprobeerd te brengen. Gaandeweg merkte ik steeds weer dat m'n initial structuur natuurlijk gewoon bagger is en ben ik 20 uur bezig met refactoren maar heb ik in ieder genoeg geleerd om te zeggen wát er ruk is en anders moet/kan. Moet natuurlijk gewoon netjes in aparte files zoals ik ook gepland had maar ivm MVP staat het nog op de 'TO DO'. Het fijnste van frameworks (in ieder geval Vue) vind ik zelf dat je de verschillende features veel makkelijker gescheiden kunt houden, ze ook veel gemakkelijker te hergebruiken zijn en dat het je performance natuurlijk upt. Scheelt wel als je niet bij elke input/change een volledige pagina hoeft te herladen.

Quality

Niet geheel verrassend maar mijn code is nou niet bepaald een technisch hoogstandje. Ik probeer tegenwoordig te gaan voor 'eerst focusen op dat het werkt, daarna refactoren' in plaats van extreem lang bezig te zijn met hetzelfde stukje code. Maar afgezien daarvan weet ik tegenwoordig gelukkig wel wanneer ik iets aan het typen ben dat er gewoon lelijk uitziet en veels te omslachtig/uitgebreid is, en hoe ik dit anders wil zien.

Ik heb daarnaast heel hard m'n best gedaan om zelf wat meer gewend te raken aan het gebruik van branches voor elke feature zodat ik minder 20 dingen tegelijk aan t doen ben en de kans significant kleiner is dat ik niet meer weet na welke commit ik m'n project stuk heb gemaakt.

Progress

Ik vind dit een lastige aangezien ik er ten opzichte van vorig jaar al echt superhard op vooruit ben gegaan; ik ben beter in staat om te weten waar ik moet beginnen, hoe ik m'n workflow kan structureren en ik heb überhaupt geleerd op technisch gebied probleemoplossend te leren werken. Helaas is m'n niveau feitelijk gezien niet hetzelfde als een andere vierdejaars en kom ik dan ook op wat 'mindere' momenten in een soort tweestrijd terecht betreft 'of ik dit wel moet doen/kan' maar het blijkt dat 'fake it till u make it' echt wonderen verricht voor m'n capaciteiten en dan gaat het weer dikke prima. Ik probeer dit dan ook vol te blijven houden en op dezelfde voet als de afgelopen paar weken door te gaan; met stijgende lijn. Ik kan nerdy gesprekken nu ook verrassend prima volgen en in meepraten #vindikleuk.
