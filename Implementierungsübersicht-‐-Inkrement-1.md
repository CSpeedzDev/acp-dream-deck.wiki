# 📦 Inkrement 1: Discovery & Prototyping

> **Fokus:** Von der Idee zum validierten Konzept.
> **Ziel:** Validierung der Produktvision, Requirements Engineering und technisches Setup.
> **Haupt-Deliverables:** Product Vision Board 2 & KI-generierter Klick-Prototyp (Lovable).
> **Zeitraum:** Erste 5-10 Stunden.

## ⚙️ Prozess & Setup
In diesem ersten Abschnitt wurde das Fundament für das Projekt gelegt. Der Fokus lag bewusst nicht auf finalem Code, sondern auf der Schärfung der Vision und der Beseitigung von Unsicherheiten.

*   **Initiales Setup:** Einrichtung des GitHub Repositories inklusive Wiki-Struktur.
*   **Vision Refinement:** Brainstorming zur Produktidee und Zielgruppenanalyse.
    *   *Ergebnis:* Fixierung des **Product Vision Board 2** (Fokus auf die gegensätzlichen Personas Lea & Alex).
*   **Requirements:** Ableitung erster User Stories für das Backlog.

## 🎨 Der Klick-Prototyp (Lovable AI)
Anstatt direkt mit der Programmierung zu beginnen, wurde mittels **Lovable AI** ein funktionaler Klickprototyp ("Wegwerf-Prototyp") erstellt.

**Vorteile dieses Vorgehens:**
1.  **Visuelle Validierung:** Das "Look & Feel" (Swipe-Mechanik, Karten-Design) konnte bewertet werden, bevor eine Zeile Dart-Code geschrieben wurde.
2.  **Requirement Check:** Es wurde schnell klar, welche Features für das MVP essenziell sind und welche zu komplex wirken.
3.  **UI/UX Exploration:** Eingabe der Brainstorming-Ergebnisse in KI-gestützte Mockup-Tools zur schnellen Iteration.

## 🏗 Architekturentscheidungen (Tech Stack)
Basierend auf der Analyse und dem Prototyp in Inkrement 1 wurde der technische Stack für die Umsetzung festgelegt:

*   **Framework:** **Flutter** (für effizienten Cross-Platform Support und UI-Flexibilität).
*   **Datenbank:** **Hive** (NoSQL, lokal) für einen strikten Offline-First Ansatz ohne Backend-Abhängigkeit.
*   **State Management:** **Provider** (für einfaches, aber effektives State-Handling im MVP).

## 📝 Erstellte Artefakte
*   **Product Vision Board:** Finalisiert und im Wiki dokumentiert.
*   **Backlog:** User Stories für das MVP sind priorisiert und in GitHub Issues überführt.
*   **Click-Dummy:** Ein UI-Konzept (erstellt mit Lovable), um die Kernmechaniken zu testen.

## ✅ Ergebnis
Am Ende dieses Inkrements stand ein klarer Plan davon, **was** gebaut wird (Umfang) und **für wen** (Personas). Die Unsicherheit ("Was wird überhaupt gebaut?") wurde beseitigt und die Entwicklungsumgebung war startklar.