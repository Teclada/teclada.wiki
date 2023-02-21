Teclada can do basically everything a regular terminal can do, plus a whole lot more. Here's an overview of some of our best features.

# Sharing

You can share your machine and collaborate with other people. This can be useful for providing / receiving assistance, teaching, sharing debugging output, and so much more. You can share view-only access, or share the capability to run commands too.

To share your machine with someone else, click "Share" on the homepage and enter the person's email address. See [Sharing & Access Control](/Teclada/teclada/wiki/Sharing-&-Access-Control) for more information.

# AI Assistance

Teclada offers an AI that can help write annoying commands and command pipelines. Simply start a command with `ai:`, ask a question, and a couple seconds later Teclada will write a command for you.

For example, you can type something like this:
```
ai:Find all git commits authored by David in the last 3 days
```
A couple seconds later, the AI will generate this command for you:
```
git log --author="David" --since="3 days ago"
```
Which absolutely works :)

# Improved Autocomplete

You'll probably see this one as you type. Autocomplete is now automatic, and is both displayed and selectable in a vscode-style popup. When it appears, you can use up/down to scroll through the options, <TAB> to pick one, or escape to close the box.
