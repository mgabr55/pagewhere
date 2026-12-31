# Pagewhere for Claude Code

**Never say it twice.** Tell Claude once, and it stays told: in the next conversation, and in the one after that.

Write to Claude:

| You write | What happens |
|---|---|
| `remember: never push without asking me` | You are asked before each push, in every conversation of this project |
| `remember: our shop is called Harbor Bikes` | Claude is told in each new conversation |
| `remember: answer in at most 5 lines` | Each answer is checked. If it breaks the rule, Claude has to write it once more |
| `remember everywhere: write to me in Arabic` | The same for all your projects |
| `what do you remember?` | Shows the list |
| `forget note 1` or `forget message 1` | Drops one |

You can also clear a long conversation. The next one in the same folder knows what you asked, which files were changed and where the work stopped.

**Git worktrees belong together.** Notes you keep with `remember:` count in every worktree of the same repository. Where the work stopped stays with each worktree, so parallel tasks do not mix.

**What you want for the whole work is kept word for word.** When you begin with a longer message, or write a list of what you want, every later conversation in this folder gets it again in your own words. The newest three are kept, up to about 2,500 letters each, and Claude gets about 4,000 letters of them (fewer in Arabic). A short wish in the middle of a conversation is not kept this way: write `remember: ...` for that. When nobody has worked in the folder for 14 days, nothing is told.

If the program has read this folder, Claude also gets the fitting page of your own files with your question.

The plugin brings the free program, for up to 125 million tokens of text (about 500 MB). **With more than that you need the full version**, 0.6.1 or newer: start it once with your licence, and the plugin asks it by itself. If you move the full version to another folder, start it once more.

## Rules for the answer

Claude knows your rules, but in long work it forgets them. So the program counts for you. It understands, in English:

- a length: `answer in at most 5 lines` (also words or sentences)
- words you don't want: `never say "great question"`
- `no emojis`
- a fixed start or end: `end every answer with "Next:"`

When you keep such a rule, you see at once what is checked. Code blocks don't count. Anything else, such as "answer briefly", is told to Claude and not checked, and so is a rule with "if", "when" or "unless".

## What it can't do

- You may see the first answer before the corrected one comes. Claude gets one chance for each of your messages, then the answer stays as it is. Each correction uses a little more of your limit.
- It can't check whether an answer is true.

- Windows 11 only. Tried on one computer so far.
- It checks a note only when the note clearly forbids something, and it looks at Claude's edit tools and at commands. A script that Claude writes and starts can get around it. It is a reminder with a question, not a lock.
- It adds about a tenth of a second to each step.
- The part that thinks is a finished program (`bin/pagewhere.exe`). Its source isn't open.

## Your data

Notes, your last requests, your newest three longer messages about each project, names of changed files and the end of the last answer are kept on your computer in `%LOCALAPPDATA%\Pagewhere\memory`, not encrypted. The program makes no connection to the internet. What Claude is told from it goes to Anthropic, like everything else you write to Claude. Text that looks like a password or key is replaced by `***`, but not every secret can be recognised.

To remove everything, uninstall the plugin and delete that folder.

Made by Mohamed Gabr, Egypt, with the help of AI tools.
