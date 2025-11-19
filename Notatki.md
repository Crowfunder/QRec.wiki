# Kamera
#### Frontend
Czyta kod QR z kamerki 
Wyświetla na żywo obraz z kamerki, prosi o podejście i pokazanie kodu QR
Co 3 (?) sekundy bierze obecną klatke z kamery i wysyła ją na backend.
backend zwraca kod błędu i informacje tekstową, kamerka wyświetla info.


# Panel administracyjny
## Raport
- Raport ze wszystkich wejść, błędne i poprawne. Dla wszystkich
- I dla jednego pracownika 

Raport do pliku. (pdf? muszą być zdjęcia)

# Backend

## Modele
- https://github.com/ageitgey/face_recognition
- https://pypi.org/project/qreader/

## REST API
metody do interakcji z bazą danych mają takie same pola jak db, case sensitive!!
### GET /api/workers
ściąga pracowników
##### parametry
- id - podaj id pracownika, jeśli nie zostanie podane wyświetl wszystkich.

### POST /api/workers
dodaje pracownika
Wymagane form body z wszystkimi parametrami pracownika uzupełnionymi

### PUT /api/workers?id=X
aktualizuje pracownika, nie wymaga wszystkich pól z bazy danych w form body, aktualizuje tylko podane pola

### GET /api/entries (? czy potrzebne)
Ściąga log z wejścia. Jeśli podane jest id to odczytuje tylko wejście o podanym id, jeśli nie to zwraca wszystkie.
##### parametry
- id - id entry

### POST /api/entries
dodaje wejście. Wymaga wszystkich pól z bazy danych w form body. 

### GET /api/raport
Zwraca raport w pdfie.
##### parametry
- date_from - od kiedy (opcjonalny)
- date_to - do kiedy (opcjonalny)
- pracownik_id (opcjonalny)
- wejscia_niepoprawne (opcjonane, filtr)
- wejscia_poprawne (opcjonalne, filtr)

### POST /api/skan
wyślij zdjęcie kamerą na backend
zwraca kod błędu i tekstowo błąd


## Baza danych

#### Entries
Logi z wejść do placówki, udanych i nieudanych.
Dodajemy do bazy tyko jeśli na wysłanym zdjęciu istnieje kod qr lub twarz.
- id [int] - unikalne Id
- date [Date] - Data odnotowania wejścia
- worker_id [int, foreign key] - Id pracownika (Nullable) (z kodu QR), nie ma jeśli nie istnieje lub nie uda sie odczytać
- code [int] - kod błędu zwrócony przez system 
- face_image [String? base64] - Zdjęcie zrobione podczas wejścia (uzupełnione tylko jeśli wykryto naruszenie bezpieczeńswa może?)

| pole | typ danych | opis |
| --- | --- | --- |
| `id` | [int] | unikalne Id |
| `date` | [Date] | data odnotowania wejścia |
| `worker_id` | [int, foreign key] | Id pracownika (Nullable) (z kodu QR), nie ma jeśli nie istnieje lub nie uda sie odczytać
| `code` | [int] | kod błędu zwrócony przez system
| `face_image` | [String/base64] | Zdjęcie zrobione podczas wejścia (uzupełnione tylko jeśli wykryto naruszenie bezpieczeństwa może?)



### Workers
Przepustki. Na każdego pracownika przypada przepustka
- id [int] - unikalne Id
- name [String] - Imię i Nazwisko
- face_image [String? base64] - Dane do face recognicion (zdjęcie albo link do zdjęcia) (base64)
- expiration_date [Date] - do kiedy ważna jest przepustka
- secret [String] - sekret enkodowany w QR code, hash(Worker.Id+Worker.ImieINazwisko+???) powinno być coś losowego lub pseudolosowego, żeby kodu QR nie dało się po prostu odgadnąć

| pole | typ danych | opis |
| --- | --- | --- |
| `id` | [int] | unikalne Id |
| `name` | [String] | Imię i Nazwisko |
| `face_image` | [String/base64] | Dane do face recognicion (zdjęcie albo link do zdjęcia) (base64)
| `expiration_date` | [Date] | do kiedy ważna jest przepustka
| `secret` | [String] | -   sekret enkodowany w QR code, hash(Worker.Id+Worker.ImieINazwisko+???) powinno być coś losowego lub pseudolosowego, żeby kodu QR nie dało się po prostu odgadnąć |
