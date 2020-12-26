Aplikacija za upravljanje knjižarom

Aplikaciju sam zamislio tako da posjeduje mogućnosti unosa, modifikacije i prodaje artikala. 

1. Da li aplikacija treba da ima mogućnost unosa i prikaza dodatnih informacija o proizvodu?
2. Da li unos novih artikala treba da bude moguće realizovano i preko online narudžbi ili je dovoljno imati mogućnost dodavanja artikala?


Pri unosu artikala svaki artikal bi trebao imati kod razlikovanja. 

3. Da li treba da postoje neki specifičan kriteriji  koda artikla?
4. Ako je moguća realizacija unosa artikala preko online narudžbi, odakle bi se vršila nabavka artikala?

Zamišljeno je da kontrolu aplikacije vrše korisnici.

5. Koji će biti korisnici ovog softvera?
6. Koje će privilegije imat svaki od korisnika? Da li ima razlike između poslodavca i uposlenika, i ako kupci imaju opciju pristupa aplikaciji koje prvilegije bi ih sljedovale ?

7. Da li će postojati mogućnost plaćanja preko kartice ili samo putem gotovinskog plaćanja pri preuzimanju?

Aplikacija bi imala funkcionalnost dostave naručenih proizvoda. 

8. Na koje će se načine moći vrsiti dostava naručenih proizvoda i da li postoji određeni limiti na količinu ili vrijednost narudžbe ?

Također je zamišljeno da artikli budu raspoređeni u osnovne kategorije. 

9. Koje bi to kategorije bile ?
10. Da li bi bila mogućnost kreiranja novih kategorija i koje vrste korisnika bi ih mogle kreirati?


11. Da li ce postojati posebne privilegije dugogodisnjim korisnicima aplikacije ili „premium” članovima kao što su popusti i slično?
12. Da li će knjižara pružati korisnicima pogodnost da preko softvera pošalje željeni dokument za kopiranje ?

Pitanja o sigurnosti korisnika 

13. Pošto su u pitanju transakcije, a svaka transakcija je veoma osjetljive prirode, na koji će se način garantovati sigurnost korisnika?
14. Na koji način će se generisati računi za artikle?


Begić Armin

--------------------------------------------------------------------------------------------------------------------------------------
1. Da, to bi bilo poželjno.
2. Dovoljno je imati mogućnost dodavanja artikala.
3. Neka kod može odati kategoriju artikla. Primjer bi bio sljedeći: "Artikal A(Udžbenik iz matematike za 7. razred osnovne škole) ima kod koji počinje sa brojevima 387, a artikal B(Fizika za 4. razred gimnazije) ima kod koji počinje sa brojevima 386. Iz ovoga trebamo zaključiti da 3 možda znači da je to knjiga, broj 8 da je to namijenjeno za školsku nastavu i 6 da je namijenjeno za srednju školu, a 7 za osnovnu školu".
4. Nije nužno to implementirati.
5. Korisnici ovog softvera su uposlenici i kupci.
6. Uposlenici imaju edit privilegije svih artikala. Poslodavac ima privilegiju kreiranja naloga ili "accounta" za uposlenike, kao i sve što oni mogu. Gosti/kupci imaju privilegiju pregleda i pretrage artikala ove knjižare. Bilo bi lijepo kada bi kupci mogli preko računara nekog unutar poslovnice poslati koje sve artikle žele kupiti. A da to uposlenici mogu nekako pročitati na računaru u istoj toj poslovnici. Također, pošto fiskalni sistem ne želimo integrisati direktno u aplikaciju, potrebno je napraviti dio aplikacije gdje se mogu kreirati fakture sa stavkama koje želimo prodati kupcu. 
7. Plaćanje nećemo miješati u ovu aplikaciju, ali bi bilo lijepo imati uvida koji je kupac kako platio. Dakle, samo mogućnost zapisa načina plaćanja.
8. Dostave ne želimo vršiti.
9. Osnovne kategorije mogu biti Knjige, Kancelarijski materijal, Usluge. Također ove kategorije mogu imati potkategorije. Potrebno je implementirati da se mogu sve te kategorije ažurirati. Da se može dodati nova kategorija. Uz to, naravno, ide da se ista može izbrisati.
10. Kategorije mogu kreirati uposlenici i poslodavac/ci.
11. Ne, nema nikakvih dugogodišnjih članova. Svaki kupac se smatra "gostom". Dakle, svaki kupac koristi jedan profil koji je namijenjen za sve goste.
12. Spomenuto u prethodnom dijelu. Slanje s jednog računara u poslovnici na glavni računar. Pri tome treba napisati svoje ime ili nadimak neki da ga uposlenik može raspoznati.
13. Sigurnost korisnika se neće ni moći dovesti u pitanje.
14. Generisat će se fakture (neće računi) u nekom pdf obliku neke tabele gdje pišu dovoljne informacije o svakom artiklu koji je prodan u tom trenutku određenom kupcu. Ovdje nije bitno kome se prodaje. Bitno je da imamo podatak šta je prodano, da bismo vidjeli promet za taj dan. Također, lijepo bi bilo znati koji od uposlenika je prodao artikle. Sve ovo bi trebalo biti dostupno snimljeno u nekom čitljivom formatu na računaru nevezano za samu aplikaciju.

Tarik Sijerčić