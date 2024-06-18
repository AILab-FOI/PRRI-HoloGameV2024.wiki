# Neon Escape v0.1

## Projektni tim:
Magdalena Markovinović  
Niko Lončar  
David Matijanić  
Dino Primorac  
Vito Petrinjak  
Marin Orejaš  
Leonardo Andrašić  
Ilan Blažek  
Roko Horvat  
Nimaj Dupanović  
Marko Posavec  
Šime Braica  
Toni Ivanović  

Varaždin, Travanj 2024.

## Sadržaj
1. [Sažetak](#Sažetak)
2. [Igranje](#Igranje)
    - [Mehanike igre](#Mehanike-igre)
    - [Progresija igre](#Progresija-igre)
    - [Izazovi i nagrade](#Izazovi-i-nagrade)
    - [Sučelje i korisničko iskustvo](#Sučelje-i-korisničko-iskustvo)
3. [Priča i okružje](#Priča-i-okružje)
    - [Postavke svijeta](#Postavke-svijeta)
    - [Likovi](#Likovi)
4. [Vizuali](#Vizuali)
    - [Vizualni stil](#Vizualni-stil)
    - [Dizajn likova](#Dizajn-likova)
    - [Dizajn okružja](#Dizajn-okružja)
5. [Zvuk i glazba](#Zvuk-i-glazba)
    - [Zvučni efekti](#Zvučni-efekti)
6. [Tehnički opis](#Tehnički-opis)
    - [Stroj igre](#Stroj-igre)
    - [Platforme](#Platforme)
    - [Sustavski zahtjevi](#Sustavski-zahtjevi)
7. [Plan razvoja](#Plan-razvoja)
    - [Ključne točke](#Ključne-točke)
    - [Pregled proračuna](#Pregled-proračuna)
    - [Analiza rizika](#Analiza-rizika)
8. [Marketing i monetizacija](#Marketing-i-monetizacija)
    - [Marketinška strategija](#Marketinška-strategija)
    - [Strategija monetizacije](#Strategija-monetizacije)
9. [Dodaci](#Dodaci)
    - [Reference](#Reference)
    - [Izvori i licence](#Izvori-i-licence)
    - [Riječnik](#Riječnik)
    - [Dnevnik promjena](#Dnevnik-promjena)

## Sažetak

Projekt igre koji se razvija predstavlja izuzetnu sinergiju klasičnog 2D platformera i akcijskog cyberpunk žanra oživljen kroz estetiku i tehnologiju osamdesetih i devedesetih godina. Igrači se uranjaju u svijet budućnosti gdje tehnologija preplavljuje društvo. Svaki level je posebno dizajniran kako bi pružio jedinstvene izazove i napredak u vidu oružja i ostali tehnologija dok igrači navigiraju kroz složene platforme u borbi s neprijateljima izbjegavajući opasnosti i želji za napretkom odnosnom dostizanje nove razine.

Ciljana publika ovog projekta proširuje se od ljubitelja retro igara koji će uživati u nostalgičnom povratku na klasični gameplay do novih generacija igrača koji traže svježa i inovativna igračka iskustva. Edukativni aspekt igre je suptilan ali značajan. Igra ne samo da služi kao sredstvo zabave već i kao platforma za učenje odnosno kritičko promišljanje i smišljanja najbolje taktike za dostizanje napredaka. Koncepti kao što su tehnologije i okruženje Cyberpunka ulijeva dozu znatiželje za igrače koju su se susretali s tom igrom te žele vidjeti neke reference kako je tim od 13 ljudi odradio jedna projekt s tom tematikom na drugačiji način nego u originalu.

Jedinstvenost ovog projekta leži u njegovom dvostrukom pristupu a to su kao sredstvu zabave i kao edukativnom alatu. Igra je razvijena unutar TIC-80 konzole odavanjem počasti retro igraćim sustavima i pružanjem platforme koja je istovremeno intuitivna i pristupačna za programiranje na nekoj fakultetskoj razini budući da se većina razvojnog tima nikada nije susrela s razvojem video igre. Ovaj pristup je poziv na razumijevanje i učenje osnova koda koje su temeljne za stvaranje igara te također ostali aspekti razvoja poput izrade dokumentacije testiranja dizajniranja levela te likova i slično. Igra je implementirana tako da prikazuje mogućnosti odnosno jednostavnost korištenja TIC okruženja za akademske svrhe.

## Igranje

U ovom dijelu opisuju se osnovne mehanike igre sa svojim ključnim mehanizmima. Također biti će riječi o cijeloj progresiji igre kakao igrač može rješavati izazove putem kojih dobiva nagrade za napredovanje u igri rješavanje nadolaećih izazova. Ukratko će se opisati i korisničko sučelje odabir dizajna i sveukupno korisničko iskustvo.

### Mehanike igre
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

### Progresija igre
Ovaj podnaslov opisuje kako igrač napreduje kroz različite faze igre uključujući strukturu razina povećanje poteškoća i mehanike koje utječu na napredovanje. 

- **Razine**  
Igra sadrži 4 razine. Prva razina ne sadrži prepreke već služi kao tutorial igraču kako bi naučio osnovne mehanike. Ostale tri razine postaju progresivno sve teže kada je u pitanju izbjegavanje i jačina samog neprijatelja.
- **Oružje i neprijatelji**  
Kako igrač ostvaruje napredak u igri tako može i prikupiti i bolje oružje koje je jače od prethodnih. Neprijatelji također postaju jači na svakoj razini te ih je teže izbjeći što čini svaku razinu težom od prethodne.
- **Život**  
Igrač započinje igru s 5 života gubljenje svih života vraća igrača na prvi level.

### Izazovi i nagrade
U ovoj sekciji opisuje se kako igra koristi izazove da bi zadržala interes igrača i kako nagrade pružaju poticaj za napredovanje. Fokus je na različitim tipovima izazova kako se oni povećavaju i koje nagrade igrač može očekivati za uspješno savladavanje istih.

- **Izazovi**  
Prepreke kao što su šiljci i područja sa lavom oduzimaju sav život igraču ako dođe u koliziju s njima. Igrač mora pažljivo izbjegavati ove opasnosti skakanjem i planiranjem kretanja.  
Također postoje robotski stražari koji mogu pucati na igrača i nanijeti mu štetu. Dolazak u koliziju s neprijateljem isto nanosi štetu igraču. Neprijatelji postaju progresivno jači svakom novom razinom što ih čini težim za poraziti i izbjeći.
- **Nagrade**  
Igrač prelazi u sljedeću razinu ili svijet nakon uspješno završenih zadataka ili savladanih prepreka. Novi leveli uvode svježe izazove i dodatnu dinamiku čime se igra održava zanimljivom i angažirajućom. Također sakupljanje i otključavanje jačeg oružja nagrađuje vještinu igrača i omogućava lakše savladavanje budućih prepreka.

### Sučelje i korisničko iskustvo
Korisničko sučelje igra ključnu ulogu u stvaranju pozitivnog iskustva za igrača. Ova sekcija pokriva sve aspekte dizajna korisničkog sučelja i općeg korisničkog iskustva, uključujući smještaj HUD elemenata, navigaciju kroz izbornike i opću estetsku privlačnost igre.

- **Korisničko sučelje (UI)**  
Sučelje igre je jednostavno i intuitivno, prikazuje sve potrebne informacije bez ometanja igrača. Uključuje prikaz života, trenutnog oružja, municije i skora.  
Navigacija kroz izbornike je jednostavna i logična, omogućavajući igračima brz i lagan pristup opcijama igre i informacijama.
- **Korisničko iskustvo (UX)**  
Igra je dizajnirana tako da pruža ugodno i zadovoljavajuće iskustvo igranja. Svi aspekti igre, od mehanike do vizuala i zvuka, usklađeni su kako bi igraču pružili cjelovito i uravnoteženo iskustvo.

## Priča i okružje
U ovom dijelu opisuju se postavke svijeta i likovi unutar igre. Fokus je na priči koja se odvija u pozadini igre i kako ona doprinosi općem osjećaju uronjenosti u svijet igre.

### Postavke svijeta
Svijet igre je smješten u distopijski cyberpunk univerzum. Veliki gradovi preplavljeni su neonima i visokim tehnologijama, ali također su ispunjeni opasnostima i skrivenim prijetnjama. Igrači istražuju ovaj složeni svijet kroz različite razine koje prikazuju različite aspekte i lokacije unutar njega.

### Likovi
Glavni lik je hrabri buntovnik koji se bori protiv korumpiranih sila koje vladaju svijetom. Ostali likovi uključuju neprijatelje, saveznike i neutralne NPC-e koji igraju različite uloge unutar priče i gameplaya.

## Vizuali
Ovaj dio pokriva vizualni stil igre, uključujući dizajn likova, okruženja i drugih grafičkih elemenata. Fokus je na stvaranju koherentnog i estetski privlačnog vizualnog identiteta igre.

### Vizualni stil
Igra koristi retro 2D pixel art stil koji evocira estetiku klasičnih igara iz osamdesetih i devedesetih godina. Boje su živopisne i kontrastne, s naglaskom na neon nijanse koje naglašavaju cyberpunk atmosferu.

### Dizajn likova
Likovi su dizajnirani s pažnjom na detalje kako bi se istaknuli unutar svijeta igre. Glavni lik ima prepoznatljiv izgled koji ga razlikuje od ostalih NPC-a i neprijatelja. Svaki lik ima jedinstvenu siluetu i boje koje olakšavaju prepoznavanje tijekom igranja.

### Dizajn okružja
Okruženja su raznolika i bogata detaljima, prikazujući različite aspekte cyberpunk svijeta. Svaka razina ima svoj jedinstveni vizualni identitet, ali svi dijele zajedničke elemente koji doprinose koherentnosti svijeta igre.

## Zvuk i glazba
Zvuk i glazba igraju ključnu ulogu u stvaranju atmosfere igre. Ova sekcija opisuje zvučne efekte i glazbu koja prati igru te kako oni doprinose ukupnom iskustvu.

### Zvučni efekti
Zvukovi u igri uključuju sve od pucnjeva i eksplozija do ambijentalnih zvukova okruženja. Svi zvučni efekti su pažljivo odabrani i sinkronizirani s akcijama u igri kako bi pružili realistično i imerzivno iskustvo.

### Glazba
Glazba u igri prati akciju i mijenja se ovisno o situaciji. Uključuje energične skladbe tijekom borbi i napetih situacija, te smirenije melodije tijekom istraživanja i manje intenzivnih trenutaka.

## Tehnički opis
Ovaj dio opisuje tehničke aspekte igre, uključujući korištene tehnologije, platforme za koje je igra dostupna i sustavske zahtjeve.

### Stroj igre
Igra je razvijena korištenjem TIC-80 konzole, što omogućava jednostavno programiranje i kreiranje retro stil igara.

### Platforme
Igra je dostupna za Windows, Mac i Linux platforme.

### Sustavski zahtjevi
Minimalni zahtjevi:
- OS: Windows 7/8/10, MacOS, Linux
- Procesor: Intel Core 2 Duo
- Memorija: 2 GB RAM
- Grafika: Intel HD Graphics 3000
- DirectX: Verzija 9.0
- Pohrana: 500 MB slobodnog prostora

Preporučeni zahtjevi:
- OS: Windows 10, MacOS, Linux
- Procesor: Intel Core i5
- Memorija: 4 GB RAM
- Grafika: Nvidia GeForce GTX 660
- DirectX: Verzija 11
- Pohrana: 1 GB slobodnog prostora

## Plan razvoja
Ova sekcija obuhvaća plan razvoja igre, ključne točke u razvoju, proračun i analizu rizika.

### Ključne točke
- **Alpha verzija:** Testiranje osnovnih mehanika igre.
- **Beta verzija:** Dodavanje svih sadržaja i funkcionalnosti, početak testiranja bugova.
- **Release kandidat:** Završno testiranje i poliranje igre prije konačnog izdanja.

### Pregled proračuna
Proračun obuhvaća troškove razvoja, uključujući plaće, opremu, softver, marketing i druge povezane troškove.

### Analiza rizika
Analiza potencijalnih rizika u razvoju igre i strategije za njihovo ublažavanje, uključujući tehničke probleme, financijske rizike i rizike vezane uz tim.

## Marketing i monetizacija
Ova sekcija pokriva marketinšku strategiju i plan monetizacije igre.

### Marketinška strategija
Plan uključuje promociju igre putem društvenih mreža, gaming portala, recenzija i suradnje s influencerima.

### Strategija monetizacije
Igra će biti dostupna kao jednokratna kupnja s mogućnošću dodatnih DLC sadržaja u budućnosti.

## Dodaci
Ova sekcija uključuje dodatne informacije kao što su reference, izvori i licence, riječnik pojmova te dnevnik promjena.

### Reference
Reference korištene tijekom razvoja igre i pisanja dokumentacije.

### Izvori i licence
Informacije o korištenim izvorima i licencama za grafiku, zvuk i ostale resurse.

### Riječnik
Pojmovnik korištenih termina u dokumentaciji.

### Dnevnik promjena
Zapis svih promjena i ažuriranja napravljenih tijekom razvoja igre.
