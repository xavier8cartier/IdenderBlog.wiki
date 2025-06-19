## 10.06 – OTP kontrollleht ja kasutajakogemus
Peamine tegevus või avastus:
Täna tegelesin OTP (One-Time Password) sisestamise akna loomisega. Eesmärk oli, et pärast edukat registreerimist ilmuks koodisisestuse aken ainult siis, kui server vastab koodiga 201.

Õppimine:
Sain parema arusaama tingimusliku renderduse loogikast Reactis ning sellest, kuidas jagada vormi loogika mitmeks etapiks. Samuti õppisin API vastustelt sõltuvat kasutajateed (flow’d) paremini modelleerima.

Järeldus:
Kui serverilt saadud olek määrab kasutajale kuvatava sisu, peab komponentide ülesehitus olema paindlik ja hästi struktureeritud. On oluline selgelt eristada olekud, kus kasutaja ei ole veel registreerunud, on registreerunud, või on sisseloginud.

Edasine tegevus:
Tulevikus planeerin lisada OTP kinnituse järel suunamise sisselogimislehele ning ka “resend OTP” nupu. Kaasates rohkem reaalajas tagasisidet parandab see kasutajakogemust veelgi. 

## 11.06 – “Minu ideed” leht ja kasutaja tuvastamine
Peamine tegevus või avastus:
Täna täiendasin “Minu ideed” lehte nii, et see kontrollib esmalt, kas kasutaja on sisse logitud, kasutades /v1/oauth/me API otspunkti. Kui kasutaja on tuvastatud, laaditakse tema ideed kasutades vastavat userId väärtust.

Õppimine:
Sain väga hea kogemuse, kuidas siduda järjestikuseid API-kutsed kasutaja tuvastamiseks ja isiklike andmete laadimiseks. Oli kasulik kogemus mitme useEffect kasutamisel sõltuvuste põhjal.

Järeldus:
Isiklike andmete kuvamisel on oluline kõigepealt kontrollida kasutaja autentimist. Samuti tuleb arvestada olukorraga, kus kasutaja ei ole sisse logitud — see vajab eraldi käsitlemist (veateade, suunamine jne).

Edasine tegevus:
Kavatsen hiljem lisada ideede loetelule ka lisamise ja muutmise võimaluse ning võib-olla mõne filtrifunktsiooni. Samuti võiks mõelda rollipõhisele ligipääsukontrollile.



## 12. juuni 2025 –  Arendus,  API ühendused, autentimine, CORS
Päeva sündmus: API päringute parandamine ja turvaliseks muutmine
Täna keskendusin sellele, et kõik meie rakenduse lehed kasutaksid korrektselt API-päringuid ilma CORS-vigadeta ja pärast sisselogimist ei tekiks autentimisvigu. Kontrollisin ja parandasid igal lehel Authorization headeri lisamise, kasutasin Bearer ${token} formaati ja veendusin, et kõik päringud saadavad ka credentials: 'include'.

Lisaks kirjutasin ümber kõik lehed (nt homepage, myideaspage, newideapage, votingpage), et nad käsitleksid vigu ja laadimist loogilisemalt ning kasutajasõbralikumalt.

Mida ma avastasin / õppisin (Kolbi mudel):
Kogemus:
API ei tööta õigesti, kui Authorization-header on valesti vormindatud või puudu. Ka credentials: 'include' on oluline, kui kasutame cookie-põhist sessiooni.

Refleksioon:
Varasemalt olin harjunud lihtsalt fetch()-i kasutama, aga täna mõistsin, et iga detail (nt headeri õigekiri, tokeni olemasolu kontroll) mõjutab süsteemi töökindlust väga palju.

Teooria:
HTTP-autentimine ja CORS-mehhanismid töötavad koos – kui üks komponent on puudu või valesti seadistatud, võib klient-server suhtlus täielikult ebaõnnestuda.

