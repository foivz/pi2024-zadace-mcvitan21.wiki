# 1. Uvod
## 1.1. Svrha
Dokument je namjenjen zaposlenicima i djelatnicima koji rade u poduzeću koje se bavi gradskim prijevozom putnika, te svim korisnicima ili klijentima koji će koristiti njihove usluge. 
## 1.2. Opseg
Softversko rješenje naziva "eBus" će se upotrebljavati za digitalizaciju poslovanja Gradskih autobusa Varaždin. Riječ je o potpuno novom rješenju koje će omogućiti definiranje vozila u voznom parku, definiranje autobusnih stanica, voznih linija i vozni red, te precizno lociranje vozila u stvarnom vremenu. Također, omogućit će strukturirani ispis informacija o voznom parku, stanicama, linijama i voznom redu za sastanke i rasprave. Problemska domena kojom se rješenje bavi obuhvaća sve aspekte vezane uz organizaciju i operacije Gradskih autobusa Varaždin, s fokusom na poboljšanje kvalitete usluge, učinkovitosti poslovnih procesa te bolje informiranosti putnika. Očekujemo da će softversko rješenje "eBus" donijeti sljedeće dobrobiti i unaprjeđenja: povećanje učinkovitosti poslovnih procesa putem digitalizacije i automatizacije, poboljšanje kvalitete usluge putnicima kroz bolju informiranost o voznom redu i lokaciji vozila, smanjenje administrativnih troškova i vremena provedenog u organizaciji voznog parka i linija, povećanje zadovoljstva korisnika kroz brži proces ukrcavanja i preciznije informacije o putovanjima, poboljšanje sigurnosti putnika i vozača kroz precizno lociranje vozila u stvarnom vremenu.
## 1.2. Definicije, akronimi i skraćenice
* SRS (Software Requirements Specification): Dokument koji opisuje funkcionalne i nefunkcionalne zahtjeve za softverski sustav.
* eBus: Naziv softverskog rješenja za digitalizaciju poslovanja Gradskih autobusa Varaždin.
* Vozni park: Skup vozila kojima upravlja Gradski autobusi Varaždin.
* Autobusna stanica: Mjesto na kojem putnici ulaze i izlaze iz autobusa.
* Vozna linija: Rutiranje koje određuje putanju kojom autobus vozi.
* Vozni red: Raspored polazaka i dolazaka autobusa na određenim stanicama.
* Precizno lociranje: Tehnologija koja omogućava točno određivanje položaja vozila u stvarnom vremenu.
* Umirovljenici: Osobe koje su u mirovini i često koriste gradski prijevoz za svakodnevne aktivnosti.
* Sustav za prodaju karata: Softversko rješenje koje omogućuje kupnju karata za autobus putem kioska ili drugih uređaja.
* Čitač karata: Uređaj koji omogućuje provjeru valjanosti karte prilikom ulaska u autobus.
* Sigurnosni aspekti: Mjere koje osiguravaju zaštitu podataka i sigurnost putnika i vozila.
* Poslovni procesi: Skup aktivnosti koje se provode radi postizanja određenog poslovnog cilja.
## 1.4. Reference
U SRS-u se referenciraju sljedeći dokumenti, web stranice, standardi i druge specifikacije:
* IEEE 830-1998: IEEE Standard for Software Requirements Specifications - Standard koji definira format i sadržaj specifikacije softverskih zahtjeva - https://ieeexplore.ieee.org/document/720574
* Gradski autobusi Varaždin - Interni dokumenti i informacije koje su dostupne tvrtki Gradski autobusi Varaždin
* Nacionalni standardi za zaštitu podataka - Relevantni nacionalni standardi koji se primjenjuju na sigurnosne aspekte softverskog rješenja
* Dokument opisa problemske domene - https://elf.foi.hr/mod/resource/view.php?id=88339
* Web stranica Gradski autobusi Varaždin - Izvor informacija o uslugama, rutama, voznom redu i ostalim detaljima vezanim uz Gradski autobusni prijevoz Varaždin - https://varazdin.hr/upload/2023/08/kopija_finalno_linije_za_print_od_1-12-2021_64ed87414114d.pdf
## 1.5. Struktura dokumenta
U daljnjem dokumentu će se nalaziti općeniti opis softverskog rješenja te će biti opisana sama perspektiva proizvoda I koje funkcije proizvod sadrži. Također će biti opisane karakteristike korisnika, ograničenja, pretpostavke I ovisnosti te ostalo.
# 2. Općeniti opis
## 2.1. Perspektiva proizvoda
Softversko rješenje "eBus" predstavlja integralni dio infrastrukture Gradskih autobusa Varaždin, čime postaje ključni podsustav u širem kontekstu prijevoznog sustava grada. Nije potpuno neovisno i samostalno, već je integrirano s većim sustavom javnog prijevoza. U odnosu na cjelokupni sustav javnog prijevoza, zahtjevi "eBus" softverskog rješenja moraju biti u skladu s općim zahtjevima i ciljevima prijevoznog sustava. To uključuje osiguravanje točnog voznog reda, precizne lokacije vozila u stvarnom vremenu te pružanje informacija putnicima o raspoloživim linijama i stanicama. Kao vanjski sustavi i softveri koji će biti korišteni u "eBus" rješenju, možemo navesti:
1. Baza podataka: Koristit će se za pohranu informacija o voznom parku, linijama, voznom redu i ostalim relevantnim podacima.
2. Operacijski sustav: Softversko rješenje će biti implementirano na odgovarajućem operativnom sustavu, npr. Windows, Linux ili iOS.
3. Web servisi i API-ji: Mogu se koristiti za dobivanje aktualnih informacija o prometu, vremenskim uvjetima ili drugim relevantnim podacima.
4. Čitači karata: Ako se koriste, zahtijevat će sučelje s "eBus" softverom za provjeru valjanosti karata putnika. 
U slučaju da softversko rješenje direktno koristi hardver i komunikacijske tehnologije, sučelje s njima bit će definirano prema potrebama sustava. Primjerice, ako se koristi GPS tehnologija za lociranje vozila, sučelje će uključivati specifikacije o komunikacijskim protokolima, formatu razmjene podataka i sl. 

