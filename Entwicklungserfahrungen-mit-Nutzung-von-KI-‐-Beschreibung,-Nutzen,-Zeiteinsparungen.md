# 🤖 Bericht zur KI-Co-Creation

Gemäß dem Ansatz des "Agile Co-Creation" wurde KI in diesem Projekt nicht nur als Werkzeug, sondern als virtueller Partner im Entwicklungsteam betrachtet. Dieser Bericht dokumentiert, wo, wie und warum KI eingesetzt wurde und bilanziert den Nutzen.

## 📊 Zusammenfassung & Zeiteinsparung
Durch den Einsatz von KI konnte ein Projektumfang realisiert werden, der manuell in 40 Stunden kaum möglich gewesen wäre (insb. Features wie das Manifest-System oder Custom Categories).

*   **Geschätzte manuelle Entwicklungszeit:** ca. 70–80 Stunden
*   **Tatsächliche Zeit mit KI:** 40 Stunden
*   **Effizienzsteigerung:** ca. 40-50%

## 🛠 Eingesetzte Tools & Phasen

### 1. Anforderungsanalyse & Konzept (Backlog)
*   **Tools:** Google Gemini 2.5 Pro, GitHub Copilot
*   **Einsatz:**
    *   Erstellung und Schärfung der **Personas** (Lea & Alex). Die KI half dabei, gegensätzliche Bedürfnisse (Chaos vs. Struktur) herauszuarbeiten.
    *   Formulierung von **User Stories** und Akzeptanzkriterien basierend auf dem Product Vision Board.
*   **Human Decision:** Die Entscheidung, "Alex" als zweite Persona aufzunehmen, um das Feature "Mini-Steps" zu rechtfertigen, war eine menschliche strategische Entscheidung. Die KI lieferte lediglich die Textbausteine.

### 2. Design & Architektur
*   **Tools:** Lovable (für UI-Ideen), Google Gemini
*   **Einsatz:**
    *   Vorschläge für das **Datenbank-Schema** (Hive Models für Dreams und Manifests).
    *   Diskussion über State Management (Provider vs. Riverpod) – Entscheidung für Provider aufgrund der Einfachheit für das MVP.
*   **Human Decision:** Das visuelle Konzept (Karten-Swipe statt Liste) wurde vom Menschen vorgegeben, da die KI oft zu Standard-Listen-UIs tendierte.

### 3. Implementierung (Coding)
*   **Tools:** GitHub Copilot, Google Gemini
*   **Einsatz:**
    *   **Boilerplate Code:** Erstellung der Hive-Adapter und Models.
    *   **Logik-Generierung:** Der Algorithmus für den "Shuffle" (unter Berücksichtigung des 24h Cooldowns) wurde iterativ mit der KI entwickelt.
    *   **Refactoring:** Umbau der "Manifest"-Logik von einer reinen Checkliste zu einem hybriden System (Checklist + Numeric).
*   **Problembehandlung:** KI war extrem hilfreich bei Flutter-spezifischen Fehlern (z.B. Context-Probleme bei asynchronen Operationen).

### 4. Dokumentation
*   **Tools:** Google Gemini
*   **Einsatz:**
    *   Erstellung von Markdown-Templates für das Wiki.
    *   Formulierung von Release Notes.

## ⚖️ Fazit: Mensch vs. Maschine

| Bereich | KI-Beitrag (Der "Junior Dev") | Menschlicher Beitrag (Der "Lead") |
| :--- | :--- | :--- |
| **Kreativität** | Liefert 10 Varianten für einen Namen oder Features. | Wählt die *eine* Variante aus, die zur Vision passt. |
| **Code** | Schreibt 80% des Standard-Codes (UI, Models). | Korrigiert komplexe Logikfehler und sorgt für UX-Feinschliff. |
| **Struktur** | Formatiert Tickets und Doku perfekt. | Gibt den Takt der Sprints und Inkremente vor. |

**Erkenntnis:** Die KI fungierte als "Multiplikator". Sie ermöglichte es, Features wie *Not Today*, *Manifest* oder *Custom Categories* umzusetzen, die in einem normalen 40h-Zeitfenster oft dem Rotstift zum Opfer fallen ("Nice-to-have").