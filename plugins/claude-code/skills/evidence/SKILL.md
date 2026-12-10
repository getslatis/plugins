---
description: Read the verdict and the evidence bundle of a Slatis Change, what is not verified first. Use when the person asks how a Change did, what its run showed, or why its verdict is what it is.
---

# Read the evidence

1. Run `slatis change view <n> --repo <repo>`. It prints the verdict (Pass, Review, NeedsHuman or Block) and the evidence bundle, which leads with what is not verified.
2. For each check, run `slatis change evidence <n> --repo <repo>`: its kind, result, who recorded it, its inputs and the lines it exercised. Only what the platform recorded is evidence; what a maker reported is a claim.
3. Tell the person, in this order: what is not verified, then the verdict and why, then which criteria hold and which fail, each with the check that says so.
4. A failing check is yours to fix: build again and send another Attempt with the `attempt` skill. A Block is never signed away: revise the work, or the person reframes or abandons the Change.
5. Signing is the person's act: use the `decide` skill to put it to them.
