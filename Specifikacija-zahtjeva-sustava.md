# 3. Specifikacija zahtjeva sustava

## 3.1. Uvod
Ova sekcija opisuje funkcionalne zahtjeve sustava za platformu za online instrukcije.  
Cilj je definirati ključne funkcionalnosti koje omogućuju učenicima i instruktorima jednostavno korištenje sustava za rezervaciju, održavanje i praćenje instrukcija.


## Use Cases: Opis obrazaca uporabe
### UC1: Plaćanje rezerviranih satova
**Glavni sudionik:** Učenik  
**Cilj:** Izvršiti plaćanje rezerviranih instrukcija  
**Sudionici:** Sustav, sustav za online plaćanje, baza podataka  
**Preduvjet:** Učenik ima rezerviran termin instrukcija  
**Opis osnovnog tijeka:**  
1. Učenik odabire opciju plaćanja za rezervirani sat.  
2. Sustav nudi izbor između plaćanja uživo ili online.  
3. Učenik odabire način plaćanja.  
4. Ako se plaćanje obavlja online, učenik unosi podatke i potvrđuje transakciju.  
5. Sustav bilježi uplatu i prikazuje potvrdu o uspješnom plaćanju.  

---

### UC2: Rezervacija termina instrukcija
**Glavni sudionik:** Učenik  
**Cilj:** Rezervirati termin instrukcija s odabranim instruktorom  
**Sudionici:** Web aplikacija, baza podataka, kalendar dostupnosti  
**Preduvjet:** Učenik je prijavljen u sustav  
**Opis osnovnog tijeka:**  
1. Učenik pregledava dostupne instruktore i njihove termine.  
2. Odabire željeni termin.  
3. Sustav provjerava dostupnost.  
4. Rezervacija se potvrđuje i kapacitet termina se smanjuje.  
5. Sustav šalje potvrdu učeniku i instruktoru putem e-pošte.  

---

### UC3: Registracija i prijava korisnika
**Glavni sudionik:** Gost  
**Cilj:** Registrirati se ili prijaviti u sustav  
**Sudionici:** Sustav, baza podataka, Google OAuth servis  
**Preduvjet:** -  
**Opis osnovnog tijeka:**  
1. Gost otvara stranicu za prijavu/registraciju.  
2. Odabire način prijave (Google ili e-pošta i lozinka).  
3. Ako je nova registracija, podaci se spremaju u bazu.  
4. Korisnik se prijavljuje i dobiva pristup korisničkom sučelju.  
**Opis mogućih odstupanja:**  
- Ako prijava putem Google-a ne uspije, korisnik pokušava ponovno.  

---

### UC4: Prikaz javnog profila instruktora
**Glavni sudionik:** Učenik ili gost  
**Cilj:** Pregledati profil instruktora  
**Sudionici:** Web aplikacija, baza podataka  
**Preduvjet:** Instruktor ima javno dostupan profil  
**Opis osnovnog tijeka:**  
1. Korisnik otvara profil instruktora putem pretrage.  
2. Sustav dohvaća podatke iz baze.  
3. Profil prikazuje biografiju, lokaciju, recenzije i ocjene.  

---

### UC5: Integracija kalendara dostupnosti
**Glavni sudionik:** Instruktor  
**Cilj:** Povezati Google kalendar i sinkronizirati termine  
**Sudionici:** Sustav, Google Calendar API, baza podataka  
**Preduvjet:** Instruktor prijavljen u sustav  
**Opis osnovnog tijeka:**  
1. Instruktor otvara opciju “Poveži kalendar”.  
2. Sustav traži autorizaciju s Google računom.  
3. Nakon potvrde, termini se sinkroniziraju.  
4. Sustav blokira zauzete termine za rezervaciju.  

---

### UC6: Oglašavanje termina instrukcija
**Glavni sudionik:** Instruktor  
**Cilj:** Objaviti novi termin instrukcija  
**Sudionici:** Sustav, baza podataka  
**Preduvjet:** Instruktor prijavljen u sustav  
**Opis osnovnog tijeka:**  
1. Instruktor odabire opciju “Objavi termin”.  
2. Unosi trajanje, cijenu i format sata.  
3. Sustav sprema podatke i prikazuje oglas učenicima.  

---

### UC7: Uređivanje korisničkog profila
**Glavni sudionik:** Korisnik  
**Cilj:** Ažurirati osobne podatke profila  
**Sudionici:** Web aplikacija, baza podataka  
**Preduvjet:** Korisnik prijavljen u sustav  
**Opis osnovnog tijeka:**  
1. Korisnik otvara svoj profil.  
2. Odabire opciju uređivanja.  
3. Mijenja ili dodaje nove podatke.  
4. Spremanjem promjena, sustav ažurira podatke u bazi.  

