

**Postitus (09.06.25 18:10)**
--------

- Esimene päev oli päris suur sisseelamise kogemus, me installisime oma seadmetele vajalikud algsed komponendid ja vajatavad failid/rakendused.
- Samuti ka kinnitasime oma rollid meeskonnas, nt mina tegelen peamiselt frontendi arendusega ja selle backendiga põimimisega.
- Lõime ka Jira keskkonnas agile süsteem, kus jagasime ja määrasime endale ülesandeid, mina võtsin endale login-lehe loomise ja selle sidumise backendiga, et saaks testima hakata, testimislehe loomise, millega saaksime kiirelt navigeerida oma loodud lehtedele
- Samuti võtsin enda peale ka Home-lehe loomise.
- Koostöö meeskonnaga esimesel päeval sujus ladusalt, ülesanded said kiirelt jagatud ning saime kiirelt tööle hakata. Aeg-ajalt oli vaja üksteiselt kiireid küsimusi küsida või midagi arutada ning needki väga kiirelt ja ladusalt läksid, alguses suhtlesime set-up-protsessikäigus väga tihedalt omavahel, et veenduda, et me kõik saaksime samamoodi installeeritud.

Peamine sündmus täna oli kindlasti algne sisseelamine ja ühiselt vajamineva installimine, sest see tõesti tekitas suurema projekti alustamise tunde.
Üks peamisi avastusi minu jaoks oli ilmselt next.js-i komponendid, paljusidki neist oli üllatavalt lihtne kasutada, nagu näiteks <Link></Link>, mida proovisin kasutada Router.route() asemel, mis vajas sarnaselt ainult lingitava lehekülje failiasukohta.
Peamine tänane kogemus oli esimeste lehtede loomine vebisaidi jaoks ning nende arendamine. Need veel ei näinud täiesti valmis välja, kuid selle parandame hiljemalt homme ära.
Tänane peamine nurjumine ilmselt oli githubi faile uuendades puuduvate dependencies'te otsimine, sest osad meist olid lisanud mõnesid uusi vajalikke rakendusi, järgmine kord suhtleme selgemalt ja küsin teistelt, enne kui hakkan otsima neid puuduvaid asju.

 

**Postitus (10.06.25 16:08)**
-----------

Täna tegelesin põhjalikumalt meie peamiste lehtede visuaaliga ning lõpetasin muuhulgas login-lehe visuaalse poole ning valmistasin seda ette backendiga ühendamiseks.
Tänane päev oli eilsest palju erinevam, sest ühel meie grupikaaslasel ei olnud võimalik hommikul ilmuda, mistõttu pidin võtma enda peale mõned tema vastutused, nimelt arendasin edasi ja lõin spetsiifilisi lehti ning jagasin ära ülesandeid meie grupi vahel.
Ülesannete jagamine ja grupikaaslaste haldamine oli minu jaoks päris keeruline ning arvan, et oleksin pidanud isegi rohkem nendega täna suhtlema, et me rohkem samal joonel oleksime, ütleksin, et seda võib pidada minu tänaseks nurjumiseks.
Sai lõpetatud ka eelnevalt mainitud testimisleht, mis polnud küll midagi erilist, aga selle sai ka vähemalt muude tähtsamate asjade tegemise vahel mul lõpetatud ning nüüd said kõik seda kasutada oma lehekülgede kontrollimiseks ja testimiseks. 
Nagu mainitud sai, hakkasin valmistama ette login-lehe ja andmebaasi vahelist ühendust, mis võttis mul suhteliselt kaua, sest ma next.js-i dokumentatsiooni järgides leidsin, et nende pakutav lahendus ei klappinud päris meie implementatsiooniga ning pidin natuke midagi muud leiutama ning grupikaaslaselt abi küsima, kes oskas mind andmebaasiühendusega seonduvate küsimuste osas väga hästi aidata.

