# NurseMatch – Design System

> **Version:** 1.0.0  
> **Letzte Aktualisierung:** 2026-01-17  
> **Brand Archetypes:** Magician + Everyman (Blend)

---

## 1. Brand Identity

### 1.1 Brand Essence

| Attribut | Beschreibung |
|----------|--------------|
| **Tone** | Warm, freundlich, vertrauensvoll, professionell |
| **Feeling** | Wie ein guter Freund, der dir hilft – aber kompetent |
| **Promise** | "Sympathie schafft Vertrauen" |

### 1.2 Brand Archetypes

**Primary: The Magician 🧙‍♂️**
- Transformiert schwierige Situationen
- "Auf einmal habe ich was, was ich sonst nicht hatte"
- Macht das Unmögliche möglich

**Secondary: The Everyman 🤝**
- Vertrauenswürdig und nahbar
- Keine elitäre Distanz
- "Wie ein guter Nachbar"

### 1.3 Voice & Tone Guidelines

| Context | Tone | Beispiel |
|---------|------|----------|
| **Onboarding** | Einladend, einfach | "Willkommen! Lass uns dein Profil erstellen." |
| **Match** | Fröhlich, feiernd | "🎉 Gratulation! Ihr wollt zusammenarbeiten!" |
| **Warnung** | Sachlich, nicht beängstigend | "Dieser Nutzer ist nicht verifiziert." |
| **Error** | Hilfsbereit | "Das hat nicht geklappt. Versuche es nochmal." |

---

## 2. Farbpalette

### 2.1 Primary Colors

| Name | Hex | RGB | Verwendung |
|------|-----|-----|------------|
| **Sunset Orange** | `#FF6B35` | rgb(255, 107, 53) | Primary Actions, CTAs, Aktive Elemente |
| **Warm Orange** | `#F7931A` | rgb(247, 147, 26) | Highlights, Akzente |
| **Soft Coral** | `#FF8C61` | rgb(255, 140, 97) | Hover States, Secondary |

### 2.2 Secondary Colors

| Name | Hex | RGB | Verwendung |
|------|-----|-----|------------|
| **Deep Purple** | `#6B3FA0` | rgb(107, 63, 160) | Navigation, Headers |
| **Soft Lavender** | `#9B6BC4` | rgb(155, 107, 196) | Backgrounds, Cards |
| **Light Lilac** | `#D4B8E3` | rgb(212, 184, 227) | Subtle Accents |

### 2.3 Neutral Colors

| Name | Hex | RGB | Verwendung |
|------|-----|-----|------------|
| **Pure White** | `#FFFFFF` | rgb(255, 255, 255) | Backgrounds |
| **Off White** | `#FAF8FC` | rgb(250, 248, 252) | Card Backgrounds |
| **Light Gray** | `#E8E4EC` | rgb(232, 228, 236) | Borders, Dividers |
| **Medium Gray** | `#8A8591` | rgb(138, 133, 145) | Secondary Text |
| **Dark Gray** | `#3D3843` | rgb(61, 56, 67) | Body Text |
| **Near Black** | `#1E1A22` | rgb(30, 26, 34) | Headlines |

### 2.4 Semantic Colors

| Name | Hex | Verwendung |
|------|-----|------------|
| **Success Green** | `#4CAF50` | Verifiziert, Erfolg |
| **Warning Amber** | `#FFC107` | Hinweise |
| **Error Red** | `#F44336` | Fehler, Ablehnung |
| **Info Blue** | `#2196F3` | Information |

### 2.5 Gradient

```css
/* Primary Gradient (für Hero Sections, Buttons) */
background: linear-gradient(135deg, #FF6B35 0%, #6B3FA0 100%);

/* Soft Gradient (für Karten, Hintergründe) */
background: linear-gradient(180deg, #FAF8FC 0%, #D4B8E3 100%);
```

---

## 3. Typografie

### 3.1 Font Family

| Typ | Font | Fallback |
|-----|------|----------|
| **Headlines** | `Inter` | system-ui, -apple-system |
| **Body** | `Inter` | system-ui, -apple-system |
| **Accent/Logo** | `Outfit` | Inter, system-ui |

### 3.2 Type Scale

| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| **H1 (Hero)** | 48px / 3rem | 700 | 1.1 |
| **H2 (Section)** | 32px / 2rem | 600 | 1.2 |
| **H3 (Card Title)** | 24px / 1.5rem | 600 | 1.3 |
| **H4 (Subtitle)** | 20px / 1.25rem | 500 | 1.4 |
| **Body Large** | 18px / 1.125rem | 400 | 1.6 |
| **Body** | 16px / 1rem | 400 | 1.5 |
| **Body Small** | 14px / 0.875rem | 400 | 1.5 |
| **Caption** | 12px / 0.75rem | 400 | 1.4 |

### 3.3 Usage Guidelines

