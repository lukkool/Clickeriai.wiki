### Sveiki atvykę į žaidimo AI Clicker Wiki

## Komandos Clickeriai nariai

Žaidimą kūrė Kauno technologijos universiteto, Dirbtinio intelekto, IFD-3/1 grupės studentai:

* Rokas Barodicas
* Justinas Konarskas
* Lukas Lisauskas
* Armandas Slapšys

## Projekto aprašymas

AI Clicker - tai 2D spaudinėjimo tipo žaidimas, skirtas vienam žaidėjui. Žaidimo tikslas yra surinkti tiek taškų, kad būtų pasiektas "ascension". Žaidimas skirtas Windows operacinėms sistemoms.

## Techninis aprašymas

Žaidimas kurtas naudojant atvirojo kodo žaidimų kūrimo variklį „Godot“. Projekto valdymui bei komandos darbui naudota „Jira“, bedravimui „Discord“ platforma.

Pagrindinis projekto techninis reikalavimas - sukurti pilnai veikiantį 2D žaidimą, kuriame žaidėjas galėtų rinkti taškus spaudinėdamas mygtuką, atsirakinti pagerinimus ir pasiekti "ascension". Pagrindinės įgyvendintos užduotys:

* Užprogramuota mygtuko spaudinėjimo ir taškų rinkimo sistema
* Užprogramuota pagerinimų (upgrades) sistema
* Sukurta žaidimo saugojimo ir užkrovimo sistema
* Sukurti žaidime esančių elementų dizainai

