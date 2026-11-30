# Kundenanfrage Triage (n8n + Gemini)
 
Ein n8n-Workflow, der eingehende Kundenanfragen mit einem LLM klassifiziert, strukturierte Daten extrahiert und unklare Fälle zur manuellen Prüfung markiert. Self-hosted mit n8n 2.x via Docker.
 
## Ablauf
 
```
Webhook (POST) → Information Extractor (Google Gemini) → If → Respond to Webhook
                                                          ├─ true  → status: ok
                                                          └─ false → status: needs_review
```
 
- **Extraktion:** `kategorie` (Registrierung, Mengenmeldung, Rechnung, Sonstiges), `firma`, `land`, `frist`
- **Routing:** eindeutige Anfragen → `ok`; Kategorie „Sonstiges“ oder keine Firma erkannt → `needs_review` (Human-in-the-Loop)
- **Fehlerbehandlung:** separater Workflow mit Error Trigger. Er liefert Workflow-Name, Fehlermeldung und einen Link zur fehlgeschlagenen Execution.
## Dateien
 
| Datei | Inhalt |
|---|---|
| `Kundenanfrage Triage.json` | Haupt-Workflow |
| `Error handler.json` | Error-Workflow |
 
## Setup
 
```bash
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```
 
1. Beide JSON-Dateien importieren (neuer Workflow → **…** → **Import from File**).
2. Gemini-Credential anlegen (API-Key aus Google AI Studio) und im Gemini-Node auswählen.
3. **Error handler** publishen. Ab n8n 2.x müssen Error-Workflows published sein.
4. In **Kundenanfrage Triage**: **…** → **Settings** → **Error Workflow** → „Error handler“, danach publishen.
## Test
 
```bash
# Eindeutige Anfrage → ok
curl -X POST http://localhost:5678/webhook/kundenanfrage \
  -H "Content-Type: application/json" \
  -d '{"subject":"Rechnung 4711","text":"Guten Tag, die Rechnung für Frankreich stimmt nicht, bitte prüfen. Beispiel AG"}'
# {"status":"ok","daten":{"kategorie":"Rechnung","firma":"Beispiel AG","land":"Frankreich","frist":""}}
 
# Unklare Anfrage → needs_review
curl -X POST http://localhost:5678/webhook/kundenanfrage \
  -H "Content-Type: application/json" \
  -d '{"subject":"Frage","text":"Hallo, wie sind eigentlich eure Öffnungszeiten? Gruß Max"}'
# {"status":"needs_review", ...}
```
 
Mit `/webhook-test/...` statt `/webhook/...` läuft der Aufruf einmalig im Editor, nachdem man dort auf **Execute** geklickt hat.
 
## Hinweise
 
- Getestet nur mit erfundenen Daten.
- Credentials sind nicht im Export enthalten. n8n speichert nur eine Referenz auf die Credential.
## Mögliche Erweiterungen
 
- E-Mail-Trigger (IMAP/Outlook) statt Webhook
- Benachrichtigung per Teams oder Mail im Error-Workflow
- **Retry On Fail** am LLM-Node gegen kurze API-Ausfälle
- Ergebnisse direkt in CRM oder DMS ablegen und `needs_review`-Fälle als Aufgabe anlegen
 
