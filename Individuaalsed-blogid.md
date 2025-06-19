Arendusperioodi individuaalsed blogid 09.06-20.06

**Karl 9. juuni**

Esimene arendusperioodi päev 9. juunil algas rahulikult sissejuhatava tunniga, kus selgitati, mis järgmise kahe nädala jooksul saama hakkab. Peale tundi küsisime Jaagupi käest veidike nõu ning siis asusime tööle.

Mina tegin algust meie mängu waypointide ehk autode liikumisradade uuendamisega. Varem oli see meil lahendatud nii, et iga waypointi punkti pidi käsitsi asetama ning need kõik lõpuks ühendama. Keerukamate kurvide puhul oleks see ülimalt nüri töö, seega otsisin viisi, kuidas saaks seda efektiivsemalt teha. Googeldamise ja ka AI abiga sain peale pikka mässamist üsna hea tulemuse, kus waypointe saab tõmmata ainult 7 punkti abil, ehk algus ja lõpp ning sinna vahele jäävad punktid, millega saab keeramisi teha. Olles punktid oma soovi järgi mängutasemele asetanud loob script nende järgi automaatselt neid samu waypointi punkte, mida enne käsitsi tegema pidi. Õppisin täna kindlasti c# keelt paremini mõistma ja kuidas see unityga töötab, lisaks veel seda, kuidas võimalikult efektiivselt infot ja abi leida täitsa uue asja kodeerimisel.

Homme plaanin ilmselt waypointidega jätkata ja võibolla vajadusel lisada paar punkti juurde, et oleks võimalik keerulisemaid kurve nendega teha. Samuti peame tiimiga ära otsustama, kuidas lahendame sõiduteede tegemise oma mängus, et saaks waypointe vastavalt siis uuendada.

**Jan 9. juuni**

"puhkus" läbi ja taas tegutsema. Algus saime koolis sissejuhatava loengu, kuidas midagi toimub ja mis meid ees ootamas on. Peale sissejuhatavat tundi oli ka scrumi tutvustus. Meil oli juba varasemalt projekti etappidega seoses Trello board tehtud, mida otsustame edasi kasutada.

Küsisime Jaagupilt nõu, et kuidas tema soovitab läheneda teede loomisele. Oleme katsetanud mitmeid variante, aga täna keskendusime Splines tehnikale. Kuna kõik mänguga seosnev on uus läks vaja internetis leiduvaid õpetusi. Peale mitmete errorite lahendamist, sain asja enam vähem tööle. Sellega on parem teid joonistada, kuigi hetkel tundub mulle veidi kahtlane ristmike jne tegevus sellega. Prototüübis kasutus olev tehnika võimaldas ainult 90 kraadiseid teid kasutada.

Homne plaan on splines-e edasi kasutada ja proovida tase või mitu valmis saada, et näha kas see on pädev viis edasi liikumiseks. Hetkel on veel probleemiks tee visuaalne pool, kellegi meist pole photoshopiga või muu sarnase programmiga kogemust ja samuti on need enamus tasulised.

**Rico 9. juuni**

Arendusperioodi esimene nädal hakkas meil planeerimise ja stand-upiga, kus vaatasime kuhu olime juba jõudnud, mis meil mängu korralikuks lansseerimiseks funktsionaalsuse poolt veel vaja on. Lisaks sellele korraldame ümber kogu oma mängus toimivad teed ning kuidas need töötavad. Kui oma esimeses iteratsioonis kasutasime tilepalette-i, siis nüüd kavatseme teha kõik ümber töötavate splinedega (mida oleks hiljem mugav kaardi peale justkui joonistada)

Samal ajal kui teised tiimi liikmed proovisid kätt, kuidas Bezieri ja Spline-dega teid ning paremaid waypointe luua siis lugesin mina selle kohta lisainfot et kuidas saaks enda loodud teede asseteid kasutada antud moodusel. Pean selleks tegema photoshopis korrektses formaadis graafika, et seda pärast saaks Unitys kasutada nö "materjalina". Lisaks sellele vaatasin ka milliseid varasemaid osi saame me mugavalt juba kasutada ja mille täitsa ümber tegema. Esialgu tundus kõik CarControlleriga seonduv ilmselt uute teede ja waypointidega mitte töötav aga eks seda saab juba homme testida.

Homseks kavaks jääbki uute lahenduste integreerimine meie projekti ning veendumine et kõik töötab nii nagu ta peaks.

**Rene 9. juuni**

Suvepuhkus jäeti pooleli, kooli tagasi. Alguses oli sissejuhataval loengul, kus selgitati, kuidas õppetöö toimub ja mida edaspidi oodata. Pärast seda toimus ka Scrum'i tutvustav tund. Meil oli juba varem projekti etappide jaoks loodud Trello tahvel, mille kasutamist otsustasime jätkata.

Ise ma tegelesin andmebaasi Unity-ga ühendamisega. Hetkel on asi veel segane. Uurisin millist tarkvara selleks kasutada. Valikuid on palju.

Homme üritan tekitada ühendust mängu ja andmebaasiga.

**Marcus 9. juuni**

Esimene päev arendust, rohkem sisseelamis päev, esimeseks plaaniks olla uurida meie mängu tasemete kujutamis võimalusi. Tegelesin Unitys teede (road) süsteemi kuvamisega 2D vaates. Leidsin internetist sobiva lahenduse, mis kasutab Bezier kõveraid koos matemaatilise loogikaga teede genereerimiseks. Proovisin selle lahenduse põhjal teed joonistada ja mõista, kuidas spline’id töötavad. Lahendus tundus alguses keeruline, sest sisaldas palju matemaatikat ja uut loogikat, mida polnud varem kasutanud. Siiski oli huvitav näha, kuidas graafiline tulemus tekib läbi kontrollpunktide muutmise läbi. Pidin mõtlema teistmoodi kui tavalises objektipõhises arenduses, seekord tuli rohkem arvestada, et tee (road) oleks piisavalt sujuv. See kogemus kinnitas, et 2D teede visualiseerimine Unitys nõuab arusaamist geomeetriast ja Bezier kõverate matemaatikast. Õppisin, kuidas kontrollpunktide ja tangendi pikkuste muutmine mõjutab tee kuju ning kuidas neid saab skriptipõhiselt juhtida. Edaspidi oskan paremini hinnata spline-põhiste süsteemide tööpõhimõtteid ja neid oma projektides kasutada. Sain juurde enesekindlust uue, tehniliselt keerukama lahenduse integreerimisel. Mõistsin ka, kui oluline on varuda aega, et selliseid süsteeme põhjalikult katsetada ja mõista enne nende täielikku integreerimist meie projekti. Homseks plaaniks oleks anda üle roadi süsteemi osa teistele, ja ise tegeleda edasi lehekülgede loomisega.

