---
description: Put a Slatis act that is the person's to them in Claude Code's prompt, as one command they approve with one keystroke (answer a Spec's questions and settle it, sign a Change, accept what cannot be undone in one, reframe, abandon or roll it back, resolve or dismiss an Open). Use when a Change waits on the person, or the person asks what they must decide.
---

# Put a decision to the person

These acts are the person's. Run the command yourself: the plugin stops it before it runs and asks the person in Claude Code's prompt, with a card Slatis makes from its record. Their yes runs it, recorded as theirs; their no leaves the Change as it was. The guard is the plugin's, not the platform's: the CLI's session is the person's.

1. Read what waits on the person: `slatis todo --json`.
2. A Spec to answer and settle: `slatis change view <n> --repo <repo> --json` gives its digest and each question with its alternatives, default and priority. Then run:

   ```sh
   slatis change decide <n> --repo <repo> --digest <digest>
   ```

   It answers each question with its default, accepts each precedent, and settles. Add `--choose 'A2=<alternative>'` where the person asked for another alternative, and `--contest 'A4=<reason>'` to contest a precedent. A question about a Decision needs the person's reason, `--reason 'A3=<reason>'`: ask them for it first, never write your own.
3. A Change to sign: `slatis change review <n> --repo <repo>` prints the line that signs it, every alert dismissed. Run that line as printed. A NeedsHuman or a Block is never signed: revise it, or the person reframes or abandons it.
4. A Change that deletes or changes data for good (`effect` in To do): `slatis change review <n> --repo <repo>` lists each statement and prints the line that accepts them. Show the person the statements, ask them why it is fine, and run that line with their reason, never your own.
5. Write the command alone and as Slatis reads it: one command, with no `cd`, `&&`, pipe or `2>&1`, and each word that holds a space or a quote in single quotes whole (`--choose 'A2=an owner too'`). The plugin refuses any other form and names the line to run.
6. A refusal names what would do: the line over the Change's current digest, the alerts to dismiss, or the way back. Run that line.
7. Where Claude Code asks no one (`bypassPermissions`, `dontAsk`, or `claude -p`), the refusal hands you one line that does every act waiting on the person in that Change. Give it to them whole, with what it does: in the terminal they type `!` and the line; in VS Code they run it in the integrated terminal. Then go on with your work: do not wait for them, since what they do reaches you as a notification.
8. Never run these acts any other way: not through `slatis api`, a script or another command.
