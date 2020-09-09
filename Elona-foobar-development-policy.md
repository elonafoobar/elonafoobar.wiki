# Elona foobar development policy

## What's this?

This page tries to answer these question.

- Is it a bug, or by design?
- Should it be "fixed"?
- How should plain foobar (foobar without mods) behave?


## Principle

1. Elona foobar must not crash or freeze.
2. Elona foobar must be an elona.
3. Elona foobar must be improved.

They are ordered by the priority.


## Details

- Things that cause crash, freeze, and data inconsistency
  - [Principle 1] They must be fixed without exception.
- Issues that affect mod's extensibility
  - [Principle 3] We judge each case from the degree of influence.
- Contents changed from 1.16 to 1.22
  - [Principle 2] We remain them as they are.
- Any additional contents which don't exist in vanilla
  - [Principle 2] We won't and the existing ones will be abolished.
- Bugs which we can know they are bugs from the source code
  - [Principle 3] They will be fixed.
- Potential bugs which we can't know they are really bugs from the source code
  - [Principle 2] We won't fix them.
- Typo, misspelling, kanji error
  - [Principle 3] Obvious mistakes will be fixed, but some of them may be remained.
- Improvement of UI, graphics, performance
  - [Principle 3] We continue to improve them proactively.


## Exceptions

- Race snail, class debugger, and so on won't be removed for rapid development.
- Autosaving is disabled by default because Elona foobar is unstable.