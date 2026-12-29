<img src="pictures/logo.png" alt="A teal Egyptian cat with yellow eyes, holding a page" width="150">

# Pagewhere

**Ask your own files. The right page comes to you.**

![A question on a yellow note, and the right page flies out of a dark hall of files with the answer marked](pictures/film.gif)

A small, free program for Windows 11. Choose a folder, ask in your own words, and see the file, the page and the sentence. Your files stay on your computer.

### [Download the free test copy](../../releases/latest)

## Try it in ten seconds

1. Unpack the ZIP and double-click `pagewhere.exe`.
2. Choose the folder `sample` that comes with it. It belongs to a bike shop that does not exist.
3. Ask: *what do we charge for a late return?*

Then try it on one of your own folders.

The program isn't signed yet, so Windows may warn about an unknown publisher. The release page shows the SHA-256 of the ZIP. The source code isn't open, and the terms are in the ZIP.

![The program: a question about a lease, and paragraph 5 of the right Word file](pictures/search.jpg)

## With Claude Code

Start Pagewhere on your folder. Then:

```
claude mcp add pagewhere -- "C:\path\to\pagewhere.exe" mcp "C:\path\to\your folder"
```

Claude can now search your folder and gets the file, the page and the text. If it does not search by itself, write "look it up with pagewhere". Other programs can connect in the same way, through MCP.

## What it reads

Word, Excel, PowerPoint, PDF, text, web pages and source code. It is made for English and Arabic, and works with most other languages. It only reads your folder and never changes it.

## What it can't do yet

- It finds words, not meanings. "Holiday" does not find "vacation".
- It can't read scanned pages or files with a password.
- It can miss a file. In my own test with 50 new questions, the right file was in the first five answers 41 times.
- The first reading of a large folder can take minutes. You can already search while it reads.
- It was tried on one Windows 11 computer so far. If something goes wrong on yours, please [tell me](../../issues).
- What it stores about your files is not encrypted. Your Windows user and an administrator of the computer can open it.

## What should come next?

I add one thing at a time. These are my ideas, not promises:

- Claude gets the right places by itself, at every message
- An answer in one sentence, from a small AI on your own computer, with the page beside it
- Notes that you want to keep, and where you stopped
- One brain for a whole team, with rights for each person

Which one would you use? Or what is missing? [Write it here](../../issues). Issues are public, so please leave out private text and file names.

## Free and paid

The test copy is free at home and at work, up to 100 million tokens of text (about 400 million letters). Full versions for one person and for teams are planned and will be paid.

Made by Mohamed Gabr, Egypt, with the help of AI tools.
