# Drift og sikkerhed

## Teknologi

- Node.js 22 og Express
- SQLite via `better-sqlite3`
- Nginx som HTTPS reverse proxy
- systemd-tjenesten `spidsmus`

## Lokal udvikling

I projektmappen installeres de låste afhængigheder og køres integrationstesten:

```sh
npm ci
npm test
```

Start udviklingsserveren med:

```sh
node server.js
```

Appen bruger basisstien `/spidsmus` og port 4000 som standard.

## Serveropsætning

Den aktuelle server kører appen fra `/home/ubuntu/spidsmus` som `spidsmus.service`. Nginx sender `/spidsmus/` videre til appen på localhost:4000. Port 4000 skal ikke eksponeres direkte til internettet.

Nginx beskytter admin-siden samt API-ruter til indstillinger, sessioner, nulstilling og adgangskode med HTTP Basic Auth. Skift admin-adgangskoden fra adminpanelet; del den ikke i chat eller commit.

## Data

SQLite-databasen ligger sammen med appen som `database.db`. Sessiontitler ligger i `game_sessions`, og hver sessions scanninger ligger i `session_scans`. Tag en sikkerhedskopi af databasen før større driftsændringer.

## Genstart og kontrol

Efter en serveropdatering kontrolleres Nginx-konfigurationen, og app-tjenesten genstartes:

```sh
sudo nginx -t
sudo systemctl restart spidsmus
sudo systemctl is-active spidsmus
```

Kontrollér derefter scoreboard og adminside over HTTPS.
