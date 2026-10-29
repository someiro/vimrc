<div align="center">
  <img width="100%" controls src="docs/MVrc.svg" title="MVrc" />
  <p>
    <b>Minimal & Approachable Vim9 Configuration</b>
  </p>
</div>

<br>


Make Vim feel simple, clean, and welcoming again.

No plugin managers.
No dependency chaos.
No “why did my editor break today?”

Just Vim. The way it should feel.

---

## 🚀 Getting Started

### ① Make sure you have Vim 9.x

```
vim --version
```

Confirm that your Vim version is 9.x.

If not… it might be time for an upgrade.

---

### ② Paste MVrc into your config file

#### macOS / Linux

```
~/.vimrc
```

#### Windows

```
~/vimfiles/_vimrc
```

Copy and paste the MVrc content into that file.

---

### ③ Restart Vim

That’s it.

No plugin installation.
No setup scripts.
No ritual sacrifices.

---

## ✨ Concept

* Simple
* Understandable
* Beginner-friendly
* Plugin-free
* Modern and visually consistent

MVrc is not trying to be “the ultimate Vim setup.”

It’s trying to be:

A Vim setup you can actually enjoy using.

---

## 🧩 Features

### 🎨 Modern Dark Theme

A unified dark color scheme across:

* Statusline
* Popup menus
* File tree
* Editor area

Clean. Calm. Focused.

---

### 🌿 Git Branch Display

* Shows current branch
* Handles detached HEAD
* Auto-updates on save and movement

Because context matters.

---

### 🌲 File Tree (Using Vim’s Built-in netrw)

Open:

```
\e
```

* Opens on the left
* No line numbers
* No banner
* Styled to match the theme

Close:

```
\x
```

This is not a toggle.
You open it intentionally. You close it intentionally.

Minimalism includes intention.

---

### 🤖 ChatGPT Integration

MVrc includes lightweight integration to open ChatGPT in your browser.

No heavy plugins. Just practical help.

---

#### ① Send selected code

1. Enter visual mode:

```
v
```

2. Select your code
3. Press:

```
\g
```

Your selected code is sent with a helpful template asking for:

* Explanation
* Improvements
* Possible bugs

Your browser opens automatically.

---

#### ② Send a direct prompt

```
:Chat <your question>
```

Example:

```
:Chat How can I optimize this algorithm?
```

---

#### ③ Send selected range via command

Select text in visual mode, then:

```
:ChatGPT
```

---

#### Requirements

* python3 installed
* Internet connection

---

### 🤖 Claude Code Integration (Ollama)

Launch Claude Code through Ollama and work with AI directly from Vim's built-in terminal.  

No external Vim plugins required. Keep your editor and AI-assisted development workflow in one place.  

#### ① Launch Claude Code

In Normal mode, press:

```
\a
```

Or run:

```
:Claude
```

A terminal opens at the bottom of the Vim window, and Claude Code starts.  

#### ② Develop with AI

Once Claude Code starts, you can give it instructions in natural language.

For example:

```
Explore this project's structure
and suggest areas for improvement.
```

Claude Code can help you explore your codebase, analyze code, and edit files.  

#### Requirements

- Vim 9.x with terminal support
- Ollama
- Claude Code
- Ollama and Claude Code integration configured

> Note: MVrc handles launching Claude Code. Code analysis and editing are performed by Claude Code itself.  
> Note: File edits and command execution are subject to Claude Code's permission settings.

---


### 🪟 Window Management

#### Split to the right

```
\ + Right Arrow
```

#### Open terminal below

```
\t
```

Opens with 15 lines. (Claude Code : 20 lines)

#### Save and close

```
\x
```

If the file isn’t saved, it saves automatically.

---

### 🧠 Smart Completion

* `<Tab>` → completion or indent (context-aware)
* `<S-Tab>` → move backward
* `<CR>` → confirm popup selection

Simple. Predictable.

---

## Basic Vim Controls

MVrc assumes standard Vim basics.

---

### Modes

Insert mode:

```
i
```

Return to normal mode:

```
Esc
```

Visual mode:

```
v
```

---

### Save and Quit

Save:

```
:w
```

Quit:

```
:q
```

Save and quit:

```
:wq
```

Quit without saving:

```
:q!
```

---

### Move Between Splits

```
Ctrl + w + ←
Ctrl + w + →
Ctrl + w + ↑
Ctrl + w + ↓
```

---

## ⌨️ MVrc Keymaps

| Key              | Action                      |
| ---------------- | --------------------------- |
| `\e`             | Open file tree              |
| `\g`             | Send selection to ChatGPT   |
| `:Chat <prompt>` | Send direct prompt          |
| `\t`             | Open terminal               |
| `\x`             | Save and close              |
| `\ + →`          | Split right                 |
| `\y`             | Copy to system clipboard    |
| `\p`             | Paste from system clipboard |

---

## 🛠 Requirements

* Vim 9.x
* git
* python3

