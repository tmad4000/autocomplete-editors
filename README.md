# Autocomplete Editors Collection

A progressive library of increasingly advanced text editors with autocomplete features, built with different technologies and approaches.

## 📚 Overview

This collection contains 6 different editors, each showcasing different approaches to implementing autocomplete functionality:

1. **Vanilla JS Autocomplete** - Pure JavaScript implementation
2. **Tribute.js Autocomplete** - Using the Tribute.js library
3. **Lexical Autocomplete** - Built with Meta's Lexical framework
4. **Rich Text Editor** - Full-featured rich text editing with autocomplete
5. **Obsidian-like Editor** - Advanced note-taking editor with markdown
6. **TipTap Collaboration** - Professional collaborative editor

## 🚀 Quick Start

1. Open `index.html` in your browser to see all editors
2. Click on any editor card to open that specific editor
3. Each editor is a standalone HTML file in the `editors/` directory

## ✨ Features

### Common Features Across All Editors

- **@ Mentions**: Type `@` to mention people (supports multi-word names)
- **# Tags**: Type `#` for tags (single word, atomic deletion)
- **Auto-create**: Automatically create new entities if they don't exist
- **Entity Management**: Sidebar to add/remove entities
- **Mobile Friendly**: Responsive design for all screen sizes
- **Keyboard Navigation**: Arrow keys, Enter, and Escape support

### Editor-Specific Features

#### 1. Vanilla JS Autocomplete
- Zero dependencies
- Pure JavaScript implementation
- Great for learning fundamentals
- Easy to understand and modify

#### 2. Tribute.js Autocomplete
- Uses popular Tribute.js library
- Robust autocomplete handling
- Library-powered features
- Easy integration

#### 3. Lexical Autocomplete
- Meta's modern editor framework
- Custom node types for mentions/tags
- Extensible architecture
- Advanced typeahead system

#### 4. Rich Text Editor
- **Bold**, *Italic*, Underline formatting
- Lists (ordered and unordered)
- Indentation support
- Code formatting
- Keyboard shortcuts (Ctrl+B, Ctrl+I, Ctrl+U)

#### 5. Obsidian-like Editor
- Markdown support with live preview
- Wiki-style links: `[[Note Name]]`
- Multiple notes management
- Split view (Edit/Preview/Split)
- Tag and link extraction
- Dark theme

#### 6. TipTap Collaboration
- Real-time collaboration ready (Yjs)
- Professional rich text editing
- Full formatting toolbar
- Headings, lists, blockquotes
- Code blocks
- Undo/redo support
- Production-ready

## 🎯 Use Cases

### For Learning
Start with the **Vanilla JS** editor to understand the core concepts, then progress through the others.

### For Quick Integration
The **Tribute.js** editor is perfect for adding autocomplete to existing projects quickly.

### For Advanced Applications
The **Lexical** or **TipTap** editors provide extensible frameworks for complex requirements.

### For Note-Taking Apps
The **Obsidian-like** editor is ideal for building knowledge management tools.

### For Collaborative Tools
The **TipTap Collaboration** editor is ready for multi-user applications.

## 📱 Mobile Support

All editors are fully responsive and work on:
- Desktop browsers (Chrome, Firefox, Safari, Edge)
- Tablets
- Mobile phones
- Touch-enabled devices

## 🛠️ Technical Details

### Entity Types

#### @ Mentions
- Support multi-word names (e.g., "John Doe", "Jane Smith")
- Create new mentions on-the-fly
- Visual styling to distinguish from regular text

#### # Tags
- Single word only (no spaces)
- Atomic deletion (delete entire tag at once)
- Auto-create new tags
- Visual styling

### Autocomplete Behavior

1. **Trigger**: Type `@` or `#`
2. **Search**: Filter entities as you type
3. **Navigate**: Use arrow keys to select
4. **Insert**: Press Enter to insert selected entity
5. **Cancel**: Press Escape to close dropdown
6. **Create**: Select "Create new" option for non-existent entities

## 📂 File Structure

```
autocomplete-editors/
├── index.html                          # Main landing page
├── README.md                          # This file
└── editors/
    ├── 01-vanilla-autocomplete.html   # Vanilla JS editor
    ├── 02-tribute-autocomplete.html   # Tribute.js editor
    ├── 03-lexical-autocomplete.html   # Lexical editor
    ├── 04-richtext-autocomplete.html  # Rich text editor
    ├── 05-obsidian-editor.html        # Obsidian-like editor
    └── 06-tiptap-collaboration.html   # TipTap editor
```

## 🔧 Customization

Each editor is designed to be modular and easy to customize:

### Styling
- All styles are inline in each HTML file
- CSS variables used where applicable
- Easy to extract and modify

### Functionality
- Entity lists are stored in JavaScript objects
- Easy to connect to backend APIs
- Clear separation of concerns

### Integration
- Copy the entire HTML file to your project
- Modify the data source
- Add your own API calls
- Customize the UI to match your design

## 🎨 Design Principles

1. **Progressive Complexity**: Start simple, add features gradually
2. **Self-Contained**: Each editor is a standalone file
3. **Copy-Paste Friendly**: Easy to extract and use in other projects
4. **Mobile-First**: Responsive design from the ground up
5. **Accessible**: Keyboard navigation and ARIA support

## 🚦 Browser Support

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- Mobile browsers: ✅ Full support

## 📝 License

This is a demonstration project. Feel free to use, modify, and distribute as needed.

## 🤝 Contributing

This is a learning resource and demonstration. Feel free to:
- Fork and modify
- Use in your own projects
- Learn from the implementations
- Build upon these examples

## 💡 Tips

1. **Start Simple**: Begin with the Vanilla JS editor to understand the basics
2. **Learn Progressively**: Each editor builds on concepts from the previous ones
3. **Inspect the Code**: All code is inline and commented for learning
4. **Experiment**: Try modifying features to see how things work
5. **Mobile Test**: Always test on mobile devices for the full experience

## 🔗 Technologies Used

- Vanilla JavaScript
- Tribute.js
- Lexical (Meta)
- TipTap
- Yjs (for collaboration)
- Marked.js (for markdown)
- ContentEditable API
- Custom autocomplete implementations

## 📚 Additional Resources

### Libraries Used
- [Tribute.js](https://github.com/zurb/tribute) - @mention plugin
- [Lexical](https://lexical.dev/) - Meta's text editor framework
- [TipTap](https://tiptap.dev/) - Headless editor framework
- [Yjs](https://yjs.dev/) - CRDT for real-time collaboration
- [Marked.js](https://marked.js.org/) - Markdown parser

---

Built with ❤️ for developers who want to learn about autocomplete editors
