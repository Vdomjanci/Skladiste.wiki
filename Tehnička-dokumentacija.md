# Specifikacija korisničkih zahtjeva

## Namjena dokumenta

Dokument je namijenjen članovima odjela i naručitelju aplikacije. Ovim dokumentom obuhvaćaju se funkcionalni i nefunkcionalni korisnički zahtjevi. Detaljnije će biti opisane funkcionalnosti aplikacije koje su navedene u README.md dokumentu i u Projektnoj dokumentaciji. Ovaj dokument kasnije bi bio koristan programerima, analitičarima i ostalim stručnim osobama.

## Korisnici aplikacije

Administrator – uloga koja može upravljati svim podacima u aplikaciji. 
Zaposlenik – uloga koja ne može upravljati podacima u aplikaciji, osim zaposlenika IT odjela. Zaposlenici služe da bismo znali koja oprema je kod koga.

## Funkcionalni zahtjevi

Prijava - omogućuje administratorima unos i provjeru stanja opreme
Popis zaposlenika - služi da bismo jednostavnije imali uvid u opremu koja je zadužena kod određenog zaposlenika. 
Popis opreme - omogućuje uvid u stanje slobodne opreme u lageru.
Zaduženo/Razduženo - prikazuje uvid u opremu koja je izdana/vraćena od strane zaposlenika. 
Otpis - nam pokazuje stanje opreme koja je nefunkcionalna.
Unos, ažuriranje i brisanje podataka o zaposlenicima
Unos, ažuriranje i brisanje podataka o opremi
Unos, ažuriranje i brisanje podataka o opremi za otpis
Unos, ažuriranje i brisanje podataka o zaduženju opreme
Zaduženje i razduženje opreme
Analiza – analiza opreme po modelu, analiza opreme po nazivu, analiza zaposlenika po imenu.
Obavijesti – ako je oprema neispravna i potrebno ju je poslati na servis aplikacija podsjeća da određena oprema još nije poslana na servis.
Detaljniji opisi funkcionalnosti mogu se pronaći u projektnoj dokumentaciji ili README.md dokumentu.

## Nefunkcionalni zahtjevi
Sigurnost
-Zaštita korisničkih podataka
-U aplikaciju je moguće ući samo sa korisničkim imenom i lozinkom
Performanse
-Aplikacija mora u kratko vrijeme reagirati na radnje korisnika
Dizajn
-Korisničko sučelje mora biti user-friendly radi lakšeg snalaženja korisnika aplikacije
Skalabilnost
-Aplikacija mora zadovoljiti zahtjeve performanse i u slučaju povećanja korisnika aplikacije

# Specifikacija dizajna proizvoda

## Namjena aplikacije

Aplikacija je namijenjena korisnicima koji ne žele gubiti vrijeme na odlazak u skladište samo kako bi otkrili da oprema koju žele izdati nije u ponudi, te kako bi se lakše vodio uvid kod koga se nalazi koja oprema. Svrha aplikacije je omogućiti korisnicima lakši dolazak do željene opreme.

## Opseg projekta

U ovom projektu bit će razvijen sustav za upravljanje skladištem, od strane administratora, te pregled i upravljanje opremom. Sustav će biti baziran na centraliziranoj bazi podataka koja će se, po dogovoru između isporučitelja i naručitelja aplikacije, nalaziti na serveru naručitelja.

## Model podataka

Ispod vidimo sliku ERA modela koji nam služi da prikažemo strukturu baze podataka koja će se koristiti u izradi aplikacije.

![Era](https://github.com/Vdomjanci/Skladiste/blob/main/Slike/Era.jpg)

## Rad s aplikacijom

### Prijava

Na samom početku administrator se mora prijaviti sa svojim korisničkim imenom i lozinkom u aplikaciju.
Na slici ispod prikazan je dijagrami aktivnosti za prijavu.

![Prijava](https://github.com/Vdomjanci/Skladiste/blob/main/Slike/Prijava.png)


### Kreiranje, ažuriranje i brisanje zaposlenika

Administrator može ažurirati i brisati postojeće zaposlenike te dodavati nove. Na slici ispod vidi se dijagram aktivnosti za ovu funkcionalnost.

![Zaposlenici](https://github.com/Vdomjanci/Skladiste/blob/main/Slike/Zaposlenici.png)


### Kreiranje, ažuriranje i brisanje opreme

Administrator može ažurirati i brisati postojeću opremu te dodavati novu. Na slici ispod vidi se dijagram aktivnosti za ovu funkcionalnost.

![Oprema](https://github.com/Vdomjanci/Skladiste/blob/main/Slike/Oprema.png)


### Kreiranje, ažuriranje i brisanje otpisa

Administrator može ažurirati i brisati postojeću opremu te dodavati novu. Na slici ispod vidi se dijagram aktivnosti za ovu funkcionalnost.

![Otpis](https://github.com/Vdomjanci/Skladiste/blob/main/Slike/Otpis.drawio.png)


### Kreiranje, ažuriranje i brisanje zaduženja

Administrator može ažurirati, brisati i dodati nova zaduženja opreme za određenog zaposlenika . Na slici ispod vidi se dijagram aktivnosti za ovu funkcionalnost.

![Zaduženo](https://github.com/Vdomjanci/Skladiste/blob/main/Slike/Zadu%C5%BEeno.drawio.png)