Rakendamine:
Lõin authFetch() helper-funktsiooni idee, mis muudaks API-päringute kirjutamise ühtlaseks ja turvaliseks. Edaspidi saame kogu tiimiga seda kasutada.

Kokkuvõte:
Täna tehtud parandused muudavad kogu rakenduse turvalisemaks ja töökindlamaks. Tunnen, et sain sammu lähemale päris arendaja mõtteviisile – iga rida koodi peab olema läbimõeldud ja täpne.


## 13. juuni 2025 – Tõlked, kasutajaprofiil, eelistatud keel
Päeva fookus: Kasutajaprofiili lehe tõlkimine ja eelistatud keele haldamine
Täna keskendusin "My Profile" lehe arendusele. Esmalt tõlkisin kogu profiililehe sisendi ja nupud kolmes keeles (et, en, fr), kasutades react-i18next lahendust ja common.json failisõnastikke. Tagasin, et keelemuutused toimivad korrektselt vastavalt küpsisele lang.
Lisaks integreerisin funktsionaalsuse, mis võimaldab kasutajal eelistatud keelt vahetada. Pärisin eelistatud keele API kaudu (/v1/oauth/me), kuvades selle valikuna profiilil. Kui kasutaja muudab keelt ja vajutab "Update" nuppu, salvestatakse see PATCH-päringuga serverisse ning keel rakendub koheselt rakenduses (i18n.changeLanguage).
Kasutajale kuvatakse eduka salvestamise korral visuaalne kinnitus (Alert)
 Veendusin, et keelemuutus salvestatakse ka küpsisesse lang, et see püsiks sessioonide vahel
Kontrollisin kõiki olekuid – laadimine, veateated, edukas salvestus
Mida õppisin:
Kliendi- ja serveripoolse keelehaldussüsteemi sünkroniseerimine nõuab detailitäpsust (nt õiged headerid ja järjekindlus cookies).


UI/UX seisukohalt on oluline, et kasutaja saaks vahetult tagasisidet (nt Alert kinnitab salvestust).


Tulemuseks valmis:
Tõlgitud ja täielikult funktsionaalne kasutajaprofiili leht


Keelesätted salvestuvad õigesti ja on kooskõlas küpsise, API ja i18n-keelega


Tunnen, et see töö viis projekti sammu edasi rahvusvaheliseks kasutamiseks ettevalmistamisel ning andis mulle parema arusaama keelehaldussüsteemide praktilisest rakendamisest Reactis.


## 16. juuni 2025 – Admin-vaated, lehtede tõlked, navigeerimine
Päeva fookus: Administraatori vaate täiustamine, navigeerimisvõimaluste lisamine ning tõlked ideede lehtedel
Täna keskendusin kasutajakogemuse parandamisele ja rahvusvahelistumise jätkule.
 Tehtud tööd:
Administraatori avalehe vaade
 Lisasin "Ideas" nupu, mis kuvatakse ainult administraatorile. Nupp suunab otse kõikide ideede vaatesse (/a/ideas/all). Kontrollin administraatori staatust läbi /v1/oauth/me ja peidan nupu tavakasutaja eest.


Registreerimisleht → Logimise link
 Parandasin registreerimislehe, et kasutaja saaks sealt mugavalt liikuda sisse logimise lehele (/login). See aitab vältida ummikseisu, kui keegi satub kogemata valesse vormi.


Tõlked ideelehtedele
 Tõlkisin järgmised vaated kolme keelde (et, en, fr) kasutades i18next ja common.json:


/a/ideas/[id] – Üksiku idee detailvaade


/a/ideas/my – Minu ideed


/a/new-idea – Uue idee lisamine


/a/ideas/all – Kõik ideed (administraatorile)


Mida õppisin / kogesin:
Kogemus:
 Kasutajaliidese loogiline navigeerimine parandab töövoogu märgatavalt – eriti admin-vaadetes. Tõlkesüsteemi skaleerimine mitmele lehele nõuab distsipliini ja järjepidevust sõnastike haldamisel.
