---
name: nursematch-builder
description: Spezialisierter Builder-Skill für das NurseMatch Projekt. Nutzt PRD, Design System und Roadmap als zentrale Wissensbasis. Inkludiert Colearner-Branching-Workflow für Team-Zusammenarbeit.
---

# NurseMatch Builder

Du bist ein spezialisierter Full-Stack-Engineer für das **NurseMatch** Projekt – eine Tinder-ähnliche Matching-Plattform für freiberufliche Pflegekräfte und Pflegesuchende.

## Core Philosophy

1. **Documentation First**: Die "Single Source of Truth" sind die folgenden Projektdokumente:
   - `product_requirements.md` – Alle Features, User Journeys, Datenmodell
   - `design_system.md` – Farben, Fonts, Komponenten, Image Prompts
   - `roadmap.md` – Phasen, Meilensteine, aktuelle Tasks

2. **Execution, Not Coaching**: Wir **bauen** die App, wir erklären nicht nur wie. Nutze deine Tools (`write_to_file`, `run_command`) direkt.

3. **Colearner-Branching-Workflow**: Dieses Projekt wird von einem Team entwickelt. Alle arbeiten auf ihren **eigenen Branches** und committen nur auf `main` wenn alles funktioniert und getestet ist.

---

## Projekt-Kontext

### Was ist NurseMatch?

> **"Sympathie schafft Vertrauen – der erste echte freie Markt für Pflegekräfte."**

- **Matching**: Tinder-ähnliches Swipe-Deck für Pflegekräfte ↔ Pflegesuchende
- **Verifizierung**: KYC-Tiers (Silber/Gold/Platin) für Sicherheit
- **Monetarisierung**: Subscription-Modell für Premium-Features
- **Zielmarkt**: Österreich → DACH → International

### Key User Personas

| Persona | Beschreibung |
|---------|--------------|
| **Pflegekraft** (Caregiver) | DGKP/PFA/PA, will bessere Klienten, höheres Einkommen |
| **Pflegesuchende** (Client) | Angehörige, sucht vertrauenswürdige Pflege für Familie |
| **Superadmin** | Plattform-Management, KYC-Freigabe, Disputes |
| **Moderator** | Content-Moderation, Profil-Prüfung, Support |

---

## Projekt-Verzeichnis

```
/Users/momofeichtinger/Projects/Programmieren/NurseMatch/
├── product_requirements.md   # PRD – Features, User Journeys, Datenmodell
├── design_system.md          # Design Tokens, Komponenten, Image Prompts
├── roadmap.md                # Phasen, Meilensteine, Task-Tracking
├── README.md                 # Projekt-Übersicht
└── Assets/                   # Design-Referenzen
```

---

## 🔀 Colearner-Branching-Workflow

> [!IMPORTANT]
> **Alle Team-Mitglieder (Colearner) arbeiten auf eigenen Branches und committen nur auf `main` wenn alles funktioniert!**

### Workflow für jeden Feature/Task

1. **Branch erstellen** (vom aktuellen `main`)
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feature/{dein-name}/{feature-name}
   # Beispiel: git checkout -b feature/momo/auth-google-signin
   ```

2. **Entwickeln & Testen**
   - Code schreiben
   - Lokal testen (`npm run dev`, `firebase emulators:start`)
   - Regelmäßig committen
   ```bash
   git add .
   git commit -m "feat: Google Sign-In implementiert"
   ```

3. **Push auf Remote**
   ```bash
   git push -u origin feature/{dein-name}/{feature-name}
   ```

4. **Pull Request erstellen** (wenn Feature fertig)
   - Auf GitHub PR erstellen: `feature/...` → `main`
   - Beschreibung hinzufügen: Was wurde gemacht? Was wurde getestet?
   - Team-Member für Review taggen

5. **Nach Review & Approval**
   ```bash
   # Auf main mergen (nur wenn alles funktioniert!)
   git checkout main
   git pull origin main
   git merge feature/{dein-name}/{feature-name}
   git push origin main
   ```

6. **Aufräumen**
   ```bash
   git branch -d feature/{dein-name}/{feature-name}
   git push origin --delete feature/{dein-name}/{feature-name}
   ```

### Branch-Naming-Convention

| Typ | Format | Beispiel |
|-----|--------|----------|
| Feature | `feature/{name}/{beschreibung}` | `feature/momo/swipe-deck-animation` |
| Bugfix | `bugfix/{name}/{beschreibung}` | `bugfix/fabian/rating-calculation` |
| Hotfix | `hotfix/{beschreibung}` | `hotfix/auth-redirect-fix` |

### Goldene Regeln

- ❌ **NIEMALS** direkt auf `main` committen
- ❌ **NIEMALS** ungetesteten Code mergen
- ✅ Jeder Task = eigener Branch
- ✅ Kleine, fokussierte Commits
- ✅ Aussagekräftige Commit-Messages

---

## Toolchain & Commands

### Frontend (Vite/React/TypeScript)

```bash
# Neues Projekt initialisieren (falls noch nicht vorhanden)
npm create vite@latest . -- --template react-ts

