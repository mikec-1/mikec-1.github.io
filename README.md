# Tutor Cole - Webshop (Daten und Informatikrecht)

Statischer Webshop für ein fiktives Software-Start-up im Rahmen der LVA Daten und Informatikrecht an der TU Wien.

## Aufgabe 0: Vorbereitung & Konzept

### Unternehmen
* **Unternehmensname:** Tutor Cole GmbH (fiktives Studierenden-Start-up)
* **Standort:** Favoritenstraße 12, 1040 Wien, Österreich
* **Teamgröße:** 3 Mitarbeiter (Entwicklung, Inhalte/Aufgaben, Design & Rechtliches)

### Produkt & Funktionen
**Tutor Cole** ist eine Lern- und Prüfungsvorbereitungs-Software für Mathematik, Informatik und Physik:
* Schritt-für-Schritt-Übungen, bei denen komplexe Themen verständlich aufbereitet und mit kurzen Hinweisen erklärt werden
* Fortschritts-Tracker, um beim Lernen den Überblick über fertige Themen zu behalten
* Prüfungsmodus mit Zeitlimit zum Üben für Matura oder Uniklausuren
* Läuft nach dem Download komplett offline am eigenen Rechner
* Zusätzliche E-Books und Datensätze (z. B. Beispiel-Aufgaben sowie Testdaten für Algorithmen und Statistik)

### Zielgruppe
* Schüler in der Oberstufe (Vorbereitung auf die Zentralmatura in Mathe, Informatik und Physik)
* Studierende in technischen oder naturwissenschaftlichen Bachelorstudien, vor allem am Studienanfang

### Geschäftsmodell (Freemium + Einmalverkauf)
1. **Tutor Cole Studio (Desktop-App):**
   * *Gratis-Version:* Grundfunktionen, ein Set an Übungsmodulen und der lokale Fortschritts-Tracker.
   * *Pro-Abo (€ 9,90 pro Monat):* Alle Aufgabenpools, Prüfungsmodus und laufende neue Beispiele.
2. **Prüfungs-Paket: Mathe & Informatik (E-Book + Übungsdatensatz):**
   * *Einmalkauf (€ 19,90):* PDF-Skriptum mit Lösungen und fertigen Datensätzen für Tutor Cole Studio.

## Seiten

* `index.html` - Startseite & Webshop
* `about.html` - Über uns, 3 Markenformen (Nizza-Klassen) & Mediennachweise
* `lizenzen.html` - Lizenzbedingungen (EULA) & Haftung
* `datenschutz.html` - Datenschutzerklärung (DSGVO)
* `kontakt.html` - Kontaktformular & Impressum (§ 24 Mediengesetz)
* `barrierefreiheit.html` - Barrierefreiheitserklärung (WCAG 2.2 AA)

## Technik

* Reines HTML5, CSS3 (`css/style.css`) und ein kleines Inline-Script für das gemockte Kontaktformular
* Kein Backend, Bestellungen, Downloads und Formulare sind lokal gemockt
* Hosting über GitHub Pages mit relativen Pfaden
