# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A dependency-free todo app (vanilla HTML/CSS/JS). There is no build step, package manager, linter, or test suite. To run it, open `index.html` directly in a browser.

## Architecture

- `index.html` provides only the static shell: the form (`#task-form`, `#task-input`), the list (`#task-list`), and the empty-state message (`#empty`). Task items are not in the HTML; `app.js` creates them.
- `app.js` keeps state in a module-level `tasks` array of `{ id, text, done }`. Every change (add, toggle, delete) follows the same pattern: mutate `tasks`, call `save()` to write it to `localStorage` under the key `todo-tasks`, then call `render()`. `render()` clears the list and rebuilds every `<li>` from scratch, so new UI behaviour belongs inside `render()`.
- `style.css` implements the completed state purely through the `li.done` class, which `render()` sets from `task.done`. Completed tasks get a line-through on the `span` inside `li.done`.
- Task text is inserted with `textContent`, never `innerHTML`. Keep it that way so user input cannot inject HTML.

## Notes

- Task ids come from `Date.now()`, which is fine for single-user manual input but could collide if tasks were ever created in bulk.
- The app uses `file://` and `localStorage`, so data is per-browser and per-origin. Opening it from a different path or server shows an empty list.
