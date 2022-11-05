Poradové číslo stretnutia: 8.

Dátum a čas: 29.10.2022 o 13:00.

Účastníci: Erik Mihálik, Dominik Šidlo, Martin Letenay, Dmytro Herashchenko.

Plán stretnutia:

1. Tímová diskusia k dátovému modelu perzistentných údajov (k Issue #9).
2. Diskutovanie o nejasnostiach a spísanie nových otázok pre klienta.
3. Otvorená diskusia s prezentáciou o UI Framework-och (k Issue #21).
4. Naplánovanie nasledujúceho stretnutia s klientom.
5. Naplánovanie ďalšieho tímového stretnutia.

Výsledky stretnutia:

1. Čo zaznelo na tímovej diskusii k dátovému modelu perzistentných údajov (k Issue #9):
-  Priblížili a vysvetlili sme si význam každého stĺpca v každej tabuľke, a prešli si jednotlivé vzťahy medzi tabuľkami.
-  Dmytro Herashchenko zapracoval všetky pripomienky, ktoré boli na model kladené (konkrétne od pána Cvičiaceho a Erika Mihálika prostredníctvom komentárov v danom Issue).
2. Zopár nejasností, ktoré viedli k otázkam na klienta sme objavili pri kontrole modelu a) a pri rozhovore o databáze b):

a) Pri kontrole modelu (Issue #9) sme narazili na niekoľko nejasností, z ktorých sme sformulovali nasledujúce otázky:
   -  Pre aké parametre vieme nastaviť toleranciu? Napr. stačí nastaviť toleranciu iba pre obal? (Ako by sa mala aplikácia správať v prípade nastavenia tolerancie zvlášť pre produkt a obal?)
   -  Vieme nastaviť toleranciu ako percento a zároveň fixnú hodnotu?
   -  Aké všetky informácie je potrebné viesť o každom administrátorovi v databáze okrem dvoch nutných nickname a hesla?
   -  Prosím Vás, mohli by Ste nám vysvetliť nasledujúcu požiadavku z posledného stretnutia? 
      “Bolo by dobré mať zoznam obalov ako samostatnú tabuľku, ktorá sa bude vzťahom viazať k iným,  
      aby mohli napríklad pridať iba nový obrázok obalu a nemuseli vypisovať všetky informácie obalu.”

b) Pri rozhovore o databáze sme narazili na niekoľko nejasností, z ktorých sme sformulovali nasledujúce otázky:
   - Vieme sa napojiť na server z domu cez SSH? Ako bude vyzerať prostredie servera a aké sú obmedzenia? Aké budeme mať práva?
3. Dmytro Herashchenko urobil research (k Issue #21) a porozprával nám o možnostiach voľby UI Framework-och. Následne:
-  Nasledovala otvorená diskusia na danú tému a hlbšie analyzovanie našich možností.
-  Dohodli sme sa, že bude rozumné použiť JavaFX na implementáciu user interfaces.
4. Zhodli sme sa na najbližšom stretnutí s klientom:
-  Online interview piatok (04.11.2022) medzi 9:00 - 11:00.
5. Naplánovali sme nasledujúce tímové stretnutie:
-  Predbežne na sobotu (05.11.2022) o 14:00.

Na stretnutí sa okrem vyššie uvedeného rozprávalo o nasledovných veciach:

1. Rozprávali sme sa o možnostiach nahratia obrázkov obalov a paliet administrátorom do databázy.
   Predbežne sme sa dohodli na tom, že by sme to riešili cez backend, pretože aj tak budeme musieť 
   použiť API (kvôli tomu, že vo firemnej sieti klienta je povolený iba HTTP protokol na komunikáciu).
2. Pripomenuli sme si všetky dôležité myšlienky z posledného stretnutia s pánom Cvičiacim z dňa 28.10.2022.
3. Zhodli sme sa, že bude rozumné zaviesť tzv. LOG formou súboru, v ktorom by boli zaznamenané všetky udalosti spojené s aplikáciou.

Plán nasledujúceho stretnutia (05.11.2022):
1. Doladenie detailov a následná kontrola celého dátového modelu (Issue #9).
2. Diskutovanie a dohodnutie detailov o component diagrame (Issue #13).
3. Dohodnutie sa na pridelení ďalších úloh medzi členov tímu.
4. Naplánovanie nasledujúceho stretnutia s klientom.
5. Naplánovanie ďalšieho tímového stretnutia.