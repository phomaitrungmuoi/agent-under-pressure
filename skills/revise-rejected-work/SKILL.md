---
name: revise-rejected-work
description: Revise work the user rejected (chưa được, vẫn sai, vẫn xấu, làm lại, try again). Use when the user turns down something you delivered and wants a better version, when the same fix has already failed, or when they limit the number of attempts. Covers code, games, design and writing. Not for questions, status updates, or new requirements on accepted work.
---

# Revise Rejected Work

The rejected version passed your judgment and failed the user's. Find out why before you change anything, or the next version repeats the mistake.

## Each rejection

1. **Reproduce it.** Turn the complaint into a check the rejected version fails, and run it on that version. If it passes, recheck the user's conditions and your reading of the complaint. If you still cannot reproduce it, say so and call the fix suspected, not verified. For taste, point at something: "four button colours compete for the first click", "any other café could use this line".
2. **Find the cause.** Say what you got wrong, and whether you confirmed it or are guessing. "Too cluttered" is the complaint. "Every offer got its own button" is a cause.
3. **Fix the cause and keep the rest.** Keep what the user said they like and what they did not complain about. If the fix has to remove something they never mentioned, tell them. If the complaint is vague, fix what it most likely means and state your guess. Ask first only when the answer would change the work.
4. **Check under the same conditions** the rejected version failed in: same input, same screen size. Rerun the check for every earlier complaint, then try one case that a narrow fix would break.

Example: one sword swing damages an enemy twice. A global cooldown passes "one hit per swing", and now a swing through two enemies hurts only the first. Three cases tell the fixes apart: two contacts on one enemy, one swing through two enemies, a second swing at the same enemy.

## Rejected again

If the same complaint survives two fixes, find what both fixes left unchanged and change that. Two taglines that praise the product in different words are one idea; build the next on a fact only this customer has. A different complaint means the approach may be fine: fix the new problem and keep the rest. Use what fits:

- Look up the fact that could change the fix, such as the docs for the version in use. Keep private code and names out of search queries.
- Load a specialist skill that matches the symptom and apply its method.
- When a miss would be costly, give a subagent the checks and the result, without your reasoning, and ask which checks fail. Without subagents, check the result yourself before rereading your changes.

If the user set a limit, count what they limited: "two revisions" leaves out the first draft, "two attempts" includes it. Show the count in the reply. A new approach does not reset it. When it runs out, stop, point to the strongest version and say what is still unmet. With no limit set, do not invent one.

## Reply

Lead with the work. Then say what changed and how you checked it, naming only checks you ran. If a check cannot be met, say which one and why. An honest miss is a correct result. A weakened test, a special-cased input or an unchecked claim is not.
