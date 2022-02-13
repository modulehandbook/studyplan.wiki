## Warum?
* aktuell werden die Semester, der test und admin user, die stage und die Wahlpflichtkurse "manuell" in die Datenbank geseedet.
* Verbesserung: Die Kurse sollten aus dem modulehandbook kommen. Die Semester sollte sich der Server einfach nach bedarf selber errechnen und in die DB schreiben. Und für die Stage wäre ein interface in der admin-page gut.

## Wie?
* Für die einzelnen Objekte gibt es js-scripts, in denen die daten definiert sind und mittels mongoose in die DB geschrieben werden. 
* Vorher werden die entsprechenden collections geleert. (also vorsicht)
* die Skripte können mit node ganz einfach gerunnt werden
* Achtung: Um die dev-DB zu seeden müssen die skripte in dem docker container gerunnt werden.

### seed.sh
ist ein bash skript, welches das seeden vereinfacht.

Das Skript runnt alle gewünschten Skripte. Unt printed vorher die in den js-skripten definierten warnings.

Es funktioniert sowohl für den production-Server als auch für das dev-Enviroment.

* Benutzung: `./seeds/seed.sh` gefolgt von den zu seedenden js-skripten (ohne .js) mit --no-warning als erstes argument können die warnungen deaktiviert werden.
* Beispiel: `./seeds/seed.sh --no-warning semester stage`
* Wenn die dev-DB geseedet werden soll, sollte `sudo npm run seed` benutzt werden.
* `--no-warnig` wird in diesem fall zu `-- --no-warnig`. der Rest bleibt gleich.
* Beispiel: `sudo npm run seed -- --no-warning semester stage`
* `sudo npm run init-seed` oder `init-seed-no-warning` sind kürzere varianten, welche alle Collections seeden.
