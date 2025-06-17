# 09.06.2025 (esimene päev).


Esimene päev lõppes enam-vähem hea tulemusega. Plaanis oli rohkem, aga esimene päev jah, ei olnud VÄGA produktiivne aga siiski okei. Takistuseks oli see, et me alustamise projektiga umbes lõuna paigal ja ei saanud kuidagi githubi tööle - kas ei saanud faile mergida omavahel või ei saanud kopeerida teise liikme koodi. Lisaks Alina läks ära umbes 12:20 ära - oli räägitud, et nii sama, põhjuseta (küll tal oli nagu põhjus - TRENN) ta ei lahku meie töökohast. Lubas, et üritab muuta oma treeningu ajakavat.  
Kliendiga kontakti polnud, võtame ühendust temaga 12.06.
Midagi tähtsamat muidu pole juhtunud täna, alustame tööga ja vaatame kuidas läheb. 


### Ksaveri 
-_front-end_ - landing page, päevikud ja blog.
### Nikita, Adrian 
-_back-end_ - MySQL, API. 
### Alina 
- N/A.
### Aleksandra
-_front-end_ - create sign up page, mock-up.
### Jonas 
-_front-end_ - create login page. 

## GENERAL:
Jiras tehtud SCRUM tabel ja jagatud ülesanded esimeseks päevaks. 


## BACK-END:

Oli tehtud eraldi phpmyadmin (MySQL) andmebaas just IDENDERi jaoks.
API endpointi kirjutamine ja püstitamine (oauth). 


## FRONT-END:

