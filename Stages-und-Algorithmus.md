## Stages
Das Stages-System soll verschiedene Phasen der Belegung darstellen.

Es gibt 4 Phasen:
* COURSE-SELECTION - ist die Phase, in der Kurse priorisiert werden können.
* COURSE-EVALUATION - die Belegungsphase ist beendet und der Algorithmus teilt die Studierenden zu
* COURSE-RESULT - Studierende können sehen, für welche sie zugelassen wurden.
* IDLE - "keine phase" (evtl. gar nicht nötig)

Die idee ist, das der studyplan durch diese phasen zirkuliert. (Zu bestimmten Zeitpunkten automatisch wechselt)

### Datenbank
in der DB gibt es die Collection `Stage`, welche eigentlich als Singelton Objekt angedacht ist. (Hab ich aber nicht hinbekommen, deshalb einfach immer index 0)

`Stage` enthät die felder:
* currentSemester - gemeint ist das Semester, für das die Belegung gemacht wird. (Also technisch gesehen oft noch das nächste)
* currentStage - Die aktuelle Phase
* nextDates - für jede Phase eine Liste, von Zeitpunkten, zu denen auf die jeweilige Stage gewechselt wird. (die liste muss chronologisch sortiert sein)

mit `seeds/stage` kann die collection geseedet werden. (mehr dazu unter "seeds")

### Funktionsweise
Der wechsel wird von der library "bree" durchgeführt. (`servises/breeService.js`)

Dabei wird der jeweilige job `jobs/switchTo*` ausgeführt.

Beim switchToEvaluation wird:
* mit getData() die für den algorithmus nötigen Daten aus der DB geholt.
* mit algo() eine "solution" für die Kursbelegung erstellt.
* die json-datein: "solution", "courseWishes" und "publicData" gespeichert

Beim switchToCourseResults wird:
* mit updateDB() die "solution" in die DB geschrieben
* mit saveSurveyResults die Umfrage-Antworten aus den User-Collections in die ModalCourses-Collection gespeichert.

### Frontend
durch die "/stage"-api-route stehen dem frontend die stage infos zur verfügung um entsprechen Views ein-/auszuschalten und timer anzuzeigen.


### Zukunft
Das System muss angepasst werden, falls mehrere Belegphasen durchgeführt werden sollen.
Außerdem sollte bei switchToIdle/CourseSelection die alte belegung aufgeräumt werden und die nächste vorbereitet werden.

## Algorithmus

### Struktur 

alle algorithmus-files sind in `jobs/algorithmus`
* getData.js holt die relevanten Daten aus der DB (async)
* updateDB.js speichert die Solution wieder in die DB (async)
* algoV1.js ist der eigentliche Algorithmus (in sync)

Das ist so angelegt, damit der eigentliche Algorithmus simple ausgetauscht werden kann, ohne die DB-anfragen neu machen zu müssen.


### Funktionsweise 
Die Funktionsweise ist anschaulich [hier](https://www.canva.com/design/DAE3-m_jMtU/Li4DcIu1aLNj6sbwpoSJTQ/view?utm_content=DAE3-m_jMtU&utm_campaign=designshare&utm_medium=link&utm_source=sharebutton) beschrieben. 

Wichtig zum verstehen ist das [Rang-system](https://www.htw-berlin.de/studium/studienorganisation/kursbelegung/).

Der code ist sogar kommentiert ;)

