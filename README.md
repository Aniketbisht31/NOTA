# NOTA


---

NOTA-CLI-Notes**

A **terminal-first, local-first note-taking app** inspired by Meros. Fully keyboard-driven, with **semantic search, stacked notes, Vim-style editing**, and offline storage via IndexedDB.



---

## **Features**

* Terminal-style, centered CLI input
* Create, delete, and stack notes
* Live semantic search as you type
* Vim-style editor with **Ctrl+S save**
* Stacked/Threaded notes with collapsible view
* Fully keyboard-driven with muscle-memory shortcuts
* Local-first, offline storage using IndexedDB
* Search highlighting inside notes

---

## **Commands**

| Command                       | Description                           |
| ----------------------------- | ------------------------------------- |
| `/n`                          | Create a new note (prompts for title) |
| `/a`                          | Show all notes                        |
| `/s <query>`                  | Semantic search notes by meaning      |
| `/rm <id>`                    | Delete note by ID                     |
| `/stack <childId> <parentId>` | Attach a note to another (stack)      |

---

## **Keyboard Shortcuts**

| Key                     | Action                                |
| ----------------------- | ------------------------------------- |
| `n`                     | Shortcut to `/n`                      |
| `a`                     | Shortcut to `/a`                      |
| `s`                     | Shortcut to `/s `                     |
| `r`                     | Shortcut to `/rm `                    |
| `x`                     | Shortcut to `/stack `                 |
| `ArrowUp` / `ArrowDown` | Navigate notes and stacked children   |
| `Tab`                   | Open selected note in editor          |
| `Enter`                 | Execute command or edit selected note |
| `Double-click note`     | Collapse/expand stack                 |
| `Ctrl+S`                | Save note in Vim editor               |

---

## **Installation**

```bash
# Clone the repo
git clone https://github.com/yourusername/meros-cli-notes.git
cd meros-cli-notes

# Install dependencies
npm install

# Run development server
npm run dev
```

Open your browser at [http://localhost:3000](http://localhost:3000).

---

## **Usage**

1. **Create a note:** Type `/n` or press `n` → enter title → Vim editor opens.
2. **Edit note:** Select note → `Enter` or `Tab` → Vim editor.
3. **Search notes:** `/s your query` → top results appear live → select with arrow keys.
4. **Stack notes:** `/stack <childId> <parentId>` → child note becomes attached to parent.
5. **Collapse stacks:** Double-click parent note to collapse/expand.
6. **Delete note:** `/rm <id>` or press `r` → note is removed.
7. **Save note:** Ctrl+S in editor.

---

## **Tech Stack**

* **Next.js** – React framework
* **IndexedDB** – Local-first storage
* **CodeMirror** – Vim-style editor
* **Xenova Transformers** – Semantic search embeddings
* **TailwindCSS** – Terminal-style UI

---

## **Future Improvements**

* Real-time collaboration with **Yjs/Hocuspocus**
* Live highlight navigation in editor (jump to next match)
* Command autocomplete suggestions dropdown
* Export/import notes

---

## **License**

MIT License © 2026

---

This README gives **full instructions, commands, shortcuts, and features**—perfect to publish on GitHub as a **Meros-inspired terminal-first note app**.

---

If you want, I can **also prepare the repo structure with all code files and a ready-to-clone zip**, so you can literally push it to GitHub and it works immediately.

Do you want me to do that next?
