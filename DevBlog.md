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
_front-end_ -
lisas kategooria tag'id idee lehele, nüüd need on nähtavad. Lisas võimaluse eemaldada valitud kategooria (kui see valiti kogemata). Idee leht on ümber tehtud - autor on alati nähtav (anonüümse puhul "Submitted by: Anonymous", adminid näevad alati kõiki). Kui staatus on "On Vote", saab admin näha mitu inimest olid poolt või vastu.
### Nikita - 
_back-end/front-end_ - tegeles back-endi uuendustega ja aitas teistel.
### Adrian - 
_front-end/back-end_ - tegeles erroritega igal lehel, kontrollides et need ei segaks tööd. Ülesanne on pooleli, kuna kõik lehed pole veel valmis. Üritas teha nii, et 404 not found suunaks login lehele.
### Alina - 
_front-end_ - tegeles admin vaatega: Lisas "Ideas" nupu home page'ile. Lisas võimaluse signup lehelt minna login lehele. Tõlge on work in progress.
### Aleksandra - 
_front-end_ - tegi admin vaates valmis ideede tabeli, kus saab sorteerida ja filtreerida staatuse järgi. Voting lehel nüüd töötab "view description".
### Jonas - 
_front-end_ - kontrollis kogu veebilehte, lehed kaustas /a/. Kontrollis, et esimene API call on /me enne teiste callide tegemist ja lehtede renderdamist. Muutis headerit igal lehel, et see oleks ühtlane. Logout nupp saadab nüüd /v1/oauth/logout requesti.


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





17.06.25 (seitsmes päev)

Oh, noh täna me tegime ikka palju asju. Isegi päeva lõppus üritasime juba npm run build teha. Tegime ka korda githubi, nüüd kõikidel on sama build.
Aleksandra terve päev tegeles admin viewga - tegi users page valmis. Nüüd seal saab näha kõike registreeritud kasutajad. Vajutades mingi useri peale - saame näha kõike ideed mis olid tema poolt loodud. Nüüd ka võimalik vajadusel muuta kasutaja nimi ja eemaldada profiili pilti, kui see on NSFW. Lisatud superadmin scope, superadmin saab anda tava admini juurdepäsuõigused ja tava admin ei saa eemaldada õigused superadminilt. Need funktsioonid töötavad. 
Jonas tegi valmis nuppu "all users", et minna see lehele mida tegi Aleksandra. All users ja All ideas nuppud lisatud dropdown menuule (admin view).  Eemaldatud "Return to home" nupp dropdown menuust. Nüüd kui user soovib minna pealehele - vajutab "IDENDER" nuppu lehe keskel üleval. News block nüüd väiksem. 
Ksaveri tegeles cssiga - nüüd login ja signup lehed on samasuguse disainiga. Kui kasutaja vajutab "login" nuppule - enne kui tuleb vastus APIst tekkis loading ring mis näitab kasutajale, et uuesi vajutama "login" nuppu ta ei pea. "Voting" lehel kasutaja ja admin vaates nüüd nähtav kes tegi uut ideed ja category tags ka nähtavad (juhul kui oli valitud Anonymous - tava user näeb Anonymous ja admin ikka saab idee kaudu näha kes seda tegi). Header iga lehel nüüd on samasugune.
Alina üritas lõpetada tõlget, aga kuna ta pidi ootama meid - see on ikka pooleli. Usun, et homme saab valmis. Tehtud korda tõlge forgot password ja reset password lehtedel. 
Nikita aitas kõigile ja tegi ümber API meie vajadustele. 
Adrian oli haige. 

Verceli kaudu üritasime npm run buildi teha, aga seal tekkis päris mitu errori. Õnneks Nikita õhtul tegi seda korda. Homme plaanis muuta kõik ip-aadressid. 

Front-end: https://idender-staging.services.nvassiljev.com/
Back-end: https://api-staging.idender.services.nvassiljev.com/
Database: https://phpmyadmin.idender.services.nvassiljev.com/phpmyadmin/

Need on need mida nüüd kasutame productionis. 

