<img src="https://github.com/FerozeKuraishi/KAI/raw/main/docs/assets/kai-ch01.svg" width="100%" alt="01 // The illusion: A passing test is the illusion agreeing with itself.">

## 解 · KAI: the genjutsu breaker

There is a kind of technique that does no damage at first. It doesn't strike you. It shows you a world, and you agree with it.

AI-generated code works the same way. Nothing in what you see is false, but what you see isn't everything that's true. That is the genjutsu of correctness: it doesn't need to fool the machine, only you.

## The release

In the old stories, a genjutsu is broken with a single seal and a single word: **解**, *Kai*. Release.

KAI takes its name from that seal. It doesn't ask whether the code looks right. It turns the claim into logic. If the logic holds, the code is correct within the stated scope. If it doesn't, the illusion cracks and you can see the seam: one concrete input that breaks it.

> *Do not ask whether the code looks correct. Ask what it would take to make it fail, and then look.*

## Why the breaker must be someone else

A model that writes code and then grades its own code is still inside its own technique. So is a test suite written by the same hand, from the same assumptions.

**AI generates. KAI verifies.** The caster and the breaker are never the same. KAI doesn't trust the generator, the author of the tests or even itself: every run happens in a fresh sandbox, and every counterexample is replayed before it is reported. See [[How It Works]].

## The creed

<img src="https://github.com/FerozeKuraishi/KAI/raw/main/docs/assets/kai-creed.svg" width="100%" alt="The creed. Every illusion is built from what you already believe. A passing test is the illusion agreeing with itself. Correct is not what you accept; it is what survives being questioned. The caster cannot be the one who breaks the spell. Show the seam, or say you could not find it; never pretend there was none. Knowing where your sight ends is also a kind of sight.">

For an audio overview and more detail, open the [KAI notebook](https://notebook.google.com/notebook/e49a6123-6b1e-4ebe-b119-1fb961f686d8) in NotebookLM.

The full text is in [GENESIS.md](https://github.com/FerozeKuraishi/KAI/blob/main/GENESIS.md). The naming decision is recorded in [ADR 0001](https://github.com/FerozeKuraishi/KAI/blob/main/docs/adr/0001-project-identity-and-naming.md).

<sub>KAI's name is inspired by genjutsu and its release, *kai* (解), in Masashi Kishimoto's *Naruto*. The lines on this page were written for KAI; they are not quotations.</sub>