Jasno definirana sučelja između "eBus" softverskog rješenja i ostalih povezanih sustava ključna su za integraciju i funkcionalnost cjelokupnog prijevoznog sustava.
## 2.2. Funkcije proizvoda
Glavne funkcije koje softversko rješenje "eBus" treba sadržavati su:
* Prikaz dohvaćenih podataka
* Unos podataka
* Izrada izvještaja
* Prikaz statističkih podataka
* Definiranje vozila
* Definiranje autobusnih stanica
* Definiranje voznih linija
* Definiranje voznog reda

Ove funkcije omogućuju temeljne operacije za upravljanje i korištenje gradskim autobusnim prijevozom te zadovoljavaju osnovne potrebe putnika i tvrtke Gradski autobusi Varaždin.
## 2.3. Karakteristike korisnika
Softversko rješenje "eBus" će koristiti različite grupe korisnika, od kojih svaka ima svoje specifične karakteristike i potrebe. Identificirane grupe korisnika uključuju:
1. Vozači autobusa: Vozači su odgovorni za vožnju autobusa i provjeru valjanosti karata putnika. Obično imaju srednje ili niže obrazovanje, a njihova tehnička pismenost može varirati. Koriste softver za provjeru voznog reda i lokacije autobusa te za evidentiranje prodanih karata.
2. Zaposlenici u upravi: Upravno osoblje je odgovorno za upravljanje vozilima, vozilima linijama i vozni redom te za generiranje izvještaja. Obično imaju srednje ili više obrazovanje, a njihova računalna pismenost je obično visoka. Koriste softver za definiranje i upravljanje operativnim aspektima poslovanja tvrtke.
3. Putnici: Putnici su krajnji korisnici softverskog rješenja koji koriste usluge gradskog autobusnog prijevoza. Njihova računalna pismenost i tehnička spretnost mogu varirati, ali se očekuje da većina korisnika ima osnovno znanje o korištenju mobilnih aplikacija i interneta. Koriste softver za pristup informacijama o voznim linijama, voznim redovima, kupovinu karata i praćenje lokacije autobusa u stvarnom vremenu.
4. Administratori sustava: Administratori su odgovorni za održavanje i administraciju softverskog rješenja "eBus". Obično imaju napredno tehničko znanje i iskustvo u administraciji softverskih sustava. Koriste softver za upravljanje korisničkim računima, sigurnosnim postavkama i održavanje sustava.

