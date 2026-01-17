# NurseMatch – Product Requirements Document (PRD)

> **Version:** 1.0.0  
> **Letzte Aktualisierung:** 2026-01-17  
> **Status:** 🟢 Active Development  
> **Single Source of Truth** für das gesamte Entwicklungsteam

---

## Inhaltsverzeichnis

1. [Vision & Mission](#1-vision--mission)
2. [Problem Statement](#2-problem-statement)
3. [Core Value Proposition](#3-core-value-proposition)
4. [Zielgruppen & Personas](#4-zielgruppen--personas)
5. [User Journeys](#5-user-journeys)
6. [Feature Specifications](#6-feature-specifications)
7. [Datenmodell](#7-datenmodell)
8. [Monetarisierung](#8-monetarisierung)
9. [Sicherheit & Verifizierung](#9-sicherheit--verifizierung)
10. [MVP Scope](#10-mvp-scope)
11. [Governance & Contribution Rules](#11-governance--contribution-rules)
12. [Changelog](#12-changelog)

---

## 1. Vision & Mission

### Vision
**"Sympathie schafft Vertrauen – der erste echte freie Markt für Pflegekräfte."**

NurseMatch revolutioniert die Art, wie Menschen Pflegekräfte finden und wie Pflegekräfte ihre Dienste anbieten. Statt anonymer Institutionen setzen wir auf echte menschliche Sympathie als Basis für eine erfolgreiche Zusammenarbeit.

### Mission
Wir verbinden freiberufliche Pflegekräfte mit Menschen, die Pflege benötigen – basierend auf gegenseitiger Sympathie, Transparenz und Vertrauen. Durch ein Tinder-ähnliches Matching-System ermöglichen wir beiden Seiten, schnell und intuitiv die richtige Person zu finden.

### Langfristige Vision
- **Phase 1:** Österreichischer Markt (D-A-CH Region)
- **Phase 2:** Deutschsprachiger Raum
- **Phase 3:** Internationaler Markt (UK, USA – Registered Nurses)
- **Future:** Integration von Robotik-Pflege (Atlas-ähnliche Working Robots)

---

## 2. Problem Statement

### Für Pflegekräfte
- ❌ Keine Kontrolle über Klienten ("Dreckige Häuser, Leute, die man nicht mag")
- ❌ Unvorhersehbare Arbeitsbedingungen ("Katze leckt offene Wunden")
- ❌ Unterbezahlung durch institutionelle Vermittlung
- ❌ Fehlende Möglichkeit, eigene Preise zu setzen

### Für Pflegesuchende
- ❌ Anonyme Institutionen ohne persönlichen Bezug
- ❌ Ständig wechselndes Personal ("Nächste Woche kommt ein anderer")
- ❌ Keine Sympathie-Auswahl möglich
- ❌ Lange Wartezeiten auf Pflegeplätze
- ❌ System am Limit – zu wenig Personal

### Systemisches Problem
> "Das Gesundheitssystem ist total am Limit. Unsere App macht das System ein Stück weit besser, indem wir einen echten freien Markt für Pflegekräfte schaffen."

---

## 3. Core Value Proposition

### Für Pflegekräfte
> "Finde Klienten, die dir sympathisch sind – und verdiene, was du wert bist."

- ✅ Eigene Preise festlegen (€65 – €200/Stunde)
- ✅ Nur mit sympathischen Menschen arbeiten
- ✅ Professionelles Profil aufbauen (LinkedIn-ähnliche Profilschärfe)
- ✅ Sternebewertung zeigt Qualität

### Für Pflegesuchende
> "Finde eine Pflegekraft, der du vertraust – bevor sie ins Haus kommt."

- ✅ Gesicht sehen vor dem ersten Kontakt
- ✅ Sympathie-basierte Auswahl
- ✅ Transparente Preise
- ✅ Verifizierte Fachkräfte
- ✅ Konsistente Betreuung (immer dieselbe Person)

---

## 4. Zielgruppen & Personas

### Persona 1: Die Pflegekraft 👨‍⚕️
**"Fabian – Der ambitionierte Diplom-Krankenpfleger"**

| Attribut | Details |
|----------|---------|
| **Alter** | 28-45 Jahre |
| **Rolle** | DGKP, PFA, PA (Gesundheitsberufe-Register) |
| **Motivation** | Höheres Einkommen, bessere Arbeitsbedingungen |
| **Preisrange** | €65 – €200 pro Stunde |
| **Tech-Affinität** | Mittel bis Hoch |
| **Schmerzpunkte** | Unprofessionelle Klienten, zu niedrige Vergütung, keine Kontrolle |

**Zitat:** *"Ich will nicht mehr in jedes Haus gehen müssen. Ich will mit Menschen arbeiten, die zu mir passen."*

### Persona 2: Der pflegende Angehörige 👨‍👩‍👧
**"Sarah – Die besorgte Tochter"**

| Attribut | Details |
|----------|---------|
| **Alter** | 35-55 Jahre |
| **Rolle** | Sucht Pflege für Eltern/Großeltern |
| **Motivation** | Vertrauenswürdige, sympathische Pflegekraft finden |
| **Budget** | €80 – €150 pro Stunde |
| **Tech-Affinität** | Mittel |
| **Schmerzpunkte** | Angst vor Fremden im Haus, wechselndes Personal |

**Zitat:** *"Mama soll jemanden haben, dem sie vertrauen kann. Nicht ständig ein neues Gesicht."*

### Persona 3: Der Pflegebedürftige (indirekt) 👴
**"Hilde – Die bettlägerige Großmutter"**

| Attribut | Details |
|----------|---------|
| **Alter** | 70+ Jahre |
| **Rolle** | Empfänger der Pflege |
| **Nutzung** | Passiv – Angehörige zeigen Profile ("Gefällt dir der?") |
| **Bedürfnisse** | Sympathie, Vertrauen, Kontinuität |
| **Tech-Affinität** | Niedrig ("Tatzt mit dem Finger auf Bilder") |

**Wichtig:** Die Pflegebedürftigen sind NICHT die primären App-Nutzer. Die App richtet sich an die Angehörigen, die dann gemeinsam mit dem Pflegebedürftigen entscheiden.

### Persona 4: Der Premium-Klient 💎
**"Festspiele-Gäste und High-Net-Worth Individuals"**

| Attribut | Details |
|----------|---------|
| **Profil** | Wohlhabend, hohe Ansprüche, sucht Premium-Service |
| **Budget** | €150 – €200+ pro Stunde |
| **Erwartung** | "Kittelpflege" – Professionelle im Anzug |
| **Verifikation** | Maximale Sicherheit, vollständige KYC |

### Persona 5: Der Superadmin 🔐
**"Der Plattform-Architekt"**

| Attribut | Details |
|----------|---------|
| **Rolle** | Geschäftsführer / CTO / Gründer |
| **Zugriff** | Vollständiger Systemzugriff |
| **Verantwortung** | Plattform-Konfiguration, User-Management, Finanzen, Datenanalyse |
| **Typisches Profil** | Fabian (Gründer), Entwicklungsteam-Lead |
| **Kritische Aufgaben** | KYC-Verifizierung freigeben, Disputes lösen, Auszahlungen autorisieren |

**Zitat:** *"Ich muss jederzeit den Überblick über die Plattform haben und bei kritischen Fällen sofort eingreifen können."*

### Persona 6: Der Moderator 🛡️
**"Der Community-Wächter"**

| Attribut | Details |
|----------|---------|
| **Rolle** | Content-Moderation, Support, Qualitätssicherung |
| **Zugriff** | Eingeschränkt auf Moderation-Tools |
| **Verantwortung** | Profil-Prüfung, Beschwerden, Chat-Überwachung, Fake-Erkennung |
| **Typisches Profil** | Teilzeit-Mitarbeiter, Community Manager |
| **Kritische Aufgaben** | Unangemessene Inhalte entfernen, User warnen/sperren, Verifizierungen prüfen |

**Zitat:** *"Ich sorge dafür, dass die Community sicher und professionell bleibt."*

---

## 5. User Journeys

### 5.1 Journey: Pflegekraft (Caregiver)

#### Phase 1: Onboarding (Erster Kontakt)

```
[Landingpage besuchen]
         ↓
[App Download / Web-App öffnen]
         ↓
[Registrierung starten]
    ├── Google Sign-In (bevorzugt)
    ├── Apple Sign-In
    └── Email + Passwort
         ↓
[Rolle auswählen: "Ich biete Pflege an"]
         ↓
[Profil erstellen]
    ├── Profilbild hochladen (WICHTIG: sympathisches Gesicht)
    ├── Name eingeben (Vorname oder Vor+Nachname)
    ├── Berufsbezeichnung wählen
    │   ├── DGKP (Diplomierte Gesundheits- und Krankenpflegeperson)
    │   ├── PFA (Pflegefachassistent)
    │   ├── PA (Pflegeassistent)
    │   └── Freitext für Zusätze
    ├── Bio schreiben (max. 200-300 Zeichen)
    │   └── KEINE Preise in Bio erlaubt!
    ├── Stundensatz festlegen (€/Stunde) – PFLICHTFELD
    ├── Spezialisierungen/Tags wählen
    │   ├── Wundmanagement
    │   ├── Demenz
    │   ├── Tracheostoma
    │   ├── Intensivpflege
    │   └── etc.
    └── Standort (optional, Radius-Einstellung)
         ↓
[Profil speichern → Swipe-Deck freigeschaltet]
```

#### Phase 2: Discovery (Klienten finden)

```
[Swipe-Deck öffnen]
         ↓
[Karten sehen: Nur Profilbilder von Suchenden]
    ├── Bild (Angehöriger oder Pflegebedürftiger)
    ├── Name
    ├── Sternebewertung ⭐⭐⭐⭐⭐
    └── Kurzbeschreibung (nicht Budget!)
         ↓
[Interaktion mit Karte]
    ├── SWIPE LINKS → Kein Interesse → Nächste Karte
    ├── SWIPE RECHTS → Like → Speichern
    └── TAP/HOCHZIEHEN → Details ansehen
              ↓
         [Rückseite der Karte]
             ├── Bio (ausführlicher)
             ├── Budget/Stundensatz (z.B. "€100/h")
             ├── Bedarf (z.B. "Mo-Fr, 08:00-16:00")
             ├── Tags/Bedürfnisse (z.B. "Bettlägerigkeit, Demenz")
             └── Verifizierungs-Badge (KYC Status)
         ↓
[Entscheidung: Like oder Pass]
```

#### Phase 3: Match & Connect

```
[Beidseitiger Like]
         ↓
[🎉 MATCH-Animation]
    └── "Gratulation! Ihr seid daran interessiert, miteinander zu arbeiten!"
         ↓
[Chat wird freigeschaltet]
         ↓
[Erste Nachricht senden]
    └── Beispiel: "Hallo! Ich habe gesehen, dass Sie jemanden für Ihre Oma suchen..."
         ↓
[Verhandlung (außerhalb der App)]
    ├── Preisverhandlung
    ├── Terminabsprache
    └── Betreuungsvertrag (eigene Dokumente)
```

#### Phase 4: Post-Zusammenarbeit

```
[Zusammenarbeit abgeschlossen]
         ↓
[Bewertung abgeben]
    └── 1-5 Sterne (KEINE Kommentare!)
         ↓
[Profil-Stats aktualisiert]
    └── Durchschnittsbewertung + Anzahl Jobs
```

---

### 5.2 Journey: Pflegesuchender (Client/Angehöriger)

#### Phase 1: Onboarding

```
[Landingpage besuchen]
    └── Wertversprechen: "Finde die perfekte Pflegekraft für deine Familie"
         ↓
[Registrierung]
    ├── Google Sign-In (bevorzugt)
    ├── Apple Sign-In
    └── Email + Passwort
         ↓
[Rolle auswählen: "Ich suche Pflege"]
         ↓
[Profil erstellen]
    ├── Profilbild (des Angehörigen oder Pflegebedürftigen)
    ├── Name
    ├── Bio (max. 200-300 Zeichen)
    │   └── "Suche für meine Oma eine liebevolle Betreuung..."
    ├── Budget/Stundensatz (€/Stunde) – PFLICHTFELD
    ├── Bedarf/Schedule
    │   ├── Tage (Mo, Di, Mi...)
    │   ├── Uhrzeiten (von-bis)
    │   └── Regelmäßigkeit
    └── Pflegebedürfnisse (Tags)
         ├── Grundpflege
         ├── Medikamentengabe
         ├── Mobilisation
         └── etc.
         ↓
[Profil speichern → Swipe-Deck freigeschaltet]
```

#### Phase 2: Discovery (Pflegekraft finden)

```
[Swipe-Deck öffnen]
         ↓
[Karten sehen: Pflegekräfte]
    ├── Profilbild (sympathisches Gesicht!)
    ├── Name + Alter (optional)
    ├── Berufsbezeichnung (DGKP, PFA, PA)
    └── Sternebewertung ⭐⭐⭐⭐⭐ (Anzahl Bewertungen)
         ↓
[Erste Entscheidung in 3 Sekunden]
    └── "Ist mir die Person sympathisch?"
         ↓
[TAP für Details]
    └── [Rückseite der Karte]
        ├── Bio
        ├── Stundensatz (z.B. "€150/h")
        ├── Spezialisierungen
        ├── Verifizierungs-Badges
        │   ├── 🟢 Gesundheitsberufe-Register
        │   ├── 🟡 KYC verifiziert
        │   └── 🔵 Strafregister-Auszug
        └── Verfügbarkeit
         ↓
[Swipe-Entscheidung]
    ├── LINKS → Nein
    └── RECHTS → Like
```

#### Phase 3: Match & Gemeinsame Entscheidung

```
[Match erhalten]
         ↓
[Pflegebedürftigen einbeziehen]
    └── "Schau mal Oma, gefällt dir die?" 
        └── [Profil zeigen auf dem Handy]
         ↓
[Chat starten]
         ↓
[Erstes Kennenlerngespräch vereinbaren]
```

#### Phase 4: Bewertung

```
[Nach Zusammenarbeit]
         ↓
[Sterne vergeben (1-5)]
    └── NUR wenn: Verifiziert + Zahlend
         ↓
[Bewertung wird gespeichert]
```

---

### 5.3 Journey: Premium-Verifizierung

```
[Basis-Profil existiert]
         ↓
[Upgrade auf Silber]
    ├── Gesundheitsberufe-Register Nachweis hochladen
    │   └── Berufsregisterausweis-Foto
    └── Preis: ~€5/Monat oder €49/Jahr
         ↓
[Upgrade auf Gold]
    ├── Diplom/Uniabschluss hochladen
    ├── KYC-Prozess (Reisepass + Video-Verifikation)
    │   └── Hologramm-Check durch externen Dienst
    └── Preis: Höher als Silber
         ↓
[Upgrade auf Platin]
    ├── Polizeilicher Leumund (spezieller Pflegekraft-Auszug)
    │   └── Nur bei LPD erhältlich
    └── Preis: Premium
```

---

### 5.4 Journey: Safety-Flow (für Pflegekräfte)

```
[Match mit unverifizertem Klienten]
         ↓
[⚠️ Warnung anzeigen]
    └── "Dieser Nutzer hat KEINE KYC-Verifizierung. 
         Sie tragen das volle Risiko."
         ↓
[Entscheidung]
    ├── Ablehnen → Match aufheben
    └── Akzeptieren → Risiko selbst tragen
         ↓
[Im Notfall]
    └── "Bei Problemen stellen wir auf Anfrage 
         alle verfügbaren Daten der Polizei zur Verfügung."
```

---

### 5.5 Journey: Superadmin (Plattform-Management)

#### Phase 1: Dashboard & Übersicht

```
[Admin-Login (separate Authentifizierung)]
    └── 2FA erforderlich (Authenticator App)
         ↓
[Admin Dashboard]
    ├── 📊 Key Metrics
    │   ├── Aktive User (heute/Woche/Monat)
    │   ├── Neue Registrierungen
    │   ├── Matches (gesamt/heute)
    │   ├── Revenue (MRR/ARR)
    │   └── Churn Rate
    ├── 🚨 Alerts
    │   ├── Offene KYC-Verifizierungen
    │   ├── Gemeldete User
    │   ├── Ausstehende Disputes
    │   └── System-Fehler
    └── 📈 Quick Actions
         ├── "Alle User anzeigen"
         ├── "KYC-Queue öffnen"
         └── "Reports ansehen"
```

#### Phase 2: User-Management

```
[User-Suche]
    ├── Nach Name
    ├── Nach Email
    ├── Nach User-ID
    └── Nach Status (aktiv/gesperrt/pending)
         ↓
[User-Profil öffnen]
    ├── 👤 Profilinformationen
    │   ├── Alle Felder anzeigen
    │   ├── Registrierungsdatum
    │   ├── Letzte Aktivität
    │   └── Rolle (Caregiver/Client)
    ├── 📜 Aktivitätslog
    │   ├── Login-Historie
    │   ├── Swipe-Statistik
    │   ├── Matches
    │   └── Bewertungen (gegeben/erhalten)
    ├── 💳 Zahlungshistorie
    │   ├── Subscription-Status
    │   ├── Zahlungen
    │   └── Rechnungen
    └── 🔐 Verifizierungs-Status
         ├── KYC-Dokumente anzeigen
         ├── Badge-Status
         └── Manuelle Überprüfung
         ↓
[Admin-Aktionen]
    ├── ✏️ Profil bearbeiten
    ├── 🔒 Account sperren (temporär/permanent)
    ├── 🗑️ Account löschen (DSGVO)
    ├── ✅ KYC manuell genehmigen
    ├── ❌ KYC ablehnen (mit Grund)
    ├── 💰 Subscription anpassen
    └── 📧 User kontaktieren
```

#### Phase 3: KYC-Verifizierung

```
[KYC-Queue öffnen]
         ↓
[Liste: Ausstehende Verifizierungen]
    ├── Sortiert nach: Älteste zuerst
    ├── Filter: Tier (Silber/Gold/Platin)
    └── Anzeige: Name, Rolle, eingereicht am
         ↓
[Einzelne Verifizierung prüfen]
    ├── 📄 Hochgeladene Dokumente
    │   ├── Gesundheitsberufe-Ausweis (Silber)
    │   ├── Diplom/Zeugnis (Gold)
    │   ├── Reisepass + Selfie (Gold)
    │   └── Strafregisterauszug (Platin)
    ├── 🔍 Automatische Checks (falls vorhanden)
    │   ├── Dokumenten-Echtheit
    │   ├── Gesichtserkennung
    │   └── GBR-Datenbank-Abgleich
    └── 📝 Notizen von Moderatoren
         ↓
[Entscheidung]
    ├── ✅ Genehmigen
    │   └── Badge wird automatisch aktiviert
    │   └── User erhält Benachrichtigung
    ├── ❌ Ablehnen
    │   ├── Grund auswählen (Dropdown)
    │   │   ├── "Dokument unleserlich"
    │   │   ├── "Dokument abgelaufen"
    │   │   ├── "Gesicht nicht erkennbar"
    │   │   └── "Verdacht auf Fälschung"
    │   └── User erhält Benachrichtigung + Anleitung
    └── ⏸️ Zurückstellen
         └── Notiz für spätere Prüfung
```

#### Phase 4: Dispute-Management

```
[Disputes-Queue öffnen]
         ↓
[Liste: Offene Disputes]
    ├── Typ: Bezahlung, Verhalten, Qualität, Sonstiges
    ├── Priorität: Hoch/Mittel/Niedrig
    └── Status: Offen, In Bearbeitung, Gelöst
         ↓
[Dispute öffnen]
    ├── 👥 Beteiligte Parteien
    │   ├── User A (Beschwerdeführer)
    │   └── User B (Beschwerdegegner)
    ├── 📝 Beschwerde-Details
    │   ├── Beschreibung
    │   ├── Hochgeladene Beweise
    │   └── Zeitpunkt
    ├── 💬 Chat-Verlauf (falls relevant)
    │   └── Admin kann gesamten Chat einsehen
    └── 📜 Historie beider User
         ↓
[Dispute bearbeiten]
    ├── Beide Parteien kontaktieren
    ├── Zusätzliche Informationen anfordern
    ├── Interne Notizen hinzufügen
    └── Eskalieren an Superadmin
         ↓
[Dispute lösen]
    ├── ✅ Zugunsten User A
    ├── ✅ Zugunsten User B
    ├── ⚖️ Kompromiss
    └── ❌ Abgelehnt (unbegründet)
         ↓
[Konsequenzen]
    ├── Warnung aussprechen
    ├── Account temporär sperren
    ├── Account permanent sperren
    └── Keine Aktion
```

#### Phase 5: Analytics & Reporting

```
[Analytics Dashboard]
    ├── 📊 User-Metriken
    │   ├── Registrierungen (Trend)
    │   ├── Aktive User (DAU/WAU/MAU)
    │   ├── Retention-Kurve
    │   └── Churn-Analyse
    ├── 💕 Matching-Metriken
    │   ├── Swipes pro Tag
    │   ├── Match-Rate
    │   ├── Chat-Aktivierung nach Match
    │   └── "Erfolgreiche Zusammenarbeit" Rate
    ├── 💰 Revenue-Metriken
    │   ├── MRR/ARR
    │   ├── ARPU (Average Revenue Per User)
    │   ├── Conversion Free → Paid
    │   └── Tier-Verteilung
    └── 🔐 Sicherheits-Metriken
         ├── KYC-Durchlaufzeit
         ├── Gemeldete Profile
         └── Gesperrte Accounts
         ↓
[Export-Optionen]
    ├── CSV Export
    ├── PDF Report generieren
    └── Automatischer Wochen-Report (Email)
```

#### Phase 6: System-Konfiguration

```
[Einstellungen]
    ├── 🔧 Plattform-Einstellungen
    │   ├── Matching-Algorithmus Parameter
    │   ├── Swipe-Limits (an/aus, Anzahl)
    │   ├── Bio-Zeichenlimit
    │   └── Preis-Range Filter
    ├── 💳 Zahlungs-Einstellungen
    │   ├── Stripe-Konfiguration
    │   ├── Preise für Tiers
    │   └── Währungseinstellungen
    ├── 📧 Email-Templates
    │   ├── Willkommen
    │   ├── Match-Benachrichtigung
    │   ├── KYC-Status
    │   └── Warnungen
    └── 🛡️ Sicherheits-Einstellungen
         ├── 2FA-Pflicht für Admins
         ├── Session-Timeout
         └── IP-Whitelist
```

---

### 5.6 Journey: Moderator (Content & Community)

#### Phase 1: Moderator-Dashboard

```
[Moderator-Login]
    └── 2FA erforderlich
         ↓
[Moderator Dashboard]
    ├── 📋 Meine Queues
    │   ├── Neue Profile zur Prüfung (X)
    │   ├── Gemeldete Inhalte (X)
    │   ├── KYC-Dokumente zur Vorprüfung (X)
    │   └── Offene Support-Tickets (X)
    ├── 📊 Tages-Statistik
    │   ├── Geprüfte Profile
    │   ├── Gelöste Tickets
    │   └── Durchschnittliche Bearbeitungszeit
    └── 🔔 Neue Zuweisungen
```

#### Phase 2: Profil-Moderation

```
[Neue Profile Queue]
         ↓
[Profil zur Prüfung öffnen]
    ├── 📷 Profilbild
    │   └── Prüfung auf:
    │       ├── Echtes Gesicht (kein Fake/Stock)
    │       ├── Angemessenheit
    │       ├── Keine Kontaktinfos im Bild
    │       └── Qualität (nicht unscharf)
    ├── 📝 Bio-Text
    │   └── Prüfung auf:
    │       ├── Keine Preise in Bio
    │       ├── Keine Kontaktdaten
    │       ├── Keine anstößigen Inhalte
    │       └── Keine Werbung
    └── 🏷️ Berufsbezeichnung
         └── Plausibilitätsprüfung
         ↓
[Entscheidung]
    ├── ✅ Genehmigen
    │   └── Profil wird im Swipe-Deck sichtbar
    ├── ⚠️ Genehmigen mit Hinweis
    │   └── User erhält Verbesserungsvorschläge
    ├── ↩️ Zurückweisen
    │   ├── Grund auswählen
    │   │   ├── "Bild nicht erkennbar"
    │   │   ├── "Unangemessener Inhalt"
    │   │   ├── "Kontaktdaten in Bio"
    │   │   └── "Preise in Bio"
    │   └── User muss Profil bearbeiten
    └── 🚫 Sperren
         └── Bei schwerem Verstoß → Eskalation
```

#### Phase 3: Report-Bearbeitung

```
[Gemeldete Inhalte Queue]
         ↓
[Report öffnen]
    ├── 🚨 Meldung
    │   ├── Melder (anonymisiert)
    │   ├── Gemeldeter User
    │   ├── Grund der Meldung
    │   │   ├── "Fake-Profil"
    │   │   ├── "Unangemessene Nachrichten"
    │   │   ├── "Belästigung"
    │   │   ├── "Spam"
    │   │   └── "Sonstiges"
    │   └── Zusätzliche Beschreibung
    ├── 📋 Kontext
    │   ├── Profil des Gemeldeten
    │   ├── Chat-Verlauf (falls vorhanden)
    │   └── Frühere Meldungen gegen diesen User
    └── 📜 Melde-Historie des Melders
         └── "Cry-Wolf" Check (Falschmeldungen?)
         ↓
[Entscheidung]
    ├── ❌ Meldung abweisen
    │   └── Unbegründet, keine Aktion
    ├── ⚠️ Verwarnung aussprechen
    │   └── User erhält Warnung per Email
    │   └── Zähler erhöhen (3 Warnungen = Sperre)
    ├── 🔒 Temporäre Sperre
    │   ├── 24 Stunden
    │   ├── 7 Tage
    │   └── 30 Tage
    ├── 🚫 Permanente Sperre
    │   └── Nur bei schwerem Verstoß
    │   └── Erfordert Superadmin-Bestätigung
    └── ⬆️ Eskalieren
         └── An Superadmin weiterleiten
```

#### Phase 4: KYC-Vorprüfung

```
[KYC-Vorprüfung Queue]
         ↓
[Dokumente prüfen]
    ├── Dokument vollständig lesbar?
    ├── Dokument nicht abgelaufen?
    ├── Name auf Dokument = Profil-Name?
    └── Augenscheinlich echt?
         ↓
[Weiterleitung]
    ├── ✅ Zur Genehmigung (Superadmin)
    │   └── Mit positivem Vermerk
    ├── ↩️ Zurück an User
    │   └── Neueinreichung erforderlich
    └── 🚨 Verdacht auf Betrug
         └── Eskalation an Superadmin
```

#### Phase 5: Support-Tickets

```
[Support-Queue]
         ↓
[Ticket öffnen]
    ├── 👤 User-Info
    ├── ❓ Anfrage-Typ
    │   ├── "Technisches Problem"
    │   ├── "Account-Hilfe"
    │   ├── "Zahlungsproblem"
    │   └── "Sonstiges"
    └── 📝 Beschreibung
         ↓
[Bearbeitung]
    ├── 💬 Antwort verfassen
    │   └── Templates verwenden
    ├── 🏷️ Status ändern
    │   ├── In Bearbeitung
    │   ├── Wartet auf User
    │   └── Gelöst
    └── ⬆️ Eskalieren
         └── An Superadmin/Tech-Team
```

---

## 6. Feature Specifications

### 6.1 Swipe-Deck (MVP Core)

| Feature | Beschreibung | Priorität |
|---------|--------------|-----------|
| **Profilkarte (Front)** | Bild + Name + Beruf + Sterne | P0 |
| **Profilkarte (Back)** | Bio + Preis + Tags + Badges | P0 |
| **Swipe Links** | Ablehnen | P0 |
| **Swipe Rechts** | Like | P0 |
| **Tap/Hochziehen** | Details anzeigen | P0 |
| **Match-Animation** | Fähnchen + Gratulation | P0 |

### 6.2 Profile

| Feature | Beschreibung | Priorität |
|---------|--------------|-----------|
| **Profilbild** | Upload, Cropping | P0 |
| **Bio** | Max 200-300 Zeichen, serverseitige Validierung | P0 |
| **Preis/Budget** | Pflichtfeld, numerisch | P0 |
| **Tags/Skills** | Dropdown + Mehrfachauswahl | P0 |
| **Preis-in-Bio Check** | Warnung/Moderation bei Preisangaben | P1 |

### 6.3 Matching-Logik

| Regel | Beschreibung |
|-------|--------------|
| **Einseitiger Like** | Wird gespeichert, aber nicht angezeigt |
| **Beidseitiger Like** | → MATCH |
| **Match-Duplikat** | Verhindert (sorted user IDs) |
| **Swipe-Duplikat** | Verhindert (unique constraint) |

### 6.4 Chat (Post-Match)

| Feature | Beschreibung | Priorität |
|---------|--------------|-----------|
| **1:1 Chat** | Nur nach Match | P0 |
| **Text-Nachrichten** | MVP | P0 |
| **Datei-Upload** | Später | P2 |
| **Video-Call** | Später | P3 |

### 6.5 Bewertungssystem

| Regel | Beschreibung |
|-------|--------------|
| **Format** | 1-5 Sterne, KEINE Kommentare |
| **Berechtigung** | Nur verifizierte + zahlende User |
| **Zeitpunkt** | Nach "abgeschlossen"-Flag (später) |
| **Anzeige** | Durchschnitt + Anzahl Bewertungen |

---

## 7. Datenmodell

### Core Entities

```
┌─────────────────────────────────────────────────────────────────┐
│                           users                                 │
├─────────────────────────────────────────────────────────────────┤
│ id (PK)                                                         │
│ auth_id (Firebase Auth UID)                                     │
│ role: 'caregiver' | 'client'                                    │
│ name: string                                                    │
│ photo_url: string                                               │
│ verified: boolean                                               │
│ paid: boolean                                                   │
│ kyc_status: 'none' | 'pending' | 'silver' | 'gold' | 'platinum' │
│ created_at: timestamp                                           │
│ updated_at: timestamp                                           │
└─────────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────┐
│                    profiles_caregiver                         │
├───────────────────────────────────────────────────────────────┤
│ user_id (FK → users.id)                                       │
│ title: 'DGKP' | 'PFA' | 'PA' | string                         │
│ bio: string (max 300)                                         │
│ hourly_rate: number                                           │
│ tags: string[] (e.g., ['Demenz', 'Wundmanagement'])           │
│ location: { lat, lng, radius_km } (optional)                  │
│ health_register_verified: boolean                             │
│ diploma_verified: boolean                                     │
│ criminal_record_verified: boolean                             │
└───────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────┐
│                    profiles_client                            │
├───────────────────────────────────────────────────────────────┤
│ user_id (FK → users.id)                                       │
│ bio: string (max 300)                                         │
│ budget_rate: number                                           │
│ need_schedule: string (e.g., "Mo-Fr, 08:00-16:00")            │
│ tags: string[] (e.g., ['Grundpflege', 'Mobilisation'])        │
│ location: { lat, lng } (optional)                             │
│ residence_verified: boolean (Meldebestätigung)                │
└───────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────┐
│                        swipes                                 │
├───────────────────────────────────────────────────────────────┤
│ id (PK)                                                       │
│ swiper_id (FK → users.id)                                     │
│ target_id (FK → users.id)                                     │
│ direction: 'like' | 'pass'                                    │
│ created_at: timestamp                                         │
│ UNIQUE(swiper_id, target_id)                                  │
└───────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────┐
│                        matches                                │
├───────────────────────────────────────────────────────────────┤
│ id (PK)                                                       │
│ user_a (FK → users.id) — always smaller ID                    │
│ user_b (FK → users.id) — always larger ID                     │
│ created_at: timestamp                                         │
│ UNIQUE(user_a, user_b)                                        │
└───────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────┐
│                        messages                               │
├───────────────────────────────────────────────────────────────┤
│ id (PK)                                                       │
│ match_id (FK → matches.id)                                    │
│ sender_id (FK → users.id)                                     │
│ content: string                                               │
│ created_at: timestamp                                         │
└───────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────┐
│                        ratings                                │
├───────────────────────────────────────────────────────────────┤
│ id (PK)                                                       │
│ rater_id (FK → users.id)                                      │
│ ratee_id (FK → users.id)                                      │
│ match_id (FK → matches.id)                                    │
│ stars: 1-5                                                    │
│ created_at: timestamp                                         │
│ CONSTRAINT: rater must be verified AND paid                   │
└───────────────────────────────────────────────────────────────┘
```

---

## 8. Monetarisierung

### 8.1 Tier-System (Pflegekräfte)

| Tier | Features | Preis (geplant) |
|------|----------|-----------------|
| **Gratis** | Profil, Swipes (unbegrenzt MVP), Chat | €0 |
| **Silber** | Gesundheitsberufe-Register Badge | ~€5/Monat oder €49/Jahr |
| **Gold** | + KYC + Diplom-Nachweis | TBD |
| **Platin** | + Polizeilicher Leumund | TBD |

### 8.2 Tier-System (Klienten)

| Tier | Features | Preis (geplant) |
|------|----------|-----------------|
| **Gratis** | Profil, Swipes, Chat | €0 |
| **Verifiziert** | KYC + Meldebestätigung (Sicherheit für Pfleger) | TBD |

### 8.3 Zukünftige Monetarisierung

- **Premium-Ranking:** Höhere Sichtbarkeit für zahlende Nutzer
- **Swipe-Limits:** Nach Wachstum (wie Tinder)
- **Werbung:** Eingespielte Werbung für zusätzlichen Cashflow
- **Affiliate:** Partnerschaften mit Pflegedokumentation-Unternehmen

### 8.4 Finanzziele

| Meilenstein | Ziel |
|-------------|------|
| Break-Even (für Geschäftsführer) | €10.000 Gewinn/Monat |
| Initial-Investment verfügbar | ~€2.900 USDC |

---

## 9. Sicherheit & Verifizierung

### 9.1 Warum Sicherheit kritisch ist

> "Du gehst in einen sehr intimen und privaten Bereich bei diesen Leuten rein... Die Leute wollen die Sicherheit haben, dass der nicht zu einer Gangsterbande gehört."

> "Keine Frau der Welt kann sich gegen einen starken Mann zur Wehr setzen. Wir müssen sicherstellen, dass eine junge Krankenschwester nicht Opfer einer Menschenschleppergruppe wird."

### 9.2 Verifizierungs-Stufen

#### Für Pflegekräfte

| Stufe | Nachweis | Badge |
|-------|----------|-------|
| **Silber** | Gesundheitsberufe-Register Eintrag | 🟢 |
| **Gold** | + Diplom + KYC (Reisepass + Video) | 🟡 |
| **Platin** | + Polizeilicher Leumund (Pflege-spezifisch) | 🔵 |

#### Für Klienten

| Stufe | Nachweis | Badge |
|-------|----------|-------|
| **Basis** | Email/Google verifiziert | ⚪ |
| **KYC** | Reisepass + Meldebestätigung | 🟢 |

### 9.3 KYC-Prozess (extern)

- Integration eines KYC-Dienstleisters
- Reisepass + Video-Verifikation
- Hologramm-Check
- Kosten: Auf Nutzer umlegen (Teil der Premium-Tiers)

### 9.4 Risikohinweise

```
[Bei unverifizierten Matches]
⚠️ "Diese Person hat keine KYC-Verifizierung. 
    Sie entscheiden selbst, ob Sie das Risiko eingehen möchten."

[Bei Registrierung]
ℹ️ "Wir weisen darauf hin, dass volle Sicherheit nur bei 
    KYC-verifizierten Profilen gewährleistet ist."
```

### 9.5 Kooperation mit Behörden

> "Bei Problemen stellen wir auf Anfrage alle verfügbaren Daten der Polizei zur Verfügung."

---

## 10. MVP Scope

### ✅ Im MVP enthalten

| Feature | Status |
|---------|--------|
| Auth (Google, Email/Password) | 🎯 MVP |
| Profil erstellen (beide Rollen) | 🎯 MVP |
| Swipe-Deck (Front/Back) | 🎯 MVP |
| Like/Dislike + Match-Erkennung | 🎯 MVP |
| Match-Animation | 🎯 MVP |
| Chat (nur nach Match) | 🎯 MVP |
| Sterne-Rating (ohne Kommentare) | 🎯 MVP |

### ❌ NICHT im MVP

| Feature | Phase |
|---------|-------|
| KYC-Integration | Post-MVP |
| Zahlungen/Subscriptions | Post-MVP |
| Swipe-Limits | Nach Wachstum |
| Erweiterte Filter | Post-MVP |
| Video-Call | Später |
| Datei-Upload | Später |
| Matching-Algorithmus (Preis-Range) | Experiment |

### 🧪 Experimentell (A/B Testing)

| Feature | Hypothese |
|---------|-----------|
| Preis-Matching | Zeige nur Matches in Budget-Range |
| Ranking-Algorithmus | Optimale Reihenfolge der Profile |

---

## 11. Governance & Contribution Rules

### 11.1 Dokumentations-Pflicht

> [!IMPORTANT]
> **VOR JEDEM PUSH ZU GITHUB:**
> 1. ✅ `README.md` aktualisieren (Was wurde geändert?)
> 2. ✅ `product_requirements.md` aktualisieren (Wenn sich Features ändern)
> 3. ✅ `roadmap.md` aktualisieren (Wenn Meilensteine erreicht/verschoben)
> 4. ✅ Changelog-Eintrag hinzufügen

### 11.2 Checklistenformat für PRs

```markdown
## PR Checkliste

- [ ] README.md aktualisiert
- [ ] PRD aktualisiert (falls Feature-Änderung)
- [ ] Roadmap aktualisiert (falls Meilenstein betroffen)
- [ ] Changelog-Eintrag hinzugefügt
- [ ] Screenshots/Videos (bei UI-Änderungen)
```

### 11.3 Vision-Änderungen

Bei Änderungen an der Core-Vision (Kapitel 1-3):
1. Team-Besprechung erforderlich
2. Stakeholder-Approval (Fabian)
3. Dokumentation des Entscheidungsprozesses

---

## 12. Changelog

### Version 1.0.1 (2026-01-17)
- ➕ **Superadmin Journey (5.5)** hinzugefügt
  - Dashboard & Übersicht
  - User-Management
  - KYC-Verifizierung
  - Dispute-Management
  - Analytics & Reporting
  - System-Konfiguration
- ➕ **Moderator Journey (5.6)** hinzugefügt
  - Moderator-Dashboard
  - Profil-Moderation
  - Report-Bearbeitung
  - KYC-Vorprüfung
  - Support-Tickets
- ➕ **Persona 5** (Superadmin) und **Persona 6** (Moderator) definiert

### Version 1.0.0 (2026-01-17)
- 🎉 **Initial Release**
- Komplettes PRD erstellt basierend auf Meeting-Transkript
- Alle 4 Personas definiert
- User Journeys für alle Rollen dokumentiert
- Datenmodell spezifiziert
- MVP Scope abgegrenzt
- Governance-Regeln etabliert

---

> **Nächste Aktualisierung:** Bei Änderung von Features, nach jedem Sprint-Review, oder bei Roadmap-Anpassungen.
