# Design Rationale
<img width="200" height="auto" alt="gemeente-tavi" src="https://github.com/user-attachments/assets/75140c9f-a65b-48c1-8bc5-44b2f95af7a0" />

**Team:** Sela, Luna Jay, Louise en Xavannah
**Opdrachtgever:** Gemeente Amsterdam
**Coach:** Victor
**Datum:** 18 mei t/m 19 juni 2026

---

## Inhoudsopgave

1. [Debriefing](#1-debriefing)
2. [Probleemdefinitie](#2-probleemdefinitie)
3. [Oplossing](#3-oplossing)
4. [Meetings](#4-meetings)
5. [Ontwerpkeuzes](#5-ontwerpkeuzes)
6. [Testplan](#6-testplan)
7. [Presentaties](#7-presentaties)
8. [Verantwoording van de code](#8-verantwoording-van-de-code)
9. [Bronnen](#9-bronnen)

---

### Inleiding

Dit document beschrijft de ontwerpkeuzes in ons project. De Design Rationale geeft inzicht in onze aanpak, beslissingen en verantwoording van zowel het ontwerp als de technische implementatie.

---

## 1. Debriefing

### Opdrachtgever

Gemeente Amsterdam wil de stad toegankelijker maken voor inwoners met een lichamelijke beperking.

### Aanleiding

Mensen met een beperking weten vaak niet welke plekken in Amsterdam toegankelijk voor hen zijn. Er is geen centraal overzicht waar zij snel en eenvoudig kunnen opzoeken of een locatie aansluit bij hun specifieke behoeften.

### Opdracht

Ontwikkel een online platform waarop mensen met een fysieke beperking kunnen zien welke plekken in de stad toegankelijk zijn, met de mogelijkheid te filteren op hun specifieke beperking.

### Randvoorwaarden

- Voldoen aan WCAG 2.1 niveau AA
- Volgen van de huisstijl van Gemeente Amsterdam
- Platform moet onderhoudbaar zijn

---

## 2. Probleemdefinitie

> *"Hoe kunnen mensen met een beperking snel en eenvoudig ontdekken welke plekken in Amsterdam toegankelijk zijn voor hen?"*

### Deelproblemen

- Er is geen centraal overzicht van toegankelijke locaties in Amsterdam
- Toegankelijkheid verschilt per persoon (visueel, lichamelijk, etc.)
- Informatie over toegankelijkheid is onvolledig en moeilijk te vinden

![Probleemanalyse](images/probleemanalyse.png)

---

## 3. Oplossing

### Concept 1

Voor het eerste concept zijn we aan de slag met onze route planner. Wij kregen als opdracht om een live route planner te maken voor amsterdam voor inwoners van Amsterdam die toegankelijk Heid beter te maken en mensen die meen lichamelijke beperking hebben. We begonnen met een live route planner. 

<img width="851" height="838" alt="1e-concept" src="https://github.com/user-attachments/assets/c06219d7-a273-4601-bc73-1795630f222f" />


### Features in concept 1

Wat hier belangrijk was is dat we een vanaf locatie hadden en een naar bestemming locatie hadden. Zodat de gebruiker de live router planner kon. De gebruiker kon kiezen wat voor beperking hij of zij had. Daarna komt de gebruiker op de detail pagina en ziet de live route in een map, en de text daar onder met de route van de locatie uit geschreven of in de map
<img width="328" height="163" alt="1e-concept-vanaf-naar-feature" src="https://github.com/user-attachments/assets/83ab07bc-e357-4b7a-b527-72634304d152" />
<img width="323" height="313" alt="1e-route-text-feature" src="https://github.com/user-attachments/assets/fe36495b-34d4-4e08-94fe-f481bfd88390" />

### Concept 2

Na ons concept te hebben uitgelegd hebben we een meeting gehad met de opdracht gever en dit was eigenlijk niet het plan. Ze wilde dat we meer richting de atlas opdracht gingen. Dus dit moesten we nu allemaal opschonen. De Sommige dingen van onze website konden we houden, maar de "live" functie moet er uit. Maar de map konden we houden. We hoefde geen live route meer te maken maar een website waar je de locatie kan zoeken en daar alle toegankelijkheid kan zien van die locatie. 
<img width="719" height="701" alt="2e-concept" src="https://github.com/user-attachments/assets/1409551f-7fcb-45ce-8583-b5059d67d795" />

### Features in concept 2

Dingen die we tot nu toe hadden toegevoegd voor onze atlas versie. Was de KM stand, de toeganeklijkheids dot en de de toegangekijkheids label met hoeveel procent hij toeangeklijk is voor de gebruiker. Daarvoor hadden we de kleuren rood oranje en groen. Groen voor boven de 60% toegankelijk en rood onder de 30 en 40 50 is oranje. 
<img width="731" height="355" alt="2e-locationcard-feature" src="https://github.com/user-attachments/assets/aba3d0a1-98e7-4ea0-9088-14575e20a87a" />

Ook hebben we op de home pagina de opties om de kiezen voor de filters dus voor welke beperking je hebt. Dus bijvoorbeeld voor rollator en of visueel en dat kan je dan kiezen. Ook kan je kiezen tussen en lijst weergaven of 
liever op de map wilt kijken. 
<img width="619" height="205" alt="2e-display filter-feature" src="https://github.com/user-attachments/assets/24f83bc0-54b4-4cd7-81f8-985c04e8d148" />

Op de detail pagina hebben we duidelijk de locatie van de gebruiker. Daarbij willen we de map tonen waar het precies staat met een pinnentje en de toegankelijkheid details, bijvoorbeeld of er een lift aanwezig is of een rolstoel toilet. Praktische informatie is ook belangrijk zoals telefoon nummer en openingstijden tijden. 

<img width="313" height="335" alt="2e-detailpage-feature" src="https://github.com/user-attachments/assets/4e07c2b2-07e8-450d-9537-005b568d688f" />

### Concept 3

Op het laatste concept kregen we wat feedback. Namelijk dat dat de badges en de dots niet van toepassing zijn. En dat het eigenlijk een beetje onnodige is in informatie en onbetrouwbaar want het kan voor iemand met een rolstoel kan het beter toegankelijk zijn dan voor iemand die blind is en dan geeft hij de procenten voor aan de persoon die blind is maar iemand met een rolstoel heeft er niks aan. Dus dat is een lastige oplossing om op te lossen als we niet weten hoe. Daarmee zijn we met een oplossing gekomen door Sanne. Wat nou als je de icoontjes gebruikt om daar neer te zetten zodat je kan zien voor welke hij toegankelijk is. Stel je selecteert je beperking als rolstoel gebruiker. Dan filtert hij op rolstoel gebruiker maar dan zie je ook dat hij bijvoorbeeld ook toegankelijk is voor iemand die blind is. Ook moesten we ons meer focussen op responsiveness. Dat hebben we weten te fixen. En ook vroeg onze opdracht gever om een soort onboarding te maken (een soort profiel) voor in het begin zodat je je keuzen van je beperking al kan invullen. zodat hij word opgeslagen in de website als local storage. Dus dan hoeft de gebruiker niet op nieuw elke keer in te vullen wat zijn of haar beperking is.
<img width="11320" height="3208" alt="3e-concept" src="https://github.com/user-attachments/assets/4f6e368b-c550-4811-bb9f-6d979335faad" />


### Features in concept 3

 We hebben veel nieuwe features toegevoegd. Zoals de icoontjes die dus zijn toegevoegd, die hebben we toegevoegd in kleurtjes die bij de beperkingen horen. Een print, Bel en deel optie van de locatie hebben we toegevoegd voor de gebruikers. we hebben de informatie van de locatie toegevoegd in informatie dat we weten en informatie dat onbekend is. Het onbekende informatie hebben we in het grijs "disabled"  Ook wilde de opdracht gever dat we categorien gingen toevoegen, en subcategorieën. Die hebben we ook toegevoegd.
<img width="356" height="202" alt="3e-bel:deel-feature" src="https://github.com/user-attachments/assets/de7fe8de-dd07-41b4-b3b9-2fde3f8165d3" />
<img width="370" height="309" alt="3e-locationcard-feature" src="https://github.com/user-attachments/assets/ace1baa6-08c0-437f-860a-fa15d22e66ad" />

<img width="347" height="332" alt="3e-onbekende-informatie-feature" src="https://github.com/user-attachments/assets/e435f269-8fd1-400d-bcb8-3a91da691aeb" />


### Concept 4

> Nog in te vullen — beschrijf wat er veranderd of verbeterd is t.o.v. concept 3.

![Concept 4](images/concept-4.png)

### Nieuwe features in concept 4

> Nog in te vullen — benoem hier de features die zijn toegevoegd.

### Functionaliteiten

| # | Functionaliteit | Beschrijving |
|---|---|---|
| 1 | Zoekfunctie | Zoeken op adres of locatienaam als vertrek- en aankomstpunt |
| 2 | Toegankelijkheidsprofielen | Instellen van persoonlijke behoeften (rolstoel, rollator, visueel) |
| 3 | Profiel | De gebruikersinformatie wordt opgeslagen nadat deze is ingesteld |
| 4 | Betrouwbare data | De opgehaalde data is correct, actueel en bruikbaar |
| 5 | Huisstijl gemeente | Volgt de visuele identiteit en kernwaarden van Gemeente Amsterdam |

---

## 4. Meetings

### Meeting Niels — 19 mei 2026

> Nog in te vullen — samenvatting en actiepunten.

![Meeting Niels 19 mei](images/meeting-niels-19mei.png)

---

### Meeting Gemeente Amsterdam — 22 mei 2026

> Nog in te vullen — samenvatting en actiepunten.

![Meeting gemeente 22 mei](images/meeting-gemeente-22mei.png)

---

### Meeting Gemeente Amsterdam — 28 mei 2026

> Nog in te vullen — samenvatting en actiepunten.

![Meeting gemeente 28 mei](images/meeting-gemeente-28mei.png)

---

### Meeting Victor — 1 juni 2026

> Nog in te vullen — samenvatting en actiepunten.

![Meeting Victor 1 juni](images/meeting-victor-1juni.png)

---

### Meeting Gemeente Amsterdam — 3 juni 2026

> Nog in te vullen — samenvatting en actiepunten.

![Meeting gemeente 3 juni](images/meeting-gemeente-3juni.png)

---

### Meeting Victor — 8 juni 2026

> Nog in te vullen — samenvatting en actiepunten.

![Meeting Victor 8 juni](images/meeting-victor-8juni.png)

---


## 5. Ontwerpkeuzes

### Kleurgebruik

> Nog in te vullen — beschrijf de gekozen kleuren, hex-codes en waarom deze kleuren zijn gekozen. Houd rekening met hoge contrasten voor de doelgroep (WCAG AA vereist minimaal 4.5:1).

bespreek hier de kleuren rood groen en oranje. 

![Kleurenpalet](images/kleurenpalet.png)

### Typografie

> Nog in te vullen — beschrijf het gekozen lettertype, lettergroottes, regelafstand en waarom deze keuzes toegankelijkheid bevorderen.

![Typografie](images/typografie.png)

### Navigatiestructuur

> Nog in te vullen — beschrijf hoe de navigatie is ingericht met de gebruiker in gedachten. Denk aan tabvolgorde, focus states en duidelijke labels.

![Navigatiestructuur](images/navigatie.png)

### Componenten

> Nog in te vullen — leg uit welke componenten zijn gebruikt, waarom voor deze structuur is gekozen en hoe componenten herbruikbaar zijn ingezet.

![Componenten](images/componenten.png)

---

## 6. Testplan

### Doelstelling

> Invullen Luna

### Testmethode

> Invullen Luna

### Testpersonen

> Invullen Luna

### Resultaten

> Invullen Luna

![Testmoment](images/testmoment.png)

### Conclusies & Iteraties

> Invullen Luna

![Conclusies](images/test-conclusies.png)

---

## 7. Presentaties

### Week 1

> Nog in te vullen — datum, aanwezigen en de kern van de gepresenteerde inzichten.

![Presentatie week 1](images/presentatie-week1.png)

### Terugkoppeling week 1

> Nog in te vullen — feedback en notes.

---

### Week 2

> Nog in te vullen — datum, aanwezigen en de kern van de gepresenteerde inzichten.

![Presentatie week 2](images/presentatie-week2.png)

### Terugkoppeling week 2

> Nog in te vullen — feedback en notes.

---

### Week 3

> Nog in te vullen — datum, aanwezigen en de kern van de gepresenteerde inzichten.

![Presentatie week 3](images/presentatie-week3.png)

### Terugkoppeling week 3

> Nog in te vullen — feedback en notes.

---

## 8. Verantwoording van de code

### Technische keuzes

> Nog in te vullen — beschrijf de gekozen tech stack en de motivatie daarvoor.

### Codestructuur

> Nog in te vullen — hoe is de codebase georganiseerd? Denk aan componenten, services en mappenstructuur.

![Codestructuur](images/codestructuur.png)

### Interessante / complexe onderdelen

> Nog in te vullen — beschrijf technisch uitdagende implementaties zoals de filtering, API-integratie of WCAG-aanpassingen.

![Code voorbeeld](images/code-snippet.png)

---

## 9. Bronnen

- Briefing Gemeente Amsterdam — Toegankelijke Routeplanner
- [Web Content Accessibility Guidelines (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
- [Huisstijl Gemeente Amsterdam](https://www.amsterdam.nl/stijlweb/)
- Aanvullende bronnen nog te melden