# Neon Escape v0.1

## Projektni tim:
- Magdalena Markovinović  
- Niko Lončar  
- David Matijanić  
- Dino Primorac  
- Vito Petrinjak  
- Marin Orejaš  
- Leonardo Andrašić  
- Ilan Blažek  
- Roko Horvat  
- Nimaj Dupanović  
- Marko Posavec  
- Šime Braica  
- Toni Ivanović  

Varaždin, Travanj 2024.

## Sadržaj
1. [Sažetak](#1-sažetak)
2. [Igranje](#2-igranje)
    - 2.1. [Mehanike igre](#21-mehanike-igre)
    - 2.2. [Progresija igre](#22-progresija-igre)
    - 2.3. [Izazovi i nagrade](#23-izazovi-i-nagrade)
    - 2.4. [Sučelje i korisničko iskustvo](#24-sučelje-i-korisničko-iskustvo)
3. [Priča i okružje](#3-priča-i-okružje)
    - 3.1. [Postavke svijeta](#31-postavke-svijeta)
    - 3.2. [Likovi](#32-likovi)
4. [Vizuali](#4-vizuali)
    - 4.1. [Vizualni stil](#41-vizualni-stil)
    - 4.2. [Dizajn likova](#42-dizajn-likova)
    - 4.3. [Dizajn okružja](#43-dizajn-okružja)
5. [Zvuk i glazba](#5-zvuk-i-glazba)
    - 5.1. [Zvučni efekti](#51-zvučni-efekti)
    - 5.2. [Glazba](#52-glazba)
6. [Tehnički opis](#6-tehnički-opis)
    - 6.1. [Stroj igre](#61-stroj-igre)
    - 6.2. [Platforme](#62-platforme)
    - 6.3. [Sustavski zahtjevi](#63-sustavski-zahtjevi)
7. [Plan razvoja](#7-plan-razvoja)
    - 7.1. [Ključne točke](#71-ključne-točke)
    - 7.2. [Pregled proračuna](#72-pregled-proračuna)
    - 7.3. [Analiza rizika](#73-analiza-rizika)
8. [Marketing i monetizacija](#8-marketing-i-monetizacija)
    - 8.1. [Marketinška strategija](#81-marketinška-strategija)
    - 8.2. [Strategija monetizacije](#82-strategija-monetizacije)
9. [Dodaci](#9-dodaci)
    - 9.1. [Reference](#91-reference)
    - 9.2. [Izvori i licence](#92-izvori-i-licence)
    - 9.3. [Riječnik](#93-riječnik)
    - 9.4. [Dnevnik promjena](#94-dnevnik-promjena)

# 1. Sažetak

Projekt igre koji se razvija predstavlja izuzetnu sinergiju klasičnog 2D platformera i akcijskog cyberpunk žanra oživljen kroz estetiku i tehnologiju osamdesetih i devedesetih godina. Igrači se uranjaju u svijet budućnosti gdje tehnologija preplavljuje društvo. Svaki level je posebno dizajniran kako bi pružio jedinstvene izazove i napredak u vidu oružja i ostalih tehnologija dok igrači navigiraju kroz složene platforme u borbi s neprijateljima izbjegavajući opasnosti i želji za napretkom odnosnom dostizanje nove razine.

Ciljana publika ovog projekta proširuje se od ljubitelja retro igara koji će uživati u nostalgičnom povratku na klasični gameplay do novih generacija igrača koji traže svježa i inovativna igračka iskustva. Edukativni aspekt igre je suptilan ali značajan. Igra ne samo da služi kao sredstvo zabave već i kao platforma za učenje odnosno kritičko promišljanje i smišljanja najbolje taktike za dostizanje napredaka. Koncepti kao što su tehnologije i okruženje Cyberpunka ulijeva dozu znatiželje za igrače koju su se susretali s tom igrom te žele vidjeti neke reference kako je tim od 13 ljudi odradio jedna projekt s tom tematikom na drugačiji način nego u originalu.

Jedinstvenost ovog projekta leži u njegovom dvostrukom pristupu a to su kao sredstvu zabave i kao edukativnom alatu. Igra je razvijena unutar TIC-80 konzole odavanjem počasti retro igraćim sustavima i pružanjem platforme koja je istovremeno intuitivna i pristupačna za programiranje na nekoj fakultetskoj razini budući da se većina razvojnog tima nikada nije susrela s razvojem video igre. Ovaj pristup je poziv na razumijevanje i učenje osnova koda koje su temeljne za stvaranje igara te također ostali aspekti razvoja poput izrade dokumentacije testiranja dizajniranja levela te likova i slično. Igra je implementirana tako da prikazuje mogućnosti odnosno jednostavnost korištenja TIC okruženja za akademske svrhe.

# 2. Igranje

U ovom dijelu opisuju se osnovne mehanike igre sa svojim ključnim mehanizmima. Također biti će riječi o cijeloj progresiji igre kakao igrač može rješavati izazove putem kojih dobiva nagrade za napredovanje u igri rješavanje nadolazećih izazova. Ukratko će se opisati i korisničko sučelje odabir dizajna i sveukupno korisničko iskustvo.

## 2.1. Mehanike igre
- **Hodanje**  
  Lik se može kretati lijevo i desno.  
  Kontrole za hodanje: Tipke za smjer (A/D)  
- **Skakanje**  
  Lik može skočiti na višu platformu ili preko prepreka.  
  Kontrola za skakanje: Tipka za skok (tipka SPACE)  
- **Penjanje po ljestvama**  
  Lik može koristiti ljestve za penjanje gore ili dolje.  
  Kontrole za penjanje: Tipke za smjer gore/dolje (tipke W/S)  
- **Pucanje**  
  Lik može ispaljivati metke prema neprijateljima.  
  Kontrola za pucanje: Tipka za pucanje (tipka F)  
- **Mijenjanje puške**  
  Lik automatski mijenja pušku kada prođe preko nove puške na tlu.  
  Lik također može mijenjati pušku (tipka E) mogu se mijenjati samo one puške koje je lik do sada skupio  
  Mehanika promjene: Detekcija sudara s novom puškom automatsko preuzimanje nove puške.  

## 2.2. Progresija igre
Ovaj podnaslov opisuje kako igrač napreduje kroz različite faze igre uključujući strukturu razina povećanje poteškoća i mehanike koje utječu na napredovanje. 

- **Razine**  
  Igra sadrži 4 razine. Prva razina ne sadrži prepreke već služi kao tutorial igraču kako bi naučio osnovne mehanike. Ostale tri razine postaju progresivno sve teže kada je u pitanju izbjegavanje i jačina samog neprijatelja.
- **Oružje i neprijatelji**  
  Kako igrač ostvaruje napredak u igri tako može i prikupiti i bolje oružje koje je jače od prethodnih. Neprijatelji također postaju jači na svakoj razini te ih je teže izbjeći što čini svaku razinu težom od prethodne.
- **Život**  
  Igrač započinje igru s 5 života gubljenje svih života vraća igrača na prvi level.

## 2.3. Izazovi i nagrade
U ovoj sekciji opisuje se kako igra koristi izazove da bi zadržala interes igrača i kako nagrade pružaju poticaj za napredovanje. Fokus je na različitim tipovima izazova kako se oni povećavaju i koje nagrade igrač može očekivati za uspješno savladavanje istih.

- **Izazovi**  
  Prepreke kao što su šiljci i područja sa lavom oduzimaju sav život igraču ako dođe u koliziju s njima. Igrač mora pažljivo izbjegavati ove opasnosti skakanjem i planiranjem kretanja.  
  Također postoje robotski stražari koji mogu pucati na igrača i nanijeti mu štetu. Dolazak u koliziju s neprijateljem isto nanosi štetu igraču. Neprijatelji postaju progresivno jači svakom novom razinom, što ih čini težim za poraziti i izbjeći.

- **Nagrade**  
Igrač prelazi u sljedeću razinu ili svijet nakon uspješno završenih zadataka ili savladanih prepreka. Novi leveli uvode svježe izazove i dodatnu dinamiku, čime se igra održava zanimljivom i angažirajućom. Također, sakupljanje i otključavanje jačeg oružja omogućava igraču učinkovitije borbe protiv snažnijih neprijatelja u višim razinama. 


### 2.4. Sučelje i korisničko iskustvo
**Početni zaslon**
- Naziv igre: naziv igre je Neon Escape te se on nalazi na vrhu zaslona, tekst konstantno mijenja boju (crvena / zelena) te on treperi.
- Glavni izbornik: elementi “Play” i “Quit”, označeni element je posebno naznačen crvenom pozadinom
- Rub: početni zaslon ima rub koji također mijenja boju i treperi zajedno s tekstom

**Završni zaslon**
- Tekst: “You Won!” konstantno mijenja boju (crvena / zelena) te on treperi, također na završnom zaslonu postoji tekst “START (space) for exit” koji daje informaciju korisniku kako se vratiti na početni zaslon.
- Rub: početni zaslon ima rub koji također mijenja boju i treperi zajedno s tekstom.

**Head-Up Display**
- Broj života: igrica pruža vizualni prikaz preostalih života
- Prikaz trenutne puške: igrica pruža vizualni prikaz puške koja se trenutno koristi
- Indikator levela: igrica prikazuje level na kojem se igrač trenutno nalazi

**Kontrole**
- Upute za kontrole: upute koje prikazuju osnovne kontrole igre na prvom levelu.

## 3. Priča i okružje
U ovom poglavlju opisuju se likovi i svijet u kojem će se odvijati radnja videoigre.

### 3.1. Postavke svijeta
Svijet videoigre smješten je u futuristički ambijent. Glavni junak započinje svoj bijeg iz velike tvornice čipova korporacije "Nova Tech". Na svom putu izbjegava robotske stražare, smrtonosne šiljke i lavu. Tvornica kroz koju prolazi prepuna je platformi koje omogućuju igraču penjanje kako bi izbjegao neprijatelje, ljestava koje pomažu igraču da dosegne nepristupačna mjesta te vrata koja služe za prelazak na sljedeći nivo. Okruženje je opremljeno strojevima, računalima i drugim futurističkim predmetima, čime se dodatno pojačava dojam bijega iz futurističke tvornice

### 3.2. Likovi
Glavni lik videoigre je Triden, običan radnik koji postaje heroj otpora. Triden je hrabar i odlučan, sposoban suprostaviti se moćnoj korporaciji kako bi zaštitio slobodu i istinu. Njegove vještine skakanja i brzina čine ga neustrašivim u bijegu od stražara koji ga pokušavaju spriječiti te izazovima koje mu postavlja okolina. 

## 4. Vizuali
U ovom poglavlju, istražujemo estetiku i dizajn koji oblikuju svijet igre. Analiziramo vizualni stil, od umjetničke inspiracije do opisa okruženja i glavnih likova, istražujući kako ti elementi zajedno stvaraju jedinstvenu atmosferu i doživljaj igre.

### 4.1. Vizualni stil
Vizualni stil igre "Neon Escape" osmišljen je da ovjekovječuje estetiku cyberpunk žanra. Inspiracija dolazi iz klasičnih 2D platformera iz 80-ih i 90-ih godina, s modernim pomakom prema detaljnijim i bogatijim grafičkim prikazima. Igre iz ovog razdoblja karakteriziraju jarke boje i kontrasti, koje su ovdje kombinirane s futurističkim dizajnom kako bi se stvorila dinamično i vizualno privlačno okruženje.

### 4.2. Dizajn likova
Glavni lik, Triden, dizajniran je na jednostavan način sa stiliziranim radničkim odijelom. Dizajn uključuje i puške koje aludiraju na njegovu borbu protiv tehnološki naprednih neprijatelja, pružajući igračima osjećaj snage i spremnosti za suočavanje s izazovima.
Neprijatelji su robotske prirode, dizajnirani s elementima industrijskih strojeva i oružja. Njihov dizajn je jednostavan, ali svaki neprijatelj ima specifične karakteristike koje ga čine jedinstvenim. Osim robota, prisutni su i statični "neprijatelji" poput smrtonosnih šiljaka i lave, što dodatno doprinosi opasnom okruženju.

### 4.3. Dizajn okružja
Okruženje igre smješteno je u futurističku tvornicu čipova korporacije "Nova Tech". Tvornica je prikazana kao struktura ispunjena strojevima i različitim industrijskim elementima. Platforme i ljestve su ključni elementi dizajna okruženja, omogućujući igraču da se kreće kroz različite razine tvornice. Svaka razina ima jedinstvene izazove i prepreke koje igrač mora savladati, doprinoseći sveukupnoj dinamici igre.

## 5. Zvuk i glazba
U ovom poglavlju istražujemo audiosferu igre, od zvučnih efekata koji oblikuju svijet igre do opisa glazbenog stila i tema. Otkrivamo kako zvuk i glazba doprinose atmosferi i emocionalnoj dubini igraćeg iskustva u našoj igri.

### 5.1. Zvučni efekti
Zvučni efekti imaju specifičan i prepoznatljiv zvuk koji se savršeno uklapa u futuristički, neon-osvijetljen svijet igre. 
Zvučni dizajn obuhvaća sljedeće elemente:
- **Pucnjevi:** koristeći digitalne zvukove sa visokom stopom iskrivljenja (distortion), efekti pucnjave odjekuje sa energijom. Zvukovi su oštri, sa naglašenim visokim frekvencijama.
- **Skakanj:** zvuk skakanja je napravljen koristeći sintetizirane tonove s brzim izvršavanjem efekta koji je visoke frekvencije.
- **Interakcija** s okruženjem: efekti za otvaranje vrata, prikupljanje predmeta i aktiviranje različitih mehanizama koriste zvukove s digitalnim klikovima kako bi se pridonijelo ambijentu tehnologije.
- **Umiranje Likova:** kada lik primi udarac ili umre, zvučni efekti su duboki i zloslutni, sa spuštanjem tona i dodavanjem reverberacije, što doprinosi dramatičnosti trenutka.
- **Neprijatelji:** zvučni efekti koraka neprijatelja su duboki i teški kako bi se dodalo osjećaju straha i zlokobnosti neprijatelja. 

### 5.2. Glazba
Glazba u igri prati akciju i mijenja se ovisno o situaciji. Uključuje energične skladbe tijekom borbi i napetih situacija te smirenije melodije tijekom istraživanja i manje intenzivnih trenutaka.

## 6. Tehnički opis
Ovaj dio opisuje tehničke aspekte igre uključujući korištene tehnologije platforme za koje je igra dostupna i sustavske zahtjeve.

### 6.1. Stroj igre
Igra je razvijena korištenjem TIC-80 konzole što omogućava jednostavno programiranje i kreiranje retro stil igara.

### 6.2. Platforme
Igra je dostupna za Windows Mac i Linux platforme.

### 6.3. Sustavski zahtjevi


## 7. Plan razvoja
Ova sekcija obuhvaća plan razvoja igre ključne točke u razvoju proračun i analizu rizika.

### 7.1. Ključne točke
- **Alpha verzija:** Testiranje osnovnih mehanika igre.
- **Beta verzija:** Dodavanje svih sadržaja i funkcionalnosti početak testiranja bugova.
- **Release kandidat:** Završno testiranje i poliranje igre prije konačnog izdanja.

### 7.2. Pregled proračuna

# PREGLED PRORAČUNA

| **Vrsta troška** | **1. mjesec** | **2. mjesec** | **3. mjesec** | **4. mjesec** | **Ukupno** |
|---------------------------|----|----|----|----|--------|
| **1. Plaće i nadoknade**  |    |    |    |    |        |
| **Razvoj igre**           |    |    |    |    |        |
| Projekt menadžer          | 1700 | 1500 | 1700 | 1500 | 6400   |
| Glavni programer          | 1500 | 1200 | 1500 | 1200 | 5400   |
| Senior programer          | 1500 | 1000 | 1200 | 1200 | 4900   |
| Junior programer          | 1000 | 1000 | 1000 | 1000 | 4000   |
| Junior programer          | 0   | 0   | 1000   | 1000 | 2000   |
| **Ukupno plaće razvoja**  |    |    |    |    | 22700  |
| **Umjetnici/dizajneri**   |    |    |    |    |        |
| Lead art designer         | 1500 | 1500 | 1500 | 1500 | 6000   |
| Level designer            | 1200 | 1200 | 1200 | 1200 | 4800   |
| Character designer i artist | 1200 | 1200 | 1200 | 1200 | 4800   |
| 2D level i UI/UX dizajner | 1300 | 1300 | 1300 | 1300 | 5200   |
| Inženjer zvuka            | 1200 | 1200 | 1200 | 1200 | 4800   |
| **Ukupno plaće umjetnika/dizajnera** |    |    |    |    | 25600  |
| **Marketing i podrška**   |    |    |    |    |        |
| Marketing lead            | 2000 | 2000 | 2000 | 2000 | 8000   |
| QA manager                | 1600 | 1600 | 1600 | 1600 | 6400   |
| Stručnjak za DM           | 1800 | 1800 | 1800 | 1800 | 7200   |
| **Ukupno plaće marketinga i podrške** |    |    |    |    | 21600  |
| **Porezi i doprinosi**    |    |    |    |    |        |
| Porez (20%)               |    |    |    |    | 13980  |
| **Ukupno porez**          |    |    |    |    | 13980  |
| **2. Operativni troškovi**|    |    |    |    |        |
| Uredski prostor           | 1000 | 1000 | 1000 | 1000 | 4000   |
| Komunikacija i režije     | 200 | 200 | 200 | 200 | 800    |
| Računala i oprema         | 4000 | 0   | 0   | 0   | 4000   |
| Softver                   | 8000   | 1000   | 1000   | 1000 | 11000   |
| Marketinški troškovi      | 10000 | 0   | 0   | 0   | 10000  |
| Online kampanje oglašavanje | 3000 | 0   | 0   | 5000 | 8000   |
| **Ukupni operativni troškovi** |    |    |    |    | 37800  |
| **3. Dodatni troškovi**   |    |    |    |    |        |
| Pravni troškovi           | 1500 | 1500 | 1500 | 1500 | 6000   |
| Neplanirani troškovi      | 250 | 250 | 250 | 250 | 1000   |
| Podugovaranje             | 500 | 500 | 500 | 500 | 2000   |
| **Ukupni dodatni troškovi** |    |    |    |    | 9000   |
| **4. UKUPNO**             |    |    |    |    | 130680 |



### 7.3. Analiza rizika
Analiza potencijalnih rizika u razvoju igre i strategije za njihovo ublažavanje uključujući tehničke probleme financijske rizike i rizike vezane uz tim.

## 8. Marketing i monetizacija
Ova sekcija pokriva marketinšku strategiju i plan monetizacije igre.

### 8.1. Marketinška strategija
Plan uključuje promociju igre putem društvenih mreža gaming portala recenzija i suradnje s influencerima.

### 8.2. Strategija monetizacije
Igra će biti dostupna kao jednokratna kupnja s mogućnošću dodatnih DLC sadržaja u budućnosti.

## 9. Dodaci
Ova sekcija uključuje dodatne informacije kao što su reference izvori i licence riječnik pojmova te dnevnik promjena.

### 9.1. Reference
Reference korištene tijekom razvoja igre i pisanja dokumentacije.

### 9.2. Izvori i licence
Informacije o korištenim izvorima i licencama za grafiku zvuk i ostale resurse.

### 9.3. Riječnik
Pojmovnik korištenih termina u dokumentaciji.

### 9.4. Dnevnik promjena
| **Datum promjene** | **Ime i prezime**   | **Promjena**                 |
|----------------|-------------------------|------------------------------|
| 10.4.2024.     | Magdalena Markovinović  | Kreiran dokument             |
| 18.4.2024.     | Magdalena Markovinović  | Unos naslova i podnaslova    |
| 22.4.2024.     | Marko Posavec           | Priča i okružje              |
| 22.4.2024.     | Marko Posavec           | Plan razvoja                 |
| 23.4.2024.     | Marin Orejaš            | Stroj igre                   |
| 23.4.2024.     | Marin Orejaš            | Sažetak                      |
| 6.5.2024.      | Marin Orejaš            | Marketing i monetizacija     |
| 17.5.2025.     | Ilan Blažek             | Zvuk i glazba                |
| 16.6.2024.     | Marko Posavec           | Igranje                      |
| 16.6.2024.     | Vito Petrinjak          | Vizualni efekti              |
| 17.6.2024.     | Marin Orejaš            | Dodaci                       |