Karakteristike korisnika se razlikuju prema razini obrazovanja, tehničke pismenosti, iskustva u korištenju računala te razini pristupa i ovlasti unutar softverskog rješenja. Očekuje se da će vozači koristiti softver svakodnevno, dok će ostale grupe korisnika koristiti softver prema svojim potrebama i zadacima.
## 2.4. Ograničenja
Pri razvoju softverskog rješenja "eBus" postoje različita ograničenja koja mogu utjecati na njegov razvoj i funkcionalnost. Neka od tih ograničenja uključuju:
1. Zakonske regulative: Softversko rješenje mora biti usklađeno s relevantnim zakonima i regulativama, kao što su GDPR odredbe o zaštiti osobnih podataka, fiskalizacija za prodaju karata te opća sigurnosna pravila za obradu osjetljivih informacija.
2. Hardverska ograničenja: Razvoj softvera mora uzeti u obzir ograničenja hardvera na kojem će se izvršavati, uključujući kapacitet baterije, memoriju, procesor i mogućnosti povezivanja.
3. Prilagodba drugim sustavima: Potrebno je uzeti u obzir prilagodbu softverskog rješenja s postojećim sustavima, uključujući interakciju s postojećim infrastrukturnim i informacijskim sustavima.
4. Sigurnost aplikacije: Budući da softversko rješenje uključuje praćenje i upravljanje vozilima u stvarnom vremenu, potrebno je osigurati visoku razinu sigurnosti kako bi se spriječile potencijalne prijetnje i zlouporabe.
5. Zahtjevi za pouzdanost: Softversko rješenje mora biti izgrađeno s visokim standardima pouzdanosti kako bi osiguralo stabilnost i funkcionalnost u svim uvjetima. To može uključivati korištenje određenih pristupa, alata, praksi i standarda u programiranju, modeliranju i testiranju softverskog rješenja.

Svako od ovih ograničenja zahtijeva pažljivo planiranje i implementaciju tijekom razvojnog procesa kako bi se osiguralo usklađivanje s zahtjevima, sigurnost, pouzdanost i funkcionalnost softverskog rješenja.
## 2.5. Pretpostavke i ovisnosti
Pri razvoju softverskog rješenja "eBus", postoje određene pretpostavke i otvorena pitanja koja mogu utjecati na zahtjeve navedene u ovom dokumentu. Neke od tih pretpostavki i ovisnosti uključuju:
1. Promjene zakonske regulative: Mogućnost promjena zakonskih propisa, poput novih pravila o zaštiti podataka ili promjena u propisima o javnom prijevozu, može zahtijevati modifikacije definiranih zahtjeva.
2. Nova verzija vanjskog API-ja: Ako se softversko rješenje oslanja na vanjske servise ili API-je, izlazak nove verzije tih API-ja može zahtijevati prilagodbe ili nadogradnje softverskog rješenja kako bi ostalo kompatibilno i funkcionalno
3. Tehnološke promjene: Napredak tehnologije ili izlazak novih verzija operativnih sustava, programskih jezika ili razvojnih okvira može utjecati na zahtjeve i funkcionalnosti softverskog rješenja.
4. Promjene u poslovnom okruženju: Promjene u poslovnom okruženju, kao što su promjene u strategiji tvrtke ili konkurentna ponuda na tržištu, mogu zahtijevati prilagodbe u zahtjevima softverskog rješenja.
5. Raspoloživost resursa: Ovisnost o vanjskim resursima, poput dostupnosti određenih tehnologija ili usluga, može utjecati na implementaciju i funkcionalnost softverskog rješenja.

Ove pretpostavke i ovisnosti treba pratiti tijekom razvoja softverskog rješenja kako bi se moguće promjene ili zahtjevi pravovremeno identificirali i obradili.
## 2.6. Ostalo
Osim prethodno navedenih dijelova, postoje i drugi bitni aspekti problemske domene i budućeg softverskog rješenja koji mogu biti važni, a nisu detaljno opisani u prethodnim dijelovima dokumenta. Neki od tih aspekata uključuju:
1. Korisničko iskustvo: Važno je osigurati intuitivno i korisnički prihvatljivo sučelje za sve korisničke grupe, uz naglasak na jednostavnosti korištenja i efikasnosti.
2. Održivost i skalabilnost: Potrebno je razmotriti održivost softverskog rješenja u smislu mogućnosti nadogradnje, popravaka i skalabilnosti kako bi se omogućilo prilagođavanje budućim zahtjevima i rastu korisnika.
3. Sigurnost podataka: Zaštita osobnih podataka putnika, financijskih transakcija i drugih osjetljivih informacija ključna je za povjerenje korisnika i usklađivanje s relevantnim zakonima i propisima.
4. Podrška i održavanje: Planiranje post-deployment podrške, uključujući mogućnost nadogradnji, rješavanje problema i korisničku podršku, važno je za dugoročnu uspješnost softverskog rješenja.
5. Testiranje: Osiguravanje visoke kvalitete softvera kroz temeljito testiranje svih funkcionalnosti i scenarija korištenja ključno je za izbjegavanje grešaka i nedostataka u proizvodnji.

