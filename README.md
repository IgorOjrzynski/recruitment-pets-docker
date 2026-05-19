# recruitment-pets-docker

Repozytorium zawiera środowisko Docker (PHP-FPM + Nginx) do uruchamiania zadania rekrutacyjnego Laravel.

## Powiązane repozytorium aplikacji
Aplikacja znajduje się tutaj:

`https://github.com/IgorOjrzynski/Recruitment-Client-Rest-API-Pets`

## Szybki start
1. Sklonuj to repo:
   ```bash
   git clone https://github.com/IgorOjrzynski/recruitment-pets-docker.git
   cd recruitment-pets-docker
   ```
2. Pobierz aplikację do folderu `application`:
   ```bash
   git clone https://github.com/IgorOjrzynski/Recruitment-Client-Rest-API-Pets.git application
   ```
3. Uruchom kontenery:
   ```bash
   docker compose up -d --build
   ```
4. Zainstaluj zależności i ustaw `.env`:
   ```bash
   docker compose exec app composer install
   docker compose exec app sh -lc "cp .env.example .env && php artisan key:generate"
   ```
5. Otwórz aplikację:
   `http://localhost:8080/pets`

## Testy
```bash
docker compose exec app php artisan test
```

