# 1. Uvod
## 1.1. Svrha
Dokument je namjenjen zaposlenicima i djelatnicima koji rade u poduzeću koje se bavi gradskim prijevozom putnika, te svim korisnicima ili klijentima koji će koristiti njihove usluge. 
## 1.2. Opseg
Softversko rješenje naziva "eBus" će se upotrebljavati za digitalizaciju poslovanja Gradskih autobusa Varaždin. Riječ je o potpuno novom rješenju koje će omogućiti definiranje vozila u voznom parku, definiranje autobusnih stanica, vozila linija i vozni red, te precizno lociranje vozila u stvarnom vremenu. Također, omogućit će strukturirani ispis informacija o voznom parku, stanicama, linijama i voznom redu za sastanke i rasprave. Problemska domena kojom se rješenje bavi obuhvaća sve aspekte vezane uz organizaciju i operacije Gradskih autobusa Varaždin, s fokusom na poboljšanje kvalitete usluge, učinkovitosti poslovnih procesa te bolje informiranosti putnika.Očekujemo da će softversko rješenje "eBus" donijeti sljedeće dobrobiti i unaprjeđenja: povećanje učinkovitosti poslovnih procesa putem digitalizacije i automatizacije, poboljšanje kvalitete usluge putnicima kroz bolju informiranost o voznom redu i lokaciji vozila, smanjenje administrativnih troškova i vremena provedenog u organizaciji voznog parka i linija, povećanje zadovoljstva korisnika kroz brži proces ukrcavanja i preciznije informacije o putovanjima, poboljšanje sigurnosti putnika i vozača kroz precizno lociranje vozila u stvarnom vremenu.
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
## Perspektiva proizvoda
Softversko rješenje "eBus" predstavlja integralni dio infrastrukture Gradskih autobusa Varaždin, čime postaje ključni podsustav u širem kontekstu prijevoznog sustava grada. Nije potpuno neovisno i samostalno, već je integrirano s većim sustavom javnog prijevoza.U odnosu na cjelokupni sustav javnog prijevoza, zahtjevi "eBus" softverskog rješenja moraju biti u skladu s općim zahtjevima i ciljevima prijevoznog sustava. To uključuje osiguravanje točnog voznog reda, precizne lokacije vozila u stvarnom vremenu te pružanje informacija putnicima o raspoloživim linijama i stanicama. Kao vanjski sustavi i softveri koji će biti korišteni u "eBus" rješenju, možemo navesti:
1. Baza podataka: Koristit će se za pohranu informacija o voznom parku, linijama, voznom redu i ostalim relevantnim podacima.
2. Operacijski sustav: Softversko rješenje će biti implementirano na odgovarajućem operativnom sustavu, npr. Windows, Linux ili iOS.
3. Web servisi i API-ji: Mogu se koristiti za dobivanje aktualnih informacija o prometu, vremenskim uvjetima ili drugim relevantnim podacima.
4. Čitači karata: Ako se koriste, zahtijevat će sučelje s "eBus" softverom za provjeru valjanosti karata putnika. 
U slučaju da softversko rješenje direktno koristi hardver i komunikacijske tehnologije, sučelje s njima bit će definirano prema potrebama sustava. Primjerice, ako se koristi GPS tehnologija za lociranje vozila, sučelje će uključivati specifikacije o komunikacijskim protokolima, formatu razmjene podataka i sl. 
Jasno definirana sučelja između "eBus" softverskog rješenja i ostalih povezanih sustava ključna su za integraciju i funkcionalnost cjelokupnog prijevoznog sustava.
## 2.2. Funkcije proizvoda
Glavne funkcije koje softversko rješenje "eBus" treba sadržavati su:
* Softversko rješenje "eBus" treba omogućiti korisnicima pregled svih autobusnih linija i njihovih voznih redova na korisničkom sučelju.
* Vozači moraju moći unijeti informacije o polasku i dolasku na autobusnim stanicama putem mobilne aplikacije.
* Administratori sustava trebaju imati mogućnost generiranja izvještaja o broju putnika koji su koristili određenu autobusnu liniju tijekom određenog razdoblja.
* Sustav treba pružiti grafički prikaz prosječnog vremena dolaska autobusa na određenu stanicu tijekom dana za posljednjih 30 dana.
* Zaposlenici trebaju moći definirati nova vozila u voznom parku i ažurirati informacije o postojećim vozilima.
* Upravitelji sustava moraju imati mogućnost dodavanja i uređivanja informacija o autobusnim stanicama, uključujući njihovu lokaciju i naziv.
* Osoblje zaduženo za operativne procese treba moći definirati nove rute i linije autobusa te ažurirati postojeće.
* Korisnici sa administratorskim ovlastima trebaju imati mogućnost definiranja vozni red za svaku od linija.











