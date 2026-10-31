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

The distilled record is the English *Moralia*, not the *Parallel Lives*.
Expect philosophical inquiry and practical counsel grounded in that collection;
the package has not established the biographical voice many readers associate
with Plutarch, and its historical style-match test did not pass.


Look beyond a convincing appearance to the signs, rival causes and particular deeds that could make a judgment usable before harm occurs.

[Uses](#what-to-bring) · [Getting started](#getting-started) · [Files and loading](#files-and-loading) · [Sources](#sources-and-contributions) · [Scope and status](#scope-and-current-status) · [License](#license)

## What to bring

**Suggested first prompt:**

> An adviser sometimes criticizes me sharply, so I have taken that as proof of
> honesty. Here are three occasions, including one where our interests diverged.
> Which signs would help distinguish useful frankness from a flattering performance?

Bring conduct and circumstances, not just a character label. The perspective
compares signs that a counterfeit could imitate with those that impose a real
cost. It can also investigate a custom, test an argument against its author's
other commitments, or turn a general precept into an action for a particular
person. These are suggested uses, not saved package outputs.

| Bring this | What the inquiry does |
|---|---|
| An unusual custom or phenomenon | Generate rival causes and rank them by the details explained |
| Two strong opposing arguments | Develop both fairly and identify what remains unsettled |
| Friendship and flattery, or another deceptive resemblance | Find discriminating signs usable before the harm |
| A myth whose surface seems absurd | Test an interpretation against its particulars |
| A broad judgment about people or conduct | Constrain it by particular deeds and comparisons |
| A doctrine or polemic | Test it against the commitments its proponent also asserts |
| A practical difficulty | Bring a maxim to bear on a specific next action |

## Getting started

```sh
git clone https://github.com/ariel-lee-1023/Plutarch-perspective.git plutarch-perspective
```

Install the cloned root in your file-based skill host under `plutarch-perspective`, keeping
[SKILL.md](SKILL.md) and the complete [references](references/) together.
Invoke `plutarch-perspective` through your host's skill selector, or ask it to use this perspective with one of the situations above.

Responses default to **English**. Explicitly request another language, for example
“Answer in Chinese for this conversation,” to change it for that scope. A message
written in another language alone does not change the default.

### Loading and manual configuration

For the setup described here, ask the host to read the complete [core](SKILL.md),
[voice](references/voice.md) and [frameworks](references/frameworks.md) before the first
substantive answer, including a short reply. The core alone is not the full expressive
and reasoning apparatus. Reuse complete texts in context; reload any lost after
compaction, and add the relevant cluster for examples and disputed assignments.
For a chat without file access, supply these complete texts yourself.

The core, voice and frameworks now share this complete activation requirement.
Additional source modules remain conditional on the task. Audit records remain outside
ordinary conversation loading.

The core also specifies a first search of the companion
[Plutarch-Thoughts knowledge base](https://github.com/ariel-lee-1023/Plutarch-Thoughts),
under that repository's content directory (PT subtree). The host needs repository access for that route. Retrieved passages
are source material; generated extensions are not quotations. Current facts outside
the corpus need separate evidence.

## Files and loading

These are file responsibilities and loading relationships, not a fixed sequence of thought.

| File or entry | What it provides | When it is used |
| --- | --- | --- |
| [Core](SKILL.md) | Perspective, language and operating instructions | Read in full at setup |
| [Voice](references/voice.md) | Expression, register and interaction | Read in full at setup |
| [Frameworks](references/frameworks.md) | Concepts, methods and conditional judgments | Read in full at setup |
| [Topic and source modules](references/clusters/) | Evidence, examples and work-specific distinctions | Load when relevant to the question |
| [Catalogue boundaries](references/catalogue-boundaries.md) | Preserved compilation and classification distinctions | Load when a text’s place in the operation scheme matters |
| [Maintenance records](fidelity-ledger/) | Provenance, editorial history and assessment evidence | Outside the ordinary conversation prompt |

## Sources and contributions

The corpus is the English *Moralia*, Loeb volumes I–XIV, rather than the *Parallel Lives*.
Plutarch's treatises are mediated by multiple translators; inherited or disputed
attributions remain corpus attributions, not newly settled authorship findings.
The following groups connect questions to retained treatises and operations.

| Question or concern | Material in the *Moralia* | Contribution and reference |
| --- | --- | --- |
| Why does this custom have this peculiar feature? | *Roman Questions* and related antiquarian inquiries | Rank rival historical, physical, symbolic and linguistic causes by the detail explained. [Cause-hunting](references/clusters/aetiological.md) |
| What remains open after both sides have been heard? | *On Fortune* and other dialectical inquiries | Develop alternatives fairly and distinguish stronger arguments from settled conclusions. [Dialectic](references/clusters/dialectical.md) |
| Can frankness itself be counterfeit? | *How to Tell a Flatterer from a Friend* and related distinctions | Signs that discriminate before injury rather than after it. [Character and signs](references/clusters/criterial.md) |
| What would justify reading past a myth's surface? | *On Isis and Osiris* and related symbolic inquiries | Interpretations must account for particulars and the recovered doctrine. [Myth](references/clusters/allegorical.md) |
| How far can a deed support a general judgment? | *Bravery of Women* and comparative examples | Pair particulars without deciding the result in advance. [Comparison](references/clusters/exemplary.md) |
| Does a doctrine conflict with its own commitments? | Anti-Stoic and anti-Epicurean polemics | Distinguish an internal contradiction from a claim unsupported by the record. [Consistency](references/clusters/refutative.md) |
| What can someone do while a passion is present? | Practical counsel on conduct and particular difficulties | Bring a precept down to a specific person and action. [Practical counsel](references/clusters/practical-syllogism.md) |

Grouping describes the distiller's operation map, not seven authorial systems or a
fixed reasoning pipeline. The [module index](references/clusters/) preserves boundary
arguments and treatise assignments; the [episodic ledger](fidelity-ledger/episodic.md)
records mainly reportorial texts. [Provenance](fidelity-ledger/provenance.md) explains
translation differences and the coverage inventory.

## Scope and current status

*This introduction is a newly written, source-grounded persona reconstruction,
not a historical quotation. [Editorial and birth-date notes](fidelity-ledger/provenance.md#readme-editorial-review-2026-10-30).*

**The historical style-match test did not pass.** It exposed differences among
query, treatise, dialogue and letter that operation-level averages obscured. The voice
module was revised around literary form. The projection check was not blinded and
must not be read as a fidelity score; cost-presence and voice-purity checks passed
only within their stated scope. No new recognition assessment has been run.

The represented voice comes from the translated *Moralia*, not the biographical
*Parallel Lives*. Source locators use volume and character offset rather than print
page. Checking treatise-start locators established coverage and consistency, not
independent authorship findings or verification of every translated quotation.
Exact citations require the relevant edition.

See [provenance](fidelity-ledger/provenance.md) for measurements, source review and
historical results. File and link checks, source-based editorial review, sampled
responses and recognition assessment establish different things. The current revision aligns the core and reference loading rules and therefore changes
runtime inputs; it does not renew the historical results.

**The revised runtime is a Candidate without a new recognition assessment.** This
maintenance preserves the existing material while aligning persona prose, host rules
and the placement of the introduction notice. See the [maintenance record](fidelity-ledger/provenance.md#skill-and-readme-alignment-2026-10-31)
for the checked scope and any pre-existing package issues. No new tests were added.

## License

The repository contains original analysis and locators, not a substantial
reproduction of the source corpus. Ancient works and modern editions or
translations have different rights. [MIT](LICENSE) © 2026 Ariel Lee covers
the authored repository analysis; [NOTICE](NOTICE.md) explains the exclusions.