**Karl 10. juuni**

Hommikusel koosolekul arutasime läbi, mida täna tegema peaks ning jagasime tööd ära. Mina jätkasin waypointidega tegelemist ning proovisin ka autodele teha sellist loogikat, et nad omavahel kokku ei põrgaks ja läbi laseks üksteist ristmikutel. Viimane neist aga oli palju raskem teha kui alguses kõlada võib. Lõpuks ma autode loogikat päris tööle ei saanudki, kuid sain tehtud meie mängule õpetustaseme ristmiku koos waypointidega, millel autod igas suunas sõidavad.

Tänane päev oli üsna frustreeriv selle tõttu, et iga liigutus autode loogikat tehes tundus asju ainult hullemaks tegevat ning ühel hetkel pidin tagasi võtma oma tehtud töö tagasi sinna, kus eile olin lõpetanud. Seega sain täna korralikult treenida oma kannatlikkust. Kindlasti õppisin ka paremini tundma unity loogikat ja kasutasin nii mõndagi asja seal täna esimest korda.

Homme on mul plaan jätkata autodele loogika ehitamist, mis paneks nad hoogu maha võtma, teisele autole liiga lähedale jõudes või koguni peatuma ja siis ka hiljem edasi jälle sõitma.

**Rene 10. juuni**

Teine päev, asi edeneb. Tulin kell 9 kooli. Tegin 5 tundi andmebaasi asja, kuni sain aru, et GameFuse ei lähe tööle. Tegin pivoti ja läksin lihtsama lahenduse peale. Võtsin ette ja tegin Google Sheetsist pinnapealse andmebaasi, mille ühendasin Unity-ga ära. Nüüd kasutajat registreerides jõuavad andmed Google Sheeti tabelisse. Pärast seda tegin valmis ka nupud, mida saab kasutada, et UI paremini välja näeks.

Homme üritan krüpteerida kasutaja parool registreerimisel ning ühendada sisse logimise stseen andmebaasiga.

**Marcus 10. juuni**

Päev number kaks, alustasin mängu lehtekülgede loomisega, kus esimese sammuna keskendusin nupu kujundamisele. Mul oli Figmas juba olemas idee, milline see nupp võiks välja näha, kuid selle Photoshopis teostamine osutus keeruliseks ja aeganõudvaks. Tööriistade rohkus ja detailne töö stiilidega võtsid rohkem aega, kui olin planeerinud. Kuigi lõpuks sain tulemuse, millega enam-vähem rahule jäin, ei jäänud mul rohkem aega täna, et luua esimene lehekülg valmis. See kogemus pani mind mõistma, kui oluline on valida ülesandele sobiv tööriist ning kui kriitiline on osata seda tööriista kasutada. Kui pole varem mõnda tarkvara kasutanud, võib isegi hea idee teostamine muutuda aeglaseks ja frustreerivaks. Samas on ka see osa õppimisest, uue vahendi tundma õppimine võtabki aega ja vajab harjutamist. Täna ei jõudnud ma kõike, mida lootsin teha. Lõpuks ei tasu olla kurb, kui kõik ei saa ühe päevaga valmis. Homme on uus päev, kus saab jätkata juba targemana ja edukamalt.

**Jan 10. juuni**

Uus päev uue hooga. Peale hommikust koosolekut jäi mulle esimese asjana tegeleda ristmikega, kuidas teha neid paremaks. Kõigepealt otsisin veidi internetis ringi, kas olemasolevaid spline saab kuidagi paremini ristmikeks genereerida. Teed on nendega juba üpris hea joonistada, aga teised liiklusolukorrad veidi keerulisemad. Vahepeal võtsime vastu otsuse, et teeme ristmikud assetina ja teed jätkame samamoodi edasi. See muutis veidi mu tänast plaani. Uueks eesmärgiks oli uurida, kas ja kuidas saab spline kohe assetitega ühendada, et ei peaks manuaalselt piksel piksli haaval teid omavahel sobitama. Pärast pikka pusimist sain esialgse versiooni tööle. See vajab aga kõvasti mudimist, sest see jääb vahepeal veidi viltu ja laiused peab klappima saama. Tänase päeva suurimaks probleemiks jäi kahe endpointiga sidumine. Starting anchor point töötas ilusti, aga end anchor pointil jäi vahe sisse. Homme on plaan jätkata teede sidumisega ja see paremini töötama saada, hetkel seob see ainult siis, kui play vajutada game views.

**Rico 10. juuni**

Teisipäev kulus suuresti mingite probleemide lahendamisele. Päeva alguses panin arvutile peale photoshopi et eelnevalt välja toodud splinedele lisada visuaalne tee asset. Peale seda struktureerisin ning puhastasin meie projekti. Viskasin välja ebaolulised koodi osad mis nüüdseks ei leia kasutust enam ning ühtlasi mingid pildid, materjalid etc. Lisaks nendele hakkasin kombineerima erinevaid waypointi töötamise loogikaid ning tegin algust kolmanda iteratsiooniga waypointide ja pathfindiguga. Nende idee on kombineerida originaalseid punktidega waypointe kui ka teiste välja mõeldud spline waypointe, et oleks mugavam segmenteerida teed ning et oleks võimalik koostada need kaardid nii et igat individuaalsed sõidurada ei pea ette mõtlema.

Küll aga eilse koodimise käigus esines hulga probleeme. Mingist hetkest ei olnud võimalik mul enam Unity Engines scene'i salvestada ning Engine hakkas mingeid erroreid loopima. Probleemi diagoosides ei saanud küll väga palju targemaks ning lõpuks lasin endal arvutist kõik kuni Unity Hubist ja Enginest kuni lokaalsete failidena arvutist maha, vaatasin mingid Unity settingud üle ja see tundus esialgu ära lahendama need probleemid. Jääb vaid loota et homne päev on parem ning probleeme vähem.

**Karl 11. juuni**

Täna alustasin kohe hommikul autode loogika ehitamist ning sain lõpuks nad juba õigesti tööle, vaja on ainult natukene sujuvamaks muuta nende peatumised ja startimised. Lisaks tegin anna teed märgi, mis tundub ka täitsa töötavat praegu on võimalik testtasemes võtta nuppude valikust anna teed märk ning panna see vabalt valitud kohta, kus ta ka funktsionaalselt töötama hakkab. Mõningaid erroreid esinas ka, kuid ei midagi kontimurdvat, seega võib tänase päeva edukaks lugeda.

