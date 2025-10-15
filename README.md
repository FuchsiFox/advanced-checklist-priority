Advanced Checklist with Priority for Standard Notes

*A German extension for the Advanced Checklist Plugin* – adding priority levels, dark mode, and quick tags for personal use.

Completely created for my own use case using a plugin [template by user /nienow](https://github.com/nienow/sn-extension-template) and AI. So none of this is polished or made for more than what I need, but free to use for anyone who wants to pick this appart for their own project!
I don't know most of the code as it was created for my needs with AI, therefore the folowing Explanation is also AI generated!
---

## 📌 About

This extension enhances the **Advanced Checklist Plugin** for [Standard Notes](https://standardnotes.com) with the following features:

- **Priority Levels**: Color-coded priority buttons (🟢 Low / 🟠 Medium / 🔴 High) for checklist entries.
- **Dark Mode**: A dark theme for better readability.
- **Quick Tags**: Dropdown menu for fast categorization (e.g., Work, Private, Urgent, Ideas).

**Created for personal use** using the [sn-extension-template](https://github.com/nienow/sn-extension-template) by [@nienow](https://github.com/nienow).

---

## 🛠️ Installation

### **Option 1: Use via GitHub Pages (Recommended)**
1. Import the plugin in Standard Notes:
   - Go to **Settings > Extensions > "Import Extension"**.
   - Select **"From URL"** and enter:
     ```
     https://[YOUR_GITHUB_USERNAME].github.io/advanced-checklist-priority/main.[HASH].js
     ```
     *(Replace `[YOUR_GITHUB_USERNAME]` and `[HASH]` with your actual GitHub username and the hash from the `dist` folder.)*

2. **Activate** the extension in the list.

### **Option 2: Local Development**
1. Clone this repository:
   ```bash
   git clone https://github.com/[YOUR_GITHUB_USERNAME]/advanced-checklist-priority.git
   ```
2. Install dependencies:
   ```bash
   yarn install
   ```
3. Build the plugin:
   ```bash
   yarn build
   ```
4. Serve locally for testing:
   ```bash
   npx serve dist
   ```
5. Import in Standard Notes using the local URL:
   ```
   http://localhost:5000/main.[HASH].js
   ```

---

## 🔧 Development

### **Prerequisites**
- [Node.js](https://nodejs.org/) (v16+)
- [Yarn](https://yarnpkg.com/) or [pnpm](https://pnpm.io/)

### **Commands**
| Command          | Description                                  |
|------------------|----------------------------------------------|
| `yarn install`   | Install dependencies.                        |
| `yarn build`     | Build the plugin for production (`dist/`).   |
| `yarn dev`       | Start development mode (auto-reload).       |

### **Project Structure**
```
advanced-checklist-priority/
├── src/
│   ├── index.tsx          # Main plugin logic
│   └── styles.css         # CSS for dark mode & priorities
├── dist/                  # Built plugin files
├── package.json          # Metadata & dependencies
└── README.md              # This file
```

---

## 🎨 Features

### **1. Priority Levels**
- Assign **Low (🟢)**, **Medium (🟠)**, or **High (🔴)** priority to checklist items.
- Visual feedback via colored borders and backgrounds.

### **2. Dark Mode**
- Dark theme for reduced eye strain.

### **3. Quick Tags**
- Dropdown menu for fast tagging:
  - Work (🔵)
  - Private (🟣)
  - Urgent (🔴)
  - Ideas (🟢)

---

## 📝 Notes
- **Personal Use**: This plugin is designed for personal use and may require adjustments for other use cases.
- **Updates**: After modifying the code, rebuild (`yarn build`) and push to GitHub. Users must re-import the plugin in Standard Notes to apply updates.

---

## 🤝 Credits
- **Template**: [sn-extension-template](https://github.com/nienow/sn-extension-template) by [@nienow](https://github.com/nienow).
- **Standard Notes**: [standardnotes.com](https://standardnotes.com)

---

## 📄 License
This project is **not licensed for redistribution** and is intended for personal use only.
```

---

### **Anpassungen für dich:**
1. **Ersetze Platzhalter**:
   - `[YOUR_GITHUB_USERNAME]` mit deinem GitHub-Benutzernamen.
   - `[HASH]` mit dem tatsächlichen Hash deiner `main.*.js`-Datei (z.B. `main.4fe66a4c4f3b49bec88f.js`).

2. **Füge ein Screenshot hinzu** (optional):
   - Ersetze den Placeholder-Link (`https://via.placeholder.com/...`) mit einem echten Screenshot deines Plugins.

3. **Lizenz**:
   - Falls du eine spezifische Lizenz (z.B. MIT) nutzen möchtest, ergänze den `License`-Abschnitt.

---
**Frage an dich:**
- Soll ich dir helfen, das `README.md` **direkt in dein GitHub-Repository** hochzuladen?
- Oder möchtest du weitere Anpassungen (z.B. zusätzliche Features oder Screenshots einbinden)?