Pilnas atliktų užduočių sąrašas yra [čia](https://github.com/lukkool/Clickeriai/wiki/Backlog)

## Architektūra

Pagrinde žaidimas yra skirstomas į scenas, ir daugiausia veiksmo vyksta vadinamoje "Main game scene". Kitos (ne visos) scenos yra "Options", "Leaderboard" ir "Ascension". Kai kintamuosius reikia saugoti tarp scenų, yra panaudojami "Global script'ai", prie kurių turi prieigą visos scenos.

## Testavimas


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">

</head>

<body link="#467886" vlink="#96607D">


NR | Veiksmas | Norimas   rezultatas | Gautas   rezultatas
-- | -- | -- | --
1 | Paspaudžiame   mygtuką Start (Meniu langas) | Paspaudus mygtuką įkeliamas žaidimo langas | Įkeltas   žaidimo langas
2 | Paspaudžiame   mygtuką Continue (Meniu langas) | Paspaudus   mygtuką įkeliamas žaidimo langas su praeita išsaugota informacija | Įkeltas   žaidimo langas su išsaugota informacija
3 | Paspaudžiame   mygtuką Leaderboard (Meniu langas) | Paspaudus   mygtuką įkeliamas Leadearboard langas | Įkeltas   Leaderboard langas
4 | Paspaudžiame   mygtuką Settings (Meniu langas) | Paspaudus   mygtuką įkeliamas Settings langas | Įkeltas   Settings langas
5 | Paspaudžiame   mygtuką Exit (Meniu langas) | Paspaudus   mygtuką žaidimas uždaromas | Žaidimas   užsidarė
6 | Spaudžiamas   "Input node" (Žaidimo langas) | Paspaudus   signalas siunčiamas į tolimesnius mazgus (nodes) ir gautas taškų kiekis iš   "Output node" pridedamas prie balanso | Po   paspaudimo signalas nusiųstas į kitus mazgus ir gale iš Output node pridėtas   prie balanso
7 | Spaudžiamas   mygtukas Upgrades (Žaidimo langas) | Paspaudus   atidaromas pagerinimų meniu | Atidarytas   ir matomas pagerinimų meniu
8 | Spaudžiamas   bet kuris mygtukas esantis Upgrades meniu (Žaidimo langas) | Paspaudus,   jei pakanka turimų taškų, yra nuperkamas pagerinimas, jeigu ne - niekas   neįvyksta | Pagerinimas   nuperkamas, jei turima pakankamai taškų
9 | Spaudžiamas   ESC mygtukas (Žaidimo langas) | Paspaudus   atidaromas ESC meniu | Atidarytas   ir matomas ESC meniu
10 | Spaudžamas   ESC meniu mygtukas Save (Žaidimo langas) | Paspaudus   žaidimas yra išsaugomas | Žaidimas   išsaugotas
11 | Spaudžiamas   ESC meniu mygtukas Save & exit to main menu (Žaidimo langas) | Paspaudus   žaidimas yra išsaugomas ir išeinama į pagrindinį meniu | Žaidimas   išsaugotas ir išeita į pagrindinį meniu
12 | Spaudžiamas   ESC meniu mygtukas Save & exit game (Žaidimo langas) | Paspaudus   žaidimas yra išsaugomas ir uždaromas | Žaidimas   išsaugotas ir uždarytas
13 | Spaudžiamas   ESC meniu mygtukas Settings (Žaidimo langas) | Paspaudus   atidaromas nustatymų meniu | Atidarytas   ir matomas nustatymų meniu
14 | Reguliuojamas   Master volume (Nustatymų langas) | Slankiklis   atitinkamai mažina arba didina žaidimo garsą | Garsas   keičias priklausomai nuo slankiklio padėties
15 | Pasirenkama   rezoliucija Resolution (Nustatymų langas) | Pasirinkus   atitinkamai pasikeičia rezoliucija | Rezoliucija   pakeista į tokią, koks yra pasirinkimas
16 | Spaudžiamas Ascend mygtukas kai visi pagerinimai yra nupirkti (Žaidimo langas) | Kai visi pagerinimai yra nupirkti atsiranda mygtukas, kurį paspaudus žaidimas paleidžiamas iš naujo su papildomais bonus | Nusipirkus visus pagerinimus atsirado langas su Ascend mygtuku ir paspaudus žaidimas paleistas iš naujo su paspaudimo bonus



</body>

</html>



## Vartotojo dokumentacija


Atidarius žaidimą matomas pagrindinis meniu

<img src="https://github.com/user-attachments/assets/7b7d8e30-222e-4ee6-9d91-eb363df5da56" width="600">

Čia esantys mygtukai:
* **Continue** - pratęsia žaidimą nuo praeitos sesijos
* **Start** - pradeda naują žaidimą
* **Leaderboard** - atidaro lyderių lentelę
* **Settings** - atidaro nustatymų meniu
* **Exit** - uždaro žaidimą

Paspaudus mygtuką **Start** arba **Continue** įkeliamas žaidimo langas

<img src="https://github.com/user-attachments/assets/ec19d9f6-bed9-47ec-8bb4-93242b7f560b" width="600">

Šiame lange galite žaisti žaidimą - spaudinėti input node mygtuką, gauti taškų ir pirkti pagerinimus, kad greičiau rinktumėte taškus

Bet kuriuo žaidimo metu galite paspausti **ESC** klavišą ir atidaryti meniu, kuriame galima:
* Išsaugoti žaidimą
* Išsaugoti žaidimą ir išeiti į pagrindinį meniu
* Išsaugoti ir uždaryti žaidimą
* Atidaryti nustatymų meniu

Nustatymuose galima keisti garsą ir rezoliuciją

<img src="https://github.com/user-attachments/assets/95c88fc7-fdc3-49fa-9789-0e6ae3594265" width="600">


## Pagrindinės žaidimo taisyklės


* Žaidėjas gali spaudinėti įvesties mazgo (Input node) mygtuką <img src="https://github.com/user-attachments/assets/e79e804b-c153-4cb8-9f1b-063a3b1241d7" width="50"> ir gauti taškų.
* Nustatytas tam tikras paspaudimų kiekis per laiko tarpą, kad būtų išvengta sukčiavimo
* Pasiekus tam tikrą kiekį taškų galima nusipirkti pagerinimus iš upgrades <img src="https://github.com/user-attachments/assets/692ec8de-a132-40cb-9a14-833350cff3be" width="100"> esančios lentelės <img src="https://github.com/user-attachments/assets/624cf3e9-5d93-43d1-a81c-87794a1e5b4e" width="200"> kurie padeda rinkti taškus greičiau
* Skirtingi pagerinimai pagerina skirtingus dalykus: prideda naujų mazgų (nodes), padidina gaunamą taškų kiekį už paspaudimą ir t.t.
* Žaidimas automatiškai išsaugomas kas 10 sekundžių
* Paspaudus ESC mygtuką atidaromas meniu <img src="https://github.com/user-attachments/assets/c97ffa71-8e6b-4a95-9b9a-985d893ffcad" width="200"> kuriame galima išsaugoti žaidimą, išeiti į pagrindinį meniu, uždaryti žaidimą ir atidaryti nustatymų langą.