Homme on plaan ühendada minu tehtud waypointide loogika Rico tehtud omaga, et mõlemast paremad küljed kasutusele võtta ning siis panna autod õigesti tööle. Loodetavasti on selle nädala lõpuks meil leveli enda funktsionaalsused olemas ja saame täiesti töötava testtaseme põhjal ka ülejäänud tasemed luua.

**Rene 11.juuni**

Kolmas päev. Esimese asjana ühendasin sisselogimise andmebaasiga. Registreerides andmed lähevad andmebaasi(nimi, email, parool ja timestamp). Sisse logides tõmbab script andmed sheetist ning võrdleb Unity-is sisestatud väärtusega(nimi ja parool). Edasi üritasin lisada krüpteeringut, aga pärast pikka proovimist sain aru, et see täna välja ei tule. Tegin valmis ka pinnapealse kasutaja andmete stseeni. 

Homme tegelen kasutaja andmete kuvamise ja profiili stseeni loomisega.

**Jan 11. juuni**

Hommik algas taas kiirelt. Alustasin kohe eile pooleli jäänud funktsiooniga. Värske peaga oli progress parem kui eile päeva lõpus. Sain hommikul teed paremini clippima ja seda ka scene views, mitte ainult play modes, mis aitab kõvasti kaasa visuaalselt levelite loomisele. Peale lõunat sai asja veel paremini jooksma. Jõudsin ka jälile probleemile, miks starting point töötas ilusti, aga end point lõikas varem ära. Peale spacingu muutmist, hakkas see teine pool ka tööle. Tehes unityga rohkem tööd, avastad, et tihtipeale võib probleemide lahendus olla kinni väikestes asjades, mille peale ei oska mõelda. Peale seda proovisin täiendada uue scriptiga nii, et saaks teed ristmikega 90 kraadiga suunata. Proovisin ka erinevaid liiklusolukordi luua, et testida, kas kõik töötab ootuspäraselt. Järgmiseks sammuks proovisin saada splined tee assetitega automaatselt scalema, et kõik oleks ilusti ühesuurused, aga see läks katki ja jäi hetkel pooleli ehk pean silma järgi paika panema. Kõik lõppes sellega, et githubis maini pushides tekkis conflict ja pidime rollbackima väga suure koguse tööst. Salvestasin ka scripitd eraldi enda arvutisse ja loodan, et peale seda kui rollbackiga conflict lahendatud saan uue branchiga ainult scriptid maini commitida ja siis sealt uue branchi teha, et edasi proovida leveleid luua. Unityga tegeledes, tundub, et github valmistab rohkem peavalu ehk tuleb olla väga hoolas, et ei kattuks teiste rühmakaaslasetga erinevate scenede nimed, scriptid jne. Homne plaan ongi scriptid uuesti tööle saada, et saaks proovida hakata suuremaid ja kompleksemaid tasemeid looma.

**Marcus 11.juuni**

Kolmas päev, täna keskendusin mängu lehekülgede vaadete loomisele ja sain valmis mitu vaadet: avalehe, menüü, registreerimislehe, sisselogimislehe ning edetabeli vaate. Kuigi navigeerimist nende vahel veel ei lisanud, on hea näha, et visuaalne struktuur hakkab paika loksuma ja vaated on olemas.

Päeva keerulisemaks osaks osutusid GitHubi probleemid, Unity hakkas pidevalt looma uusi .meta faile, mis ajasid branchi sassi ja ei lasknud mul tehtud muudatusi oma branchi ära pushida. Pidin mitu korda muudatusi tagasi kerima ja lõpuks kogu projekti uuesti kloonima, et töö üldse jätkuda saaks. See võttis küll palju aega ja energiat, aga õpetas paremini mõistma, kuidas selliseid olukordi tulevikus kiiremini lahendada.

Kokkuvõttes oli päev produktiivsem kui eile, kuid kergete mõõnadega, aga siiski produktiivne. Homme on plaanis jätkata lehekülgede vaadete arendamisega.

**Rico 11.juuni**

Kolmas päev tegime veel ümber enda autode navigeerimise ja pathfindingu loogikat ning mina isiklikult tegelesin veel erinevate loogikate testimisele ning arendamisele. Kuna meil juba erinevaid iteratsioone sellest on mitu ning igaüks töötab natuke erinevalt, siis olen hulga vaadanud milline sobiks kõige paremini ning kuidas seda vastavalt meie vajadustele kõige paremini mudida.

Suur osa kulus ka nagu eelmine päev konfliktide resolutsioonile. Pidin rollbackima meie koodi päeva lõpus stabiilsele buildile ning sellega kaotasime paar asja ka aga midagi mis ei ole kiirel tagasi tehtav. Tundub et mida suuremaks läheb koodibaas/projekt, seda lihtsamini tekivad konfliktid ning üleüldiselt tänu .meta failidele saan pidevalt maadelda nende probleemidega. 

Tahaksin homse päeva jooksul saada meile kokku töötava 'Tutorial' taseme erinevatest osadest, sealhulgas inkorporeerida autode navigeerimine, korrektsed spawnerid ja controllerid käima kõik saama.

**Karl 12. juuni**

Alustasime päeva jällegi kiire koosolekuga ja jagasime ära tänased ülesanded. Mina tegelesin taaskord waypointidega, sest Ricol tuli hea mõte kasutada nende omavaheliseks ühendamiseks hoopis anchorimise meetodit, mis ühendab nad nagu magnetid üksteisega. See säästab aega ja on lihtsam. Muidugi ei saanud ka ilma erroriteta, täna tekkis mul päeva lõpu poole githubi üles laadides konflikt main branchiga ja selle lahendamiseks kulus hea kolmveerand tunnikest. Lõpuks oli aga täna väga edukas päev sest nüüd peaksid waypointid ja teed olema üsna lõplikult valmis.

Peamised asjad mida õppisin oli see, et Unitys ei saa väga teiste loodud scenedes ise muduatusi teha, sest see võib konflikte tekitada ja täna tekitas see neid korralikult. Samuti sain konfliktide lahendamise käigus GitHubiga suurteks sõpradeks ja saan sellest palju paremini aru.

Homme on plaanis kohtuda kliendiga ja saada temalt tagasisidet. Ise proovin nüüd oma waypointe kasutada teiste tehtud levelite peal, et saada esimene funtksionaalne level omale.

**Jan 12. juuni**