Täna sai tehtud ka palju väiksemaid uuendusi, muutsin lehti üldiselt mobiilisõbralikumaks, sest meie idee ongi, et see on peamiselt koolis ja kodus õpilaste jaoks kasutamiseks, kes kõik kasutavad peamiselt nutitelefone, mistõttu klient telliski meilt mobiilisõbraliku rakenduse.
Ülejäänud päeva sujus koostöö üleüldiselt edukalt, kuigi oli natukene kiirem meil ilma ühe meeskonnaliikmeta, usun, et saime sellega väga edukalt hakkama.
Minu tänane avastus oli ilmselt põhjalikum süvenemine rakendustesse nagu Zod ja Bcrypt, mida rakendasin login-lehe tarvis sisselogimisprotsessi haldamiseks.
Päeva peamine sündmus minu jaoks täna oli kindlasti meeskonna juhtimine kaasliikme puudumisel, mis oli natuke keeruline, aga väga kasulik kogemus.
Päeva peamine kogemus tähtsate lehtede töölesaamine, mis oli väga rahuldav kogemus ning andis juurde kõvasti motivatsiooni projekti lõpetamiseks, sest on palju lihtsam lõppu ette kujutada kui on juba mingisugune lõpusarnane visuaalne külg olemas.



**Postitus (11.06.25 18:31)**
-------------

Tänane päev oli üsna tihe, pidime palavikuliselt valmis saama peamised ühendused andmebaasi ja veebilehtede vahel, et meie ülejäänud meeskond saaks juba backendi läbi frontendi testima hakata (Eile sai testimisi tehtud Postmanis, aga vaja on ka päris veebilehel veenduda, et arendus saaks tempokalt jätkuda).
Lõin peamisel login-lehel ühenduse andmebaasiga ning koos meeskonnaliikmetega testisime seda põhjalikult ning veendusime, et olime minupoolsel frontendil ja nendepoolsel backendil küpsisefailid ja SID (Session ID) korrektselt implementeerinud, ja pärast paari muudatust tundus, et saime kõik tööle nagu vaja.
Avastasin ka, et minu loodud Home'leht ei olnud üldse mobiilisõbralik, sest lehe Header kattis mobiilivaates ära suure osa lehe sisust, mistõttu hakkasin sellega palavikulislt tegeleme, et saaks selle korralikult tööle, mille järel võtsin ette ka kõik teised lehed, et need põhjalikult ülekontrollida ja veenduda, et need oleks meie vajadustele vastavalt mobiilisõbralikud. Kuna mitmed teised meeskonnaliikmed testisid veel sisselogimist ja tegid sellel ja paaril teisl lehel väiksemaid muudatusi, ootasin kuni päeva lõpuni, et oma tehtud muudatudes githubi pushida, ennem tõmbasin uuendused oma seadmesse ning sisestasin sisse kõik oma tehtud muudatused ning veendusin, et implementeerides nende tehtud muudatusi koos minu parendustega töötab nagu peab.
Samuti sai muudetud ümber ka meie veebilehe struktuur, et see sarnaneks rohkem lõpliku versiooniga, muuhulgas näiteks grupeerisime ära veebilehed, millele peaks pääsema ligi igaüks ning lehed, millele saamiseks pead olema autentitud süsteemi poolt. Pärast nende muudatuste tegemist tegin veidi ümber ka kõiki vajalikke linke ja nuppe, et need õigesti viiks uutele ja muudetud vanadele lehtedele.
Tänane nurjumine leidis aset Visual Studio Code ja GitHubi vahelise ühendusprobleemi näol, nimelt oli konfiguratsioonis tekkinud viga, mistõttu pidin failid algul manuaalselt päeval üles laadima, ning siis parandasin selle vea ära ning uuendasin faile taaskord otse Visual Studiost. 
Avastasin enda joks, et git-i on palju lihtsam kasutada terminalist kui rakendusest tihti, sest terminalis ei pea sa otsima mingeid nuppe, mis teevad mingeid kindlaid funktsioone (ning tihti nende hulgas ei ole mõnesid tähtsaid funktsioone nagu näiteks git stash).




**Postitus (12.06.25 16:04)**
-------------

Täna sai Home-leht suuresti ümber tehtud. Alustuseks liigutasime ideede sektsiooni ära oma lehele ning implementeerisin uudiste kuvamise. 
Samuti lisasin Home-lehele lehe visuaalse stiiliga sobiva profiilinupust avaneva "drop-down" menüü, millest saab liikuda oma profiilile ja sellel muudetavatele sätetele ja lehele, kust näed oma esitatud ideid ja nende staatust.
Samuti kulus üsna palju aega sellele, et uudiseid fetchida otse serverist ja sööta lehele loetaval kujul, see sai valmis, aga igaks juhuks peaks homme seda veel paar korda testima.

