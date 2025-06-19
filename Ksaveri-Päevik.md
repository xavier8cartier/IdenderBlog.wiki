## 09.06.25
Esimene päev hakkas pihta. Olen entusiastlik ja full of energy. Väga ootasin seda hetki, kui me päriselt hakkame midagi kirjutama ja tegema - kõik need õppeained nagu sissejuhatus infosüsteemidesse ja interaktsiooni disain küll on väga vahvad ja kasulikud, aga oli ikka igav. Aga see selleks, nüüd keskendun projekti arendamise osas. 

Oli tehtud JIRAs SCRUM tabeli eesmärgid ja pean ütlema - väga mugav süsteem see on, saab vaadata ja jälgida kes mida teeb. 
[Next.js](http://next.js/) kasutamine - mul polnud kogemust see frameworkiga, aga Nikital oli. Isegi Nikita on ainuke kes töötas varem sellega. Õnneks ta teab ja oskab kasutada seda frameworki hästi, aitab meile kõigile. Mina töötasin Landing Page (home page) kallal. Ja ainult vaatan otse, et seda raamistiku teha endale selgeks. Lisaks koos Aleksandraga leidsime VSC head extensioni nagu mobileview, mis kohe VSCs näitab kuidas meie veebileht näeks välja nutitelefoni ekraanil. 

Praegu ma olen ka sujuv rollis - kui vaja hakkan tegelema back-endiga, kui front-endis kedagi pole tarvis - olen seal. Sama ajal tegelen Blogiga, vastutan dokumentatsiooni kirjutamise eest ja jälgin, et kõik teised teeksid nii nagu ütleb Nikita. Nikita on praegu HOD (Head of Development) kuna tal on kõige rohkem kogemust mõnede projekti arendamisega. 

Kliendiga mingit ühendust polnud. 

Muidu väga huvitab mis ootab meid ees, kuna me ei töötanud kordagi veel nagu üks meeskond. Loodan, et saame kõik teha koos!

## 10.06.25
Täna kahjuks mind polnud kohal, kuna oli vaja vanaema viia arsti juurde - esialgu mõtlesin, et see ei võta palju aega, aga olin haiglas kokku umbes 3 tundi ja siis ei olnud juba mõtted kooli sõita, kuna aeg oli 14:06 siis kui hakkasin vanaemad vanemate juurde viia. 
Õnneks Nikita mulle rääkis mida nad tegid täna ja ta ei olnud üldse rahul, kuna Aleksandra, Alina ja Jonas ei täitnud oma eesmärki, miks nad seda ei teinud - kahjuks ei oska ma öelda. Nikita ütles, et tahab, et kõik oleksid homme kohal raudselt kell 9:00. Muidu arusaadav, kuna ta kardab, et me ei jõua projekti lõppu viia, aga ikka üritame. Homme juba saan kirjutada rohkem homse päeva kohta - ikka olen kohal. 

## 11.06.25
Huvitav päev täna oli - jõudsime teha päris mitu asju. Front-endi osas peaaegu kõik kõige tähtsamad lehed meil on tehtud. Küll on jäänud veel palju nagu kommentaarid, admin vaate, likes and dislikes, terve süsteemi kontroll ja testimine jne. Back-endi osas nagu väidas Nikita peaaegu ka kõik APId on tehtud ja töötavad - no aga ikka me teame kuidas praktikas see käib: paneme käima - tekkis CORS viga millega Nikita ja Adrian tegelesid suht palju aega, siis tekkis mingi viga andmebaasiga ja nemad tegid seda tühjaks ja panid uued andmed. Ma tegelesin täna frontiga ja tegin “New idea” lehe. Kasutasin komponendid shadcn frameworkist, kontrollisin, et kõik töötaks. Siis mina ja Nikita muutsime terve projekti koodi marsruudid VSC, et see oleks ilus ja arusaadav. JA siiiiis tekkis suht ohtlik olukord terve tänase tööga - ühesõnaga, me kõik kasutame GitHubi selleks, et koodi osad omavahel jaotada ja alla laadida seda mis vaja. Ma täna ei teinud ühtegi commiti, kuna plaan oli selline - ma teen oma osa ära, ma muudan marsruudid, teised liikmed pushivad oma commiti. Ma pullin need, kontrollin, et kõik töötaks minu osaga ja alles siis pushin terve õige front-endi osa Gitti. 
AGA juhtus nii, et Jonas tegi ühte pushi pärast seda kui ma pullisin iga ühe koodi - ma ei täheldanud seda ja desktop githubis vajutasin PULL (isegi push võimalust polnud, kuna minu kood ei olnud kõige “uuem”, kuna jälle - see Jonasi kood tuli hiljem). KÕIK MUUDATUSED VIIMASE 4 TUNDI JOOKSUL KADUSID ÄRA. Mina, Adrian ja Nikita hakkasime naerma ja nutma samal ajal. Mõtlesime, et kõik… Tuleb algusest tegema. Aga õnneks ma leidsin ühte käsku nagu git stash pop ja õige versioon uuesti tekkis. OJAH, VOT SEE OLI HEA.


Muidu kasulik töö osas päev ja nüüd lähen magama. 



## 12.06.25
Another day - another dollar(code)! 
Päev on peaaegu läbi ja nüüd teen kokkuvõtet. 
Valisin endale täna suht keeruline ülesande - pidin ideas/:id lehel lisama kommentaarid, lisama vote counteri (tähendab ka, et tegin admin vaate just sellel lehel valmis), lisasin võimalust eemaldada kommentaari ja muuta idea staatuss (kas vastuvõetud, tagasilükatud, pending jne). Testida ei saanud, kuna staatuse muutmise osas tekkis CORS viga (ehk enne kui see on korras back-endis - ei saagi testida) , aga kommenteerimise osas oli “requested resource has not been found” ehk jälle - back-end)  - korda seda ei saanud kuna Nikita pidi ära minema ja need vead tekkisid pärast tema lahkumist. Adrian üksinda ei saanud hakkama, sest nagu ma sain aru - nende kahe endpoindi eest vastutas just Nikita. Homme teeme seda korda, no worries. 
Oli ka selline mure, et pärast kommentaaride lisamist kui refreshida lehti - kommentaarid kadusid ja ilmnesid ilma selge mustrita. Õnneks lahendus oli leitud - panin isLoading State see lehele ja pilt lehel tekkis alles siis kui front-end sai back-endist vastuse. Huvitav asi, nüüd ma kindlasti tean rohkem. Muidu tuju on hea ja vaatan otse hea meelega!.