Esimeseks sammuks hommikul oli eilne pahandus korda teha. Tõstsin enda scriptid unityst välja, kustutasin branchi ära ja tegime rollbacki ära. Peale seda tegin uue branchi kuhu panin ainult scriptid ja pushisin selle conflicti vabalt maini ära. Kõik need conflictid on väga tüütud, aga kokkuvõttes tänu nendele saan GitHubiga rohkem sõpradeks. Järgmiseks ülesandeks jäi mulle esimese taseme loomine. See on küll paras nikerdamine, aga tegelikult on huvitav. Esimese taseme mõtlesin suvaliselt välja, et saaks lihtsalt mingi põhja maha ja saab proovida sellele autod külge siduda. Peale lõunat otsisin mapsist tükikese meie liiklust ja proovisin seda tegema hakata. Hetkel proovisin viru ringi ja hobujaama ristmiku teha. Veidi teid mudides kannatab isegi päris adekvaatse lahenduse teha. Peab tõdema, et esialgu pealtnäha kerge ülesanne viskad teed ja ristmikud kokku on tegelikult keerukam ja palju rohkem aeganõudvam, kui tundub. Kui tahta kvaliteetsemat tulemust, siis tuleb päris palju punkte teid joonistades toppida, et need ilusti sujuvad oleks. Tuju tegi heaks see, et eile valminud scriptid töötasid ja lihtsustasid täna tööd. Homne plaan on taas jätkata tasemete loomisega.

**Rene 12. juuni**

Päeva alguses hävitasime oma main branchi sisu ja selle taastamine võttis natuke aega. Kui see korda sai hakkasin lisama stseenide vahetamise loogika igale stseenile(tagasi nupp -> viib eelmisele stseenile tagasi jne). Pärast seda tegin valmis algse profiili stseeni, kus kuvatakse sisse logitud kasutaja andmed. Andmed tõmmatakse andmebaasist. Hetkel kuvab ainult kasutajanimi, email ja timestamp(millal konto loodi). 

Homme tegelen edasi kasutaja info kuvamisega.


**Marcus 12. juuni**

Neljanda päeva algus ei olnud just paljulubav, sest algas tõelise kaosega. Arvuti keeldus igasugusest koostööst, ei saanud faile kustutada ega midagi avada. Selgus, et probleem oli seotud iCloudi sünkroniseerimisega, mis oli jäänud kuhugi poolikuks ja lukustas kõik failid. Ainus toimiv lahendus oli lõpuks kasutajast välja logida ning siis sai töö taas jätkuda.
Peale lõunat asusin edasi looma mängule lehekülgi. See tähendas ka põhjalikku tööd Photoshopis, kus pidin päris palju aega pühendama vajalike sprite'ide loomisele, et visuaalne pool oleks korrektne ja mänguga kooskõlas.
Hetkel olen jõudnud punkti, kus rohkem lehekülgi ei saa luua, kuna puudub selgus, millised levelid mängu lõpuks tulevad. Järgmise sammuna tuleb nüüd katsetada, kas seniloodud teede süsteem võimaldab päris tasemete loomist ning milline oleks parim viis nendega edasi liikuda.


**Rico 12. juuni**

Neljas päev pühendus nagu ikka jälle mingite probleemide lahendamisele. Päeva esimeses pooles sain parandada Marcuse arvutit, kuna ta ei saanud enam oma arvutis uusi faile luua ning igal branchi vahetusel lõi ta arvuti meie reposse automaatselt sadasid tuhandeid faile, mis olid juba olemasolevate duplikaadid. Umbes lõuna ajaks sai see korda tehtud ning peale seda tekkis võimalus ka koodida natuke. 
Lisasin meie projekti stseenidele dünaamilised kaamerad ning kirjutasin ka sellele skripti. Nüüd on võimalus kõikiled stseenidel liigudata kaamerat ja sisse välja zoomida, nii hiirega kui klaviatiuuriga.
Kuid peale seda sai lõbus osa otsa ning meil ühe branchi mergemisega tekkis selline konflikt mis tegi kogu projekti kasutuskõlbmatuks. Õppetund elust enesest ehk ärge tehke mitmekesi ühte stseeni. 

Jääb vaid loota et homne päev on parem ning ei esine nii palju probleeme nagu varasematel päevadel. Homme on ka kliendikohtumine. Selleks ajaks võiks valmis olla viimaste visuaalidega tutorial tase ning ehk isegi veel midagi. See on juba üldjoontes olemas, kuid tahab selgelt viimistlemist veel

**Karl 13. juuni**

Ongi reede käes ja projekt on korralikult edasi arenenud. Ise tegelesin ma täna taas waypointide uuendamisega nimelt panin külge nodesid, millega on visuaalselt lihtsam neid omavahel ühendada. Lisaks tegin võimaluse waypoint spline kasutada ainult kahe punktiga, nii saab sirgeid palju kiiremini ja lihtsamalt luua ning siis mitme punktiga spline sinna otsa kurvide jaoks ühendada. Veel tegelesin Marcuse loodud autode kujunduste integreerimisega mängu, lisasin neile kõik vajalikud komponendid ja scriptid.

Erroreid eriti ei olnudki huvitaval kombel, või olid need piisavalt väiksed, et ei vääri mainimist. Igatahes oli järjekordne edukas arenduspäev.

Järgmisel nädalal võiks proovida valgusfoore luua ja neile mingi süsteem välja mõelda. See võib olla senimaani kõige keerukam asi meie projektis, sest praegu pole me isegi teoorias suutnud päris täpselt paika panna kuidas need võiksid mängus töötada. 


**Rene 13. juuni**

Täna tegin tööd mängu tasemetel. Lisasin juurde stseenidele restartimis loogika, tegin kaustadele puhastust ja lõin uued valgusfoori prefabid ja lihtsa valgusfoori tule muutmise loogika. Muu aeg tõrkusin Githubi ja Unity meta failide erroritega. Kliendiga kohtusime ka, ta soovib, et mängus oleks süsteem mõtlemine. Järgmine kohtumine on siis kui meil on töötavat mängu levelit talle näidata. Muidu oli juhendaja meiega rahul.

Homme on laupäev, lähen maale muru niitma. Esmaspäeval tõenäoliselt tegelen tasemetega edasi.

**Marcus 13. juuni**

Esimese nädala viimane arenduspäev jagunes kaheks osaks. Päeva esimeses pooles keskendusin ühesuunalise tee spline loomisele meie 2D pealtvaates mängus. Kohandasin olemasolevat Bezier-põhist teede süsteemi nii, et see toetaks ainult ühesuunalist liiklust. See on oluline samm liiklusvoogude täpsemaks juhtimiseks ning loob tugeva aluse keerukamate ristmike ja liiklusskeemide arendamiseks edaspidi.

