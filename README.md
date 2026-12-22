# LiuLibrary – Aplikacja Webowa Biblioteki

Aplikacja webowa do zarządzania biblioteką (katalog książek, autorzy, wypożyczenia, konta użytkowników oraz API JSON/XML), napisana w frameworku **Django**.

## Technologie

* **Backend:** Python 3.12, Django, Django REST Framework (DRF + XML), `lxml` (XML/XSLT)
* **Konteneryzacja:** Docker, Docker Compose
* **Poczta (środowisko deweloperskie):** Mailpit (fake SMTP + panel WWW)

---

## Szybki start (Docker – zalecane)

Wymagany jest zainstalowany **Docker** oraz **Docker Compose**.

1. **Sklonuj repozytorium i wejdź do katalogu projektu:**
   ```bash
   git clone <ADRES_REPOZYTORIUM>
   cd LiuLibrary
   ```

2. **Utwórz plik ze zmiennymi środowiskowymi:**
   ```bash
   cp .env.example .env
   ```

3. **Zbuduj i uruchom kontenery:**
   ```bash
   docker compose up --build
   ```

4. **Wykonaj migracje bazy danych (w drugim oknie terminala):**
   ```bash
   docker compose exec web python manage.py migrate
   ```

5. *(Opcjonalnie)* **Załaduj dane demonstracyjne / utwórz konto administratora:**
   ```bash
   docker compose exec web python manage.py createsuperuser
   ```

Po uruchomieniu usługi są dostępne pod adresami:
* **Aplikacja:** http://localhost:8000
* **Panel administratora:** http://localhost:8000/admin
* **Skrzynka Mailpit (podgląd e-maili aktywacyjnych i resetu hasła):** http://localhost:8025

---

## Uruchomienie lokalne (bez Dockera)

1. **Utwórz i aktywuj środowisko wirtualne:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
   *(Na Windows PowerShell: `venv\Scripts\Activate.ps1`)*

2. **Zainstaluj wymagane pakiety:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Skonfiguruj zmienne środowiskowe:**
   ```bash
   cp .env.example .env
   ```
   *(Jeśli uruchamiasz aplikację lokalnie bez Dockera, w pliku `.env` zmień `EMAIL_HOST=localhost` lub użyj konsolowego backendu poczty).*

4. **Wykonaj migracje i uruchom serwer deweloperski:**
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```

Aplikacja będzie dostępna pod adresem: http://127.0.0.1:8000

---

## Dane demonstracyjne i konta testowe

*(Uzupełnij po dodaniu fixtures / komendy seed)*

* **Ładowanie danych testowych:**
  ```bash
  python manage.py loaddata fixtures/demo_data.json
  ```
* **Konto administratora:** `admin` / `haslo123`
* **Konto użytkownika:** `czytelnik` / `haslo123`

---

## API (JSON / XML)

Endpointy API zwracają dane z modeli aplikacji w formacie JSON (domyślnie) lub XML:
* JSON: `GET /api/.../?format=json`
* XML: `GET /api/.../?format=xml`

*(Format można również wybrać nagłówkiem `Accept: application/xml` lub `Accept: application/json`).*

---

## Struktura projektu

```text
LiuLibrary/
├── config/             # Główna konfiguracja projektu Django (settings, urls)
├── catalog/            # Główna aplikacja biblioteki (modele, widoki, formularze, szablony)
├── .env.example        # Szablon zmiennych środowiskowych
├── Dockerfile          # Konfiguracja obrazu aplikacji
├── docker-compose.yml  # Orkiestracja kontenerów (Django + Mailpit)
├── manage.py           # Narzędzie wiersza poleceń Django
└── requirements.txt    # Zależności Pythona
```

---

## Autorzy

* *(Marek Skok)*
* *(Michał Kalwas)*