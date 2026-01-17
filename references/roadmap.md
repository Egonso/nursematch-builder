# NurseMatch – Roadmap

> **Version:** 1.0.0  
> **Letzte Aktualisierung:** 2026-01-17  
> **Status:** 🟢 Aktiv

---

## Übersicht

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  PHASE 0         PHASE 1          PHASE 2          PHASE 3       VISION    │
│  Foundation      MVP              Platform         Growth        Scale     │
│  ─────────────   ──────────────   ──────────────   ──────────    ───────── │
│  Landingpage     Matching         Auth/Payments    Marketing     DACH      │
│  Waitlist        Profiles         KYC              Partnerships  USA/UK    │
│  Design System   Chat             Subscriptions    Scale         Robotik   │
│                  Ratings                                                   │
│                                                                            │
│  [2-3 Wochen]    [4-6 Wochen]     [4-6 Wochen]     [Ongoing]     [Future]  │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Phase 0: Foundation 🏗️

**Ziel:** Validierung der Marktidee + Team-Setup

**Zeitrahmen:** 2-3 Wochen

| Task | Status | Owner | Notes |
|------|--------|-------|-------|
| WhatsApp-Gruppe erstellen | ✅ Done | Momo | Kommunikations-Hub |
| E-Mail Adresse einrichten | ⬜ Todo | Team | Für Firebase & Services |
| Firebase-Projekt aufsetzen | ⬜ Todo | Dev Team | Authentication ready |
| Landingpage erstellen | ⬜ Todo | Dev Team | Wertversprechen kommunizieren |
| Waitlist-Funktion | ⬜ Todo | Dev Team | Email-Sammlung |
| Design System finalisieren | ✅ Done | Team | Farben, Fonts, Komponenten |
| PRD finalisieren | ✅ Done | Team | Diese Dokumentation |
| Marketing-Budget (€200) | ⬜ Todo | Fabian | Erste Werbetests |
| A/B Test: Feature-Buttons | ⬜ Todo | Team | Welche Features interessieren? |

**Meilenstein:** ✅ Webseite live mit funktionierender Waitlist

---

## Phase 1: MVP (Minimum Viable Product) 🚀

**Ziel:** Kernfunktionalität live – Matching funktioniert

**Zeitrahmen:** 4-6 Wochen nach Phase 0

### Sprint 1: Authentication & Profiles (2 Wochen)

| Task | Status | Owner | Notes |
|------|--------|-------|-------|
| Google Sign-In | ⬜ Todo | Dev | Firebase Auth |
| Email/Password Auth | ⬜ Todo | Dev | Alternative |
| Rollen-Auswahl UI | ⬜ Todo | Dev | Caregiver vs Client |
| Profil-Erstellung (Caregiver) | ⬜ Todo | Dev | Alle Felder |
| Profil-Erstellung (Client) | ⬜ Todo | Dev | Alle Felder |
| Profilbild-Upload | ⬜ Todo | Dev | Firebase Storage |
| Bio-Zeichenlimit (Server) | ⬜ Todo | Dev | Max 300 Zeichen |

**Meilenstein:** ✅ User können sich registrieren und Profile erstellen

### Sprint 2: Swipe-Deck (2 Wochen)

| Task | Status | Owner | Notes |
|------|--------|-------|-------|
| Swipe-Card Komponente | ⬜ Todo | Dev | Front-Design |
| Card-Flip/Detail-Ansicht | ⬜ Todo | Dev | Rückseite mit Details |
| Swipe-Gesten (links/rechts) | ⬜ Todo | Dev | Smooth Animation |
| Like-Speicherung (DB) | ⬜ Todo | Dev | Firestore |
| Duplikat-Swipe verhindern | ⬜ Todo | Dev | Unique Constraint |
| User-Feed Logik | ⬜ Todo | Dev | Wer wird angezeigt? |

**Meilenstein:** ✅ Swipen funktioniert, Likes werden gespeichert

### Sprint 3: Matching & Chat (2 Wochen)

| Task | Status | Owner | Notes |
|------|--------|-------|-------|
| Match-Erkennung (beide Likes) | ⬜ Todo | Dev | Trigger bei beidseitig |
| Match-Animation | ⬜ Todo | Dev | 🎉 Celebration UI |
| Match-Liste UI | ⬜ Todo | Dev | Alle Matches anzeigen |
| Chat-Thread erstellen | ⬜ Todo | Dev | Pro Match |
| Realtime-Messaging | ⬜ Todo | Dev | Firebase Realtime DB |
| Push-Notifications (Basic) | ⬜ Todo | Dev | Neue Nachricht |

**Meilenstein:** ✅ Matches führen zu Chat – Core Loop fertig

### Sprint 4: Ratings & Polish (1-2 Wochen)

| Task | Status | Owner | Notes |
|------|--------|-------|-------|
| Sterne-Rating UI | ⬜ Todo | Dev | 1-5 Sterne |
| Rating nach Match speichern | ⬜ Todo | Dev | Nur erlaubte User |
| Profil-Rating Anzeige | ⬜ Todo | Dev | Durchschnitt berechnen |
| Mobile Responsive | ⬜ Todo | Dev | PWA-optimiert |
| Bug Fixes & Testing | ⬜ Todo | Team | Qualitätssicherung |
| Beta-Tester einladen | ⬜ Todo | Fabian | Erste echte User |

**Phase 1 Meilenstein:** ✅ MVP live – Matching + Chat + Ratings funktionieren

---

## Phase 2: Platform Pillars 🏛️

**Ziel:** Monetarisierung & Sicherheit

