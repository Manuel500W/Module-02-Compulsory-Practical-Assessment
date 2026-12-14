# Challenge 5: Repairs and explanations

| # | Problem in the original | Repair | Why it matters |
| --- | --- | --- | --- |
| 1 | No `<!DOCTYPE html>` | Added `<!DOCTYPE html>` on line 1 | Without it browsers use quirks mode and render unpredictably. |
| 2 | `<html>` has no `lang` | `<html lang="en">` | Screen readers pick the right pronunciation, and translation tools know the source language. |
| 3 | No `<head>` and no `<body>`; `<title>` sat loose in the document | Wrapped metadata in `<head>` and visible content in `<body>` | Gives a valid document structure; the parser was guessing the missing parts. |
| 4 | No `<meta charset>` | `<meta charset="utf-8">` | Stops characters rendering wrongly. |
| 5 | No viewport meta | `<meta name="viewport" content="width=device-width, initial-scale=1">` | Pages display correctly on phones. |
| 6 | Vague title "My page" | `<title>My Website</title>` | The title is the tab label, bookmark name and search-result link, so it should describe the page. |
| 7 | `<h3>` was the first and only heading | Changed to `<h1>` | A page needs one `<h1>`; skipping heading levels breaks the outline screen-reader users navigate by. |
| 8 | `<p>Welcome` never closed | Added `</p>`; moved the image outside the paragraph | Explicit closing tags avoid accidental nesting and keep the paragraph to text. |
| 9 | `<img>` had no `alt` | Added `alt="Portrait of the website owner"` (plus `width` and `height`) | Screen-reader users and broken-image cases need a text equivalent. Width and height stop the layout jumping. |
| 10 | `<div onclick="submit()">` used as a button | Replaced with `<button type="submit">Send</button>` inside a `<form>` | A div has no role, cannot be focused with the keyboard and is not announced as a button. A native button gets all of that free. |
| 11 | Inline `onclick` JavaScript | Removed | Inline handlers mix behaviour into markup, and `submit()` was not defined anywhere. The native submit button needs no script. |
| 12 | No landmarks | Wrapped content in `<main>` (full document also has `<header>`, `<nav>`, `<footer>`) | Landmarks let assistive-technology users jump straight to the main content. |
| 13 | `</body>` missing, `</html>` closed without a matching structure | Added a proper `<body>` ... `</body>` before `</html>` | Every opened element is now closed in order. |
