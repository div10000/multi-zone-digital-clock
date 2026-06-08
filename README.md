# Multi-Zone Digital Clock

A single-file digital clock with timezone selector. Built with vanilla HTML, CSS, and JavaScript — no dependencies.

[Live Demo](https://div10000.github.io/multi-zone-digital-clock/clock.html) 

### **Features**
- **HH:MM:SS** display in one line, same color
- **AM/PM** indicator below the time
- **9 major timezones** with instant switching:
    - Asia/Calcutta - India
    - America/New_York - EST/EDT
    - America/Los_Angeles - PST/PDT  
    - Europe/London - GMT/BST
    - Europe/Paris - CET/CEST
    - Asia/Tokyo - JST
    - Asia/Dubai - GST
    - Australia/Sydney - AEST/AEDT
    - UTC
- **Live date** that updates with selected timezone
- **Dark/Light mode toggle** with system preference detection
- **Fully responsive** - works on mobile and desktop
- **Single HTML file** - no build step, no frameworks

### **Usage**
Just open `clock.html` in any browser. No server needed.

To host with GitHub Pages:
1. Go to `Settings` → `Pages` 
2. Source: `Deploy from a branch`
3. Branch: `main` → `/root` → `Save`
4. Your clock will be live in ~1 min

### **Customization**
Everything is in one file. Key sections:
- **Timezone list**: Edit the `<select id="timezone">` options
- **Colors/Theming**: Change CSS variables in `:root` and `.dark`
- **Font**: Update `font-family` in the `body` style
- **Format**: Switch to 24-hour by editing the `toLocaleTimeString` options

### **Tech Stack**
HTML5 + CSS3 + Vanilla JS  
Uses `Intl.DateTimeFormat` for accurate timezone conversion.
