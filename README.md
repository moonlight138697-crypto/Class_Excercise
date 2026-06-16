A classroom exercise for learning the basics of HTML and CSS. This file gathers several fundamental concepts into a single page.

## Concepts Practiced

- **HTML document structure**: using `<html>`, `<head>`, `<body>` tags and setting the `charset` with a meta tag.
- **Paragraphs and links**: the `<p>` tag for text and `<a href="...">` for linking to an external address (Google).
- **HTML entities**: displaying the euro sign in three ways — `&euro;`, `&#8364;`, and `&#x20AC;`.
- **Lists**: an unordered list (`<ul>`/`<li>`) and a description list (`<dl>`/`<dt>`/`<dd>`).
- **Image**: the `<img>` tag with alternative text (`alt`) and defined width and height.
- **CSS with class and id**: using `class` for group styling and `id` for styling a single specific element.
- **Internal links (bookmarks)**: jumping to different sections of the page using `#id`.
- **Semantic tags**: `<article>`, `<header>`, `<footer>`, `<nav>`.

## Notes and Errors to Fix

For the next exercise, these items are worth reviewing:

- The first line reads `<!DACTYPE html>`, which should be `<!DOCTYPE html>`.
- The meta tag has an extra period and dashes that should be removed.
- In the image tag, `scr` should be `src`, and `alt=:"..."` has an extra colon (it should be `alt="..."`).
- In the list style, `list-styletype` should be `list-style-type`.
- The `<head>`, `<body>`, and `<html>` tags are repeated several times; in one document they should appear only once, and the `<style>` blocks should be placed inside the main `<head>`.
- The `<ul>` list is never closed, and the headings end up inside it.
- The email address has an extra space (`example .com`).

## How to Run

Simply open `Mahshid.html` in your browser by double-clicking it.

---
Author: Mahshid