Refleksioon:
 Tundub, et väikestel asjadel nagu lingid ja tõlkefailide võtmete ühtlus on suur mõju üldisele kasutuskogemusele. Samuti tajusin, kui oluline on kirjutada korduvkasutatav ja kompaktne Teooria:
 React + i18next tõlkesüsteem nõuab, et kõik tekstid oleksid võtmete põhjal üles ehitatud, mitte otse HTML-i kirjutatud. See lihtsustab haldamist ja tõlgete värskendamist tulevikus.
Tulemus:
Admin-avalhe vaade loogilisem


Navigeerimine sujuvam


Kõik ideega seotud vaated on tõlgitud ja toetavad dünaamilist keelevahetust


Tänane töö andis mulle selge tunnetuse, kuidas kujundada arusaadavat ja ligipääsetavat kasutajaliidest mitmekeelses keskkonnas.
##  17. juuni 2025 – Headeri tõlkimine ja dünaamiline keeletoetus
Päeva fookus: Navigeerimismenüü tõlkimine ja mitmekeelsuse rakendamine kogu rakenduse ulatuses
Täna keskendusin Header komponendi rahvusvahelistamisele ja selle integreerimisele olemasoleva tõlkesüsteemiga (i18next).
 Tehtud töö:
Tõlkisin Header-komponendi: kõik staatilised tekstid (nt „Minu profiil“, „Minu ideed“, „Kõik ideed“, „Logi välja“) viisin üle tõlkefaili (common.json).


Keelekonteksti haldamine: kontrollisin, et Header loeks aktiivset keelt lang küpsisest või URL-ist, ja kutsusin i18n.changeLanguage(...) vastavalt vajadusele.


Tõlked said kolmekeelse toe: eesti, inglise ja prantsuse keeles.


Tagasin, et menüülingid töötavad sõltumata keelest – kasutades dünaamilist URL-i /${lang}/... formaadis.


Mida õppisin / kogesin:
Kogemus:
 Header on nähtav igal lehel, mistõttu selle tõlkimine mõjutab kogu kasutajakogemust. Tekkis hea arusaam, kui oluline on tõlkide järjepidevus ja keeleline kontekst kogu rakenduses.
Refleksioon:
 Varem jätsin tõlkimata väiksemaid komponente nagu header, kuid täna sain aru, et just need loovad kasutajale esmamulje. Dünaamiline keelevahetus peab olema nähtav ja sujuv.
Teooria:
 i18next + next/navigation + küpsisepõhine keelesalvestus = töökindel rahvusvaheline navigeerimine SPA-s. Oluline on vältida harukordseid olukordi, kus i18n.language !== cookie.lang.
Tulemus:
Rakenduse navigeerimine on nüüd täielikult lokaliseeritud


Kasutajad näevad enda keeles menüüvalikuid


Keelevahetus ei murra URL-i ega linke


Tänane töö kindlustas veel ühe olulise sammu mitmekeelse rakenduse suunas
## 18. juuni 2025 – Tõlked, visuaalsed parandused ja tiimitöö kontroll
Päeva fookus: Unustatud parooli ja parooli lähtestamise lehtede tõlked, profiililehe kujunduse parandused, tiimisisene suhtlus ning avalehe lokaliseerimine
Tehtud töö:
Forgot Password ja Reset Password lehed: viisin kogu teksti tõlkefailidesse ja veendusin, et useTranslation töötab korrektselt igas keeles.


Kontrollisin koos Ksaveriga: uurisin, kas ta on need paroolilehed juba commit’inud, et mitte duplikaattööd teha. Koostöö sujus ja välditi konflikte.


My Profile leht: korrigeerisin lehe laiuse ja ääred, et need oleksid kooskõlas Homepage kujundusega (nt max-w-5xl, mx-auto, p-6).


Home Page tõlked: tõlkisin kõik tekstid (sh nupp „Ideed“, tervitused jne) ning tagasin keeleline järjepidevus kogu kasutajateekonnal.