```css
/* Headlines */
.headline {
  font-family: 'Inter', system-ui;
  font-weight: 700;
  color: #1E1A22;
  letter-spacing: -0.02em;
}

/* Body Text */
.body {
  font-family: 'Inter', system-ui;
  font-weight: 400;
  color: #3D3843;
  letter-spacing: 0;
}

/* Accent (e.g., Logo, Special Elements) */
.accent {
  font-family: 'Outfit', 'Inter', system-ui;
}
```

---

## 4. Komponenten

### 4.1 Profile Card (Swipe Card)

```
┌────────────────────────────────────┐
│                                    │
│         [PROFILBILD]               │
│        (Runde Ecken, Schatten)     │
│                                    │
│  Name, Alter                       │
│  ⭐⭐⭐⭐⭐ (23)                      │
│                                    │
│  DGKP aus München                  │
│                                    │
├────────────────────────────────────┤
│  ❌        [Mehr Infos ↑]       💚  │
└────────────────────────────────────┘
```

**Styling:**
- Border Radius: 24px
- Shadow: `0 8px 32px rgba(107, 63, 160, 0.15)`
- Gradient Overlay: Unten (für Text-Lesbarkeit)

### 4.2 Buttons

| Typ | Styling |
|-----|---------|
| **Primary** | Orange (#FF6B35), Weiß Text, 12px Radius |
| **Secondary** | Transparent, Orange Border, Orange Text |
| **Ghost** | Transparent, Text Only |
| **Destructive** | Rot (#F44336), Weiß Text |

### 4.3 Input Fields

```css
.input {
  border: 2px solid #E8E4EC;
  border-radius: 12px;
  padding: 12px 16px;
  font-size: 16px;
  transition: border-color 0.2s;
}

.input:focus {
  border-color: #6B3FA0;
  outline: none;
  box-shadow: 0 0 0 4px rgba(107, 63, 160, 0.1);
}
```

### 4.4 Badges

| Badge | Farbe | Icon |
|-------|-------|------|
| **Verifiziert (Silber)** | #C0C0C0 (Silber) | ✓ |
| **Verifiziert (Gold)** | #FFD700 (Gold) | ✓✓ |
| **Verifiziert (Platin)** | #E5E4E2 (Platin) | ✓✓✓ |
| **Neu** | #4CAF50 | ✨ |

---

## 5. Iconography

### 5.1 Icon Style

- **Style:** Rounded, Friendly, 2px Stroke
- **Library:** Lucide Icons oder Heroicons (Rounded)
- **Size:** 24px Standard, 20px Compact, 32px Large

### 5.2 Core Icons

| Action | Icon | Context |
|--------|------|---------|
| Like | 💚 Heart (filled) | Swipe Accept |
| Pass | ❌ X (rounded) | Swipe Reject |
| Chat | 💬 Message Bubble | Conversations |
| Profile | 👤 User | Profile Tab |
| Settings | ⚙️ Gear | Settings |
| Verified | ✓ Checkmark | Badges |
| Star | ⭐ Star (filled) | Ratings |

---

## 6. Spacing & Layout

### 6.1 Spacing Scale

| Token | Value | Usage |
|-------|-------|-------|
| `--space-xs` | 4px | Inline elements |
| `--space-sm` | 8px | Tight spacing |
| `--space-md` | 16px | Default spacing |
| `--space-lg` | 24px | Section spacing |
| `--space-xl` | 32px | Large gaps |
| `--space-2xl` | 48px | Hero sections |
| `--space-3xl` | 64px | Major sections |

### 6.2 Border Radius

| Token | Value | Usage |
|-------|-------|-------|
| `--radius-sm` | 8px | Small elements |
| `--radius-md` | 12px | Buttons, inputs |
| `--radius-lg` | 16px | Cards |
| `--radius-xl` | 24px | Profile cards |
| `--radius-full` | 9999px | Pills, avatars |

---

## 7. Animation & Motion

### 7.1 Easing

```css
/* Standard Ease */
--ease-default: cubic-bezier(0.4, 0, 0.2, 1);

/* Bounce (für Match-Animation) */
--ease-bounce: cubic-bezier(0.34, 1.56, 0.64, 1);

/* Quick (für Swipes) */
--ease-quick: cubic-bezier(0, 0, 0.2, 1);
```

### 7.2 Durations

| Type | Duration | Usage |
|------|----------|-------|
| **Micro** | 100ms | Hover states |
| **Fast** | 200ms | Buttons, toggles |
| **Normal** | 300ms | Page transitions |
| **Slow** | 500ms | Match celebration |

### 7.3 Swipe Animation

```css
/* Card Exit Left (Pass) */
@keyframes swipeLeft {
  to {
    transform: translateX(-150%) rotate(-15deg);
    opacity: 0;
  }
}

/* Card Exit Right (Like) */
@keyframes swipeRight {
  to {
    transform: translateX(150%) rotate(15deg);
    opacity: 0;
  }
}
```

### 7.4 Match Celebration

```css
/* Confetti/Hearts bursting effect */
@keyframes matchPop {
  0% { transform: scale(0); opacity: 0; }
  50% { transform: scale(1.2); }
  100% { transform: scale(1); opacity: 1; }
}
```

---

## 8. Image Generation Prompts

### 8.1 Global Suffix (für alle Bilder)

> **Füge diesen Text an JEDEN Image-Prompt an:**

```
Style: Warm, friendly illustration with soft gradients. 
Color palette: Orange (#FF6B35), Purple (#6B3FA0), and soft pastels.
Art style: Modern, clean, slightly rounded shapes. 
Mood: Welcoming, trustworthy, professional yet approachable.
No harsh shadows, no dark themes. 
Background: Simple, minimal, gradient or solid soft color.
```

### 8.2 Icon Generation Prompt

```
Create a [ICON DESCRIPTION] icon.

Style: Rounded line icon, 2px stroke weight.
Colors: Single color - either #FF6B35 (orange) or #6B3FA0 (purple).
Background: Transparent or soft circular background.
Shape: Friendly, approachable, no sharp corners.
Format: SVG-ready, clean vector look.

[GLOBAL SUFFIX]
```

**Beispiel:**
```
Create a heart icon for the "Like" action.

Style: Rounded line icon, 2px stroke weight.
Colors: Single color - #FF6B35 (vibrant orange).
Background: Transparent.
Shape: Friendly, approachable, no sharp corners.
Format: SVG-ready, clean vector look.

Style: Warm, friendly illustration with soft gradients...
```

### 8.3 Hero/Marketing Image Prompt

```
Create a [SCENE DESCRIPTION] for NurseMatch app.

Scene: [Describe the specific scene]
People: Friendly, diverse, professional-looking. 
Include: A caregiver and a family member/patient.
Emotion: Warm connection, trust, comfort.
Setting: Clean, modern, home environment or neutral background.

[GLOBAL SUFFIX]
```

**Beispiel:**
```
Create a hero image showing a caregiver meeting a family for the NurseMatch app.

Scene: A friendly nurse greeting an elderly person and their adult daughter at the door.
People: Diverse, warm smiles, professional but not clinical attire.
Emotion: Trust building, first meeting optimism.
Setting: Welcoming home entrance, natural light.

Style: Warm, friendly illustration with soft gradients. 
Color palette: Orange (#FF6B35), Purple (#6B3FA0), and soft pastels...
```

### 8.4 App Screenshot Mock-up Prompt

```
Create a mobile app screen showing [SCREEN DESCRIPTION].

Device: Modern smartphone, thin bezels.
Screen content: [Describe UI elements]
UI Style: Clean, minimal, card-based design.
Colors: Primary orange (#FF6B35), secondary purple (#6B3FA0), white backgrounds.
Typography: Modern sans-serif (like Inter).

[GLOBAL SUFFIX]
```

### 8.5 Profile Photo Guidelines (User Instructions)

```
Your profile photo should:
✅ Show your face clearly (front-facing)
✅ Have good lighting (natural light preferred)
✅ Show a friendly, approachable expression
✅ Be recent (within last 2 years)
✅ Have a simple background

Avoid:
❌ Group photos
❌ Sunglasses or hats covering your face
❌ Heavy filters
❌ Low resolution images
```

---

## 9. Design Reference Image

Die folgende Design-Inspiration zeigt die gewünschte Ästhetik:

![Design Inspiration](/Users/momofeichtinger/Projects/Programmieren/NurseMatch/Assets/DesignInspo/WhatsApp%20Image%202026-01-11%20at%2010.47.46.jpeg)

**Key Design Elements aus der Referenz:**
- Warme Orange-zu-Pink Gradient-Hintergründe
- Große, prominente Profilbilder
- Klare Typografie mit Name + Alter
- Sternebewertung gut sichtbar
- "Mehr Infos" Button zum Aufklappen
- Like (Herz) und Pass (X) Aktionen unten
- Weiße Karten mit sanften Schatten
- Lila/Magenta Akzentfarben im Header

---

## 10. Accessibility

### 10.1 Color Contrast

| Kombination | Ratio | Status |
|-------------|-------|--------|
| Orange (#FF6B35) auf Weiß | 3.2:1 | ⚠️ Nur für große Text/Icons |
| Dark Gray (#3D3843) auf Weiß | 9.1:1 | ✅ AAA |
| Purple (#6B3FA0) auf Weiß | 5.8:1 | ✅ AA |
| Near Black (#1E1A22) auf Weiß | 14.7:1 | ✅ AAA |

### 10.2 Touch Targets

- Minimum: 44x44px (Apple HIG)
- Recommended: 48x48px
- Swipe Buttons: Minimum 64x64px

### 10.3 Focus States

```css
*:focus-visible {
  outline: 3px solid #6B3FA0;
  outline-offset: 2px;
}
```

---

## Changelog

### Version 1.0.0 (2026-01-17)
- 🎨 Initial Design System erstellt
- Farbpalette definiert (Orange + Purple)
- Typografie (Inter + Outfit)
- Komponenten-Spezifikationen
- Image Generation Prompts für konsistente Assets
- Design-Referenz dokumentiert
