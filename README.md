# Alpha Consulting Concept™

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Status](https://img.shields.io/badge/status-live-brightgreen.svg)

Professionelle Website für **Alpha Consulting Concept** – KI-gestützte Prozessoptimierung für KMU.

Inklusive **Mein Lohra Radar** – Community-Sicherheitsplattform für Kirchvers, Lohra und Umgebung.

---

## 🚀 Live-Demo

Nach dem Setup erreichbar unter:
```
https://[DEIN-GITHUB-USERNAME].github.io/alpha-consulting/
```

---

## 📁 Projektstruktur

```
alpha-consulting/
├── index.html          # Hauptseite (Alpha Consulting + Radar)
├── melden.html         # Meldeformular für Vorfälle
├── tipps.html          # Präventions-Tipps
├── impressum.html      # Rechtliche Pflichtangaben
├── datenschutz.html    # DSGVO-Datenschutzerklärung
└── README.md           # Diese Datei
```

---

## ⚡ Schnellstart

### Option A: GitHub Web-Interface (Einfachste Methode)

1. **Repository erstellen:**
   - Gehe zu [github.com/new](https://github.com/new)
   - Repository name: `alpha-consulting`
   - ✅ Public (für GitHub Pages kostenlos)
   - ✅ Add a README file
   - Klick: **Create repository**

2. **Dateien hochladen:**
   - Im Repository: Klick auf **Add file** → **Upload files**
   - Alle 5 HTML-Dateien per Drag & Drop hochladen
   - Commit message: `Initial website upload`
   - Klick: **Commit changes**

3. **GitHub Pages aktivieren:**
   - Gehe zu **Settings** → **Pages** (linke Sidebar)
   - Source: **Deploy from a branch**
   - Branch: `main` / `/ (root)`
   - Klick: **Save**
   - ⏳ Warte 1-2 Minuten

4. **Fertig!** 
   - Deine Seite ist live unter:
   - `https://[USERNAME].github.io/alpha-consulting/`

---

### Option B: Git Command Line

```bash
# 1. Repository klonen (nachdem du es auf GitHub erstellt hast)
git clone https://github.com/[DEIN-USERNAME]/alpha-consulting.git
cd alpha-consulting

# 2. Dateien hinzufügen
# (Kopiere alle HTML-Dateien in diesen Ordner)

# 3. Änderungen committen
git add .
git commit -m "Initial website upload"

# 4. Auf GitHub pushen
git push origin main

# 5. GitHub Pages in den Repository-Settings aktivieren
```

---

## ⚙️ Konfiguration

### 1. Formspree einrichten (für Meldeformular)

Das Meldeformular nutzt [Formspree](https://formspree.io) für die Verarbeitung:

1. Erstelle ein kostenloses Konto auf [formspree.io](https://formspree.io)
2. Klick auf **+ New Form**
3. Kopiere deine Form-ID (z.B. `xpznqwer`)
4. Öffne `melden.html` und ersetze in Zeile ~489:
   ```html
   <!-- VORHER -->
   <form action="https://formspree.io/f/DEINE_FORM_ID" method="POST">
   
   <!-- NACHHER -->
   <form action="https://formspree.io/f/xpznqwer" method="POST">
   ```
5. Committe die Änderung

### 2. Impressum & Datenschutz ausfüllen

Ersetze die Platzhalter in `impressum.html` und `datenschutz.html`:

| Platzhalter | Ersetzen durch |
|-------------|----------------|
| `[Straße + Hausnummer]` | Deine Adresse |
| `[deine@email.de]` | Deine E-Mail |
| `[+49 XXXX XXXXXXX]` | Deine Telefonnummer |
| `[DE XXXXXXXXX]` | Deine USt-ID oder Kleinunternehmer-Hinweis |

### 3. Custom Domain (Optional)

Wenn du eine eigene Domain hast (z.B. `alpha-consulting.de`):

1. Erstelle eine Datei `CNAME` im Repository mit dem Inhalt:
   ```
   www.alpha-consulting.de
   ```

2. Bei deinem Domain-Anbieter:
   - Erstelle einen **CNAME-Record**: `www` → `[USERNAME].github.io`
   - Oder einen **A-Record** für die Root-Domain zu den GitHub IPs:
     ```
     185.199.108.153
     185.199.109.153
     185.199.110.153
     185.199.111.153
     ```

3. In GitHub: **Settings** → **Pages** → **Custom domain** eintragen

---

## 🎨 Anpassungen

### Farben ändern

In jeder HTML-Datei findest du die CSS-Variablen im `<style>`-Block:

```css
:root {
    --accent-gold: #f4c542;     /* Hauptakzent */
    --accent-cyan: #00d4ff;     /* Sekundärakzent */
    --bg-dark: #0a0a0f;         /* Hintergrund */
    /* ... */
}
```

### Logo ändern

Suche nach `.logo-icon` in den CSS-Regeln. Aktuell ist es ein CSS-Shape. 
Für ein Bild-Logo ersetze durch:

```html
<img src="logo.png" alt="Alpha Logo" class="logo-icon">
```

### Neue Radar-Meldungen hinzufügen

In `index.html` findest du den Bereich `<!-- Vorfall 1 -->` etc.
Kopiere einen `<article class="radar-item">` Block und passe an:

```html
<article class="radar-item">
    <div class="radar-item-status">
        <span class="status-indicator police"></span> <!-- police/user/confirmed -->
        <span class="status-line"></span>
    </div>
    <div class="radar-item-content">
        <h4>Titel des Vorfalls</h4>
        <p>Beschreibung...</p>
        <div class="radar-meta">
            <span class="radar-tag">Kategorie</span>
            <span class="radar-tag location">Ort</span>
        </div>
        <span class="radar-item-badge badge-police">🔗 Polizei bestätigt</span>
    </div>
    <div class="radar-item-time">
        <div class="date">DD.MM.YYYY</div>
        <div class="time">Uhrzeit</div>
    </div>
</article>
```

---

## 📱 Features

- ✅ **Mobile-First Design** – Optimiert für Smartphones
- ✅ **Barrierefrei** – WCAG AA konform, große Touch-Targets
- ✅ **DSGVO-konform** – Keine Tracking-Cookies, anonyme Meldungen möglich
- ✅ **Keine Datenbank** – Rein statisch, läuft überall
- ✅ **Schnell** – Keine externen Frameworks, nur Vanilla CSS/JS
- ✅ **Offline-fähig** – Kann als PWA erweitert werden

---

## 🛠️ Technologie

| Bereich | Technologie |
|---------|-------------|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Fonts | Google Fonts (Space Mono, Sora) |
| Icons | Emoji + Inline SVG |
| Hosting | GitHub Pages (kostenlos) |
| Formulare | Formspree (kostenlos bis 50/Monat) |

---

## 📄 Lizenz

Dieses Projekt ist für den persönlichen/geschäftlichen Gebrauch von 
Patrick Holger Starke / Alpha Consulting Concept bestimmt.

Der Code kann als Vorlage verwendet werden – bitte entferne jedoch 
alle unternehmensspezifischen Inhalte und das Branding.

---

## 📞 Kontakt

**Alpha Consulting Concept**  
Patrick Holger Starke  
35102 Lohra, Hessen

---

*Erstellt mit Unterstützung von Claude AI (Anthropic)*
