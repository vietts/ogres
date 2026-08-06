# Perché esiste questo fork

Fork di [samcf/ogres](https://github.com/samcf/ogres) usato come **battlemap** di
[`vietts/dnd-solo`](https://github.com/vietts/dnd-solo), l'avventura D&D 5e giocata in
solitaria dove il motore Python fa i conti e Claude fa il Dungeon Master.

Il fork **non modifica l'applicazione**. Tutte le patch riguardano il far girare ogres in
locale con Docker; il codice dell'app è quello a monte, e resta quello di proposito. La
proiezione (token, movimenti, nebbia) arriva da fuori, da un client Python che parla il
protocollo WebSocket di ogres — perché la sincronizzazione multiplayer replica datom
DataScript grezzi e chiunque parli quel dialetto può leggere e scrivere lo stato del
tavolo. Non serve toccare il ClojureScript per pilotare la mappa, e non volerlo toccare è
ciò che tiene il fork allineabile a monte.

## Le patch, e perché

Sul branch `dnd-solo`, un commit ciascuna:

| Patch | Sintomo senza di essa |
|---|---|
| `server/core.clj`: bind su `0.0.0.0` | 502 su `/ws`, sessione ferma su DISCONNECTED |
| `frontend.dockerfile`: Node pinnato a 22 | `npm ci` fallisce con EUSAGE sul lock |
| `docker-nginx.template`: niente Cookie verso l'upstream | il WebSocket chiude con 1006, nginx non logga niente |
| `docker-nginx.template`: buffer header più grandi | 400 "Request Header Or Cookie Too Large" |
| `docker-nginx.template`: `location /play/release/` | pagina bianca, console vuota |

Il bind su `0.0.0.0` è un bug vero del `docker-compose.yaml` a monte, non una nostra
preferenza: è l'unico commit qui dentro che ha senso proporre come PR.

`docker-compose.override.yaml` non è tracciato a monte: fissa `SERVER_SOCKET_URL` e la
versione del build. Attenzione, `SERVER_SOCKET_URL` finisce **compilato dentro il bundle
JavaScript** — non è un parametro di runtime. Per giocare dal telefono va rifatto il build
con l'IP LAN del Mac al posto di `localhost`.

## Avviare

```sh
colima start          # la VM Docker, se non è già su
docker compose up -d
```

Poi <http://localhost:8080/play/>. Il DM (il ponte Python) apre la stanza come **host**; il
giocatore entra come ospite con `?join=<CODICE>`. L'ordine non è arbitrario: l'host vede
*attraverso* la nebbia di guerra, quindi chi deve subirla non può essere l'host.