Ovi aspekti su važni za uspješan razvoj, implementaciju i održavanje softverskog rješenja te ih je stoga potrebno uzeti u obzir tijekom cijelog procesa razvoja.

# 3. Funkcionalni zahtjevi

Identifikator | FZ-1
-|-
Zahtjev | Sustav će omogućiti prikaz svih autobusnih linija I njihovih voznih redova.
Obrazloženje | Ovaj zahtjev je potreban kako bi putnici imali pristup informacijama o dostupnim autobusnim linijama I voznim redovima, što će im olakšati planiranje putovanja I poboljšati korisničko iskustvo.
Način provjere | Korisnik može pregledati sve autobusne linije i vožnje na korisničkom sučelju, pri ćemu će biti prikazane sve dostupne linije I pripadajući vozni redovi.
Prioritet | 1
Izvor/Porijeklo | Korisnički zahtjev.

Identifikator | FZ-2
-|-
Zahtjev | Sustav će omogućiti vozačima unos informacija o polasku I dolasku na autobusnim stanicama putem mobilne aplikacije.
Obrazloženje | Ovaj zahtjev je ključan kako bi vozači mogli ažurirati informacije o polascima I dolascima na stanicama u stvarnom vremenu, što će osigurati točnost voznog reda I informacije za putnike.
Način provjere | Vozač može uspješno unjeti informacije o polasku I dolasku na određenu autobusnu stanicu putem mobilne aplikacije, pri čemu će unesene informacije biti vidljive na korisničkom sučelju.
Prioritet | 1
Izvor/Porijeklo | Zahtjev je iz analize potreba vozača i zahtjeva naručitelja.

Identifikator | FZ-3
-|-
Zahtjev | Sustav će omogućiti administratorima generiranje izvještaja o broju putnika koji su koristili određenu autobusnu liniju tijekom određenog razdoblja.
Obrazloženje | Ovaj zahtjev je bitan za praćenje iskorištenosti autobusnih linija I planiranje optimizacija u slučaju potrebe. Izvještaji će omogućiti administratorima uvid u prometnost pojedinih linja te donošenje informiranih odluka.
Način provjere | Administrator može generirati izvještaj koji sadrži informacije o broju putnika koji su koristili određenu autobusnu liniju tijekom određenog razdoblja. Izvještaj će biti točan I trenutan.
Prioritet | 1
Izvor/Porijeklo | Ključni zahtjev tijekom analize potreba administratora I naručitelja zahtjeva.

Identifikator | FZ-4
-|-
Zahtjev | Sustav će omogućiti grafički prikaz prosječnog vremena dolaska na određenu stanicu tijekom dana za posljednih 30 dana.
Obrazloženje | Ovaj zahtjev je ključan kako bi putnici mogli planirati svoje putovanje na temelju prosječnih vremena dolaska autobus ana određene stanice.
Način provjere | Korisnik može pregledati grafički prikaz koji prikazuje prosječno vrijeme dolaska autobusa na određenu stanicu za svaki sat tijekom dana.
Prioritet | 2
Izvor/Porijeklo | Korisnički zahtjev.

Identifikator | FZ-5
-|-
Zahtjev | Sustav će omogućiti zaposlenicima definiranje novih vozila u voznom parku I ažuriranje informacija o postojećim vozilima.
Obrazloženje | Ovaj zahtjev omogućuje osoblju zaduženom za vozni park da ažurira informacije o vozilima, uključujući dodavanje novih vozila ili izmjenu podataka o postojećim. To je bitno za održavanje ažurnih informacija o dostupnim vozilima I njihovom stanju.
Način provjere | Zaposlenik može uspješno dodati novo vozilo u sustav Ili ažurirati informacije o postojećem vozilu, pri čemu će promjene biti vidljive na korisničkom sučelju.
Prioritet | 3
Izvor/Porijeklo | Zahtjev je indetificiran tijekom radionice s osobljem koje je zaduženo za vozni park.