Rääkides testimisest, lehe testimise ajal avastasin, et kui lehel pole uudiseid, mida kuvada, siis lehe sisu laius vajub kokku, mis loomulikult ei näe hea välja, sest osad nupud on üksteise otsas.
Seda võib küll pidada minu tänaseks peamiseks sündmuseks ja nurjumiseks, ausalt öeldes, oli see viga isegi natukene humoorikas.
See sai lahendatus sellega, et sättisin lehe detailide positsioone üksteise suhtes ning seadsin lehe sisule minimaalse laiuse (sõltuvalt ekraani suurusest), et sellist mure ära hoida.
Selle järel leht kuvas edukalt nagu peakski.

Samuti sai tehtud ka palju muudatusi Home-lehel ja paaril teisel lehel paljusid väiksemaid muudatusi, et kõik töötaks meie uuema struktuuriga ning sobiks minu loodud hiljutiste muudatustega.

Peamine avastus täna oli õppimine, kuidas efektiivselt "drop-down" menüüd täisfunktsionaalseks teha.
Tänane kogemus oli üsna kiire ja efektiivne õppimine ja probleemilahendamine, töö käigus õpib väga palju väga kiiresti.


**Postitus (13.06.25 17:12)**

Täna keskendusin peamiselt eile valminud uudiste kuvamise testimisele. Proovisin läbi erinevad olukorrad, sh olukorra, kus uudiseid pole – seekord jäi lehe sisu korrektselt paika ja midagi kokku ei vajunud. 
Väike võit! Samuti tegin väikese muudatuse uudiste fetchimise loogikale, et see oleks paindlikum ja kergemini laiendatav tulevikus, näiteks kui peaks tekkima vajadus uudiste filtreerimiseks.

Päeva jooksul toimus ka meeskonnaga arutelu, kuidas paremini struktureerida kasutajate ideede haldust. 
Sai loodud arutelu põhjal sedamoodi, et igal ideel oleks oma lehekülg, mis sisaldab infot ja tegevusnuppe – see aitaks paremini säilitada loetavust ja muuta ideede haldamise intuitiivsemaks nii tavakasutaja kui administraatori jaoks. 
Mõtlesime läbi ka oma järgmised sammud ja leppisime kokku, et lähme järgmine nädal selle arendusega edasi.

Peamiseks avastuseks täna võib pidada seda, kui oluline on testides läbi mõelda kõikvõimalikud edge case’id. 
Kui oleksin eile sellele rohkem tähelepanu pööranud, oleksin täna saanud keskenduda juba uuele funktsionaalsusele. 
Selle põhjal võin öelda, et järgmisel korral tasub kindlasti veidi rohkem aega kulutada võimalike probleemide läbi mõtlemisele enne kui kood reaalselt valmis kirjutada.

Lisaks tajusin selgelt, kui palju kiirem ja tõhusam on probleemide lahendamine siis, kui arutelu toimub meeskonnas reaalajas – mitmed küsimused said minutitega lahendatud, mis kirja teel oleks tõenäoliselt võtnud poole päeva.

Kokkuvõttes oli täna vähem koodi ja rohkem selgust. Avastus oli see, kui palju võib kasu olla pisikestest, kuid läbimõeldud muudatustest – nii koodis kui ka tiimi koostöös


**Postitus (16.06.25 16:11)**
--------

Samuti sai ümber tehtud uudiste kuvamine, muutsin ümber nii, et näiatakse vaid viit kõige hiljutimast uudist kodulehel ning samuti on uudistel kirjas ka nende avaldamiskuupäev.
Sai sellele lisatud ka error handling, mis annab teada, kui on viga uudiste laadimisel või kui uudiseid ei ole. Sai tehtud ka paljusid väiksemaid Home-lehe ja uudiste kuvamise parendusi.
Tegin ümber ka Home-lehe päise, mis nüüd lisaks uuele funktsionaalsusele kuvatakse iga lehe kohal, mis kuulub autentitud lehtede kausta, selle jaoks oli tarvis luua layout fail, mis kuvaks päise igal vastaval lehel ning päisest teha komponent, mida layout kutsuks välja lehtedel.
Ühtlustasime meeskonnaga ka oma installitud vahevara, sest vahepeal oli paar lisandunud.

