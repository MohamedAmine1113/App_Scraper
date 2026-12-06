# App Scraper – React-Frontend für Datenextraktion

Ein Frontend-Projekt zur formularbasierten Anbindung der Apify-API. Die Anwendung führt vom Willkommensbildschirm über die Verbindungsprüfung zur Konfiguration einer Suchanfrage.

## Funktionen

- Mehrstufige Benutzerführung mit React Router.
- Eingabe und Prüfung eines eigenen Apify-API-Tokens.
- Suchformular mit Suchbegriff, Standort und weiteren Parametern.
- Asynchroner API-Aufruf mit `fetch` und Behandlung von Fehlern.
- Verarbeitung der API-Antwort im Frontend; eine vollständige Ergebnisansicht oder ein eigener Backend-Dienst ist nicht nachgewiesen.

## Technologien

| Bereich | Technologie |
|---|---|
| Frontend | React, JavaScript, JSX |
| Styling | Tailwind CSS |
| Routing | React Router DOM |
| Schnittstelle | Apify API, Fetch API |
| Entwicklung | Vite, Oxlint, npm |

## Projektstruktur

| Datei | Aufgabe |
|---|---|
| [src/App.jsx](src/App.jsx) | Definition der Routen |
| [src/pages/Welcom.jsx](src/pages/Welcom.jsx) | Einstieg |
| [src/pages/Connection.jsx](src/pages/Connection.jsx) | Verbindungsprüfung |
| [src/pages/Form.jsx](src/pages/Form.jsx) | Suchformular und API-Aufruf |
| [package.json](package.json) | Abhängigkeiten und Skripte |

## Lokal starten

Voraussetzungen: eine mit der verwendeten Vite-Version kompatible Node.js-Version und npm.

```bash
git clone https://github.com/MohamedAmine1113/App_Scraper.git
cd App_Scraper
npm ci
npm run dev
```

Die lokale Adresse zeigt Vite im Terminal an. Weitere Skripte: `npm run build`, `npm run lint`, `npm run preview`.

## Sicherheit und Weiterentwicklung

Der aktuelle Code speichert den API-Token im Browser-Local-Storage. Für einen Produktivbetrieb sollte die Schnittstelle über ein abgesichertes Backend angesprochen werden; Zugangsdaten dürfen nicht im Repository oder in Screenshots veröffentlicht werden. Externe Datenquellen nur im Rahmen ihrer Nutzungsbedingungen und geltender Datenschutzregeln verwenden.

## Projektstatus

Frontend-Prototyp. Die Dokumentation basiert auf den vorhandenen Quelldateien; Build und Live-API wurden bei dieser Überarbeitung nicht ausgeführt.

## Entwickler

Mohamed Amine Bahmane · [GitHub](https://github.com/MohamedAmine1113)