Seejärel tegelesin sobivate sõidukite otsimisega, mida saaks tulevikus kasutada simulaatoris liikuvate elementidena. Fookuses olid visuaalselt sobivad ja optimeeritud 2D-autod, mis sobituksid pealtvaates mängustiiliga ning toetaksid liikumisloogika hilisemat integreerimist.

Peale lõunapausi tegelesin mänguvaate UI-ga, kus kujundasin erinevaid nuppe ja paigutuselemente. Alustasin esmaste visandite ja funktsionaalsete vaadete kavandamisega, lähtudes lihtsusest, selgusest ja mängijale loogilisest kasutuskogemusest. UI arendus jääb aktiivseks fookuseks ka nädalavahetusel ning suure tõenäosusega jätkub uue nädala alguses, et viia lahendus kasutajasõbraliku lõpplahenduseni.

Tänast päeva võib lugeda märgiliseks, kuna see oli kogu sprindi esimene probleemivaba päev minu jaoks, kõik sujus plaanipäraselt ja ilma tehniliste takistusteta. See annab kindlust, et projekt liigub õiges suunas (loodetavasti).


**Rico 13. juuni**

Täna sai hulga olulist tehtud. Hommikul valmistasin ette kliendikõne materjalid ning tegime tiimiga koosoleku. Seal jagasin ära prioriteetsed ülesanded ning mõtlesime koos natuke läbi mida järgmine nädal teha ning mis veel kliendikõneks täna vajalik. Tutorial tase sisuliselt lõpetatud ning täna sai ka minu poolt tehtud oluline projekti puhastus, kus viskasin välja kõik kasutuskõlbmatud skriptid vanematest iteratsioonidest ning visuaalsed assetid mida enam pole vaja. 

Kliendikõne oli meil pärastlõunal ning seal rääkisime põgusalt mida oleme teinud ning mis on väljavaated. Näitasime ka ühtlasi milline siiani meie mäng välja näeb. Kliendil ei olnud mitte ühtegi küsimust, probleemi ega ettepanekut, nagu ikka.

Hämmastavalt oleme saatnud päeva õhtusse üsna probleemivabalt ning täna sain ka päriselt ise uut koodi välja mõelda ning stseeni teha. Fokuseerisin viimase lahendusega teede ja loogika utiliseerimisse ning ehitasin korraliku stseeni. Mõned vead jäid veel parandamata, aga nendega saab veel nädalavahetusel tegeleda. 

**Jan 13. juuni**

Käes nädala viimane päev, aeg on läinud väga kiiresti. Hommikul vaatasin kiire pilguga eelnevalt loodud tasemed ja üldise pilguga kogu unity projekti stseenid üle. Seejärel toimus igahommikune meeting. Jagasime uued tegevused laiali. Hetkel sai minu uueks ülesandeks autode despawner luua/korda teha. OOP-i eksami jaoks valmistatud unity lõigus oli mul selline funktsioon juba sees, vaatan kas seda annab uuesti kasutada või tuleb midagi uut teha. See osutus oodatust palju raskemaks. Kuna ma pole väga kaaslase poolt loodud waypoint süsteemis sees olnud, siis kulus kaua aega sellele, et aru saada kuidas täpselt mis töötab ja mida üldse muutma peaks. Peale kliendiga kohtumist tegime kiire lõuna ja siis tegelesin probleemiga edasi. Kulus palju aega probleemi põhjuse leidmisele. Proovisin erinevaid lahendusi, aga midagi ei tundunud toimivat. Lõpuks andis console mulle kindla suuna, milles võib probleem olla. Pärast vaatasin, et üks oluline asi oli terve aeg hierarhias puudu ja jäi veidi tobe tunne, kas see oleks varem tööle hakanud, kui see oleks kohe olemas olnud või tuligi see alles lõpus välja, kui kõik muu oli korras.

Esmaspäevaseks plaaniks on mõni suurem liiklus valmis saada ja vaadata, kuidas kõik korraga tööle hakkab.

**Karl 16. juuni**

Uueld nädalal on kohale jõudnud see, et aega on väga vähe ja teha on palju. Seega jäävad mõned asjad tõenäoliselt mängust välja.
Mina tegelesin täna Tutorial tasemele waypointide asetamisega ning uute liiklusmärkide loomisega. Täpsemalt said täna valmis kiiruspiirangu märgid ja nende funktsionaalsused, lisaks tegin ka stoppmärgi, mis kasutab hetkel anna teed märgi loogikat ja scripte puhtalt. Veel sobitasin meie mängu koodi tiimikaaslase poolt loodud valgusfoori koodi, mis mingil hetkel millegipärast töötamise lõpetas. 
Üldiselt oli täna väga tegus ja produktiivne prakitkapäev ja tehtud sai palju. Mainida tuleb ka seda, et täna ei esinenud (vähemalt minul) ühtegi errorit seoses githubi laadimisega, mis on vist esimene selline päev selle praktika jooksul.

Homme on mul plaanis lisada Jani loodud tasemele waypointid ja siis peaks teoorias ka see tase juba funktsionaalne olema. Veel tuleb tiimiga koos mõelda välja kas ja kuidas teha meie mängu punktisüsteem.

**Jan 16. juuni**

Uus nädal, viimane nädal. Aega on väga vähe ja teha on palju. Tuleb prioritiseerida tähtsamaid asju mis pooleli. Eelmise nädala viimane ülesanne despawner sai valmis, aga reedel kaaslase poolt vist muutus baas script nii, et veidi peab mõtlema, kuidas need omavahel kokku sobitada. See jääb hetkel mul tahaplaanile, sest hädasti oleks vaja saada mõni suurem level valmis, kus on suurem tükk liiklusest ja mitu erinevat liikluselementi koos. Valisin hommikul asukoha välja ja hakkasin kohe tegutsema. Mustamäe liiklus sai lõunaks valmis. Peale lõunat tegin uue despawneri. Otsustasime kambaga, et teeme lihtsa lahenduse võrreldes eelmise testiga ja selle sai ruttu valmis. Hetkel meil on 2 suuremat taset ja järgmiseks sammuks jäi mulle veel üks liiklussõlm otsida ja see valmis teha. Tundub, et eelise stseeniga esineb ikkagi probleeme, millele on vaja lahendus leida. Stseen ei salvesta ilusti ära, tundub, et asi tee splinedes, aga hetkel ei ole õrna aimugi, kuidas see viga võis tekkida. Homne plaan, kui saab asja ilusti korda, siis splinedega veel üks tase luua, kui ei siis assetitega valmis tasemed üle teha ja uusi luua.

