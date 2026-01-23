# 🏗 Architecture & Tech Stack

> **Status:** ✅ FINAL
> **Version:** 1.0 (MVP Release)
> *Diese Dokumentation beschreibt die tatsächlich implementierte Architektur des "DreamDeck" Projekts nach Abschluss der 40h-Timebox.*

## 📱 Frontend (Mobile App)
Die Anwendung wurde als native Cross-Platform App entwickelt, um eine flüssige Performance (insb. für Swipe-Gesten) auf iOS und Android zu gewährleisten.

*   **Framework:** **Flutter 3.x** 🐦
    *   *Entscheidung:* Ermöglichte die schnelle Umsetzung der komplexen UI-Anforderungen (Swipe-Cards, Animationen) mit einer einzigen Codebase.
    *   *UI-Design:* Implementierung eines "Minimalist Gradient"-Themes (Purple/Pink), optimiert für Stressfreiheit (Persona Alex).
*   **Sprache:** **Dart** 🎯
*   **Navigation:** Custom iOS-Style Navigation mit flüssigen 300ms Transitions.

## 💾 Data Persistence (Offline-First)
Da Datenschutz und Offline-Verfügbarkeit für die Personas (privater Raum für Träume) essenziell waren, wurde auf ein Backend verzichtet.

*   **Database:** **Hive** (NoSQL Key-Value Store) 🐝
    *   *Entscheidung:* Hive wurde **SQLite** vorgezogen, da es Dart-Objekte direkt speichern kann (kein komplexes ORM-Mapping nötig) und extrem performant ist.
    *   *Storage Strategy:*
        *   **Dreams Box:** Speichert die Aspirationen inkl. Metadaten (Snooze-Time, Completion-Status).
        *   **Manifest Box:** Speichert die Fortschritts-Daten (Checklisten/Numerische Werte).
        *   **Settings Box:** Speichert User-Preferences (Dark Mode, Custom Categories).
*   **Sync:** Local Only. Daten verbleiben zu 100% auf dem Endgerät.

## 🧠 State Management & Logic
Um die Business-Logik von der UI zu trennen ("Separation of Concerns"), wurde das **Provider**-Pattern gewählt.

*   **Pattern:** **Provider**
*   **Provider-Struktur:**
    *   `DreamProvider`: Verwaltet CRUD-Operationen für Träume, die Shuffle-Logik und den 24h-Cooldown.
    *   `ManifestProvider`: Steuert die Logik für Checklisten und numerisches Tracking.
    *   `CategoryProvider`: Verwaltet die Standard- und Custom-Kategorien (Farben, Emojis).

## 📂 Project Structure
Die Architektur folgt einer klaren Schichtentrennung:

```text
lib/
├── main.dart                    # App Entry Point & Provider Setup
├── models/                      # Data Models & Hive Adapters
│   ├── dream.dart               # Core Model
│   ├── dream_category.dart      # Enums & Custom Categories
│   └── manifest_item.dart       # Sub-Model für Progress
├── providers/                   # State Management (Business Logic)
│   ├── dream_provider.dart
│   ├── manifest_provider.dart
│   └── category_provider.dart
├── screens/                     # UI Views
│   ├── home_screen.dart         # Main Tab Controller
│   ├── shuffle_screen.dart      # The "Deck" (Swipe Logic)
│   ├── manifest_screen.dart     # Tracking Logic
│   └── ... (Detail, Add, Settings)
├── widgets/                     # Reusable Components
│   └── dream_card.dart          # Die swipebare Karte
└── theme/                       # Design System
    └── app_theme.dart           # Global Styles & Gradients
```text

🛠 Tools & Workflow (Final)
---------------------------

Der Einsatz von KI und modernen Design-Tools war maßgeblich für die Einhaltung der Timebox und die Qualität des MVP.

| Tool            | Verwendungszweck |
|-----------------|------------------|
| **GitHub**      | Version Control, Project Board (Kanban), Wiki (Dokumentation) |
| **Figma**       | Initiales Wireframing für UI-Flows (vor Lovable) |
| **Lovable AI**  | Erstellung des **Klick-Prototypen** (Inkrement 1) und Generierung der Frontend-Specs (Inkrement 2) |
| **IDE**         | VS Code / Android Studio mit Dart/Flutter Plugins |
| **Google Gemini** | "Product Owner Assistant": Formulierung von User Stories, Architekturentscheidungen und Dokumentation |
| **GitHub Copilot** | "Pair Programmer": Boilerplate-Code (Hive Adapters), Refactoring und Bugfixing |

⚠️ Constraints & Future Roadmap
-------------------------------

Folgende Features wurden im Rahmen des 40h-Budgets bewusst als **Out of Scope** definiert, stellen aber potenzielle Erweiterungen dar:

*   **Cloud Sync:** Aktuell rein lokal. Sync über Geräte hinweg wäre der nächste logische Schritt.
    
*   **Push Notifications:** Der "Snooze"-Cooldown wird nur In-App visualisiert. System-Benachrichtigungen ("Dein Traum ist wieder bereit!") wären eine sinnvolle Ergänzung.
    
*   **Social Sharing:** Teilen von erreichten Zielen ("Memories") auf Social Media.
    
*   **Export/Import:** Backup-Funktionalität für die lokalen Daten (JSON/CSV Export).