---

### UC8: Pokretanje online sesije
**Glavni sudionik:** Instruktor i učenik  
**Cilj:** Održavanje online instrukcija putem video sučelja  
**Sudionici:** Sustav, video API servis  
**Preduvjet:** Rezerviran termin instrukcija  
**Opis osnovnog tijeka:**  
1. U dogovoreno vrijeme korisnici otvaraju stranicu sesije.  
2. Sustav povezuje učenika i instruktora putem video API-ja.  
3. Po završetku sesije, korisnici zatvaraju vezu.  

---

### UC9: Interaktivne značajke u sesiji
**Glavni sudionik:** Instruktor i učenik  
**Cilj:** Korištenje dodatnih alata u video sesiji  
**Sudionici:** Sustav, video API servis  
**Preduvjet:** Aktivna online sesija  
**Opis osnovnog tijeka:**  
1. Tijekom sesije korisnici mogu dijeliti ekran, koristiti bijelu ploču i chat.  
2. Sustav omogućuje istovremenu interakciju i komunikaciju.  

---

### UC10: Generiranje sažetka sesije
**Glavni sudionik:** Instruktor  
**Cilj:** Izraditi i pohraniti sažetak održane sesije  
**Sudionici:** Sustav, baza podataka  
**Preduvjet:** Sesija je završena  
**Opis osnovnog tijeka:**  
1. Instruktor otvara detalje o održanoj sesiji.  
2. Unosi bilješke i zadatke za učenika.  
3. Sustav sprema sažetak na profil učenika.  

---

### UC11: Pregled sažetka sesije
**Glavni sudionik:** Učenik  
**Cilj:** Pregledati bilješke i zadatke s održanih instrukcija  
**Sudionici:** Sustav, baza podataka  
**Preduvjet:** Učenik ima odrađene sesije  
**Opis osnovnog tijeka:**  
1. Učenik otvara svoj profil.  
2. Pregledava sažetak i zadatke koje je unio instruktor.  

---

### UC12: Pretraga i filtriranje instruktora
**Glavni sudionik:** Učenik  
**Cilj:** Pronaći instruktora po kriterijima (predmet, cijena, ocjena)  
**Sudionici:** Sustav, baza podataka  
**Preduvjet:** -  
**Opis osnovnog tijeka:**  
1. Učenik unosi parametre pretrage.  
2. Sustav pretražuje bazu instruktora.  
3. Prikazuje se lista instruktora koji zadovoljavaju uvjete.  

---

### UC13: Ocjenjivanje i recenziranje instruktora
**Glavni sudionik:** Učenik  
**Cilj:** Ocijeniti i komentirati instruktora nakon sesije  
**Sudionici:** Sustav, baza podataka  
**Preduvjet:** Održana sesija između učenika i instruktora  
**Opis osnovnog tijeka:**  
1. Učenik otvara profil instruktora.  
2. Odabire broj zvjezdica i unosi recenziju.  
3. Sustav sprema recenziju i ažurira prosječnu ocjenu.  

---

### UC14: Kreiranje zadataka i kvizova
**Glavni sudionik:** Instruktor  
**Cilj:** Napraviti zadatke za učenike  
**Sudionici:** Sustav, baza podataka  
**Preduvjet:** Instruktor prijavljen u sustav  
**Opis osnovnog tijeka:**  
1. Instruktor otvara modul “Zadaci i kvizovi”.  
2. Kreira pitanja i tipove odgovora.  
3. Sustav pohranjuje zadatke u bazu.  

---

### UC15: Filtriranje zadataka po težini
**Glavni sudionik:** Sustav  
**Cilj:** Prilagoditi zadatke razini znanja učenika  
**Sudionici:** Sustav, baza podataka  
**Preduvjet:** Učenik ima evidentirane rezultate rješavanja zadataka  
**Opis osnovnog tijeka:**  
1. Sustav analizira prethodne rezultate učenika.  
2. Predlaže zadatke primjerene njegovoj razini znanja.  

---

### UC16: Upravljanje korisničkim profilima
**Glavni sudionik:** Administrator  
**Cilj:** Upravljati računima korisnika  
**Sudionici:** Sustav, baza podataka  
**Preduvjet:** Administrator prijavljen u sustav  
**Opis osnovnog tijeka:**  
1. Administrator otvara panel za upravljanje korisnicima.  
2. Može suspendirati, promijeniti ulogu ili odobriti instruktore.  

---

### UC17: Praćenje analitike sustava
**Glavni sudionik:** Administrator  
**Cilj:** Pregledati statističke podatke o sustavu  
**Sudionici:** Sustav, baza podataka  
**Preduvjet:** Administrator prijavljen u sustav  
**Opis osnovnog tijeka:**  
1. Administrator otvara dashboard s analitikom.  
2. Pregledava broj rezervacija, otkaza i ocjene zadovoljstva korisnika.  

