# Upute za upravljanje githubom  i git-om

Korisni linkovi:
- tic80 documentation github: https://github.com/nesbox/TIC-80/wiki
- TIC-80 Platformer youtube: https://youtube.com/playlist?list=PLOUbntoMeucFBoxH6-AkpyHA2DJ5oBSPB&si=PONYODgPPrVbW4DA
- online alat za izradu sprite-ova: https://www.piskelapp.com/

## Zadatci (issue)
Kako bi smanjili koliziju oko određivanja i dodjeljivanja zadataka, svima su dodjeljeni određeni zadaci koje morate riješiti.
Kako bi vidjeli koji su vaši zadaci kliknite `Issues` u gornjem desnom kutu ekrana, zatim gumb `Filters` -> `Everithing assigned to you`. Izlistat će vam se zadaci koju su vama dodijeljeni ili koji ste si sami dodijelili.

### Kako si dodjileiti neki zadatak?
Kliknite na zadatak kojega želite riješiti.
U novootvorenom prozoru s desne strane na samom vrhu pisat će `Assignees` i ispod toga **No one - assign yourself**. Klikom na taj gumb dodijelit ćete si zadatak.

![image](https://github.com/AILab-FOI/PRRI-HoloGameV2024/assets/126497369/bc3dc393-ada3-4816-87df-5fd4192f119b)

![image](https://github.com/AILab-FOI/PRRI-HoloGameV2024/assets/126497369/280cb5d6-6d78-4f41-9be8-921edd2bca27)


 Dobra je praksa staviti i **Laebel** klikom na tekst `Labels` možete birati između različitih kategorija:

- Ako se radi o programskom kodu, stavite  `enchantment`,
- Ako se radi dizajnu likova, objekata ili sl., stavite `game art`
- Ako se radi o dizajnu i implemenaciji levela, stavite `level design`
- ako se radi o nekakvoj dokumentaciji , stavite `documentation`

(mislim da za ostalim labelama nema potrebe)

**Ako si ne dodijelite minimalno jedan zadatak, bit će vam dodijeljen od strane vođe, zato vas molim da se izjasnite što pirije i podijelite zadatke ravnomjerno.**

## Kreiranje grana iz githuba (prvi način)

Grane možete stvoriti tako što na istom zaslonu na kojem ste dodjeljivali sebi zadatak i postavljali labele ispod teksta **Deployment** s desne strane ekrana stisnete **Create branch**.

![image](https://github.com/AILab-FOI/PRRI-HoloGameV2024/assets/126497369/4940ca33-89fb-4440-993b-7364a1368d9a)

Nakon toga će van se otvoriti popup na kojem ćete stisnuti zeleni gumb **Create branch** te će se nakon toga otvoriti popup s naredbama za terminal.

![image](https://github.com/AILab-FOI/PRRI-HoloGameV2024/assets/126497369/7e0bddb9-090f-461d-ab03-51b58a155f66)

Kopirajte ih, odite u Visual studio code (u kojem imate otvoren kod kojeg ste skinuli s repozitorija), otvorite terminal pritiskom na gumba `Terminal` -> `New terminal`.
Zaliijepite kopirane naredbe i pritisnite enter da se sve izvrše.

VSC će vas tada automatski prebaciti na vašu granu te ovdje možete raditi svoje promjene bez da smetate druge ili oni vas.
To izgleda ovako otprilike:

![image](https://github.com/AILab-FOI/PRRI-HoloGameV2024/assets/126497369/612f5c3e-6aa7-4fee-a85d-4ce542f7ddf3)

### Kreiranje grana iz VSC-a

Klikom na gumbić za grane

![image](https://github.com/AILab-FOI/PRRI-HoloGameV2024/assets/126497369/b879e704-719d-48df-95f7-a7765c36c7e8)

otvorit će se izbornik s granama i ostalim mogućnostima. Vi ćete kliknuti na `Create new branch from...`

![image](https://github.com/AILab-FOI/PRRI-HoloGameV2024/assets/126497369/a07af8a4-f074-4168-9dd5-bf5bf3c71bc5)

I nakon toga ćete odabrati granu na kojoj piše `main`. Dodijelit ćete joj ime i stisnuti enter.

Za više informacija, pogledajte ovaj kratki video:

https://www.youtube.com/watch?v=b9LTz6joMf8

# Upute za pokretanje igrice

Preporučujem korištenje Visual Studio code ediora.

Za pokretanje tj. kompajliranje trebate imati skinut i konfiguriran python https://www.python.org/downloads/

Kod pišete u jednu od ovih datoteka ili stvarate novu datoteku za svoj problem. 

![image](https://github.com/AILab-FOI/PRRI-HoloGameV2024/assets/126497369/05302801-5bca-453b-bdd8-09fd5ecf7a64)

kada ste napisali kod, potrebno je u terminal napisati naredbu `python bundle.py` kako bi se napravio build datoteke `hologamev.py`.
nakon toga u tic80.exe izvršavate naredbu `load hologamev.py` i `run`.


Nakon prvog puta što ste buildali nije potrebno ponovno loadati. Dovoljno je samo napisati run.


# Spajanje (mergnje) grana i pisanje commit-ova

Svaki puta kada napravite neke promjene dobro ihj ešto prije commitati na github. 
evo videa kako to možete jednostavno napraviti:
 
https://www.youtube.com/watch?v=Ab6Xjl3LECE

(ps: vi ćete imati puno više commitova nego što je prikazano u videu)

**Ako budete imali problema tj. konflikte dok spajate grane, obratite se za pomoć u grupi.**

# Kako napisati Pull request
Pull request je zahtjev za spajanje grane na neku granu (obično je to main grana).
Kada ste zadovoljni promjenama koje ste napravili na svojoj grani, odete na github i u gornjoj navigaciji odaberete **Pull requests**.
Na toj stranici biti će gumb za stvaraje novog pull requesta **New pull reqest**.

![image](https://github.com/AILab-FOI/PRRI-HoloGameV2024/assets/126497369/ece7a9a0-97db-4836-b080-0e95107e4842)
Odabetite svoju granu **(označeno vrvenim krugom)**. Tek tada će vam biti omogućen gumb **Create pull request**.

Nakon prritiska tog gumba otvoriti će vam se zaslon s formom za opis zahtjeva:
![image](https://github.com/AILab-FOI/PRRI-HoloGameV2024/assets/126497369/6689e276-435c-4488-bb72-15bae3cb9260)

Opišite detaljno što te mijenjali u kodu.
### Bitno je da stavite osobe koje će reviewat kod i da sebe stavite kao assignee!!!

Nakon što ste sve ovo napravili, možete kliknuti gummb **Create pull request**.