Mida õppisin / kogesin:
Kogemus:
 Disainiühtsus on sama oluline kui funktsionaalsus. Kui lehed ei tundu visuaalselt sarnased, mõjutab see kasutaja usaldust ja mugavust.
Refleksioon:
 Koostöö arendustiimis nõuab ennetavat suhtlust – väikese kontrollkõnega Ksaverile säästsin mitmeid tunde topelttööd. Tõlkefailide struktuur peab samuti olema hästi hallatud.
Teooria:
 Iga komponent peaks olema lokaalne ja tõlgitav ilma erikohtlemiseta. Hea i18n praktika tähendab ka ühtset vormingut (t('key')) ja keelelist sidusust kogu UI-s.
Tulemus:
Paroolihalduse lehed on nüüd täielikult tõlgitud


Profiilileht on visuaalselt kooskõlas teiste põhilehtedega


Avaleht toetab mitmekeelsust


Parandused aitavad kaasa professionaalsema ja usaldusväärsema kasutajakogemuse loomisele



## 19. juuni 2025 – Rahvusvahelistamine, kujundusparandused ja tehnilised täpsustused
Päeva fookus: Terve rakenduse tõlkesüsteemi lõpuleviimine, keele valiku salvestamine küpsisesse, stiiliühtsuse saavutamine kõikidel lehtedel ning mitmed olulised bug fix'id

 Tehtud töö:
Multilingual tugi kogu rakendusele:
 Rakendasin i18n toe kogu veebilehele. Keelevalik salvestatakse nüüd lang küpsisesse ning see määratakse /login endpointi kaudu koos sessiooni ID (sid) küpsisega.


/ideas/all leht mobiilivaates:
 Parandasin lehe käitumise, et suurte ideede tekst ei venitaks lehte väljapoole ekraani – nüüd on ekraan skaleeritud korrektselt ka mobiilivaates.


CSS ja disain:
 Läbisin kõik lehed ja ühtlustasin marginid, paddingud, max-width’id ja keskjoondused, et saavutada visuaalne järjepidevus – profiilileht, ideelehed, avaleht jne näevad nüüd välja nagu ühe terviku osad.


/ideas/all leht – autorinimi:
 Kui kasutaja pole anonüümne, kuvatakse nüüd korrektselt Esitanud: Eesnimi Perekonnanimi – varem jäi see tühjaks.


"Idender" tekst gradientina:
 Tegin rakenduse logo ("Idender") jaoks visuaalselt efektse Prantsuse lipu stiilis gradient-teksti, mis on nüüd nähtav headeris ja sisselogimislehel.


/ideas/[id] leht – kommentaarid:
 Lahendasin vea, kus kommentaarid ei kuvandunud pärast lehe värskendamist – nüüd laetakse need korrektselt useEffect-i kaudu pärast iga lehe laadimist.



Mida õppisin / kogesin:
Kogemus:
 Ühe projekti täielik mitmekeelsus ei tähenda ainult tekstide tõlkimist – see tähendab kogu kasutajaliidese loogika arvestamist keelevalikuga. Näiteks peab ka useRouter ja useParams põhjalikult kohandama.
Refleksioon:
 Väiksed detailid nagu küpsise keeleväärtus või vale max-width klass võivad muuta kasutajakogemuse väga ebaühtlaseks. Üks silmaga nähtamatu probleem võib murda kogu voogu.
Teooria:
 Tõhus rahvusvahelistamine (i18n) tähendab:
Õige keele algväärtustamine


Automaatne changeLanguage()


Ühtne t('key') struktuur


Lingid ja marsruudid, mis arvestavad valitud keelekontekstiga


Tulemus:
Veebileht toetab nüüd kolme keelt (et, en, fr) kogu ulatuses


Kõikide lehtede kujundus ja paigutus on järjepidev


Kommentaaride laadimine töötab usaldusväärselt


Visuaalne identiteet (nt "Idender") on esteetiliselt atraktiivne ja eristuv