Kuna klient (õpilane ei vastanud, kirjutasime Merike Saarele ja ta vastas suht kiiresti, aga kasut kahjuks väga polnud. Mure selles, et...ma pigem pastein siia kirja:

"Tere, Ksaveri!
Õpilastel on koolivaheaeg, seega ongi neid raske tabada.
palun suhtle nendes küsimustes meie infojuhiga: Jaak.Valgevali@tpl.edu.ee

Kui kirja teel selgusele ei saa, saame sel nädalal koolis kokku.
meie domeen on tpl.edu.ee, äkki saab ka selle äpi majutuse sinna panna, siis pole püsimakset vaja? (EDU.EE)

Tervitades,
Merike"


"Tere, 

Asi selles, et kuna meil praegu väga aktiivselt käib arendus me ei saa kuidagi kooli tulla. Oleme ülikoolis 9-16 ja lisaks sellele oma asjad ka. 
Jaakile ma varem olen kirjutanud ja ta ei vastanud mu kirjale. Me saame kogu projekti ümbertõsta [edu.ee](http://edu.ee/) domeenile ainult juhul kui domeeni haldaja seda lubab (me ei tea kes see haldaja on, aga loogika järgi see peab olema Haridus- ja Teadusministeerium). Te peate nendega juba suhtlema selles osas. Kui nemad lubavad siis äkki domeeni hostingu eest ei pea midagi maksma, aga kui see kogu asi ei õnnestu me saame paigaldada rakendust [idender.ee](http://idender.ee/) domeenile ja see hakkab maksma umbes 11,01€ aastas + back-endi serveri API hosting 8,60€ kuus. Front-endi hosting on õnneks tasuta. API hosting see [edu.ee](http://edu.ee/) domeeni puhul ikka tasuline. 
Nikita Vassiljev juba tasus 8,60€ API hostingu eest. 
Kui see sobib - me ettevalmistame väike juhendi kuidas ja kuhu te peate maksma tulevikus kui me anname üle."

"Tere!
Domeenidega tegeleb Jaak Valgeväli, palun kontakteeru.
Ta on asjast teadlik ning vastab.

Tervitades,
Merike"

Kirjutasime Jaakile kuigi on tunne, et ta ei vasta. It is what it is.


### Aleksandra - 
_front-end_- lõpetas admin view’s Users page’i: Näeb kõiki registreeritud kasutajaid. Vajutades kasutajale, näeb tema loodud ideid. Võimalik muuta kasutaja nime ja eemaldada NSFW profiilipilt. Lisatud superadmin õigused – superadmin saab anda tavaadminile õigused, aga tavaadmin ei saa superadmini õigusi eemaldada.

### Jonas - 
_front-end_ – tegi valmis "All Users" nupu, mis suunab Aleksandra loodud lehele. "All Users" ja "All Ideas" nupud lisatud dropdown menüüsse (admin view). Eemaldatud "Return to Home" nupp dropdown’ist – nüüd saab avalehele minna "IDENDER" nupuga (lehe ülaosas). News block väiksemaks tehtud.

### Ksaveri -
_front-end_ – parandas CSS-i: Login ja Signup lehed on nüüd sama disainiga. Loading ring enne API vastust (et kasutaja ei vajutaks login nuppu korduvalt). Voting lehel nüüd nähtav, kes idee tegi (anonüümse puhul näeb admin ikka tõelist autorit). Kategooria tag’id nüüd nähtavad. Header ühtlane kõikidel lehtedel.

### Alina -
_front-end_ – üritas lõpetada tõlke, aga pidi ootama teisi (eeldus, et homme saab valmis). Parandatud forgot password ja reset password lehtede tõlked.

### Nikita -
_back-end_ – aitas kõigil ja muutis API-d vastavalt meie vajadustele.

### Adrian -
Haige (ei osalenud täna).


## GENERAL:
N/A

## FRONT-END:

Admin view täiendused (kasutajate haldus, superadmin õigused).
UI parandused (dropdown menüü, news block väiksem, ühtlane disain).
Voting lehe täiendused (autorite näitamine, kategooriad).
Tõlked (forgot/reset password lehed pooleli, homme lõpetatakse).

## BACK-END:

API ümberehitus vastavalt uutele vajadustele.


PLANNED FOR NEXT DAY:

Lõpetada tõlked.
Oodata Jaagi vastust domeeni kohta.
Veenduda, et build töötab korrektselt.





# 18.06.25 (kaheksas päev)

Täna ei saa väga palju kirja panna, kuna mina (Ksaveri, kes tegeleb see blogiga) olin haige ja ei saanud osaleda, õnneks Nikita kirjeldas millega meie meeskond täna tegeles. 
Eile Nikita tõstsis terve koodi uue aadressile (see sama https://idender-staging.services.nvassiljev.com/) ja täna tekkis mure kõikidel - rakendus ei läinud tööle - Nikita ja Adrian tegelesid palju back-endiga ja teised ei saanudki midagi teha see tõttu. Küll aga nemad parandasid back-endi ja nüüd kõik toimib. Alina tegeles jälle tõlkega, Aleksandra ja Jonas tegelesid cssgiga ja disainiga. Homme on meie viimane päev, kui me saame midagi teostada ja muuta, kuna reedel juba toimub kaitsmine. 

## Hea üllatus - Jaak Valgeväli vastas! 
Aga tema vastus ei olnud just see mida me ootasime. 

## Siin on kirjad: 


"Tere


Ma pole siiani aru saanud, mis on see toode, mida meile pakute.


Et selguse jõuda on tarvis kokku saada. Lisaks minule on kindlasti vaja, et kokkusaamisel osaleks ka direktor. 


Kuna kooliaasta on kohe läbi ja ees puhkused, pole selleks palju aega jäänud. Samas on kooli lõpp eriti direktoril väga kiire aeg. Esmalt proovime leida talle sobiva aja. Kui see teada, tuleb teistel oma plaanid selle järgi seada.


Lugupidamisega

Jaak Valgeväli"


## Ja siin on meie vastus: 

"Tere, 

Merike Saar on kindlasti kursis. 
Me arendame praegu rakendust mis aitab õpilastele rohkem osaleda kooli elus. 
Põhimõtteliselt see on rakendus (veebipõhine), kus iga õpilane/õpetaja/koolitöötaja saab registreerida ja jagada oma mõtted/ideed, et kuidas kooli elu teha paremaks ja põnevamaks. 

Näiteks, õpilane loob endale kontot (sign up käib emaili kaudu, ja ainult @[tpl.edu.ee](http://tpl.edu.ee/) aadressi lõppuga), ja avaldab oma idee teha natuke rohkem aega söögipausiks. Idee läheb hääletamisele ja teised õpilased panevad “like” või “dislike”. Kui piisav arv inimesi hääletab poolt - läheb idee kooli juhtkonna arutlusele. Koolijuhtkond teeb lõpliku otsuse. 

Oleme TLÜ tudengid digitehnoloogia instituudist ja see on meie suveprojekt. 

Kutsume Teid, direktori ja Meriket sellel reedel (20.06) vaadata projekti kaitsmist. Kaitsmised algavad ca 10:30 A402 (astra maja, 4 korrus)  ja just meie kaitsmine peaks algama 11:00. Muidu võimalik tulla ka varem - 9:00 (A303, astra maja, 3 korrus). Meie kursusekaaslased ja DTI õppejõud/töötajad tulevad vaatama kuidas ja mis asi on iga meeskonnal arendatud. Meid on 8 meeskonna ja iga ühel on oma huvitav projekt. 
Saate tutvuda meiega ja rakendusega. 

Aga kui see aeg ei sobi Teile me ikka peame osalema kaitsmisel. Homme meil on viimane arenduse päev, ehk me kahjuks kuidagi ei saa teiega kokkusaada.  Me teeme valmis kogu dokumentatsiooni, juhendi jne ja saadame teile. Kui te otsustate, et see Teile sobib ja soovite ühendada meie rakendust oma subdomeeniga/domeeniga ([tpl.edu.ee](http://tpl.edu.ee/)) - me aitame sellega. Kui ei soovi - noh, pole hullu, kogu arendus on väga hea ja suur kogemus meie jaoks. 


Lugupidamisega, 

Ksaveri Petrov" 


Nüüd ootame. Loodame, et keegi nendest saab tulla reedel. 



## PLANNED FOR NEXT DAY:

Testimine, dokumentatsiooni ettevalmistus ja front-endile viimane lihv anda. 

# 19.06.25 (üheksas päev)

Täna oli viimane arenduse päev. Ksaveri tegeles terve päev dokumentatsiooniga. Jonas ja Aleksandra tegid kasutusjuhendi. Alina lõpetas tõlgega, css - borderid tehtud korda televoni vaates, ideas[id] kommentaari bug fix, IDENDERI logo muudetud (nüüd seal prantuse lippu värvid). Nikita aitas Alinale. Adrian ja Nikita - users page (admin view) bug fixes, useri block ja unblock, superadmin, õiguste üleadmine. 



