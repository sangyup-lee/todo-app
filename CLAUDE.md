# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A static, vanilla HTML/CSS/JS TODO app with no build step and no dependencies. All UI text is in Korean.

## Running

Serve the directory with any static file server and open it in a browser, e.g.:

```
npx serve -l 5566 .
```

(`.claude/launch.json` defines this as the `todo-app` preview configuration on port 5566.) There is no build, lint, or test tooling in this project.

## Architecture

- [index.html](index.html) — static markup: input form (`#todo-form`/`#todo-input`), filter buttons (`.filter-btn` with `data-filter` of `all`/`active`/`completed`), the list container (`#todo-list`), and footer (`#items-left`, `#clear-completed`).
- [style.css](style.css) — all styling, including `.completed` (strikethrough) and `.active` (selected filter button) state classes.
- [script.js](script.js) — all app logic in one file, no modules/framework:
  - State is a single `todos` array of `{ id, text, completed }`, persisted to `localStorage` under the key `todo-app-items` via `loadTodos`/`saveTodos`.
  - `render()` is the single re-render function: it clears `#todo-list`, filters `todos` by `currentFilter`, rebuilds `<li>` elements (checkbox + text span + delete button) with inline event listeners, and updates the "items left" counter. Any state mutation must be followed by `saveTodos()` + `render()`.
  - Mutations (`addTodo`, `toggleTodo`, `deleteTodo`, `clearCompleted`) follow the same mutate → `saveTodos()` → `render()` pattern.
  - Filtering is client-side only (`currentFilter`: `all`/`active`/`completed`), driven by clicks on `.filter-btn` elements toggling the `.active` class.
