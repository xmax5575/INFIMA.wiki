# Funkcijski zahtjevi sustava

## Tablica funkcijskih zahtjeva

| ID zahtjeva | Opis | Prioritet | Izvor | Kriterij prihvaćanja |
|--------------|------|------------|--------|-----------------------|
| **F-001** | Sustav omogućuje učenicima plaćanje rezerviranih satova. | Visok | Dokument zahtjeva | Učenik ima opciju birati hoće li platiti uživo ili online; ako odabere online, provodi transakciju, a sustav bilježi uplatu. |
| **F-002** | Sustav omogućuje korisnicima rezervaciju termina instrukcija. | Visok | Dokument zahtjeva | Nakon rezervacije treba se smanjiti kapacitet te učenik i instruktor trebaju dobiti potvrdu e-poštom. |
| **F-003** | Sustav omogućuje korisnicima registraciju i prijavu putem OAuth 2.0 standarda uz mogućnost klasične registracije e-poštom. | Visok | Dokument zahtjeva | Korisnik može autorizirati prijavu putem Google-a ili putem registracije s e-poštom i lozinkom. |
| **F-004** | Sustav omogućuje prikaz javnog profila instruktora. | Visok | Dokument zahtjeva | Profil se ispravno prikazuje sa svim ispravnim podatcima i karakteristikama (bio, lokacija, recenzije, …). |
| **F-005** | Sustav omogućuje integraciju kalendara dostupnosti (Google Calendar). | Visok | Dokument zahtjeva | Instruktor može povezati kalendar, a sustav blokira zauzete termine za rezervaciju. |
| **F-006** | Sustav omogućuje instruktorima oglašavanje termina s detaljnim parametrima (trajanje, cijena, format). | Visok | Dokument zahtjeva | Instruktor uspješno definira sve potrebne parametre, a sustav ih sprema. |
| **F-007** | Sustav omogućuje korisnicima kreiranje i uređivanje profila. | Visok | Dokument zahtjeva | Instruktor može ažurirati podatke (biografija, cjenik, reference), a učenici svoje obrazovne podatke i ciljeve učenja. |
| **F-008** | Sustav omogućuje pristup i pokretanje online sesije između instruktora i učenika (video API). | Visok | Dokument zahtjeva | Učenik i instruktor se uspješno povezuju u interaktivnu video sesiju. |
| **F-009** | Moguće su interaktivne značajke u sesiji (dijeljenje ekrana, bijela ploča, chat). | Srednji | Dokument zahtjeva | Sve navedene interaktivne značajke su funkcionalne. |
| **F-010** | Sustav omogućuje instruktoru generiranje sažetka sesije i liste zadataka. | Srednji | Dokument zahtjeva | Instruktor unosi podatke koji se automatski spremaju na profil učenika. |
| **F-011** | Sustav omogućuje učeniku pregled sažetka sesije i zadataka. | Nizak | Dokument zahtjeva | Učenik na svom profilu može pregledati sažetak sesije. |
| **F-012** | Sustav omogućuje učenicima pretragu i filtriranje instruktora (po predmetu, cijeni, ocjeni, dostupnosti, formatu i lokaciji). | Visok | Dokument zahtjeva | Pretraga vraća točne rezultate, a filtri uspješno sužavaju listu instruktora. |
| **F-013** | Sustav omogućuje učenicima ocjenjivanje i recenziranje instruktora nakon održane sesije. | Srednji | Dokument zahtjeva | Učenik može ocjenjivati i ostaviti recenzije samo za završene sate. |
| **F-014** | Sustav omogućuje instruktorima kreiranje zadataka/kvizova s različitim tipom pitanja. | Srednji | Dokument zahtjeva | Instruktor može kreirati i spremiti sva pitanja kviza ili zadatke u bazu. |
| **F-015** | Sustav filtrira zadatke po težini. | Nizak | Dokument zahtjeva | Sustav učeniku predlaže zadatke određene težine ovisno o njegovom uspjehu u rješavanju prethodnih zadataka. |
| **F-016** | Sustav omogućuje administratoru upravljanje profilima korisnika. | Visok | Dokument zahtjeva | Administrator može suspendirati račune, mijenjati ulogu i odobravati nove instruktore. |
| **F-017** | Sustav omogućuje administratoru praćenje analitike sustava. | Srednji | Zahtjev dionika | Administrator ima podatke o broju rezervacija, stopi otkaza i zadovoljstvu korisnika. |
| **F-018** | Sustav omogućuje administratoru upravljanje recenzijama (uklanjanje lažnih/uvredljivih). | Visok | Dokument zahtjeva | Administrator može trajno ukloniti neprimjerene recenzije. |
| **F-019** | Sustav omogućuje slanje notifikacija. | Srednji | Dokument zahtjeva | Slanje potvrda, promjena termina i podsjetnika preko e-maila. |
| **F-020** | Pohrana datoteka na S3-kompatibilni servis. | Srednji | Dokument zahtjeva | Pohrana datoteka i zadataka na vanjsku pohranu. |

---

## Dionici

| ID dionika | Opis |
|-------------|-------|
| **D-1** | **Korisnici sustava**: Instruktor i Učenik |
| **D-2** | **Administratori sustava** |
| **D-3** | **Razvojni tim** |
| **D-4** | **Naručitelji sustava** |

---




## 🛡️ NF1 – Sigurnosni zahtjevi (Security)

| ID zahtjeva | Opis | Prioritet |
|--------------|------|------------|
| **NF-1.1** | Sustav mora koristiti OAuth 2.0 protokol za autentikaciju i autorizaciju korisnika. | Visok |
| **NF-1.2** | Korisniku mora biti omogućen pristup samo onim resursima za koje ima ovlasti. | Visok |
| **NF-1.3** | Lozinke korisnika moraju biti pohranjene u kriptiranom obliku (npr. bcrypt). | Visok |
| **NF-1.4** | Sustav mora automatski odjaviti korisnika nakon određenog vremena neaktivnosti. | Srednji |
| **NF-1.5** | Sustav mora bilježiti (logirati) sve pokušaje prijave i pristupa zabranjenim resursima. | Visok |
| **NF-1.6** | Prijenos svih podataka mora se odvijati putem HTTPS protokola. | Visok |

---

## ⚡ NF2 – Performanse (Performance)

| ID zahtjeva | Opis | Prioritet |
|--------------|------|------------|
| **NF-2.1** | Sustav treba omogućiti istovremeni rad do 120 korisnika bez gubitka performansi. | Visok |
| **NF-2.2** | Sustav bi se trebao u potpunosti učitati u roku kraćem od 3 sekunde. | Srednji |

---

## 🔁 NF3 – Pouzdanost i dostupnost (Reliability / Availability)

| ID zahtjeva | Opis | Prioritet |
|--------------|------|------------|
| **NF-3.1** | Sustav mora biti dostupan veći dio godine, osim u razdobljima planiranog održavanja. | Visok |

---

## 🧩 NF4 – Održavanje i dokumentacija (Maintainability / Documentation)

| ID zahtjeva | Opis | Prioritet |
|--------------|------|------------|
| **NF-4.1** | Potrebno je osigurati jasnu i potpunu dokumentaciju sustava. | Visok |
| **NF-4.2** | Sustav treba biti dizajniran tako da se lako održava i nadograđuje. | Visok |

---

## 👨‍💻 NF5 – Upotrebljivost (Usability)

| ID zahtjeva | Opis | Prioritet |
|--------------|------|------------|
| **NF-5.1** | Sustav treba biti dizajniran na način koji omogućuje jednostavnu i intuitivnu upotrebu. | Visok |