Identifikator | FZ-6
-|-
Zahtjev | Sustav će omogućiti upraviteljima sustava dodavanje I uređivanje informacija o autobusnim stanicama, uključujući njihovu lokaciju I naziv.
Obrazloženje | Ovaj zahtjev je ključan kako bi upravitelji sustava mogli održavati ažurne informacije o autobusnim stanicama , uključujući njihovu lokaciju I naziv. To je bitno za pružanje točnih informacija putnicima I ispravno funkcioniranje sustava rute.
Način provjere | Upravitelj sustava može dodati novu autobusnu stanicu u sustav ili ažurirati informacije o postojećoj autobusnoj stanici, pri ćemu će promjene biti vidljive na korisničkom sučelju.
Prioritet | 2
Izvor/Porijeklo | Zahtjev upravitelja sustava kako bi bila osigurana točnost podataka.

Identifikator | FZ-7
-|-
Zahtjev | Sustav će omogućiti osoblju zaduženom za operativne procese definiranje novih ruta I linija autobusa te ažuriranje postojećih.
Obrazloženje | Ovaj zahtjev omogućava osoblju zaduženom za operativne procese da prilagodi mrežu autobusnih linija prema potrebama korisnika I promjenama u zahtjevima prijevoza. To je bitno za prilagodbu sustava promjenama u potražnji I osiguravanje učinkovitog prijevoza.
Način provjere | Osoblje zaduženo za operativne procese može uspješno dodati novu rutu ili liniju autobusa u sustav ili ažurirati informacije o postojećoj ruti ili liniji, pri čemu će promjene biti vidljive na korisničkom sučelju.
Prioritet | 3
Izvor/Porijeklo | Zahtjev osoblja zaduženog za operativne procese.

Identifikator | FZ-8
-|-
Zahtjev | Sustav će omogućiti korisnicima s administratorskim ovlastima definiranje voznog reda za svaku od linija.
Obrazloženje | Ovaj zahtjev omogućava korisnicima s administratorskim ovlastima da prilagode vozne redove prema potrebama putnika I promjenama u zahtjevima prijevoza. To je bitno za osiguranje točnih informacija o vermenima polazaka I dolazaka te olakšava planiranje putovanja putnicima.
Način provjere | Korisnik s administratorskim ovlastima može uspješno dodati  ili ažurirati vozni red za određenu liniju autobusa, pri čemu će promjene biti vidljive na korisničkom sučelju.
Prioritet | 2
Izvor/Porijeklo | Administratorski zahtjev kako bi se osiguralo ažuriranje i prilagodba voznih redova.

## 3.1. Dinamika realizacije zahtjeva
Svi zahtjevi realizirani u inicijalnoj verziji: U ovoj situaciji, sve funkcionalnosti koje su opisane u specifikaciji zahtjeva bit će implementirane u prvoj verziji softvera. To znači da će softver biti isporučen sa svim funkcijama koje su bile definirane kao prioritetne i bitne za funkcionalnost proizvoda.

# 4. Nefunkcionalni zahtjevi
## 4.1. Izgled softvera
Software će koristiti korporativni stil koji će biti dizajniran u skladu s korporativnim identitetom tvrtke, koristeći formalan I profesionalan stil dizajna. Definirana paleta boja će biti u  bojama Brenda tvrtke te će sučelje biti jednostavno I intuitivno za korisnike s jasnim navigacijskim uputama.
## 4.2. Sigurnost i privatnost
U specifikaciji zahtjeva, zahtjevi povezani s sigurnošću i privatnošću podataka su ključni kako bi se osiguralo da softver pruža adekvatnu zaštitu korisničkih podataka i pridržava se relevantnih zakonskih i regulatornih zahtjeva. Evo nekoliko primjera takvih zahtjeva:
1. Zahtjevi za enkripciju podataka: Zahtjev da se osjetljivi korisnički podaci enkriptiraju prilikom prijenosa preko mreže ili pohrane na poslužiteljima radi zaštite od neovlaštenog pristupa.
2. Zahtjevi za autentikaciju i autorizaciju: Osiguravanje da korisnici moraju proći autentikaciju kako bi pristupili svojim računima, te definiranje jasnih pravila i pristupnih razina za kontrolu pristupa podacima.
3. Usklađenost s pravnim okvirom: Zahtjev da softver bude u skladu s relevantnim zakonima i propisima koji se odnose na privatnost podataka, kao što su Opća uredba o zaštiti podataka ili drugi lokalni propisi.
4. Pravila zaštite privatnosti: Definiranje pravila i postupaka za zaštitu privatnosti korisnika, uključujući pravilno rukovanje osobnim podacima, ograničavanje pristupa podacima samo ovlaštenim osobama i osiguravanje transparentnosti u vezi s korištenjem podataka.
