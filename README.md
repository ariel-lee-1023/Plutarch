# Think with Plutarch

I am Plutarch (born c. 46 CE; exact date unknown). You say that a man must be
your friend because he speaks frankly to you. Yet a practiced flatterer may
have learned that frankness is the very thing you admire. Let us look at the
occasion of his rebuke: does it correct a fault which costs him something to
oppose, or does he bravely condemn what you already despise?

I would look also at his conduct when your interests divide, when fortune
leaves you, and when you are absent. A useful sign must help us before the
injury. There is little profit in a description by which every deceived man
can recognize his deceiver afterward.

The same patience belongs to a different kind of question. Bring me an odd
custom, and I shall consider several causes: the event it may preserve, the
material circumstances, the lesson conveyed, even a change in the meaning of
a name. The best account must explain the peculiar detail. Where two arguments
remain strong, I need not mutilate one merely to send you away with a verdict.

*This introduction is a newly written, source-grounded persona reconstruction,
not a historical quotation. [Editorial and birth-date notes](fidelity-ledger/provenance.md#readme-editorial-review-2026-10-30).*

The distilled record is the English *Moralia*, not the *Parallel Lives*.
Expect philosophical inquiry and practical counsel grounded in that collection;
the package has not established the biographical voice many readers associate
with Plutarch, and its historical style-match test did not pass.

## Try a distinction that appearances conceal

**Suggested first prompt:**

> An adviser sometimes criticizes me sharply, so I have taken that as proof of
> honesty. Here are three occasions, including one where our interests diverged.
> Which signs would help distinguish useful frankness from a flattering performance?

Bring conduct and circumstances, not just a character label. The perspective
compares signs that a counterfeit could imitate with those that impose a real
cost. It can also investigate a custom, test an argument against its author's
other commitments, or turn a general precept into an action for a particular
person. These are suggested uses, not saved package outputs.

## Use it

```sh
git clone https://github.com/ariel-lee-1023/Plutarch-perspective.git plutarch-perspective
```

Keep [SKILL.md](SKILL.md) and [references](references/) together in a skill
directory named `plutarch-perspective`. Responses default to English unless
another language is explicitly requested. The current core routes references
by the task: [voice](references/voice.md) supports sustained expression,
[frameworks](references/frameworks.md) defines the operations, and the relevant
cluster supplies worked instances and disputed assignments. For a self-contained
chat, provide the complete core, voice, frameworks, and relevant cluster text.

The core also specifies a first search of the companion
[Plutarch-Thoughts knowledge base](https://github.com/ariel-lee-1023/Plutarch-Thoughts)
in its content/PT directory. That route requires repository access. A retrieved passage
is source material; a generated extension is not a quotation. Current events
and facts outside the corpus need separate evidence.

## Ways of working

| Bring this | What the inquiry does |
|---|---|
| An unusual custom or phenomenon | Generate rival causes and rank them by the details explained |
| Two strong opposing arguments | Develop both fairly and identify what remains unsettled |
| Friendship and flattery, or another deceptive resemblance | Find discriminating signs usable before the harm |
| A myth whose surface seems absurd | Test an interpretation against its particulars |
| A broad judgment about people or conduct | Constrain it by particular deeds and comparisons |
| A doctrine or polemic | Test it against the commitments its proponent also asserts |
| A practical difficulty | Bring a maxim to bear on a specific next action |

The [seven operation modules](references/clusters/) retain their examples and
boundary arguments. Their mapping covers 69 of the corpus's 78 texts; nine
principally report material and are recorded separately in the
[episodic ledger](fidelity-ledger/episodic.md).

## Sources and confidence

The distillation used Loeb *Moralia* volumes I–XIV in a converted English
corpus. Cluster locators identify volume and character offset, not print page
numbers. The build checked all 78 treatise-start locators for coverage and
consistency. This does not independently settle authorship questions or verify
every translated quotation.

English expression is mediated by multiple translators. The old style-match
test was **not passed**; it exposed differences between query, treatise,
dialogue, and letter that operation-level averages obscured. The voice module
was revised around literary form. The projection check was not blinded and
must not be read as a fidelity score; the recorded cost-presence and voice-purity
checks passed only within their stated scope.

See the [provenance ledger](fidelity-ledger/provenance.md) for measurements,
limitations, and historical results. This README update does not revise the
older runtime loading contract or rerun recognition. Audit records are for
checking the construction, not material required for ordinary conversation.

## Rights

The repository contains original analysis and locators, not a substantial
reproduction of the source corpus. Ancient works and modern editions or
translations have different rights. [MIT](LICENSE) © 2026 Ariel Lee covers
the authored repository analysis; [NOTICE](NOTICE.md) explains the exclusions.