---

### UC18: Upravljanje recenzijama
**Glavni sudionik:** Administrator  
**Cilj:** Ukloniti lažne ili uvredljive recenzije  
**Sudionici:** Sustav, baza podataka  
**Preduvjet:** Administrator prijavljen  
**Opis osnovnog tijeka:**  
1. Administrator pregledava listu recenzija.  
2. Odabire i briše neprimjerene komentare.  

---

### UC19: Slanje notifikacija
**Glavni sudionik:** Sustav  
**Cilj:** Obavijestiti korisnike o važnim događajima  
**Sudionici:** Sustav, e-mail servis  
**Preduvjet:** Postoji događaj koji zahtijeva obavijest  
**Opis osnovnog tijeka:**  
1. Sustav detektira događaj (promjena termina, nova rezervacija, podsjetnik).  
2. Generira i šalje e-mail obavijest korisniku.  

---

### UC20: Pohrana datoteka na S3-kompatibilni servis
**Glavni sudionik:** Sustav  
**Cilj:** Spremiti datoteke i zadatke na vanjsku pohranu  
**Sudionici:** Sustav, S3 servis  
**Preduvjet:** Postoji datoteka za pohranu  
**Opis osnovnog tijeka:**  
1. Sustav prima datoteku od korisnika.  
2. Datoteka se šalje na S3 pohranu.  
3. Sustav sprema poveznicu u bazu podataka.  

---

### Diagram obrazaca uporabe

---

| ![progi-uml](https://github.com/user-attachments/assets/5b92f31e-fdcf-4f17-9df0-8e5c56cd6cc4) |
|:--:|
| **Slika 1.1:** Funkcionalnost gosta i učenika |

---

| ![Diagram zonder titel drawio](https://github.com/user-attachments/assets/5b6f8ebf-a22e-4e4e-a90c-b3f960490f02) |
|:--:|
| **Slika 1.2:** Funkcionalnost instruktora i admina |

---

### UC3: Registracija i prijava korisnika

| ![sek2](https://github.com/user-attachments/assets/3a75fb92-939d-436c-910e-02b61ea28c9e) |
|:--:|
| **Slika 1.3:** Sekvencijski dijagram registracije i prijave korisnika |

---

### UC1: Plaćanje rezerviranih satova

| ![s](https://github.com/user-attachments/assets/4a7f7b13-74d8-4e85-aa98-d22d6c20e3db) |
|:--:|
| **Slika 1.4:** Dijagram procesa plaćanja rezerviranih satova |

---

### UC5: Integracija kalendara dostupnosti

| ![Diagram zonder titel drawio (1)](https://github.com/user-attachments/assets/7e922bef-dee6-4b07-ab2b-b2ec7802f3c2) |
|:--:|
| **Slika 1.5:** Dijagram integracije kalendara dostupnosti |

---

### UC13: Ocjenjivanje i recenziranje instruktora

| ![je](https://github.com/user-attachments/assets/a34ef4c9-dba3-4453-90db-506358512876) |
|:--:|
| **Slika 1.6:** Dijagram ocjenjivanja i recenziranja instruktora |

---

### Provjera uključenosti ključnih funkcionalnosti u obrasce uporabe

| Use-Case ID | Ime Use-Casea | Funkcionalni zahtjevi |
|--------------|----------------|------------------------|
| UC1 | Plaćanje rezerviranih satova | F-001 |
| UC2 | Rezervacija termina instrukcija | F-002 |
| UC3 | Registracija i prijava korisnika | F-003 |
| UC4 | Prikaz javnog profila instruktora | F-004 |
| UC5 | Integracija kalendara dostupnosti | F-005 |
| UC6 | Oglašavanje termina instrukcija | F-006 |
| UC7 | Uređivanje korisničkog profila | F-007 |
| UC8 | Pokretanje online sesije | F-008 |
| UC9 | Interaktivne značajke u sesiji | F-009 |
| UC10 | Generiranje sažetka sesije | F-010 |
| UC11 | Pregled sažetka sesije | F-011 |
| UC12 | Pretraga i filtriranje instruktora | F-012 |
| UC13 | Ocjenjivanje i recenziranje instruktora | F-013 |
| UC14 | Kreiranje zadataka i kvizova | F-014 |
| UC15 | Filtriranje zadataka po težini | F-015 |
| UC16 | Upravljanje korisničkim profilima | F-016 |
| UC17 | Praćenje analitike sustava | F-017 |
| UC18 | Upravljanje recenzijama | F-018 |
| UC19 | Slanje notifikacija | F-019 |
| UC20 | Pohrana datoteka na S3-kompatibilni servis | F-020 |
