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

Voor het eerste concept zijn we aan de slag gegaan met onze routeplanner. Wij kregen als opdracht om een live routeplanner te maken voor Amsterdam, voor inwoners van Amsterdam om de toegankelijkheid te verbeteren voor mensen met een lichamelijke beperking. We begonnen met een live routeplanner.

![1e-concept](https://github.com/user-attachments/assets/c06219d7-a273-4601-bc73-1795630f222f)

### Features in concept 1

Wat hier belangrijk was, is dat we een vertreklocatie en een bestemmingslocatie hadden, zodat de gebruiker de live routeplanner kon gebruiken. De gebruiker kon kiezen welke beperking hij of zij had. Daarna komt de gebruiker op de detailpagina en ziet de live route op een kaart, met daaronder de route van de locatie uitgeschreven of weergegeven op de kaart.

![1e-concept-vanaf-naar-feature](https://github.com/user-attachments/assets/83ab07bc-e357-4b7a-b527-72634304d152)
![1e-route-text-feature](https://github.com/user-attachments/assets/fe36495b-34d4-4e08-94fe-f481bfd88390)

---

### Concept 2

Na het uitleggen van ons concept hadden we een meeting met de opdrachtgever, en dat bleek eigenlijk niet het plan te zijn. Ze wilden dat we meer richting de atlasopdracht gingen. Dus dit moesten we nu bijstellen. Sommige dingen van onze website konden we houden, maar de "live" functie moest eruit. De kaart konden we wel houden. We hoefden geen live route meer te maken, maar een website waar je een locatie kunt zoeken en daar alle toegankelijkheidsinformatie van die locatie kunt zien.

![2e-concept](https://github.com/user-attachments/assets/1409551f-7fcb-45ce-8583-b5059d67d795)

### Features in concept 2

Wat we tot nu toe hadden toegevoegd voor onze atlasversie: de afstandsindicator, de toegankelijkheidsdot en het toegankelijkheidslabel met het percentage van hoe toegankelijk de locatie is voor de gebruiker. Daarvoor gebruikten we de kleuren rood, oranje en groen. Groen voor boven de 60% toegankelijk, rood onder de 30%, en 40–50% is oranje.

![2e-locationcard-feature](https://github.com/user-attachments/assets/aba3d0a1-98e7-4ea0-9088-14575e20a87a)

Ook hebben we op de homepagina de opties om te kiezen voor filters, dus voor welke beperking je hebt bijvoorbeeld rollator of visueel. Ook kun je kiezen tussen een lijstweergave of de kaartweergave.

![2e-display filter-feature](https://github.com/user-attachments/assets/24f83bc0-54b4-4cd7-81f8-985c04e8d148)

Op de detailpagina tonen we duidelijk de locatie van de gebruiker. Daarbij willen we de kaart tonen met een pin waar de locatie precies staat, en de toegankelijkheidsdetails, zoals of er een lift aanwezig is of een rolstoeltoilet. Praktische informatie is ook belangrijk, zoals een telefoonnummer en openingstijden.

![2e-detailpage-feature](https://github.com/user-attachments/assets/4e07c2b2-07e8-450d-9537-005b568d688f)

---

### Concept 3

Bij het laatste concept kregen we wat feedback. Namelijk dat de badges en de dots niet van toepassing zijn het is eigenlijk onnodige en onbetrouwbare informatie, want een locatie kan voor iemand met een rolstoel beter toegankelijk zijn dan voor iemand die blind is. De percentages zijn dan niet relevant voor de juiste persoon. Dat is een lastig probleem om op te lossen als je niet weet voor wie je het toont.

Sanne kwam met een oplossing: wat als je icoontjes gebruikt om te laten zien voor welke beperkingen de locatie toegankelijk is? Stel je selecteert rolstoelgebruiker als beperking dan filtert hij op rolstoelgebruikers, maar je ziet ook dat de locatie bijvoorbeeld toegankelijk is voor iemand die blind is.

Ook moesten we ons meer focussen op responsiveness, wat we hebben weten op te lossen. Daarnaast vroeg de opdrachtgever om een soort onboarding (een profiel) aan het begin, zodat je je beperking al kunt invullen en dit wordt opgeslagen als local storage. Zo hoeft de gebruiker niet elke keer opnieuw in te vullen wat zijn of haar beperking is.

![3e-concept](https://github.com/user-attachments/assets/5e9a4c0b-660d-4e9a-b3ae-187b22a3a92a)

### Features in concept 3

We hebben veel nieuwe features toegevoegd. De icoontjes zijn toegevoegd in kleuren die bij de beperkingen horen. Een print, bel en deeloptie voor de locatie zijn toegevoegd voor de gebruikers. We hebben de locatie-informatie uitgebreid met bekende en onbekende informatie de onbekende informatie wordt grijs weergegeven als "disabled". Ook wilde de opdrachtgever categorieën en subcategorieën toevoegen, wat we hebben gedaan.

![3e-bel:deel-feature](https://github.com/user-attachments/assets/de7fe8de-dd07-41b4-b3b9-2fde3f8165d3)
![3e-locationcard-feature](https://github.com/user-attachments/assets/ace1baa6-08c0-437f-860a-fa15d22e66ad)
![3e-onbekende-informatie-feature](https://github.com/user-attachments/assets/e435f269-8fd1-400d-bcb8-3a91da691aeb)


### Concept 4

Hier vullen we dingen in zoals de profiel van sela. en de rest wat we aan het doen is 

### Nieuwe features in concept 4

Hier vullen we dingen in zoals de profiel van sela. en de rest wat we aan het doen is 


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

Focus ligt op een toegankelijkheidskaart, niet een routeplanner. Data komt van de gemeente Amsterdam via de API-bank. Dataset heeft gaten maar moet wel zichtbaar zijn.

**Prioriteiten**
- Filteren & weergeven is de hoofdfocus
- Routeplanner is extra, niet de kern
- Gebruikersinput is nice-to-have maar kan onbetrouwbaar zijn

**Contactpersonen**
- Niels — primair aanspreekpunt, vragen via werkmail op vrijdag
- Gizing — CMD-gericht, reageert minder snel
- Sebastiaan Spoor — toegankelijkheidsexpert, test het project tijdens het proces

**Actiepunten**
- [ ] Welke andere filteropties voor fysieke beperkingen kunnen we uitwerken?
- [ ] Hoe verwerken we de kilometerstand zonder routeplanner?
- [ ] Percentages vervangen door icoontjes


### Meeting Gemeente Amsterdam — 22 mei 2026

Percentages voor toegankelijkheid weghalen, icoontjes gebruiken in plaats daarvan. Niet te veel focussen op de aangeleverde data.

**Actiepunten**
- [ ] Screenshot sturen van de detailpagina
- [ ] High contrast mode toevoegen
- [ ] Zoekfunctie uitbreiden met categorieën
- [ ] Percentages weghalen
- [ ] Alleen relevante info tonen per beperking
- [ ] Voorkeursprofiel via local storage
- [ ] Events toevoegen als nice-to-have
- [ ] Animaties toevoegen bij eindproduct


### Meeting Victor — 1 juni 2026

Data mag gefaked worden voor de schoolopdracht. Niet alle toegankelijkheidsfactoren wegen even zwaar. Alle concepten uitwerken voor de designreview. In deze meeting hebben we besproken met het team wat goed gaat, wat beter kan en onze vervolg stappen. Over het algemeen waren we heel erg tevreden met elkaar in hoe het nu gaat. Onze planning is goed en onze afspraken zijn goed afgestemd.
<img width="5120" height="3840" alt="meeting victor 1 junii" src="https://github.com/user-attachments/assets/5ece00e2-5505-496a-8443-a721c772f1e1" />


**Ontbrekende data aanvullen via**
- Bedrijf mailen
- Locatie zelf bezoeken
- Website van de locatie raadplegen

**Actiepunten**
- [ ] Testpersonen regelen
- [ ] Ontbrekende data documenteren in procesboek en designreview


### Meeting Gemeente Amsterdam — 3 juni 2026
Naam idee: TAVI (Toegankelijk Amsterdam Voor Iedereen). Openstreetmap-data mag gebruikt worden mits vermeld wordt dat het onjuist kan zijn. Na onboarding kunnen beperkingsopties verborgen worden, aanpasbaar via profiel. 

**Actiepunten**
- [ ] Testpersonen vinden via social media
- [ ] Filters toevoegen voor categorieën
- [ ] Kilometerstand tonen op detailpagina
- [ ] Responsive maken voor desktop en tablet
- [ ] Icoontjes testen in mockup
- [ ] Zoekfunctie: gezochte letters dikgedrukt in aanbevelingen
- [ ] High contrast mode toevoegen
- [ ] Print- en deeloptie toevoegen
- [ ] Werkende filters implementeren
- [ ] Profiel werkend maken met local storage


### Meeting Victor — 8 juni 2026

"Onbekend" is niet duidelijk genoeg, toon wat de gebruiker kan doen om meer info te krijgen. Documenteer het verzamelen van locatie-informatie goed in het procesboek. Ook deze meeting hadden we het weer over wat goed ging, wat beter kan en onze vervolg stappen. Nogmaals we vinden het super goed gaan. We merken echt dat we een een goed doel voor ogen hebben en dat we echt iets creëren wat goed is. In onze meeting hadden we kort besproken dat het heel even kort mis ging met het mergen. Maar dat hadden we goed opgelost. Op dat vlak gaat het al veel beter. Onze vervolg stappen zijn eigenlijk dingen voor het afronden van de webiste en de "nice to have" toe te voegen wat de opdracht gever wilt. 
<img width="2048" height="1536" alt="meeting-victor-8juni" src="https://github.com/user-attachments/assets/be6f9361-3eb6-4838-91d9-19fb9bec1565" />

**Technische feedback**
- Zoekfunctie server-side afhandelen met Enter-ondersteuning en `q` als parameter
- Gedeelde layout-pagina aanmaken met globale import
- Leaflet importeren vanuit pakket in plaats van CDN

**Designfeedback**
- Gemeente Amsterdam-logo groter maken
- Kaartinteractie fixen bij klikken op locatie
- Toegankelijkheidssectie opsplitsen in "aanwezig" en "niet aanwezig"
- Locatiekaarten compacter maken, grid-optie overwegen

**Actiepunten**
- [ ] Logo vergroten
- [ ] Kaartinteractie fixen
- [ ] Filters tonen op indexpagina vanuit onboarding
- [ ] Navigatie naar locatie toevoegen op kaart
- [ ] Smooth inzoomen bij geolocation
- [ ] Toegankelijkheidssectie opsplitsen op detailpagina
- [ ] Zoekfunctie verbeteren met Enter en server-side rendering
- [ ] Gedeelde layout-pagina aanmaken
- [ ] Telefoonnummer zichtbaar weergeven bij beloptie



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