# Design Rationale
<img width="200" height="auto" alt="gemeente-tavi" src="https://github.com/user-attachments/assets/75140c9f-a65b-48c1-8bc5-44b2f95af7a0" />

**Team:** Sela, Luna Jay, Louise en Xavannah <br>
**Opdrachtgever:** Gemeente Amsterdam <br>
**Coach:** Victor Zumpolle <br>
**Datum:** 18 mei t/m 19 juni 2026 

---

## Inhoudsopgave

1. [Debriefing](#1-debriefing)
2. [Probleemdefinitie](#2-probleemdefinitie)
3. [Oplossing](#3-oplossing)
4. [Meetings](#4-meetings)
5. [Ontwerpkeuzes](#5-ontwerpkeuzes)
6. [Testplan](#6-testplan)
7. [Verantwoording van de code](#7-verantwoording-van-de-code)
8. [Bronnen](#8-bronnen)

### Inleiding

Dit document beschrijft de ontwerpkeuzes in ons project. De Design Rationale geeft inzicht in onze aanpak, beslissingen en verantwoording van zowel het ontwerp als de technische implementatie.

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

---

## 3. Oplossing

### Concept 1

Voor het eerste concept zijn we aan de slag gegaan met onze routeplanner. Wij kregen als opdracht om een live routeplanner te maken voor Amsterdam, voor inwoners van Amsterdam om de toegankelijkheid te verbeteren voor mensen met een lichamelijke beperking. We begonnen met een live routeplanner.

![1e-concept](https://github.com/user-attachments/assets/c06219d7-a273-4601-bc73-1795630f222f)

### Features in concept 1

Wat hier belangrijk was, is dat we een vertreklocatie en een bestemmingslocatie hadden, zodat de gebruiker de live routeplanner kon gebruiken. De gebruiker kon kiezen welke beperking hij of zij had. Daarna komt de gebruiker op de detailpagina en ziet de live route op een kaart, met daaronder de route van de locatie uitgeschreven of weergegeven op de kaart.

![1e-concept-vanaf-naar-feature](https://github.com/user-attachments/assets/83ab07bc-e357-4b7a-b527-72634304d152)
![1e-route-text-feature](https://github.com/user-attachments/assets/fe36495b-34d4-4e08-94fe-f481bfd88390)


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


### Concept 4 Final design
bij concept 4 is het prototype verder afgewerkt en zijn alle losse onderdelen samengekomen tot één werkend geheel. Dit is het final design van TAVI.

Onboarding met profielopslag
De onboarding is volledig uitgewerkt. De gebruiker vult een naam in en kiest één of meerdere beperkingen uit zes profielkaarten: Rolstoel, Slecht ter been, Slechtziend, Slechthorend, Hidden disability en Prikkels. Deze keuze wordt opgeslagen in de local storage van de browser, zodat de gebruiker bij een volgend bezoek direct herkend wordt. De geselecteerde profielen zijn zichtbaar als gekleurde badges bovenaan de hoofdpagina onder "Jouw gekozen filters".
<img width="1703" height="848" alt="onboarding" src="https://github.com/user-attachments/assets/10cbb381-0f97-447e-858b-db39892859d1" />

Hoofdpagina: split-screen met zoekfunctie
De hoofdpagina toont een split-screen met links de locatielijst en rechts een interactieve kaart. Bovenaan staat een zoekbalk waarmee de gebruiker kan zoeken op naam of adres. Zoekresultaten worden direct gefilterd in de lijst, en de overeenkomende letters in de naam worden rood gemarkeerd. Op de kaart verschijnt een pin op de gevonden locatie, met een popup met naam, adres en een "Bekijk locatie"-link naar de detailpagina.
<img width="1703" height="848" alt="homepage" src="https://github.com/user-attachments/assets/7a8e7d1a-368e-4964-a0f5-8163b19f6616" />

Categorie- en subcategoriefilter
Naast het toegankelijkheidsprofiel kan de gebruiker ook filteren op categorie (zoals "Parkeergarages") en subcatecorie. Beide dropdowns zijn gekoppeld aan de lijst en de kaart.
<img width="485" height="201" alt="categorien" src="https://github.com/user-attachments/assets/73768b67-2ecb-4582-9dcc-8636cda32b3d" />

Detailpagina
De detailpagina toont alle informatie over een locatie. Bovenaan staan de toegankelijkheidsbadges, een belknop met telefoonnummer en een deelknop. Daaronder is de toegankelijkheidsinformatie opgedeeld in drie secties: Beschikbaar (groen), Niet beschikbaar (rood) en Informatie onbekend (grijs). Elke voorziening heeft een bijpassend icoon. Rechts van de informatie staat een kaart die de exacte locatie toont. Onderaan de pagina is een printknop toegevoegd.
<img width="1703" height="848" alt="detailpagina" src="https://github.com/user-attachments/assets/f8e99c31-879a-4811-876a-413a8c2dac7d" />

Profielmenu en weergavemodi
Via de "Hi, [naam]"-knop rechtsboven opent een slide-over paneel. Hierin kan de gebruiker zijn profiel aanpassen zonder de pagina te verlaten. Daarnaast zijn hier twee weergavemodi te vinden: Dark mode (donkere achtergrond) en Hoog contrast (geel-zwart), beide volledig doorgevoerd in de hele applicatie inclusief de detailpagina en het profielmenu. En de labout versie van desktop en mobile
<img width="1728" height="1117" alt="profiel menu" src="https://github.com/user-attachments/assets/dad51215-c3ea-472b-a0fd-de54ebb1f368" />


Zoekfunctie met highlighting
Bij het zoeken op "apotheek" worden de overeenkomende letters direct rood gemarkeerd in zowel de titel als de naam van de locatiekaarten.
<img width="1703" height="848" alt="zoekfunctie-highlight" src="https://github.com/user-attachments/assets/85b24ad0-5c13-498b-8730-3321e09dfa43" />


Responsive / mobiel 
Op mobiel wordt de split-screen vervangen door een Lijst/Map-toggle, zodat de gebruiker kan schakelen tussen de twee weergaven binnen de beperkte schermbreedte.
<img width="370" height="793" alt="detailpage-mobile" src="https://github.com/user-attachments/assets/4fa26435-df7a-4bde-b449-2411f836fcd1" />
<img width="370" height="793" alt="homepage-mobile" src="https://github.com/user-attachments/assets/c914c904-9180-406a-abb5-0cb69e47d61f" />
<img width="370" height="793" alt="onboarding-mobiel" src="https://github.com/user-attachments/assets/24f51b3c-2021-4bd7-b1ab-522419b00809" />
<img width="370" height="793" alt="side-profile-mobile" src="https://github.com/user-attachments/assets/1efb756a-5fdf-48f1-9002-0b96b7b0dd50" />

---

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

Data mag gefaked worden voor de schoolopdracht. Niet alle toegankelijkheidsfactoren wegen even zwaar. Alle concepten uitwerken voor de designreview. In deze meeting hebben we besproken met het team wat goed gaat, wat beter kan en onze vervolgstappen. Over het algemeen waren we heel erg tevreden met elkaar in hoe het nu gaat. Onze planning is goed en onze afspraken zijn goed afgestemd.

![meeting victor 1 juni](https://github.com/user-attachments/assets/5ece00e2-5505-496a-8443-a721c772f1e1)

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

"Onbekend" is niet duidelijk genoeg, toon wat de gebruiker kan doen om meer info te krijgen. Documenteer het verzamelen van locatie-informatie goed in het procesboek. Ook deze meeting hadden we het weer over wat goed ging, wat beter kan en onze vervolgstappen. We merken echt dat we een goed doel voor ogen hebben en iets creëren wat goed is. Kort besproken dat het even mis ging met het mergen, maar dat hadden we goed opgelost. Onze vervolgstappen zijn het afronden van de website en de nice-to-haves toevoegen.

![meeting victor 8 juni](https://github.com/user-attachments/assets/be6f9361-3eb6-4838-91d9-19fb9bec1565)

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

TAVI maakt gebruik van het huisstijlpalet van Gemeente Amsterdam, met rood (#E0000A) als primaire kleur. Dit rood wordt consequent ingezet in de header, knoppen en actieve states, waardoor de applicatie direct herkenbaar is als gemeentelijk product.
Voor de toegankelijkheidsprofielen worden functionele accentkleuren gebruikt om onderscheid te maken: groen voor "Rolstoel", blauw voor "Hidden disability", oranje/goud voor "Slechthorend", en roze voor "Slechtziend". Dit zorgt ervoor dat gebruikers hun profiel visueel snel kunnen herkennen, ook zonder de tekst te lezen.
De applicatie ondersteunt drie weergavemodi: een standaard lichte modus (wit/rood), een donkere modus (zwart/donkerrood), en een hoog contrast modus met een geel-zwarte header. Dit geeft gebruikers met visuele beperkingen directe controle over het contrast, passend bij de doelgroep.
Geselecteerde profielkaarten krijgen een licht gekleurde achtergrond (groen of blauw) in plaats van alleen een randverandering, zodat de selectie duidelijk zichtbaar is voor gebruikers met een slechtere kleurdiscriminatie.
<img width="370" height="793" alt="contras-mobile" src="https://github.com/user-attachments/assets/2988b54f-51c4-4aa9-93c1-05c3ac0afe14" />
<img width="370" height="793" alt="darkmode-mobile" src="https://github.com/user-attachments/assets/d66fd06c-9869-49b8-ae7e-ce6726444b2b" />
<img width="346" height="285" alt="kleuren-beperkingenen" src="https://github.com/user-attachments/assets/a06fbd75-188e-47e5-b044-432d2afbc2a5" />


### Navigatiestructuur

TAVI hanteert een lineaire onboarding gevolgd door een split-screen hoofdscherm. De gebruiker doorloopt eerst een kort instelscherm (naam + profiel), waarna het hoofdscherm wordt getoond. Dit minimaliseert de drempel voor nieuwe gebruikers.
Het hoofdscherm bestaat uit een lijstweergave links en een kaart rechts. Beide zijn gekoppeld: een klik op een locatie in de lijst toont een pin op de kaart, en omgekeerd. Zo kunnen gebruikers afhankelijk van hun voorkeur de informatie ruimtelijk of lijstvorm verkennen.
De filterstructuur is gelaagd: het gekozen toegankelijkheidsprofiel werkt als een persistente basisfilter (zichtbaar bovenaan de lijst), terwijl categorie en subcategorie als secundaire filters dienen. Dit maakt duidelijk dat locaties altijd worden gefilterd op jouw situatie.
Vanuit de lijst navigeer je naar een detailpagina per locatie, met een duidelijke "Terug"-knop. Op de detailpagina zijn beschikbare en niet-beschikbare voorzieningen visueel gescheiden in groen (beschikbaar) en rood (niet beschikbaar).
<img width="1703" height="848" alt="homepage" src="https://github.com/user-attachments/assets/7a8e7d1a-368e-4964-a0f5-8163b19f6616" />
<img width="370" height="793" alt="detailpage-mobile" src="https://github.com/user-attachments/assets/8f13d04f-ac22-4231-a5e1-4fe7f1a0dd23" />

### Componenten

Profielkaarten (onboarding): De zes toegankelijkheidsprofielen worden weergegeven als klikbare kaarten in een 2×3 grid. Meerdere profielen zijn tegelijkertijd selecteerbaar, wat inspeelt op de realiteit dat gebruikers meerdere beperkingen kunnen hebben. Selectie wordt aangegeven via achtergrondkleur én een kleurverandering van het icoon.
<img width="346" height="285" alt="kleuren-beperkingenen" src="https://github.com/user-attachments/assets/a06fbd75-188e-47e5-b044-432d2afbc2a5" />

Toegankelijkheidstags: Op de locatiekaarten in de lijst worden toegankelijkheidskenmerken getoond als gekleurde pill-badges (bijv. "Rolstoel", "Slechtziend"). Elke tag heeft een eigen kleur die consistent terugkomt door de hele applicatie.
<img width="271" height="55" alt="toegankelijkheids-tag" src="https://github.com/user-attachments/assets/bef0c9a6-0bc5-4255-a496-b249cff83d57" />


Zoekbalk: De zoekbalk staat prominent bovenaan, in de rode header, waardoor het de primaire actie is na het laden van het hoofdscherm. De balk ondersteunt zowel gebouwnamen als adressen.
<img width="365" height="118" alt="zoekbalk-component" src="https://github.com/user-attachments/assets/cc567adb-6086-49a5-864e-80ef72e8e92a" />

Profielslide-over: Via de "Hi, [naam]"-knop rechtsboven opent een slide-over paneel waarmee de gebruiker zijn profiel snel kan aanpassen of van weergavemodus wisselen (licht/donker/hoog contrast) — zonder de huidige zoekcontext te verlaten.
<img width="1728" height="1117" alt="profiel menu" src="https://github.com/user-attachments/assets/dad51215-c3ea-472b-a0fd-de54ebb1f368" />

Locatiedetailpagina: Voorzieningenblokken op de detailpagina zijn opgesplitst in "Beschikbaar" (groene achtergrond) en "Niet beschikbaar" (rode achtergrond), met iconen per voorziening. Dit maakt de pagina snel scanbaar, ook voor gebruikers die moeite hebben met lange teksten.
<img width="312" height="515" alt="informatie-bekend" src="https://github.com/user-attachments/assets/140fcd9f-ca2c-4b2b-a8cb-4f4c70d16faf" />

---

## 6. Testplan

### Doelstelling

Het doel van de gebruikerstests was om te verifiëren of TAVI bruikbaar en begrijpelijk is voor mensen met uiteenlopende beperkingen — zowel bij gebruik met muis als met toetsenbord en screenreader. Specifieke aandachtspunten waren de leesbaarheid van de profielkeuze, de werking van de toegankelijkheidsfilters, de duidelijkheid van de badges op locatiekaarten en de informatiedichtheid op de detailpagina.

### Testmethode

Er zijn twee afzonderlijke testronden uitgevoerd. De eerste ronde betrof een functionele test waarbij alle testcases handmatig werden doorlopen op desktop (Chrome), gericht op de technisch correcte werking van filters, navigatie en datapresentatie. De tweede ronde was een gebruikerstest met een screenreader, waarbij een testpersoon met visuele beperking de applicatie bediende via VoiceOver/NVDA. Bij beide ronden kreeg de testpersoon een taak zonder verdere uitleg, waarna observaties werden genoteerd zonder te sturen.

### Testpersonen
Er hebben drie testpersonen deelgenomen. Barbara was de eerste testpersoon, zij testte de applicatie als reguliere gebruiker met muis op desktop. Berend was de tweede testpersoon, hij navigeerde met toetsenbord en screenreader vanuit een visuele beperking. Nikée was de derde testpersoon en testte de applicatie vanuit het perspectief van iemand die slecht ter been is.
<img width="639" height="233" alt="test-personen" src="https://github.com/user-attachments/assets/191d6198-fa86-4721-8b74-8799d7c6a4af" />

### Resultaten

Uit de tests kwamen drie grote problemen naar voren:

De detailpagina miste context — gebruikers wisten niet waar een locatie lag en wilden ook openingstijden en een websitelink zien.

Keyboard- en screenreader-toegankelijkheid schoot tekort — de profielkaarten waren niet te selecteren via Tab/Enter, alleen via muisklik.

Contrast was onvoldoende — vooral in dark mode waren tekst en toegankelijkheidsblokken slecht leesbaar.


### Conclusies & Iteraties

Uit beide gebruikerstests kwamen duidelijke verbeterpunten naar voren die direct zijn verwerkt in het prototype.

De eerste test wees uit dat gebruikers behoefte hadden aan meer contextuele informatie op de detailpagina. Als iteratie is een kaart toegevoegd via Leaflet, zodat de ligging van een locatie direct zichtbaar is.

De tweede test, uitgevoerd met een screenreadergebruiker, toonde aan dat de onboarding niet volledig toetsenbordtoegankelijk was. De profielkaarten waren alleen met de muis te bedienen. Dit is opgelost door de structuur om te bouwen naar een <form> met <fieldset> en echte checkboxes, waardoor Tab en Enter correct werken. Daarnaast zijn ARIA-attributen toegevoegd aan het profielmenu en zijn overbodige tab-stops in de kaart verwijderd.

Tot slot is het kleurcontrast verbeterd op basis van feedback uit beide tests, met name in dark mode. Hiermee voldoet het prototype beter aan de WCAG AA-richtlijnen.


### Verbetering na testplan
Op basis van de testresultaten zijn de volgende onderdelen toegevoegd of verbeterd:

Kaart op de detailpagina
Gebruikers misten visuele context bij een locatie. Er is een interactieve kaart toegevoegd via Leaflet, die de exacte ligging van de locatie toont op basis van de coördinaten uit de dataset.
<img width="325" height="162" alt="pinnetje-met-detail" src="https://github.com/user-attachments/assets/c0dec2dd-1750-4e47-89bc-e3985565ff15" />

Gekozen filters zichtbaar
Na het selecteren van categorieën was het onduidelijk welke filters actief waren. Er is een component toegevoegd (ChosenCateg) dat de actieve filters als iconen toont, zodat de gebruiker altijd ziet waar op gefilterd wordt.
<img width="370" height="793" alt="contras-mobile" src="https://github.com/user-attachments/assets/1372ee26-d451-48de-a7f0-a413511e8c97" />


Onboarding toetsenbordtoegankelijk
De profielkaarten waren alleen met de muis te bedienen. De structuur is omgebouwd naar een <form> met <fieldset> en checkboxes, waardoor de hele onboarding nu ook met Tab en Enter te doorlopen is.
https://github.com/user-attachments/assets/88382693-532c-4f3d-b4f5-1898fe2871e6


Dark mode op de detailpagina
De detailpagina ondersteunt nu volledig dark mode, inclusief de toegankelijkheidsblokken en de kaart.
<img width="370" height="793" alt="darkmode-mobile" src="https://github.com/user-attachments/assets/7e42fee9-6390-43e4-9b86-a61c3f243b41" />

Contrast verbeterd
Kleurcontrast is aangepast op meerdere plekken — de profielkaarten, de badges en de detailpagina — om beter te voldoen aan de WCAG AA-richtlijn.
<img width="368" height="344" alt="wgac-contrast" src="https://github.com/user-attachments/assets/c7714db5-793d-47ff-b5e9-de1d19671937" />


ARIA en screenreader-verbeteringen
Knoppen hebben duidelijke labels gekregen (aria-label, aria-expanded, role="dialog"), en overbodige tab-stops in de Leaflet-kaart zijn verwijderd zodat een screenreader er niet onnodig doorheen tabt.
<img width="490" height="125" alt="aria-labels" src="https://github.com/user-attachments/assets/4e874861-a820-41d8-b975-489af3f12893" />

---

## 7. Verantwoording van de code

### Technische keuzes

Astro als framework
Het project is gebouwd met Astro. Astro is een statische sitegenerator waarbij pagina's standaard zonder JavaScript worden geleverd. Dat is een bewuste keuze: de pagina laadt snel en is goed te lezen door screenreaders, omdat de HTML volledig server-side wordt gegenereerd. JavaScript wordt alleen ingeladen waar het echt nodig is (de filters, de kaart, het profielmenu).

GeoJSON als databron
De locatiedata komt uit een open dataset van de Gemeente Amsterdam in GeoJSON-formaat. Dit formaat bevat zowel de locatiegegevens (naam, adres, toegankelijkheidskenmerken) als de coördinaten voor de kaart. We lezen dit direct in als JSON, zonder database of API.

Leaflet voor de kaart
Voor de interactieve kaart op zowel de overzichtspagina als de detailpagina is Leaflet gebruikt. Leaflet is een lichtgewicht open-source bibliotheek die goed werkt met GeoJSON-coördinaten. De kaartonderdelen zijn op tabindex="-1" gezet zodat een screenreader er niet onnodig doorheen tabt.

Amsterdam Design System
Voor kleuren, typografie en spacing worden de CSS-variabelen van het Amsterdam Design System gebruikt (bijv. --ams-color-green, --ams-font-size-body-small). Dit zorgt voor consistentie met de huisstijl van de Gemeente Amsterdam.

### Codestructuur
De filterlogica zit bewust in losse .js-bestanden buiten de componenten, zodat dezelfde logica zowel server-side (bij het bouwen van de pagina) als client-side (bij het filteren in de browser) gebruikt kan worden.

(images code snippets)

### Technische uitdagingen

Toegankelijkheidscore berekenen

De grootste uitdaging was het herberekenen van de toegankelijkheidsscore op het moment dat een gebruiker een filter aan- of uitzet. De score is niet één getal uit de data, maar wordt elke keer opnieuw berekend op basis van de geselecteerde categorieën. We moesten de tel-logica (countFilter) zo schrijven dat die zowel server-side werkt (bij het laden van de pagina) als client-side (bij het filteren in de browser), zonder de berekening te dupliceren.

Sorteren op relevantie
Wanneer meerdere filters tegelijk actief zijn, moeten locaties gesorteerd worden op hoe goed ze scoren op álle geselecteerde categorieën samen. Dit was lastig omdat een locatie op de ene categorie goed kan scoren en op de andere slecht. De oplossing was om per categorie een percentage (Ja / totaal) te berekenen en die bij elkaar op te tellen, zodat locaties die breed toegankelijk zijn hoger komen te staan.

Keyboard-toegankelijkheid bij de profielkaarten
De profielkaarten zagen er visueel uit als klikbare tegels, maar werkten technisch niet als formulierelementen. Een screenreadergebruiker kon ze niet selecteren via Tab of Enter. De uitdaging was om de visuele vormgeving te behouden terwijl de onderliggende structuur werd omgebouwd naar een echte <form> met <fieldset> en checkboxes binnen <label>-elementen.

Leaflet en screenreaders
De Leaflet-kaart genereerde automatisch interactieve elementen (markers, zoomknoppen) die allemaal via Tab bereikbaar waren. Voor een screenreadergebruiker betekende dit dat er tientallen onnodige tab-stops in de kaart zaten. Dit is opgelost door alle Leaflet-elementen op tabindex="-1" te zetten, zodat de kaart wel zichtbaar is maar niet de toetsenbordfocus verstoort.

---

## 8. Bronnen

Gemeente Amsterdam. (z.d.). *Briefing: Toegankelijke Routeplanner* [Opdrachtbriefing].

Gemeente Amsterdam. (z.d.). *Huisstijl Gemeente Amsterdam*. Geraadpleegd op juni 2026, van https://www.amsterdam.nl/stijlweb/

Gemeente Amsterdam. (z.d.). *Dataset: Toegankelijke locaties Amsterdam* [GeoJSON-bestand]. Geraadpleegd via open data portaal Gemeente Amsterdam.

Anthropic. (2024). *Claude* (versie 3) [AI-assistent]. Gebruikt als hulpmiddel bij het schrijven van de sorteerfunctie (`LocationCard.astro`), de filterfunctie (`filtering.js`) en de Leaflet-kaartintegratie (`Map.astro`).

Astro. (z.d.). *Environment variables — Default environment variables*. Geraadpleegd op juni 2026, van https://docs.astro.build/en/guides/environment-variables/#default-environment-variables

Astro. (z.d.). *Styling — Global styles*. Geraadpleegd op juni 2026, van https://docs.astro.build/en/guides/styling/#global-styles

ErzenXz. (z.d.). *Toggle switch component*. UIverse. Geraadpleegd op juni 2026, van https://uiverse.io/ErzenXz/horrible-rattlesnake-14

Leaflet. (z.d.). *Quick start guide*. Geraadpleegd op juni 2026, van https://leafletjs.com/examples/quick-start/

Leaflet. (z.d.). *API reference — TileLayer*. Geraadpleegd op juni 2026, van https://leafletjs.com/reference.html#tilelayer

Leaflet. (z.d.). *API reference — DivIcon*. Geraadpleegd op juni 2026, van https://leafletjs.com/reference.html#divicon

Leaflet. (z.d.). *API reference — Map: invalidateSize*. Geraadpleegd op juni 2026, van https://leafletjs.com/reference.html#map-invalidatesize

Leaflet. (z.d.). *API reference — Marker*. Geraadpleegd op juni 2026, van https://leafletjs.com/reference.html#marker

MDN Web Docs. (z.d.). *CSS: clamp()*. Geraadpleegd op juni 2026, van https://developer.mozilla.org/en-US/docs/Web/CSS/clamp

MDN Web Docs. (z.d.). *EventTarget: dispatchEvent()*. Geraadpleegd op juni 2026, van https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/dispatchEvent

MDN Web Docs. (z.d.). *Fetch API: Using Fetch*. Geraadpleegd op juni 2026, van https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch

MDN Web Docs. (z.d.). *Geolocation API*. Geraadpleegd op juni 2026, van https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API

MDN Web Docs. (z.d.). *Geolocation API: Using the Geolocation API*. Geraadpleegd op juni 2026, van https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API/Using_the_Geolocation_API

MDN Web Docs. (z.d.). *GeolocationPositionError: code*. Geraadpleegd op juni 2026, van https://developer.mozilla.org/en-US/docs/Web/API/GeolocationPositionError/code

MDN Web Docs. (z.d.). *HTML element: \<mark\>*. Geraadpleegd op juni 2026, van https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/mark

MDN Web Docs. (z.d.). *Navigator: share()*. Geraadpleegd op juni 2026, van https://developer.mozilla.org/en-US/docs/Web/API/Navigator/share

MDN Web Docs. (z.d.). *String: replace()*. Geraadpleegd op juni 2026, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace

Nominatim. (z.d.). *API documentation: Search*. Geraadpleegd op juni 2026, van https://nominatim.org/release-docs/latest/api/Search/

PDOK. (z.d.). *PDOK Locatieserver — Suggest endpoint*. Geraadpleegd op juni 2026, van https://www.pdok.nl/restful-api/-/article/pdok-locatieserver-1#operation/suggest

W3C. (2018). *Web Content Accessibility Guidelines (WCAG) 2.1*. Geraadpleegd op juni 2026, van https://www.w3.org/TR/WCAG21/

W3C Web Accessibility Initiative. (z.d.). *Forms — Labeling controls (sr-only patroon)*. Geraadpleegd op juni 2026, van https://www.w3.org/WAI/tutorials/forms/labels/

W3Schools. (z.d.). *HTML geolocation API*. Geraadpleegd op juni 2026, van https://www.w3schools.com/html/html5_geolocation.asp