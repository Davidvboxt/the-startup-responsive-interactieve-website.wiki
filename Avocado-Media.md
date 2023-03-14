Voor dit leertaak kregen wij de opdracht om een product te maken voor een uitgekozen opdrachtgever. In mijn geval kreeg ik de opdracht gever Avocado Media. We begonnen met een introductie dag met onze opdrachtgevers, op die dag introduceerde wij elkaar en vertelde de opdracht gevers wat van ons allemaal verwacht wordt. Namelijk, het maken van een vacatuur pagina. We kregen 3 weken de tijd ervoor en ik was voorbereid om de website te bouwen volgens de verschillende fases van de development-lifecycle.

## Analyseren
In dit project kregen we al gelijk een duidelijk richtlijn. Namelijk het maken van een vacatuurpagina. Om het voor ons nog duidelijker te maken vroegen we zelfs of ze een huisstijl hebben. Door dit te hebben we nog een duidelijker beeld naar welke richting we op moeten bouwen. Bij de eerste meeting met onze opdrachtgever kregen we ook een lijst met eisen van hun. Het mooie ervan is dat ze de eisen hebben opgedeeld tussen must, should en could have categorieën, zo weten we precies wat ze van ons verwachten. Helaas is de link naar dat bestand niet meer geldig. Tijdens dit project hielden we vervolgens ons voortgang bij via de aangeboden fasering van de development-lifecycle.

Een realiserende oplossing voor dit project was voor mij het bedenken hoe ik de pagina gebruikelijker kan maken voor de bezoekers. Wat ik belangrijk vond is ervoor zorgen dat de 3 belangrijkste kenmerken van de vacature naast het feit wat de werkzaamheden zijn in een oogomslag te zien is zodat de bezoeker dat gelijk ziet en niet verder hoef te zoeken in de pagina. Namelijk de salaris die je verdient, de uren die je moet maken en de vakantiedagen. 

![image](https://user-images.githubusercontent.com/112856021/216604141-aa4ec3ea-08db-413a-abeb-55441f1352e0.png)

## Ontwerpen
Voorafgaand ik begin met het bouwen van oplossingen voor de opdracht gever begin ik eerst met het analyseren en schetsen van de opdracht. Het schetsen maakt ook deel uit van de development-lifecycle. Door te schetsen krijg ik een beter beeld van wat mij allemaal te verwachten staat. Ook geeft het mij een overzicht hoe ik alles ga aanpakken. Tijdens het maken van een schets leer je ook de processen te verkennen die je allemaal te verwachten staat. 

### De animatie
Voordat ik begon met het bouwen van dit project heb ik eerst nog ideeën geschetst voor toepasselijke animaties voor in mijn website. Omdat ik veel ideeën had en er voor koos om er maar 1 te gebruiken koos ik ervoor om ze allemaal te schetsen en vervolgens aan mij squad te laten zien. Zij kozen dan vervolgens welke 2 schetsen zij het leukste vonden. De schets die uiteindelijk de meeste stemmen had gebruikte ik in mijn website voor de opdrachtgever. Tijdens het laten zien van mijn schets legde ik de animatie zo begrijpelijk mogelijk. Ik vertelde hoe de animatie activeerde, wat het animeert en waarvoor je het zou gebruiken. Uiteindelijk kozen de meeste klasgenoten voor de animatie waarin je een reeks foto’s achter elkaar ziet verschijnen.

![image](https://user-images.githubusercontent.com/112856021/216604325-1c55a15c-e0c8-4d6d-9a60-aa82d20a46a8.png)

Door mijn product van te voren te schetsen krijg ik al een overzicht wat mij te verwachten staat en welke eisen mijn product allemaal heeft. De schets voor de animatie van dit project heb ik zo getekend dat ik een overzicht in beeld krijg van stappen die de animatie maakt. Dit geeft mij de juiste gedachten van hoe het eruit gaat komen zien. Bij de schets teken ik de breakdowns, de html structuur eromheen en opmaak van de foto’s. Hierdoor heb ik een proces getekend die ik moet aanhouden.

## Bouwen
Ik ben de pagina begonnen met een < h1 > waarin duidelijk komt te staan wat de titel van de pagina is, met daarbij een logo en paar kenmerken van de dingen die het bedrijf aanbiedt. Namelijk de salaris, vakantie dagen en de uren die je moest werken. Dit maakte ik in een < li > in de  < header >. Daaronder plaats ik een <a> die je doorlinkt naar de <form> waar je kan solliciteren. Dit deed ik door href=”#formulier” in de <a> te zetten. Wanneer je nu op de < a > klikt word je verwijst naar de id die is vernoemd naar “formulier”. Om de pagina verder compleet te maken zorgde ik voor een animatie. Ik kwam op het idee om een reeks foto’s achter elkaar te laten verschijnen. Dit deed ik doormiddel van Keyframes in css. Ik plaatste 3 < img > met alle 3 een andere class naam. De class naam noem ik vervolgens op in mijn css. Daarin zeg ik dat elke < img > der maten de tijdschaal een andere opacity krijgt. Doordat het positon absolute heeft geeft het een verschijnsel animatie tussen de 3 images.

![image](https://user-images.githubusercontent.com/112856021/216604584-a68a4bfb-7b3b-40f6-a6a3-3e5df684f965.png)

## Integreren
Het project heb ik gedeeld in GitHub zodat ik feedback en issues kan ontvangen van anderen. Hieronder zie je een voorbeeld van een leerling die een issue heeft aangemaakt. Erg handig!

![image](https://user-images.githubusercontent.com/112856021/216602380-d2a33c7a-7885-43fd-ad2e-255a81077a60.png)

## Testen
In dit testfase kijk ik of alles werkt op de manier hoe ik het wil. Vaak merk ik tijdens het testen de scherm kleiner maak dat sommige elementen nog niet mobile responsive zijn. Dit verbeter ik meestal door de element een breakdown te geven. In andere woorden, ik zorg ervoor dat de element bij een bepaald breedte een andere positie of grootte krijgt. 

### De Lighthouse test
![image](https://user-images.githubusercontent.com/112856021/225134811-7b6d2e87-fb8f-422b-b9ad-d230b56fb8a5.png)

Ook heb ik de lighthouse test gedaan voor de beste toegankelijkehid voor mijn website. 

In de lighthouse test wordt er bijvoorbeeld verteld dat de achtergrond- en voorgrondkleuren eenonvoldoende contrastverhouding hebben. Dit heb ik proberen op te lossen door de kleuren in mijn website donkerder te maken voor een betere contrastverhouding.

Ook verget ik een lang attribute te plaatsen. Dat heb ik verbetererd door een lang=nl in mijn html tag te plaatsen.

En de kopelementen stonden ​​niet in opeenvolgend aflopende volgorde. In mijn code ging ik namelijk van h2 naar h4 toe. Door dit te verbeterde veranderde ik de h4 in een h3 voor een beter aflopende volgorde.