Suurim õppetund: Midagi pole kunagi 100% valmis. Alati ilmub midagi juurde, mis vajab lahendamist.


**Rene 16. juuni**

Täna oli siiani kõige produktiivsem päev. Tegin valmis uue mängitava taseme. Tegin valmis fooride loogika, kuigi see vajab veel tuunimist. Võtsime kasutusele uue foori disaini, mis on praktilisem ja lihtsam. 

Homme tegelen fooride loogika ja tasemega edasi.

**Marcus 16. juuni**

Tänast päeva alustasin sellega, et jätkasin mängu UI elementide disainimisega, mille olin eelmisel nädalal pooleli jätnud. Sain selle tööga lõpuni ning liikusin edasi mängu erinevate lehekülgede loomise juurde. Täna valmis tasemete vaade koos eelvaadetega, mis kuvab loodud tasemed visuaalselt.
Pärast seda keskendusin ühe konkreetse taseme visuaalsele parandamisele. Probleem seisnes selles, et meie spline süsteem, mis teid loob, ei kuvand tee keskmist joont korrektselt. Selle lahendamiseks pidin osaliselt ümber tegema alguses loodud skriptid. Õnneks ei olnud probleem keeruline ning sain selle suhteliselt kiiresti lahendatud.
Homme plaanin jätkata mängu lehtede loomise ja täiendamisega ning disainida uusi elemente vastavalt sellele, mida meeskonnaliikmed parasjagu vajavad.

**Rico 16. juuni**

Mängisin täna veel kodus iseseisvalt uue waypointide süsteemiga. Tegin seda meie uues Mustamäe tasemes. Üsna keeruline tase ning kui varem oli loogika ehitatud Tutorial tasemele, siis tänu keerulisele teede paigutusele tahab see palju muudatusi veel saada. Aga tervisliku seisundi tõttu koolis kohapeal täna osa ei võtnud

**Rene 17. juuni**

Täna jätkasin tööd taseme kallal. Lisasin uued autode tuleku suunad, spawnerid ja despawnerid. Samaaegselt tegelesin ka fooride loogika arendamisega. Tekitasin seose fooride vahel, et saaks lihtsamini fooride ajastusi. See vajab veel tööd. Päeva teises pooles panin meie mängu veebi. Seal sain teada, et meie andmebaas ei ole veebilehelt kättesaadav(cors error) ehk konto loomine/sisselogimine ei tööta. 

Homme teen sisselogimise ja konto loomise korda või tegelen foori loogikaga.

**Karl 17. juuni**

Täna jätkasin tööd liiklusmärkide tegemisega ning nüüdseks peaksid need täiesti töötavad olema. Täna tuli ette jälle palju erroreid ja konflikte githubiga, nüüd aga oskan neid juba päris kiirelt lahendada. Sellegi poolest sai täna erinevate vigade tõttu tehtud natuke vähem, kui oli loodetud, aga midagi siiski. Nüüd ongi jäänud veel mingisugune punktisüsteem välja mõelda kui selleks aega jääb ja siis juba tasemed kokku panna. Lisaks olin abiks uute waypointide sobitamisega ülejäänud mängu loogikaga, mis võttis arvatust kauem aega, aga nüüd peaksid olema autode waypointid lihtsamini kasutatavad, kui enne.

Homme on mul plaan hakata uusi waypointe tasemetele lisama ja kõiki funktsionaalsusei veel üle kontrollima. Samuti tuleb algust teha punktisüsteemi loomisega, aga praegu tundub see natuke liiga suur töö, mida kahe päevaga lisaks teistele asjadele valmis saada.

**Jan 17. juuni**

Eile päeva lõpus toimus teede laiuste muutus, seega tänase hommiku esimeseks sammuks oli eile loodud tasemel kõik uuesti paika saada, et teed sobiks omavahel kokku ja asi näeks hea välja. Tase korda tehtud, hakkasin uut taset looma. Proovin Kadrioru liiklust jäljendada. Tallinn on väike, aga head liiklusolukorda on ikkagi keeruline sealt välja otsida, kus saab kõiki meie funktsioone kasutada. Tase 2 (Kadriorg) valmis ja meeskond rahul, uurisin mida järgmiseks teha oleks vaja. Kuna aega on vähe ja tegevusi palju, siis hakkasin vaikselt seda waypoint süsteemi õppima. Samal ajal kui kaaslane teise tasemega tegeles, siis sain juba uuele loodud tasemele neid paigaldama hakata, et saaks asja kiiremini tööle. See ei ole raske, aga pigem lihtsalt peenem näputöö. Peab veidi nokitsema, et liikumine oleks sujuv ja vastassuunas sõitvad autod ei takistaks üksteist. Päeva lõpp jäi veidi toppama, sest buildis oli jälle mingi viga ja pidime rollbackima ja parandama. Homne plaan on Kadriorg kas minu või kaaslase poolt waypointe täis panna: Samuti peab mõtlema, kuidas lahendada taseme hindamissüsteem. Mõned ideed on, mis meil juba mängus sees ka, nt autode despawneri loendur, mida saaks arvutuskäigus ära kasutada. 


**Marcus 17. juuni**

Tänane päev algas level selectori lehe arendamisega, kuid sellega ei saanud kaua tegeleda, kuna pidin suunduma tagasi registreerimise, sisselogimise ja profiilivaate arenduse juurde, et tagada kasutajaandmete korrektne salvestumine meie andmebaasi. Hetkel salvestame need Google Sheets’i kaudu. Paroolid said räsitud ning registreeritud kasutajad saavad nüüd edukalt sisse logida. Profiilivaates saab muuta kasutajanime ja e-posti ning vajadusel ka parooli, ilma et peaks sisestama vana parooli.
Pärast autentimise ja profiilifunktsionaalsuse paika saamist jätkasin level selectori lehe arendamisega, mis osutus üsna ajamahukaks. Tasemete eelvaadete paneeli loomine ja taustapildi blurrimine olid tehniliselt keerukamad kui algselt arvasin.
Täna õppisin, et kuigi mõni ülesanne võib esmapilgul tunduda lihtne (nagu tasemete valiku vaade), võivad väikesed disainielemendid, näiteks blurrimine või paigutus võtta ootamatult palju aega. Õppisin ka seda, et autentimise ja profiililoogika puhul tasub varakult läbi mõelda kasutajakogemus, näiteks kuidas muuta parooli võimalikult mugavalt.
Homme plaanin lisada CORS-iga seotud loogika, et kasutajakonto loomine, sisselogimine ning profiiliandmete muutmine ja vaatamine töötaksid ka web buildis.

**Rico 17. juuni**