Tänane peamine sündmus oli kiire arutlus meeskonnaga selle üle, kas uudiste all peaks kuvama täpset avaldamishetke või piisab vähemast, lõpuks jäime selle juurde, et piisab kuupäevast, sest kellaaegadega pole õpilastel midagi teha.
Tänae avastus oli next.js-i layout.tsx- ja components-süsteemi pareemini mõistmine, õppisin, et on võimalik luua layout faile erinevate lehtede või kaustade jaoks, mis käituvad erinevalt ning saavad kutsuda sõltuvalt lehest erinevat sisu.
Tänane kogemus oli üsna vaikne, aga tegus.
Tänaseks nurjumiseks võib pidadavähest kommunikatsiooni, usun, et oleksin võinud täna rohkem meeskonnaga konsulteerida, et probleeme kiiremini lahendada.
 

**Postitus (17.06.25 16:06)**
--------
Täna keskendusin peamiselt kasutajaliidese täiustamisele ja väikestele, kuid olulistele funktsionaalsustele.

Muutsin uudiste plokki kodulehel kompaktsemaks, et säästa ruumi ja parandada kasutajakogemust. Algselt arvasin, et see on lihtne muudatus, kuid avastasin, et uudiste plokk kasutas jäiga kõrguse süsteemi, mis põhjustas tühja ruumi väiksematel ekraanidel. Lahendasin selle, muutes kõrguse dünaamiliseks sisu põhjal. See õpetas mulle, et isegi "lihtsad" visuaalsed muudatused võivad nõuda ootamatuid tehnilisi lahendusi.

Samuti tegin IDENDER logot päises klikitavaks, mis suunab kasutaja tagasi avalehele. See näiliselt väike muudatus tõi esile huvitava detaili: meeskonna liikmed olid erinevatel arvamustel, kas see peaks olema nupp või lihtsalt link. Lõpuks leppisime kokku nupu lahenduses, sest see pakub selgemat kasutajakäitumist.

Admin vaate muudatuste tegemisel (eemaldasin "Tagasi avalehele" nupu ja lisasin "Kõik ideed" ning "Kasutajad" nupud) tuli välja, et meil on mõningane ebakõla komponentide ühtse stiili osas. Otsustasime koos luua ühtse nuppude stiiliraamistiku, et vältida tulevikus selliseid olukordi. See näitas, kuidas väikesedki tehnilised otsused võivad viia meeskonna laiemate protsesside täiustamiseni.

Logout nupu implementeerimisel (/v1/oauth/logout päring) sain aru, kui oluline on dokumentatsioon. Algselt eeldasin, et API töötab kindlal viisil, kuid avastasin, et see nõuab täiendavaid päiseid. See kogemus meenutas mulle, et isegi kui kood töötab minu masinas, ei pruugi see alati töötada tootmiskeskkonnas nii nagu oodatud.


**Postitus (18.06.25 16:21)**
--------

Täna päev kujunes üllatavalt produktiivseks, kuigi alguses tundus, et tegemist on vaid rutiinsete ülesannetega.

Hommik alustasin parandusega, mida eile ei jõudnud lõpule viia - logout funktsionaalsus andis ikka veel errorit mõnel juhul. Avastasin, et probleem seisnes session cookie kustutamise loogikas. Pärast põhjalikumat debugimist leidsin, et serveripoolne tühjendamine ei toimunud korralikult, kui kasutajal oli mitu samaaegset sessiooni. Lahendusena lisasin täiendava kontrolli, mis kustutab kõik aktiivsed sessioonid.

Seejärel tegelesin admin vaate täiustamisega. Lisasin "Kasutajad" nupu juurde ka "Lõik ideed" vaate, mis kuvab kõik eksisteerivad ideed ja laseb neid filtreerida staatuse põhjal.

Pärastlõunal toimunud planeerimiskoosolekul tekkis elav arutelu, kas uus ideede või kasutajate nimekirja vaade peaks olema kättesaadav ka tavalistel kasutajatel. Leppisime, et see on ainult administraatoritele, sest kasutajad saavad oma spetsiifilisi ideid jagada ka lingiga.

Täna proovisin uut töövoo meetodit: 45-minutilised fookusblokid vaheldumisi 15-minutiste pausidega, kus jõin vett. Tundsin, et vaimne väsimus oli oluliselt väiksem kui tavaliselt samal ajal.

Tundub, et just need "väikesed" päevad, mil tegeled näiliselt ebaoluliste detailidega, annavadki kõige rohkem õppetunde. Täna sain selgemalt aru, kuidas tehnilised otsused mõjutavad otseselt kasutajakogemust ja kliendisuhteid.
