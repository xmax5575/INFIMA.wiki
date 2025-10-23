# 📘 Funkcionalni zahtjevi

| ID zahtjeva | Opis | Prioritet | Izvor | Kriterij prihvaćanja |
|--------------|------|------------|--------|----------------------|
| F-001 | Sustav omogućuje učenicima pregled i filtriranje instruktora. | Visok | Dokument zahtjeva | Korisnik može pregledati listu instruktora i koristiti filtere (predmet, cijena, ocjena, dostupnost, lokacija). |
| F-002 | Sustav omogućuje učenicima plaćanje rezerviranih satova. | Visok | Dokument zahtjeva | Učenik uspješno provodi transakciju, a sustav bilježi uplatu. |
| F-003 | Sustav omogućuje korisnicima rezervaciju termina instrukcija. | Visok | Dokument zahtjeva | Korisnik može odabrati termin i potvrditi rezervaciju. |
| F-004 | Sustav omogućuje korisnicima registraciju i prijavu putem OAuth 2.0 standarda. | Visok | Dionik zahtjeva | Korisnik može autorizirati prijavu putem Google računa. |
| F-005 | Sustav omogućuje prikaz javnog profila instruktora. | Visok | Dokument zahtjeva | Profil se ispravno prikazuje sa svim točnim podatcima i karakteristikama. |
| F-006 | Sustav omogućuje integraciju kalendara dostupnosti (Google Calendar). | Visok | Dokument zahtjeva | Instruktor može povezati kalendar, a sustav blokira zauzete termine za rezervaciju. |
| F-007 | Sustav omogućuje instruktorima oglašavanje termina s detaljnim parametrima (trajanje, cijena, format). | Visok | Dokument zahtjeva | Instruktor uspješno definira sve potrebne parametre, a sustav ih sprema. |
| F-008 | Sustav omogućuje korisnicima kreiranje i uređivanje profila. | Visok | Dokument zahtjeva | Instruktor može ažurirati biografiju, cijene i reference, a učenik svoje obrazovne podatke i ciljeve učenja. |
| F-009 | Sustav omogućuje pristup i pokretanje online sesije između instruktora i učenika (video API). | Visok | Dokument zahtjeva | Učenik i instruktor se uspješno povezuju u interaktivnu video sesiju. |
| F-010 | Sustav omogućuje interaktivne značajke u sesiji (dijeljenje ekrana, bijela ploča, chat). | Visok | Dokument zahtjeva | Sve navedene interaktivne značajke su funkcionalne. |
| F-011 | Sustav omogućuje instruktoru generiranje sažetka sesije i liste zadataka. | Visok | Dokument zahtjeva | Instruktor unosi podatke koji se automatski spremaju na profil učenika. |
| F-012 | Sustav omogućuje učeniku pregled sažetka sesije i zadataka. | Srednji | Dokument zahtjeva | Učenik na svom profilu može pregledati sažetak sesije. |
| F-013 | Sustav omogućuje učenicima pretragu i filtriranje instruktora (po predmetu, cijeni, ocjeni, dostupnosti, formatu i lokaciji). | Visok | Dokument zahtjeva | Pretraga vraća točne rezultate, a filtri uspješno sužavaju listu instruktora. |
| F-014 | Sustav omogućuje učenicima ocjenjivanje i recenziranje instruktora nakon održane sesije. | Srednji | Dokument zahtjeva | Učenik može ocjenjivati i ostaviti recenziju samo za završene sate. |
| F-015 | Sustav omogućuje instruktorima kreiranje zadataka i kvizova s različitim tipovima pitanja. | Srednji | Dokument zahtjeva | Instruktor može kreirati i spremiti sva pitanja kviza ili zadatke u bazu. |
| F-016 | Sustav omogućuje administratoru upravljanje profilima korisnika. | Visok | Dokument zahtjeva | Administrator može suspendirati račune, mijenjati uloge i odobravati nove instruktore. |
| F-017 | Sustav omogućuje administratoru praćenje analitike sustava. | Srednji | Dokument zahtjeva | Administrator ima podatke o broju rezervacija, stopi otkaza i zadovoljstvu korisnika. |
| F-018 | Sustav omogućuje administratoru upravljanje recenzijama (uklanjanje lažnih/uvredljivih). | Visok | Dokument zahtjeva | Administrator može trajno ukloniti neprimjerene recenzije. |

---

### 🧩 Dionici
- **D-1**: Korisnici sustava (učenici i instruktori)  
- **D-2**: Administratori sustava  
- **D-3**: Razvojni tim  
- **D-4**: Naručitelji sustava  
