## Überblick
Im Root verzeichniss gibt es den Client Ordner, Die Express-Server-files, konfigurations files und utiliti-files zum developen und deployen.

## Client
Im Client ordner ist alles, was mit der Vue-Seite zu tun hat.
* .eslintrc.js - Vue spezifische ESLint und Prettier Konfiguration
* Dockerfile.dev - Definiert das Docker-image für die dev umgebung.
* package.lock - dependencies + scripts vom client
* src - die eigentlichen vue files

## Client/src
* App.vue - grundsetztlicher Aufbau der Seite
* main.js - initialisierung der Vue-App (anbindung aller Komponenten + store+ router)
* assets - wird nicht benutzt (meines wissens nach)
* helper - Funktionen, welche an mehreren stellen benutzt werden (hier könnten noch mehr sein denke ich)
* components - Vue-Bausteine, welche in den Views verwendet werden.
* router - festlegung welche view wo zu finden ist + authentification
* services - ... versteh ich selber nicht
* store - definiert funktionen im store
* views - die eigentlichen View-Seiten

## Backend-Express-Server
* controller - definiert die logik der api-routen
* jobs - Scripts, welche zu bestimmten Zeitpunkten von Bree aufgerufen werden + Algorithmus
* model - definiert das DB Model
* public - das favicon + eine index.html, welche ich nicht verstehe.
* routes - definiert, welche api-routen es gibt und welcher controller diese bedient
* seeds - Skripte zum seeden der DB
* services - nodemailer und bree service
* main.js - startpunkt des express servers
* package.json - dependencies und skripte des express servers

## Weitere
* __tests__ - api-endpoint tests
* .browserlistrc - kein plan
* .eslintignore - files die ESlint ignorieren soll
* .eslintrc - ESlint konfiguration 
* .filesToDeploy - Liste von files, welche auf den HTW-Server deployed werden sollen
* .gitignore - 
* Dockerfile-Dev - konfiguration vom development docker image
* Dockerfile-Dev - konfiguration vom docker image, welche zum runnen der Server test genutzt wird.
* docker-dev-db - Daten für die development DB (wird von mongodb verwaltet)* docker-dev-db - Daten für die development DB (wird von mongodb verwaltet)
* LICENSE - 
* README.md -
* deploy.sh - Skript zum deployen, auf den HTW Server
* docker-compose* - diverse konfigurationen für die dev-umgebung
* ecosystem.config.js - konfiguration für pm2 (auf dem HTW-Server)
* secrets.js.example - beispiel der secrets.js, welche auf dem HTW-Server liegt.
* static.json - kein plan



