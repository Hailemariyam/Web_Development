# 1.3 Using VS Code for HTML

Learn to set up and optimize Visual Studio Code for HTML development, including essential extensions, shortcuts, and workflow tips.

## 🎯 Learning Objectives

By the end of this section, you will:
- Install and configure VS Code for HTML development
- Install essential HTML/web development extensions
- Master file and folder management
- Use Live Server for real-time preview
- Learn time-saving shortcuts and features

## 📥 Installing VS Code

### Download and Install
1. Visit [code.visualstudio.com](https://code.visualstudio.com/)
2. Download for your operating system (Windows, Mac, or Linux)
3. Run the installer and follow the setup wizard
4. Launch VS Code

### First Launch Setup
- Choose your color theme (Dark+ is popular for coding)
- Allow VS Code to install recommended extensions
- Configure basic settings

## 🔧 Essential Extensions for HTML Development

Install these extensions from the Extensions marketplace (`Ctrl+Shift+X`):

### Must-Have Extensions:
1. **Live Server** - Real-time preview of your HTML pages
2. **Auto Rename Tag** - Automatically renames paired HTML tags
3. **HTML CSS Support** - Enhanced CSS support in HTML
4. **Prettier** - Code formatter for consistent styling
5. **Bracket Pair Colorizer** - Color-codes matching brackets

### Helpful Extensions:
- **Emmet** (built-in) - Fast HTML writing with shortcuts
- **HTML Snippets** - Common HTML code snippets
- **Path Intellisense** - File path autocompletion
- **GitLens** - Git integration (useful later)

## 📁 File and Folder Management

### Creating Your First Project
1. Create a new folder: `File > Open Folder`
2. Create new HTML file: `File > New File` → Save as `index.html`
3. Use the Explorer panel to navigate files

### Project Structure Best Practices:
```
my-website/
├── index.html
├── about.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── images/
│   ├── logo.png
│   └── hero-bg.jpg
└── README.md
```

## 🚀 Live Server Setup

### Installation:
1. Open Extensions (`Ctrl+Shift+X`)
2. Search "Live Server"
3. Install by Ritwick Dey
4. Reload VS Code

### Usage:
1. Right-click your HTML file
2. Select "Open with Live Server"
3. Your page opens in browser with auto-refresh
4. Changes save automatically and update in browser

## ⌨️ Essential Shortcuts

### File Operations:
- `Ctrl+N` - New file
- `Ctrl+S` - Save file
- `Ctrl+Shift+S` - Save as
- `Ctrl+O` - Open file
- `Ctrl+W` - Close current tab

### Editing:
- `Ctrl+D` - Select next occurrence of word
- `Ctrl+Shift+L` - Select all occurrences
- `Alt+↑/↓` - Move line up/down
- `Shift+Alt+↑/↓` - Copy line up/down
- `Ctrl+/` - Toggle comment

### Navigation:
- `Ctrl+P` - Quick file search
- `Ctrl+G` - Go to line
- `Ctrl+Shift+P` - Command palette
- `Ctrl+B` - Toggle sidebar

## 🎨 Emmet for Fast HTML Writing

Emmet is built into VS Code and speeds up HTML writing:

### Basic Emmet Examples:
```
Type: html:5
Press: Tab
Result: Complete HTML5 template

Type: div.container
Press: Tab
Result: <div class="container"></div>

Type: ul>li*5
Press: Tab
Result: <ul> with 5 <li> elements

Type: h1{Welcome to my site}
Press: Tab
Result: <h1>Welcome to my site</h1>
```

### Practice These Emmet Shortcuts:
- `p` → `<p></p>`
- `h1.title` → `<h1 class="title"></h1>`
- `img[src="photo.jpg" alt="Photo"]` → `<img src="photo.jpg" alt="Photo">`
- `a[href="https://example.com"]{Link text}` → `<a href="https://example.com">Link text</a>`

## ⚙️ VS Code Configuration

### Recommended Settings:
```json
{
  "editor.fontSize": 14,
  "editor.tabSize": 2,
  "editor.insertSpaces": true,
  "editor.wordWrap": "on",
  "editor.minimap.enabled": true,
  "files.autoSave": "onDelay",
  "emmet.includeLanguages": {
    "html": "html"
  }
}
```

### Access Settings:
- `Ctrl+,` opens Settings
- Use UI or edit `settings.json` directly

## 🛠️ Hands-On Practice Tasks

### Task 1: Setup Your Environment
- [ ] Install VS Code
- [ ] Install Live Server extension
- [ ] Create a new project folder
- [ ] Create your first HTML file

### Task 2: Practice File Management
- [ ] Create a project with proper folder structure
- [ ] Create multiple HTML files
- [ ] Practice navigating between files with `Ctrl+P`

### Task 3: Learn Emmet
- [ ] Practice basic Emmet shortcuts
- [ ] Create a complete HTML page using only Emmet
- [ ] Time yourself - try to build faster each time

### Task 4: Live Server Workflow
- [ ] Open an HTML file with Live Server
- [ ] Make changes and watch auto-refresh
- [ ] Practice the development workflow

## 💡 Pro Tips

1. **Use Multiple Cursors**: `Ctrl+Alt+↑/↓` for editing multiple lines
2. **Zen Mode**: `Ctrl+K Z` for distraction-free coding
3. **Split Editor**: `Ctrl+\` to view multiple files side by side
4. **Integrated Terminal**: `Ctrl+`` to open terminal in VS Code
5. **Format Document**: `Shift+Alt+F` to auto-format your HTML

## 🔗 Quick Navigation

- [← Previous: 1.2 Understanding HTML](../02-Understanding-HTML/README.md)
- [← Back to Part I Overview](../README.md)
- [Next: 1.4 Basic Rules of HTML Tags →](../04-Basic-Rules/README.md)

## 📚 Additional Resources

- [VS Code HTML Documentation](https://code.visualstudio.com/docs/languages/html)
- [Emmet Documentation](https://docs.emmet.io/)
- [VS Code Shortcuts Reference](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf)

---

**Your development environment is ready!** Continue to [1.4 Basic Rules of HTML Tags](../04-Basic-Rules/README.md) to start coding practice.

*Estimated completion time: 60 minutes*