[Next.js](http://next.js/) projekt initsialiseeritud ja jagatud laiali rühmas. 
Mock-upi ülesehitamine algus.
Landing page - tehtud. 
Sign up ja Login lehed - alustatud, WIP. 



## PLANNED FOR NEXT DAY: 

Teha login ja signup lehed lõppuni - front-end.
APId töökorras ja on võimalus luua sessioone - back-end.
Database-simulator unustatud ja päris andmed sisestatud andmebaasi phpmyadminis. 





# 10.06.20 (teine päev).


### Ksaveri -
 N/A.
### Nikita, Adrian -
 _back-end_ - andmed sisestatud andmebaasi, oauth tehtud lõppuni. APId ühendatud andmebaasiga. 
### Alina -
 _front-end_ -signup tehtud lõppuni, terve leht töötab korralikult. 
### Aleksandra -
 _front-end_ - microfile leht tehtud lõppuni (microfile - user settings, tegemata lõppuni)
### Jonas -
 _front-end_ - login lehe ja signup lehe funktsionaalsus ja töövõimekus. Jälgis kuidas andmed renderiksid. 

## GENERAL: 

N/A. 





## PLANNED FOR NEXT DAY:

Teha lõpuni kõik mis oli tegemata täna. 
Teha Create my ideas page 
Create “new idea” form
Create voting page. 
API oauth (kontroll, testimine). API kirjutamine andmete kättesaamiseks. 
Api for voting





# 11.06.25 (kolmas päev).


Täna jätkasime eilse tööga ja kõik oli korras. Kõik töötasid oma tempos, lõppuks kõik eesmärgid mis olid plaanitud tänaseks - tehtud. Isegi natuke rohkem jõudsime teha.  CORS back-endis - tehtud korda. Nüüd kui user on logitud sisse - session enam ei alga uuesti kui ta liigub ühest lehest teisele - alles kui vajutab “logout” - session lõppeb. Üldiselt back-endis peaaegu kõik endpointid on tehtud, nüüd ka vaja need testida ja vajadusel muuta. Muidu front suhtleb hästi back-endiga ja mingid tõrged ei ole täheldanud. Kõige ebamugavam oli see, et päeva lõpus 4 tunnine töö frontis (marsruutide muutmine, koodi ümberkirjutamine, packagite nime muutmine jne) oli peaaegu kaotatud, kuna git pulli abil arvutis tekkis vana fronti versioon. Õnneks restorisime git pop kaudu ja oli korras. Meeskonnas kõik korras, iga üks tegi oma töö korralikult ja ilma suure muredeta. Kliendiga ühendust polnud.


### ## Ksaveri -
 _front-end_ - new idea page tehtud, marsruudid muudetud, lehed omavahel seotud.
### Nikita, Adrian -
 _back-end_ - CORS, API endpoindid ja nende testimine, andmebaas tühjaks tehtud ja uued andmed sisestatud. 
### Alina -
 _front-end/back-end_ - OTP süsteemi loomine, create my ideas page.
### Aleksandra -
 _front-end_ - idea voting page, fetch user data from API.
### Jonas -
 _front-end_ - tegeles login page lõppuni, home page tehtud. 


## GENERAL:

N/A


## BACK-END:

CORS.
API endpoints and tests. 
New data to database.
OTP.


## FRONT-END:

New idea page.
Routes changed.
Idea voting page.
OTP.
Create my ideas page.
Login page.
Home page changed.
fetch user data from API.


## PLANNED FOR NEXT DAY:

Kontrollida ja testida kõik lehed mis meil on.
Kontrollida API, et fetchida kõike. 
Kontrollida, et vead tekivad kuskil või mitte. 
Front-endi struktuur. tehtud
Disain.
Like & dislike süsteem.
Kommentaarid. 
Alustada tõlkemisega eesti ja prantsuse keele. 





# 12.06.25 (neljas päev).

Päev algas sellega, et nagu eile ja üleeile - jagasime ülesanded omavahel ja alustasime tööga. Testisime lehed, täiendasime need, APIde kontroll ja muutmine.
 Erinevad vead tekkisid täna: Aleksandral tekkis kuskilt valge vertikaalne bar lehe keskel kui ta refreshis lehti, minul (Ksaveri) koguaeg kadusid ära kommentaarid kui refreshisin lehti - aga sellega aitas isLoading state, Nikital ja Adrianil olid tõrged andmebaasiga ja jälle CORSiga jne.
Disainiga me täna ei tegelenud ja tekib küsimus - kas praegu on üldse õige aeg sellega tegeleda. Arvatavasti seda me jättame lõpuks. Like & dislike süsteem on pooleli, seda me lõpetame homme ära. Kommentaarid tehtud ja töötab lisamine aga eemaldamine mitte - mure CORSiga, Nikita ja Adrian ei jõudnud seda korda teha täna. Nad ka üritasid andmebaasis lisada tõlge table, aga see ka jäi pooleli.  Alina ka alustas tõlkemisega, aga SEE KA praeguseks on pooleli. 


### Ksaveri -
 _front-end_ - ideas/:id page tehtud korda, nüüd pärast idee “CREATE”timist suunab useri lehele, kus ta näeb oma postituse staatust (0 - created/pending moderation, 1 - On voting, 2 - Pending school administration decision, 3 - Approved, 4 - Declined(by school), 5 - Declined(moderation). Samal lehel ka võimalik lisada kommentaare, lisatud vote counter mis on nähtav ainult admin vaates, lisatud status change feature. isLoading state lisatud
### Nikita, Adrian -
 _back-end_ - lisatud keele setting MySQLi. /voting ja post /voting:id endpoindid. 
### Alina -
 _front-end_ - alustas tõlgemisega.
### Aleksandra -
 _front-end_ - isLoading state lisatud kõigele authenticated lehtedele, nüüd seal on ilus loading ring.
### Jonas -
 _front-end_ - isLoading sarnane Aleksandra eesmärgiga, Home page valmis, “ideas” block eemaldatud, “news” on suurem, dropdown menu for “user” icon - nüüd seal tekkivad “my ideas” ja “my profile”, uus nupp - voting page lisatud ja nüüd asub “new idea” nuppu kõrval. 


## GENERAL:

N/A

## BACK-END:

Keeleseadistused MySQL-i lisatud.
Lisamisel /voting ja POST /voting/:id endpointid.
CORS-i ja andmebaasiga probleemid (pooleli).
Tõlgete tabeli lisamine andmebaasi (pooleli).


## FRONT-END:

Parandatud ideas/:id leht (suunamine peale postitust, staatuse kuvamine, kommentaarid, admini vaade, isLoading state).
Kommentaaride kadumise probleem lahendatud.
Lisatud isLoading state kõigile autenditud lehtedele.
Parandatud vertikaalne valge riba lehe keskel.
Koduleht muudetud (uudised suurem, ideed eemaldatud).
Kasutaja dropdown menüüsse lisatud "My Ideas" ja "My Profile".
Lisatud "Voting Page" nupp.
Alustatud tõlkimisega (pooleli).
Like/dislike süsteem pooleli.
Kommentaaride eemaldamine ei tööta (CORS tõrge).
Disainiga ei tegelda, jäetakse hilisemaks.


## PLANNED FOR NEXT DAY:

Ei leppinud kokku, vaatame jooksvalt. 





# 13.06.25 (viies päev).

Täna me tegime päris mitu asju korda ja sellepärast on väga hea meel. Alina peaaegu lõpetas tõlkega ja varsti meie veebileht toimub kõik 3 keeles. 
Küll tekkised jälle probleemid CORSiga, kommentaari kustutamisega olid mured - “Requested resource was not found!” teade tekkis iga kord. Nüüd see toimib. Ja lisaks admin vaates saab kommentaari kustutada. Admin ka näeb millal see oli kustutatud, kes oli kommentaari looja ja admin ka näeb kes tegi postitust, kui oli valitud “anonymous”. 
 Oli muudetud CORS mis puudutas idee staatuse muutmist - nüüd see toimib korrektselt ja ei viska vea ette. Muudetud ka staatuse loogika - nüüd ei saa valida ükskõik mis staatust vaid saab idee staatuseid järjestikku muuta. See tähendab, et näiteks kui idee on just loodud, saab sellele määrata staatuse "On Voting" või "Declined"
.
Muutsime ka front-endi struktuuri - nüüd kõik lehed (autentitud) asuvad [lang] kaustas ja iga lehel on oma mingi lühike nimi. 
Aleksandra veel tegutseb “forgot password” funktsiooniga, kuna seal oli midagi valesti APIs. Nüüd APIga peab olema kõik korras ja ta saab jätkata oma ülesandega esmaspäeval. 


### Ksaveri -
 _front-end_ - staatuse loogika ja toimimine, kommentaari kustutamine, admin vaate kontroll kommentaare ja idee osas. 
### Nikita -
 _front-end/back-end_ - aitas Alinale, forgot password API endpoint, status change CORS, language change API endpoint.
### Adrian -
 _front-end/back-end_ - [lang], aitas Ksaverile, veade kontroll.
### Alina -
 _front-end/back-end_ - my profile page tõlgetud, aitas Nikitale language change APIga.
### Aleksandra - _front-end_ - forgot my password leht (pooleli, kuna API ei olnud valmis), lehtede nimed muudetud.
### Jonas -
 _front-end_ - My ideas page, nüüd kui vajutada mingi ideele - läheb ta lahti uuel lehel. 


## GENERAL:

N/A

## BACK-END:

CORS-probleemid kommentaaride kustutamise ja staatuse muutmisega said parandatud.
Muudeti staatuse muutmise loogikat serveris – lubatud ainult järjestikused muutused.
API endpointid keele muutmiseks ja parooli taastamiseks said parandatud.

## FRONT-END:

Parandatud kommentaaride kustutamine admin vaates - nüüd näeb admin ka kustutamise aega, kommentaari autorit ja postituse tegijat (ka “anonymous” puhul).
Idee staatuse muutmine töötab korrektselt - võimalik ainult lubatud staatused vastavalt loogikale.
Front-end struktuur muudeti - kõik autentitud lehed asuvad nüüd [lang] kaustas.
Parandatud kommentaaride kustutamise viga.
“Forgot password” leht on pooleli - API probleem lahendatud, töö jätkub esmaspäeval.


## PLANNED FOR NEXT DAY:

My profile leht - upload profile picture.
Get the preferred language API.
Be able to save your language and profile picture with “update” button. 
Lõpetada forgot password lehti. 
Home page - kontroll.





# 16.06.25 (kuues päev)

Kuues päev läks väga hästi, jõudsime teha palju. 
Adrian tegeles erroridega iga lehel - vaatas, et nad ei sega meile. Muidu see ülesande on pooleli praeguseks, kuna kõik lehed ei ole veel valmis. Üritas ka teha nii, et 404 not found redirektib login lehele.  
Ksaveri poolt on lisatud category tags idee lehele, nüüd see on seal nähtav. Lisatud võimalus eemaldada valitud kategooria (näiteks kui see oli valitud kogemata). Idee page on reworked - nüüd autor on alati nähtav (kui anonüüm - siis "Submitted by: Anonymous", adminid ikka näevad kõiki). Viimane asi - kui status "On Vote" - admin saab näha kui palju inimesi olid vastu v poolt. 
Alina tegeles admin vaatega - "Ideas" nupp oli lisatud home pagil. Lisatud ka võimalus signup lehest minna login lehele. Tõlge work in progress.
Aleksdandra tegi admin vaates valmis kõik ideede tabeli - seal saab sorteerida ja filtreerida kõik ideed staatuse järgi. Voting lehel - nüüd "view description" töötab. 
Jonas - terve veebileht, lehed kaustas /a/ folder - kontrollis, et esimene call APIs on /me enne kui ta teeb kõik teised callid ja renderib lehti. Tegeles ka ühe suure headeriga iga lehel, et oleks ühtlane. Logout nupp - kui vajutatud, saadab /v1/oauth/logout requesti. 
Nikita tegeles back-endi uuendusega ja aitas vahepeal kõigile. 
Päeva lõppus tekkis mure - pullisime gittist Alina koodi ja tema osa töötas korralikult. Kui pullisime Jonase osa - Alina kood täiesti kadus ära kuna Alina ja Jonas töötasid samal lehel. Õnneks me saime seda korda suht kiiresti. Ja veel üks probleem - meie klient üldse ei vasta meie kirjadele. Asi selles, et me ei saa production stageli minna kuni kliendi poolt on räägitud subdomeeni (tpl.ee) haldajaga. Kuna klient on tpl õpilased üritasime ka kirjutada Merike Saarele. Ootame vastust. 

### Ksaveri - 
**front-end** - lisas kategooria tag'id idee lehele, nüüd need on nähtavad. Lisas võimaluse eemaldada valitud kategooria (kui see valiti kogemata). Idee leht on ümber tehtud - autor on alati nähtav (anonüümse puhul "Submitted by: Anonymous", adminid näevad alati kõiki). Kui staatus on "On Vote", saab admin näha mitu inimest olid poolt või vastu.
### Nikita - 
**back-end/front-end** - tegeles back-endi uuendustega ja aitas teistel.
### Adrian - 
**front-end/back-end** - tegeles erroritega igal lehel, kontrollides et need ei segaks tööd. Ülesanne on pooleli, kuna kõik lehed pole veel valmis. Üritas teha nii, et 404 not found suunaks login lehele.
### Alina - 
**front-end** - tegeles admin vaatega: Lisas "Ideas" nupu home page'ile. Lisas võimaluse signup lehelt minna login lehele. Tõlge on work in progress.
### Aleksandra - 
**front-end** - tegi admin vaates valmis ideede tabeli, kus saab sorteerida ja filtreerida staatuse järgi. Voting lehel nüüd töötab "view description".
### Jonas - 
**front-end** - kontrollis kogu veebilehte, lehed kaustas /a/. Kontrollis, et esimene API call on /me enne teiste callide tegemist ja lehtede renderdamist. Muutis headerit igal lehel, et see oleks ühtlane. Logout nupp saadab nüüd /v1/oauth/logout requesti.


## GENERAL: 

N/A


## FRONT-END:

Parandatud errorite kuvamine lehtedel.
Lisatud kategooria tag'id ja nende haldamine idee lehel.
Idee leht ümber tehtud - autorid on nüüd selgelt nähtavad.
Admin vaates täiustatud ideede tabel (sorteerimine ja filtreerimine).
Voting lehel töötab nüüd "view description".
Lehtede struktuur ühtlustatud, headerid ühtlased.
Logout nupp saadab õige API requesti.


## BACK-END:
Nikita uuendas back-endi ja aitas teistel probleemide lahendamisel.


## PLANNED FOR NEXT DAY:

Oodata kliendi vastust subdomeeni kohta.
Jätkata tõlkimist.
Veenduda, et kõik lehed töötavad pärast viimaseid muudatusi.
Kontrollida, et kõik API callid töötavad korrektselt.