Finaliseerisin täna ära Waypointide koodi ning lisasin kaks helper tooli meie Unity editori. Üks mis eemaldaks kõik duplikaat waypointid ning teine mis reconnectiks automaatselt ära kõik disconnectinud waypointid (varem loodud segmentide põhjal). Päeva teises pooles hakkasin kohandama CarControllerit vastavalt viimastele muudatustele. 
Sain mingi aja jooksul autod üsna hõlpsalt tööle kuid eriolukordades autod ikkagi käituvad veidralt. CarControlleriga suurtes _map_'ides esineb ikkagi ohtralt käitumist mida ette ei osanud näha. Teed ühe asja korda, kaks probleemi tulevad esile. 
Töötasin kuni südaööni välja selle kallal, millele käis kaasa tihe testimine, debugimine.

Vaikselt hakkab ka projekt ilmet võtma, enamus asjad valmis, palju asju ka välja visatud kuid üldjoontes ikkagi seis palju parem kui enne.
Homme teen edasi seda ja veel lihvin seda koodi.

**Rene 18. juuni**

Täna alustasin taseme täiustamisega. Peale seda hakkasin uut lahendust fooride jaoks välja mõtlema. See ei õnnustunud ning see idee tuli prügikasti visata. Peale seda proovisin teist lahendust. See ka ei õnnestunud ja hakkasin olemasolevat täiendama. Eile oli probleem, et CORS error tekkis, kui oli soov mängu seest andmebaasiga suhelda. Katse eksituse meetodil suutsime selle probleemi lahendada. Peale stand-upi tekkis uus inspiratsioon fooride lahenduse jaoks, mille saime ka lõpuks tööle.

Homme vaatan värske pilguga, mida teha vaja.

**Karl 18. juuni**

Tänast päeva alustasin sellega, et lisasin tiimikaaslase tehtud uued waypointid ühe leveli peale ja proovisin seal autod sõitma saada. Võttis natuke aega ja nokitsemist aga lõpuks sai üsna kerge vaevaga selle tehtu, küll aga sõitsid nad veidi imelikult, seda peab veel uurima. Seejärel asusin parandama tasemete kasutajapoolt, nimelt lisasin võimaluse valitud objekti niiöelda käest panna ja tegin ka veidi UI uuendusi. Päeva keskel tegime ka ühe koosoleku, kus panime paika mida proovime veel jõuda teha ja sealt sain mina koos veel ühe kaasvõitlejaga ülesandeks teha korda valgusfoorid. Nendega madistasime peaaegu kella kuueni õhtul aga tundub, et töötavad.

Homme on mul plaanis teha korda veel mõni liiklusmärk, mis uute waypointide tõttu hetkel ei tööta. Lisaks sellele plaanin teha ka mõnele tasemele veel natuke kujundust.

**Jan 18. juuni**

Nagu eile kokku lepitud, siis teen hommikul kohe ühe lihtsama taseme juurde. Kui see valmis, siis tuleb see waypoint'idega ära katta. Tase valmis, hakkasin uut waypoint süsteemi õppima, mis eile valmis sai. Sellega on kõvasti parem autode liiklust sinna joonistada, kui manuaalselt ükshaaval punkte ühendada jne. Suur tänu kaaslasele!! Esimesed autod said liikuma ja esimest korda selle kahe nädala jooksul on tunne, et asi hakkab lõpuks ilmet võtma. Sellega võib rahule jääda. Peale lõunat oli meil veel kiire meeting. Seal sain uueks ülesandeks teha juba maha paigaldatud liiklusmärkidele eemaldamise võimalus. Samuti parandada meie märkide pööramise funktsiooni. Q ja E klahvidele lisaks rullikuga nende keeramine. Nende funktsioonide lisamine käis üpris kergelt ja kiiresti. Kuna aega on vähe ja teha on palju, siis tuli kodus jätkata. Järgmiseks hakkasin CameraControllerit värskendama. Oli vaja teha mõned muudatused, et zoomimine oleks parem ja ei kattuks märkide pööramisega. Need vajalikud muudatused said ka tehtud. Lõpetuseks proovisin veel veidi punktisüsteemi lisada, mille esialgse versiooni sain tööle.

Homne plaan on ilmselt täna hommikul loodud tasemele visuaalset täiendada, maju ja rohelust lisada. Rohkem ma hetkel ette ei tea, kas lisandub meil homme midagi plaani juurde või mis mulle veel trello boardist kätte satub.

**Marcus 18. juuni**

Tänase päeva alguses lõpetasin leveli valiku vaate (level selectori) kujunduse. Oli hea tunne jälle üks vaade terviklikult valmis saada, sest see vaade on mängu struktuuri mõistes oluline ja annab mängijale esmamulje meie töö kvaliteedist.
Pärast seda suunasin tähelepanu registreerimise ja sisselogimise osale, sest tekkis ootamatu tehniline probleem, meie Unity WebGL build ei suutnud suhelda Google Sheets andmebaasiga. See osutus päris keeruliseks, sest olime varasemalt kasutanud application/json tüüpi päringut, mis põhjustas CORS-i vea ja takistas andmete liikumist. Pärast pikka katsetamist ja veatuvastust saime lõpuks aru, et tuleb kasutada plain/text, mis lahendas probleemi. See oli oluline tehniline õppetund, isegi väiksed detailid, nagu content-type, võivad veebipõhises arenduses mängu olulise osa täielikult blokeerida.
Päeva teises pooles lõin uue juhendi lehe vaate, kuhu lisasin mängu kasutajaliidese (UI) nuppude selgitused ja olulised klahvikombinatsioonid (keybindid), mida mängu mängimisel vaja läheb. See on eriti vajalik uutele kasutajatele, et nad ei peaks katse-eksituse meetodil välja mõtlema, kuidas mäng töötab.
Homseks plaaniks on vaadata üle kogu projekti vaated, need ära ühendada kui veel ei ole, vaadata ära UI nuppude suurused lõplikult ja lihvida projekti, sealt kus vaja, et reedel saaks juba esitleda!

**Rico 18. juuni**

Täna nägin vaeva ning murdsin ohtralt pead jälle CarControlleriga. Päeva lõpuks oli kasvanud umbes 230 realisest, üsnagi tagasihoidlikust ning lõdvade reeglitega koodist saanud umbes 600 realine ülimalt keerukas Controller. kuna Mustamäe kaart mille peal seda kõige rohkem testisin, omab mitmes kohas mitmerealisi teid, ei töötanud see CarController seal üldse hästi. 
Otsustasin lisada _spatial proximity_'t kasutava loogika mis lubab autodel vahetada iseseisvalt radu. See aga on loonud hunniku uusi probleeme, kus autod jäävad suvaliselt seisma, ei reageeri enam teistele autodele jms. 
Lisasin ka uue Editor tooli, mis lubab kõiki autoga seotud settinguid _reset_'ida. See tegi lihtsamaks autode kontrollimise ning kindlate väärtuste ühisel muutmisel. 

