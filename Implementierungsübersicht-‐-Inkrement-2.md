# 🚀 Inkrement 2: MVP Development (Final Release)

> **Ziel:** Vollständige Implementierung aller Core-Features und der priorisierten "Nice-to-Haves".
> **Status:** ✅ Abgeschlossen (Ready for Review).

## Allgemein
*   **Design:** Die App unterstützt vollständig **Light- und Dark-Mode**. Dabei wird initial die Systemeinstellung verwendet, kann aber über die Einstellungen überschrieben werden.
*   **Persistenz:** Alle Daten werden lokal in einer Hive-Datenbank gespeichert (Offline-First).
*   **Navigation:** Bottom-Navigation-Bar für schnellen Wechsel zwischen den Hauptbereichen (Home/Shuffle, Dreams, Categories, Settings).

## Aspirationen (Träume)
Es gibt einen Listen-Tab ("Dreams"), in dem alle Aspirationen verwaltet werden.

**Aspirationen haben dabei folgende Eigenschaften:**
*   **Titel:** Kurze Bezeichnung des Traums.
*   **Notiz:** Optionale Beschreibung oder Motivation ("Warum will ich das?").
*   **Erster Schritt:** Ein definierbarer Mini-Step (speziell für Persona "Alex"), um die Hürde zu senken.
*   **Kategorie:** Zuordnung zu einer Standard- oder Benutzer-Kategorie.
*   **Status:** Aktiv, Erledigt (Done) oder Zurückgestellt (Snoozed).

**Funktionen:**
*   Aspirationen können über einen "Quick Add"-Button in unter 5 Sekunden erstellt werden.
*   Swipe-Gesten in der Liste erlauben schnelles Löschen oder Bearbeiten.

## Der Shuffle (Home Screen)
Das Herzstück der App. Ein Algorithmus wählt zufällig eine *aktive* Aspiration aus und zeigt sie als Karte an.

**Interaktionen:**
*   **Swipe Links (Snooze):** Die Idee passt gerade nicht.
    *   *Logik:* Der Traum wird für **24 Stunden** gesperrt und taucht nicht mehr im Shuffle auf (Cooldown).
*   **Swipe Rechts (Active/Detail):** Interesse besteht.
    *   *Logik:* Öffnet die Detailansicht mit Optionen zur Umsetzung (z.B. "Manifestieren").

## Manifest System (Fortschritt)
Träume können in "Manifeste" umgewandelt werden, um die Umsetzung messbar zu machen.

**Zwei Tracking-Modi:**
1.  **Checklisten-Modus:** Für Projekte mit Teilschritten (z.B. "Reise planen" -> Flug buchen, Hotel suchen).
2.  **Numerischer Modus:** Für messbare Ziele (z.B. "Buch lesen" -> Seite 15 von 300).

*   Manifeste zeigen einen visuellen Fortschrittsbalken.
*   Bei 100% Abschluss wird eine Animation ("Confetti") ausgelöst und der Traum als "Erledigt" markiert.

## Kategorien & Einstellungen
Benutzer können das System an ihre Bedürfnisse anpassen.

**Kategorien:**
*   Es gibt 5 Standard-Kategorien.
*   Nutzer können **eigene Kategorien** erstellen.
*   Eigenschaften: Name, Farbe und ein individuelles Emoji.

**Snooze-Management ("Not Today"):**
*   Ein separater Screen zeigt alle aktuell gesperrten (gesnoozten) Träume.
*   Ein Countdown zeigt an, wann sie wieder im Shuffle verfügbar sind.
*   Möglichkeit zur sofortigen Reaktivierung (Override).

## UX & Feedback
*   Konsistente "Empty States" (leere Listen) mit motivierenden Texten und Illustrationen.
*   Animierte Rückmeldungen bei Aktionen (Toast-Messages bei Speichern/Löschen).
*   Sicherheitsabfragen vor destruktiven Aktionen (z.B. endgültiges Löschen).