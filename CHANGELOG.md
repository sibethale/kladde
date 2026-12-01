# Changelog

## 2026-12-01 (4)
- Added: in fill-in-the-blank exercises, a small tick button next to every box checks just that one word (green if right, red if wrong). Typing in the box clears the colour until you check again.

## 2026-12-01 (3)
- Added: an "Exercise type" drop-down at the top of the New exercise page (Let the AI decide, Fill in the blanks, Word placement). It applies to both making an exercise from pasted text or a file and letting the AI write one.

## 2026-12-01 (2)
- Fixed: exercises where a word in brackets must be changed (for example a verb in the infinitive that must be written in the correct tense) were made as drag-and-drop word placement. The AI is now told to make these fill-in-the-blank exercises with an empty box to type in. Existing exercises can be changed with "Edit with AI".

## 2026-12-01
- Added: paste a screenshot straight into the note text (click in the note, press Ctrl+V). The picture is shrunk and saved inside the note, so you can keep class material next to your own notes. Delete it by clicking it and pressing Delete.
- Changed: pasting a picture while the cursor is NOT in the note text still makes a lesson from it.

## 2026-11-26 (7)
- Added: paste a picture with Ctrl+V instead of uploading it. On an open note it makes a lesson note from the picture. On the New exercise page it makes an exercise from it. Pasting text works as before.

## 2026-11-26 (6)
- Changed: "Add from file" (photos, PDFs, Word, PowerPoint, text) now writes a lesson plan as well. The note starts with a short summary and a numbered study plan with minutes per step, then a section explaining every concept, rule or table in the material (what it is, the rule, Danish examples with translations, exceptions and common mistakes), then words and practice exercises.

## 2026-11-26 (5)
- Fixed: uploading a photo with Groq or OpenRouter ended in "Couldn't reach the AI service", because those AI services can't see photos. Now Kladde reads the Danish text out of the photo on your device (Tesseract OCR, loaded from the internet the first time) and sends only the text. With Claude, photos are still sent directly.
- Changed: when the AI service reports a problem, the message now shows what it said instead of a wrong "check your connection" message.

## 2026-11-26 (4)
- Fixed: in fill-in-the-blank exercises, a blank the AI left without an accepted answer could not be checked ("can't be checked automatically"). Now the app works the missing answer out from the full correct sentence, so those blanks turn green or red and the answer shows in bold.

## 2026-11-26 (3)
- Fixed: in fill-in-the-blank exercises, after pressing Show answer or Check answer, editing a box and then pressing a button (Check answer, Hide answer) sometimes did nothing. The sentence was redrawn as you left the box, which swallowed the click. Now only the colours and message update and the buttons stay put.

## 2026-11-26 (2)
- Added: note categories. Each note has a **Category** box under its title. Type a new name to make a category, or pick an existing one.
- Added: the note list is grouped by category. Click a category title to fold or unfold it, click the pencil to rename it (leave the name empty to remove it), or drag a note onto a category title to move it.
- Changed: search also matches category names.
- Fixed: saving a note keeps its category.

## 2026-11-26
- Added: "Edit with AI" button on an open exercise. Type what to change (for example "make it 12 sentences" or "fix sentence 3") and the AI rewrites the exercise. Your answers so far are cleared.
- Added: optional "Extra instructions for the AI" box when making an exercise from pasted text or a file.
- Added: optional "Extra instructions for the AI" box when letting the AI write a new exercise.
