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

## With Claude Code: never say it twice

Type this in Claude Code on Windows 11:

```
/plugin install pagewhere --marketplace mgabr55/pagewhere
```

Then tell Claude something once:

| You write | What happens |
|---|---|
| `remember: never push without asking me` | You are asked before each push, in every conversation of this project |
| `remember: answer in at most 5 lines` | Each answer is checked, and written once more if it breaks the rule |
| `remember: our shop is called Harbor Bikes` | Claude is told in each new conversation |
| `what do you remember?` and `forget note 1` | You see the list and can drop things |

- **New in 0.7.3: a question also finds words that mean the same.** Ask for the cost and it finds the price, ask for a holiday and it finds the vacation. It knows about 100 groups of office words, in English and a few in Arabic.
- **New in 0.7.1: Git worktrees share your notes.** Before, a rule kept in the main folder did not count in its worktrees. Since 0.7.2 a fresh worktree at the path of a removed one does not hear about the old task. Thanks to the person on X who asked.
- **New in 0.7: rules for the answer are counted.** A length in lines, sentences or words, words you don't want to read, no emojis, a fixed start or end. Claude knows your rule but forgets it in long work, so the program counts for you.
- **What you want is kept word for word.** Begin with a longer message, or write a list of what you want. Every later conversation in the same folder gets it again in your own words, not as a summary. Before, only the last conversation was passed on, and your first wishes were lost after two or three.
- **Clear a long conversation without fear.** The next one in the same folder knows what you asked, which files were changed and where the work stopped.
- **The right page comes with your question.** If Pagewhere has read the folder, Claude gets the fitting place in your own files. When nothing fits, it stays quiet.

In my last trial I sent 20 messages to real Claude conversations. It helped in all 7 messages where it should, stopped all 3 forbidden steps, and didn't disturb the normal work. That's one trial by the maker, so please try it yourself.

For 0.7 I let three Claude models work on a small project with the rule "answer in at most 5 lines". With 0.6.1 they broke it in 6 of 30 answers, with 0.7 in none of 30. The program stepped in 3 times. You may see the first answer before the corrected one, and each correction uses a little more of your limit.

For 0.6 I told Claude in the first conversation how a page should look, and asked for the page only in the fifth. With 0.5 the wishes were lost in all 3 runs. With 0.6 the title, the colour and the phone number were right in all 3 runs, and 6 unrelated questions got normal answers. A small trial again, with one made-up project.

It's a reminder with a question, not a lock: a script that Claude writes and starts can get around a rule. [What it keeps and where](plugin/README.md).

For other AI programs, start Pagewhere on your folder and connect it through MCP: `pagewhere.exe mcp "C:\path\to\your folder"`

## What it reads

Word, Excel, PowerPoint, PDF, text, web pages and source code. It is made for English and Arabic, and works with most other languages. It only reads your folder and never changes it.

## What it can't do yet

- It finds words, not meanings. It knows common office words that mean the same, and misses the rest. In my newest test with 10 everyday questions it found 7 (the version before: 6).
- It can't read scanned pages or files with a password.
- It can miss a file. In my own test with 50 new questions, the right file was in the first five answers 41 times.
- The first reading of a large folder can take minutes. You can already search while it reads.
- It was tried on one Windows 11 computer so far. If something goes wrong on yours, please [tell me](../../issues).
- What it stores about your files and notes is not encrypted. Your Windows user and an administrator of the computer can open it.

## What should come next?

I add one thing at a time. These are my ideas, not promises:

- An answer in one sentence, from a small AI on your own computer, with the page beside it
- Notes are found by meaning, and old ones that no longer fit are pointed out
- The same for Codex
- One brain for a whole team, with rights for each person

Which one would you use? Or what is missing? [Write it here](../../issues). Issues are public, so please leave out private text and file names.

## Free and paid

The test copy is free at home and at work, up to about 500 MB of text.

The full version has no limit. You pay once, and all versions up to 1.0 are included:

- [For one person, 29 USD](https://mgabr55.itch.io/pagewhere), on up to 3 of your own computers
- [For five people in one office, 119 USD](https://mgabr55.itch.io/pagewhere-five). Each has their own copy, and nothing is shared between them

The plugin for Claude Code brings the free copy. Above about 500 MB of text it asks your full version (0.6.1 or newer) by itself: start the full version once with your licence. A version that shares files in a team doesn't exist yet.

Made by Mohamed Gabr, Egypt, with the help of AI tools.
