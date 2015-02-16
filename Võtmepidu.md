KEYstonia @tln 2015
===================

Tekkis mõte korraldada pisike PGP võtmepidu (mitte full blown 
kryptopidu).

Kuupäev: ? (Kui sobib, siis läheb lukku, ise plaanin see aeg Linnas olla)

Kellaaeg: ? (mis kell võiks olla mõistlik, vast ikka pärastlõunane aeg?)

Koht: ITKs? (oleneb kuupäevast)

Mingi teavituskirja laadne template:


Head PGP võtmeomanikud
----------------------

Laupäeval, %d. %B %Y kell %H:%M toimub Eesti Infotehnoloogia 
Kolledži ruumis XXX PGP võtmete signeerimispidu ehk võtmepidu.

Vajalik on eelregistreerimine saates enda avalik võti e-posti 
aadressile X hiljemalt kuupäevaks %d.%m.%Y.

Ürituse korraldajaks on MTÜ Avatud Lähtekoodiga ja Vaba Tarkvara Liit 
ja koordinaatoriks X.

Täpsemalt Alvatali tegemiste kohta saate lugeda kodulehelt 
<http://alvatal.ee/>.


Ettevalmistus
-------------

Võtmepeo korraldamisel kasutame Sassaman-Efficient sarnast meetodit.

* osaleja saadab enda avaliku võtme korraldajale hiljemalt %d.%m.%Y;

* korraldaja koostab antud võtmetest võtmerõnga ja expordib selle;
* korraldaja koostab iga osaleja võtme IDst, primaarsest UIDist ja võtme
  sõrmejäljest nimekirja;
* korraldaja arvutab võtmerõnga ja nimekirja failide kohta md5 ja
  sha256 kontrollsummad;
* korraldaja saadab %d.%m.%Y võtmerõnga ja nimekirja failid ning 
  kontrollsummad iga osaleja primaarse UIDi e-posti aadressile signeerituna
  korraldaja võtmega ja kürpteerituna osaleja avaliku võtmega;

* osaleja veendub saabunud kirja korrektsuses ja kontrollsummade õigsues;
* osaleja kontrollib enda võtme korrektsust nii võtmerõngas kui ka 
  nimekirjas;
* osaleja prindib enda jaoks välja nimekirja ja mõlema faili kõik 
  kontrollsummad (võtmerõngast pole vaja välja printida);
* prinditud dokumendid on soovitatav signeerida käsitsi (nt allkirja 
  või mingi unikaalse raskesti taasloodava kujutisega);

**NB: NIMEKIRI JA KONTROLLSUMMAD PEAVAD OLEMA PRINDITUD, MITTE ESITATAVAD
TAHVLIS VÕI NUTITELEFONIS!**

* osaleja võtab võtmepeole kaasa:
  * prinditud nimekirja ja kontrollsummad;
  * vähemalt kaks kehtivat riigi poolt väljastatud pildiga isikut 
    tõendavat dokumenti (isikutunnistus, juhiluba, pass). Töötõend,
    pensionitunnistus, õpilaspilet vms ei ole arvestatav dokument;
  * kirjutusvahend (soovitatavalt mitte kergesti kustutatav);

Kohapeal turvaliseks signeerimiseks eraldi võimalust ei ole, seetõttu 
on soovitatav arvutit mitte kaasa võtta ja teha signeerimised hiljem 
turvalises kohas (nt kodus).


Korraldus
---------

* osalejad saabuvad kohale ~10 minutit enne kokkulepitud aega;
* korraldaja loeb ette võtmerõnga ja nimekirja failide kontrollsummad;
* iga osaleja kinnitab enda võtme korrektsust vastavalt nimekirja
  järjekorrale;
* osaleja veendub enda võtme korrektsuses ja loeb ette enda võtme ID
  ning kinnitab, et see on korrektne (sõrmejälge pole tarvis ette
  lugeda);
* teised osalejad teevad tema võtme juurde märke/linnukese, et võti on
  korrektne;
* pärast võtme õiguse kinnitamist liigub osaleja enda kohale 
  isikutuvastusrivis (täpsed juhised saad kohapeal);
* kui võtmete õigsus on kinnitatud, siis rivi ots voldib ennast kokku
  ja järjest käiakse läbi kõik rivis olevad isikud ning tehakse
  isikutuvastus;
* iga osaleja veendub tema vastas oleva isiku õiguses kontrollides
  kahte pildiga isikut tõendavat dokumenti;
* kui oled osaleja isikus kindel, teed enda nimekirjas antud osaleja
  võtme taha teise linnukese;
* pärast isikutuvastust tuleb nimekiri panna turvalisse kohta (st ei
  jäta tooli või laua peale);


Järeltöö/signeerimine
---------------------

* osaleja kontrollib turvalises kohas ja turvalise seadme taga olles
  võtmerõnga õigsust vastavalt kontrollsummadele ja impordib selle;
* seejärel veendub osaleja iga võtme õigsuses (sõrmejälje kontroll) ja
  signeerib võtmed, mille järel on nimekirjas kaks linnukest
  (kinnitatud on nii võtme õigsus kui ka isik);
* pärast signeerimist **EI LAE VÕTIT VÕTMESERVERISSE** vaid expordid
  signeeritud võtme ja saadad selle antud võtme primaarse UIDi e-posti
  aadressile;

> Kui soovid võid kontrollida ka iga UIDi e-posti aadressi korrektsust 
> eraldi, sel juhul pead signeerima iga UIDi eraldi ja saatma 
> signeeritud võtme vastava e-posti aadressi peale. Kuna antud protsess 
> on küllaltki aeganõudev, siis võid kasutada 
> [PIUS](http://www.phildev.net/pius/) nimelist tarkvara;

* e-kiri peab olema signeeritud osaleja poolt ja krütpeeritud võtme
  omaniku avaliku võtmega;