**Zeitrahmen:** 4-6 Wochen nach MVP

### Workstream A: Verifizierung & KYC

| Task | Status | Owner | Notes |
|------|--------|-------|-------|
| KYC-Anbieter recherchieren | ⬜ Todo | Team | API-Optionen |
| Silber-Tier (GBR-Nachweis) | ⬜ Todo | Dev | Upload + Validierung |
| Gold-Tier (KYC + Diplom) | ⬜ Todo | Dev | Externer Service |
| Platin-Tier (Leumund) | ⬜ Todo | Dev | Manueller Prozess |
| Verifizierungs-Badges UI | ⬜ Todo | Dev | Profile anzeigen |
| Warnhinweise (unverifiziert) | ⬜ Todo | Dev | Safety Flow |

### Workstream B: Payments & Subscriptions

| Task | Status | Owner | Notes |
|------|--------|-------|-------|
| Stripe-Integration | ⬜ Todo | Dev | Payment Processing |
| Subscription-Tiers erstellen | ⬜ Todo | Dev | Silber/Gold/Platin |
| Payment-Wall für Features | ⬜ Todo | Dev | Gated Premium |
| Invoicing/Receipts | ⬜ Todo | Dev | Legal Compliance |
| Refund-Policy | ⬜ Todo | Fabian | Geschäftsbedingungen |

### Workstream C: Legal & Compliance

| Task | Status | Owner | Notes |
|------|--------|-------|-------|
| AGB erstellen | ⬜ Todo | Fabian | Rechtsberatung |
| Datenschutzerklärung | ⬜ Todo | Fabian | DSGVO-konform |
| Impressum | ⬜ Todo | Fabian | Pflichtangaben |
| Haftungsausschluss | ⬜ Todo | Fabian | Keine Pflegevermittlung |
| Cookie-Banner | ⬜ Todo | Dev | GDPR |

**Phase 2 Meilenstein:** ✅ Monetarisierung aktiv – erste zahlende Kunden

---

## Phase 3: Growth 📈

**Ziel:** Skalierung & Partnerschaften

**Zeitrahmen:** Ongoing nach Phase 2

### Marketing & Akquise

| Task | Status | Owner | Notes |
|------|--------|-------|-------|
| ÖGKV Werbung | ⬜ Todo | Fabian | Österr. Krankenpflegeverband |
| Dokumentations-Partnerschaften | ⬜ Todo | Fabian | Pflegedoku-Software |
| Affiliate-Programm | ⬜ Todo | Team | Empfehlungsboni |
| Entlassungsmanagement-Kontakte | ⬜ Todo | Fabian | Krankenhäuser |
| Social Media Präsenz | ⬜ Todo | Team | Instagram, LinkedIn |
| PR & Pressearbeit | ⬜ Todo | Fabian | Lokale Medien |

### Optimierung

| Task | Status | Owner | Notes |
|------|--------|-------|-------|
| Matching-Algorithmus verbessern | ⬜ Todo | Dev | Preis-Range, Location |
| A/B Testing Framework | ⬜ Todo | Dev | Feature-Experimente |
| Analytics Dashboard | ⬜ Todo | Dev | KPIs tracken |
| Performance-Optimierung | ⬜ Todo | Dev | Ladezeiten <3s |

**Phase 3 Meilensteine:**
- ✅ 1.000 registrierte User
- ✅ 100 erfolgreiche Matches
- ✅ €10.000 Gewinn/Monat (Break-Even)

---

## Vision: Scale 🌍

**Langfristige Ziele (1-3 Jahre)**

| Milestone | Target | Notes |
|-----------|--------|-------|
| DACH-Expansion | Jahr 1 | Deutschland, Schweiz |
| API für Partner | Jahr 1-2 | White-Label Option |
| Mobile Apps (Native) | Jahr 2 | iOS + Android |
| UK Market Entry | Jahr 2 | Registered Nurses |
| USA Market Entry | Jahr 2-3 | Größter Markt |
| Robotik-Integration | Jahr 3+ | Working Robots Support |

**Finanzielle Ziele:**
- €100.000+ ARR nach Jahr 1
- Series A Funding nach Proof of Concept
- Stiftungsgründung für Jugendprojekte (langfristig)

---

## Risiken & Mitigationen

| Risiko | Wahrscheinlichkeit | Impact | Mitigation |
|--------|-------------------|--------|------------|
| User-Akzeptanz niedrig | Mittel | Hoch | Frühe Validierung, Waitlist-Test |
| Rechtliche Hürden | Mittel | Hoch | Rechtsberatung, klare Abgrenzung |
| KYC-Kosten zu hoch | Niedrig | Mittel | In Pricing einkalkulieren |
| Konkurrenz | Niedrig | Mittel | First-Mover Advantage nutzen |
| Team-Kapazität | Mittel | Mittel | Realistische Planung |

---

## Updates & Tracking

> [!IMPORTANT]
> Diese Roadmap muss bei jedem GitHub-Push aktualisiert werden, wenn sich Meilensteine ändern.

### Wie man diese Roadmap aktualisiert:

1. **Status ändern:** `⬜ Todo` → `🔄 In Progress` → `✅ Done`
2. **Neue Tasks hinzufügen:** In der entsprechenden Phase
3. **Datums-Update:** "Letzte Aktualisierung" oben anpassen
4. **Lessons Learned:** Als Kommentar in Notes hinzufügen

---

## Changelog

### 2026-01-17
- 🎉 **Initial Roadmap erstellt**
- Alle Phasen definiert (0-3 + Vision)
- Tasks für MVP detailliert
- Risiken dokumentiert
