# Dokumentacja inżynierii wymagań

## Szczegóły zlecenia
> Klientem jest firma przemysłowa zarządzająca dużą fabryką. Celem wdrożenia systemu jest skuteczna kontrola wejść na teren zakładu pracy. Aktualnie dostęp dla pracowników odbywa się przy użyciu kart magnetycznych, jednak coraz częściej obserwowane są nadużycia polegające na przekazywaniu kart dostępowych między pracownikami. Powoduje to błędne naliczanie czasu obecności oraz fałszywe raporty dotyczące czasu pracy.

> Firma oczekuje rozwiązania, które pozwoli ograniczyć te nadużycia poprzez integrację dwóch mechanizmów: skanowania ważnej przepustki (QRcode) oraz automatycznej identyfikacji osoby na podstawie wizerunku twarzy w momencie wejścia na teren fabryki. Oprogramowanie powinno rejestrować wszystkie próby wejścia, odnotowywać szczegóły związane z identyfikacją i zapewniać raporty dotyczące efektywności oraz wykrytych nadużyć. System powinien także obsługiwać rejestr uprawnień pracowników oraz listę osób uprawnionych do wejścia.

## Zespół
<img alt="image" src="https://github.com/user-attachments/assets/5e4c0659-75bb-429b-b2da-42673bcc1bda" />


## Ustalony format danych wejściowych
Struktura danych przechowywanych i przetwarzanych w systemie

### Entries
Tabela zawiera wpisy wejść (udanych i nieudanych) do placówki. \
Rekord dodawany jest do tabeli tylko w sytuacji, jeżeli na analizowanym zdjęciu wykryto kod QR lub twarz
| pole | typ danych | opis |
| --- | --- | --- |
| `id` | [int] | Unikalne Id wejścia |
| `date` | [Date] | Data odnotowania wejścia |
| `worker_id` | [int, foreign key] | Id pracownika (odczytane z kodu QR przepustki). <br> Jeżeli analizowany obraz nie zawiera kodu QR (lub nie da się go odczytać) pole przyjmuje wartość NULL
| `code` | [int] | Kod błędu dotyczący danej próby wejścia
| `face_image` | [String/base64] | Zdjęcie zrobione podczas wejścia (uzupełnione tylko jeśli wykryto naruszenie bezpieczeństwa). <br> W przeciwnym wypadku pole przyjmuje wartość NULL



### Workers
Tabela zawiera przepustki pracowników. Na każdego pracownika przypada jedna przepustka.
| pole | typ danych | opis |
| --- | --- | --- |
| `id` | [int] | Unikalne Id pracownika |
| `name` | [String] | Imię i Nazwisko pracownika |
| `face_image` | [String] | Embedding (lub embeddingi) aktualnego zdjęcia pracownika. 
| `expiration_date` | [Date] | Data i godzina upływu ważności przepustki
| `secret` | [String] | Secret zakodowany w QR code. <br> Secrete przyjmuje postać hash(Worker.Id, Worker.ImieINazwisko, randValue). <br> Użyta losowość uniemożliwia odgadnięcie kodu.

## Przedstawienie modelowanego systemu za pomocą tabel.

Element | Opis
-- | --
Aktorzy | Pracownik, Administrator, Program analizujący obraz z kamery
Cel | Weryfikacja tożsamości pracownika i rejestracja czasu wejścia/wyjścia przy użyciu skanu twarzy i kodu QR.
Opis | Frontend wyświetla aktualny podgląd z kamery. Co 3 sekundy klatka z obrazu wysyłana jest do API. Backend weryfikuje obecność kodu QR i zgodność twarzy ze wzorcem zapisanym w bazie danych.
Dane | Obraz z kamery (1 klatka). <br> Baza pracowników (wzorce twarzy, kody QR).
Wyzwalacz | Pętla czasowa (timer) co ~3 sekundy na urządzeniu klienckim (Kamera).
Odpowiedź | Komunikat na ekranie (Zgoda/Odmowa) oraz wpis w logach (Entries) ze zdjęciem.
Uwagi | Po poprawnym zweryfikowaniu pracownika, system powinien zaktualizować w bazie danychjego zdjęcie


## Przedstawienie modelowanego systemu za pomocą UML

### Opis Diagramu Przypadków Administrator
<img height="443" alt="diagram_przypadkow_admin" src="https://github.com/user-attachments/assets/e9c480a0-eb10-423c-a26b-a4801d4c1a71" />

### Opis Diagramu Przypadków Pracownik
<img height="765" alt="diagram_przypadkow_pracownik" src="https://github.com/user-attachments/assets/5ed6342b-05e4-4d24-bb7b-038c8d51b8ec" />

### Diagram Sekwencyjny UML
<img alt="diagram_sekwencyjny" src="https://github.com/user-attachments/assets/b1598f24-27a6-45b8-8bfe-d55339bbde14" />


