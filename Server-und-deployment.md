## Server
### Spezifikation

Der Server auf dem der studyplan gehostet wird ist ein vom Rechenzentrum zur verfügung gestellter virtueller Debian 10 Server.
* IP: 141.45.146.223
* Domain: studyplan.f4.htw-berlin.de
*  1 CPU, 512MB RAM und 10 GB HDD

Wenn nicht verlängert läuft der Server am 01.05.2013 aus.
 
### Einrichtung

Ich habe den Server anhand folgender Quellen eingerichtet:
* https://home.htw-berlin.de/~kleinen/material/ops/debian-server/
* https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-10
* https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-debian-10
* https://docs.mongodb.com/manual/tutorial/install-mongodb-on-debian/
* https://pm2.keymetrics.io/docs/usage/application-declaration/
* https://pm2.io/docs/runtime/best-practices/environment-variables/
* https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-debian-10

Installiert habe ich:
* mongodb (läuft auf Port 27017)
* nginx als webserver
* node, npm, pm2 (um den express-server zu runnen)

### Koniguration:
* pm2: 
  * ist so konfiguriert, das es die in ecosystem.config.js definierten env-variablen setzt. 
  * Und die Express applikation bei fehlern oder einem Server-restart automatisch neustartet.
  * Der Express server liegt in /var/www/api
  * Und läuft auf Port 3000
  * Secrets liegen in /var/www/.config/secrets.js

* nginx: 
  * konfigurations-file: /etc/nginx/sites-available/studyplan.f4.htw-berlin.de
  * lässt nur https anfragen zu.
  * das SSL-Zetifikat liegt in /home/local/cert
  * anfragen die mit /api beginnen werden mittels reverse proxy an den Express-Server (Port 3000) weitergegeben.
  * alle andren anfragen liefern die vue-seite im verzeichniss /var/www/html.
* firewall: 
  * ist offen für http(80 / 8080), https(443), ssh(22), mailer(465)


## deployment

Das deployment erfolgt momentan über ein custom bash script `deploy.sh`

### benutzung

1. Sollte der git working tree sauber sein (keine untracked commits). Und alle commits sollten gepushed sein. Die zu deployende Version muss im main-branch sein. Außerdem muss ssh konfiguriert sein.
2. mit `./deploy.sh prepare` wird alles fürs deployment vorbereitet. (zusäzlich kann die --no-cache flag gesetzt werden)
   * git wird auf den remote main branch gesetzt
   * dann wird die vue seite mit `npm run build` gebuildet und die generierten files in tmp_vue kopiert. (falls --no-cache gesetzt ist werden vorher noch die node_modules neu generiert.)
   * die favicon files in public/ werden ebenfalls nach tmp_vue kopiert.
   * Alle files welche in .filesToDeploy definiert wurden werden in tmp_node kopiert.
3. nun kann man sich nochmal die files in tmp_vue und tmp_node angucken und überprüfen, das alles korrekt ist.
4. mit `./deploy deploy` werden dann die files via ssh auf den server geschoben.
   * alle files in /var/www/html und /var/www/api werden gelöscht.
   * alle files in tmp_vue werden nach /var/www/html kopiert.
   * alle files in tmp_node werden nach /var/www/api kopiert.  
   * alle npm-dev-dependencies werden in /var/www/api installiert
   * die env-variablen werden neu geladen und pm2 startet neu
   * zuletzt werden die beiden tmp_ ordner gelöscht.

## Zukunft

Generell wäre es schön das deployment durch eine docker CD-Pipeline zu ersetzen. andererseits: `never change a running system!`

