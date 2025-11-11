### Arhitektura sustava

## Opis arhitekture

## Obrazloženje odabira arhitekture

## Organizacija sustava na visokoj razini

## Organizacija aplikacije

### Baza podataka

## Opis tablica


## User

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| id | INT | Jedinstveni identifikator svakog korisnika (PRIMARNI KLJUČ) |
| password | VARCHAR | Hash lozinke |
| last_login | DATETIME | Zadnja prijava |
| is_superuser | BOOLEAN | Superuser |
| username | VARCHAR |  |
| first_name | VARCHAR(50) | Ime |
| last_name | VARCHAR(50) | Prezime |
| is_staff | BOOLEAN | Pristup adminu (default: false) |
| is_active | BOOLEAN | Aktivan račun (default: true) |
| date_joined | DATETIME | Zadnja prijava |
| email | VARCHAR | Jedinstveni e-mail (UNIQUE) |
| role | VARCHAR(15) | Uloga (student/instructor/admin) |

## Subject

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| subject_id | INT | Jedinstveni identifikator predmeta (PRIMARNI KLJUČ) |
| name | TEXT | Ime predmeta (UNIQUE) |

## Instructor

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| instructor_id | INT | Jedinstveni identifikator instruktora (PRIMARNI KLJUČ) |
| bio | TEXT | biografija |
| location | TEXT | lokacija |
| price | INT | cijena |
| rating | INT | ocjena |
| subject_id | INT | Jedinstveni identifikator predmeta (strani ključ) |

## Student

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| student_id | INT | Jedinstveni identifikator svakog studenta (PRIMARNI KLJUČ) |
| grade | INT | razred |
| knowledge_level | TEXT | Razina znanja |

## Review

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| id | INT | Jedinstveni identifikator recenzije (primarni ključ) |
| rating | INT | Ocjena |
| description | TEXT | Opis recenzije |
| instructor_id | INT | Jedinstveni identifikator instruktora (strani ključ) |
| student_id | INT | Jedinstveni identifikator studenta (strani ključ) |

## Lesson

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| lesson_id | INT | Jedinstveni identifikator termina (primarni ključ) |
| is_available | BOOLEAN | Dostupnost termina |
| location | TEXT | Lokacija instrukcija |
| duration_min | INT | Trajanje instrukcija |
| max_Students | INT | Maksimalni broj studenata koji može prisustvovat instrukcijama |
| format | TEXT | Uživo/online |
| price | INT | cijena |
| instructor_id | INT | Jedinstveni identifikator instruktora (strani ključ) |
| subject_id | INT | Jedinstveni identifikator predmeta |
| date | DATE | Datum termina |
| time | TIME | Vrijeme termina |
| level | VARCHAR(20) | Osnovna/srednja škola |

## Payment

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| id | INT | Jedinstveni identifikator plaćanja (primarni ključ) |
| amount | INT | Ukupan iznos koji je potrebno platiti |
| is_paid | BOOLEAN | Plaćeno/nije plaćeno |
| instructor_id | INT | Jedinstveni identifikator instruktora (strani ključ) |
| lesson_id | INT | Jedinstveni identifikator instrukcija (strani ključ) |
| student_id | INT | Jedinstveni identifikator studenta (strani ključ) |

## Question

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| id | INT | Jedinstveni identifikator pitanja (primarni ključ) |
| difficulty | TEXT | Lagana/srednja/teška |
| text | TEXT | pitanje |
| answer | TEXT | odgovor |
| author | INT | Jedinstveni identifikator autora (strani ključ) |
| subject_id | INT | Jedinstveni identifikator predmeta (strani ključ) |

## Summary

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| id | INT | Jedinstveni identifikator sažetka (primarni ključ) |
| notes | TEXT | Bilješke s instrukcija |
| homework | TEXT | zadaća |
| author | INT | Jedinstveni identifikator autora (strani ključ) |
| lesson_id | INT | Jedinstveni identifikator instrukcija (strani ključ) |


## Dijagram baze podataka

### Dijagram razreda