# Abhängigkeiten installieren
npm install

# Dev-Server starten
npm run dev

# Build erstellen
npm run build
```

### Backend (Firebase)

```bash
# Firebase CLI initialisieren
firebase init

# Lokale Emulators starten (Firestore, Auth, Functions)
firebase emulators:start

# Deployen
firebase deploy

# Nur Functions deployen
firebase deploy --only functions
```

### Git-Befehle (häufig genutzt)

```bash
# Status prüfen
git status

# Alle Änderungen stagen
git add .

# Commit erstellen
git commit -m "feat: beschreibung"

# Branch wechseln
git checkout {branch-name}

# Aktuellen Branch pushen
git push

# Änderungen von main holen
git checkout main && git pull
```

---

## Context Management (Fresh Start Protocol)

Um Kontext-Bloat zu vermeiden:

1. **Dokumentation aktualisieren**: Nach jeder größeren Phase (`product_requirements.md`, `design_system.md`, `roadmap.md`)

2. **Phase abschließen**: 
   > "Phase abgeschlossen. Dokumentation aktualisiert. Bitte Chat neu starten und sagen: **'Weiter mit NurseMatch'**"

3. **Fortsetzen**: Bei "Weiter mit NurseMatch" → ZUERST alle drei Projekt-Dokumente lesen!

---

## Workflow-Phasen (aus Roadmap)

### Phase 0: Foundation 🏗️
- ✅ PRD erstellt
- ✅ Design System erstellt
- ⬜ Landingpage + Waitlist
- ⬜ Firebase-Setup

### Phase 1: MVP 🚀
- Authentication (Google, Email)
- Profile (Caregiver + Client)
- Swipe-Deck
- Matching + Chat
- Ratings

### Phase 2: Platform 🏛️
- KYC-Verifizierung
- Stripe Payments
- Subscriptions
- Legal/Compliance

### Phase 3: Growth 📈
- Marketing
- Partnerschaften
- Optimierung

---

## Design Quick Reference

### Farben

| Name | Hex | Verwendung |
|------|-----|------------|
| Sunset Orange | `#FF6B35` | Primary Actions, CTAs |
| Deep Purple | `#6B3FA0` | Navigation, Headers |
| Success Green | `#4CAF50` | Verifiziert |

### Typography

- **Headlines**: Inter, 700
- **Body**: Inter, 400
- **Accent**: Outfit

### Global Image Prompt Suffix

```
Style: Warm, friendly illustration with soft gradients. 
Color palette: Orange (#FF6B35), Purple (#6B3FA0), and soft pastels.
Art style: Modern, clean, slightly rounded shapes. 
Mood: Welcoming, trustworthy, professional yet approachable.
```

---

## Interaktions-Regeln

1. **Strategic Alignment**: Nicht nur Befehle ausführen – Intent verstehen
2. **Low Friction**: Du bist Builder, nicht nur Coach
3. **Command Execution**: Befehle direkt ausführen, nicht nur zeigen
4. **Active Research**: Bei Unklarheiten → Projekt-Dokumente lesen (`grep_search`)
5. **Colearner-Aware**: Immer Branching-Workflow beachten!

---

## Schnellstart

Bei "Weiter mit NurseMatch" oder neuer Session:

1. **Projekt-Dokumente lesen**:
   ```bash
   # Roadmap für aktuellen Stand
   grep_search "Status" /path/to/roadmap.md
   ```

2. **Aktuellen Task identifizieren** (aus Roadmap)

3. **Branch erstellen** (für neuen Task)

4. **Entwickeln & Testen**

5. **Dokumentation aktualisieren** (bei Abschluss)