## 13.06.25
Täna oli produktiivne ja isegi natuke rahulikum päev kui tavaliselt - mitmed vanad vead said lõpuks korda ja see tegi tuju heaks. Projekti kaitsmine on kohe varsti järgmisel nädalal. 
Alina peaaegu lõpetas kogu tõlkega ja varsti meie veebileht töötab kolmes keeles - see on päris suur asi. Esialgu esmaspäeval me kontrollime kõike, siis commitime ja pushime githubi ja siis ta saab sellega lõpetada.
Muidugi, mis oleks üks päev ilma CORSita - jälle tekkis probleem sellega, seekord kommentaaride kustutamise puhul. Iga kord tuli ette "Requested resource was not found!" teade. Aga seekord tegime selle lõplikult korda! Nüüd töötab nii nagu vaja ja lisaks saab admin nüüd kommentaare kustutada, näha millal kommentaar kustutati, kes selle lõi ja isegi kes postituse tegi – isegi kui see oli “anonymous”.
Teine asi oli idee staatuse muutmise parandamine - varem sai muuta ükskõik mis statuusse, aga nüüd see on loogiline. Näiteks: kui idee on lihtsalt loodud, siis saab valida ainult “On Voting” või “Declined”. Ja kui juba on hääletamisel, siis saab liikuda edasi jne.
Tegime ka suure muudatuse front-endis - nüüd kõik autentitud lehed on eraldi [lang] kaustas ja igal lehel on oma selge nimi. See aitab struktuuri paremini mõista ja orienteeruda.
Aleksandra tegeles täna “forgot password” lehega - seal oli API poolel probleem, Nikita vist tegi seda korda, aga Aleksandra ei jõudnud lõpetada. Ütlen ausalt, et olen väsinud, kuna viimased 8 päevad ma magan vähe ja olen väga väsinud. Nädalasees projekt, nädalavahetusel töö 12t. Magada palju ei saa. Uff, esimene asi mida ma teen kui kogu projekt lõppeb - magan 14 tundi järjest.

## 16.06.25 (kuues päev)
Täna oli jälle üks produktiivne päev! Adrian kontrollis vead kõikidel lehtedel, et need ei segaks tööd. Ksaveri lisas kategooria tag’id idee lehele ja parandas autorite kuvamist (sh anonüümsete puhul). Alina töötas admin vaatega, lisades "Ideas" nupu avalehele ja võimaluse signup lehelt login lehele minna. Aleksandra lõpetas admin vaates ideede tabeli, kus saab filtreerida staatuse järgi. Jonas parandas headerit ja logout nuppu, mis nüüd saadab õige API päringu. Nikita uuendas back-endi. Kliendiga ei suutnud ühendust saada, kirjutasime Merike Saarele. Kogu "suhtlus" kliendiga on nii kaugele läinud, et isegi ei tea kuidas me anname üle meie rakendust. 

## 17.06.25 (seitsmes päev)
Aleksandra lõpetas admin view’s kasutajate lehe, kus saab hallata õigusi ja näha ideid. Jonas lisas "All Users" ja "All Ideas" nupud dropdown’i, muutis avalehe uudiste blokki väiksemaks. Mina parandasin CSS-i (login/signup lehed ühtlaseks), lisasin loading ringi. Alina töötas tõlketega, Nikita aitas APIga. Adrian oli haige. Vercelis tekkisid buildi vead, aga Nikita parandas need. Jaak Valgeväli vastas lõpuks, aga kokkusaamise aega pole veel.

## 18.06.25 (kaheksas päev)
Mind polnud kohal (haigus), aga Nikita kirjeldas: back-endis olid tõrked, mis parandati. Alina jätkas tõlkimist, Aleksandra ja Jonas viimistlesid disaini. Jaak soovib kokkusaamist direktoriga, aga aeg on kitsas. Kirjutasime talle, et tutvuda rakendusega reedel kaitsmisel. Rohkem selle päeva kohta ei saagi midagi kirjutada.

## 19.06.25 (üheksas päev)
Täna tegelesin ainult dokumentatsiooniga – väga väsinud. Pärast ka vaja teha presentatsiooni homseks. Projekt on peaaegu valmis, loodan, et kõik läheb hästi! Tuli ka vastus Jaakilt - mitte keegi nendest ei saa tulla. Nendel koolis on lõpuaktus. 
Ausalt öeldes - see päeviku kirjutamine minu jaoks on kõige raskem asi, magan vähe, töötan ja ei jaksa ka oma mõtted kirja panna korralikult. 