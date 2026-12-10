---
description: Send the work on a Slatis Change as an Attempt, and follow its run to its verdict. Use after building a Change taken with the checkout skill, when the person asks to push, send or submit it.
---

# Send an Attempt

1. Commit the work on the Change's branch. Never push to `main`: Slatis refuses it; only the line moves `main`.
2. Push it, naming the Change by its number, which binds the branch on its first push, and yourself as the agent that made it. `slatis checkout` printed the line and the context file repeats it, both without `agent=`, since people push with them too: add `-o agent=claude-code` as below. Write the number in, with no `$(…)`, so the command can be read before it runs:

   ```sh
   git push -o change=<n> -o agent=claude-code origin HEAD
   ```

   The Attempt stays the person's; `agent=` only says, as declared, that you made it for them.

   A refusal reaches git as a `remote:` line that ends in its code. A Change that is still Drafted keeps the push and makes no Attempt until its Spec is settled.
3. Check it: `slatis change attempts <n> --repo <repo> --json` lists the push as the newest Attempt.
4. The runner records each check, then the verdict follows. The notifications tell you when (`change.recorded`, then `change.adjudicated`); or read `slatis change view <n> --repo <repo> --json` until `state` is `Adjudicated`.
5. Then use the `evidence` skill to read what the run showed.