Tegelesin antud koodiga kuni hiliste öötundideni välja ning vahetult enne 03.00 panin arvuti kinni. Homme vaja veel seda poleerida ning viimased _bug_'id vaja ära parandada.
Olen jõudnud arusaamale et ei saa fokusseerida sellele Mustamäe tasemele, kuna antud tase nii keeruline, et seal alati midagi valesti. Homme võtan mõne teise lihtsama taseme ning katsetan sellega.

**Marcus 19. juuni**

Täna alustasin päevaga sellega, et täiendasin leveli valiku vaadet. Lisasin sinna ühe leveli detailsema vaate.
Viisin lõpuni ka instruktsioonivaate koos videoga, mis näitab mängu läbimängimist. See tundus eriti oluline, et vältida segadust ja toetada mängust arusaamist enne selle alustamist.
Päeva teises pooles vaatasin süsteemselt üle kõikide vaadete nupuvajutused. Kontrollisin, et kõik vajalikud seaded ja vood toimiksid loogiliselt ja sujuvalt.
Päeva lõpuks oli mängu kõik olulisemad vaated ja funktsioonid valmis ning moodustasid tervikliku ja loogiliselt toimiva süsteemi. Kõike, mis algselt planeeritud sai, ei jõudnud me ajapuuduse tõttu täielikult ellu viia. Sellegipoolest olen väga rahul sellega, mida suutsime niivõrd lühikese ajaga saavutada. Kõik peamised mänguosad said realiseeritud ning moodustasid tugeva ja kasutajasõbraliku terviku.
See protsessi lõppfaas andis tugeva kinnituse, kui oluline on süsteemne ja terviklik ülevaatus, alles siis hakkavad silma väiksemad vead, katkised seosed või kasutusmugavust häirivad detailid.
Õppisin, et tehniline valmis saamine on vaid pool tööd. Tõeline kasutajakogemus sünnib siis, kui kõik vaated ja interaktsioonid toetavad üksteist loomulikult ja sujuvalt. See nõuab tähelepanelikkust, kannatlikkust ja oskust testida oma tööd nagu oleksin ise lõppkasutaja.

**Karl 19. juuni**

Viimane praktikumi tööpäev ongi läbi ja võib uhkusega öelda, et mäng töötab (enam-vähem). Täna tegin otsast peale kahele levelile oma kunagiste waypointidega rajad, sest uusi ei saanud tiimikaaslane lõpuks ikkagi korrektselt tööle ja minu omad olid kõige lähimal töötamisele. Sain need waypointid ilusti tööle ning meil on hetkel kolm taset, mis peaksid täienisti töötama. Lisaks waypointide lisamisele tegin paarile tasemele ka kujunduse ja parandasin paar nuppu erinevates stseenides ära. Üldiselt läks tänane päev väga kiirelt, sest teha oli tohutult palju, kuid enamus sellest sai tehtud õnneks ja mäng on nüüd mängitav.

Peamine asi, mida võis viimasest paarist päevast õppida on see, et viimasel minutil ei tasu oma projekti enam ümber leiutada. Eriti kui olemasolev juba töötab

Homme ongi juba kaitsmine, nii et tuleb loota, et mäng ka homme hommikul samamoodi töötab nagu täna.

**Rene 19. juuni**

Täna tegelesin peamiselt sellega, et saada valmis lõpp produkt, mida saaks veebi üles laadida ja homme kaitsmistel näidata. Selle jaoks oli vaja lisada levelitele kaunistavaid elemente nt: puid, põõsaid, maju, parklaid jne. Kui see sai tehtud ja mäng oli üles laaditud oli vaja hakata erinevaid tõrkeid lahendama, mis tekkisid, kui mängu veebi üles laadisin. Pärast seda tegelesin auto spawneri parandamisega. Kui see tehtud, hakkasin jälle väikesed parandusi tegema erinevatele stseenidele. 

Homme on kaitsmine.

**Jan 19. juuni**

Käes on arenduse viimane päev. Need on vist kõige kiiremad kaks nädalat, mis mul on olnud. Kõigepealt testisin hommikul eile loodud loogikaid: punktide arvutus, kuidas kaamerad liiguvad jne. Autode sõitmine ja CarController on hetkel veel bugine. Peale seda jätkasin punktisüsteemi testimise ja mõtlemisega, kas ja mida võiks muuta, et seda paremaks ja huvitavamaks teha. Toimus ka viimane kohtumine kliendiga enne homset tähtsat päeva. Lisasin ka kiire UI pop-upi, kus on kirjas level complete ja taseme saavutatud score. Selle sai tööle. Peale selle tegelesin veel kaamera fiximisega, et saaks sisse zoomituna kogu leveli läbi liikuda. Kuna meil osad tasemed muutusid, siis on vaja ka teisele sõidusüsteemile max autode kogus, scoring jne lisada. Päeva jooksul tekkis veel igast pisemaid tegevusi, mis vajasid lahendust. 

Tänase või üldse selle kahe nädala suurim õppetund on see, et niipea ei taha enam ühegi mängu loomisega tegeleda. Samuti meeskonna koostöö sujuvus ja tähtsus. Lahendada sisemisi ja tehnoloogilisi probleeme ühiselt, et ei jääks midagi õhku rippuma.

**Rico 19. juuni**

Täna keskendusin liiklusloogika täiustamisele. Jagasin CarController_v3'e skriptid väiksemateks loogilisteks osadeks, et muuta süsteem selgemaks ja hallatavamaks. Parandasin olukorda, kus autod sõitsid üksteisele otsa – lisasin eesolevate autode tuvastuse ja ohutu pidurdusloogika. Samuti tagasin, et autod reageeriksid korrektselt valgusfooridele, stoppmärkidele ja anna teed tsoonidele. Töötasin ka automaatse despawn'i ning ummikute vältimise mehhanismide kallal. Giti pooles oli vaja lahendada merge-konflikt, misjärel tõstsin õiged failid peaharusse käsitsi. Süsteem töötab nüüd stabiilselt ja peaaegu usaldusväärselt.

Homse kaitsmise jaoks lõin README.md faili ja ning valmistasin koos teistega ette homset esitlust ning testisin veel viimast korda mängu. Homme vaja veel kõige viimane build üles panna.