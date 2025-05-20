### Sveiki atvykę į žaidimo AI Clicker Wiki.

### Komandos Clickeriai nariai
***
Žaidimą kūrė Kauno technologijos universiteto, Dirbtinio intelekto, IFD-3/1 grupės studentai:

* Rokas Barodicas
* Justinas Konarskas
* Lukas Lisauskas
* Armandas Slapšys

### Projekto aprašymas
***
AI Clicker - tai 2D spaudinėjimo tipo žaidimas, skirtas vienam žaidėjui. Žaidimo tikslas yra surinkti tiek taškų, kad būtų pasiektas "ascension". Žaidimas skirtas Windows operacinėms sistemoms.

### Techninis aprašymas
***
Žaidimas kurtas naudojant atvirojo kodo žaidimų kūrimo variklį „Godot“. Projekto valdymui bei komandos darbui naudota „Jira“, bedravimui „Discord“ platforma.

Pagrindinis projekto techninis reikalavimas - sukurti pilnai veikiantį 2D žaidimą, kuriame žaidėjas galėtų rinkti taškus spaudinėdamas mygtuką, atsirakinti pagerinimus ir pasiekti "ascension". Pagrindinės įgyvendintos užduotys:

* Užprogramuota mygtuko spaudinėjimo ir taškų rinkimo sistema
* Užprogramuota pagerinimų (upgrades) sistema
* Sukurta žaidimo saugojimo ir užkrovimo sistema
* Sukurti žaidime esančių elementų dizainai
* .....

Pilnas atliktų užduočių sąrašas yra čia ........

### Architektūra
***

### Testavimas
***

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/luksi/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/luksi/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
</head>

<body link="#467886" vlink="#96607D">


NR | Veiksmas | Hipotezė | Rezultatas
-- | -- | -- | --
1 | Paspaudžiame   mygtuką Start (Meniu langas) | Įkeliamas   žaidimo langas | Hipotezė   pasitvirtino
2 | Paspaudžiame   mygtuką Continue (Meniu langas) | Įkeliamas   žaidimo langas su praeita išsaugota informacija | Hipotezė   pasitvirtino
3 | Paspaudžiame   mygtuką Leaderboard (Meniu langas) | Įkeliamas   Leadearboard langas | Hipotezė   pasitvirtino
4 | Paspaudžiame   mygtuką Settings (Meniu langas) | Įkeliamas   Settings langas | Hipotezė   pasitvirtino
5 | Paspaudžiame   mygtuką Exit (Meniu langas) | Uždaromas   žaidimas | Hipotezė   pasitvirtino
6 | Spaudžiamas   "Input node" (Žaidimo langas) | Paspaudus   signalas siunčiamas į tolimesnius mazgus (nodes) ir gautas taškų kiekis iš   "Output node" pridedamas prie balanso | Hipotezė   pasitvirtino
7 | Spaudžiamas   mygtukas Upgrades (Žaidimo langas) | Paspaudus   atidaromas pagerinimų meniu | Hipotezė   pasitvirtino
8 | Spaudžiamas   bet kuris mygtukas esantis Upgrades meniu (Žaidimo langas) | Paspaudus,   jei pakanka turimų taškų, yra nuperkamas pagerinimas, jeigu ne - niekas   neįvyksta | Hipotezė   pasitvirtino
9 | Spaudžiamas   ESC mygtukas (Žaidimo langas) | Paspaudus   atidaromas ESC meniu | Hipotezė   pasitvirtino
10 | Spaudžamas   ESC meniu mygtukas Save (Žaidimo langas) | Paspaudus   žaidimas yra išsaugomas | Hipotezė   pasitvirtino
11 | Spaudžiamas   ESC meniu mygtukas Save & exit to main menu (Žaidimo langas) | Paspaudus   žaidimas yra išsaugomas ir išeinama į pagrindinį meniu | Hipotezė   pasitvirtino
12 | Spaudžiamas   ESC meniu mygtukas Save & exit game (Žaidimo langas) | Paspaudus   žaidimas yra išsaugomas ir uždaromas | Hipotezė   pasitvirtino
13 | Spaudžiamas   ESC meniu mygtukas Settings (Žaidimo langas) | Paspaudus   atidaromas nustatymų meniu | Hipotezė   pasitvirtino
14 | Reguliuojamas   Master volume (Settings langas) | Slankiklis   atintinkamai mažina arba didina žaidimo garsą | Hipotezė   pasitvirtino
15 | Pasirenkama   rezoliucija Resolution (Settings langas) | Pasirinkus   atitinkamai pasikeičia rezoliucija | Hipotezė   pasitvirtino



</body>

</html>


### Vartotojo dokumentacija
***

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

Šiame lange galite žaisti žaidimą

Bet kuriuo žaidimo metu galite paspausti **ESC** klavišą ir atidaryti meniu, kuriame galima:
* Išsaugoti žaidimą
* Išsaugoti žaidimą ir išeiti į pagrindinį meniu
* Išsaugoti ir uždaryti žaidimą
* Atidaryti nustatymų meniu


### Pagrindinės žaidimo taisyklės
***

* Žaidėjas gali spaudinėti įvesties mazgo (Input node) mygtuką <img src="https://github.com/user-attachments/assets/e79e804b-c153-4cb8-9f1b-063a3b1241d7" width="50"> ir gauti taškų.
* Nustatytas tam tikras paspaudimų kiekis per laiko tarpą, kad būtų išvengta sukčiavimo
* Pasiekus tam tikrą kiekį taškų galima nusipirkti pagerinimus iš upgrades <img src="https://github.com/user-attachments/assets/692ec8de-a132-40cb-9a14-833350cff3be" width="100"> esančios lentelės <img src="https://github.com/user-attachments/assets/624cf3e9-5d93-43d1-a81c-87794a1e5b4e" width="200"> kurie padeda rinkti taškus greičiau
* Skirtingi pagerinimai pagerina skirtingus dalykus: prideda naujų mazgų (nodes), padidina gaunamą taškų kiekį už paspaudimą ir t.t.
* Žaidimas automatiškai išsaugomas kas 10 sekundžių
* Paspaudus ESC mygtuką atidaromas meniu <img src="https://github.com/user-attachments/assets/c97ffa71-8e6b-4a95-9b9a-985d893ffcad" width="200"> kuriame galima išsaugoti žaidimą, išeiti į pagrindinį meniu, uždaryti žaidimą ir atidaryti nustatymų langą.







