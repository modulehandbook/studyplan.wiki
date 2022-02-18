# Überblick
Der Development-Prozess baut vor allem auf docker.
Die Idee war den prozess platform unabhängig, einheitlich und simpel zu gestalten. In der realität hat es viele Probleme mit sich gebracht. Insbesondere auf nicht-linux geräten.

# Docker
Es gibt 2 Dockerfiles mit der endung "-dev". Eine fürs Front und eine für Backend.

**Disclaimer**: Über die terminologie und funktionsweise von Docker bin ich mir teils sehr unsicher. Kann also sein, dass ich deinge falsch darstelle.

Docker kann theoretisch so konfiguriert werden, das es keine sudo Rechte benötigt (nicht ausprobiert) Mehr dazu [hier](https://docs.docker.com/engine/install/linux-postinstall/)


## docker-compose
Dann gibt es ein docker-compose.yml file. Dieses startet 3 Services, die beiden Dockerfile-images und ein mongodb image. Der mongodb container speichert seine DB-files in den "docker-dev-db/" folder (das ist nötig, damit die DB zwischen den Sessions persistend bleibt). Und die vue-app bzw. der node-server sind so konfiguriert, dass sie die localen files (bis auf die node_modules) nutzen (das ist nötig um den auto-restart bei file-änderungen zu ermöglichen).

Außerdem gibt es noch ein docker compose mit der .override endung und eins mit der .prod-test endung. Diese legen unterschiedliche enviroment variables fest. Standartmäßig wird .overrider verwendet.

Für die automatisierten API-tests gibt es ein eigenes Dockerfile-test und ein docker-compose.test.yml

## Funktionsweise
Wenn docker instaliert ist (Docker Desktop ist nicht nötig / empfohlen) können mit `sudo docker-compose build` die docker services gebuildet werden. Das heißt das mongodb imgage wird gedownloaded und die package.json's werden in den front/backend container kopiert und mit npm installiert.

Mit `sudo docker-compose up` werden die container dann gestartet. Das heißt in dem Backend mit nodemon (ein tool welches node anwendungen überwacht und bei jeder file änderung neustartet) und im frontend mit dem vue-cli-service, welches im grunde das gleice für vue macht. 

Danach laufen dann alle anwendungen und die Seite ist auf localhost:8080 erreichbar. Und bei änderungen im Sourcecode wird sie automatisch aktuallisiert. Bei änderungen am node-server ist es allerdings oft notwendig sich auf der seite neu einzuloggen.

## Benutzung
Zur simplen benutzung gibt es in den package.json's scripte. Diese verweisen aufeinander, so dass es möglich ist alles aus dem root-directory aus zu benutzen (kein `cd client` notwendig)

### npm run init
Nur zum initialen aufsetzen des Projekt nötig.

Das Skript builded die docker services und seeded die DB. (siehe Seeds)

### npm run start
Kann direkt nach init benutzt werden. 

Führt docker-compose up im detached modus aus (im hintergrund).

Danach kann das Programmieren losgehen. Änderungen werden direkt angezeigt.

### npm run start-prod-test
funktioniert genau wie "start", nur dass die enviroment variables so gesetzt werden, dass der nodemailer wirkliche mails versendet. 

### npm run logs
Zeigt die logs der docker container an. 

**Wichtig** zum debugen.

Hinter `npm run logs` kann noch der jeweilige service geschriben werden, so dass nur logs von diesem angezeigt werden. Beispiel: `npm run logs vue-app`

### npm run lint-all
lintet mit ESlint und vue-cli-service den kompletten Sorcecode und fixed kleinere Dinge sofort.
Außerdem läuft prettier über alles.

Mit npm run lint im root / client ordner wird nur Back- / Fronten gelintet.

Das linten kann in den beiden .eslintrc.js files konfiguriert werden.

### npm run test
Führt die automatisierten Tests durch (Mehr unter Tests)

### npm run testAlgo
testet den Algorithmus (Mehr unter Stages und Algorithmus)

### npm run seed
seedet die datenbank (Mehr unter Seeds)

### npm run stop
Stoppt die Services wieder.

## Probleme 
Probleme gibt es vor allem mit den node_modules.
Da die dependencies in den Docker-containern seperat installiert sind. Kommt es oft (gerade beim updaten der dependencies) zu problemen. 

### Lösung 1
Ich habe das problem mit einem npm skript gelöst, welches alle docker-files von Grund auf neu buildet.
`npm run clean-docker-packages` braucht allerdings sehr lange, war aber schon oft sehr nützlich, **wenn irgendetwas aus unerklärlichen gründen nicht funktioniert: clean-docker-packages**

### Lösung 2
Auch die node_modules in die container mounten. Ich bin mir nicht sicher ob das funktioniert. Aber wenn es funktioniert sollten die modules einfacher zu handeln sein.

Dann ist nur noch `npm run clean-packages-all` nötig. Dieses Skript gibt es jetzt schon. Es builded die package-lock.json und node_modules neu. (momentan eigentlich nur nötig, für packages die das linten betreffen (alles andere findet in den containern statt))

### Lösung 3 
Ganz auf Docker fürs development verzichten.

Nach der Erfahrung mit Docker würde ich diese Variante empfehlen.

Das Docker up/down würde ich mit skripten umsetzen, die direkt nodemon und vue-cli-service serve starten/stoppen.

Nur die mongoDB instanz würde ich weiterhin als docker container umsetzten. (eine manuelle installation kann stressig werden)

Eine so umgesetzte dev-umgebung sollte mit npm scripts genauso komfortabler sein. Nur direkter, schneller und weniger kopliziert.

# Weitere Tools

## VS Code als Editor/IDE
mit folgenden extensions:
* Prettier (um code direkt zu formatten (zum angenehmeren coden))
* GitLens (viele Git Funktionalitäten; kein weiterer git-client nötig)
* vue (syntax highlighting für vue)

## vue.js devtools
ist eine sehr nützliche Browser extension. [mehr infos](https://devtools.vuejs.org/guide/installation.html)





