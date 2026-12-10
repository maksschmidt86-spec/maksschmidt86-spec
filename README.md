# Maksymilian Schmidt

**KI-Prozessautomatisierung** — Prozessaufnahme, n8n-Workflows, Python.
Ich automatisiere wiederkehrende Büroprozesse und prüfe, ob die Automatisierung
den Ablauf tatsächlich verbessert.

📍 Hamburg / Kiel

---

## Wie ich arbeite

1. **Prozessaufnahme** — Ablauf, Beteiligte, Durchlaufzeit und Fehlerquellen erfassen
2. **Priorisierung** — was kostet am meisten Zeit, was passiert am häufigsten
3. **Prototyp** — kleine, umkehrbare Automatisierung statt Großprojekt
4. **Messung** — Trefferquote und Zeit pro Vorgang, vorher gegen nachher
5. **Rollout** — Mensch prüft, bevor die KI etwas versendet

## Prozessprojekte

### 🤖 Kundenservice-Bot mit Belegpflicht
Ein Bot, der Kundenfragen ausschließlich aus hinterlegtem Wissen beantwortet.
Vier Sperren verhindern erfundene Antworten: Quelle zitieren, jede Zahl gegen die
zitierte Stelle prüfen, Rechtsthemen immer an einen Menschen, nach dem zweiten
Fehlversuch Übergabe. Der Kern ist nicht der Chat, sondern der Nachweis, dass die
Antwort gedeckt ist.

**Status:** Suche, Belegprüfung und Übergabe mit **57 automatisierten Tests**
abgesichert, CI grün, n8n-Gerüst importiert. Die Antwortqualität eines echten
Sprachmodells ist **nicht gemessen** (kein API-Schlüssel im Test), die
Wissensbasis ist fiktiv.

`Python` · `RAG` · `pytest` · `Flask` · `n8n` · `GitHub Actions`

[Zum Repository](https://github.com/maksschmidt86-spec/kundenservice-rag) · [Prozessaufnahme](https://github.com/maksschmidt86-spec/kundenservice-rag/blob/main/docs/PROZESS.md)

### 🧾 Rechnungseingang mit Freigabe-Gate
Rechnungen werden per KI ausgelesen, eine Regel-Engine entscheidet über den
Freigabeweg (automatisch, Vier-Augen, Geschäftsführung, Prüfung, Ablehnung) und
liefert Begründung plus nächsten Schritt. Die Regeln liegen in einer
YAML-Konfiguration, nicht im Workflow.

**Status:** Regel-Engine und HTTP-Dienst mit **31 automatisierten Tests**
abgesichert, CI grün. Das n8n-Workflow-Gerüst ist nicht in Betrieb, Kennzahlen
sind definiert, aber nicht gemessen.

`Python` · `pytest` · `Flask` · `n8n` · `YAML-Konfiguration` · `GitHub Actions`

[Zum Repository](https://github.com/maksschmidt86-spec/ki-rechnungseingang) · [Prozessaufnahme](https://github.com/maksschmidt86-spec/ki-rechnungseingang/blob/main/docs/PROZESS.md)

### 📧 E-Mail- und Posteingangs-Triage
Prototyp für zentrale Postfächer: Eine KI klassifiziert eingehende Mails nach
Thema und Dringlichkeit, leitet sie an die zuständige Abteilung weiter und erstellt
einen Antwortentwurf auf Deutsch. Abteilungen und Schlüsselwörter liegen in einer
YAML-Konfiguration, damit Fachbereiche sie ohne Code ändern können.

**Status:** Konzept und n8n-Workflow dokumentiert, **noch nicht mit echten
Postfächern betrieben**. Kennzahlen im Repository sind Zielwerte, keine Messungen.

`n8n` · `OpenAI API` · `IMAP` · `Slack` · `YAML-Konfiguration` · `GitHub Actions`

[Zum Repository](https://github.com/maksschmidt86-spec/Intelligente-E-Mail--und-Posteingangs-Triage) · [Fallstudie](https://github.com/maksschmidt86-spec/Intelligente-E-Mail--und-Posteingangs-Triage/blob/main/docs/CASE_STUDY.md)

### 🗒️ Meeting-Assistent mit belegten Aufgaben
Ein Assistent, der Meeting-Transkripte in ein Protokoll mit Entscheidungen und
Aufgaben verwandelt. Jede Aufgabe trägt Zeitstempel und wörtliches Zitat; unklare
Zuständigkeit, abgeschwächte oder verneinte Aussagen landen auf einer Prüfliste
statt bei einer Person. Die Jira-Nutzlasten (Asana und Trello als Adapter) werden
im Trockenlauf gebaut, nicht ungefragt angelegt.

**Status:** Extraktion, Fristen, Protokoll und Tracker-Nutzlasten mit **79
automatisierten Tests** abgesichert, CI grün. Die Transkription (Audio → Text)
ist nicht gebaut, echte Meetings sind nicht gemessen, der n8n-Workflow ist nicht
ausgeführt.

`Python` · `pytest` · `Flask` · `n8n` · `Jira API` · `YAML-Konfiguration` · `GitHub Actions`

[Zum Repository](https://github.com/maksschmidt86-spec/meeting-assistent) · [Prozessaufnahme](https://github.com/maksschmidt86-spec/meeting-assistent/blob/main/docs/PROZESS.md)

### 🎯 Lead-Qualifizierung mit CRM-Anreicherung
Neue Anfragen aus Formular oder Mail werden regelbasiert bewertet (Angebot,
Budget, Dringlichkeit, Volumen, Entscheider), aus einem lokalen
Firmenverzeichnis angereichert und als fertige HubSpot- oder
Pipedrive-Nutzlast gebaut. Bewerbungen und Newsletter werden disqualifiziert,
Dubletten erkannt, fehlende Daten ausgewiesen statt geraten. Der Vertrieb
bekommt Score, Gründe und nächsten Schritt — geschrieben wird nichts.

**Status:** Bewertung, Anreicherung, Dublettenprüfung und CRM-Nutzlasten mit
**88 automatisierten Tests** abgesichert, CI grün. Echte CRM-Aufrufe, echte
Leads und der n8n-Workflow sind nicht getestet; das Firmenverzeichnis ist
fiktiv.

`Python` · `pytest` · `Flask` · `n8n` · `HubSpot API` · `YAML-Konfiguration` · `GitHub Actions`

[Zum Repository](https://github.com/maksschmidt86-spec/lead-qualifizierung) · [Prozessaufnahme](https://github.com/maksschmidt86-spec/lead-qualifizierung/blob/main/docs/PROZESS.md)

## Weitere Projekte

| Projekt | Worum es geht | Technik |
|---|---|---|
| [Python in 30 Tagen](https://github.com/maksschmidt86-spec/python-fuer-anfaenger-in-30-tagen) | Selbstlernkurs mit 30 lauffähigen Programmen, Tests und Spickzettel | Python, pytest, MIT-Lizenz |
| [Todo-App](https://github.com/maksschmidt86-spec/todo-app) | Webanwendung mit Datenbank, Templates und Logging | Flask, SQLAlchemy |
| [MoviWebApp](https://github.com/maksschmidt86-spec/MoviWebApp) | Filmverwaltung mit externer API | Flask, OMDb-API |

## Werkzeuge

`Python` · `n8n` · `OpenAI API` · `Flask` · `SQLAlchemy` · `pytest` · `Git` · `Docker` · `YAML` · `Jira API` · `HubSpot API`

## Kontakt

E-Mail: [maks.schmidt86@gmail.com](mailto:maks.schmidt86@gmail.com)
