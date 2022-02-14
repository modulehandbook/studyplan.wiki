## API-Endpont tests
### Struktur
* Die Tests sind umgesetzt mit jest und supertest
* Die jest konfiguration ist in `jest.config.js`
* Die Tests befinden sich im Ordner `__tests__`
* Es gibt einen extra docker container für die test-DB und den zu testenden node-server. (docker-compose.test.yml)

### `__tests__`
hat 3 Ordner:
* seeds - definierte seeds für die test-DB
* helper - hilfsfunktionen zum reseten/seeden der test-DB und zum empfangen der fake-nodemailer-mails
* endpoint-tests - die eigentlichen tests.
   * für jeden test-bereich ein ordner.
   * jedes file beinhaltet mehrere Test-Schritte eines zusammenhängenden Ablaufs.
   * d.h. genau ein describe pro file, in dem dann weitere describes/tests sind.
   * nach jedem test-file wird die test-DB wieder resetet.

### Testabdeckung
* Es sind nur tests für die user-routen vorhanden.
* diese decken das nötigste ab.
* Es gibt aber keine tests die sinnlose requests machen, oder falsche Datentypen senden.

### Benutzung
* mit `sudo npm run test` werden die docker-container gestartet - die tests durchgeführt - die container gestoppt und temporäre-files gelöscht.

## Unit / Integration / End-to-End tests
gibt es nicht