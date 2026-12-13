# Lärarens demo för OPAV vecka 6: En egen server

Kursens starter i läget efter vecka 5 (Dockerfiler, SQL Server via `Database__Provider`) plus veckans filer:
`compose.server.yaml`, `caddy/Caddyfile` och jobben i `.github/workflows/ci.yml`.

Den saknar inloggning (vecka 4) och Redis-kod (vecka 5 onsdag). Miljövariablerna för dem i compose används inte här.
Hemligheter finns bara i `.env` på servern, aldrig i repot.
