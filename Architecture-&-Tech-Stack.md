# 🏗 Tech Stack & Architecture (Work in Progress)

> **Status:** 🚧 DRAFT / RFC (Request for Comments)
> *Dieser Stack ist der initiale Plan für das 40h-Budget. Änderungen vorbehalten, falls sich während der ersten "Spike"-Phase Blockaden ergeben.*

## 📱 Frontend (Mobile App)
*Ziel: Schnelle Entwicklung, Cross-Platform Fähigkeit, native Performance für Gesten (Swiping).*

*   **Framework:** [Hier entscheiden: z.B. Flutter oder React Native]
    *   *Begründung:* Ermöglicht Entwicklung für iOS/Android mit einer Codebase. Viele vorgefertigte UI-Komponenten (Cards, Buttons).
*   **Sprache:** [Dart (bei Flutter) / TypeScript (bei React Native)]

## 💾 Data Persistence (Local First)
*Ziel: Kein Backend-Aufwand, Datenschutz (Daten bleiben beim User), Offline-First.*

*   **Database:** Local Storage
    *   *Kandidat A:* **Hive** (NoSQL, extrem schnell, speichert Objekte direkt).
    *   *Kandidat B:* **SQLite** (falls komplexe Relationen nötig werden, eher unwahrscheinlich).
    *   *Entscheidung:* Voraussichtlich **Hive** für Performance und Simplicity.
*   **Sync:** Vorerst **kein Cloud-Sync** (Out of Scope für 40h MVP). Daten liegen nur auf dem Gerät.

## 🛠 Tools & Workflow
| Tool | Zweck |
| :--- | :--- |
| **GitHub** | Version Control, Project Board (Kanban), Wiki (Doku). |
| **Figma** | Schnelles Mockup / Wireframing für die UI Flows. |
| **Lovable** | MVP "Prototype", Zieldarstellung Frontend (inkrement 1) & Entwicklungsvorgabe (inkrement 2) |
| **IDE** | VS Code / Android Studio. |
| **AI Support** | GitHub Copilot / ChatGPT für Boilerplate-Code und Refactoring (Effizienzsteigerung). |

## ⚠️ Risiken & Constraints
*   **Zeit:** 40h sind extrem knapp. Fokus liegt strikt auf Frontend-Logik.
*   **Komplexität:** Features wie "Push Notifications" oder "Social Sharing" sind explizit **Out of Scope** für Version 1.0.