<img alt="image" src="https://github.com/user-attachments/assets/9f1cfae5-b53b-4ae1-9822-8cb8a254449d" />


---

## Opis funkcjonalności

### Frontend
#### Obsługa wejść pracowników
Aplikacja wyświetla na żywo obraz z kamery. \
Jeżeli aktualny obraz nie zawiera Pracownika lub kodu QR, na ekranie wyświetla się stosowny komunikat. \
Co 3 sekundy obraz z kamery przesyłany jest do API celem rozpoznania aktualnego stanu sytuacji. \
Po otrzymaniu zapytania API, backend zwraca odpowiedni kod błędu wraz z odpowiednią informacją tekstową. Następnie na ekranie wyświetla się stosowny komunikat.

### Panel administracyjny
#### Zarządzanie danymi pracowników i wejściówek
Panel służący do dodawania, modyfikowania danych pracowników.  \
Istnieje możliwość przedłużenia wejściówki pracownika.

#### Raporty
Panel służący do generowania raportów:
- wszystkich wejść
- błędnych wejść
- poprawnych wejść
odpowiednio dla wybranego lub wszystkich pracowników. \
Raport generowany jest do pliku PDF.



### Backend

#### REST API
Metody do interakcji z bazą danych. \
Zawierają one takie same pola jak pola w bazie danych. Wielkość liter jest rozróżnialna.
#### GET /api/workers oraz GET /api/workers/\<id>
Pobranie danych wszystkich pracowników
##### parametry
- id - metoda przyjmuje id pracownika, jeśli nie zostanie podane wyświetl wszystkich.

#### POST /api/workers
Dodaje pracownika. \
Wymagane form body z wszystkimi parametrami pracownika uzupełnionymi.

##### Elementy form body
- name - Imie pracownika
- expiration_date - Timestamp wygaśnięcia przepustki pracownika

##### Załączniki
- file - Plik, zdjęcie twarzy pracownika

#### PUT /api/workers/\<id>
Aktualizuje pracownika, **nie wymaga wszystkich pól** w form body, aktualizuje tylko podane pola.

##### Elementy form body
- name - Imie pracownika
- expiration_date - Timestamp wygaśnięcia przepustki pracownika

##### Załączniki
- file - Plik, zdjęcie twarzy pracownika

#### GET /api/entries (? czy potrzebne)
Ściąga log z wejścia. Jeśli podane jest id to odczytuje tylko wejście o podanym id, jeśli nie to zwraca wszystkie.
##### parametry
- id - id entry

#### GET /api/raport
Zwraca raport w formacie PDF.
##### parametry
- date_from - od kiedy (opcjonalny)
- date_to - do kiedy (opcjonalny)
- pracownik_id (opcjonalny)
- wejscia_niepoprawne (opcjonane, filtr)
- wejscia_poprawne (opcjonalne, filtr)

#### POST /api/skan
Wysłanie aktualnego obrazu z kamery do backend.
Zwracany jest kod błędu i tekstowo opis błędu.

Parametr:
- file - Załączony plik zdjęcia

Zwraca:
- code - Kod błędu, 0 lub inny
- text - Wiadomość tekstowa nt. błędu


## Technologie
### Python Flask
Python jest uniwersalnym językiem, z którym dobrze zaznajomiony jest cały zespół. Jest on również na tyle dynamiczny, że upraszcza ewolucję oprogramowania w sytuacji zaistnienia nowych wymagań czy potrzeb. Wybraliśmy architekturę komunikacji front-endu z back-endem poprzez REST-API - Flask jest tutaj kompromisem pomiędzy bardzo zaawansowanym ale też skomplikowanym Django, a bardzo prostym w obsłudze ale miejscami wybrakowanym FastAPI.  

### Ageiget/face_recognition
Biblioteka ta udostępnia bardzo prosty interfejs porównywania biometrii ze zdjęć, co bardzo upraszcza implementację i redukuje margines błędu po naszej stronie. Jest on również, przynajmniej według demo, bardzo skuteczny.

### Python PIL
Standardowa biblioteka w Pythonie do obróbki zdjęć - będziemy obsługiwać zarówno zdjęcia osób do skanów, jak również kody QR.

### React Native
Złoty standard branżyu jeśli chodzi o Front-end, upraszcza szybkie prototypowanie i nie wymaga wiele implementacji by uzyskać minimalny i elegancki interfejs. Jest to również biblioteka, z którą dobrze zaznajomiony jest nasz zespół.

### SQLite
Dobrze zintegrowana poprzez SQLAlchemy z Pythonem. Wygodny silnik bazy danych, bardzo prosty w implementacji i przy szybkim prototypowaniu, łatwo można w nim korygować błędy lub korupcje bazy danych.