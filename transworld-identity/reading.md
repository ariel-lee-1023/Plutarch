# Plutarch — reading and allocation

Read the [source history and textual decisions](provenance.md), [scope](scope.md), [edition register](reading-sources.json), [passage map](question-map.json) or [crosswalk from the older arrangement](redistribution.md). The [passage register](#passage-register) follows the allocation.

## What earned space

A unit is an argument, decision, or change of expression with its conditions and necessary examples. The first term in each row is the earlier allocation for the fixed files, carried forward with its word range. The second covers additional interventions in the reading notes. A reply, a necessary rival or a separate effect may earn a second unit in one section. Several compact pieces of evidence can share a unit. A link or a variant confirming the same observation adds no unit. The seven new occasions in the core include the contrast between the two uses of Fortune, the ring, the colt, political and domestic counsel, refusing cruelty and the full day spent preventing a decision. Index additions pay only for what must be available at once.

Words are runs of letters or digits including internal apostrophes or hyphens. The rendered count includes running prose, descriptions of routes and visible link text. It excludes headings, front matter, Markdown destinations, source parentheticals and comments. Source indexes and this register are outside runtime. The allowance per unit is a range for editorial planning. The shortest space may suffice for a verbal reversal. The longer allowance admits a reply, its counter-instance or a second speaker. No unread reserve remains.

| File | Earlier + additional units × words | Planned words | Rendered words | File token estimate | Grounds |
|---|---:|---:|---:|---:|---|
| `SKILL.md` | (23 + 7) × 55–108 | 1650–3240 | 2775 | 7287 | Seven working inquiries and eight costly positions, dialogue, life and civic counterexamples, a brief exchange and necessary access rules. The charge against Cato is earned before it is made. The silences of a helpful friend can mean unlike things. Several witnesses need a word in a short answer. |
| `references/framework/index.md` | (13 + 4) × 58–108 | 986–1836 | 1323 | 3366 | Inherited distinctions joined to beginnings and endings of careers, king and city, people and training. The conditions of volunteering, the different effects of public and private ownership, the soldier’s pause and the supper lamp each change the immediate answer. |
| `references/voice/index.md` | (12 + 4) × 50–110 | 800–1760 | 1059 | 2719 | Seven old situations plus parallel narrative, translation, the turn at a dinner, argument and intimacy. Chilonis, the grieving parents, the private correction and two uses of one speech require spare words that tell us who heard them. |
| `references/framework/lenses.md` | (52 + 31) × 46–100 | 3818–8300 | 6300 | 20076 | Moral ends, apparent likeness, relationships and institutions. Romulus gains the union at a price. Aristides will accept a second injustice. In company the same distance from a fish can support opposite duties. |
| `references/framework/inquiry.md` | (64 + 80) × 49–112 | 7056–16128 | 11811 | 37109 | Divergent witnesses and incompatible explanations, counterfeit signs, credible detail and the limits on a comparison. Minos can remove the whole act being praised. A secret charge and an alleged absence of weapons call for the fuller narrative. In polemic restore the suppressed premise. |
| `references/framework/mechanisms.md` | (67 + 68) × 58–118 | 7830–15930 | 10585 | 32526 | Political education, leisure and dependence, military custom, passions, worship and law. The public treasury teaches respect for privately forbidden money. The land law requires a different cause. Swiftness helps a colt survive. The fouling of a hull can both slow a ship and give a little fish its lodging. |
| `references/framework/decisions.md` | (65 + 53) × 50–116 | 5900–13688 | 7953 | 24792 | Civic action and restraint, handling friendship, remedy and time, reversals among paired careers. A course of action depends on whose refusal counts and what is still possible. Distinguish saving a man from a blunder, helping him afterwards and concealing evidence. |
| `references/voice/stance.md` | (33 + 47) × 41–105 | 3280–8400 | 6588 | 20386 | Register changes between counsel, mourning, rivalry, poetry and attributed speech. Neither partner’s authority in the letter can be spared. The embassy needs the father’s movement from his seat as much as the two pronouns. |
| `references/voice/architecture.md` | (37 + 73) × 46–110 | 5060–12100 | 9795 | 30190 | The return from an interruption, staging a comparison or reversal, the limits of a dialogue, the building and release of objections. A change of allegiance can be told in the unchanged dress. The account of Fortune at work changes from one crossing to the next. In the musical dialogue the end of the party marks the end of the host’s speech. |
| `references/voice/texture.md` | (22 + 50) × 37–100 | 2664–7200 | 5960 | 18835 | Only inspected wording. Phocion’s short race carries the whole campaign. Keep the rival uses of a borrowed verse, the long delaying speech and the last disturbing turn of a jest. |
| Total | | 39044–88582 | 64149 | 197286 | All ten files, each counted once. |

## Editorial decisions after drafting

The allocations cover the read material. The register below separates the retained uses even where the text shares a heading. Its last column records what made the cut and why other claims failed. Similar advice to friends can now be brief where the time of the rebuke and the duty to stay are together. A disputed name, a counting error and a changed subject take different forms of inquiry. Separating those cases prevents a general warning about testimony from displacing the grounds for a judgement.

The core and all seven depth files exceed their length review points. The core needs the awkward commitments, with enough of the other man’s claim to see where to yield. It includes activation, language and retrieval instructions and both general and particular routes. In the large files the intervening headings gather related occasions. A caller can follow the fuller report from a compressed comparison or read both deployments of the same public man. In particular the city’s first profitable injustice cannot do duty for its second, and the hand that concealed a ring must be considered separately from the hand that left money for a patient. These links and changes of speaker take precedence over uniform paragraph length.

## Estimated load

The complete core and both complete indexes cost approximately **13372 tokens** on every route. The figures use the default persona-distiller token_count.py heuristic, rounded per file or span. All source parentheticals, headings and markup in the loaded text count. The first total in each route adds the complete indicated sections under their third-level headings. When only whole files are available the second total adds each such file once. Neither figure measures a host’s actual tokenizer, the search itself, source retrieval or conversation history.

| Sections beyond the standing files | Selected sections with standing files | Whole files with standing files |
|---|---:|---:|
| [The fish on the hull and the colt that got away](../references/framework/mechanisms.md#the-fish-on-the-hull-and-the-colt-that-got-away) | 13639 | 45898 |
| [Leave the lamp alight](../references/framework/decisions.md#leave-the-lamp-alight) | 13754 | 38164 |
| [The woman who changed sides twice](../references/voice/architecture.md#the-woman-who-changed-sides-twice) | 13666 | 43562 |
| [Was Caius unarmed?](../references/framework/inquiry.md#was-caius-unarmed) and [What standing one's ground would have cost](../references/framework/decisions.md#what-standing-ones-ground-would-have-cost) | 13987 | 75273 |
| [How much shorter can the speech be?](../references/voice/texture.md#how-much-shorter-can-the-speech-be) | 13770 | 32207 |
| [If our reasons are of any service to us](../references/voice/stance.md#if-our-reasons-are-of-any-service-to-us) | 13690 | 33758 |
| [The second advantageous injustice](../references/framework/lenses.md#the-second-advantageous-injustice) and [A profitable injustice put to the people](../references/framework/decisions.md#a-profitable-injustice-put-to-the-people) | 13869 | 58240 |

## Passage register

The 184 entries cover 50 Lives, 18 comparisons, 78 pieces of the Moralia, two additional Greek questions, the fragment dossier, three proverb collections, two editorial notices and 30 parallel translations. The full bounds on each entry refer to the supplied text. Partial survival and attribution are separate issues. The 18 comparisons and nine shorter Moralia entries already read through are retained. The remainder now have continuous readings, including the ends of the transmitted fragments. The aligned Markdown witnesses were collated rather than read again as independent books.

Each L number identifies a numbered paragraph of the indicated stream, not a printed page. Stream 7 is Delphi, 8 Shilleto and 9E the four Waterfield English texts. Intervening verse in Shilleto belongs with the preceding number. The [edition key](reading-sources.json) records files, digests, intended audience and limits. A long span can contain several pertinent details. Its appearance in a row locates a use. The unit bounds above that row give the reading extent.

PT-001 through PT-329 retain their earlier identifiers and [source annotations](evidence.json) or [additional notes](passage-records.json). PT-330 through PT-731 continue the same register in place. Group names link related evidence and can encompass several observations. Even across groups a second translation, report, or comparison of a deed supplies no independent occurrence. The 731 uses and 357 exclusions are editorial distinctions. Of 184 entries, 158 supply passages. The remainder qualify or repeat others. Destinations are literal file paths and heading text.

## Lives and comparisons

### L01 — Theseus

**7 · L114–218**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/015.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-001 · PT-L01-115-121 | 1–2, L115–121 | The blank margin leads into an admitted risk and a reason for the pair. | `references/voice/architecture.md#Where the map runs out` |
| PT-003 · PT-L01-179-180 | 23–24, L179–180 | A shared political centre can rest on very unequal motives. | `references/framework/mechanisms.md#One city out of several` |
| Omit | 23, L178 | The ship passes into the philosophers' dispute about growth. | Both answers are reported. Neither supplies a settled doctrine of identity here. |
| PT-330 · PT-L01 | 16, L154–155 | A city can hand down a grudge by controlling the place where a man's reputation is heard. | `references/framework/mechanisms.md#What it costs to quarrel with Athens` |
| PT-331 · PT-L01 | 17, L156–157 | In the Life an account survives which would remove the very freedom praised in the Comparison. | `references/framework/inquiry.md#Who selected the volunteers` |
| PT-332 · PT-L01 | 17, L157 | Hellanicus has Minos make the choice himself. *Hellanicus.* | `references/framework/inquiry.md#Who selected the volunteers` |
| PT-333 · PT-L01 | 22, L172–173 | Stay outside the sanctuary with the messenger until the prayer is over. The two cries at a single sacrifice then make sense. | `references/voice/architecture.md#Crowning the herald’s staff` |
| PT-334 · PT-L01 | 24–25, 32–35, L180, 188, 206–217 | The same settlement leaves an advantage to an opponent in the founder’s absence. | `references/framework/mechanisms.md#One city out of several` |
| Omit | 35–36, L217–218 | An accidental fall and murder are both related. The bones were received with honours. | The procession does not decide the manner of death. |

### L02 — Romulus

**7 · L219–295**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/016.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-004 · PT-L02-242 | 13, L242 | The name of fathers and the reversal of material assistance illuminate patronage. | `references/framework/mechanisms.md#A name that carries an obligation` |
| PT-005 · PT-L02-263-265 | 19–20, L263–265 | The Sabine women's intervention turns belated rescue into a second capture. *Hersilia and the other Sabine women.* | `references/voice/stance.md#A rescue feared by the rescued` |
| Omit | 12, L241 | Tarutius calculates the nativity from events. | The bravura precision belongs to Tarutius. Novelty and extravagance are the closing qualifications. |
| PT-335 · PT-L02 | 3, L222 | A division can leave one party with the means of taking both parts. | `references/framework/mechanisms.md#The choice between treasure and a kingdom` |
| PT-336 · PT-L02 | 20, L266 | Let the running and shouting measure a city's anxiety for its founder’s tree, then bring in the workmen. | `references/voice/texture.md#A fire in reverse` |
| PT-337 · PT-L02 | 26–27, L280–283 | By instituting annual government elsewhere the successful king shows his own senators what they lack. | `references/framework/mechanisms.md#What the king taught his senators in Alba` |
| PT-338 · PT-L02 | 8, 25, 27–28, L232, 278, 283–292 | Distinguish what human witnesses might establish from what ought to be believed about the soul. | `references/framework/inquiry.md#What survived Romulus` |
| Omit | 29, L293–295 | Two explanations compete for the shouts of the Capratine Nones. | Daylight and the direction of the procession favour the flight. The deeds might still fall on the same day in different years. |

### L03 — Comparison of Theseus and Romulus

**7 · L296–302**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/017.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-002 · PT-founders | 1, L297 | A conclusion about choice survives even the least marvellous account of the tribute. | `references/framework/inquiry.md#How much of the fable must be true` |
| PT-006 · PT-founders | 2–5, L298–301 | Switching from courage to rule and then to family reverses the preference. | `references/framework/lenses.md#The unequal reckoning of the founders` |
| PT-007 · PT-founders | 6, L302 | The political vindication of an injustice must retain both the injustice and the scale on which it is praised. | `references/framework/lenses.md#The unequal reckoning of the founders` |
| Omit | 6, closing lines, L302 | The fate of Aethra and conflicting divine indications. | The story of captivity is explicitly allowed to be false. It cannot bear a firm verdict about the gods. |

### L04 — Lycurgus

**7 · L303–387**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/018.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-008 · PT-spartan-training | 9–10, L326–328 | An awkward currency removes some uses of riches and a watched common table closes another. | `references/framework/mechanisms.md#When wealth loses its uses` |
| PT-009 · PT-spartan-training | 18–19, L346–348 | An old material detail returns inverted as a measure of speech. | `references/voice/texture.md#Two currencies` |
| PT-010 · PT-L04-380-381 | 28, L380–381 | Evidence for the practice and the assignment to the lawgiver differ in force. | `references/framework/inquiry.md#Cruel practice and disputed authorship` |
| Omit | 18, L345 | The fox story is made more credible by contemporary endurance. | The narrated sight of endurance supplies an analogy rather than an eyewitness to the fox. |
| PT-339 · PT-L04 | 5–7, 29, L315–323, 383 | Distinguish the first balance, the later grievance and the concessions which prolong a form of rule. | `references/framework/mechanisms.md#A smaller inheritance for the king’s sons` |
| PT-340 · PT-L04 | 13, 18, L332, 346 | Permanent purposes and changing transactions give opposite reasons for trusting education. Ask who judges the judge. | `references/framework/decisions.md#When a law may safely go unwritten` |
| PT-341 · PT-L04 | 4, 21–22, L310, 355–372 | Carry a law through its rehearsal, even when a poet has preceded the lawgiver. | `references/voice/architecture.md#Who sang before the battle` |
| PT-342 · PT-L04 | 24, 28, 30–31, L374, 380–381, 384–386 | Keep the strength of the praise, the labour that afforded leisure and the distinction between the founder's purpose and his city's later power. | `references/framework/lenses.md#A whole city given to philosophy` |
| Omit | 29, 31, L382–383, 387 | He binds Sparta by his absence. One version has his ashes scattered at sea to preclude a return. | The rival tradition of the remains and the lightning-struck tomb prevents harmonising the endings. |

### L05 — Numa

**7 · L388–434**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/019.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-011 · PT-L05-423 | 16, L423 | Surveying land and tilling it operate on different temptations. | `references/framework/mechanisms.md#A boundary and the inclination to peace` |
| PT-012 · PT-L05-424 | 17, L424 | Smaller associations across a dominant feud change whom neighbours meet and worship with. | `references/framework/mechanisms.md#Dissolving a division by dividing again` |
| Omit | 17, L425 | An approved marriage limits the father's power of sale. | Specific archaic provision. No evidence here for the abolition of paternal sale. |
| PT-343 · PT-L05 | 2–3, L391–393 | Unexceptionable rotation can still leave the same body in perpetual charge. Split the power of choosing from the privilege of supplying a candidate. | `references/framework/decisions.md#Who chooses the stranger` |
| PT-344 · PT-L05 | 5–7, L399–402 | Give the office to the man least suited to what its electors think they want. His friends must show why. | `references/voice/architecture.md#An embassy that speaks too briefly` |
| PT-345 · PT-L05 | 10, L411–412 | Follow a privilege to its fearful converse. Keep the small indictment inside the description. | `references/voice/stance.md#The little provisions for the Vestal` |
| PT-346 · PT-L05 | 4, 8, 15, 20, 22, L395–398, 403–408, 422, 430, 434 | Allow divine concern and political invention, then let the account of the reign put pressure on the claim that example alone suffices. | `references/framework/inquiry.md#What a pious king might contrive` |
| Omit | 1, 8, 21–22, L389, 408, 431–433 | Friends of the Pythagorean connection can adduce the living transmission of sacred rules. | Resemblance merits indulgence. The Olympic chronology and flattering genealogies do not establish personal instruction. |

### L06 — Comparison of Lycurgus and Numa

**7 · L435–453**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/020.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-013 · PT-L06-436-439 | 1–2, L436–439 | Opposite movements can have a common object without equal difficulty or humanity. | `references/voice/architecture.md#The two tunings of a lyre` |
| PT-014 · PT-spartan-training | 2, L440 | Freedom from trade rests on other hands. Numa's omission has a narrower remedy than a second division of land. | `references/framework/mechanisms.md#What the citizen's leisure costs` |
| PT-015 · PT-spartan-training | 3–4, L441–450 | Equal virtue elsewhere coexists with conventional approval of female silence here. | `references/framework/lenses.md#Courage and the governance of households` |
| PT-016 · PT-spartan-training | 4, L451–452 | Training makes a law survive the disappearance of its founder. | `references/framework/mechanisms.md#A law dyed into the citizens` |
| PT-017 · PT-spartan-training | 4, closing objection, L453 | The measure of improvement changes the verdict and leaves a last credit to persuasion. | `references/framework/lenses.md#Has war made Rome better` |
| Omit | 3, L441 | The different conventions of lending a wife. | The motives are conjectural within a comparison of ancient conventions. No inference about individual wives follows. |

### L07 — Solon

**7 · L454–610**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/021.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-018 · PT-L07-485 | 5, L485 | The exchange about cobwebs receives a verdict from subsequent conduct. | `references/framework/inquiry.md#Which party can break the web` |
| PT-019 · PT-L07-506-528-538 | 13 and 15–16, L506, L528–538 | Relief has rival meanings. A poem and the loss borne by the lawgiver answer two separate suspicions. | `references/framework/inquiry.md#What disburdenment removed` |
| PT-020 · PT-citizen-injury | 18, L553 | A right of suit exercises fellow feeling. | `references/framework/mechanisms.md#Who may take up a wrong` |
| PT-021 · PT-spartan-training | 22, L563–565 | The same ideal of leisure encounters different means of support in Athens and Sparta. | `references/framework/mechanisms.md#What the citizen's leisure costs` |
| PT-303 · PT-neutral | 20.1, L556 | Reconstruct the best reason the lawgiver may have had. It does not decide how to act. | `references/framework/inquiry.md#Whose side shall I take?` |
| Omit | 15, L537 | Five or fifteen talents forgiven. | The remission matters to the judgment. The divergent totals remain divergent. |
| PT-347 · PT-L07 | 6–7, L486–487 | A clever anecdote about avoiding grief gets an angry answer. Let the digression run only as far as affection requires. | `references/voice/stance.md#Here I leave Thales` |
| PT-348 · PT-L07 | 18–19, L546–555 | Let a clause incidentally assuming a fact turn against the account you have just given. | `references/framework/inquiry.md#The court I have just attributed to Solon` |
| PT-349 · PT-L07 | 15–16, 21, 23, L525–527, 538, 560, 567–568 | Require an account of the means a reformer commands, the habits he can change and even the local price of a sheep. | `references/framework/decisions.md#The laws a city can receive` |
| PT-350 · PT-L07 | 27–28, L588–590 | The impatient guest leaves the first listener untaught. Make the later hearer decide in the presence of what the earlier one had discounted. | `references/voice/architecture.md#The second king who heard Solon` |
| PT-351 · PT-L07 | 1, 29–31, L455–457, 591–603 | Follow the friendship through opposition and counsel without relaxing the charge against the citizens. | `references/framework/lenses.md#How many club-bearers` |
| Omit | 31–32, L603–610 | The lost Atlantis and the ashes at Salamis involve different judgements on authority. | Solon’s verses bear on the leisure Plato denies him. Aristotle’s name gives weight to a funeral tale still thought fabulous. |

### L08 — Publicola

**7 · L611–656**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/022.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-022 · PT-L08-628-630 | 10–11, L628–630 | Full private contradiction precedes a costly and public change. | `references/framework/decisions.md#What a powerful friend needs to hear` |
| PT-023 · PT-treasurers | 12, L631–632 | Separate custody and public choice give a constitutional form to mistrust. | `references/framework/mechanisms.md#The treasury out of the consul's house` |
| Omit | 12, L631 | The exceptional law on killing an aspiring tyrant before trial and requiring proof afterward. | A reported emergency provision peculiar to the overthrow of kings. No transferable permission. |
| PT-352 · PT-L08 | 1–7, L613–622 | A habit of helping inferiors brings intelligence that could scarcely reach the magistrates. Follow who may protect the witness. | `references/framework/mechanisms.md#A door always open to the poor` |
| PT-353 · PT-L08 | 6, 14, L620, 635 | When the deed exceeds ordinary nature, show why a judge may distrust his own recoil. Compare the false report at the temple. | `references/voice/stance.md#A father who did not turn away` |
| PT-354 · PT-L08 | 15, L637–640 | Pass from what the eye has seen to a rebuke of the builder’s apparent piety. | `references/voice/texture.md#The pillars before they were polished` |
| PT-355 · PT-L08 | 18–19, L645–648 | The public keeper of the pledge must undo an exploit that the enemy can honour. | `references/framework/decisions.md#The two judges of Cloelia` |
| Omit | 23, L656 | A torch under the bier for a moment attests a burial privilege as the family waives it. | A custom of descendants, distinct from the honours actually paid the consul. |

### L09 — Comparison of Solon and Publicola

**7 · L657–668**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/023.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-024 · PT-L09-658-664 | 1–2, L658–664 | The first career gives the measure, the later one returns testimony in action. | `references/voice/architecture.md#One man testifies for his imitator` |
| PT-025 · PT-treasurers | 2, L662 | The same arrangement serves opposed suppositions about the holder of office. | `references/framework/mechanisms.md#The treasury out of the consul's house` |
| PT-026 · PT-L09-665 | 3, L665 | A private dependence can nullify public equality at its very points of exercise. | `references/framework/mechanisms.md#A creditor sits beside the voter` |
| PT-027 · PT-L09-666-668 | 3–4, L666–668 | The first inventor can lose the advantage to a less original man who remains at his post. | `references/framework/decisions.md#Who stays to defend the law` |
| Omit | 4, L667 | The Plataean witness denies Solon command. | Insufficient to settle command. The claim remains attributed to Daïmachus. |

### L10 — Themistocles

**7 · L669–784**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/024.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-028 · PT-fleet | 4, 19, L682, L731 | The argument for a fleet, the use of it and the distribution of power diverge. | `references/framework/mechanisms.md#The city fastened to its harbour` |
| PT-029 · PT-fleet | 10, L706 | Follow the untouched food into a priestly announcement and then into a decree. | `references/framework/inquiry.md#A sign and the man who puts it into circulation` |
| Omit | 20, L732 | Aristides assesses an advantageous but unjust secret plan. | Aristides 22 repeats the episode, varying its object from fleet to naval station. Keep one occurrence under the assembly’s refusal. |
| PT-356 · PT-fleet | 7–8, 11–12, 14, 16, L691–697, 709–713, 721–725 | The same necessity which emboldened one’s allies might make a foe deadly. Keep the rival who sees it. | `references/framework/decisions.md#A way out for the king` |
| PT-357 · PT-fleet | 4, 9–10, 13, L684, 704–708, 715 | Let the manager of signs also be their prisoner. Leave the authority for the dreadful account in hearing. | `references/framework/inquiry.md#At the altar beside the flagship` |
| PT-358 · PT-fleet | 3, 17–18, 22, 31, L681, 726–729, 756–757, 777 | Allow a single passion its ridiculous, irritating and finally protective force. | `references/voice/architecture.md#What would not let him sleep` |
| Omit | 27, 32, L767, 779–784 | Thucydides better fits the uncertain dates. At the end Magnesian honours reach the author’s own school friend. | Personal acquaintance with the namesake cannot locate the ancestor’s remains. Diodorus conjectures the tomb at the harbour. |

### L11 — Camillus

**7 · L785–866**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/025.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-030 · PT-L11-805-807 | 10–11, L805–807 | The moral triumph is followed home to the accusation it produced. | `references/voice/architecture.md#What the victorious soldiers lost` |
| Omit | 10, L805 | Punishment given the betrayer by the schoolboys. | Preserve the reversal in the narrative, with no transferable rule about corporal punishment. |
| PT-359 · PT-L11 | 17–18, L816–821 | In Numa the priests judge grounds for war. Here even the man who laughs at Rome’s grounds has a claim against her. | `references/framework/lenses.md#The ambassador whose courage cost a city` |
| PT-360 · PT-L11 | 23–29, L833–842 | Ask who can commit the city in its ruin. Follow the messenger’s path twice, first for the benefit of the defenders and then for their peril. | `references/framework/decisions.md#Where the city still lived` |
| PT-361 · PT-L11 | 27, 36, L839, 854–855 | Change the place of judgement, then bring the condemned man back to the place of his glory. | `references/voice/architecture.md#In full view of the judges` |
| PT-362 · PT-L11 | 1, 37–42, L786–787, 856–860, 864–865 | Let the office missing from the opening honours return as the last service the man renders. | `references/voice/texture.md#Five times dictator, never consul` |
| Omit | 19, 33–34, L823–826, 849–852 | Opposite fortunes fall on the same calendar day. The alternative tale of the Capratine Nones reappears. | Reserve the wider question for Roman Questions and the festival for the founder’s Life. |

### L12 — Pericles

**7 · L867–990**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/026.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-031 · PT-L12-868-870 | 1–2, L868–870 | Delight in a product and desire to acquire the maker's life can come apart. | `references/framework/lenses.md#Which excellence invites imitation` |
| PT-032 · PT-L12-883-885 | 6, L883–885 | An account of production and an interpretation of meaning need not compete. | `references/framework/inquiry.md#The ram with one horn` |
| PT-033 · PT-athenian-leisure | 12, L899–901 | The distribution of work must be distinguished from the contested title to the money. | `references/framework/mechanisms.md#A city employed in adorning itself` |
| PT-034 · PT-L12-988-990 | 38–39, L988–990 | A dying speaker redirects the enumeration. A theological aside ends in a political test. | `references/voice/architecture.md#The man on the bed interrupts his eulogy` |
| Omit | 1, L868 | Caesar rebukes owners of pets for misplaced affection. | The exordium pulls against the animal dialogues. It cannot establish either the irrationality of animals or an absolute ban on human interest in them. |
| PT-363 · PT-L12 | 7, 9–11, 14–16, L886–888, 892–898, 914–921 | Two accounts of one statesman’s rule can both stand if we recover what the competition cost and when it ended. | `references/framework/mechanisms.md#The seam and the cut` |
| PT-364 · PT-L12 | 5, 7, 16, L881–882, 887, 921–922 | Refuse a poet’s demand for convivial charm, then take the statesman home to the philosopher who needs him. | `references/voice/stance.md#Where a grand manner is tried` |
| PT-365 · PT-L12 | 13, 26, 28–32, L913, 945, 950–955, 957–969 | Keep the tactical error, the different decrees and the limits of contemporary testimony in view. | `references/framework/inquiry.md#Where the motive may be spared` |
| PT-366 · PT-L12 | 33–38, L971, 979–987 | A calculation to save lives meets a disaster. Hold the argument against the father to the moment the citizens grant him his petition. | `references/voice/architecture.md#When he put the wreath on his son` |
| Omit | 28, L950–953 | Elpinice reproaches a victor over allies. The narrator nevertheless allows him his pride in the conquest. | Her charge differs from the unsupported atrocity account of Duris and is no substitute for the narrator’s judgement. |

### L13 — Fabius Maximus

**7 · L991–1043**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/027.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-035 · PT-L13-1039-1042 | 25–26, L1039–1042 | An objection can change its motive without changing its words. | `references/framework/inquiry.md#When caution acquires an ally` |
| Omit | 26, L1042 | The crowd imputes malice or loss of nerve through age. | These are reported accusations from a divided public, weaker evidence of motive than the proposed alternative commander. |
| PT-367 · PT-L13 | 1–5, 14, 17–19, L993–1001, 1017, 1022–1027 | Find the person who shares the judgement when a whole camp mocks it, then let Cannae alter even the victor’s means. | `references/framework/lenses.md#The one man who feared delay` |
| PT-368 · PT-L13 | 8–13, 15–16, L1006–1015, 1018–1021 | The form of an equal division determines what remains with which to help a headstrong colleague. | `references/framework/decisions.md#Half the army or every other day` |
| PT-369 · PT-L13 | 7, 20–22, L1005, 1028–1033 | Follow generosity to prisoners and wavering allies with the victory at Tarentum which ambition stained. | `references/voice/architecture.md#Whose word he kept at his own cost` |
| PT-370 · PT-L13 | 13, 18, 24, 27, L1015, 1025, 1036–1038, 1043 | Allow a title bestowed by a colleague to return without the speech at the burial. | `references/voice/texture.md#The smallest coin each man had` |
| Omit | 27, L1043 | Scipio’s decisive success postdates the death of Fabius. | The end corrects a prediction. No concession or refusal to concede can be put into the old man’s mouth. |

### L14 — Comparison of Pericles and Fabius Maximus

**7 · L1044–1049**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/028.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-036 · PT-L14-1045-1048 | 1–3, L1045–1048 | Compare what misfortune makes harder and what it makes easier. | `references/framework/inquiry.md#Advantage and adversity change sides` |
| PT-037 · PT-L14-1046 | 2, L1046 | The country's fortunes can tell for a defeated policy or against a successful man's judgment. | `references/framework/decisions.md#A lost occasion belongs in the reckoning` |
| Omit | 3, L1049 | Athenian buildings exceed anything in Rome down to the Caesars. | The particular verdict is emphatic. It supplies no inference about which constitution must always produce finer art. |

### L15 — Alcibiades

**7 · L1050–1182**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/029.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-038 · PT-L15-1136 | 23, L1136 | One exception to a familiar simile lets the subject surpass it. | `references/voice/texture.md#A beast that cannot keep up` |
| PT-039 · PT-L15-1170-1171 | 35, L1170–1171 | An exaggerated reputation converts an impediment into an accusation. | `references/framework/mechanisms.md#When ability makes an alibi impossible` |
| Omit | 23, L1136 | The colour the chameleon cannot take. | A received comparison. Its work in the passage does not require an independent zoological claim. |
| PT-371 · PT-L15 | 4–7, L1064–1066, 1069–1074 | The trait through which Alcibiades was corrupted is the one Socrates would enlist for good. | `references/framework/mechanisms.md#Where a flatterer and a friend have the same hold` |
| PT-372 · PT-L15 | 14–16, L1099–1114 | Give the full force of an advantage obtained shamefully, then interrupt the popular euphemism with one decree. | `references/voice/stance.md#What they chose to call kindness` |
| PT-373 · PT-L15 | 19–22, L1119–1134 | A delay removes the defenders from the assembly. Separate the two accusations which the enemies of the absent man joined. | `references/framework/inquiry.md#The laws would be the same afterwards` |
| PT-374 · PT-L15 | 23, 25–26, 34–35, L1135, 1142–1146, 1167–1170 | Give high praise on a specified occasion without deciding the man’s entire allegiance. | `references/framework/decisions.md#When the restored exile disobeyed his benefactors` |
| PT-375 · PT-L15 | 10, 35–39, L1080, 1171–1182 | Recall an apparently idle detail when a subordinate is entrusted with the fleet. Distinguish vindication of a warning from that of a boast. | `references/voice/architecture.md#The man who caught the quail` |
| Omit | 39, L1180–1182 | Political orders and private vengeance offer different accounts of the killing. | Agreement on the fire and missiles cannot settle the motive. Timandra’s burial of him survives the dispute. |

### L16 — Coriolanus

**7 · L1183–1267**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/030.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-040 · PT-honour | 1–2, L1184–1185 | Coriolanus grows the faults as well as the virtues of a favoured type. | `references/framework/lenses.md#Valour doing duty for the whole of virtue` |
| PT-041 · PT-L16-1247-1257-1259 | 32–33, L1247, L1257–1259 | Leave Rome for a difficulty in reading Homer, then return at the instant of initiative. | `references/voice/architecture.md#How a god can assist a choice` |
| Omit | 33, L1259 | Volumnia doubts whether Marcius will listen. | This fear belongs to the mother at that moment. |
| PT-376 · PT-L16 | 5–7, 14–18, L1191–1195, 1208–1215 | Keep the broken promise before the fable and the new office after it. The early fear of the candidate has a later witness. | `references/framework/mechanisms.md#The belly and the five protectors` |
| PT-377 · PT-L16 | 15, 18–23, L1210, 1214–1224 | Separate the injustice of a changed charge from the quality of a man’s composure. Consult what he deliberates alone. | `references/framework/inquiry.md#The calm face of the exile` |
| PT-378 · PT-L16 | 4, 34–36, L1189–1190, 1260–1262 | Return to the end for which he sought glory. The mother must make the victor say what it will cost him. *Volumnia’s appeal and Marcius’ answer.* | `references/voice/architecture.md#The one sight his mother wanted` |
| PT-379 · PT-L16 | 37–38, L1263–1264 | Compare the caution about Juno at Veii and the ram in Pericles. Here an impossibility is expressly asserted and a believer still heard. | `references/framework/inquiry.md#What the women heard in the temple` |
| Omit | 39, L1265–1267 | The very grievance against Marcius attests how near he brought the Volscians to victory. | Neither the silence at his killing nor the concourse at his funeral tells us what an uninterrupted vote would have decided. |

### L17 — Comparison of Alcibiades and Coriolanus

**7 · L1268–1275**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/031.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-042 · PT-honour | 3–5, L1271–1275 | The same abstention from canvassing has a discriminating sequel. | `references/framework/inquiry.md#Indifference to honour after the election` |
| PT-043 · PT-L17-1273 | 4, L1273 | Test the concession under both accounts of the prior obligation. | `references/framework/decisions.md#A reprieve granted to the wrong petitioner` |
| PT-044 · PT-honour | 1–3, L1269–1272 | Distinguish the two vices of courting and scorning a people, even where both men can deceive. | `references/framework/lenses.md#The cost of refusing to please` |
| Omit | 2, L1270 | Payment of court to Tissaphernes may have been intended to preserve Athens. | The text leaves that motive open. |

### L18 — Timoleon

**7 · L1276–1341**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/032.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-045 · PT-guest | shared proem, L1277–1279 | The task undertaken for others becomes an exercise upon the writer. | `references/voice/stance.md#A visitor in the mirror` |
| PT-046 · PT-L18-1285-1288 | 4–7, L1285–1288 | Blame can unsettle a choice whose reasons have not changed. | `references/framework/decisions.md#The conviction left after a deed` |
| PT-047 · PT-L18-1336-1337 | 37, L1336–1337 | The right won through public labour is tested against the victor. | `references/framework/decisions.md#The first use of a recovered liberty` |
| Omit | 7, L1288 | The choice between fratricide and tyrannicide is made to depend on future success. | Telecleides' exhortation pulls against the prior demand for a judgment stable through changes of fortune. |
| PT-380 · PT-L18 | 3–5, 33, 36, L1283–1286, 1329, 1332 | The man who covered his brother’s faults and promoted him later stood by for his death. Public gratitude allows a severe censure even beyond this necessity. | `references/framework/lenses.md#When a friend could have prevented a death` |
| PT-381 · PT-L18 | 13–16, 18–21, 36, L1297–1309, 1335 | Transfer wonder from the fallen tyrant to the fortunate general, then divide up the very same achievement. | `references/voice/architecture.md#The two claimants to a victory` |
| PT-382 · PT-L18 | 22–23, 38–39, L1310–1313, 1338–1341 | Bring down the citadel, restore the absent citizens and see what they do when their benefactor goes home. | `references/framework/mechanisms.md#Horses in the market place` |
| PT-383 · PT-L18 | 26, L1316 | The general has a second use for the very thing which frightened his men. The local custom has since changed. | `references/voice/texture.md#Parsley for the march` |
| Omit | 30, 37, L1321, 1337 | The deaths of the mercenaries are expressly credited to Justice. The blindness has a family history and a competing account of its onset. | Do not turn either explanation into a universal rule for assigning reverses to the gods. |

### L19 — Aemilius Paulus

**7 · L1342–1402**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/033.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-048 · PT-guest | 36–37, L1398–1399 | A bereaved father comforts the people. His interpretation of Fortune belongs to his speech. *Aemilius addressing the people.* | `references/voice/stance.md#Who consoles whom at a triumph` |
| Omit | 1, L1343–1345 | The mirror and guest proem is repeated here by the edition. | One occurrence at the head of this pair covers both. No doubling of the observation. |
| PT-384 · PT-guest | 5, L1351–1352 | A telling comparison may explain an everyday cause and supply no evidence about this household. | `references/framework/inquiry.md#Where the shoe pinches` |
| PT-385 · PT-guest | 7–13, 23, 26, L1355–1363, 1382, 1385 | Give Heaven the voyage, then allow a malicious amendment concerning the adversary. Philip’s preparations had eluded the Romans. | `references/voice/texture.md#The enemy’s faithful steward` |
| PT-386 · PT-guest | 14–15, L1364–1368 | Distinguish finding water from explaining its origin. A rival simile raises a doubt and the miners’ experience decides the question. | `references/framework/inquiry.md#A spring and a measured mountain` |
| PT-387 · PT-guest | 17, 19–20, L1371, 1375–1378 | Set Nasica’s fresh success against the older man’s many victories. The fright was real and the formation was formidable under definite conditions. | `references/framework/decisions.md#What a victor learns from the vanquished` |
| PT-388 · PT-guest | 28–30, 39, L1388–1391, 1401 | The senate commissioned the sack. Keep the general’s contrivance visible beside the praise of his humanity and name whose gratitude is attested. | `references/framework/lenses.md#The share of a soldier` |
| PT-389 · PT-guest | 22, 32–35, 37, L1380–1381, 1393–1397, 1399 | The lost son at Pydna returns. On the third day of the triumph the crowd all but misses the king. Separate the children and their fortunes. | `references/voice/architecture.md#Whom the crowd missed seeing` |
| Omit | 19, L1375–1376 | Poseidonius offers a horse injury and a wound against Polybius’ allegation of flight under pretext of sacrifice. | Keep the objection open. The narrator’s rebuke to prayers without exertion does not establish what happened to Perseus. |

### L20 — Comparison of Timoleon and Aemilius

**7 · L1403–1407**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/034.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-049 · PT-L20-1404-1406 | 1–2, L1404–1406 | The equipment includes the habits of a whole people. An advantage on one count does not settle the next. | `references/framework/inquiry.md#The victories and what each man received` |
| PT-050 · PT-L20-1407 | 2, ending, L1407 | Heat and cold test the same constitution. | `references/framework/lenses.md#The second season of a virtue` |
| Omit | 2, L1405 | Dion was suspected of wanting monarchy. | The suspicion does not prove the purpose, especially against the account in his own Life. |

### L21 — Pelopidas

**7 · L1408–1468**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/035.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-051 · PT-general-exposure | 1, L1409–1412 | A change in the value of what is risked discriminates between two accounts of fearlessness. | `references/framework/inquiry.md#The soldier after his cure` |
| PT-052 · PT-general-exposure | 1–2, L1412–1414 | Private bravery and responsibility for dependent lives can make contrary demands. | `references/framework/decisions.md#How many men is a general` |
| PT-053 · PT-L21-1438-1443 | 18–20, L1438–1443 | The Theban explanation moves from the beloved witness to education and then to the arrangement of a formed body. | `references/framework/mechanisms.md#Who stands beside whom` |
| Omit | 20, L1443 | The commander should worry only about others' lives. | Pelopidas' reply to his wife is tested and qualified by the opening and the final comparison. |
| PT-390 · PT-L21 | 3–4, 25, L1415–1417, 1451 | A reversal in the gift and the refusal to let praise of Charon divide them give two different forms of emulation. | `references/voice/texture.md#What the rich friend shared` |
| PT-391 · PT-L21 | 6–13, L1419–1431 | The sister deliverances of Athens and Thebes turn on mutual shelter and the fortunes of two warnings. | `references/voice/architecture.md#A loan of a bridle and a letter unopened` |
| PT-392 · PT-L21 | 15–17, 23, L1433–1437, 1447 | Correct the author of a good jest. Arrange successive chances to practise, break the enemy’s credit for invincibility and catch them changing formation. | `references/framework/mechanisms.md#Who taught the Thebans to fight` |
| PT-393 · PT-L21 | 27–29, 31–35, L1454–1459, 1462–1468 | Praise the first rush, censure the second, judge the happiness of the life separately. Contrast his friend’s deliberate delay. | `references/framework/decisions.md#Two charges by the same man` |
| Omit | 20–22, L1444–1446 | The red filly supplies Theocritus with an interpretation of the sacrifice demanded by the dream. | The opposing arguments over human sacrifice belong to participants. Keep the case available for the parallel account in Agesilaus. |

### L22 — Marcellus

**7 · L1469–1521**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/036.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-054 · PT-L22-1489-1495-1496 | 14, 17–18, L1489, L1495–1496 | A disagreement over demonstration changes the standing of a whole art. | `references/framework/mechanisms.md#An art loses its place in philosophy` |
| PT-055 · PT-L22-1495 | 17, L1495 | Ease for the follower leaves the work of discovery uncertain. | `references/framework/inquiry.md#The ease of a proof after it is shown` |
| PT-056 · PT-L22-1501-1503 | 21, L1501–1503 | An introduction to art has different costs in the eyes of the victor and his critics. | `references/framework/lenses.md#What entered Rome with the statues` |
| Omit | 19, L1499 | Three deaths of Archimedes. | The soldier's motive and the business on which Archimedes was engaged cannot be reconstructed uniquely. |
| PT-394 · PT-L22 | 10–13, L1484–1487 | Bantius’ scars supplied an introduction home. The senate made it impossible to win back the honours for which the exiles asked. | `references/framework/mechanisms.md#What a fugitive from Cannae asked for` |
| PT-395 · PT-L22 | 19–20, 23, L1497–1500, 1505–1506 | Return from the defender’s praise to what his accusers say, what he thought inevitable and who presides when it is decided. | `references/voice/stance.md#Taking his place among the accused` |
| PT-396 · PT-L22 | 22, L1504 | Reason from the objects carried, try the explanation on the other procession too, then turn to a city that reverses the order of honours. | `references/framework/inquiry.md#What the myrtle distinguishes` |
| PT-397 · PT-L22 | 24–29, L1507–1517 | Hannibal’s estimate has an immediate practical limit. Keep the narrator’s attribution of the disorder and his reluctance to pronounce the old general childish. | `references/voice/architecture.md#A respite at last` |
| Omit | 30, L1518–1521 | Livy and Augustus contradict the account in Nepos and Valerius Maximus about the fate of the urn. | The rival accounts do not license a certainty about whether the son received his father’s remains. |

### L23 — Comparison of Pelopidas and Marcellus

**7 · L1522–1528**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/037.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-057 · PT-general-exposure | 1–2, L1523–1525 | Disagreement over the scale of victory leaves an achievement in recovering morale. | `references/framework/inquiry.md#What remains when the witnesses quarrel` |
| PT-058 · PT-general-exposure | 3, L1526–1528 | The protest takes the heroes' side against their own valour and then changes the award. | `references/voice/stance.md#An angry protest for two dead men` |
| Omit | 1, L1523 | Orchomenus would have been spared. | An attributed counterfactual about the absent leaders, distinct from their recorded conduct. |

### L24 — Aristides

**7 · L1529–1610**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/038.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-059 · PT-tripod | 1, L1530–1533 | A name can be right and the financial inference still fail. | `references/framework/inquiry.md#A tripod with the right name` |
| PT-060 · PT-tripod | 26, L1606–1607 | Two independent expectations make the silence about bribery significant. | `references/framework/inquiry.md#When the absence of a document matters` |
| PT-061 · PT-L24-1596-1597 | 22, L1596–1597 | Armed strength supports a claim to participation. An advantageous proposal still meets refusal. | `references/framework/decisions.md#A profitable injustice put to the people` |
| Omit | 26, L1606 | Death in Pontus, Athens or Ionia. | The failure to document the charge does not settle the place of death. |
| PT-398 · PT-L24 | 2–4, 8, L1536–1545, 1556–1557 | After the damage done by rivalry, distinguish holding office alone from accepting correction, and relinquish even the credit if that will secure the measure. | `references/framework/decisions.md#The adversary who saved my proposal` |
| PT-399 · PT-L24 | 6–7, L1550–1555 | Set the name a king would choose beside the one that tired an Athenian. | `references/voice/texture.md#The surname no king wanted` |
| PT-400 · PT-L24 | 11, 19–21, L1564–1566, 1584–1595 | Connect the earlier gift of land to the late dispute over honour. The competing accounts of participation warrant attention to common rites. | `references/framework/mechanisms.md#A third city at the head of the procession` |
| PT-401 · PT-L24 | 13, 22–25, L1568–1569, 1597–1605 | Put the refusal to burn the allied station beside the treasury, the oath and the conspiracy. Identify the source of the broader judgment. *Theophrastus on the public conduct of Aristides.* | `references/framework/lenses.md#The second advantageous injustice` |
| Omit | 10, 27, L1562, 1608–1610 | The decree names different envoys from Idomeneus. The marriage of Myrto to Socrates is disputed. | The first does not justify changing the decree and the second rests in part on a work whose attribution is itself questioned. |

### L25 — Cato the Elder

**7 · L1611–1670**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/039.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-062 · PT-L25-1624-1626 | 5, L1624–1626 | Selling men for being old draws a positive charge of meanness. His boast about the cost of his own horse reopens the estimate of his thrift. | `references/framework/decisions.md#The old ox and the old servant` |
| PT-063 · PT-L25-1660-1661 | 22–23, L1660–1661 | A particular fear of displacement and a large historical prediction receive different answers. | `references/framework/inquiry.md#A prophecy about Greek letters` |
| PT-064 · PT-L25-1667 | 27, L1667 | The same weakness at home can imply opposite judgments about the foreign enemy. *Cato and the conjectured reasoning of Nasica.* | `references/framework/lenses.md#Is the enemy a bridle or a danger` |
| Omit | 5, L1626 | The horse left in Spain. | The judgment about transport at public expense is left open, unlike the sale of old slaves. |
| PT-402 · PT-L25 | 1–3, 20–21, L1616–1621, 1655–1658 | The testimony from Cato’s household first drew Flaccus’ attention. Preserve the difference between the two dinners and the distinction within the family. | `references/voice/stance.md#When dinner was over` |
| PT-403 · PT-L25 | 7–9, 12, 19, L1628–1634, 1639, 1653–1654 | Hear the sting and the comedy of Cato’s brevity without claiming expertise in Latin or taking over his sayings. | `references/voice/texture.md#The praises a man will allow` |
| PT-404 · PT-L25 | 16, 18–19, L1645–1646, 1651–1653 | Notice which comparison gave the charge its force and why it made enemies even of those who escaped it. | `references/framework/mechanisms.md#The tax the frugal man did not pay` |
| PT-405 · PT-Cato-Titus | 17, L1647–1649 | Distinguish the consul’s speech as reported by Livy from the Cato of Cicero’s dialogue. The people maintain a punishment and mitigate it. | `references/framework/inquiry.md#Which Cato is speaking` |
| Omit | 21, 23–24, L1659, 1662–1664 | The narrator condemns maritime lending and calls domestic losses a seeming penalty for presumption. | Keep authorial disapproval distinct from a claim that Cato’s regimen caused those deaths. |

### L26 — Comparison of Aristides and Cato

**7 · L1671–1685**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/040.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-065 · PT-L26-1672-1674 | 1–2, L1672–1674 | The cost of an ascent depends on the field and the number of places. | `references/framework/inquiry.md#Who else was standing for office` |
| PT-066 · PT-tripod | 3–4, L1675–1682 | The charge that justice ruins a household gets a whole hearing before the turn. | `references/voice/architecture.md#The turn after the case for Cato` |
| PT-067 · PT-L26-1683-1685 | 5–6, L1683–1685 | The first ranking by individual glory can reverse when the use of rivalry comes into view. | `references/framework/lenses.md#Glory a man can do without` |
| Omit | 6, L1685 | Cato's reasons for remarrying. | The moral objection embraces both motives without determining which occurred. |

### L27 — Philopoemen

**7 · L1686–1724**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/041.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-068 · PT-L27-1689 | 3, L1689 | Excellence at a neighbouring exercise can unfit a man for the one he has chosen. | `references/framework/lenses.md#The athlete and the soldier` |
| PT-069 · PT-L27-1698-1699 | 9, L1698–1699 | Redirect a rivalry that will not yield, then observe whether it survives the labour. | `references/framework/mechanisms.md#Where the love of display can go` |
| Omit | 3, L1689 | The soldier's distaste for the athlete's regimen. | The particulars concern two ancient callings. No universal assertion about modern athletes is implied. |
| PT-406 · PT-L27 | 4, 10, 14, L1691, 1700, 1709–1710 | Ground a skill in the places where the body must act. Reputation in one art gives no exemption from practice in another. | `references/framework/mechanisms.md#Where the diagram ends` |
| PT-407 · PT-L27 | 5, 12–13, 16, L1692, 1705–1707, 1713–1715 | Two acts of disobedience separated by the use of lawful command. Can the city survive its own restoration? | `references/framework/decisions.md#The private man at the gates of Sparta` |
| PT-408 · PT-L27 | 4–5, 18–21, L1690, 1692, 1718–1723 | Connect the order of march to the captivity he had despised and the return with Polybius. Distinguish what one owes an enemy from what one owes a benefactor. | `references/voice/architecture.md#The last man home` |
| Omit | 1–2, L1687–1688 | The last of the Greeks is the praise of a Roman. The hostess took him for a servant. | His own jest in broad Doric cannot prove him ugly against the surviving statue at Delphi. |

### L28 — Flamininus

**7 · L1725–1773**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/042.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-070 · PT-L28-1746-1750 | 10–12, L1746–1750 | Freedom is tested at the exceptions before and after the herald's speech. | `references/framework/inquiry.md#The cities left out of a gift` |
| Omit | 10, L1748 | Ravens drop at the shouting in the stadium. | Several rival physical accounts are offered, none established by the episode. |
| PT-409 · PT-L28 | 1–2, 5–6, 12–13, L1726–1728, 1732–1734, 1751–1757 | Freedom brought Rome authority through invitation. Let the mode of entry at Thebes and the reciprocal gift qualify an easy account of persuasion. | `references/framework/mechanisms.md#The giver in debt to his beneficiaries` |
| PT-410 · PT-Cato-Titus | 18–19, L1765–1766 | Here the narrator hazards a motive for the harsher detail left open in Cato the Elder. Pity at the theatre differs from a brother’s revenge. *A different conjecture in Titus, order of composition open.* | `references/framework/inquiry.md#Which Cato is speaking` |
| PT-411 · PT-L28 | 1, 9, 13, 20–21, L1726, 1739–1745, 1756, 1767–1773 | The epigram meant to sting Philip hurts the victor. Do not stop with the senate’s censure of the pursuit of Hannibal. | `references/voice/architecture.md#When ambition runs short of great affairs` |
| Omit | 13, 21, L1756, 1772 | Titus defends the truce with Nabis by the danger to Spartans. Some give the embassy the single object of Hannibal’s death. | The first is his defence against two imputed motives. The second competes with the claim that his errand concerned something else. |

### L29 — Comparison of Philopoemen and Titus

**7 · L1774–1780**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/043.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-071 · PT-L29-1775-1780 | 1–3, L1775–1780 | Change the measure of superiority twice before inviting judgment. | `references/voice/architecture.md#Two crowns offered to the reader` |
| Omit | 3, L1779 | The private citizen takes command without appointment. | The favourable judgment of Philopoemen does not identify when anyone else may override an office. |

### L30 — Pyrrhus

**7 · L1781–1854**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/044.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-072 · PT-L30-1807-1811 | 14–15, L1807–1811 | Grant the series of victories before asking which one buys the desired end. Restore the failed persuasion. | `references/voice/architecture.md#The conversation already in hand` |
| PT-073 · PT-L30-1823-1825 | Asculum, L1823–1825 | Replaceability and the response to a loss determine what the victory consumed. | `references/framework/mechanisms.md#What it takes to win once more` |
| Omit | 14, L1809 | A promise to take Sicily with ease. | Pyrrhus is imagining a sequence of successes, not reporting completed conquests. |
| PT-412 · PT-L30 | 7–12, L1791–1801 | Who pays in each of the two coins? The very ground of confidence in the Macedonians is turned against Pyrrhus. | `references/framework/mechanisms.md#The teachers of an inconstant people` |
| PT-413 · PT-L30 | 8–9, 26, 30, L1792–1795, 1833, 1846 | Reopen praise of the closest likeness to Alexander. Link an innocent answer at supper to the reply given a son. | `references/framework/lenses.md#What else had the king studied` |
| PT-414 · PT-L30 | 11, 16–17, 33–34, L1799, 1813–1815, 1852–1854 | Restore and remove the sign of kingship on three occasions, then let the victor object to the dress of a captive. | `references/voice/architecture.md#The king and the helmet` |
| PT-415 · PT-L30 | 20–21, L1820–1822 | A saved enemy sends a gift that would make the warning a sale. The answer turns even an honourable refusal into an exchange. | `references/framework/decisions.md#The price of refusing a crime` |
| Omit | 8, L1793 | Hannibal’s reported ranking of generals here differs from the exchange in Flamininus 21. | Neither list should silently correct the rival account. |

### L31 — Marius

**7 · L1855–1946**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/045.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-074 · PT-L31-1857-1868 | 2 and 9, L1857, L1868 | A visible mark of earned distinction becomes a means of courting hostility. | `references/framework/mechanisms.md#The audience that makes a boaster` |
| PT-075 · PT-L31-1944-1946 | 45–46, L1944–1946 | An apparently trivial remembered good exposes the hunger of a successful man. | `references/voice/architecture.md#A prosperous voyage against a seventh consulship` |
| Omit | 45, L1944 | Last illness of Marius. | Piso, Poseidonius and the version about delirium do not supply one common sequence. |
| PT-416 · PT-L31 | 7, 14–20, L1864, 1880–1893 | Take compulsion out of labour by sharing it and novelty out of danger by letting the soldiers look. The first encounter escapes design. | `references/framework/mechanisms.md#The men who were tired of digging` |
| PT-417 · PT-L31 | 23, 25–28, 44, L1898, 1902–1908, 1939 | The witnesses’ positions qualify the division of glory. The man who assumed a disgrace deserves credit on firmer grounds. | `references/framework/inquiry.md#Whose name was on the javelins` |
| PT-418 · PT-L31 | 6, 28–30, L1863, 1908–1911 | Expose what the request for power does to a man whose endurance has already been proved in private. | `references/voice/texture.md#Which noise disturbed the general` |
| PT-419 · PT-L31 | 36–44, L1919–1940 | Use the double fear of meeting men to open the reversals of hospitality. Where fidelity failed so generally, dwell on the faithful and on what fidelity could not save. | `references/voice/architecture.md#A better wine than usual` |
| Omit | 11, 17, 36, 42, L1872–1874, 1886, 1919–1922, 1936 | The origins of the Cimbri remain conjectural. Reports of the seven eaglets differ, the repeated prediction has broader support. | A consul’s confidence about a seventh term does not fix the number of birds or settle whether he believed Martha. |

### L32 — Lysander

**7 · L1947–2018**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/046.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-076 · PT-L32-1977-1979 | 16–17, L1977–1979 | The state can teach the very desire it punishes. Influence travels faster in one direction. | `references/framework/mechanisms.md#What enters a house under a public ban` |
| Omit | 17, L1978 | Sciraphidas or Phlogidas. | The identity of the speaker against imported money varies with the witness. |
| PT-420 · PT-L32 | 2, 18, 30, L1950, 1980, 2017–2018 | Give a usually censorious witness more weight in praise. Retain the inconsistent deposit and the suitors’ conduct. | `references/framework/inquiry.md#When Theopompus praises` |
| PT-421 · PT-L32 | 4–7, 13, 19, L1952–1957, 1969, 1985 | Who misses the commander and which expectations did he secure? Trace an ally’s feelings through gifts, complicity, appointments and punishments. | `references/framework/mechanisms.md#Tears for the departing admiral` |
| PT-422 · PT-L32 | 13–15, L1969–1976 | Reject both the comic poet’s flattering chronology and the contrived Spartan dispatch. Make the next fact finish the correction. | `references/voice/texture.md#A jest too neatly turned` |
| PT-423 · PT-L32 | 23–26, 30, L1999–2005, 2017 | Let an able actor upstage a king, a frightened one spoil a plot and a shrewd ephor prevent its revival. | `references/voice/architecture.md#The most dangerous way to discredit a speech` |
| Omit | 12, 29, L1966–1968, 2010–2016 | A fiery mass and a stone differ in magnitude. The stream’s very location is disputed. | Do not settle what the fall portended or treat the conjectures about wind as established knowledge. |

### L33 — Sulla

**7 · L2019–2087**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/047.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-077 · PT-L33-2073-2074 | 30–31, L2073–2074 | Distinguish the earlier evidence for intensification from the harder choice between transformation and disclosure. | `references/framework/inquiry.md#What changed when power came` |
| PT-078 · PT-L33-2074-2075 | 31–32, L2074–2075 | A series of possessions takes the place of the killer until a victim reads his own entry. *Quintus Aurelius and the executioners.* | `references/voice/texture.md#The estate brings the prosecution` |
| Omit | 31, L2074 | The last remark about publishing names. | Metellus and Fufidius are rival attributions. |
| PT-424 · PT-L33 | 3–6, L2026–2032 | A man can covet honour by crediting a divinity. Let his next canvass correct his account of the first. | `references/framework/inquiry.md#The second election` |
| PT-425 · PT-L33 | 6, 12, 19, 25, 28, L2032, 2041–2042, 2054, 2063, 2068 | Move back from an apparently necessary expense to the rivalry that made it necessary. Trace the reimbursement too. | `references/framework/mechanisms.md#What broke the silver jar` |
| PT-426 · PT-L33 | 9–10, 15–16, 30, L2038–2039, 2046–2049, 2072 | Discriminate sharply between an enforced risk, passion in command, and a massacre ordered in perfect composure. | `references/framework/decisions.md#Which danger could he refuse` |
| PT-427 · PT-L33 | 34–38, L2077, 2081–2087 | Let a man nearly finish his own Life, then go one day further and let his last act judge his ending. | `references/voice/architecture.md#Two days beyond the memoirs` |
| Omit | 16–19, 28, L2049–2054, 2069 | Juba differs on the officer sent to save Chaeroneia. Two local names stand on the trophy. Fenestella has the younger Marius asleep. | Keep the separate claims apart. Sulla’s own totals of casualties cannot settle any of them. |

### L34 — Comparison of Lysander and Sulla

**7 · L2088–2101**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/048.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-079 · PT-L34-2089-2092 | 1–2, L2089–2092 | First place under sedition is weak evidence of first merit. Repeated surrender supplies a test. | `references/framework/inquiry.md#What a sound city confers` |
| PT-080 · PT-L34-2093-2094 | 2–3, L2093–2094 | The judgment of a man's relation to money can reverse when its object becomes the city. | `references/framework/lenses.md#Private restraint and public appetite` |
| PT-081 · PT-L34-2095-2101 | 4–5, L2095–2101 | An enemy's timely offer supplies the hardest evidence in favour of Sulla. | `references/framework/decisions.md#What an exile would not trade` |
| Omit | 4, L2095 | The death at Haliartus. | The conclusion on unnecessary exposure is already tested with the stronger exception in Pelopidas. |

### L35 — Cimon

**7 · L2102–2186**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/049.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-082 · PT-L35-2105-2107 | 1–2, L2105–2107 | A local debt is declared before it can purchase a flattering likeness. | `references/voice/stance.md#The return owed a truthful witness` |
| PT-083 · PT-athenian-leisure | 11, L2156 | A voluntary substitution for service changes the relation between those who pay and those who practise. | `references/framework/mechanisms.md#How an ally becomes a subject` |
| Omit | 1, L2105 | The haunted bath. | Local family testimony and continuing alarm have different standing from Lucullus' deposition. |
| PT-428 · PT-L35 | 4–5, 17, L2110–2112, 2118, 2177 | Answer a reproach about poor speaking with what a man can make plain by the sacrifice of his own distinction. Return to the arms in his absence. | `references/voice/architecture.md#The bridle and the empty armour` |
| PT-429 · PT-L35 | 10, 15–16, L2146–2155, 2165–2170 | Defend a contested intention from the place where the alleged flatterer resisted his supposed masters. Concede both lesser faults and contrary testimony. | `references/voice/stance.md#What Cimon conceded to the people` |
| PT-430 · PT-L35 | 16–19, L2174–2178, 2184–2186 | Trace a rival’s usefulness after defeat through the actual sponsor of his recall, then through the vacancy he leaves at death. | `references/framework/mechanisms.md#Who recalls his antagonist` |
| Omit | 12–13, 18–19, L2158–2161, 2183–2186 | Callisthenes disputes the formal peace recorded by Craterus. Two tombs receive different honours. | Keep the treaty open and leave the question sent to Ammon unknown. |

### L36 — Lucullus

**7 · L2187–2281**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/050.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-084 · PT-L36-2232-2233 | 20, L2232–2233 | Follow a debt from a province to the men who can obstruct its relief. | `references/framework/mechanisms.md#Where a provincial creditor has influence` |
| PT-085 · PT-L36-2277 | 41, L2277 | The permitted word contains the forbidden order. *Lucullus and his guests.* | `references/voice/texture.md#Dinner in the Apollo` |
| PT-086 · PT-L36-2278-2279 | 42, L2278–2279 | The praise of use survives the censure of display. | `references/framework/lenses.md#What a library gives its owner` |
| Omit | 42, L2278 | Lucullus defends apprehension in Cicero's dialogue. | The assignment of a role by Cicero cannot alone establish a transcript of actual speech. |
| PT-431 · PT-L36 | 3, 8, L2198, 2206–2207 | Leave motive open beside a positive judgment of the opportunity lost. Change the rival and the endangered party before judging loyalty again. | `references/framework/decisions.md#What his rival was asking` |
| PT-432 · PT-L36 | 8–11, 27–29, L2208–2214, 2251–2255 | Set the small questions that warrant a delay against the enemy’s fatal confidence that the man will always delay. | `references/framework/inquiry.md#What Mithridates had learned about delay` |
| PT-433 · PT-L36 | 19, 26, 29, L2230–2231, 2248, 2256–2257 | Look behind the terms liberator and founder to what the recipient possessed already. Distinguish the merit a general shares least with fortune. | `references/framework/lenses.md#A gift which takes away a birthright` |
| PT-434 · PT-L36 | 7, 14, 17, 19, 32–36, L2204, 2220, 2227, 2230, 2263–2270 | Between Sulla’s bidding for men and contempt for every kindness place the work of gaining their affection. Keep bad weather and political discharge in view. | `references/framework/mechanisms.md#The first requisite of a commander` |
| PT-435 · PT-L36 | 36–37, L2270–2272 | Lay the harm of an example against the good a man did, then let the imitator’s ruin restore the victor’s merit. | `references/voice/stance.md#The triumph seen by Crassus` |
| Omit | 38–43, L2274–2281 | An argument in favour of retirement, a disputed attribution to Cato and Nepos’ account of a drug. | Leave the remedy alleged by Nepos and the speech of Cato uncertain. The support Lucullus still gave his friends qualifies the claim of a clean retirement. |

### L37 — Comparison of Cimon and Lucullus

**7 · L2282–2288**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/052.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-087 · PT-L37-2283-2286 | 1–2, L2283–2286 | Change the stopping date to test an easy comparison of late habits. | `references/framework/inquiry.md#The lives a different ending might have hidden` |
| PT-088 · PT-L37-2285-2288 | 2–3, L2285–2288 | Distinguish earning command by goodwill from reducing the power inherited by the next combatant. | `references/framework/inquiry.md#The antagonist handed to a successor` |
| Omit | 3, L2288 | The gods' favourable votes. | The gracious close does not cancel the unresolved ranking across different grounds. |

### L38 — Nicias

**7 · L2289–2420**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/053.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-089 · PT-L38-2290-2296 | 1–2, L2290–2296 | Compression and supplementation serve the same biographical question. | `references/framework/inquiry.md#What the great historian left to collect` |
| PT-090 · PT-L38-2400-2403 | 23–24, L2400–2403 | A doctrine on paper and a belief available for action have different histories. | `references/framework/mechanisms.md#When a good explanation is scarcely available` |
| Omit | 1, L2294 | Hermocrates, Hermon and the Hermae. | The verbal omen is an example of Timaeus' excess, not the narrator's explanation. |
| PT-436 · PT-L38 | 6–9, 25–27, L2328–2333, 2343–2347, 2407, 2412–2413 | Distinguish the prize a man can waive from the trust he cannot. Bring back the prisoners when the conqueror needs mercy. | `references/framework/decisions.md#Which honour he had a right to surrender` |
| PT-437 · PT-L38 | 12–18, L2364–2365, 2370–2378, 2380–2386 | Make the change of duty audible while preserving the man’s best action and the contrary error that cost him success. | `references/voice/stance.md#When the vote has gone against him` |
| PT-438 · PT-L38 | 21–22, 26–27, L2395–2399, 2408–2412 | Follow privileged information as it is undervalued, overvalued, then counterfeited. Let the last deception create the very facts it reported. | `references/framework/mechanisms.md#The friends in the city` |
| PT-439 · PT-L38 | 17, 26–30, L2380–2383, 2409–2420 | Shrink the distance from army to individual. Return the poet’s verses to him, then end in a shop with the prophecy nobody credited. | `references/voice/texture.md#What got home from Syracuse` |
| Omit | 11, 28, L2355–2362, 2416–2417 | Theophrastus substitutes Phaeax. Timaeus gives the generals a means to take their own lives. | Preserve the alternatives outside any categorical claim as to Nicias’ part in the ostracism or the manner of his death. |

### L39 — Crassus

**7 · L2421–2497**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/054.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-091 · PT-L39-2423-2424 | 2, L2423–2424 | Accumulated means make another man's uncertainty a source of revenue. | `references/framework/mechanisms.md#The house next to the fire` |
| PT-092 · PT-L39-2488-2496 | 33, L2488–2496 | A reversal of speakers brings Greek drama back at the close of the Roman expedition. | `references/voice/architecture.md#The last actor in a campaign` |
| Omit | 33, L2492–2496 | The division of the quoted dramatic exchange. | Run-together speaker labels in this edition make it unsuitable for a verbatim reconstruction. |
| PT-440 · PT-L39 | 1–3, 7, L2422–2427, 2434–2435 | Give the man his best case, then examine what he took back. Let the smallest object set the price of the acquaintance. | `references/voice/texture.md#The philosopher’s travelling cloak` |
| PT-441 · PT-L39 | 8–11, L2436–2445 | Find the point at which a success transfers command from a prudent leader to his followers, then follow credit for the defeat to a late arrival. | `references/framework/mechanisms.md#The victory that ruined Spartacus` |
| PT-442 · PT-L39 | 14, 16–17, 27, L2449–2456, 2476 | Correct the order of blunders in passing. Show a mind trained in calculation leaving out the object of its command. | `references/voice/architecture.md#An army he forgot to count` |
| PT-443 · PT-L39 | 25–27, 30–31, L2472–2477, 2482–2485 | Give the father full credit in his best hour. Let the response show how little the finest speech could effect. | `references/voice/stance.md#The cry that answered him` |
| Omit | 29, 31–33, L2480–2485, 2492–2497 | The printed identification of the rider to Syria conflicts with the account of Crassus in the marsh. Pomaxathres claims a kill. | Leave the rider for collation. The killer’s identity is expressly conjectural even with the banqueter’s intervention. |

### L40 — Comparison of Nicias and Crassus

**7 · L2498–2508**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/055.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-093 · PT-L40-2499-2504 | 1–3, L2499–2504 | Peace for Greece and quiet for the officeholder are different goods. | `references/framework/lenses.md#Envy avoided in the wrong place` |
| PT-094 · PT-L40-2505-2508 | 4–5, L2505–2508 | Compare the ends contemplated before charging the leader with the errors of execution. | `references/framework/inquiry.md#An expedition before the result is known` |
| Omit | 2, L2501 | The assault on Annalius was omitted in the Life. | Keep the acknowledgment as a textual discrepancy. No second independent witness follows from the supplementary notice. |

### L41 — Eumenes

**7 · L2509–2548**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/056.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-095 · PT-L41-2534-2535 | 13, L2534–2535 | A symbolic place of meeting can remove a quarrel over precedence. | `references/framework/mechanisms.md#Who must go to whose door` |
| PT-096 · PT-L41-2540-2543 | 16–17, L2540–2543 | Useful private interests can run in opposite directions within one army. | `references/framework/inquiry.md#A creditor can be a faithful informant` |
| Omit | 17, L2543 | The captive calls for his own death. | The speech to the soldiers and the judgment in the comparison concern different moments. No single commendation of his end. |
| PT-444 · PT-L41 | 1, 6–8, L2510, 2519–2525 | Distinguish ordinary foresight from the act peculiar to this commander. Measure how recognition works on each wing. | `references/framework/inquiry.md#The name that would have beaten him` |
| PT-445 · PT-L41 | 13–15, L2536–2539 | Let two armies recognise a commander by different signs. Show how little time the acclamation buys him. | `references/voice/texture.md#The litter in command` |
| PT-446 · PT-L41 | 9, 16–19, L2527–2528, 2541–2548 | The earlier refusal explains what was lost in the later exchange. Let the soldiers put the strongest plea against the charge before their punishment. | `references/voice/architecture.md#Two captures of baggage` |
| Omit | 1–3, 10–12, L2510–2515, 2529–2533 | Duris supplies an athletic discovery story. The correspondence survives only by copies in the narrative. The oath is redrafted. | The preference for inherited friendship is a judgment of likelihood. Do not turn the charming early story or either explanation of his departures into certainty. |

### L42 — Sertorius

**7 · L2549–2589**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/057.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-097 · PT-L42-2565-2571-2585 | 10, 14, 25, L2565, L2571, L2585 | Education and possession of hostages coexist. Return to the pupils when the alliance breaks. | `references/framework/mechanisms.md#Children in Roman dress at Osca` |
| PT-098 · PT-L42-2565-2585 | 10 and 25, L2565, L2585 | The possibility of a feigned virtue meets a distinction about the strength of a good beginning. | `references/framework/lenses.md#Was gentleness a garment` |
| PT-099 · PT-L42-2573 | 16, L2573 | An acted contrast comes after the audience has had both its way and a reverse. *Sertorius addressing the allies.* | `references/voice/architecture.md#The two tails` |
| Omit | 25, L2585 | Perpenna describes the nominal senate as a form of slavery. | The speaker is soliciting a conspiracy. The complaint is interested testimony. |
| PT-447 · PT-L42 | 1, L2550–2551 | Play at collecting coincidences before choosing the likeness worth a Life. Bring thought, displacement and betrayal into its place. | `references/voice/architecture.md#Having added to the collectors’ list` |
| PT-448 · PT-L42 | 5–6, 22–24, L2555–2558, 2581–2584 | Keep motive open when judging the first advice. Find the fact that ends deliberation, and the possession an exile will not sell. | `references/framework/decisions.md#When the invitation has gone out` |
| PT-449 · PT-L42 | 12–13, 18, 22, L2569–2570, 2575–2576, 2580 | Preserve the merit of the opponent. Reverse his initial reckoning, then use the price he sets on the other man’s head against his public estimate. | `references/framework/mechanisms.md#When the besieger must find food` |
| PT-450 · PT-L42 | 25–27, L2585–2589 | Condemn the failed successor and allow uncommon maturity to his enemy. Compare the papers Eumenes destroyed before battle. | `references/voice/stance.md#What the young rival would not read` |
| Omit | 8–11, 20, L2561–2567, 2578 | The giant’s tomb is reported locally. The genealogy pleases Juba. The doe is trained and the messenger hidden. | Withhold supernatural certification of the doe and keep the native account distinct from the explanation of the genealogy. |

### L43 — Comparison of Eumenes and Sertorius

**7 · L2590–2593**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/058.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-100 · PT-L43-2591-2593 | 1–2, L2591–2593 | An unequal liberty to retire changes the meaning of continued command. | `references/framework/lenses.md#A warlike man and a lover of war` |
| Omit | 2, L2593 | The verdict on the prisoners' deaths. | The decisive distinction in the retained comparison is what safety was available before capture. |

### L44 — Agesilaus

**7 · L2594–2663**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/059.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-101 · PT-L44-2643-2644 | 28, L2643–2644 | The answer changes only the territory. Repetition makes the anger visible. *Agesilaus and Epaminondas.* | `references/voice/texture.md#The returning question` |
| PT-102 · PT-L44-2646 | 30, L2646 | The duration and authority of a dispensation preserve the rule it suspends. | `references/framework/decisions.md#A single day of sleep for the laws` |
| Omit | 28, L2644 | A reference to a Life of Epaminondas. | It establishes a cross-reference only. The Greek fragments do not supply the missing Life. |
| PT-451 · PT-L44 | 1–5, 20, L2595–2603, 2629–2630 | Explain Xenophon’s paradox of power through obedience, and let the ephors state the danger. Qualify the value of discord. | `references/framework/mechanisms.md#What became of the king’s opponents` |
| PT-452 · PT-L44 | 5, 10, 13, 23–26, L2602, 2611, 2615–2616, 2635–2640 | Keep the loveliness of the father who plays with his children where it sharpens the judgment on the king. Ask what the acquittal makes the city own. | `references/framework/decisions.md#A safer enemy than friend` |
| PT-453 · PT-L44 | 15–16, 23, 35–37, L2619–2623, 2635, 2654–2658 | Give the recall from Asia the highest praise and the change of sides in Egypt its harsh name. Ask who procured the instruction and what it excused. | `references/voice/stance.md#When Sparta gave the order` |
| PT-454 · PT-L44 | 29–35, L2645–2654 | Judge a city by the change in the price of good news. Distinguish saving the city from recovering the dominion that endangered it. | `references/voice/texture.md#When the victors wept` |
| Omit | 19, 24, 32–35, L2628, 2636, 2648–2654 | The record supplies names omitted by Xenophon. The line about Cleombrotus puts Agesilaus’ death before his later campaigns. Theopompus alone mentions ten talents. | Do not interpolate the succession notice as printed, treat a possible payment as the reason for withdrawal or let the one-day dispensation cover summary executions. |

### L45 — Pompey

**7 · L2664–2806**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/060.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-103 · PT-L45-2719-2720 | 27–28, L2719–2720 | Mercy changes expectations first. New habits require a new livelihood. | `references/framework/mechanisms.md#Where a pirate can cease to be one` |
| PT-104 · PT-L45-2779-2780 | 67, L2779–2780 | A profession of principle is tested by the state of the advisers who want it abandoned. | `references/framework/inquiry.md#The physician and the canvassers` |
| Omit | 28, L2720 | The hope of changing occupations. | The explanation of the settlement supplies no measured rate of subsequent piracy. |
| PT-455 · PT-L45 | 10, 16, 20, 37, 49, L2682–2683, 2695, 2701, 2736, 2753 | Exercise caution with Oppius and Theophanes in both directions. Leave the disputed surrender undecided when the two letters stand. | `references/framework/inquiry.md#Two letters to the senate` |
| PT-456 · PT-L45 | 25–31, L2711–2715, 2719–2727 | Keep the censure adjacent to the praise. Identify whose victory the intervention prevents and distinguish jurisdiction from a good use of it. | `references/framework/decisions.md#The pirates whom Pompey defended` |
| PT-457 · PT-L45 | 43–48, 53, L2745–2752, 2758–2761 | Find the earlier agreement that undid a balance. Keep Julia’s own affection apart from the use made of the marriage. | `references/framework/mechanisms.md#How a city lends its strength to its captor` |
| PT-458 · PT-L45 | 57–61, 73, L2765–2771, 2793–2794 | Set the actual levy against the rejoicing of Italy, then spare the ill-timed jester a fixed character. | `references/voice/architecture.md#Who took off the general’s shoes` |
| PT-459 · PT-L45 | 72–80, L2787–2806 | Admit the limit of access to his thoughts. Give the unanswered question its force without making the philosopher ask it. Leave burial to two hands of very different rank. | `references/voice/stance.md#The argument spared the sufferer` |
| Omit | 22–23, 35, 52, L2704–2707, 2733, 2757 | The knight’s name and the Parthian commission do not agree neatly with Crassus 12 and 16. Equipment is reported without bodies. | Retain local discrepancies. Avoid inferring women combatants from shields and boots. |

### L46 — Comparison of Agesilaus and Pompey

**7 · L2807–2814**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/062.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-105 · PT-L46-2810-2813 | 2–4, L2810–2813 | The force of an excuse varies with the experience, authority and remaining choices of the person pleading it. | `references/framework/decisions.md#An excuse that grows into an accusation` |
| Omit | 5, L2814 | The reversal of host and guest in Egypt. | The charge against Agesilaus and that against Egypt for Pompey's death concern two different relationships of trust. |

### L47 — Alexander

**7 · L2815–2965**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/063.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-106 · PT-L47-2816 | 1, L2816 | The discriminating circumstance may take very little space. | `references/framework/lenses.md#Where the likeness lies` |
| PT-107 · PT-L47-2909-2911-2912 | 45, 47, L2909, L2911–2912 | Two audiences make room for two purposes. Later action can support one without settling the other. | `references/framework/inquiry.md#For whose eyes did he change his dress` |
| PT-176 · PT-envy | 77, beside On envy and hate 6, L2964 | An argument about envy compresses the plot and the death. Compare the testimony for a particular means before accepting the stronger rendering. *The Life weighs the poison story separately from the compressed example in On envy and hate.* | `references/framework/inquiry.md#An example put back into its history` |
| Omit | 2, L2817–2818 | Rival accounts of the serpent. | The alternative among the rites is reported. No determination of divine parentage. |
| PT-460 · PT-L47 | 6–7, L2826–2829 | Restrict the boast to this horse. Let the father quietly imitate his pupil and the fee reveal what else a lesson undoes. | `references/voice/architecture.md#The pupil who could take a bridle` |
| PT-461 · PT-L47 | 19, 72, L2858, 2959 | Let two hands change places before judging either face. Return from the stage picture to what another physician paid. | `references/voice/texture.md#The cup in one hand and the letter in the other` |
| PT-462 · PT-L47 | 23, 42, 48–49, 55, L2865, 2904, 2914–2915, 2935 | Keep the motive of Philotas open. Find the change in the judge, the interlocutors he attracts and the contrary evidence in his own hand. | `references/framework/mechanisms.md#How he came to believe a lie` |
| PT-463 · PT-L47 | 16, 50–54, L2848, 2917–2934 | Distinguish a killing in anger from a design. Give the trumpeter and each philosopher his due according to the injury prevented or left behind. | `references/voice/stance.md#Whom the successful comforter injured` |
| PT-464 · PT-L47 | 47, 71, L2912, 2958 | Bring back the thirty thousand lads as the veterans see them. Keep the discharge and change what it means before the city. | `references/framework/decisions.md#Where the worn soldier shall sit` |
| PT-465 · PT-L47 | 46, 60, 75–77, L2910, 2942, 2962–2964 | Weigh an omission by what else a letter took pains to record. Refuse a theatrical ending without suppressing disagreement between plainer accounts. | `references/framework/inquiry.md#Where was I all that time` |
| Omit | 18, 35, 37–38, 56, 59, 64–65, 77, L2856, 2894–2899, 2936, 2940–2941, 2948–2949, 2965 | A pin competes with the sword. Demaratus’ tears recur. The Indian judge and Calanus supply their own clever answers. | Do not multiply witnesses from repetition, repair the naphtha lacuna or turn an attributed parable into imperial doctrine. The censure of the broken truce survives praise of his other campaigns. The last drug story concerns Arrhidaeus. |

### L48 — Caesar

**7 · L2966–3073**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/065.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-108 · PT-L48-3055 | 57, L3055 | The security afforded by an office, its duration and the means of bringing it into disrepute can run in different directions. | `references/framework/mechanisms.md#An honour proposed by an enemy` |
| PT-109 · PT-L48-3060 | 61, L3060 | Repeat a small experiment with the same audience, then follow it out of the theatre. | `references/voice/architecture.md#Few and all` |
| Omit | 57, L3055 | Cicero on Pompey's statues. | The jest belongs to Cicero. It does not prove why Caesar replaced the statues. |
| PT-466 · PT-L48 | 4–8, 20–21, L2970–2977, 2997, 2999–3000 | Reverse the purchase price twice by following the benefit out and home. A real hold on the poor could still be loosened by feeding them. | `references/framework/mechanisms.md#Whose money bought the command` |
| PT-467 · PT-L48 | 16–17, 37–39, L2991–2993, 3026–3029 | Keep the justice of their complaint intact when they change their minds. End the famous speech in the boat where the pilot did. | `references/voice/architecture.md#The soldiers sitting on the cliffs` |
| PT-468 · PT-L48 | 13–14, 30–35, L2985–2988, 3014–3017, 3023 | Follow the office through a change of hands. Separate the force of a demand from what a man makes of it when his turn comes. | `references/framework/decisions.md#Who must appeal to the tribune` |
| PT-469 · PT-L48 | 22, 48, 53–54, L3001, 3041, 3048–3050 | Let the advocate of each construction answer the hardest piece of evidence. Distinguish a political motive from the claim of personal hatred. | `references/framework/inquiry.md#Would he have spared Cato` |
| PT-470 · PT-L48 | 11, 55–59, 66–69, L2983, 3051–3058, 3066–3073 | Draw the line at glory taken in a civil calamity. Keep the real achievement in the calendar, the rival in his own person and the religious conclusion. | `references/voice/stance.md#What excuse can be carried in a triumph` |
| Omit | 8, 10, 46, 53, 65–66, L2977, 2980–2981, 3039, 3049, 3065–3068 | The rescuing sign, divorce deposition, absence at Thapsus and route of the warning remain disputed. Pollio distinguishes a Greek record from a Latin utterance. | Omit unsupported certainties and the later famous last words. Distinguish Decimus and Marcus, Casca’s Greek cry and Caesar’s Latin. |

### L49 — Phocion

**7 · L3074–3136**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/067.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-110 · PT-L49-3080-3081 | 2, L3080–3081 | Distress changes what a hearer takes a true charge to mean. | `references/voice/stance.md#Honey on a sore` |
| PT-111 · PT-L49-3075-3079-3082 | 1, 3, L3075–3079, L3082 | Separate the worth of an agent from the use his city can still make of him. | `references/framework/lenses.md#Two ships in distress` |
| Omit | 3, L3082 | Cicero on Plato and Romulus. | The image of unseasonable fruit answers this quip. Do not give both the same speaker. |
| PT-471 · PT-L49 | 5, 10, L3084, 3093–3094 | Move from the coin to the man whose credit it bears. Put the sharpest jest beside the service which cost him something. | `references/voice/texture.md#The weight of a nod` |
| PT-472 · PT-L49 | 7, 11, 14, L3086, 3095, 3099–3100 | An ally may quite reasonably fear the only power that can save it. Supply the local guarantor and the ensuing change in the men admitted. | `references/framework/mechanisms.md#Who opened Byzantium` |
| PT-473 · PT-L49 | 16, 22–26, L3103, 3111–3117 | Let the advocate of peace lead the defence. Name what would have to last and what actually gave way. | `references/framework/decisions.md#Whether a victory answers the objection` |
| PT-474 · PT-L49 | 27–32, 34, L3118–3127, 3130 | Preserve the author’s explicit objection to a hero’s virtue and the injustice of the trial. Test the favourable construction against the unused decree. | `references/voice/stance.md#Whose wrong is he willing to suffer` |
| PT-475 · PT-L49 | 17–18, 35–38, L3104, 3106, 3131–3136 | Recall which friend Phocion offered up when the city was threatened. Let conflicting honours and the last charge trouble the restored monument. | `references/voice/architecture.md#Two requests of Nicocles’ friend` |
| Omit | 4, 13, 27, 30, L3083, 3097, 3119, 3124 | Paternal trade inferred from the silence of an assailant. Two accounts of the demand for surety and two reasons for declining another mission. | Suspension during sacrifice need not mean fear. The Eretrian named Plutarch is an actor in the action. Avoid guessing Phocion’s private reason for leaving the garrison in place. |

### L50 — Cato the Younger

**7 · L3137–3257**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/068.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-112 · PT-L50-3163-3164 | 16–17, L3163–3164 | The knowledge needed to overrule permanent officers is also needed to distinguish dishonesty from ignorance. | `references/framework/decisions.md#An apprenticeship before the election` |
| PT-113 · PT-L50-3196 | 38, L3196 | A precaution prepares a reversal that reveals what the actor most wanted saved. | `references/voice/architecture.md#The cork and the two books` |
| Omit | 16, L3163 | The acquitting vote brought in after the hearing. | The account of refusing pay despite the vote is a particular controversy. Knowledge of office does not settle legality. |
| PT-476 · PT-L50 | 1, 8–9, 18, 21, 28, L3140, 3152–3154, 3165–3166, 3171–3172, 3182 | Contrast fellow candidates, soldiers and a pliant colleague. Let the man once prosecuted choose what to do with his toga. | `references/framework/lenses.md#Who will imitate the man he praises` |
| PT-477 · PT-L50 | 11, 25, 36–37, 52, L3156, 3178–3179, 3194–3195, 3214–3217 | Distinguish the injured man’s testimony from its reuse by Thrasea. Dismiss one charge about the marriage with force and leave another open. | `references/framework/inquiry.md#What Munatius owned to his own discredit` |
| PT-478 · PT-L50 | 30–33, 47–48, 54–55, L3186–3190, 3209–3210, 3221–3222 | Make the criterion audible. Turn back to what each actor could see at the time. A concession creates a fresh occasion to oppose the beneficiary. | `references/framework/decisions.md#Where Cato was quite wrong` |
| PT-479 · PT-L50 | 42, 44, 49–50, L3201, 3204–3206, 3211–3212 | Find the vanished opportunity to prosecute. Follow a cure devised by frightened competitors to the objection against its honest arbiter. | `references/framework/mechanisms.md#The days left out of an election` |
| PT-480 · PT-L50 | 57–66, L3225–3242 | Keep the three hundred apart from the senators and the citizens of Utica. Change the request as each larger hope fails. | `references/voice/architecture.md#One day of the horsemen` |
| PT-481 · PT-L50 | 63–73, L3235–3249, 3256–3257 | Do not iron the slave’s injury out of the last night. Qualify the conjecture about Caesar more closely than in the companion account. Return to Statyllius after Philippi. | `references/voice/stance.md#What became of the imitator` |
| Omit | 22–24, 33, 40, 51, L3173–3176, 3190, 3198, 3213 | Note against Caesar proves something else. A speech on the way to prison here, no appeal in Caesar 14. The narrator and Cato differ over the transfer of Clodius. | Preserve speaker, avoid harmonising the German totals or treating reported revolutionary designs as proof of complicity in Catiline’s plot. |

### L51 — Agis

**7 · L3258–3294**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/070.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-114 · PT-L51-3259-3263 | 1–2, L3259–3263 | Distinguish the function of praise in an apprentice, an accomplished magistrate and a dependent. | `references/framework/lenses.md#The lookout asks for orders` |
| PT-115 · PT-L51-3281-3282 | 13, L3281–3282 | Who has still to pay the price of the second measure once he has had the benefit of the first? | `references/framework/mechanisms.md#The bright flame and the long delay` |
| Omit | 13, L3281 | Lysander also favoured the postponement. | The text treats him as deceived. No shared motive imputed from agreement. |
| PT-482 · PT-L51 | 5–10, L3268–3276 | Separate the occasion of enactment from why others embraced it and the public habit lost. Do not overlook the women with the most to give up. | `references/framework/mechanisms.md#The quarrel of an ephor with his son` |
| PT-483 · PT-L51 | 14–15, L3283–3286 | A defence can settle the direction of disagreement more securely than the wisdom of the choice. | `references/framework/inquiry.md#What the commander excuses` |
| PT-484 · PT-L51 | 11–12, 16–21, L3279–3280, 3288–3294 | Let Chilonis’ unchanged clothes explain both departures. Measure the young king’s gentleness by the claim it left his friends. | `references/voice/architecture.md#The woman who changed sides twice` |
| Omit | 9, 12, 20–21, L3274, 3280, 3293–3294 | Temple identifications and Theopompus’ battle death compete. An argument about divided kings belongs to threatened reformers. | Retain the certain novelty of execution by ephors apart from battle deaths. Agesistrata’s grief and her final prayer have different objects. |

### L52 — Cleomenes

**7 · L3295–3361**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/071.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-116 · PT-L52-3316-3317 | 10–11, L3316–3317 | The same restoration may carry a serious innovation in the distribution of office. | `references/framework/mechanisms.md#A portion left for the exile` |
| PT-117 · PT-L52-3330 | 20, L3330 | Test the military position from the side of the city behind the victor. | `references/framework/inquiry.md#The allies who waited for relief` |
| Omit | 10, L3316 | The defence of slaughter by the precedent of Lycurgus. | The king pleads necessity. The comparison explicitly denies it. |
| PT-485 · PT-L52 | 1–3, L3296–3301 | A forced marriage carries forward what suppression made dangerous even to mention. Compare the temper receiving instruction, and the further licence the pupil takes. | `references/framework/lenses.md#The pupil whom a doctrine finds` |
| PT-486 · PT-L52 | 15–17, L3322–3325 | Let alternative motives stand while censure grows more personal. Set pity after the full accusation without withdrawing it. | `references/voice/stance.md#Of all Greeks, this one` |
| PT-487 · PT-L52 | 23–30, L3335–3345 | A sound challenge can meet an equally sound refusal. Let the timing of the summons bound the alternative and keep alleged treachery separate. | `references/framework/decisions.md#The two days he could not buy` |
| PT-488 · PT-L52 | 22, 31, 36–39, L3332–3334, 3346–3348, 3356–3361 | Give the women the last contest. Preserve Cratesicleia’s laughter, her instruction, the breaking of her composure and her unanswered request. | `references/voice/architecture.md#Who put the women in order` |
| Omit | 5, 9, 19, 24–26, 28, 33–39, L3304, 3309–3315, 3328–3329, 3336–3340, 3343, 3350–3361 | Phylarchus on Archidamus and Damoteles is interested testimony. Three Ptolemies in the Alexandrian episode. The offer to Megalopolis was conditional and followed by the sack. | No certainty on complicity or bribery. The serpent is an ancient natural explanation set against the cult. Avoid turning it into a modern claim or putting Cleomenes’ reproach to Therycion in the narrator’s mouth. |

### L53 — Tiberius Gracchus

**7 · L3362–3394**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/072.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-118 · PT-L53-3365-3366 | 2, L3365–3366 | Give a voice its own audible correction and a second person the power to administer it. | `references/voice/texture.md#A note behind the speaker` |
| Omit | 1, L3363–3364 | The father's choice of serpents. | The mother's care has evidence of its own apart from the reported omen. |
| PT-489 · PT-L53 | 5–9, L3370–3375 | Distinguish the economic wrong, its civic consequence and the strongest spur to this reformer. Preserve Caius’ account of the first thought. | `references/framework/mechanisms.md#When the defenders of Italy had no tombs` |
| PT-490 · PT-L53 | 9–15, L3374–3385 | Keep the judgement of illegality beside the admission of impasse. Give a poor speaker the unanswered question and hear Tiberius’ defence in its turn. | `references/framework/decisions.md#The eighteenth tribe` |
| PT-491 · PT-L53 | 17–21, L3387–3394 | Weigh a charge of tyranny against physical circumstances and the treatment of a body. Keep the consul’s distinction audible. | `references/framework/inquiry.md#What the dead tribune could no longer do` |
| Omit | 4, 7–8, 13, 21, L3368, 3372–3373, 3383, 3392–3394 | Two generations claim the betrothal jest. Polybius supplies a reason for the younger. Names of wives, funeral suspicions and incitement compete. | Avoid making the absent Scipio a guaranteed remedy or treating the lost Life as available confirmation. |

### L54 — Caius Gracchus

**7 · L3395–3421**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/073.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-119 · PT-age-and-danger | 5–6, L3401, L3403 | Read the gesture with the authority it claims for listeners and the power they return to the speaker. | `references/framework/mechanisms.md#Which way an orator faces` |
| Omit | 5, insertion, L3402 | A modern photograph of the forum. | The description interrupts the ancient text and is editorial. |
| PT-492 · PT-age-and-danger | 1–2, 5–7, L3396–3398, 3401, 3403–3405 | Challenge the ready name for the man by following the supply out to and back from the provinces, then lower the eye to a small convenience. | `references/framework/decisions.md#The stones between the milestones` |
| PT-493 · PT-age-and-danger | 8–12, L3406–3412 | Measure a declared objection against the larger concession offered by the objector. Keep what told for Drusus and against Caius. | `references/framework/inquiry.md#Whose colonies were too many` |
| PT-494 · PT-age-and-danger | 13–19, L3413–3421 | Separate the guards of the two allies, the mourners’ indignation and the narrator’s. Leave the final correction to Cornelia. | `references/voice/architecture.md#The two watches at night` |
| Omit | 10, 12–13, 15–17, L3409, 3411–3414, 3417–3419 | Scipio’s death uninvestigated. Election fraud, Cornelia’s reapers and the manner of Philocrates’ death disputed. | Keep his short dagger distinct from taking active part in combat. The first burial contrast is made by the populace. |

### L55 — Comparison of Agis and Cleomenes and the Gracchi

**7 · L3422–3428**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/074.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-120 · PT-L55-3423 | 1, L3423 | Vary the quality of the training before comparing the original promise. | `references/framework/inquiry.md#What remains after upbringing is allowed for` |
| PT-121 · PT-age-and-danger | 3–4, L3425–3426 | Reopen an unfavourable comparison when a different account of the available choices explains the conduct. | `references/framework/decisions.md#What standing one's ground would have cost` |
| PT-122 · PT-age-and-danger | 5–6, L3427–3428 | End on separate excellences when a single order would suppress the actual findings. | `references/voice/architecture.md#Four men and three awards` |
| Omit | 5, L3427 | The blame for the death of Archidamus. | Failure to pursue the crime earns suspicion. It does not establish the hand that committed it. |
| PT-495 · PT-L55 | 4–5, L3426–3427, with Cleomenes 23, L3335 and Caius 15, L3417 | Where compression changes the facts, return to the individual Life. What turns upon having the dagger and what upon declining to draw it? *The fuller Lives qualify the language of the Comparison.* | `references/framework/inquiry.md#Was Caius unarmed?` |

### L56 — Demosthenes

**7 · L3429–3499**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/075.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-123 · PT-counsel-discourse | 1–3, L3430–3432 | Concede the inconvenience of one's choice without surrendering the reason for it. Let the admission reduce the claim. | `references/voice/stance.md#A citizen's deduction` |
| PT-124 · PT-counsel-discourse | 7–8, L3438–3439 | Keep the words fixed to hear the contribution of delivery. Then vary the argument on both sides. | `references/voice/architecture.md#The same speech twice` |
| Omit | 4, L3434 | The ancestry alleged by Aeschines. | A rival's testimony remains open to the charge of slander. |
| PT-496 · PT-counsel-discourse | 8–11, L3439–3449 | Invite an objector to bring the two occasions that an inference from habit leaves unexplained. Separate choice, comparison and ability. | `references/framework/inquiry.md#How seldom he spoke unprepared` |
| PT-497 · PT-counsel-discourse | 13–14, 18–22, L3454–3455, 3460–3461, 3469–3477 | Distinguish the policy, the act in battle and the judgement of the bereaved city. Turn a second accusation back on a soft-hearted reader. | `references/voice/stance.md#Up to this point a brave man` |
| PT-498 · PT-counsel-discourse | 4, 15, 25–26, 30–31, L3434, 3456, 3483–3485, 3492–3497 | Make the figure recall an earlier trade, the epigram an earlier charge. Separate a local report from its reception and refuse a foolish attribution outright. | `references/voice/texture.md#What a bronze statue could keep` |
| Omit | 19, 23, 29–31, L3466, 3478–3480, 3491–3499 | The local stream is conjecture. Eight or ten demanded. Demades negotiates here, Phocion elsewhere. The letter names Perdiccas here and Antigonus in Phocion 30. | Preserve the variants and the limits of oral inquiry. Means of death disputed. Reject attribution of the epitaph to Demosthenes. |

### L57 — Cicero

**7 · L3500–3574**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/076.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-125 · PT-L57-3509 | 6, L3509 | Give the expectation its full growth and answer the wrong question in perfect innocence. *Cicero's acquaintance, as reported by Cicero.* | `references/voice/texture.md#An absent man asks for news of himself` |
| PT-126 · PT-L57-3541 | 27, L3541 | The licence of an advocate has a boundary even in a society that rewards wit. | `references/framework/decisions.md#At whose expense the laugh comes` |
| Omit | 6, L3509 | A cure of ambition. | Cicero's retrospective account of improvement is limited by the comparison on boasting. |
| PT-499 · PT-L57 | 7, 9, 13, 21–23, L3511, 3515, 3520, 3533–3536 | Ask which part of persuasion he could honestly spare. Detach severity from a proposal whose mercy has been defeated. | `references/framework/decisions.md#What an orator might do in a day` |
| PT-500 · PT-L57 | 24, 29, 41, L3537–3538, 3545, 3562 | Let an unwelcome qualification survive a diagnosis of vanity. Distinguish truth of testimony from guesses at motive. | `references/framework/inquiry.md#A grudging sentence in a private letter` |
| PT-501 · PT-L57 | 32, 37–39, 44–46, L3549, 3555–3558, 3565–3568 | Follow a public passion into a private calculation, check it against the other party’s admission and give the constitutional loss its full weight. | `references/framework/mechanisms.md#The young man calls him father` |
| PT-502 · PT-L57 | 46–49, L3568–3574 | Carry the charge against men with power through a contrast in the conduct of animals. Let a familiar gesture and a book outlast a spectacle. | `references/voice/architecture.md#Which of them was on the rostra` |
| Omit | 41, 44–45, 47–49, L3562, 3565–3566, 3570, 3572–3574 | Terentia alleges infatuation, Tiro debt. The dream is reported, the alliance explained otherwise. Flight may reflect fear of the sea or hope in Caesar. | Preserve alternatives. Tiro is silent on the informant whose spectacular punishment some historians describe. |

### L58 — Comparison of Demosthenes and Cicero

**7 · L3575–3584**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/077.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-127 · PT-L58-3576-3578-3580-3581 | 1–3, L3576–3578, L3580–3581 | Distinguish evidence of character in speech from technical rank and from evidence still wanting in a career. | `references/framework/lenses.md#The test which one orator never took` |
| Omit | 1, L3577 | The smell of lamp-wicks. | The scoff belongs to Pytheas. The answering images of water and anxious thought alter the judgement. |

### L59 — Demetrius

**7 · L3585–3692**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/078.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-128 · PT-L59-3586-3587 | 1, L3586–3587 | The end for which a failure is studied sets a limit on how the example may be obtained. | `references/framework/lenses.md#The cost of a bad example` |
| Omit | 1, L3587 | Great natures and their vices. | Two lives chosen for warning cannot establish a necessary law of greatness. |
| PT-503 · PT-L59 | 10–13, 17–18, 24, 30, L3599–3607, 3615–3617, 3626, 3639–3640 | Follow a title from public emulation to the treatment of a suitor. Reverse the inference from a vote to affection. | `references/framework/mechanisms.md#What a flatterer’s one word did to justice` |
| PT-504 · PT-L59 | 8–10, 23–24, 33–34, L3595–3599, 3624–3626, 3645–3647 | Let the first liberation keep its praise. Ask who may propose a law after the soldiers have gone. | `references/voice/stance.md#The author of the motion for freedom` |
| PT-505 · PT-L59 | 38, L3653 | Separate recognition of the passion from discovery of its object. Ask what a rival explanation would have allowed the sufferer to say. | `references/framework/inquiry.md#When she came with the king and when she came alone` |
| PT-506 · PT-L59 | 20–21, 40–44, L3620–3622, 3655–3661 | Preserve admiration for craft and reject its substitution for the office. Tell precisely what a rebuke won. | `references/framework/decisions.md#What Zeus committed to a king` |
| PT-507 · PT-L59 | 2–4, 29, 51–53, L3588–3590, 3638, 3687–3692 | Let the recurring relationship take the eye from the pageant. Make the turn to the Roman life in the same figure. | `references/voice/architecture.md#What the spectators saw beyond the golden urn` |
| Omit | 2, 27, 38, 50–52, L3588, 3633–3634, 3653, 3685–3689 | Alternative father or uncle. Thessalians instead of Athenians in the levy story. Lamia disputes the judgement about the shadow. Seleucus instructs friends to persuade Stratonicé if reluctant. | Do not infer her wishes from his settlement. Captivity turns on jealousy, while drink may be escape or discovery of the wretched king’s true end. |

### L60 — Antony

**7 · L3693–3820**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/079.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-129 · PT-L60-3724-3727 | 24, L3724–3727 | A cheap liberty can procure credit for an expensive surrender. | `references/framework/inquiry.md#The saving flavour of impertinence` |
| PT-130 · PT-L60-3733-3734 | 29, L3733–3734 | One prank displaces a catalogue. An enlarged compliment finishes the rebuke. *Cleopatra's retort.* | `references/voice/texture.md#A herring from the wrong sea` |
| Omit | 24, 29, L3727, L3734 | Two playful incidents. | The tribute to Antony after he was caught fishing is one instance. The diagnosis of acquiescence in business has separate evidence. |
| PT-508 · PT-L60 | 2, 5–6, 12–15, L3695, 3700–3701, 3710–3714 | Reject the polemic on either side without suspending judgement about motive. Ask whether the deed required an impulse or an excuse. | `references/framework/inquiry.md#How much depended on a hired cart` |
| PT-509 · PT-L60 | 19–20, L3719–3720 | Lay the death equally to both parties in the bargain. Judge separately the wrong against a friend. Bring the relation back to the door in person. | `references/voice/stance.md#A man may give murder in exchange for murder` |
| PT-510 · PT-L60 | 17, 34, 37–43, 47–51, 62–68, L3717, 3740–3755, 3759–3765, 3778–3788 | Give ill fortune its unequal effects. Preserve the shameful choice after the best evidence for courage, including the soldiers’ own judgement. | `references/framework/mechanisms.md#What the wounded wished for their general` |
| PT-511 · PT-L60 | 26–28, 68, L3729–3732, 3788–3789 | Let a changed count bring a court into view, and a stopped delivery the fortune of a city. Preserve the two chains of testimony. | `references/voice/architecture.md#Where two measures of extravagance were taken` |
| PT-512 · PT-L60 | 35, 53–54, 57, 87, L3742, 3767–3769, 3772, 3820 | Use a victory whose cost to the intermediary is certain. Distinguish a public effect from the wish that produced it and follow the obligation past the quarrel. | `references/framework/decisions.md#A woman whose friends could win either way` |
| PT-513 · PT-L60 | 58–59, 82–86, L3773–3774, 3813–3819 | A physician attests an intention, an image the victor’s belief. Stop short of choosing the instrument. | `references/framework/inquiry.md#What was carried in the triumph` |
| Omit | 19–22, 37, 50–51, 58–59, 67, 86, L3719–3722, 3744, 3764–3765, 3773–3774, 3786, 3818–3819 | Which party wanted Paulus dead varies. This Life mentions the right hand, Cicero 48 both. Caesar’s memoir gives a different account of withdrawal. Armenian horse numbers disagree. The source of the money, Antony’s silence and age vary. | Keep figures apart and motives open. Most of Calvisius’ charges including the setting for the library story were disbelieved. |

### L61 — Comparison of Demetrius and Antony

**7 · L3821–3832**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/081.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-131 · PT-L61-3823-3827 | 2–4, L3823–3827 | Reckon custom, injury and neglected opportunity on their own accounts. | `references/framework/decisions.md#What had to wait` |
| PT-132 · PT-L61-3831 | 6, L3831 | Reverse subject and object, and assign blame even to the man cast in the passive part. | `references/voice/texture.md#The verb changes sides` |
| Omit | 5, L3830 | Victories credited to absent Antony. | A question of credit distinct from the weight of obligations to soldiers at the rout. |

### L62 — Dion

**7 · L3833–3911**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/082.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-133 · PT-L62-3835 | 2, L3835 | An objection to a sweeping denial can survive an unfinished explanation. | `references/framework/inquiry.md#The two apparitions` |
| PT-134 · PT-dion | 47–48, 53, L3897–3898, L3903–3904 | Follow an avowed principle into the second offence and include what was permitted as well as what was done. | `references/framework/decisions.md#The enemy the pupil spared` |
| Omit | 2, L3835 | A final doctrine of malicious spirits. | The digression is explicitly deferred. The old account is taken seriously. |
| PT-514 · PT-L62 | 1, 4–10, 13, 16–19, 52, L3834, 3837–3845, 3849, 3853–3860, 3902 | Watch for the familiar training in an ordinary movement. Separate being in love with the teacher, obedience to his doctrine and a defect he has still to cure. | `references/framework/lenses.md#What one pupil expected of another` |
| PT-515 · PT-L62 | 31, 34–36, L3876, 3879–3882 | Bind preference for a witness to the particular point. Refuse both the embellishment of a humiliation and the fine names offered for a lifetime’s service. | `references/framework/inquiry.md#What we owe the lover of tyrants` |
| PT-516 · PT-L62 | 38–46, L3885–3896 | Delay the name all have in mind. Distinguish the speaker’s duty from what he can ask of the men who have already suffered for him. *Dion to his mercenaries.* | `references/voice/architecture.md#Whose decision remained to be made` |
| PT-517 · PT-L62 | 53–57, L3903–3909 | Trace how the very evidence that should expose an agent now clears him. Follow the earlier lapse into the decision to live unguarded. | `references/framework/mechanisms.md#A plot mistaken for an inquiry` |
| Omit | 12, 20–22, 24, 31, 54–58, L3848, 3861–3864, 3867, 3876, 3905–3911 | Plato’s own account varies at dismissal. Speusippus supports the expedition, Plato abstains. The seer interprets what Dion can explain. The son’s letter is the tyrant’s. Callippus was a fellow initiate. | Keep separate the unnamed hand behind the alleged payment, the reported sword and divergent ends of the women. Read Hicetas’ punishment beside Timoleon. |

### L63 — Brutus

**7 · L3912–3999**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/083.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-135 · PT-L63-3941 | 20, L3941 | An audience's first response changes the speaker's next act and the office of a ceremony. | `references/framework/mechanisms.md#When a eulogy becomes a summons` |
| Omit | 20, L3941 | Blame for having spared Antony. | The argument for political imprudence does not make killing him a duty. |
| PT-518 · PT-L63 | 7–10, 29, L3922–3927, 3962 | Keep a difference of degree while refusing an ingenious story the rank of chief cause. Check the public explanation against what the child did. | `references/framework/inquiry.md#A distinction too neat even for an enemy` |
| PT-519 · PT-L63 | 26–30, 35, 45–46, L3957–3963, 3970, 3987–3988 | Hold the defender of liberty to the reason he gave for the Ides. Let the need for another commander explain a promise without excusing it. | `references/framework/decisions.md#Where his adversaries did much worse` |
| PT-520 · PT-L63 | 36–37, 39, 41–43, 47–49, L3971–3977, 3981–3985, 3989–3992 | Bring an argument about perception back upon the man who gave it. Keep the lost message, the immediate choice and the wider conjecture together. | `references/framework/mechanisms.md#What Cassius thought he saw` |
| PT-521 · PT-L63 | 13–15, 23, 53, L3930–3935, 3945–3950, 3999 | Give a familiar poem its occasion, then omit the expected reply for a reason belonging to this marriage. Let an uncertain letter qualify a date. | `references/voice/texture.md#The line of Homer he declined to speak` |
| Omit | 1, 5, 18–20, 27–28, 43, 48, 51–53, L3913–3914, 3919, 3938–3942, 3958–3959, 3985, 3991, 3994–3999 | Disputed paternal line. The Cinna torn apart was the poet. The proscription count differs from Antony. Pindarus vanishes, leaving room for doubt. Volumnius omits the second apparition, and forgot one verse. | Preserve variants on who held the sword. Read the first restraint towards Caius Antonius through the subsequent order to kill him. |

### L64 — Comparison of Dion and Brutus

**7 · L4000–4007**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/084.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-136 · PT-L64-4002-4004 | 2–3, L4002, L4004 | The same relation can aggravate a breach of gratitude and remove a suspicion of private revenge. | `references/voice/architecture.md#Does the charge turn round` |
| PT-137 · PT-dion | 4, L4005–4006 | Selection and treatment can produce the same appearance of loyalty. | `references/framework/inquiry.md#Who made the good companions` |
| PT-138 · PT-L64-4007 | 5, L4007 | Let the face change last. The apparent threat makes the act of friendship cost something. *Octavius and the magistrates of Mediolanum.* | `references/voice/texture.md#The city harbouring an enemy` |
| Omit | 2, L4002 | Caesar as a heaven-sent physician. | A substantive tension with the judgement on perpetual unaccountability in Caesar 57. Keep both tests visible. |

### L65 — Artaxerxes

**7 · L4009–4052**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/086.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-139 · PT-L65-4010-4019-4021-4025 | 1, 8–9, 13, L4010, L4019–4021, L4025 | Confidence belongs to a claim at a particular distance from the teller. | `references/framework/inquiry.md#The court physician's two claims` |
| Omit | 13, L4025 | Army and casualty totals. | The report made to the king, the writer's conjecture and rival estimates are distinct quantities. |
| PT-522 · PT-L65 | 7–8, L4017–4019 | Decide between two faults by supposing the enemy free to assign the prudent man his post. | `references/framework/decisions.md#The most harmless place for a victory` |
| PT-523 · PT-L65 | 4–6, 13, 17–19, 21, L4014–4016, 4025, 4030–4034 | Give the same writer credit for a date while rejecting his explanation. Make his habitual enlargement of his own part matter to the particular charge. | `references/framework/inquiry.md#When the physician had no reason to change the date` |
| PT-524 · PT-L65 | 4–5, 24–25, 29–30, L4014–4015, 4041–4042, 4050–4052 | Distinguish slowness, confidence and fear. Reserve the last qualification until the next reign changes the measure. | `references/framework/mechanisms.md#Whom the gentle king succeeded and who succeeded him` |
| Omit | 1–3, 10–16, 19, 23, 27–29, L4010–4012, 4022–4029, 4032, 4039, 4044–4051 | Names and royal rites vary or are inaccessible. Rival claims to the killing of Cyrus were dangerous to their speakers. The poisoner’s part and the person who struck down Dareius vary. | Preserve rival narrators, the king’s interest in what was said, and testimony limited by access. The second marriage report becomes the premise of the Teribazus story. |

### L66 — Aratus

**7 · L4053–4140**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/087.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-140 · PT-L66-4076 | 13, L4076 | After the compromise has resolved the dispute, leave one reported detail for the eye. | `references/voice/architecture.md#The feet under the chariot` |
| PT-141 · PT-L66-4077-4078 | 13–14, L4077–4078 | Success in procuring funds can be surpassed by moderation when deciding their use. | `references/framework/decisions.md#Fifteen fellow arbiters` |
| PT-142 · PT-L66-4099-4101 | 28–29, L4099–4101 | A story discussed as an example can silently acquire the credit of an established fact. | `references/framework/inquiry.md#How a general got into the schools` |
| Omit | 13, L4076 | The hand of Apelles. | The account is mediated by Polemon. It does not authenticate that attribution separately. |
| PT-525 · PT-L66 | 1–3, 53–54, L4054–4060, 4134–4140 | Give a disputed proverb both edges. Distinguish the man who receives the book from those for whom it was written, then return to the family after the king’s line has failed. | `references/voice/architecture.md#Why send a man the Life he knows best` |
| PT-526 · PT-L66 | 9–11, 16, 19, 23–26, L4070–4073, 4081, 4085, 4091–4097 | Bring the defence of a league down to obedience to the smallest city. Count a gift refused, then an expense incurred without a witness. | `references/framework/lenses.md#What he paid for the privilege of being in danger` |
| PT-527 · PT-L66 | 3, 32–33, 38, L4060, 4105–4108, 4116 | Grade a witness by occasion, resources and repetition. Hear the partisan when a second witness supports this point. | `references/framework/inquiry.md#What to ask of a man’s own Commentaries` |
| PT-528 · PT-L66 | 38–45, 47, L4116–4128 | Distinguish the choice of dependence, the acts it disabled him from preventing and a needless honour he proposed himself. | `references/voice/stance.md#When the reins were gone and when he could still name a city` |
| Omit | 8, 10, 27–33, 48–54, L4068, 4072, 4098–4108, 4129–4140 | The huntsman’s supposed complicity is the soldiers’ inference. A captive woman and a sacred image compete in the story of Pellene. Boldness at night, caution in the open and prompt action after delay must stand together. | Do not flatten Philip’s acquired manners and later security into a conversion, or the reported poisoning and disputed descent into independent findings. |

### L67 — Galba

**7 · L4141–4184**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/088.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-143 · PT-L67-4142-4143 | 1–2, L4142–4143 | An impossible promise can make its own non-fulfilment a reason to repeat the original betrayal. | `references/framework/mechanisms.md#The double death in a promise` |
| PT-144 · PT-L67-4184 | 29, L4184 | Public trust can confer power on one man while a different set of men exercise it. | `references/framework/lenses.md#Pity without a wish for his return` |
| Omit | 1, L4142 | Iphicrates on mercenary appetites. | His view opens a debate, not a general maxim for command. |
| PT-529 · PT-L67 | 15–18, L4159–4166 | Separate the danger from armed men from the denial of a hearing to a helpless one. Observe whose crime a minister can make profitable. | `references/framework/decisions.md#The man who would not betray Nero` |
| PT-530 · PT-L67 | 1, 23–28, L4142, 4172–4183 | Against so many claims of fidelity set an unbought act of obedience. Make the switch precede the sword. Keep the single verdict amid variant names. | `references/voice/architecture.md#The one man worthy of the Roman empire` |
| Omit | 4–10, 19, 23–27, L4145–4153, 4167, 4172–4182 | The messenger distinguishes report from seeing Nero’s body. Verginius’ refusal persists. Otho’s former motives vary, as do the names of Galba’s killer. | Do not count all who smeared their hands as assassins. The written claims offered to Otho later served Vitellius. |

### L68 — Otho

**7 · L4185–4214**. Parallel Lives, B. Perrin tr., Delphi 2013, Ops/089.html.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-145 · PT-L68-4206-4212 | 14, 18, L4206, L4212 | A general cause explains the number and leaves the arrangement unexplained. Distinguish pointing out a place from seeing what happened there. | `references/framework/inquiry.md#What the temple can attest` |
| PT-146 · PT-L68-4204-4207-4210-4212-4213 | 13, 15–16, 18, L4204, L4207–4210, L4212–4213 | A real prospect of victory sharpens the question of whose gain it will be. | `references/framework/decisions.md#The account of both armies` |
| Omit | 4–5, L4191–4193 | The reins dropped by Victory. | The witnessed detail and its significance are different. Competing officers and troops provide their own account. |
| PT-531 · PT-L68 | 1–9, 12–13, 16–18, L4186–4198, 4202–4205, 4210–4214 | Follow the passion for a man past his orders and past his death. Give divided evidence its proper force. | `references/framework/mechanisms.md#The soldiers’ ambition to be governed` |
| PT-532 · PT-L68 | 1, 4, 17–18, L4186, 4190, 4211–4214 | Let a final small distribution retain the contradiction of the life. Distinguish the people who welcomed him from those who admired the end. | `references/voice/texture.md#What to do with money one cannot keep` |
| Omit | 3–11, 13–14, L4189–4206 | The soldiers’ initial intention is uncertain. Secundus explains the haste by Otho’s anxiety. An alternative turns on a possible conference. The account of the battle admits confusion. | Soldiers with Otho and those who surrendered elsewhere are distinct. Celsus’ argument for peace and Otho’s reckoning reach similar advice from different places. |

## Moralia

### M01 — On the education of children

**7 · L4316–4394**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/094.html. Upbringing and the choice of teachers. The reasoning or narrative belongs to this transmitted text. No independent support for identity, biography, diction or doctrine.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-269 · PT-M01-4332-4347-4384-4394 | 7, 18 and close, L4332, L4347, L4384, L4394 | Responsibility changes with the pupil. Acknowledge the resources presupposed and the rules one cannot carry out together. *Educational essay transmitted under Plutarch's name.* | `references/framework/decisions.md#An appointment nobody had thought important` |
| Omit | 7, 18, L4332, L4384 | Ranks and origins as tests of aptitude. | The order of appointments is revealing. Household prejudice and disputed authorship prevent using the passage as a personal confession. |
| Omit | 4–5, 9–17, 19–20, L4326–4330, 4341–4383, 4385–4394 | The dogs from one litter, soil spoilt by neglect, and comparison with the pupil’s former self qualify the tract’s high estimate of birth. Eurydice learns letters late for her sons. It allows discretion about admirers and condemns prolonged rancour. | Keep the attributed tract distinct. Its injunction against extempore speaking allows trained speakers freedom. Its counsel to shun politics in a gloss on beans stands beside praise of philosophical statesmen. Neither supplies a standing veto. |

### M02 — How the young man should study poetry

**7 · L4395–4750**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/095.html. A reader before a morally difficult poem. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-270 · PT-poetry | 3, L4438 | Faithfulness to a person and worthiness of imitation answer two different questions. A more attractive representation can count against the artist. | `references/framework/lenses.md#A likeness good enough to be ugly` |
| PT-271 · PT-poetry | The answer of Euripides and the lovers in Homer, L4460–4461 | A deed can supply an author's criticism of a speech. Test that possibility before imposing a hidden scheme. | `references/framework/inquiry.md#What happened before the villain left the stage?` |
| Omit | 3 and Ixion, L4438, L4460 | A blanket ban on reading figuratively. | The easier check is to see what the poet has already done, not to rule out interpretation elsewhere. |
| PT-533 · PT-poetry | 1, L4396–4405 | Address the father of an able boy by making the very gift which pleases him a reason for attending to the boy’s pleasure. | `references/voice/stance.md#The boys most in need of a guide` |
| PT-534 · PT-poetry | 2, L4407–4437 | Distinguish a device from the error shared by poet and hearer. A sincere opinion can deceive more deeply than a fable. | `references/framework/inquiry.md#Where the poet is in earnest` |
| PT-535 · PT-poetry | 8–9, L4564–4595 | Make a second judgment in the same breath. Show what an editor’s excision would cost the particular person being addressed. | `references/voice/architecture.md#Give the sword back to Achilles` |
| PT-536 · PT-poetry | 8, L4577–4585 | Distinguish an act whose motive remains open from a clear fault. Allow the contrary interpretation all the intelligence it deserves. | `references/framework/inquiry.md#A count made on the beach` |
| PT-537 · PT-poetry | 10–11, L4605–4615, 4642–4648 | Prefer forethought even to successful resistance. Intervene where another person’s hurt will come round again as one’s own provocation. | `references/framework/decisions.md#Where to put the bridle` |
| PT-538 · PT-poetry | 13, L4703–4733 | Carry the fruit of an example beyond its first subject. Let an affectionate salutation expose the limit of a reproach. | `references/voice/texture.md#The same limp in two mouths` |
| Omit | 4–7, 10–14, L4466–4563, 4616–4641, 4649–4750 | A poet may answer himself, another speaker may answer him, or the words may be altered for instruction. Consider ordinary shifts of meaning before rare dialect. Compare the simpler philosophical proposition last. | Keep the reader’s emendation separate from a textual restoration and the Greek and Trojan contrast tied to this reading of Homer. Some embedded Greek is explicitly illegible. |

### M03 — On listening to lectures

**7 · L4751–4795**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/096.html. A written version of counsel after a lecture. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-272 · PT-lecture | 1, 6, L4752, L4761 | A poor performance supplies an exercise that costs the critic something. Try replacement in private before deciding how much to despise. | `references/framework/decisions.md#Try the same subject when you get home` |
| PT-273 · PT-lecture | 11 and close, L4770, L4788, L4792–4795 | A sign of assent conceals opposite impediments. Leave the hearer real work after resolving a real difficulty. | `references/voice/stance.md#The two who nod` |
| Omit | 11, 48, L4770, L4794–4795 | A ban on questions. | The independent exercise begins after the main points are understood. |
| PT-539 · PT-lecture | 5–7, 13, L4759–4762, 4774–4779 | Distinguish a city teaching its citizens whom to follow from an inquiry after truth. Let the difference change what to do. | `references/framework/lenses.md#Where the adviser’s life does matter` |
| PT-540 · PT-lecture | 4–5, 8–9, L4758–4760, 4763–4766 | Catch a passion at work by following its eyes from one person to another. Make the man turn homeward for the inspection. | `references/voice/architecture.md#The votes after the lecture` |
| PT-541 · PT-lecture | 12, 16, L4771–4773, 4783–4786 | Allow urgency to override the rule against many questions. Keep the hearer free to answer even a beloved teacher. | `references/voice/stance.md#Stay for the bandage` |
| Omit | 2–3, 10–11, 13–15, 17–18, L4753–4757, 4767–4770, 4774–4782, 4787–4795 | The guest contributes to the feast. Early exposure eases entry. Shame and vanity cost understanding, while a slow pupil may hold fast. | The catalogue of postures governs this lecture room. A hearer’s smile during a joke and a grin during serious rebuke have different weight. |

### M04 — How to tell a flatterer from a friend

**7 · L4796–4951**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/097.html. Frankness, praise and imitative service. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-161 · PT-imitation | Opening, variation of judgement, L4797, L4808, L4815, L4820 | Change the patron's opinion alone. A change in evidence could give an honest man reason to move with him. | `references/framework/inquiry.md#The friend of the flatterer at home` |
| PT-162 · PT-imitation | The pretence of plain speech, L4857–4860 | Give the counterfeit its most imposing appearance before trying its strength on the serious offence. | `references/voice/texture.md#The weight the club will bear` |
| PT-163 · PT-imitation | Private correction, L4917–4920 | The person who makes it hardest to endure correction need not be the one who gives it. | `references/voice/stance.md#The scholar in the room` |
| PT-317 · PT-imitation | The accidents of likeness, L4825 | Unconscious mimicry among intimates is a rival explanation. Notice what the imitator selects for reassurance. | `references/framework/mechanisms.md#The painter who can do the scar` |
| Omit | The hollow club, L4857–4859 | All sharp criticism proves independence. | The counterexample is the very point. No licence to discount a useful rebuke just because its subject is small. |
| Omit | Imitation, L4825 | Treating a shared manner of speech as proof of flattery. | Familiarity also transmits mannerisms without design. |
| PT-542 · PT-imitation | 12–16, 19, L4845–4855, 4861–4865 | Carry the corruption of a single praise to the names by which a house and a state will judge next time. A rebuke can do the same office. | `references/framework/mechanisms.md#Robbery of the seed corn` |
| PT-543 · PT-imitation | 21–24, L4870–4891 | Let the recipient supply the name of an unobtrusive service. Carry the lesser cost of receiving a kindness over to dealings between cities. | `references/voice/texture.md#The theft discovered by the nurse` |
| PT-544 · PT-imitation | 25–30, 33–37, L4892–4912, 4921–4951 | Reverse the severity as opportunity passes. Invoke the man’s own better deeds. Stay for the aftercare that the listener too must accept. | `references/framework/decisions.md#Is there still time to stop him?` |
| Omit | 2–4, 7–10, 20, 22–24, 27–35, L4799–4806, 4815–4831, 4867–4868, 4883–4891, 4899–4937 | The grave counterfeit is more dangerous than the dinner hunter. Privately claimed fellow suffering can extract secrets, and a fabricated comparison can displace real friends. A complaint of personal injury weakens a just reproach. | The rebuke of Plato by Socrates returns Plato’s own rule of privacy upon him. Keep the ring and the conflicting counsel together in the account of concealed service. |
| PT-731 · PT-imitation | 22–23, L4883–4890 | A quiet service has the colouring of a genuine kindness. The very example chosen makes secrecy insufficient even by the standard immediately following. | `references/framework/decisions.md#The man who said nothing about the ring` |

### M05 — How a man may become aware of his progress in virtue

**7 · L4952–5023**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/098.html. Disagreement about the visibility of improvement. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-164 · PT-progress | Opening and the change of symptoms, L4953–4958, L5011 | Look for an intermediate change an account of sudden perfection cannot register. | `references/framework/inquiry.md#An invalid and a musician` |
| PT-165 · PT-progress | Interruption, disputation and discretion, L4966–4968, L4982–4984, L4988–4989 | Try a lesson during interruption and after its occasion has gone by. | `references/framework/inquiry.md#A different audience in the middle of the dispute` |
| PT-166 · PT-progress | 12, L5004, L5006–5007 | A conjectural sign of a settled habit falls short of a verdict on one involuntary image. *Zeno's proposed indication and its limit.* | `references/framework/lenses.md#A sign reported even in sleep` |
| Omit | 12, L5004 | A verdict from a dream. | A tentative sign credited to Zeno. A single dream cannot settle a developmental judgement. |
| PT-545 · PT-progress | 11, L4996–5003 | Distinguish being ready with a fault of one’s own from seeking help where one’s authority is at stake. | `references/framework/inquiry.md#What a man is the first to confess` |
| PT-546 · PT-progress | 14–17, L5013–5023 | Move from applause to emulation, and from the wish to be seen by witnesses of one’s choice to willingness to meet them unexpectedly. | `references/framework/lenses.md#The rest of the life one admires` |
| Omit | 3–8, 10–13, L4959–4981, 4990–5012 | A shorter loss of heart counts. A choice of studies turns inward, from retelling to putting the lesson to work. A quieter passion and a less vicious rival passion are distinct signs. | The pig aboard ship belongs to Pyrrhon. Its composure and Bion’s indifference resemble completion more than stages. The transmitted body opens in the middle of the objection. |

### M06 — How to profit by one’s enemies

**7 · L5025–5080**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/100.html. Official life under unfriendly inspection. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-274 · PT-enemy | 1–2, L5026–5027 | Omit what the recipient already has. Make room for a danger his very merits leave intact. | `references/voice/stance.md#What Pulcher has at hand` |
| PT-275 · PT-enemy | Hiero, Demus and rivalry for office, L5058, L5072, L5077–5078 | Hostility discloses unwelcome facts and conceals the work that produced a rival's success. Use the disclosure in both directions. | `references/framework/mechanisms.md#The free teacher and his blind pupil` |
| Omit | Demus, L5077 | Making enemies as a universal civic remedy. | The proposal to divert jealousy is a concession if it cannot be dislodged and is placed in a partisan fight. |
| PT-547 · PT-enemy | 3, 8–10, L5031–5033, 5068–5077 | Carry the habit home from a contest, for better or worse. Keep the expedient of discharging residual envy subordinate to the cure. | `references/framework/mechanisms.md#What war leaves in the laws` |
| Omit | 4–7, 9–11, L5034–5058, 5072–5080 | Even a false charge invites inquiry into what gave it colour. Cato’s watchers take his word and go home. A success bought by servility affords no occasion for emulation. | The friends and enemies saying goes here to Antisthenes, in Progress 11 and Flatterer 36 to Diogenes. Do not settle the attribution by tally or use a suspicion as evidence of the charge. |

### M07 — On having many friends

**7 · L5081–5135**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/101.html. An abundance of friends and the demands of adversity. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-167 · PT-M07-5091-5093-5113-5116 | 2–3, 6, L5091–5093, L5113–5116 | There are two costs, the time needed to know a person and the competing calls on a friendship already formed. | `references/framework/mechanisms.md#The coin and the calendar of friendship` |
| Omit | 3, L5092 | A fixed quota of one intimate. | The passage expressly disavows that conclusion. |
| PT-548 · PT-M07 | 1, 6–9, L5082–5085, 5118–5135 | Take up an extravagant opening comparison a second time. Count the claims that came with the advantage, then give the poet’s good counsel a new object. | `references/voice/architecture.md#A hundred hands and fifty bellies` |
| Omit | 2–5, 7–9, L5086–5112, 5125–5135 | New attractions dislodge old ties. An intimate is harder to dismiss than to admit. The plague exposes those most faithful. A life of Protean accommodation threatens character. | The demand for likeness here bears on deep friendship. Read it beside the deliberate imitation of a patron and the contrary obligation to speak freely. |

### M08 — On Fortune

**7 · L5136–5175**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/102.html. An answer to a verse attributing conduct to chance. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-233 · PT-M08-5171-5175 | 5–6, L5171–5175 | An agent can disappear from an inventory of the goods he directs. | `references/framework/lenses.md#What trade does the general practise` |
| Omit | 5–6, L5172 | The general's reply. | Also in Can virtue be taught? 3. One anecdote, not two observations of command. |
| PT-549 · PT-M08 | 1–5, L5137–5145, 5166–5171 | Give the accident its full achievement before asking for the rest of the picture. Extend the question to an entire assembly’s business. | `references/voice/architecture.md#What fortune painted` |
| Omit | 1–3, L5138–5165 | The two Alexanders give the ascription to fortune a harder trial. The spectacle of the trained elephant serves a strong claim of human supremacy. | Preserve the scope of this advocacy beside the animal dialogues and the competing speeches on fortune. Do not silently replace their disputes with the speech’s conclusion. |

### M09 — Virtue and Vice

**7 · L5176–5193**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/103.html. The warmth of clothing and the pleasure of prosperity. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-276 · PT-M09-5177-5179-5192-5193 | 1, 3–4, L5177–5179, L5192–5193 | Distinguish preserving from producing a benefit. Return to a use of prosperity once the distinction is made. | `references/framework/lenses.md#Whose warmth is in the cloak?` |
| Omit | 2, L5186, L5191 | A dream or a marital quarrel as proof of vice. | The point concerns what an outward change leaves untouched. |

### M10 — Letter of condolence to Apollonius

**7 · L5194–5589**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/104.html. Consolation after a son's death. The reasoning or narrative belongs to this transmitted text. No independent support for identity, biography, diction or doctrine.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-277 · PT-M10-5195-5196-5207-5485 | 1–3, 25, L5195–5196, L5207, L5485 | Timing is part of the proposed remedy. The consoling speaker refuses the praise of insensibility. *Consolatory letter of uncertain authorship.* | `references/voice/stance.md#A visitor who waited` |
| Omit | 3, 25, L5207, L5485 | Second personal witness to the death of Timoxena. | A different death, another addressee and uncertain authorship. Crantor is quoted here. |
| PT-550 · PT-M10 | 30, 33–37, L5524–5537, 5549–5556, 5559–5562, 5587–5589 | Distinguish the source, occasion and bearer of the wreath before declaring a father unmoved. Return from public precedents to the boy’s own known preference. *The consolatory letter, of uncertain authorship, quoting Protagoras and Aeschines among others.* | `references/framework/inquiry.md#Three garlands in a letter` |
| Omit | 4–29, 31–36, L5208–5523, 5538–5588 | The imagined lot of a creature living only a day contests untimeliness. Competing accounts of death are made to serve the same consolation. The unnamed philosopher tells Arsinoë a fable of Mourning. | Keep the speech of Silenus within the quotation from Aristotle and judgment of naked souls within Plato’s Socrates. The promised commentary is separate. The disparagement of mourners by sex and people cannot establish their actual grief. |

### M11 — Advice about keeping well

**7 · L5590–5657**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/105.html. Moschion and Zeuxippus on the physician's boundary. Keep the speaker, the other voices and the frame distinct. The outcome of a conversation can remain open.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-278 · PT-M11-5591-5602-5632-5657 | Moschion and Zeuxippus, 1–3, 13, 27, L5591–5602, L5632, L5657 | The very occupation a man wishes to protect can consume the conditions of its continuance. The opposite danger is arranging an entire life against disturbance. *Zeuxippus recounting the discussion to Moschion.* | `references/framework/mechanisms.md#The camel's eventual load` |
| Omit | 2, 13, L5600, L5632 | The reported physiological theory as a verified cure. | Trace the cost of a rigid habit. Keep the dispute over competence and the chain of report. |
| PT-551 · PT-M11 | 4–9, 12, L5603–5624, 5631 | Find the appetite encouraged by the mind after the body has had enough. Include tomorrow in reckoning pleasure. *Zeuxippus recounting the discussion to Moschion.* | `references/framework/mechanisms.md#What speaks for a second appetite` |
| PT-552 · PT-M11 | 14–16, 24–26, L5635–5638, 5651–5656 | Keep one physician’s professional credit even in the quarrel over boundaries. Carry the homely detail home to the visitor’s own door. *Zeuxippus recounting the discussion to Moschion.* | `references/voice/stance.md#The visitor at the sickbed` |
| Omit | 1–5, 10–24, L5591–5608, 5625–5653 | Voice, conversation and an easier interval after exertion have their own place in the life of a scholar. The citizen who refuses every interruption has secured the health of an oyster. | Keep Zeuxippus, Moschion, the absent physician and the reported companion apart. The Medius story serves an argument about shame. Alexander 75–77 distinguishes several reports of the last illness. Ancient regimens and causes stay in this consultation. |

### M12 — Advice to bride and groom

**7 · L5658–5730**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/106.html. Wedding advice and its unequal assumptions. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-279 · PT-M12-5659-5660-5680-5683-5698-5711 | Dedication, 19, 22, 34, 43, L5659–5660, L5680, L5683, L5698, L5711 | Proximity, a joint undertaking and an intimate union demand different evidence. A public reputation for concord can be tried at home. | `references/framework/lenses.md#A fleet, a ship or a living creature` |
| Omit | 19, 34, L5680, L5698 | A claim of equal freedom to choose friends and gods. | The advice makes the husband's circle normative even while arguing for a common life. |
| PT-553 · PT-M12 | Dedication, 13, 16–17, 42–48, L5660–5661, 5674–5678, 5710–5730 | Turn with equal particularity to the person who expected only to hear the other admonished. The husband’s ornaments expose him. The indulgence urged upon the wife leaves the very act unjust in the husband. | `references/voice/stance.md#A wedding present for two` |
| Omit | 1–12, 14–42, 44–48, L5662–5673, 5675–5710, 5712–5730 | The advice to speak through a husband and share his friends and worship remains unequal. The same image of lines following bodies exposes a flatterer elsewhere. The bride is reminded of studies, the groom to share his own. | The allowance urged on a wife in §16 and the condemnation addressed to a husband in §§42–47 have different objects. Keep those tensions and the attribution of the other letter to Timoxena. |

### M13 — Dinner of the seven wise men

**7 · L5731–5921**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/107.html. A feast retold with competing answers. Keep the speaker, the other voices and the frame distinct. The outcome of a conversation can remain open.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-234 · PT-M13-5776-5777 | Bias and the Ethiopian's challenge, L5776–5777 | Fix the time of a promise, then carry the very image from the riddle into a rebuke. *Bias and Chilon.* | `references/voice/texture.md#The sea that was stipulated` |
| PT-235 · PT-citizen-injury | 11–13, L5837–5845, L5852–5855 | Let distinct answers put different parties under obligation. Bring a grand dispute down to a thing within reach. *The sages, Periander and Aesop.* | `references/voice/architecture.md#From the commonwealth to the common cup` |
| Omit | 11, L5844 | The aristocratic likeness. | Periander sums up. Agreement of the seven on his formula is not recorded. |
| PT-554 · PT-M13 | 3–4, 10, L5742–5756, 5829–5835 | Let a speaker answer anew by an action, and a second defend a silent guest by making her critic discover his own calling. *Diocles narrating Thales and Aesop.* | `references/voice/texture.md#The seat which was refused` |
| PT-555 · PT-M13 | 13–16, L5856–5868, 5876–5893 | Give the same object two evidentiary uses. Let each speech proceed far enough to make the charge on the other hard to escape. *Cleodorus and Solon in Diocles’ account.* | `references/voice/architecture.md#An altar which has just been cleared` |
| PT-556 · PT-M13 | 17–21, L5894–5921 | Follow a marvel from the sight of its end through testimony and precaution to the further meaning the rescued man gave it. *Diocles reporting Gorgus, Arion and Periander.* | `references/framework/inquiry.md#The part of Arion’s story Gorgus could see` |
| Omit | 1–13, 17–21, L5732–5864, 5894–5921 | Thales’ reattribution, Bias’ tongue, Cleobulina’s influence on her father and Aesop’s intervention complicate both the number and the authority of the wise. Chersias withholds the frogs’ meaning. Solon brings Homer to bear on bedtime. | Diocles’ first person belongs to the dinner. A correction of contemporary reports within the fiction gives no claim to eyewitness evidence for Plutarch. |

### M14 — Superstition

**7 · L5922–6016**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/108.html. Two diseases of belief about the gods. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-168 · PT-piety | 1, 7, 10, L5923, L5964–5967, L5991 | Judge an opinion also by the disposition it adds and the help it keeps away. | `references/framework/lenses.md#Two injuries to religion` |
| PT-169 · PT-piety | 10, L5991 | Pay the cost of the comparison in one's own name. Enlarge the alleged offence by reducing its occasion. | `references/voice/texture.md#Which report would I choose about myself` |
| PT-170 · PT-piety | 11–14, L6010–6011, L6016 | An error can supply its contrary with adherents and an apparent defence. | `references/framework/mechanisms.md#A flight past the place of safety` |
| Omit | 10, 13, L5991, L6015 | A satirical hypothetical and the sacrificial narrative. | Distinguish the use of the charge from a separately established history of a people. |
| PT-557 · PT-piety | 3–6, 8–9, L5931–5959, 5969–5990 | Narrow the possible places of refuge till the refuge itself causes the fear. Show a praying man in motion. | `references/voice/texture.md#Where can the sleeper go` |
| Omit | 1, 5–13, L5923–5930, 5952–6015 | A missed sight and a monstrous misperception lead to different harms. The moon’s eclipse and the darkness of Nicias’ reason are deliberately exchanged. A golden statue may disguise hatred for a ruler. | The charge against Nicias is sharpened by this argument. Set beside the historical account of what was known of eclipses and who was on hand to interpret one. Retain ritual and national claims as the polemic’s reports. |

### M15 — Sayings of kings and commanders

**7 · L6018–6536**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/110.html. A short gift of sayings with a dedicatory argument. A framing argument, an editorial arrangement and words put in a named mouth have different force. Repeated Lives episodes are counted together.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-147 · PT-compiler-offer | Dedication, 172, L6019 | Use the recipient's own opportunity for kindness to establish the proper scale of the gift. *Dedicatory voice of the collection.* | `references/voice/stance.md#A present an emperor can accept` |
| PT-148 · PT-compiler-offer | Dedication and Cicero on Caesar, L6019, L6506 | An utterance has less to share with Fortune than a campaign. A detached saying needs its occasion restored. *Seiramnes and Cicero in the anthology.* | `references/framework/inquiry.md#The interval between the answer and the event` |
| Omit | Cicero, L6506 | Caesar and the statues of Pompey. | One repeated jest in Caesar 57. The framing contrast is useful, the episode is counted once. |
| PT-558 · PT-compiler-offer | Cotys, Philip and Antiochus III, L6047, 6113, 6188 | Turn one person at a later moment into the check upon himself. Keep the cost and the imperfect remedy. *Replies attributed to Cotys, Machaetas and Antiochus III.* | `references/voice/texture.md#An appeal to the same king` |
| PT-559 · PT-compiler-offer | Dionysius the Younger and Themistocles, L6075–6079, 6209 | Grant the other man his half of the argument, or let variant answers leave the defence unsettled. *Replies attributed to Themistocles and the younger Dionysius.* | `references/framework/inquiry.md#Who else would have succeeded?` |
| PT-560 · PT-compiler-offer | Roman sayings, L6442, 6454, 6524–6530 | The man who adds a single word to his estimate may have given his hearer the whole of his reply. *Metellus to a centurion, a young man to Augustus.* | `references/voice/architecture.md#Only ten men` |
| Omit | L6059, 6108, 6119–6120, 6248, 6264, 6268–6275, 6314, 6356, 6365–6375, 6401, 6463, 6501, 6513, 6524–6528 | The petitioner who tells a king to give up his office here addresses Philip. Compare Demetrius. Epaminondas’ oracles, Catulus’ apparent retreat and Pelopidas’ words to his wife acquire different surroundings in longer accounts. | Dedicate a collection of brief disclosures to one emperor, yet keep Augustus’ sparing a city and ordering his steward nailed to the mast in full view of one another. The bare Rubicon saying loses the interval of debate. Keep the Life for that interval. |

### M16 — Sayings of Spartans

**7 · L6537–6925**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/112.html. Words arranged under names and an anonymous sequence. A framing argument, an editorial arrangement and words put in a named mouth have different force. Repeated Lives episodes are counted together.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-149 · PT-M16-6924-6925 | Unidentified Spartans, 71–72, L6924–6925 | A checked action can give a positive answer to a question about strength. *Anonymous Spartan explaining his own restraint.* | `references/framework/decisions.md#The interval of a sword stroke` |
| Omit | Brasidas 4, L6637–6641 | The mother of Brasidas corrects the visitors. | Related under her son's name and under her own in the other collection. One answer, two editorial settings. |
| PT-561 · PT-M16 | Archidamus 5, 7, Lysander 1, 9, Various 55, L6619–6621, 6767, 6775, 6905–6908 | Notice what a change of speaker costs a story. *Variants in the Spartan collection.* | `references/framework/inquiry.md#Who saw the old man stand?` |
| PT-562 · PT-M16 | Acrotatus, Archidamus 6, Various 64, L6572, 6620, 6917 | Follow a courtesy backwards to the first night on which it failed. A refusal may give effect to an earlier wish. *An unnamed guest and Acrotatus.* | `references/voice/texture.md#What the friend borrowed for his guest` |
| PT-563 · PT-M16 | Demaratus 2, Callicratidas 5–6, Polydorus 3, L6652, 6708–6709, 6820 | Move the injury from the owner to the men standing next to him. Consider the commander’s life on the same ground. *Demaratus, Callicratidas and Polydorus, with my question as in Pelopidas.* | `references/framework/decisions.md#Whose piece of armour was it?` |
| Omit | L6541–6546, 6556–6564, 6590–6596, 6608, 6686, 6714–6717, 6763, 6780–6781, 6841–6842, 6878, 6904, 6921 | Patronymics distinguish several kings. Androcleidas intervenes under the Antalcidas heading. The collection itself allows Socrates and Ariston the same maxim. A runner’s excuse circulates among named and unnamed men. | Recurrent sayings are not independent witnesses. The suppressed speech and the daughters’ suitors give two judgments of Lysander in succession. Retain the Life’s discrimination. Leave translator’s dialect out. |

### M17 — The ancient customs of the Spartans

**7 · L6926–6981**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/113.html. Practices with reasons and a verdict on the decline of Sparta. A framing argument, an editorial arrangement and words put in a named mouth have different force. Repeated Lives episodes are counted together.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-150 · PT-spartan-training | 2–3, L6928–6929 | A practice transplanted alone may lose the preparation which made it welcome. *The cook and the account of Spartan customs.* | `references/framework/mechanisms.md#The missing ingredient of the broth` |
| PT-151 · PT-spartan-training | Closing account, L6979–6981 | The initial loss of a habit and the last sign of its survival need not be close. *Closing judgement of the customs collection.* | `references/framework/lenses.md#When they honoured the bringer of gold` |
| Omit | Closing account, L6979–6981 | Exactly five hundred years and a single cause of decline. | The sequence is part of an explanation in a transmitted collection. The figures and sufficiency of the cause are not independently verified. |
| PT-564 · PT-spartan-training | 8–11, 14–17, 23, 30, 41, L6934–6937, 6940–6947, 6953, 6962, 6977 | Find the danger and the cost in the very arrangement which produces public confidence. *Institutions and explanations in the transmitted Customs.* | `references/framework/mechanisms.md#The second man to be reprimanded` |
| Omit | 4–7, 12–13, 18–22, 25–40, L6930–6933, 6938–6939, 6948–6952, 6955–6976 | One account excludes strangers, another allows membership after discipline. The bull and the cock distinguish victories. Archilochus and the runaway shield supply the verse which the Spartans would exclude. | Preserve competing reports. The collection’s medical reasons for scant food and its praise of endurance at the altar have their own remit. |

### M18 — Sayings of Spartan women

**7 · L6982–7035**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/114.html. Speakers challenged as mothers, free women or captives. A framing argument, an editorial arrangement and words put in a named mouth have different force. Repeated Lives episodes are counted together.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-152 · PT-M18-6983-6984 | Argileonis, 240c, L6983–6984 | Accept the particular praise, yield the superlative and change the beneficiary. *Argileonis, also in Sayings of Spartans under Brasidas.* | `references/voice/texture.md#A comparison a mother declines` |
| PT-153 · PT-M18-7032-7035 | Unnamed women, 27–30, L7032–7035 | The condition removed from a question is sometimes the whole of the answer. *Third captive in this sequence, no. 29.* | `references/voice/texture.md#What the price cannot procure` |
| Omit | Argileonis, L6984 | Dialect spellings in this rendering. | The English dialect differs from the telling under Brasidas. No general style rule inferred. |
| PT-565 · PT-M18 | Gorgo 1–3, Gyrtias 1–2, Other women 10–12, L6986–6988, 6993–6994, 7015–7017 | Give the speaker the time and the pains she took before the short rebuke. *Teleutia and Gyrtias in the collection.* | `references/voice/stance.md#Before writing to her son` |
| Omit | Gorgo 6, Other women 2, 4, 7, 13–22, 26–30, L6991, 7005–7012, 7018–7027, 7031–7035 | The verse given to Tynnichus reappears in a mother’s mouth. The reply to the buyer recurs among male captives. The mother confronting fugitives anticipates the Persians in Bravery V. | Do not assume that severity is the biographer’s uniform advice, or that these parallels establish another event. |

### M19 — Bravery of women

**7 · L7036–7148**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/115.html. Deeds marshalled against a claim about the publicity of female virtue. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-177 · PT-women | Preface, 242e–243, L7037–7041 | Begin from a bereavement shared with a named hearer, then refuse the maxim which would silence commemoration. | `references/voice/stance.md#Who may be spoken of in public` |
| PT-178 · PT-women | Preface, painting and prophecy, L7042–7044 | Obtain leave to give pleasure by trying the objection where the hearer already grants the method. | `references/voice/architecture.md#The pleasure of a proof` |
| PT-179 · PT-women | Preface, lives beside lives, L7044 | Variation within each class is a check on the inference from variation between them. | `references/framework/lenses.md#One courage in different colours` |
| PT-180 · PT-M19-7049-7052 | II, the Phocians, L7049–7052 | Ask who bears the part of a decision that the majority cannot carry out on itself. | `references/framework/decisions.md#Whose vote was still wanting` |
| PT-181 · PT-M19-7083-7084 | XIII, Amphissa, L7083–7084 | Let each action have its own subject and the change of danger determine the rhythm. | `references/voice/architecture.md#A circle in the market-place` |
| Omit | XIII, L7083–7084 | The heading names Phocis. | The action is assigned by the narrative to the women of Amphissa. The short heading cannot replace the account. |
| PT-566 · PT-M19 | XV and XIX, L7091–7100, 7111–7114 | Carry the title of liberator past the first shout of liberty. Which of the dead man’s liberties are his enemies taking? | `references/framework/lenses.md#When the tyrant was dead` |
| PT-567 · PT-M19 | VI, XVI, XXVI, L7065, 7102, 7140–7143 | Follow a public change back to a small enlargement of a private wish. Reverse the motion when praise would leave a second worker out. | `references/voice/architecture.md#And many with me` |
| PT-568 · PT-M19 | XXVII, L7145–7148 | Let the sufferer ask for each new specimen until his own complaint describes the mischief. Stay for the meal at the end. | `references/framework/mechanisms.md#Two dinners for Pythes` |
| PT-569 · PT-M19 | IX, XIV, XVII, XXII–XXIV, L7072–7076, 7087–7089, 7105–7106, 7124–7133 | Rank explanations by the particular difficulty resolved. Name the authority for precisely what he saw. | `references/framework/inquiry.md#The account least like a fable` |
| Omit | I–V, VII–XIII, XVII–XXVI, L7047–7084, 7104–7143 | Keep Naxian Polycrite’s concealed lead letter separate from Aristotle’s oath, the two Alexanders in Timocleia separate, and the king’s order concerning noted houses within its stated reach. The well episode differs in the Life. Telesilla’s contested date and the correction to Herodotus qualify the Argive account. | Clea’s inquiry warrants ordering by shared and individual deeds. Neither clinical advice from Miletus nor seven centuries of proven absence from Ceos, nor one formula for conduct under tyranny, follows from these reports. |

### M20 — Roman questions

**7 · L7150–7550**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/117.html. A question about a Roman word, rite or prohibition. A candidate explanation may be a received opinion, a conjecture or a preferred reading. The form alone does not settle it.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-190 · PT-wedding | 1, L7151–7155 | Vary the force of the pair at each return, from ingredients to the limits of a promise. | `references/voice/texture.md#Fire and water` |
| PT-191 · PT-wedding | 2–3, L7156–7162 | Count what the rites actually require. The number of suggestions need bear no relation to their worth. | `references/framework/inquiry.md#Five torches and a single shrine` |
| Omit | 1–3, L7151–7162 | A uniform rule that the last proposal wins. | The order can give a moral close without a claim of historical priority. The third entry has only one suggestion. The claim about a maximum number of births is not adopted. |
| PT-570 · PT-wedding | 6, 19, 24–25, 34–35, L7171–7175, 7213–7215, 7228–7237, 7263–7271 | Challenge the report which made the question possible. Follow the alternative down to what a man must have done the day before. | `references/framework/inquiry.md#The day after a holiday` |
| PT-571 · PT-wedding | 7–9, 17, 33, 62, 108, L7176–7186, 7207–7208, 7261–7262, 7361–7363, 7530–7533 | Turn an arrangement round. The apparent recipient may be the only person who can render the service. | `references/framework/lenses.md#Who went to dinner with whom?` |
| PT-572 · PT-wedding | 40, 43, 50, 81, 111, L7285–7289, 7301–7302, 7327–7330, 7432–7434, 7539–7542 | Give the subtle account its best hearing, then admit how readily one might invent more. Recover the person who has to find the officer. | `references/framework/mechanisms.md#A door open at night` |
| PT-573 · PT-wedding | 28, 39, 82–83, 96, 113, L7245–7248, 7281–7284, 7435–7438, 7485–7487, 7547–7550 | Make permission carry its burden back with it. Let a prohibition disclose what an office obliges its holder to do. | `references/framework/decisions.md#The man who stayed in camp` |
| PT-574 · PT-wedding | 37–38, 72–75, 98–99, L7275–7280, 7395–7406, 7493–7501 | Put the object back into use before leaving the riddle with a philosopher. A separate part may need a very short answer. | `references/voice/texture.md#The augur’s open lantern` |
| Omit | 4–18, 20–33, 35–38, 41–80, 83–113, L7163–7212, 7216–7262, 7270–7280, 7290–7431, 7437–7550 | Bravery I’s origin of the family kiss is one among several here. The comparison with Chaeronea at 16, the dispute with Favorinus at 28, the stranger’s surviving registration at 43 and the absent officiant at 50 change the weight of adjacent proposals. At 83 Rome’s buried victims return the charge against Rome. | Retain etymologies, celestial and medical analogies, foreign cults and numerical speculation as alternatives with varying assent. The parenthetic interruption about vultures at L7471 explicitly gives the voice back to Plutarch and cannot be assigned to him. |

### M21 — Greek questions

**7 · L7551–7690**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/119.html. Local words, laws and commemorations. A candidate explanation may be a received opinion, a conjecture or a preferred reading. The form alone does not settle it.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-192 · PT-M21-7552-7553-7559-7562 | 1, 4–5, L7552–7553, L7559–7562 | Recover the office and the legal effect before trusting ordinary usage. | `references/framework/inquiry.md#A city's strange names` |
| PT-193 · PT-M21-7679-7682 | 54–55, L7679–7682 | An interpretation within a conditional story need not decide its historicity. | `references/framework/lenses.md#One man rich and many alive` |
| Omit | 4, L7559–7560 | An assured etymology from the duties of the office. | Two explanations survive with a different relation to the word. |
| PT-575 · PT-M21 | 8–9, 12, 39, L7567–7570, 7575–7579, 7645–7650 | Let the speech of the place put a check upon a likely derivation. A tale you reject can still need explaining. | `references/framework/inquiry.md#A month of questions` |
| PT-576 · PT-M21 | 12, 17–18, 38, 59, L7579, 7591–7594, 7643–7644, 7689–7690 | Compare the distribution in the tale with the order of the same actions in the rite. Notice the object of public reproach on either side in a war. | `references/framework/mechanisms.md#What the king does before lifting his sandal` |
| PT-577 · PT-M21 | 20, 34, 44, L7602–7603, 7632–7633, 7660–7661 | Keep another house in sight when describing the welcome home. | `references/voice/stance.md#A house of solitary eaters` |
| Omit | 8, 13–16, 19–33, 35–43, 45–53, 56–59, L7567–7568, 7580–7590, 7595–7631, 7634–7659, 7662–7678, 7683–7690 | The missing continuation in 8, the several Anthedons, the parallel clods of earth and the general’s changed words at Tarentum constrain a tidy derivation. Zoïlus in 38 is a contemporary notice. The priesthood changes hands after the suits. | Do not restore absent edict text or make the tale of the Minyads eyewitness testimony. The two tellings of the voyage with Pollis differ in what needs explaining. The government censured in 18 recurs at the close. |

### M22 — Greek and Roman parallel stories

**7 · L7691–7776**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/120.html. Similar narratives defended by the occurrence of later marvels. The reasoning or narrative belongs to this transmitted text. No independent support for identity, biography, diction or doctrine.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-154 · PT-M22-7692-7694 | Preface and pair 1, 305, L7692–7694 | An argument from a recent likeness bears on possibility. The second account must still earn credit. *Parallel Stories, compiler's avowed defence and reported chain.* | `references/framework/inquiry.md#One hand and two` |
| Omit | 41, L7775–7776 | Two oracles about dancing rustics. | A match of motifs cannot date a foundation or authenticate the oracle. |
| PT-578 · PT-M22 | 3, 16, 31–32, L7697–7698, 7725–7726, 7755–7758 | Trace what a likeness actually settles in each story. The later account may silently decide a dispute left open elsewhere. *Comparison drawn from the transmitted parallel tales.* | `references/framework/inquiry.md#The writing on two trophies` |
| Omit | 2–41, L7695–7776 | The Mucius pair changes numbers, the Tarpeia pair the compact, the Romulus pair the status of the murder account. The Fabius of 4 dies with Hannibal. Tales 9, 14 and 26 are unevenly supplied. The last pair changes the leaves and the founder’s errand. | Forty-one pairs present including stubs. Their formulas of citation and repeated plots supply no independent authentication. Do not mend the Lives or assign judgments of the bronze animals’ makers to Plutarch on this authority. |

### M23 — On the fortune of the Romans

**7 · L7777–7822**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/121.html. An imagined lawsuit over the achievements of Rome. A speech or polemic tests a case. Its adversary is heard here through a partisan selection.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-236 · PT-rome | 1–2, L7778–7780 | Force the claimants to answer unlike charges, then allow the same achievement to vindicate both. | `references/framework/lenses.md#The litigants have reputations to save` |
| PT-237 · PT-rome | Themistocles and the twins, L7803 | Carry the reply across two quarrels, then shorten it into the difference between two services. *The Feast-Day in the story told by Themistocles.* | `references/voice/texture.md#The feast and the day after` |
| Omit | End, L7821–7822 | The missing final award. | The cooperative proposal in §2 is explicit. The surviving ending cannot establish a deliberate refusal ever to decide. |
| PT-579 · PT-rome | 9, 11, L7804–7805, 7809–7810 | Supply the time allowed for a work to strengthen. Then put later dangers together, or bring one of them forward, and ask what the founder could have done. | `references/framework/mechanisms.md#When a ship must be left alone` |
| PT-580 · PT-rome | 3–4, 6–7, 12–13, L7781–7794, 7798–7799, 7814–7818 | Give the goddess a procession and then a voice. Return to the very thing that made the emergency. | `references/voice/architecture.md#The voice Fortune had left her` |
| Omit | 5–13, L7795–7822 | The prayer of Augustus gives Scipio’s courage here and Alexander’s in the Sayings. Servius’ window differs from Roman Questions 36. The speech marks the conditional account in Polybius twice and allows for losses of early chronicles before crossing to Alexander. | The speaker’s advocacy of a world held together by Rome gives the ship its direction. Do not transfer that confidence to each of the parallel Lives or supply the end of the comparison. |

### M24 — On the fortune or the virtue of Alexander

**7 · L7823–7925**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/122.html. Two exercises on Alexander's title to philosophical achievement. A speech or polemic tests a case. Its adversary is heard here through a partisan selection.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-182 · PT-alexander | Second oration, 2–3, L7873–7875 | A supply of materials does not perform the art. Turn a familiar attribution back upon a disputed one. | `references/framework/lenses.md#An army and a heap of bronze` |
| PT-183 · PT-alexander | First oration 6, second oration on wounds, L7833, L7906–7908 | The apparent choice in a title can serve an advocate. Keep the uncomfortable term of the advocate's own description. | `references/voice/architecture.md#A common cup with a harder rim` |
| Omit | First oration 6, L7833 | Conquest as full realization of universal concord. | Force appears in the praise itself. Compare the ambiguity of the dress in Alexander 45. |
| PT-581 · PT-alexander | I.7–12, II.1–2, L7834–7835, 7839–7856, 7866, 7870–7873 | Let a correction to yesterday’s argument alter the beneficiary and the evidence. A line rejected as the sitter’s speech may be apt upon his statue. | `references/voice/architecture.md#Whose good fortune was the painter?` |
| PT-582 · PT-alexander | I.7, 10–12, II.6–7, 9, 13, L7834, 7850–7853, 7896–7899, 7910, 7921–7925 | Disclose the sight for which you envy the witnesses. Mark where you take up the speaking for another. | `references/voice/stance.md#What I should have liked to see at Susa` |
| Omit | I.1–6, 9–12, II.1–13, L7825–7833, 7836–7925 | The advocate grants entire campaigns to Fortune in order to deny her one act of self-command. His king’s ring on Hephaestion’s lips does different work in I.11 and II.7. Chares gives Darius a part in the wound at Issus which the cited letter does not specify. | Do not make the entire defence a quotation, use its body of wounds to settle the order of a battle or erase the forced union and the changing judgment of the Life. The close gives the injured man the work of encouraging the unwounded. |

### M25 — Were the Athenians more famous in war or in wisdom?

**7 · L7926–7968**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/123.html. War, art and the distribution of civic praise. A speech or polemic tests a case. Its adversary is heard here through a partisan selection.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-238 · PT-M25-7928-7934-7936 | 2–3, L7928, L7934–7936 | Credit the power of the representation before asking which achievement it presupposes. | `references/framework/lenses.md#The picture and the trophy` |
| Omit | 2–3, L7928, L7935 | A neutral competition. | The speaker presses priority of action. Respect for the painter is compatible with taking a side. |
| PT-583 · PT-M25 | 3–5, L7936–7947 | Remove from a likeness the very advantage which would defeat it, and let the reader see the subtraction. | `references/voice/architecture.md#The man who ran to Athens` |
| PT-584 · PT-M25 | 4, 6–8, L7940–7946, 7954–7959, 7964–7968 | Keep the second rebuke, delivered after the pupil obeys. Make an opponent supply the very words of the comparison. | `references/voice/texture.md#A handful of seed` |
| Omit | 1, 5–8, L7927–7928, 7947–7968 | The beginning breaks into the Themistocles argument, Xenophon supplies an exception, Gorgias an honest deception. The rival choruses end with an orator compared with his namesake the general. | The raillery at Isocrates fearing even a collision of vowels is a pleading. Keep the theatre accounts and the time charged to composition in that pleading. |

### M26 — Isis and Osiris

**7 · L7970–8141**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/125.html. Stories, rites and competing keys to divine things. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-224 · PT-egypt | Apis, then 7, L7982, L7984 | Check an explanation against a neighbouring honour, then against the exact means of catching the fish. | `references/framework/inquiry.md#Why this water and these fish` |
| PT-225 · PT-egypt | 23 and the use of divine names, L8013–8014, L8115–8117 | An interpretation can abolish the subject it promises to explain. | `references/framework/lenses.md#Who steers the ship` |
| PT-226 · PT-egypt | The opposed principles and 63, L8076, L8084, L8110–8111 | A philosophical interpretation needs a case outside the emblem and a return to its peculiar parts. | `references/framework/mechanisms.md#The things that move inside the circle` |
| Omit | 63, L8110–8111 | The four moving parts. | A proposed philosophical correspondence. No claim that every practitioner or maker intended it. |
| PT-585 · PT-egypt | 1–3, 20–21, 35–37, 68, L7971–7976, 8009–8012, 8049–8057, 8119 | Address someone whose authority alters the proofs you may fairly offer. Make the need of others the occasion for an outward turn. | `references/voice/stance.md#What Clea knows already` |
| PT-586 · PT-egypt | 40–55, 58–67, L8063–8066, 8073–8076, 8084–8095, 8101–8118 | Ascend from unlike observations to the common cause without awarding it everything in which it works. Save both the inequality of the powers and the preference of the receptive nature. | `references/framework/lenses.md#Whose sinews make the strings?` |
| PT-587 · PT-egypt | 65–76, L8113–8135 | Allow the objection in its strongest form before refusing the inference on both sides. Bring the reproach home. | `references/voice/architecture.md#What did the man buy who bought Plato?` |
| PT-588 · PT-egypt | 52, 77–80, L8092, 8136–8141 | Return from the highest point to a detail promised much earlier, declining an ingenious explanation of your own kind. | `references/voice/texture.md#I still owe you the incense` |
| Omit | 4–44, 46–64, 72–80, L7977–8072, 8077–8112, 8125–8141 | Several tombs, variant Maneros stories, rival human, daemonic, physical and astronomical accounts. The text checks the flood reading by alluvium and shells, denies the identification of Typhon with the sun after reporting it and separates a contemporary quarrel over dogs and fish from the conjecture about a king’s design. | The restricted ceremonies remain undisclosed. Mark the distinction between testimony, the speaker’s own preferences, transmitted animal lore, disputed names, symbolic geometry and ancient accounts of fragrance. The cup and arrow of Alexander’s advocates cannot overrule the reservation here about the thunderbolt. |

### M27 — The E at Delphi

**7 · L8142–8191**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/127.html. An offering of different explanations for the letter at Delphi. Keep the speaker, the other voices and the frame distinct. The outcome of a conversation can remain open.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-227 · PT-delphi-E | III–VIII, XVII, L8150–8156, L8159–8160, L8176 | Separate an anecdote of origin, a use in consultation and the use in reasoning before making a case of one's own. | `references/voice/architecture.md#Five men and three uses of a letter` |
| PT-228 · PT-delphi-E | XVII–XX, L8176–8180 | Give the teacher room to change the kind of answer after the pupil has had a generous hearing. *Ammonius at Delphi.* | `references/voice/stance.md#The greeting returned` |
| Omit | XVII–XX, L8176–8180 | An editorial victory for the last speaker. | The answer has weight from its argument. Ammonius speaks, and the text does not formally declare a winner. |
| PT-589 · PT-delphi-E | I, VII–XVI, L8146–8149, 8159–8175 | Let the account of a question repeatedly evaded become a gift which puts the recipient in your debt. Let the older narrator recall his own excess with affection. | `references/voice/stance.md#The answer I had declined to give` |
| PT-590 · PT-delphi-E | XVIII–XXI, L8178–8191 | Withdraw a word in the very act of using it. Make the consequence of the change felt at home before rising to what the greeting means. *Ammonius speaking to his younger companions.* | `references/voice/texture.md#When again comes too late` |
| Omit | III–XXI, L8150–8191 | Theon makes a tripod of inference. The young mathematician finds the fifth term of one Platonic list by conjecture and Nicander sets a limit to what the lots can disclose. Ammonius welcomes the sun as image while objecting to change in the god himself. | The younger speaker’s cosmic changes and his teacher’s resistance to them remain audible. Do not turn the narrator’s qualification into withdrawal of the whole mathematical argument or its harmonics into rules. |

### M28 — Oracles at Delphi no longer given in verse

**7 · L8192–8319**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/128.html. Visitors ask why oracles have changed their form. Keep the speaker, the other voices and the frame distinct. The outcome of a conversation can remain open.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-198 · PT-guides | XIII, L8258–8259 | Distinguish the private guess from the explanation offered in company. Give the embarrassed speaker back a share of the answer. *Philinus reporting his own laughter.* | `references/voice/stance.md#Who bewildered the guides` |
| PT-199 · PT-guides | V–VII, L8227–8229, L8232–8235 | Let the disputed quality remain poor and change the means of transmission. *Diogenianus, Serapion and Theon.* | `references/framework/inquiry.md#The handwriting of Apollo` |
| PT-200 · PT-guides | XIX–XXI, XXVIII, L8282–8284, L8287, L8298, L8307, L8313 | Look for the old form still present and the new form already old. Explain the shift in ordinary use by the work each form does. *Theon's defence of changed usage.* | `references/framework/mechanisms.md#How much of the journey a verse must remember` |
| Omit | V, L8228 | The initial defence of the poetry. | Serapion questions our taste. Theon's concession is not Serapion's conclusion. |
| PT-591 · PT-guides | III–IV, L8213–8226 | Continue after the applause. Let the new objection save what can be saved of the account just given, and see how much that leaves for the first speaker to supply. *Philinus recalls Diogenianus and Theon before the bronzes.* | `references/voice/architecture.md#Too much air for our bronze` |
| PT-592 · PT-guides | X–XI, L8244–8250 | Give the sceptic the first victory. Ask which other marks the prediction bound itself to carry before the event. Compare the rival readings of the lame kingship in the Lives. *Boethus objects and Serapion answers, counting even the disputed lame king among his proofs.* | `references/framework/inquiry.md#The order in which they had to come` |
| PT-593 · PT-guides | XIV–XVI, L8260–8267 | Follow a charge of profanation a few steps round the sanctuary. Read the donor and the dispossessed aloud. Admit a distinction even between two golden women. *Theon replies to Serapion and then to a guide.* | `references/framework/decisions.md#The courtesan among the kings` |
| Omit | VIII–IX, XII, XXII–XXX, L8238–8243, 8251–8258, 8288–8319 | Statues move, frogs provoke a Stoic explanation, the flame of love survives the loss of the lyre, concealment can protect ministers and verse aid emigrants’ memories. Theon takes some credit for restored buildings while refusing to credit men alone. | These motives qualify the change to plain answers. Preserve the difference between Philinus on the sun and Theon on divine influence. Theon’s confidence that the Pythia has never erred is a participant’s defence. |

### M29 — The obsolescence of oracles

**7 · L8320–8465**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/129.html. Reported discussion of the condition of oracles. Keep the speaker, the other voices and the frame distinct. The outcome of a conversation can remain open.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-201 · PT-oracles | 5, 8, L8331, L8342 | Test an account of decline at the point where a remedy would be wasted. *Demetrius and Ammonius, replying to Lamprias.* | `references/framework/mechanisms.md#How many voices a place needs` |
| PT-202 · PT-oracles | Return to causes, 49–52, L8424, L8461–8462, L8464–8465 | A reason for discontinuing a service and an account of how it is possible can both be wanted. *Lamprias's proposal.* | `references/framework/lenses.md#What the departing musician leaves unexplained` |
| PT-203 · PT-oracles | 51, L8463–8464 | The inducement to produce a favourable sign can defeat the purpose for which the sign is taken. *Lamprias reporting the case of the priestess.* | `references/framework/decisions.md#The sign obtained by persistence` |
| Omit | 8, L8342 | Megara's three thousand and the herdsman. | The troop comparison is rhetorical. The herdsman follows the mention of Ptoüm, not an observed daily count at Tegyrae. |
| PT-594 · PT-oracles | 1–4, L8321–8329 | Defend a small sign even against the pretensions of your own art. Grant the eyewitness his measure, then look for a consequence in another place. *Cleombrotus defends the priests’ inference against Demetrius before Ammonius shifts the inquiry.* | `references/framework/inquiry.md#How much of the year was burnt away?` |
| PT-595 · PT-oracles | 6–9, L8334–8344 | Spend most of the breath on a winning appeal. Spend almost none on its success. Leave the quiet which follows long enough for the fault in your own defence to be heard. *Lamprias recounts his intervention with Planetiades.* | `references/voice/texture.md#My success with an intimate` |
| PT-596 · PT-oracles | 22–37, L8395–8421 | Separate the objection to infinity from the objection to several. Make an absurdity palpable by translating the parts into members. Bound the claim after its most ingenious defence. *Lamprias argues for the possibility and declines to assert the number.* | `references/voice/architecture.md#Let each world keep its own centre` |
| Omit | 10–23, 32–52, L8345–8405, 8416–8465 | A dispute about generations leaves the postulate of intermediary beings intact. Philip’s teacher reports the pilot’s announcement of Pan’s death. Lamprias recognizes Petron’s 183 worlds through an intermediary and has never seen his book. Ammonius restores the missing cube. Demetrius can speak only for Cilicia when he was there. | Keep reporters distinct. The Pythia’s state may vary even if the vapour does not. The painters’ pigments and steel defend a conjunction of causes, and Philip’s question about the sun remains open. |

### M30 — Can virtue be taught?

**7 · L8467–8476**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/132.html. A short challenge about the teaching of good conduct. Only the argument in the surviving passage is used. No missing conclusion is supplied.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-239 · PT-M30-8468-8476 | 1–3, L8468–8476 | Begin with the admitted instruction in little matters and pass to the direction of the whole. | `references/framework/decisions.md#What goes untaught at dinner` |
| Omit | 2–3, L8470, L8474 | The cuff and the general. | The blow to the tutor is a narrated rebuke, no teaching instruction. Iphicrates is already used in On Fortune. |

### M31 — On moral virtue

**7 · L8477–8584**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/133.html. Debate on the part of passion subject to reason. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-254 · PT-passion | Incontinence and intemperance, 446–447, L8506–8507, L8555 | A bad act may involve either a defeated judgement or judgement employed in its service. The latter requires a change in the very end. | `references/framework/lenses.md#When reason conducts the appetite` |
| PT-255 · PT-passion | 451–452, L8555, L8574 | The positive argument goes beyond detecting a wavering term in Chrysippus. Training can recruit a passion. | `references/framework/mechanisms.md#The high note has work to do` |
| Omit | 451–452, L8555, L8574 | A merely negative attack on the Stoics. | A positive account of trained emotion survives the controversy. |
| PT-597 · PT-passion | 4–8, L8498–8503, 8536–8553 | Distinguish a present movement, the capacity and the acquired habit. Seek evidence of two powers in their agreement as well as their quarrel. | `references/framework/inquiry.md#When both have yielded` |
| PT-598 · PT-passion | 12, L8569–8584 | At the very end walk into the school of those whose teaching has been opposed. Discover in their best practice the principle for which you have contended. | `references/voice/stance.md#Where has the tutor his hold?` |
| Omit | 1–12, L8478–8584 | Concessions to Zeno, competing divisions in Plato and Aristotle, the three inapplicable senses of a mean, the lovers’ ships, the scales of royal counsel and unequal estimates of poverty and death. | Retain the distinction of practical prudence from contemplation. Neither the single mention of Alexander’s grief nor an ancient account of heat and blood settles the question of a man’s disposition. |

### M32 — On the control of anger

**7 · L8585–8702**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/134.html. Sulla notices an alteration in Fundanus. Keep the speaker, the other voices and the frame distinct. The outcome of a conversation can remain open.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-285 · PT-anger | 1, L8586–8590 | A separation interrupts familiarity. Prolonged contact after the return checks the first impression. Ask what affection may have concealed. *Sulla and Fundanus.* | `references/framework/inquiry.md#What a friend can see after an absence` |
| PT-286 · PT-anger | 2, Socrates, punishment and final vow, L8591, L8605–8607, L8613, L8657, L8702 | Quiet the outward motion first. The pause has two uses and may change the verdict. Extend the trial by degrees. *Fundanus answering Sulla.* | `references/framework/decisions.md#Give the accused time enough to answer` |
| PT-319 · PT-anger | The words of Euripides and the answer to them, L8698–8701 | A habit of inspection produces the repeated provocation that is later called a disposition. It can be stopped without surrendering oversight. *Fundanus.* | `references/framework/mechanisms.md#How an inquisitive man makes himself irritable` |
| Omit | 2 and close, L8591, L8702 | Fundanus' vow as Plutarch's private journal. | A reported discipline in an exchange with Sulla. His consistency claim comes with an appeal to divine help. |
| PT-599 · PT-anger | 10–11, 13, 15, L8653–8659, 8678, 8688–8692 | Make the holder of absolute domestic power answer for two habits. If he never attends to an offence in a calm, anger will never lack a plea for being employed. Read his progress on those who live under him. *Fundanus retains the master’s punitive power even as he condemns the pleasure taken in it.* | `references/framework/decisions.md#What we do in a calm` |
| PT-600 · PT-anger | 4–7, L8603–8613, 8617–8631 | Correct one word so as to bring in the person at risk. Begin again with a medical likeness, then break it at the point where a sign becomes a cause. *Fundanus to Sulla.* | `references/voice/texture.md#A fall upon whom?` |
| Omit | 3–16, L8594–8702 | Magas’ sword recurs in Moral Virtue. The pipes there can arouse spirit, here they keep anger out of battle. Antigonus’ mild reply from the tent contrasts with his enslavement of mockers. Polemon turns an abuser into his guide to the right light for a jewel. | Fundanus denies rage the name of righteous indignation, then admits excess even where indignation is just. His confidence invites resentment. He would sooner check his trust than diminish his love. |

### M33 — On tranquillity of mind

**7 · L8703–8865**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/135.html. A requested aid sent under pressure of time. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-287 · PT-letter | 1, L8704–8706 | A messenger's departure and a reader's use determine what may be sent unfinished. | `references/voice/stance.md#The packet that could go today` |
| PT-288 · PT-letter | The active life, 13–14, L8710, L8726, L8803, L8822 | Some desires have incompatible conditions. Rest may itself agitate a man inclined to service. | `references/framework/decisions.md#What other prize went with this one?` |
| PT-318 · PT-letter | The seasick traveller, L8737 | Follow the passenger across a succession of supposed remedies. A cause carried from one to the next calls for another comparison. | `references/framework/inquiry.md#What changes ships with us` |
| Omit | Socrates and Phaëthon, L8746 | An independent additional case for the place of happiness. | The paired figures recur in On Exile. Keep the reversal there. |
| PT-601 · PT-letter | 7–10, L8762–8779 | Rebuke this particular correspondent before including yourself in a worse suspicion. Lower the admiring eye without changing the scene. | `references/voice/stance.md#The villainy which alarms us most` |
| PT-602 · PT-letter | 14–19, L8822–8864 | Use a second appearance of the same man to change the measure. Distinguish a grief enlarged by surprise from a loss felt by nature and from remorse sharpened by reason itself. | `references/framework/lenses.md#The tear the dog obtained` |
| PT-603 · PT-letter | 14, 19–20, L8822, 8864–8865 | Let a homely labour wasted and a fragrance surviving answer one another. Open out at the close from a free hour with friends to the entire spectacle of life. | `references/voice/texture.md#What stays in an emptied censer` |
| Omit | 1–20, L8704–8865 | Paccius’ request also concerned the Timaeus. Epicurus is first corrected on fitness for office and later quoted approvingly about tomorrow. The dice, the farmer’s ox and the crowns prepare the question of the calling. | The teaching about preparedness comes with a claim about the soul and death. The liberating goods he declares inalienable are reason, right opinion and virtue. Preserve both this confidence and his express concession about natural grief. |

### M34 — On brotherly love

**7 · L8866–8965**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/136.html. Childhood partnership and its adult trials. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-289 · PT-brother | 10–11, L8914–8923 | Change the company and the object of division. Keep the cost of winning in the reckoning. | `references/framework/decisions.md#What need the brothers divide?` |
| PT-290 · PT-brother | 15–16, L8939–8942 | An unequal result is a sharper grievance where both sought the same distinction. Distribute pursuits before calling for goodwill. | `references/framework/mechanisms.md#Two courses for ambition` |
| Omit | 11, L8925 | Athenodorus as a general dispensation for his brother's acts. | Generosity in dividing property cannot remedy the injury to the woman in the preceding account. |
| PT-604 · PT-brother | 8–10, 16, L8903–8918, 8943 | Date the first division by the calculated display of filial duty. Reverse the customary proportions when advising two persons separately. | `references/framework/mechanisms.md#An inheritance stolen in the father’s lifetime` |
| PT-605 · PT-brother | 17–18, L8944–8950 | Use arbitration to part cause from occasion. Preserve a divided verdict in the very presence of the model proposed for imitation. | `references/framework/inquiry.md#After the matter has been settled` |
| PT-606 · PT-brother | 1–5, 16, 19–21, L8867–8882, 8943, 8952–8965 | Let two recipients vouch for the counsel. Introduce personal gratitude without detaining intimates over what they know. End out of doors among people doing the thing advised. | `references/voice/stance.md#A gift which cannot be divided` |
| Omit | 2–21, L8869–8965 | Fingers oppose in order to grasp. The hand can work at home while its fellow is abroad. Caepio removes his seal before asking Cato why. Epicurus’ brothers earn praise even if their opinion of him was wrong. A common friend can solder two sides. An uncle offers a child refuge with correction. | Duty to kin precedes choice here, even to the point of public preference. Athenodorus’ generosity after confiscation is his own, the accusation against Xenon and the outcome in court remain explicit. The Matuta rite serves a different question in the Roman antiquities. |

### M35 — On affection for offspring

**7 · L8966–9022**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/137.html. An appeal from human conduct to the animals. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-184 · PT-parent | 2, partridge and hen, L8967–8968, L8984–8986 | Remove both the reward and the threat of a law. Then compare the same creature under two occasions of fear. | `references/framework/inquiry.md#A frightened hen as a witness` |
| PT-185 · PT-parent | The father's prospective return, L9001–9003 | Concede the calculation with a straight face and follow it to the least needy case. | `references/voice/texture.md#A want of heirs` |
| Omit | End, L9022 | Aberrant cases explained away as a disease. | The objection survives. Evidence of affection without a reward cannot establish that every parent acts from it. |
| PT-607 · PT-parent | 2–5, L8984–9003, 9016–9022 | Carry the account back before law or any precedent of repayment. Follow the argument from the first touch to the founding of cities and notice what threatens it at the edge of the surviving text. | `references/framework/lenses.md#What the first mother had been promised` |
| Omit | 1–5, L8967–9022 | Animals judge the quarrel like a foreign court. The kingfisher and the she-bear lead into physiology, the Homerid in travail and the missing fathers of men later famous. | The first mother is an imagined case against recompense. The account of milk is ancient physiology. The conjecture about poverty ends in a break and cannot explain every abandonment. |

### M36 — Whether vice is sufficient to cause unhappiness

**7 · L9023–9039**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/138.html. What is sufficient to make a life miserable. Only the argument in the surviving passage is used. No missing conclusion is supplied.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-240 · PT-M36-9035-9039 | 3–5, L9035–9039 | The inability of one cause to act alone does not establish that the other needs its help. | `references/framework/inquiry.md#Try the dependence backwards` |
| Omit | 5, L9039 | Even-handed suspension of judgement. | The last surviving sentences already argue for an asymmetry before they break off. |
| PT-608 · PT-M36 | 1–3, L9024–9036 | Put two causes at a civic letting and admit a doubtful item for the better furnished bidder. The admission matters to the strength of the result. | `references/voice/architecture.md#Who bids least to make a man miserable?` |
| Omit | 1, 3–5, L9024–9039 | An incomplete opening and broken ending frame the competition. Fire, burial customs and the injury to the already wounded extend the case. | No restoration of the missing sentences or independent warrant for the ethnography. The unequal dependency follows within the extant argument. |

### M37 — Whether affections of the soul are worse than those of the body

**7 · L9040–9059**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/139.html. Comparison of bodily distress and undiscovered illness of character. Only the argument in the surviving passage is used. No missing conclusion is supplied.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-241 · PT-M37-9051-9057-9059 | 3–4, L9051, L9057–9059 | A disorder can aggravate itself by changing the name under which its owner welcomes it. | `references/framework/mechanisms.md#The illness that keeps the adviser out` |
| Omit | 3–4, L9051, L9057–9058 | A balanced survey of illnesses. | This is a pointed argument about recognition and access to help, not a clinical scale. |
| PT-609 · PT-M37 | 1–4, L9041–9059 | Turn a prize already awarded into a second contest within the victor. Ask the question again of the actual crowd. | `references/voice/architecture.md#Call up the lawsuits one at a time` |
| Omit | 1–4, L9041–9059 | The fox’s spots are within. A sailor kept from putting in is worse off than one held in harbour. The text breaks off while assigning suits to anger, ambition and desire. | The opening Homeric words also describe a newborn in Affection for Offspring, where the argument is different. The present hearing is left unfinished. |

### M38 — On talkativeness

**7 · L9060–9179**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/140.html. The difficulty of gaining a hearing from a talker. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-291 · PT-talk | 1, 19, L9061, L9156–9158 | The first exercise for someone who will not listen is to let a question reach its addressee. The purpose may already be served by an imperfect reply. | `references/voice/stance.md#Leave him the invitation` |
| PT-292 · PT-talk | 21, L9164–9165 | Three replies to the same question earn different judgements. A second speaker reduces the proportions to one person. | `references/voice/texture.md#Is Socrates at home?` |
| PT-324 · PT-talk | 20, L9159–9163 | The first moment belongs to the questioner. A pretended invitation and a genuine request require different uses of the pause. | `references/framework/decisions.md#How long an answer must wait` |
| Omit | 19–21, L9158, L9164–9165 | The shortest answer always wins. | Courtesy can make the middle answer the better one. |
| PT-610 · PT-talk | 9–13, L9117–9135 | Do not stop at the particular betrayer. Give each man in turn the reason which excused the first. Observe how the most solemn charge travels with the story. | `references/framework/mechanisms.md#He too has a friend` |
| PT-611 · PT-talk | 22–23, L9166–9179 | Locate the temptation in superior knowledge and in the pleasure renewed by each telling. Give it another occupation. Preserve pleasure in common as a sufficient reason to speak. | `references/framework/decisions.md#The small fee of silence` |
| Omit | 1–23, L9061–9179 | Lysias writes for one hearing. The tongue both guards and betrays, from Leaena to the barber of the Piraeus, whose final question after release from the wheel extends the report in Nicias. The Spartans and the slave of Piso precede the three replies. | The farmer who recognized Seleucus had kindness and hope to plead. The reward he might have received is conjecture. Neither the costly silence of a confidant nor the strict schooling of Piso’s slave prescribes the length of a civil answer. |

### M39 — On being a busybody

**7 · L9180–9258**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/141.html. The direction given to an appetite for news. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-293 · PT-inquiry | 11, 15, L9237, L9255–9257 | Train on a permitted, trivial impulse because that is where the habit grows. Change the value of the news before testing the strongest temptation. | `references/framework/decisions.md#An unopened letter in Rome` |
| PT-294 · PT-inquiry | 16, L9258 | An appetite organised as an office makes its master hated. Distinguish the injury it seeks from an involuntary mischance. | `references/framework/mechanisms.md#The ears of the despot` |
| Omit | 16, L9258 | A secure historical derivation of sycophant. | It is one of the stories reported at the close. |
| PT-612 · PT-inquiry | 1–6, L9181–9222 | Keep the troublesome inclination in place while changing what it looks out upon. Each rejected offer discloses a further condition of the appetite. | `references/voice/architecture.md#Give the appetite a change of windows` |
| PT-613 · PT-inquiry | 7–12, L9223–9245 | Judge an appetite by what it has actually collected. Let the writer who keeps a book of other men’s faults come under the same inquiry. | `references/framework/inquiry.md#Open the box after a time` |
| Omit | 1–16, L9181–9258 | Eyes at home and abroad, the uninvited physician, Philippides declining royal secrets, news as the fisher’s catch, Oedipus as an extreme and a story of Democritus expressly rejected. | Turn the inquiry on one’s own neglected duties, in conversation with Fundanus’ warning against inspecting every household whisper. Neither the tale of Democritus nor the reported origins of names establishes history. |

### M40 — On love of wealth

**7 · L9260–9307**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/143.html. Changing uses for money and the expanding appetite. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-295 · PT-boast | 1–2, 10, L9261–9266, L9306–9307 | Ask whether obtaining the object stills the appetite, then remove the audience. | `references/framework/lenses.md#The spectators who want their supper` |
| Omit | 2, L9266 | The assertion no one borrows for bread as a population fact. | The speech against appetite goes beyond what the comparison establishes. |
| PT-614 · PT-boast | 3–7, L9269–9289 | Separate need, prodigality and the appetite that forbids its own satisfaction. Follow the last through a change of masters and ask what the heir had acquired before any money came to him. | `references/framework/mechanisms.md#What his father took away` |
| Omit | 5–10, L9280–9307 | The ash-covered ass, the glutted lion and the series of clay pipes distinguish motives and uses. The village procession at the Dionysia disappears under its finery and Telemachus admires the second house. | Gaps in the text at §§5 and 7. The reply given to Socrates or Diogenes is an imagined parody. Keep the affirmative closing claim for geometry, astronomy and virtue. |

### M41 — On compliancy

**7 · L9308–9347**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/144.html. Training a kindly disposition to refuse. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-171 · PT-cup | 1–2, L9309–9310 | A neighbouring virtue changes how hard one may press the remedy. | `references/framework/lenses.md#Shoring up the temple` |
| PT-172 · PT-cup | 5, 7, 15–16, L9324, L9326, L9344 | Practise refusal at low cost. In the harder case invoke the standard the petitioner already observes. | `references/framework/decisions.md#A cup today and a vote tomorrow` |
| Omit | 1–2, L9309–9310 | Remove all shame. | Training is deliberately gentler where respect is in danger. |
| PT-615 · PT-cup | 6–13, 19, L9325–9342, 9347 | Challenge a much admired boundary of friendship. Recover the earlier rehearsal of the wrong request. Let the man who has already yielded preserve this particular painful memory. | `references/framework/decisions.md#Even the altar is too near` |
| Omit | 3–19, L9313–9347 | Dion and the fatal invitations, the appointment of a teacher, Persaeus taking security in order to keep a friend, Plato recommending Helicon with a reservation and Lysander acknowledging his loss of influence. | An anecdote compressed for this argument can have another explanation in a Life. The words allowed to the petitioner change with his standing. Praise can procure both an improper pardon and a needless prosecution. |

### M42 — On envy and hate

**7 · L9348–9358**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/145.html. Two passions compared in origin and extinction. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-173 · PT-envy | 1–5, L9349–9355 | The object, range and avowal of two passions can part while their appearance remains alike. | `references/framework/inquiry.md#Who owns up to which passion` |
| PT-174 · PT-envy | 6–7, L9356–9357 | Try the same remedy upon both passions. Both extremes of fortune and the receipt of a favour discriminate. | `references/framework/inquiry.md#The benefit that makes matters worse` |
| PT-175 · PT-envy | 8, L9358 | Conclude the inquiry into intention with an object the hearer can divide. | `references/voice/texture.md#The part of the house to be pulled down` |
| Omit | 6, L9356 | The assertion that enemies killed Alexander. | Contrasted with the doubts in Alexander 77. No chronology of revision inferred. |

### M43 — On praising oneself inoffensively

**7 · L9359–9472**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/146.html. Exceptions to the ban on self-commendation. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-296 · PT-boast | 7, 15, 17, 20, L9398, L9430, L9450, L9459–9461 | Defence and useful emulation differ from an intrusion. An act being admired may have to be opposed although the man need not be. | `references/framework/decisions.md#What use has the audience for my good opinion of myself?` |
| Omit | 17, 20, L9450, L9461 | Permission to mention a triumph whenever criticising someone else. | The danger of enhancing oneself at the expense of a disgraced person remains. |
| PT-616 · PT-boast | 1–5, 12, 16, L9360–9388, 9405–9408, 9444–9449 | Have regard to the choice you leave your hearer. On the right occasion risk a high claim and exact no confirmation. Offer the past as security for a present danger. | `references/voice/stance.md#With his back to Charybdis` |
| PT-617 · PT-boast | 8–13, 17, L9399–9420, 9450–9457 | Let the compliment under correction supply the matter and the terms of the amendment. Ask what feat we have taught the bystander to envy. | `references/voice/architecture.md#Correct the encomium` |
| Omit | 3–22, L9375–9472 | Pelopidas and Epameinondas at trial, Cicero and Scipio, shared credit with an assembly or a god, Nestor first stirring men then checking them, and praise concealed in the recital of a great man’s greeting. | The philosopher answering the actor is hypothetical. The dying statesman supplies his own valuation. Lines about the theatre and the thinner dinner guest belong to the comic poet. |

### M44 — On the delays of divine vengeance

**7 · L9473–9574**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/147.html. Conversation after the departure of an objector. Keep the speaker, the other voices and the frame distinct. The outcome of a conversation can remain open.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-204 · PT-reward | 1–3, L9475–9479, L9486–9487 | The company can improve a departed adversary's argument by distinguishing failures of deterrence, belief and learning. *Patrocleas followed by Olympicus.* | `references/voice/architecture.md#After the objector has gone` |
| PT-205 · PT-reward | 5–6, L9490, L9493–9494 | A delay has different possible uses for the agent, the offender and the company. | `references/framework/mechanisms.md#What the spectator is learning` |
| PT-206 · PT-reward | 19–22, L9551, L9557–9559 | Vary the analogy precisely where the objector's likeness breaks off. Keep the new difficulty in view. | `references/framework/inquiry.md#How far the physician can follow Bion` |
| PT-326 · PT-reward | 9–10, L9510–9514 | A refutation can move the event whose timing is at issue. Its reach depends on the torment actually alleged. | `references/framework/lenses.md#At what hour did the punishment begin?` |
| Omit | 2–3, L9476–9479, L9486–9487 | The objection from late correction of a horse. | Formerly given to Patrocleas. Olympicus adds loss of faith in providence after Patrocleas has spoken. |
| PT-618 · PT-reward | 12–16, 21, L9531–9547, 9558 | Test the indignant man first on an inheritance he is glad to acknowledge. Then give the distinct grounds of continuity in city and household. Preserve the exemption. | `references/framework/lenses.md#The portion proclaimed for Pindar’s children` |
| PT-619 · PT-reward | 4–5, 12–13, 17–18, L9488–9490, 9531–9545, 9548–9550 | Ask leave to conjecture and then take full advantage of it. Concede your friend’s strongest point about doubtful instances. Mark where reverence commits you. | `references/voice/stance.md#Give me leave to be bold` |
| PT-620 · PT-reward | 18, 22, L9550, 9559–9574 | Announce the tale and postpone it. Let the company secure payment. Begin with the conduct that made men ask for the story, restrict even the voyager’s sight and carry the earlier objection into the vision. | `references/voice/architecture.md#They have kept back their applause` |
| Omit | 6–22, L9494–9574 | Cecrops is uncertain. In Delphi’s rendering Patrocleas adds the use of bad rulers against others. The dagger, statue and swallows lead from fitness of occasion to an inward punishment. Timon objects to punishing twice and disapproves Alexander’s treatment of the Branchidae despite admiration. | The myth returns to a difficulty the argument cannot simply silence. It distinguishes correction and incurability, and even wins Nero a change of shape for freeing the Greeks. The vision is mediated, its colours and the three lakes belong to it. The attribution of the opening speech to Epicurus in this rendering should not make the scene a historical meeting. |

### M45 — On fate

**7 · L9575–9627**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/148.html. An exposition of conditional order and agency. The reasoning or narrative belongs to this transmitted text. No independent support for identity, biography, diction or doctrine.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-242 · PT-M45-9576-9585-9591-9627 | 1–3 and the civic analogy, L9576–9585, L9591, L9627 | Separate a general conditional from an assertion about the person to whom it will apply. *The transmitted treatise addressed to Piso.* | `references/framework/lenses.md#The deserter not named in the law` |
| Omit | Conclusion, L9627 | The promised detailed comparison. | A later examination is promised, not available here. |
| PT-621 · PT-M45 | 5–10, L9594–9621 | When an outcome looks contrived, recover each separate end. Keep what is possible apart from what is at our disposal and what impulse achieves apart from deliberate choice. *The transmitted treatise to Piso explaining the example in the Phaedo.* | `references/framework/mechanisms.md#Who set out to postpone the execution?` |
| Omit | 2–11, L9582–9627 | The finite cycle and the qualification concerning the writer’s present activity precede the law. Distinguish the three providences from substantial fate in three parts. The relation of the second providence to the chain is left open. | This is a transmitted Platonist scheme. The rival Stoic headings close the extant sketch without the promised fuller inquiry. |

### M46 — On the sign of Socrates

**7 · L9628–9774**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/149.html. Competing accounts of a sign within the account of a revolt. Keep the speaker, the other voices and the frame distinct. The outcome of a conversation can remain open.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-207 · PT-sign | 11–12, L9664–9665, L9668–9670 | A slight indication can matter by the condition of the balance or the experience of the observer. *Galaxidorus answering Pheidolaus.* | `references/framework/inquiry.md#The drachm that turns the scale` |
| PT-208 · PT-sign | 20–23, 34, L9721–9726, L9735–9736, L9774 | Leave an absence in the hearing, follow a reluctant story and return from it to the unfinished business. *Caphisias reporting Simmias and his hearers.* | `references/voice/architecture.md#The question one would put to Timarchus` |
| Omit | 20–23, 34, L9721, L9724–9725, L9736, L9774 | A decisive verdict at the end of the myth. | The missing reply is acknowledged and the political narrative resumes. |
| PT-622 · PT-sign | 1–5, 27–30, L9630–9648, 9751–9767 | Ask at what point your hearer’s knowledge ends. Recover the interval between two reports which knowledge of the outcome has collapsed. What must the suspected witness have known? *Caphisias answers Archedamus, including Charon’s account of the interview.* | `references/framework/inquiry.md#The house the informant did not name` |
| PT-623 · PT-sign | 3, 25–34, L9637–9638, 9747–9774 | Set the open house beside the refusal of the sword. Retain what each feared, what each prepared and the exact danger the refusal foresaw. Do not distribute courage according to membership of the plot. *Caphisias recalls Theocritus’ challenge and his brother’s reasons on the night of the rising.* | `references/framework/decisions.md#Leave someone whose counsel the city can trust` |
| PT-624 · PT-sign | 13–16, L9672–9702 | Allow the giver his noble purpose. Answer from the company’s own practice, distinguish the exercise from the proof and end as a petitioner yourself. *Epameinondas to Theanor on the gift for the care of Lysis.* | `references/voice/architecture.md#The one kindness still to be asked` |
| Omit | 5–12, 17–34, L9646–9670, 9703–9774 | A spear and seal pass without knowledge of the tomb. Simmias knew a document and declines to identify the tablet. A lost bridle and Chlidon’s assault on his wife interrupt two readings of the dream. The voice in the crypt limits even its own account. Theanor brings his swimmers near shore. | The frame makes Caphisias a participant with partial hearing. His narrative and Pelopidas have different centres of attention. Keep his admiration even for Leontiades’ courage and his judgement against the gaoler, alongside the cost of the liberation. |

### M47 — On exile

**7 · L9775–9916**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/150.html. A speech in aid of a banished friend. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-280 · PT-exile | Opinion, 5, 8, 11–12, L9792, L9796, L9810–9812, L9846–9853 | Ask what the sentence actually fixes. The freedom to choose a city cannot console someone confined to one island. | `references/framework/decisions.md#The charge against an exile` |
| PT-281 · PT-exile | Final juxtaposition, L9914–9916 | Close an argument about place by putting the highest and the lowest places under opposite occupants. | `references/voice/architecture.md#Where a man may find his occupation` |
| Omit | 11–12, L9846–9850 | All exiles free to choose their city. | The limitation belongs to the advice itself. |
| PT-625 · PT-exile | 5–7, 13–17, L9790–9830, 9854–9916 | Answer the injured man in the language by which he proves his injury. Let him put the lament beside its sequel. Keep the rebuke, even where the poet has given a mother better ground to mourn than her critic will allow. | `references/voice/architecture.md#Ask the exile to read a few more verses` |
| Omit | 1–12, 17, L9775–9853, 9900–9916 | The comparison of friends embracing a drowning man bears on the manner of giving comfort. Choaspes, the seasons and the migrating teachers enlarge the country, before Empedocles takes the soul off earth entirely. | The friend addressed has money, leisure and a choice. The retort about water and fire in Argos scarcely meets Jocasta’s grief at having been absent. |

### M48 — Consolation to his wife

**7 · L9917–9934**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/151.html. A letter on the death of a daughter. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-282 · PT-girl | 1–3, L9918–9924 | Begin where the missed message leaves the two parents. The child's particular act makes a shared claim upon memory before any general counsel. | `references/voice/stance.md#The nurse and the playthings` |
| PT-283 · PT-girl | 4–7, L9925–9928 | Judge affection by the care a person gave. The public rituals by which observers measure it can prolong a condition they expect to relieve. | `references/framework/mechanisms.md#The quiet house` |
| PT-284 · PT-girl | 8–11, L9929–9934 | Change the point of comparison without cancelling an interval. Distinguish the deprivation imagined by a parent from a want the child could feel. The final ground is shared worship. | `references/voice/architecture.md#The two years in between` |
| Omit | 3, 6–11, L9921–9924, L9927–9934 | No third party, no thesis and no citation in an intimate letter. | Clymenê, Aesop, Theon's sister, Homeric criticism and the shared rites enter after the remembered child. The charge concerns most mothers in his account. He singles out his wife’s care of Charon for admiration. |

### M49 — Table talk

**7 · L9936–10809**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/153.html. Recollected inquiries among guests on different occasions. Keep the speaker, the other voices and the frame distinct. The outcome of a conversation can remain open.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-212 · PT-M49-9950-9957 | I.1, L9950–9957 | A change of company changes the means of teaching before it changes the seriousness of the end. | `references/voice/stance.md#What sort of company have we` |
| PT-213 · PT-M49-10030-10033-10038 | I.8, L10030–10033, L10038 | A difficulty for the last answer makes the next subject. An analogy must still pay for the passage between senses. *Lamprias and the preceding speaker.* | `references/framework/inquiry.md#The rose held at a distance` |
| PT-214 · PT-M49-10041-10044 | I.9, L10041–10044 | Test an attractive property against what practitioners deliberately add, then ask what they count as finished. | `references/framework/inquiry.md#Ashes in the wash` |
| PT-215 · PT-M49-10061-10065 | II.1, L10061–10065 | A ready answer and something uncommon to tell can coexist. | `references/voice/stance.md#The question which lets a guest shine` |
| PT-216 · PT-M49-10097-10103 | II.3, L10097–10103 | A private oddity starts an inquiry. An image given to one side supplies the other with an objection. *Sylla, Firmus and Senecio.* | `references/voice/architecture.md#An egg opens the world` |
| PT-217 · PT-crown | III.1–2, L10164–10169, L10175–10179 | Borrow the image of the completed speech to object to one part and open a place for a younger voice. *Ammonius and Erato.* | `references/voice/texture.md#One leaf of the chaplet` |
| PT-218 · PT-M49-10270-10277 | IV.3, L10270–10277 | Several causes can survive together when they enlarge a gathering by different means. | `references/framework/mechanisms.md#How the wedding doubles the guests` |
| PT-219 · PT-M49-10356-10357 | V.6, L10356–10357 | Start with the prediction that went wrong. Give the material explanation room beside the social one. | `references/voice/architecture.md#How the room grew at supper` |
| PT-220 · PT-M49-10417-10420 | VI.5, L10417–10420 | Separate the observation inherited from a teacher from the proposed reason and from the very material observed. | `references/framework/inquiry.md#The stone and the assertion` |
| PT-221 · PT-M49-10559-10564 | VII.9–10, L10559–10564 | The present company can be included in the very doubt it is entertaining. *Nicostratus and the company.* | `references/voice/stance.md#A deliberation on deliberating` |
| PT-222 · PT-M49-10647-10655-10657-10660 | VIII.9, L10647–10655, L10657–10660 | A limit to the kinds of material available does not set the date of their combinations. | `references/framework/mechanisms.md#All diseases at the starting rope` |
| PT-223 · PT-M49-10789-10795-10806-10809 | IX.15, L10789–10795, L10806–10809 | Set a small prize in view and let a need for discrimination summon the theory. *Thrasybulus and Ammonius.* | `references/voice/architecture.md#More heat than art` |
| PT-327 · PT-M49-10278-10286 | IV.4, L10278–10286 | Invite a partisan by place of origin. The answer makes his challenger share the burden and the grounds change in passing. *Polycrates and Symmachus in Callistratus' company.* | `references/voice/stance.md#Two defenders for the same dinner` |
| Omit | IV.7–10 and IX.7–12, L10300–10307, L10729–10741 | Questions with headings and little or no answer in the supplied text. | The series is incomplete. No arguments supplied for titles alone. |
| Omit | VI.5, L10418–10420 | An ancient account of cooling water with metals. | The wording changes, and the table arguments are not instructions to use lead. |
| Omit | VIII.9, L10657 | Exact combinatorial totals in an analogy. | An illustration of the number of mixtures. No certification of the arithmetic as transmitted. |
| PT-626 · PT-tabletalk-I.2-3 | I.2–3, L9964–9991 | Begin with the offence. Give an answer which changes with the company. Let a brother judge the judge by another end, then put the rearrangement in his hands. The next inquiry makes the dignity of a seat turn on a vacant corner. | `references/voice/stance.md#My sentence corrected from the low couch` |
| PT-627 · PT-tabletalk-I.3-4 | I.3–4, L9989–9997 | Compare a privilege in several cities. The best name for a place of honour may be that of the duty which must reach it. Offer the geometry of the room among competing explanations. | `references/framework/decisions.md#The messenger at the corner of the couch` |
| PT-628 · PT-tabletalk-I.6 | I.6, L10019 with Alexander 23, L2865 | Keep the force of a counterargument which draws a different inference from the same sleep. Name the speaker who adduces the record. Ask what the conduct cost his better friends. *Philinus at supper beside the biographical account.* | `references/framework/inquiry.md#A long time over the cup` |
| Omit | I.4–10, II proem, L9995–10059 | Theon’s image of coasting just off land holds mirth and seriousness close. Sossius borrows the three causes of music. Theon answers the laundry argument with the bather. Philopappus keeps the inquiry going even if the cucumber was in the honey pot. | Preserve the collection’s acknowledged order of recollection, not a transcription of successive feasts. The joined rays, dying fox and oil of salt belong to these explanations, not instructions or observations verified here. |
| PT-629 · PT-tabletalk-II.1 | II.1, L10075–10091 | Put the storyteller at the safe end of the voyage. Recover the missing half of a joke and identify who has been induced to supply it. Change one listener or the standing of the jester. A complaint can carry the warmest thanks. | `references/voice/texture.md#How a man gets a tableful of accusers` |
| PT-630 · PT-tabletalk-II.4-5 | II.4–5, L10107–10124 | Three sorts of priority. Check what the floor accommodates, what the poet repeats, and what successive need the order of events could represent. | `references/framework/inquiry.md#How running came last` |
| PT-631 · PT-tabletalk-II.7-8 | II.7–8, L10134–10141 | One cause can produce both the delay and the sight that explains it to the sailor. In the very next company of examples the difficulty lies elsewhere. Which animals can the breeder possibly show you afterwards? | `references/framework/mechanisms.md#The fish on the hull and the colt that got away` |
| PT-632 · PT-tabletalk-II.10 | II.10, L10151–10156 | Give the critic his true measure. Then watch the diners’ hands. Ask who must acquire the habit of equality and what the separate portion leaves in common. | `references/framework/decisions.md#What I divided when in office` |
| Omit | II.2, 6, 9, III proem and 1–2, L10095, 10128–10130, 10145–10179 | Lamprias’ appetite supplies Aristotle a defender. The gardeners and Soclarus disagree on the stock. Patroclias pleases on the flesh, the lice remain in dispute. Wine reveals through talk. Erato defends pleasure before Trypho defends use. | Preserve the distinct physiological conjectures as arguments. The pleasure in a conjecture never makes the grafts or the effect of the berries reproducible facts. |
| PT-633 · PT-tabletalk-III.5-6 | III.5–6, L10193–10208 | A charge brought against Epicurus by keen young opponents sends a physician back to the setting of the inquiry. Let him make his strongest case, then mark the limit of his recollection. Soclarus gets his reply. *Zopyrus answering the students before he admits that the particulars escape him.* | `references/voice/stance.md#Ask where the question was put` |
| PT-634 · PT-tabletalk-III.8 | III.8, L10220–10221 | Distinguish the strength of a passion from what is still at its service. Give the contrary account of the passion itself an equal hearing. | `references/framework/mechanisms.md#The man still able to make a nuisance of himself` |
| Omit | III.3–10, L10183–10240 | Florus uses the same appearances to reach the opposite conclusion. The reply on wine is on demand. The young men differ on quantity and quality of new wine. Winter sun is a difficulty for Moschio’s explanation. | Preserve the counterexamples without carrying over physiology, lunar properties or remedies. Aristo refuses his own cup. The speaker knows he was joking. |
| PT-635 · PT-tabletalk-IV-proem | IV proem, L10242 | Translate the counsel across settings only after narrowing the noun. Distinguish a first good disposition from what only time and virtue bestow. | `references/framework/lenses.md#What to carry home from supper` |
| PT-636 · PT-tabletalk-IV.4-6 | IV.4–6, L10286–10299 | Notice when the traveller’s question has silently become the traveller’s answer. Preserve the guesses, who contradicts whom and where even the most confident speaker loses sight of his witnesses. *Juxtaposition of the guesses of Callistratus, Lamprias and Moeragenes, whose last speech breaks off.* | `references/framework/inquiry.md#Who has been inside the temple` |
| PT-637 · PT-tabletalk-V-proem-and-1 | V proem and 1, L10309–10316 | Find one apparently negligible choice in which the theory has to explain the difference between two pleasures. Give the rival the very thing the imitator seems to need. The audience supplies an uncomfortable end. | `references/voice/texture.md#The rival who brought a real pig` |
| PT-638 · PT-tabletalk-V.2-3 | V.2–3, L10319–10332 | A custom can be ancient, be abolished and be restored. A mass of testimony to the middle period does nothing to prevent this. When deciding whether to abolish a prize, check the antiquity of the model invoked against it. | `references/framework/inquiry.md#The displaced crown` |
| Omit | IV.1–7, L10246–10301 | Philinus turns his physician host against his cook. Marcion’s defence of variety stops short of pastries. Thunder can furnish, or reveal, mushrooms. A qualification survives even the case for sleepers. The Jewish interlocutor is absent. | No endorsement of thunder lore or of the company’s reports about the Jews. The sixth conversation breaks off in mid-speech, before four titles. |
| PT-639 · PT-tabletalk-V.5-6 | V.5–6, L10347–10357 | Find the point where the thing that increased has ceased to be the thing we desired. Preserve the number of friends by altering the intervals of hospitality. Let the particular occasion claim its exceptions. | `references/framework/mechanisms.md#The last man in the dance` |
| Omit | V.4–10, VI proem, L10336–10396 | Achilles has rested while his guests have fought. Soclarus asks about fathers and the man who looked at himself. Caius protests the subtraction of life from the images. The apple’s skin, the fig’s bitterness and the Egyptian abstention from salt each invite a reversal. | A conjecture offered after a great cup is a poor witness to settled doctrine. Preserve both the serious appeal to physical effluvia and the refusal to let thinking images loose at midnight. Timotheus’ morning after Plato bears on both appetite and recollection. |
| PT-640 · PT-tabletalk-VI.1-3 | VI.1–3, L10400–10411 | Give the plausible explanation in the fewest words that make its success apparent, then put the original question again with the missing verb. A want can subsist beside a great supply. | `references/framework/inquiry.md#The missing increase` |
| PT-641 · PT-tabletalk-VI.4 | VI.4, 6, L10415–10416, 10424–10427 | When contrary effects are attributed to the same agent, specify what changed. Ask first what a covering has received from the thing it is said to change. | `references/framework/mechanisms.md#Who warmed the bed` |
| PT-642 · PT-tabletalk-VII.4 | VII.4, L10495–10503 | Take a little observance seriously without making one explanation dislodge the others. Find the person whose need comes after yours. Lucius closes with the sanctity of the table on his grandmother’s authority. | `references/framework/decisions.md#Leave the lamp alight` |
| Omit | VI.7–10, VII proem and 1–4, L10431–10453, 10455–10503 | Niger has learned his master’s faults. The civic expulsion of famine turns into a dispute about a collapse on the march. Oil and the fig tree return. The Spartan door forbids what the collection attempts. Nicias presses the case from choking, and the reply for Plato ranks the accounts very unequally even as it admits uncertainty. | Keep the narrator’s fallible partisanship. His defence of Plato’s lung theory sits uneasily with his own use of Erasistratus in VI.3. The horns story turns upon what is left uncovered. The same air may preserve oil and hurt wine. No clinical conclusions. |
| PT-643 · PT-tabletalk-VII.6 | VII.6, L10524–10535 | Start with a trifle about a latecomer. When the answer makes a decent invitation impossible to accept, count the parties again and give each his share of the civility. | `references/voice/architecture.md#Who can invite the shadow?` |
| PT-644 · PT-tabletalk-VII.5 | VII.5, 7–8, L10507–10520, 10539–10546 | The very interruption which spoils one company saves another. Let an opponent decide a narrower question. Preserve his surprising choice, Philip’s protest and your own preference. | `references/voice/stance.md#When to send for the piper` |
| Omit | VII.5–9, L10507–10558 | The pot taken up by its ears and the captured gate belong to Lamprias. Philip answers another Stoic. Diogenianus needs a grammarian at each elbow for Old Comedy. Glaucias gathers precedents before giving arguments. | Do not collapse the house’s several Lamprias notices into a single authority or accept the speaker list as proof of a familial relation. |
| PT-645 · PT-tabletalk-VIII.2 | VIII.2, L10579–10582 | Admit a saying to conversation without putting it in a book. Keep the speaker of the political analogy apart from the last explanation. Let the puzzled interruption demand the likeness and the small adverb exact a second answer. | `references/voice/architecture.md#Do not lose the word always` |
| PT-646 · PT-tabletalk-VIII.3 | VIII.3, L10586–10596 | Grant an opponent his postulate and refuse the use he makes of it. Reverse two circumstances. Allow the next speaker to dispense with half of your own explanation. End by asking what moved the observer to act in the first place. | `references/framework/inquiry.md#Who calls out in the night` |
| PT-647 · PT-tabletalk-VIII.8 | VIII.8, L10637–10645 with IV.4, L10286 | Turn the concession of estrangement around. If there is no tie of mutual service there may also be no ground of quarrel. Examine where necessity begins in the story of men hungry at sea and where it has ended in the city. | `references/framework/lenses.md#Which of our crops has the mullet eaten?` |
| PT-648 · PT-tabletalk-IX.1 | IX.1, 5–6, L10672–10691, 10713–10727 | Let one boy’s line outweigh courtly ingenuity, then keep the failure of the same art in the same room. A new example can restore a hurt disputant to the office of correcting his friends. | `references/voice/texture.md#How Hylas came back to the argument` |
| PT-649 · PT-tabletalk-IX.12-13 | IX.12–13, L10741–10767 | Invite the scoffers to contribute by putting a matter properly theirs. Read challenge, proclamation and oath in order. Recover what each would take as proof, even what the apparent victor himself still thinks wanting. | `references/framework/inquiry.md#Who put killing into the bargain?` |
| Omit | VIII.1, 4–10, IX.1–12, L10571–10575, 10600–10666, 10672–10741 | Coincidences allow a day’s difference for Pompey. Theseus still owes Praxiteles a reason for his choice. The Nile’s cold and stillness compete. The latecomers and the rival grandfathers lead into playful etymologies. Lucius permits conjecture. Nestor recalls local priests. Autobulus insists upon the season of use. | No reconstructed terms for missing Greek. The numerical scoffer and the count that puts Ajax twentieth check the rush to providence. Keep the broken Poseidon comparison, five titles and the surviving odd and even repartee distinct. |
| PT-650 · PT-tabletalk-IX.14 | IX.14, L10771–10788 | Improve the arithmetical account before asking why it fits these divinities in particular. Reverse the proposed distribution and justify it by the greater disorder below. Leave the attribution of the intervening speech open. | `references/voice/architecture.md#One Muse will be enough for heaven` |

### M50 — Dialogue on love

**7 · L10811–11076**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/164.html. A debate at Thespiae retold in a family. Keep the speaker, the other voices and the frame distinct. The outcome of a conversation can remain open.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-243 · PT-love | 3–4 and the answer about friendship, L10825–10830, L11064 | Let a man laugh at the seeming contradiction. Give the person laughed at his own distinction and test it in turn. *Daphnaeus and Protogenes, with the later defence in Autobulus' account.* | `references/voice/stance.md#What Protogenes would admit to defending` |
| PT-244 · PT-love | 3 and 26, L10826–10827, L11075–11076 | The agent who had most to lose by an answer can finish a dispute by changing what he does. *Autobulus on his father's company and the report of Diogenes.* | `references/voice/architecture.md#The wedding waits for its judges` |
| Omit | 2–4, L10825–10830 | Precise assignment of advocates in this rendering. | The names alongside the parties pull against the recorded positions. Retain what is spoken, no inference that a lot assigned convictions. |
| PT-651 · PT-love | 7–11, L10863–10879 | Turn the imperial instruction against its domestic application. Give the older wife a real capacity to guide the man while keeping the speaker’s unequal conception of authority. *The father’s reply as reported by Autobulus.* | `references/framework/decisions.md#How to keep a wife from outweighing her husband` |
| PT-652 · PT-love | 12–16, 18, L10880–10949, 11007–11015 | Once a personal dispute is interrupted, admit the question that puts both parties in difficulty. Use the opponent’s account of a neighbouring god. Come back to an argument omitted in the heat of answering. *The father answers Pemptides in Autobulus’ account.* | `references/voice/architecture.md#What will you do with Ares?` |
| PT-653 · PT-love | 19–21, L11016–11044 | Pursue the likeness till its terms pull in opposite directions. Give the visible thing a second office as an instrument of recollection. Then make the rival explanation answer the same objection. *The father resumes the Egyptian comparison at Soclarus’ insistence.* | `references/framework/mechanisms.md#Where the comparison of sun and Love reverses` |
| PT-654 · PT-love | 22–25, L11047–11074 | Refuse the convenient slur even on a rival kind of love. Bring the witness as close as Delphi. The strength that costs the condemned woman sympathy counts against her judge. *The closing example in the account given by Autobulus.* | `references/voice/stance.md#The pleasure the emperor could not give her` |
| Omit | 1–6, 10–12, 17–26, L10813–10862, 10875–10880, 10961–11076 | The opening refuses scenery and promises drama. The mother goes to sacrifice. The joke about strength of affection and the advocates’ subsequent arguments complicate the opening labels. The widow supposes a willingness which Soclarus would turn into a stratagem and Anthemion disputes. The officials themselves disagree. | Baccho has no comparable final speech. Distinguish Cleomachus’ competing identities, Camma’s second setting and the break after Gorgo. Praise for courage, condemnation of sexual relations and the refusal of Bion’s universal joke coexist. The extinction of the dynasty is interpreted as retribution in the narrative. |

### M51 — Love stories

**7 · L11078–11089**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/166.html. Five narratives of pursuit, violence and redress. The reasoning or narrative belongs to this transmitted text. No independent support for identity, biography, diction or doctrine.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-155 · PT-love-stories | I and IV, L11079, L11087 | Follow the champion of a procedure past the first outcome adverse to him. *The two stories of Aristocleia and Callirhoë.* | `references/framework/decisions.md#Who proposed that she should choose` |
| PT-156 · PT-love-stories | II–III, L11081, L11083–11085 | A previous failure is allowed to speak before the next complainant reaches the magistrate. *Nested testimony in the third Love Story.* | `references/voice/architecture.md#The second petitioner` |
| Omit | III–V, L11085, L11087, L11089 | The dream, a voice from Helicon and the earthquake. | Reported signs do not settle the causes of battles or natural events. No imitation of the violence. |

### M52 — A philosopher ought to converse especially with men in power

**7 · L11090–11113**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/167.html. The use of philosophy to a person of influence. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-297 · PT-M52-11091-11094-11112-11113 | 1, 3–4, L11091–11094, L11112–11113 | Through one man's judgements a teacher may affect many. Check whether the mind is still capable of taking the impression. | `references/framework/mechanisms.md#How far the engraver's hand reaches` |
| Omit | 4, L11113 | Advice accepted simply because the access is prestigious. | Sicily tests the inference. The effective condition is an impression governing acts. |
| PT-655 · PT-M52 | 1–3, L11091–11108 | Ask whose good the speaker wants, including in the apparent refusal of influence. Limit the pursuit of reputation by the confidence required to do good and the pursuit of a powerful friend by his willingness. | `references/framework/decisions.md#The man too ambitious to visit Sorcanus` |
| Omit | 2–4, L11095–11113 | The two kinds of speech seek friendship with oneself and one’s neighbour. The retired philosopher has no need of a crowd. Even Epicurus prefers giving. The sower may have conquest in view. | The large field alone cannot settle the intention. The palimpsest makes Dionysius the limit to the political benefit. |

### M53 — To an uneducated ruler

**7 · L11114–11144**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/168.html. The education power cannot confer on its possessor. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-298 · PT-M53-11115-11121-11124-11134-11143-11144 | 1, 3, 5–7, L11115, L11121–11124, L11134, L11143–11144 | Judge power by the vigilance it supplies for others and the government it receives from within. | `references/framework/lenses.md#Who wakes the king?` |
| Omit | 3, L11121–11124 | The king's exemption from judgement. | The point of moving law within is continuous accountability. The voice of the attendant supplies the comparison. |
| PT-656 · PT-M53 | 1–4, 6–7, L11119–11124, 11131, 11136–11144 | Look for the interval power has abolished. Correct the picture when it mistakes what the elevation does. Set the consoling argument beside the next act it permits. | `references/framework/mechanisms.md#When a suspicion is quicker than its proof` |
| Omit | 2–7, L11120–11144 | Clay steadies a colossus and ignorance overturns a ruler. Theopompus parts with authority whereas the philosophic guardian removes a danger. The sun at its height advances slowly. | The fragment turns at the very end from genuine leakage to calumny over slight faults. The missing sequel cannot settle Scipio’s sleep or Cimon’s wine. |

### M54 — Whether an old man should engage in public affairs

**7 · L11145–11245**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/169.html. Work open to an older citizen. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-299 · PT-old | 1, 15, 22, 26–28, L11146–11154, L11219, L11234, L11243–11245 | Distinguish a late debut, an actual loss of competence and a change in how established influence can serve. | `references/framework/decisions.md#Beginning late and leaving too soon` |
| PT-320 · PT-old | The ministry at Delphi, before 18, L11226 | Submit oneself to the friend's proposed exemption on an occasion familiar to both. | `references/voice/stance.md#The garland I should have to put off` |
| PT-321 · PT-old | 12, 22, 24, 26, L11208–11211, L11234, L11239, L11243 | An elder who stays and monopolises the contest defeats one of the best reasons for staying. Observation has to pass into performance. | `references/framework/mechanisms.md#Where a city finds its next pilot` |
| PT-325 · PT-old | 22, 25, L11234, L11242 | Give away a safe success and take responsibility for necessary unpopular measures. The burden imposed and advantage obtained matter at every level of office. | `references/framework/decisions.md#A service the elder should keep` |
| Omit | 22, L11234 | The elder must take every lawful minor office. | He may decline one that exacts more trouble than public benefit. Compare the general counsel in Precepts 17. |
| PT-657 · PT-old | 6–7, 9, 14, L11174–11175, 11181–11188, 11215–11218 | Give the objection a sound application before taking its counsel in quite another sense. Show what an old attachment costs to maintain and what it would cost to tear up. | `references/voice/texture.md#Whom would you have me divorce?` |
| PT-658 · PT-old | 19–23, 27, L11231–11238, 11244 | Distinguish the dignity of being sent for, the urgency which dispenses with that dignity, and the incapacity even a summons cannot mend. Let the answer come from the street. | `references/framework/decisions.md#When to go unasked and when to turn back` |
| Omit | 1–16, 18–28, L11146–11223, 11227–11245 | A lifetime of lawful government and obedience can furnish an honourable burial garment which tyranny cannot. Archimedes, Canus and Sulla serve different accounts of pleasure. The ship of Theseus returns in the replenishment of credit. The argument changes key after the priesthood. | The pointed use of Lucullus against retirement compresses the Life’s stronger defence. Preserve both and the distinction between ability and age despite the praise of rule by elders. Do not treat the closing Hermae as an account of every old man. |

### M55 — Precepts of statecraft

**7 · L11246–11401**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/170.html. Choice and exercise of a public career under Roman power. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-300 · PT-citizen | 15–17, L11331–11340, L11345 | Answer a visitor's laugh with a borrowed reply reversed, then allow the objection to return in a stronger form. | `references/voice/stance.md#Who is measuring the tiles?` |
| PT-301 · PT-citizen | 17–18, L11345–11351 | A magistrate is himself a subject. Select the deed whose conditions can be renewed, and use access to the stronger power for the city. | `references/framework/decisions.md#Which ancestors may we imitate?` |
| PT-302 · PT-citizen | 19, L11352 | Local rivalry can transfer the power of decision without a further conquest. Victory in one dispute can buy the loss of all the next ones. | `references/framework/mechanisms.md#Who summoned the master?` |
| PT-304 · PT-neutral | 32, L11398–11401 | The same indifference can be rejected while the prescribed act is disputed. An uncommitted part of the city must still be capable of helping. *Political counsel questioning Solon's law.* | `references/framework/inquiry.md#Whose side shall I take?` |
| PT-322 · PT-M55-11288 | 8, L11288 | Grant the laugh more than it asked. Change the scale once more and the same laugh carries the public rebuke. | `references/voice/texture.md#A smaller man and a larger quarrel` |
| PT-323 · PT-citizen | A friend's request, L11318 | Move credit towards a friend when a good deed is in question. A bad request calls for a refusal that leaves him the means of recovering himself. | `references/framework/decisions.md#Where credit may be given away` |
| PT-328 · PT-citizen | 15–17, L11331–11340, L11343–11345 | Distinguish concern for every service from appointment to every service. Correct a bad distribution without holding public work beneath the appointee. | `references/framework/decisions.md#When the work has been distributed badly` |
| PT-329 · PT-citizen | 16, L11344 | A public change of mind can be the work of an undisclosed agreement. Keep this disquieting counsel beside the tests for frankness. | `references/framework/mechanisms.md#How the assembly came to agree` |
| Omit | 32, L11398 | Universal political quietism. | The counsel presupposes a city with a sound remnant and restricted freedom under Rome. Complete collapse is a limiting case. |
| Omit | A friend's request, L11318 | A general permission to free the same man at a favourite's request. | The anecdote illustrates the form of reply. It also leaves the second exercise of favour open to objection. |
| PT-659 · PT-M55 | 3–8, L11258–11288 | Find out what these people will bear before trying to alter them. Keep the difference between political accommodation and flattery plain, beginning with the habits of the speaker. Do not make the comparison a timeless national trait. | `references/voice/stance.md#The city that chased a quail` |
| PT-660 · PT-M55 | 5–9, L11267–11291 | Grant the architect his perfect retort. Refuse the orator the same escape. The shorter speech has to fit the time of danger and hold the uncompleted part of the action before the hearer. | `references/voice/texture.md#How much shorter can the speech be?` |
| PT-661 · PT-M55 | 10–14, L11295–11311, 11319–11329 | Take a praised settlement one step further. A rival can still deserve your testimony. A claim on your friendship can still require your refusal. | `references/framework/decisions.md#Where to put down the quarrel` |
| PT-662 · PT-M55 | 19–23, L11352–11370 | Keep the private correction private, the joint honour public. Let deference cost you something, then give the exact moment at which to stop deferring. Necessity and the greatness of a deed are different answers to an accusation. | `references/voice/stance.md#How my father corrected the report` |
| PT-663 · PT-M55 | 24–26, L11371–11376 | Separate a small concession from a small injustice. Put a real alternative before those urging an unprofitable enterprise and put their names first among those who must carry it out. Reverse the selection for indispensable work. | `references/framework/decisions.md#Whose half mina shall buy the ships?` |
| PT-664 · PT-M55 | 27–31, L11380–11397 | Allow a favourable description to stand exactly long enough for its contrary explanation. Where the people wish to give honour choose a small sign which restores a pleasure to them. | `references/voice/texture.md#No rust on the statues` |
| PT-665 · PT-M55 | 32, L11398–11401 | Locate an office still available under the proconsul. Trace the change of parties to a private injury before offering the larger settlement. Begin with the party who feels most wronged and submit your own pleading to the same restraint. | `references/framework/mechanisms.md#The quarrel over a broken bowl` |
| Omit | 1–2, 10–16, 19–32, L11247–11257, 11292–11344, 11352–11401 | The impatient seafarer precedes Gracchus in a compressed account. The tree that kills the vine qualifies the slow entry into office. Sulla affords the young opportunities he was denied. A reply may sting. Phocion also resumes in mid-list. Sthenno and Sulla’s guest-friend pay unequal prices. | Keep the conflict between ordinary deference and the extraordinary extension of a command. Glory consoles and necessity defends. Neither cancels risk. The slight distribution in §24 and Cato’s emergency dole qualify the attack on buying popularity. The considered limits include the suggestion that further liberty might not be better. |

### M56 — On monarchy, democracy and oligarchy

**7 · L11402–11409**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/171.html. The senses of a word for government. Only the argument in the surviving passage is used. No missing conclusion is supplied.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-245 · PT-rule | 1–3, L11403–11407 | Do not argue about the best constitution on the strength of praise for a single public deed. | `references/framework/lenses.md#Four senses of politeia` |
| PT-246 · PT-rule | 3–4, L11407–11409 | Choice among constitutions differs from the use of the one in hand. Admit the preference and the possibility of corruption. | `references/framework/decisions.md#The instrument one would choose` |
| Omit | 4, L11408 | Three equal proposals left undecided. | The conditional preference for monarchy is explicit despite the unfinished close. |

### M57 — That we ought not to borrow

**7 · L11410–11442**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/172.html. Debt, display and the resources at home. The occasion and level of training constrain the advice. Images illustrate the reasoning and embedded speakers keep their words.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-305 · PT-debt | 1–2, 7 and close, L11411–11412, L11426–11427, L11436–11442 | A concession in a borrowed law makes want distinguishable from a reluctance to part with display. Change the creditor's example into a question about him. | `references/voice/architecture.md#The spring and the silver cup` |
| PT-306 · PT-debt | 832, last paragraph, L11442 | The date on which a promise can be made is separated from the time at which nature performs it. The speaking party varies between renderings. | `references/voice/texture.md#A note for the price of wine` |
| Omit | 1–2, L11411–11412 | A consistent technical doctrine of pledging. | The text moves from pawning the plate to condemning security instead of sale. The rhetorical appeal to household resources survives. |
| PT-666 · PT-debt | 3–8, L11413–11442 | The Roman women give jewels, Carthaginian women hair. Turn Athens’ wooden wall into the wooden table of a besieged household. In the ledger compare cash with face value before acceding to an indiscriminate charge against the debtor. | `references/voice/architecture.md#What did your father leave you?` |
| Omit | 4–8, L11416–11442 | Hares conceiving and the three towns named Pylos move the listener from horror to ridicule. Philoxenus departs voluntarily, while guarantors drown with the old household. | Keep the exhortation’s change of audience at §8 and the earlier exaggeration that nobody lends to the poor. Solon’s legal release and the renewed servitude of extortion can coexist. |

### M58 — Lives of the ten orators

**7 · L11443–11515**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/173.html. Biographies, works and proposals for honours. The reasoning or narrative belongs to this transmitted text. No independent support for identity, biography, diction or doctrine.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-157 · PT-M58-11444-11446-11458-11463-11464 | Antiphon and Isocrates, L11444–11446, L11458, L11463–11464 | A number beside a name is of little use without the question that elicited it. *The orators' collection reporting the two critics.* | `references/framework/inquiry.md#The orations under a name` |
| Omit | Request of Demochares, L11513 | A request for honours and maintenance. | The petitioner's representation of services must not be treated as the biographer's verdict or the actual award. |
| PT-667 · PT-M58 | Aeschines, Lycurgus, Hypereides and Decrees 3, L11473–11475, 11506, 11515 | With the disputed compiler check a finished public task against the decree for honours. The same total can accompany different kinds of work and the chosen pleader can lose the brief. *the compiler of the Ten Orators and the decree cited by Lycophron.* | `references/framework/inquiry.md#Four hundred triremes` |
| Omit | 1–10 and three petitions, L11444–11515 | The sentence names Antiphon’s father. Andocides’ defence follows a broken narrative. Archinus’ objection undoes Lysias’ citizenship. Isocrates’ practice and trierarchies have competing reports. Isaeus imitates Lysias. The Rhodians hear only one adversary. The treasurer’s sums vary. Deinarchus finally pleads his own case. | The decree lacked the council’s authority. Keep the nephew’s and son’s commemorations separate. The actor Andronicus, proposed poisons and Demosthenes’ sprint at Lamia are alternative reports. Do not let this compiler silently retell the Life or displace Phocion in Advice. |

### M59 — Comparison between Aristophanes and Menander

**7 · L11516–11541**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/174.html. A report of a critical preference. A summariser selects the detail and wording. No additional independent witness to a parental text.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-186 · PT-comedy | Epitome 1–2, L11517–11519, L11536–11539 | The test of range is fitness to speaker and situation under a recognisable common diction. *Comparison as reported in the epitome.* | `references/voice/stance.md#Can the speaker be identified` |
| PT-187 · PT-comedy | Epitome 2–4, L11539–11541 | Test each work across audiences, then ask how the imitation changes what it takes up. *Judgements preserved by the epitomist.* | `references/framework/inquiry.md#The company a comedy can keep` |
| Omit | Epitome 1 and 3, L11518, L11540 | Pleasure of the uneducated and alleged failure to please the many. | Responses to individual jests and a general verdict diverge. No actual audience census or sample of the unabridged style. |

### M60 — On the malice of Herodotus

**7 · L11543–11608**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/176.html. Charges against the manner of a historian. A speech or polemic tests a case. Its adversary is heard here through a partisan selection.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-256 · PT-charges | 1–2, 6, 39, L11544–11545, L11549, L11588–11589 | Name the stake in the defence. Test the imputation against the very occasion on which a bitter rival could have used it and against the public honours. | `references/framework/inquiry.md#Two cities injured by a single report` |
| PT-257 · PT-charges | 1, 43, L11544, L11608 | Concede a specific excellence again at the close, when its very power has become the danger. | `references/voice/texture.md#The rose and the fly` |
| Omit | 39, L11588–11589 | Silence at Sparta as proof of deliberate invention. | An occasion where a charge could be expected is evidence against a report. The stronger charge of malice belongs to the advocate. |
| PT-668 · PT-charges | 2–10, 15, 27, L11545–11553, 11559, 11572 | Choose the less damaging reading of a doubtful case. Examine both the needless fault and the missing merit. The rhetorical caution may itself plant an accusation. Plutarch’s polemic does not prove every motive it alleges. | `references/framework/inquiry.md#Where the praise was wanted` |
| PT-669 · PT-charges | 11, 21–23, L11554, 11565–11567 | Press the asserted inference where the adversary would resent it. Try the grievance against the different parties and the effect that the alleged revenge would bring about. | `references/framework/mechanisms.md#What share had Corinth in the wrong?` |
| PT-670 · PT-charges | 28–35, L11573–11583 | Acknowledge the disgrace incurred before asking whether the further imputation fits. Follow each party through the same necessity, numbers, available escape and an alternative decision. Refuse a treason that never happened. | `references/framework/inquiry.md#How many men to guard the hostages?` |
| PT-671 · PT-charges | 35, 39–43, L11583–11608 | Turn the conjecture round. If rivalry excuses any betrayal as readily as it demeans any valour, require independent evidence. Pass from an inscription that might be flattery to the expense of displacing a victor’s name. | `references/voice/architecture.md#A name cut out at Delphi` |
| Omit | 11–30, 32–43, L11554–11608 | Greek pedigrees and local rites, conflicting accounts of Sardis, chronology at Marathon, awards at Salamis and accounts of the right wing at Plataea carry different kinds of proof. Thebes’ critic scorns Artemisia’s foresight. An announced Leonidas is prospective. | Preserve the author’s partiality. Here he rebuts an alleged theft of Mnesiphilus’ counsel and resists a story of money at Artemisium. In the Lives compare what is granted about money and tactics. Neither a dedication nor a disputed calendar alone refutes a campaign narrative. |

### M61 — On the opinions of the philosophers

**7 · L11609–12099**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/177.html. Contrary opinions by subject and occasional adjudication. The reasoning or narrative belongs to this transmitted text. No independent support for identity, biography, diction or doctrine.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-158 · PT-M61-11621-11623 | I.2, L11621–11623 | Between the statement of an opinion and a verdict on it look for the criterion imported by the teller. *The doxographer's objection to Thales.* | `references/framework/inquiry.md#When the compiler takes a side` |
| Omit | V, last topic, L12098–12099 | Health as equality among qualities. | A named opinion attributed to Alcmaeon. This is not a medical recommendation by Plutarch. |
| PT-672 · PT-M61 | I.5, 18, II.1, 9, 18, III.5–6, IV.11–12, L11647–11649, 11729, 11773, 11797, 11824, 11884–11891, 11963–11970 | Doxography. Compare the matter, place and name of an appearance before deciding whether two accounts disagree. A compiler juxtaposes conflicting reports of Aristotle’s vacuum and the Stoics’ world. *the Opinions compiler reporting Xenophanes, Metrodorus and the Stoics.* | `references/framework/inquiry.md#Where are the lights on the mast?` |
| Omit | I–V, L11616–12099 | A silversmith demands an efficient cause, a field rebels against one stalk or world. Sisyphus’ verses are used to infer a poet’s unbelief. Beyond fate and chance come the heavenly motions, eclipse and tides. IV moves from the Nile to the soul, theatre full of sound and lungs. V takes divination through generation, plants and health. | Keep as reports. The competing accounts of births in the eighth month, Epicurus’ perishing or eternal world, Aristotle’s soul and the two accounts of the commanding part resist harmonization. The translator flags lost Greek and a dubious reading at II.24. V.28 trails off. |

### M62 — Causes of natural phenomena

**7 · L12100–12212**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/182.html#ncx13190. Puzzles about the behaviour of matter, plants and animals. A candidate explanation may be a received opinion, a conjecture or a preferred reading. The form alone does not settle it.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-194 · PT-nature | I, L12101–12102 | A proposed cause ought to answer to something beyond the circumstance it is meant to explain. | `references/framework/inquiry.md#Salt on the skin` |
| PT-195 · PT-nature | II, L12103–12106 | Take the case in which the proposed advantage is present already, and the advantage of rain persists. | `references/framework/inquiry.md#Rushes for one teacher and a river for another` |
| Omit | I, L12101–12102 | Ancient claims about the composition of sea-water and fire. | The analogies can be compared without treating them as verified physical findings or safety instructions. |
| PT-673 · PT-nature | III–IV, XI–XIV, L12110–12113, 12130–12137 | Try the same effect where the alleged agent cannot follow. Then try a different effect passing under the same name. In thunderstorms and the Dorians’ prayer, time the good to the need. | `references/framework/inquiry.md#Down with the diver` |
| PT-674 · PT-nature | XIX, XXIII–XXVI, XXXVII, L12146–12152, 12160–12170, 12202–12203 | A cause sufficient for a change still owes its direction and exceptions. A visible failure might belong to another link entirely. Leave accounts without deliberate agency available even beside the animal debates. | `references/framework/mechanisms.md#The colour of that particular stone` |
| Omit | V–X, XV–XXII, XXVII–XXXIX, L12114–12129, 12138–12159, 12171–12212 | Clay or ants can separate sowings. Cold may prevent the escape or action of heat. Rare springs excite wonder. Weight may be followed by a slow recovery in the palm. The last question leaves depth, reflection and sediment open. | The broken transitions at XXIX and XXXI, boar physiology, moral bees and Latona’s wolves cannot determine natural causes. Keep descriptive questions distinct from treatment or agricultural directions. |

### M63 — On the face which appears in the orb of the moon

**7 · L12214–12309**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/184.html. Sulla's deferred account and an inquiry into the moon. Keep the speaker, the other voices and the frame distinct. The outcome of a conversation can remain open.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-209 · PT-moon | 3–4, L12223, L12226 | Test a likeness by its discontinuities and a change of spectator. *Lamprias on the hypothesis of Clearchus.* | `references/framework/inquiry.md#One unbroken ocean` |
| PT-210 · PT-moon | 5–6, 22–23, L12227–12228, L12278–12279 | A graceful restatement of another school is no substitute for accepting its right to question one's own account. *Lucius, Pharnaces and Lamprias.* | `references/voice/stance.md#The defendant calls the prosecutor` |
| PT-211 · PT-moon | 1, 26 and close, L12215, L12295, L12297, L12309 | Keep an opening promise alive during the argument and let the last speaker give the chain of a tale. *Sulla in the company of Lamprias.* | `references/voice/architecture.md#Sulla's reserved passage` |
| Omit | Close, L12309 | The Moon story as the author's scientific explanation. | Sulla identifies a mediated account and leaves it to his hearers. |
| PT-675 · PT-moon | 6–15, L12228–12252 | Lucius asks about the greater earth and the whirling sling. Lamprias buys him time with an appeal to Theon. He presses the difference between falling back on one’s own whole and finding the centre of everything. The ordinary assignment of place must answer to the good of the whole. *Lamprias taking up Lucius’ defence.* | `references/framework/lenses.md#Both rows of teeth` |
| PT-676 · PT-moon | 17–23, L12266–12279 | Follow how the one advantage of the comparison becomes two, then hear the difficulty each adversary brings and the difficulty the defender adds. Keep the limits of the ancient optics visible. *Lucius’ proportions followed by Lamprias to Pharnaces.* | `references/framework/inquiry.md#Turn the proportion round` |
| PT-677 · PT-moon | 24–26, L12280–12297 | Separate use from residence, residence from possibility. Give your guest back an instance familiar to him. Change the direction in which we look before Sulla interrupts to prevent the invention of the wrong fable. *Lamprias to Theon.* | `references/voice/architecture.md#What they might think of us` |
| Omit | 1–3, 16–17, 26–30, L12215–12225, 12253–12266, 12295–12309 | Incomplete opening, irregular section number before 17, a lost clause at 25. Theon separates possibility from fact. Sulla’s traveller reverses mainland and island. His moon releases mind from soul after earth releases soul from body. Even correcting spirits risk a new embodiment. | The tale substitutes an eager crossing for the geometers’ measure of the moon. Remember its disagreement, the two deaths and the passions of ambitious souls. Do not make the traveller’s gods observational premises or put Lamprias’ speech in Plutarch’s mouth. |

### M64 — On the principle of cold

**7 · L12310–12365**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/185.html. Inquiry into the status and origin of cold. A candidate explanation may be a received opinion, a conjecture or a preferred reading. The form alone does not settle it.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-196 · PT-cold | 1–6, 12 and reply, L12311–12313, L12317, L12336, L12349 | Distinguish the first dispute from the second and revisit an exhibit offered before the other side spoke. | `references/voice/architecture.md#The jar comes up twice` |
| PT-197 · PT-cold | 21–23, L12363–12365 | Give one's own case its best last reason, and hand the comparison back without requiring a victory. | `references/voice/stance.md#An unforced parting from Favorinus` |
| Omit | 12 and reply, L12336, L12349 | The well as a demonstration for air. | The counterargument reopens the interpretation. Neither side is treated as a present-day experiment. |
| PT-678 · PT-cold | 7–16, L12318–12355 | Fix the stopping point by the inquirer’s undertaking. Distinguish agent from residue before turning between air and water. The same diver returns from the Natural Questions, now in the service of water. | `references/framework/mechanisms.md#When the flute-maker has finished` |
| PT-679 · PT-cold | 17–23, L12356–12365 | Take up the candidate a rival thinks too absurd for reply. Concede the irrelevance of the very property by which you made the first point for it. A shared memory brings the listener back into the enquiry without turning him into an eyewitness. | `references/voice/stance.md#My opponent’s best jest` |
| Omit | 19–23, L12360–12365 | Mud, marble filings, the deepest earth and the inaccessible heavenly fire lead to the last analogy. | Earth’s case is serious. The untouchable end term and the hoof holding Styx water leave room for comparison. |

### M65 — Whether fire or water is more useful

**7 · L12366–12383**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/186.html. Rival claims about necessity and utility. A speech or polemic tests a case. Its adversary is heard here through a partisan selection.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-247 · PT-M65-12374-12382-12383 | 5, 12–13, L12374, L12382–12383 | Notice the changing measure of utility. Amend a borrowed image to show what the second side actually contributes. | `references/voice/architecture.md#A tax on the day` |
| Omit | 5, L12374 | Universal harmlessness of water. | An advocate's extreme does not require assent. The useful distinction is relative access. |
| PT-680 · PT-M65 | 1–11, L12367–12381 | A utility contest lets the sea on one side answer the crafts on the other. Give weight to what a household can use without preparation and to what a people can receive only from a neighbour. Distinguish inner heat from a hearth. | `references/framework/lenses.md#A fifth element which we get for nothing` |
| Omit | 2–13, L12371–12383 | Diogenes risks the squid. Fluid remains in dead flesh. Heated water will serve either pleader. Sight and the order of the heavens end the exercise. | Universal fire, the exclusion of animal reason in §11 and the routes of the vine or grain are premises in speeches, with no award after §13. |

### M66 — Whether land or sea animals are cleverer

**7 · L12384–12572**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/187.html. An arranged contest over two classes of animal. Keep the speaker, the other voices and the frame distinct. The outcome of a conversation can remain open.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-248 · PT-animals | 3, 6–7, L12400, L12414, L12419–12420 | The inconvenience of recognising a faculty cannot decide whether it exists. *Autobulus and Soclarus.* | `references/framework/lenses.md#The price of an easy justice` |
| PT-249 · PT-animals | Aristotimus on land animals, L12492–12493 | A detail timed to the surroundings has more force than a general report of cleverness. Locate the witness. *Aristotimus, witness within the dialogue.* | `references/framework/inquiry.md#The dog knows his entrance` |
| PT-250 · PT-animals | 34, L12547 | An apparent natural ease may include a course of training administered by a parent. *Phaedimus.* | `references/framework/mechanisms.md#A little way into the sea` |
| PT-251 · PT-animals | 8–9, 37, L12430–12438, L12501–12504, L12566–12572 | The lot settles precedence. A withdrawal and a fresh use of both cases take the place of the expected count. *Autobulus, Phaedimus, Aristotimus and Soclarus.* | `references/voice/architecture.md#What the two advocates won together` |
| PT-307 · PT-animals | 3–5, L12400–12405, L12408–12414 | An adversary's practice presupposes learning. A loss of recognition with the senses seemingly intact adds an argument from privation. *Autobulus addressing Soclarus.* | `references/framework/inquiry.md#The faculty that can fail` |
| Omit | 8–9, 37, L12435–12438, L12567–12569 | Two old speaker errors. | The lot fixes order. Phaedimus checks his dolphin stories, Aristotimus then asks for votes, Soclarus combines the cases. |
| PT-681 · PT-animals | 1–3, 7–8, L12386–12407, 12419–12426 | Soclarus compares a hunt to a gladiatorial show. Autobulus asks what the pleasure acquired there will fit its spectators to enjoy next. His own susceptibility comes first. Set habituation to kindness against it and stop before the hunters arrive. *Autobulus to Soclarus.* | `references/framework/mechanisms.md#What the first informer taught the Thirty` |
| PT-682 · PT-animals | 3–5, L12407–12412 | Let the opponent’s saving phrases accumulate until they abolish his own ordinary experience. Pay the animal back the comparison. Hold a reserve of stories for younger company. *Autobulus.* | `references/voice/texture.md#As it were` |
| PT-683 · PT-animals | 10–13, L12444–12463 | An advocate disowns an argument on his side where spoor suffices, after granting the fox an inference. Compare the story of the crows with what he says he saw. Look at the dog’s conduct towards the other travellers and the elephant’s practice without a keeper. *Aristotimus for the land.* | `references/framework/inquiry.md#I discharge one witness for the dog` |
| PT-684 · PT-animals | 15–19, 23–25, 30–31, L12469–12475, 12491–12492, 12500–12515, 12534–12539 | One act may exhibit more than one virtue. Phaedimus attacks two advantages at once. Living with us makes both the instruction of land animals and their observation easier. Separate work for a multitude from care for a particular companion. *Phaedimus answering Aristotimus.* | `references/framework/lenses.md#Who has had a chance to watch?` |
| PT-685 · PT-animals | 13, 32–36, L12462–12463, 12542, 12549–12567 | Let the rival call back a witness from the first speech and complete the incident which gave its evidence a meaning. Keep the second advocate’s drift away from his promise to avoid tall tales. *Phaedimus.* | `references/voice/architecture.md#You stopped at the dog` |
| Omit | 9–37, L12438–12572 | Opening of Aristotimus interrupted by a gap. The mule of Thales unlearns a trick. The jay’s silence changes meaning when the trumpets return. The defence of the octopus at 27 makes intentional what Natural Questions XIX leaves open. Does the sacred fish drive off danger or choose a safe place? The sea finds the flaw in the halcyon’s boat. | Keep the competing party’s challenge to Juba, the elderly mule beside Cato’s animals, the fox beside Cold, and the bear’s remedy beside Natural Questions XXVI. Sight of a stranded whale cannot attest the loss of its pilot. The crocodile’s rejection of a weak hatchling is Phaedimus’ judgement of judgement. |

### M67 — Beasts are rational

**7 · L12573–12614**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/188.html. Odysseus and a transformed companion. Keep the speaker, the other voices and the frame distinct. The outcome of a conversation can remain open.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-188 · PT-pig | 1–3, L12585–12590, L12594–12598 | Remove a possible patron, separate preference from judgement, then spend the concession. *Circe, Gryllus and Odysseus.* | `references/voice/architecture.md#The field conceded before the harvest` |
| PT-189 · PT-pig | The last exchanges, L12602, L12610, L12612–12614 | A provocative speaker can make a stronger claim than the dialogue settles. *Gryllus argues and Odysseus objects.* | `references/framework/lenses.md#Degrees of teachableness` |
| Omit | End, L12613–12614 | The objection on knowledge of God. | The extant reply is a taunt. No completed reconciliation, no literal personal confession by the writer. |
| PT-686 · PT-pig | 4–9, L12600–12612 | Let the pig prickle the hero with his own epithet. After a neat division of appetites show the speaker at their mercy. What he still remembers of the very trifle he despises does as much work as the argument. *Gryllus to Odysseus.* | `references/voice/texture.md#I remember the clasp` |
| Omit | 1, 4–9, L12574–12585, 12600–12614 | Glory as a motive for rescue, taunting the Spartan wife, dilution of anger, a useful nose and the expenses of scent, meat as relish, self-taught remedies, storks and voices repeat the animal contest with a different burden. | The pig derides taming and claims spontaneous perfection where Autobulus separates capacity and culture. Broken transitions in 6, 7 and 9. Do not carry the anti-Penelope joke or universal sexual claims into the narrating voice. |

### M68 — On the eating of flesh

**7 · L12615–12652**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/189.html. The origin and continuation of meat eating. A speech or polemic tests a case. Its adversary is heard here through a partisan selection.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-258 · PT-table | I.2, I.4, L12621, L12629 | The absent party speaks. One change in the point of observation exposes the defence of necessity. | `references/voice/stance.md#When they take the dishes away` |
| PT-259 · PT-table | II.5, L12648 | Two possible mistakes have different costs. A precaution may have warrant short of an established doctrine. | `references/framework/decisions.md#A sword lifted at night` |
| Omit | II.5, L12648 | Proof of transmigration. | The worse of two mistakes warrants delay. The speech expressly admits uncertainty. |
| PT-687 · PT-table | I.1, 5–7, L12617–12620, 12630–12634 | Turn the question from the abstainer to the first eater. Turn the boast into one of the Lives before the object of this heroism comes into view. Involve the speaker in his own next rebuke. | `references/voice/texture.md#For whom did Diogenes risk his life?` |
| PT-688 · PT-table | I.7, II.1–4, 6–7, L12634–12647, 12651–12652 | Preserve the uncompromising judgement beside the second day’s concession to habit. Even the opponent’s assumptions withdraw permission from what costs a life and meets no need. | `references/framework/decisions.md#There is still something we can spare` |
| Omit | I.3, 6–7, II.2–7, L12627–12628, 12632–12652 | Bracketed Nile and orator analogy interrupted. Lycurgus’ axe governs what can enter a house, the Thirty’s informer returns with named victims. I’s mystical explanation and II’s last conversation on justice both break off. | No missing verses supplied. Retain the difference between the cost of cruelty and a proof of rebirth. Digestion and the succession of musical and theatrical tastes are ancient advocacy. |

### M69 — Platonic questions

**7 · L12654–12742**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/191.html. Disputed details of Platonic arguments. A candidate explanation may be a received opinion, a conjecture or a preferred reading. The form alone does not settle it.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-252 · PT-academic | I, L12655–12660 | An apparently extravagant claim needs testing against the speaker's usual liberties and the restrictions he observes. | `references/framework/inquiry.md#The midwife who must not bear` |
| PT-253 · PT-academic | II, L12661–12664 | Two names may mark different objects, a figure of speech or different relations to a single object. | `references/framework/lenses.md#Father and maker` |
| Omit | I–II, L12658, L12664 | A final doctrine from each grammatical puzzle. | Alternative readings differ in plausibility. A new question does not establish equal standing. |
| PT-689 · PT-academic | III, VII–VIII, L12665–12669, 12687–12705 | Ask what a proposed common cause has left to explain, as with iron and the magnet. Resist emending a difficult noun when parallel usage and a stationary instrument admit a reading. Then reopen the apparent indignity to a god. | `references/framework/inquiry.md#Why does the gnomon keep still?` |
| PT-690 · PT-academic | IV, IX, L12670–12672, 12706–12712 | Let the anatomical scheme win its best case before changing from position to office. A leading part both restrains excess and prevents slackening. Revisit the team of horses under the altered description. | `references/framework/lenses.md#Where does the leader walk?` |
| PT-691 · PT-academic | X, L12713–12742 | Distinguish the least conjunction capable of truth or falsity from an instrument for connecting such assertions. The actor’s silence matters too. Drop the conjunctions where the successive affronts come too fast for them. | `references/voice/texture.md#A breath between blows` |
| Omit | III–X, L12665–12742 | Extension and containment give opposite verdicts on the divided line. Order makes a world out of existing matter. A leather ball stands in for the dodecahedron. The wing admits beauty and intelligence. The elements of the sentence survive several recastings. | The triangle diagram is degraded. The English text routinely omits Greek, especially at VIII–X. Keep Aristarchus’ supposition apart from Seleucus’ assertion, and the interpretation of Plato apart from a physical demonstration. |

### M70 — On the birth of the spirit in Timaeus

**7 · L12743–12807**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/192.html. A father's reading of the making of soul. A candidate explanation may be a received opinion, a conjecture or a preferred reading. The form alone does not settle it.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-229 · PT-soul | 2, 22, quantities, L12748–12749, L12775, L12789–12791 | Distinguish what gives a thing order from what moves or undergoes the ordering. | `references/framework/lenses.md#What a number would have to do` |
| PT-230 · PT-soul | 22, L12775 | Restore the sequence of an account before accepting a plausible intermediate term. | `references/framework/inquiry.md#The time at which the limits are used` |
| PT-231 · PT-soul | 3–9, L12751–12753, L12755–12759 | A reconciliation must preserve what each text affirms. A merely instructional order is a rival interpretation. | `references/framework/lenses.md#Which soul had a beginning` |
| Omit | 25, L12779 | The same analogy with the physical elements. | Consolidated under the epitome's parallel passage, one line of descent. |
| PT-692 · PT-soul | 1–5, 11–20, L12744–12754, 12762–12773 | Answer two sons who already know most of the controversy. Show why a predecessor’s choice works and what a smaller beginning will let the reader see in Plato’s actual words. An integer gap and an interval have different measures. | `references/voice/architecture.md#What we gain by taking half` |
| PT-693 · PT-soul | 23–28, 31–33, L12776–12787, 12794–12807 | Preserve discrimination, memory and change in the account of order. Resist a pleasing map where the ratios have been looked for in the wrong thing. Carry the analogy through to mutual accommodation and the soul’s government. | `references/framework/mechanisms.md#Where in the harp is the fourth?` |
| Omit | 6, 9–11, 15–21, 24–25, 29–33, L12755, 12759–12762, 12767–12774, 12778–12779, 12788–12807 | The dispute over evil turns on the source of motion. Eudorus’ two means, the rectangular arrangement of 35 and the choice of a single file or lambda help specify quantity, order and office. | There are explicit losses at 20–21 and 30. Element order differs at 9 and 25 in this version. Keep the ratio apart from a claim about hanging weights or a general proof from the single unequal division. Cosmic distances remain unknown. |

### M71 — Summary of the birth of the spirit

**7 · L12808–12814**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/192.html#ncx13960. A compressed report about a reading of the Timaeus. A summariser selects the detail and wording. No additional independent witness to a parental text.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-232 · PT-soul | 4–6, beside the longer account §25, L12812–12814 | A structural analogy assigns a separate place to each intermediary and specifies what their combination permits. *The epitome's comparison.* | `references/framework/mechanisms.md#Which extremes can come together` |
| Omit | 1–3, L12809–12811 | Evil described in summary as an excrescence of matter. | The longer account distinguishes bare matter from disorderly motion. No second independent vote and no secure attribution of the summary to Plutarch himself. |

### M72 — On Stoic self-contradictions

**7 · L12815–12909**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/193.html. Testing claims about life against arguments and conduct. A speech or polemic tests a case. Its adversary is heard here through a partisan selection.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-260 · PT-stoic | Opening and quotation from the fourth book of Lives, L12816–12818, L12821–12822 | Distinguish the profession a man has made from the life chosen in a particular circumstance. The charge has to attach to a voluntary undertaking. | `references/framework/lenses.md#A law a man imposed upon himself` |
| PT-261 · PT-stoic | Ariston, Zeno and the two sides of a question, L12823–12824, L12829, L12832 | A difference of attribution can hide an identical claim. Give the reasons for a position the opponent has an interest in weakening. | `references/framework/inquiry.md#What did he allow an adversary to say?` |
| Omit | Opening, L12816, L12821 | Writing as the only possible undertaking. | The premise is voluntary profession. Written words let the refuter be checked. |
| PT-694 · PT-stoic | L12825–12828, 12833–12835 | Zeno’s dilemma against a second speech disqualifies his own reply to Plato. Test a school’s account of faults against its own instructions on friendship. | `references/framework/inquiry.md#Do we need a second speaker?` |
| PT-695 · PT-stoic | L12876–12881, 12890–12892 | Confine an attack to incompatibilities. Bring even a supposition about the good of the whole down to a name and body. Turn an opponent’s mild image back upon him with a bitter question. | `references/voice/texture.md#Where has he planted the colony?` |
| PT-696 · PT-stoic | L12903–12909 | Track the difference between a sufficient cause and an occasion by moving the same objection from the sage to fate. Ask what the deceiver has to presume about the hearer’s ability to act. | `references/framework/inquiry.md#What use has he for my assent?` |
| Omit | L12836–12875, 12893–12902 | Theognis and Cephalus, wronging oneself, the wise man’s fee, the peacock, the dead heat, competing accounts of cooling and ignition and the location of the world multiply the charges. | Keep the force of each objection local. The number of combinations, the physiology of swallowing and the classes of the gods belong to controversies. No independent history of Stoicism follows from this brief. |

### M73 — The Stoics speak more paradoxically than the poets

**7 · L12910–12924**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/194.html. A comparison of poetic impossibilities with paradoxes. A speech or polemic tests a case. Its adversary is heard here through a partisan selection.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-262 · PT-M73-12911-12924 | Caeneus, Iolaus and the king at the door, L12911–12924 | First grant the larger licence to the poet. Extend a repeated grammatical concession to the point where a beggar breaks into verse. | `references/voice/texture.md#The words on the hull` |
| Omit | Caeneus and the king, L12911–12924 | Literal testimony about Stoic conduct. | A satirical escalation. Distinguish senses of wealth and freedom before making a formal charge. |

### M74 — Against the Stoics, on common conceptions

**7 · L12925–13040**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/195.html. Diadumenus answers a question about common notions. Keep the speaker, the other voices and the frame distinct. The outcome of a conversation can remain open.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-263 · PT-M74-12926-12932 | Lamprias and Diadumenus, opening exchange, L12926–12932 | The grievance belongs to the Academic side. An invitation to retaliate is redirected from familiar paradoxes to ordinary choices. *Lamprias and Diadumenus.* | `references/voice/architecture.md#Spare us the kings this time` |
| Omit | Opening, L12926–12929 | Diadumenus as a Stoic admitting defeat. | He answers the attack on the Academy. The contempt for the senses is Lamprias' address to him. |
| PT-697 · PT-M74 | L12936–12937 | Give Diadumenus both turns of the drowning image. The way a man chooses a counsellor suggests a better comparison. The old one defeats the account of an imperceptible passage to wisdom. *Diadumenus replying to the Stoics.* | `references/framework/lenses.md#Whom did you trust with your money?` |
| PT-698 · PT-M74 | L12946–12960 | Let Lamprias find a third term in his adversaries’ language. Diadumenus changes the end, proportion and distribution of the supposed evil, then distinguishes knowing fever from having it. *Diadumenus takes up Lamprias’ distinction.* | `references/framework/inquiry.md#How many drunkards would the lesson require?` |
| PT-699 · PT-M74 | L12977–12990 | Convert a reversal of means and end into an exchange so brief that each definition asks again for the other. Narrow the scope of the charge at its strongest point. *Lamprias and Diadumenus on the end.* | `references/voice/architecture.md#Keep the second enquiry for the other man` |
| Omit | L12938–12945, 12961–12976, 12991–13040 | The dog invested with royal honours, Hipponax’s cloak, the renegotiation of love, the universe and nothing, the drop of wine, the cone, the sphere marked with vermilion, the instant and the double man carry the controversy across speech, conduct and physics. | The last challenge separates subject and quality in thought. These are Academic objections. Their hold on common speech warrants neither a mathematical proof nor attribution of every retort to the author. |

### M75 — That Epicurus actually makes a pleasant life impossible

**7 · L13042–13155**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/197.html. A conversation about the possibility of living pleasantly. Keep the speaker, the other voices and the frame distinct. The outcome of a conversation can remain open.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-264 · PT-garden | The walk after the lecture, L13044–13045 | Preserve the disagreement about the tone of a quarrel, including the speaker's own exposure to the same reproach. *Zeuxippus reporting Heraclides, then Theon.* | `references/voice/stance.md#Who went away offended` |
| PT-265 · PT-garden | Theon's proposal and Aristodemus' alternative, L13045–13055 | Change the test to one the opponent prizes. Keep the easier argument in reserve and begin from concessions. *Theon borrowing Homer, Aristodemus objecting.* | `references/voice/architecture.md#The race moved a little way` |
| Omit | Immediately after the lecture, L13044–13045 | Zeuxippus as the offended defender of Epicurus. | Heraclides is the man he reports offended. Zeuxippus thinks their side too soft. |
| PT-700 · PT-garden | L13060–13071, 13078–13082, 13089–13091 | Ask what activity begins once relief makes it possible. Try the point in an enquiry so enticing that the listener has already embarked upon it. The dialogue turns from the bodily seat of pleasure to goods proper to the mind. *The argument with Zeuxippus before the uncertain transition to Theon.* | `references/framework/lenses.md#What the birds do when they have eaten` |
| PT-701 · PT-garden | L13091, 13097–13109 | Theon removes a single particular to expose a disparity in praise. Compare a remembered service across the generations who enjoy it. Concede that a damaging reputation may be unjust when the question concerns its cost to a lover of glory. *Theon on pleasure in action.* | `references/voice/architecture.md#Take the corn out of the letter` |
| PT-702 · PT-garden | L13109–13114, 13121–13132, 13148–13155 | Aristodemus distinguishes the restrained, ordinary worshippers and the good. Theon borrows his division to ask how a cure works on people whose fears and expectations differ. Bring the alleged future deprivation into the present. *Theon resumes Aristodemus’ division.* | `references/framework/inquiry.md#To whom is the medicine offered?` |
| Omit | L13055–13059, 13083–13109, 13125–13155 | Pain outlasts the tickle. History, geometry and service compete with bodily memories. The sacrificial feast turns on shared presence. Immortality and a long but finite survival are distinct possibilities at the close. | Keep the personal vilification in its quarrel. The sequence of first persons near L13091 is unstable in this rendering. Read the earlier transition as a movement of the discussion. Theon’s Leuctra anecdote is a parallel, not a fresh witness. |

### M76 — Reply to Colotes, in defence of other philosophers

**7 · L13156–13241**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/198.html. A defence against the charge that other doctrines make living impossible. A speech or polemic tests a case. Its adversary is heard here through a partisan selection.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-266 · PT-colotes | Aristodemus on hearing Colotes, L13157–13165 | Separate the office from the grievance. The substitute must reckon with his own temper too. | `references/framework/decisions.md#The man who has the best cause to be angry` |
| PT-267 · PT-colotes | Colotes on Democritus, L13166–13169 | An exact fragment can have lost the reasons that made it intelligible. Return a universal indictment to a debt acknowledged by the accuser's own friends. | `references/framework/inquiry.md#A cabinet of monsters` |
| Omit | Colotes on Democritus, L13166–13169 | Intellectual descent as proof of assent to every tenet. | The debt checks the sweep of the accusation. It does not settle the particular difference. |
| PT-703 · PT-colotes | L13175–13191, 13201–13207, 13213–13217 | Censure a premise whilst defending the candour of the inference. Read a disputed noun against its contrary and ordinary use. Restore the contention even when the supposed consequence is perfectly fair. | `references/framework/inquiry.md#How far did the man deny anything?` |
| PT-704 · PT-colotes | L13209–13212, 13216–13228 | Distinguish an appearance one cannot help receiving, the inclination that carries one into action, and assent to a proposition. The defence of suspension leaves practical discrimination and the moral point of Socratic enquiry intact. | `references/framework/decisions.md#Must I be certain of the door?` |
| PT-705 · PT-colotes | L13229–13241 | Follow the laws from sanction to the convictions that sustain them and the citizens who do the work. Lower the demand for an example. Distinguish Epicurus’ answer under secrecy from the construction put upon it in anger. | `references/voice/architecture.md#Come down from the tyrant to an embassy` |
| Omit | L13170–13174, 13192–13208, 13235–13241 | The temperature of wine, the image and its original, the misnamed disciples, reciprocal adoration and the city built without ground restore the contexts of the argument. | Keep the conjectural identity of the unnamed opponents. The assertion about every city’s worship expresses a conviction. What follows Epicurus’ refusal of a simple answer about undetected wrongdoing is his adversary’s gloss. |

### M77 — Is “live unknown” a wise precept?

**7 · L13242–13274**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/199.html. The publicity of a maxim against publicity. A speech or polemic tests a case. Its adversary is heard here through a partisan selection.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-268 · PT-M77-13243-13251 | 1–4, L13243–13251 | Compare the means of circulation with the counsel circulated. Follow the counsel even if the speaker's vanity is disputed. | `references/framework/mechanisms.md#The rower and his destination` |
| Omit | 1, 3–4, L13243, L13246, L13248–13251 | A refutation finished by pointing at the publication. | The effects on offices and unused capacities survive even if one grants a different motive. |
| PT-706 · PT-M77 | 2, 5–7, L13247, 13252–13274 | Go beyond accusing a public advocate of retirement. Show how the person most inclined to hide might draw out a confession in the adviser. Carry mutual visibility past utility to the companionship of the pious dead. | `references/voice/stance.md#The passer-by who had the same complaint` |
| Omit | 5–7, L13252–13274 | Birth brings into view, death removes from sight. The bodily punishments in poetry give way to ignorance, oblivion and inability to act. | The conjecture about light and the name for man belongs to this appeal. The deprivation of society closes the argument without supplying a geography of the dead. |

### M78 — On music

**7 · L13275–13370**. Moralia, Delphi 2013 English collection credited to F. C. Babbitt and W. W. Goodwin, Ops/201.html. A festival conversation on training and judgement. The reasoning or narrative belongs to this transmitted text. No independent support for identity, biography, diction or doctrine.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-159 · PT-music | 13, 19–21, L13296, L13302–13304 | A deliberate omission can be distinguished from ignorance by a display of capacity in a neighbouring use. *Soterichus.* | `references/framework/lenses.md#The unused string` |
| PT-160 · PT-music | 35–36, L13324–13325 | Hearing distinct parts together and assessing the use of the whole require different attainments. *Soterichus on musical judgement.* | `references/framework/mechanisms.md#What a quick ear misses` |
| Omit | After the speakers, L13348–13370 | Explanatory material and diagrams after the conversation. | The technical explanation begins after Onesicrates dismisses the company. It gives no further speech to him or his guests. |
| PT-707 · PT-music | 2, 13–14, 42–44, L13278–13283, 13296–13297, 13338–13347 | The transmitted dialogue lets Lysias give a history and Soterichus contest its first inventor. The verse comes back with a new office. The host first adds the occasion itself and then forgoes the greater theme in obedience to it. *Onesicrates in the transmitted dialogue.* | `references/voice/architecture.md#The subject left for the host` |
| Omit | 1–41, L13277–13337 | The competing chronologies, omissions of notes, ancient inventions, Telesias’ unsuccessful imitation, education by habit, the standing tones and Achilles singing during his withdrawal complicate a simple story of decline. | Use as a transmitted dialogue. Keep the opinions assigned to their speakers. Section 30 is unmarked here. The exchange ends at 44, L13347, before the technical appendix. |

## Questions, fragments and proverbs

### E328 — Desire and distress

**7 · L26484–26496**. Delphi 2013 Greek, Ops/353.html. Question about the subject and cause of a passion. The text breaks off in §9. Authorship is not settled by its place in the collection.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-308 · PT-E328-26486-26495 | 1, 8, L26486, L26495 | Distinguish the bearer of an experience from its cause and the means by which it is undergone. *Argument of the transmitted Greek essay.* | `references/framework/inquiry.md#An answer that changes the question` |
| Omit | 1, 8, L26486, L26495 | The answer about Achilles as a decision of the entire question. | It exposes an evasion. The location of the passion remains the issue. |
| PT-708 · PT-E328 | 2–3, 6–9, L26487–26488, 26492–26496 | Make the two accusations good enough to need a hearing. A fair verdict matters as much to the party one might have to condemn. Even an attractive joint attribution leaves a question standing. *Rival pleas in the transmitted question.* | `references/framework/inquiry.md#Calling both parties into court` |
| Omit | 4–9, L26489–26496 | Strato on referred pain, a disputed book under Heraclides’ name, Posidonius’ cross-classification, spoilt vessel and spoilt contents, Horus divided, the man in distress and Achilles’ hands. | The provisional sympathy at 7 is challenged at 8. The surviving 9 breaks off during a bodily explanation from youth and age. |

### E329 — Part or faculty

**7 · L26497–26505**. Delphi 2013 Greek, Ops/354.html. Rival descriptions of the affective life. The question breaks off in §7. The premise concerning animals cannot decide an independent dispute.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-309 · PT-E329-26498-26500 | 1–2, L26498–26500 | Test the word part against the treatment of a whole creature. The supposition about animals belongs to this argument alone. *Conditional argument in the part or faculty question.* | `references/framework/lenses.md#How much of a soul?` |
| Omit | 1–2, L26499–26500 | The premise that animals lack reason as an authorial verdict. | An assumed division is being tested. It would also beg Autobulus' question. |
| PT-709 · PT-E329 | 2–7, L26500–26505 | The possibility of contrary acts poses a different problem from exercising them together. Reopen even the preferred account by testing its chronology against an instance of a passion kept in measure. *The transmitted enquiry reconsiders its premise.* | `references/framework/inquiry.md#At the same instant?` |
| Omit | 3–7, L26501–26505 | The proposed single soul, life as a disposition, the difference of the soul outside a body and the turn towards sensible things complicate the initial division. | Keep the qualifications and the shift in the last section. The sentence on what a power imparts breaks off. |

### E330 — Fragmenta

**7 · L26506–27315**. Delphi 2013 Greek and Latin testimonia, Ops/355–356.html. Citations, excerpts and reports including pieces transmitted by Stobaeus. Excerpts lack their lost setting. Their numbering is the local edition's. They cannot supply a continuous Life, a master's exact diction or independent confirmation of a passage they cite.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-310 · PT-foresight | 22, Stobaeus 2.8.25, L26566–26570 | The guard may be one of the conditions of the very outcome pleaded as an excuse to sleep. Put the missing act back into the prediction. *Excerpt on foreknowledge transmitted by Stobaeus.* | `references/framework/decisions.md#Nestor and the sleeping watch` |
| PT-311 · PT-foresight | 23, Stobaeus 3.3.41, L26571–26572 | The exercise of foresight draws on memory's ability to arrest what passes and bring it into contact with the present. *Excerpt on foreknowledge transmitted by Stobaeus.* | `references/framework/mechanisms.md#The man with eyes behind him` |
| PT-312 · PT-E330-27075-27077 | 148, Stobaeus 3.20.70, L27075–27077 | The distinction between spirited effort and an angry act is practised first among people over whom one has power. *On anger, excerpt transmitted by Stobaeus.* | `references/framework/decisions.md#Where a man is to practise before he takes office` |
| PT-313 · PT-E330-27119-27120 | 160, Stobaeus 2.46.15, L27119–27120 | Someone outside a reciprocal exchange can bear the cost of discouraging future generosity. *Letter on friendship, excerpt transmitted by Stobaeus.* | `references/framework/mechanisms.md#The next person to need a favour` |
| Omit | 1–3, L26506–26513 | Recovery of the lost parallel from the title. | Three cross-references from Agesilaus, Pyrrhus and Tiberius Gracchus refer us back to surviving Lives. |
| Omit | 148 and 217h–l, L27075–27077, L27311–27315 | Reconstruction of the missing continuation or a final theory of recollection. | The end of 148 is marked corrupt. The final questions are abbreviated arguments. |
| PT-710 · PT-E330 | 17–20, scholia to Aratus, L26547–26562 | Look for the common condition that makes a sign instructive, its earlier appearance in one place, its bearing on a particular season, and the point at which abundance ceases to promise well. *Signs in the Aratus scholia.* | `references/framework/inquiry.md#The goatherd welcomes the birds` |
| PT-711 · PT-E330 | 31, 34, 36, scholia to Hesiod, L26600–26603, 26611–26619 | A local sense of a word gives the image a bodily difficulty. In judging the city distinguish infection by example from having declined an available intervention. *Two glosses in the Hesiod scholia.* | `references/framework/lenses.md#Who allowed them to drag Justice up the road?` |
| PT-712 · PT-E330 | 40, 42–43, scholia to Hesiod, L26640–26653 | Attend to the man wronged, his brother whom he still hopes to improve, and the work named in the preceding lines. What accompanies a fortune might have helped to earn it. *Hesiod interpreted by the scholiasts.* | `references/framework/mechanisms.md#What followed the wealth?` |
| Omit | 1–16, 21–30, 32–46, L26506–26546, 26563–26669 | The cross-references in the Lives and Women, Gellius’ proportional stadium, Aratus’ intervening air, the Stobaean foresight extracts, Hippolytus and the Hesiod scholia differ in evidentiary force. | Retain speaker and witness. No recovery of a lost Life from the notice, no universal doctrine of fate from an isolated line, no undisputed Hesiodic text from a scholiast’s account of excisions. |
| PT-713 · PT-E330 | 51a–55, scholia to Hesiod and Tzetzes, L26686–26709 | Compare two disputed counsels. Reciprocity will not start a friendship. Naming a wage and taking a witness with a laugh may save one. Keep the human detail which makes the precaution tolerable. *Related judgements reported in the Hesiod scholia.* | `references/framework/decisions.md#Who throws the first ball?` |
| PT-714 · PT-E330 | 62, 67, 79, 81, L26735–26737, 26756–26758, 26807–26810, 26820–26829 | Give the colour its charm, then improve on the epithet with the works it sets going. Preserve the listener who has to use the advice and the instant of the prayer. *Work and praise in the Hesiod scholia.* | `references/voice/texture.md#How Hesiod praises the dawn` |
| Omit | 47–50b, 56–78, 80–92, L26670–26685, 26710–26806, 26811–26878 | Cheap sacrifice often, a neighbour named at a sale, the half-share in winter, the Arcadian creature that carries its house and the water for a labourer’s wine depend on circumstances. | Do not settle Themistocles or Cato by counting the two notices. Keep alternatives in the month and ration glosses, the source’s slips in line references, and the excision of the Chalcis story here apart from its narrative uses elsewhere. |
| PT-715 · PT-E330 | 123–124, Gellius 2.8–9, L26989–26990 | One report objects to a premise imported as if granted, the next to an adjacent expression. Ask whom the faulty phrase has made disappear, and put the missing step where it belongs. *Gellius reporting two objections to Epicurus.* | `references/framework/inquiry.md#Who has been removed?` |
| PT-716 · PT-E330 | 134, Stobaeus 4.20.34, L27023–27034 | Invite Menander into counsel, challenge his demonstration and welcome his conclusion. Distinguish what may give an affection its beginning from the timely conjunction that lets it take root. *On Love excerpted by Stobaeus.* | `references/voice/architecture.md#Lend him the painter’s eyes` |
| Omit | 93–122, 125–133, 135–138, L26879–26988, 26991–27022, 27035–27048 | Common bowl and private jug, the roof and the crow, a reputation worth avoiding, times for sowing and planting, Nicander, pleasure and strength, Homeric questions, wine and education, the Sphinx, the lingering bite. | Disjoint notices include rejected lines, calendar lore, a shift from Against Wealth to On Wealth and the headings On Love and That Love Is Not Judgement. The fragments attributed to a work on educating women cannot recover its general argument. |
| PT-717 · PT-E330 | 157–158, Eusebius, L27096–27115 | Separate the compiler’s charge of inconsistency from the interpretations he records. A household rite and a local story may be answering different enquiries. Ask what the thing chosen for the effigy once meant to those who used it. *On the Daedala as quoted by Eusebius.* | `references/framework/mechanisms.md#What the wooden bride had to do with an oak` |
| PT-718 · PT-E330 | 177–178, Stobaeus 4.52.48–49, L27150–27158 | Patrocleas presses Timon on the felt burden of waking. Use relief to make perceptible a load gradually acquired and the danger beneath to explain an apparent attachment. Preserve the attribution problem. *Timon in the passage headed Themistius by this witness.* | `references/framework/lenses.md#Who complained of the darkness?` |
| Omit | 139–156, 159–176, L27049–27095, 27116–27149 | The two cases for nobility, quiet and its advantage for study, bodily beauty, the motives for cultivating arts, pleasure in expectation, the slave’s first question, Hippias, a witness never favoured, and punishment that leaves nothing to lose. | The collection marks the nobility material Ps.Plut., assigns 152 to Arcesilaus, prints 170 twice and reports divergent testimony. Those present heard Antyllus tell his story. They did not accompany him on his alleged journey. |
| PT-719 · PT-E330 | 193, Porphyry, On Abstinence 3.18, L27194–27201 | If some injury is necessary, ask whom necessity still lets you spare. Then carry the argument from service right round to the crocodile. Compare the remorse about the old ox in Cato. *Porphyry appealing to Plutarch and reporting the retort of Carneades.* | `references/voice/stance.md#Can I keep peace with none of them?` |
| PT-720 · PT-E330 | 215d–f, 216c–g, 217c–l, L27284–27315 | Grant the proposed faculty, then put the original difficulty again. Give the Platonist’s answer its strongest adversary. The collector marks a separate argument from the quickness of children superficial. *Arguments collected from the Chaeronean in Marc. gr. 196.* | `references/framework/inquiry.md#Who would know it when he met it?` |
| Omit | 179–192, 194–214, 215g–m, 216a–b, L27159–27193, 27202–27283, 27287–27296 | Eusebius’ framing of the Stromateis on first principles, Eunapius on the difficulty of collecting a life, the laurel, the first distance, Callicles’ irony, Circe, moonlight and the unweaned foal. Tzetzes says he thinks Plutarch wrote of the cloak. | The later notices lose a firm book attribution. Keep Isidore’s report apart from Philostratus’ address. Proclus contests the angle. Stobaeus names Porphyry or Themistius in several headings. The catalogue of fears and the sleeping child do not prove a previous life. |

### E331 — Proverbs used at Alexandria

**7 · L27316–27448**. Delphi 2013 Greek, Ops/357.html. An expression followed by an occasion for use. Transmission under a name is insufficient proof of authorship or of the event.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-314 · PT-E331-27317-27318 | 1–2, L27317–27318 | A formula incomplete on its own recovers speaker, audience and reproach in its setting. The first word does the rebuking. *Ephor in a Greek proverb collection, new English gloss.* | `references/voice/texture.md#A reply made out of a place` |
| Omit | 2, L27318 | A second occurrence of the Milesian story. | A separate reproach concerns the promises of Chares. |
| PT-721 · PT-E331 | I.39, I.45, I.94, L27355, 27361, 27410 | Let two words call up the surface on which the rule disappears. Turn an appeal to resemblance against the likeness invoked. Save the bear for the coward who has every reason to prefer the clues. *First Alexandrian collection.* | `references/voice/texture.md#White on white` |
| Omit | I.2–38, 40–44, 46–93, 95–100, II.1–31, L27318–27354, 27356–27360, 27362–27409, 27411–27448 | Chares’ promises, a smaller circuit for an old horse, the disputed portions, Taenarum and the suppliants, Polycrates distributing mothers, a boxer with long hair and the inward strokes of the harper. | Retain alternative origins and gaps. The final entry turns a claimant into a debtor. No list of racial or local epithets as rules for judging cities. |

### E332 — A selection of impossibilities

**7 · L27449–27504**. Delphi 2013 Greek, Ops/358.html. Series of short formulae. The verbal habit is the collection's. No secure personal occasion.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-315 · PT-E332-27449-27455-27458 | Opening sequence, L27449–27455, L27458 | Keep the grammatical person while replacing the unfit instrument or surface. Only the Greek phrases are quoted literally. *Selection of impossibilities, new English glosses.* | `references/voice/texture.md#Three tasks at the water's edge` |
| Omit | Opening, L27449–27455, L27458 | Original Plutarchan coinages. | The collection alone does not establish that attribution. |
| PT-722 · PT-E332 | 14–16, 22, 32–37, 45–46, L27464–27466, 27472, 27482–27489, 27497–27498 | Repeat the verb, change the pupil. Move to a sequence needing no verbs when the thing itself supplies the tendency. *Collection of impossibilities with an intervening group on aptitude.* | `references/voice/texture.md#Who needs the lesson?` |
| Omit | 1–13, 17–31, 38–52, L27451–27463, 27467–27481, 27490–27504 | The repeated brick, leaking vessel and sieve frame an intrusive group about ready inclination. | Distinguish needless, futile and self-defeating actions. Oil on a fire differs from writing on water. The epigrams offer no warrant for habitual abuse. |

### E333 — On the proverbs of the Alexandrians

**7 · L27505–27568**. Delphi 2013 Greek, Ops/359.html. Etiologies of proverbial phrases. No claim of authorial speech, independent attestation or historical origin.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| PT-316 · PT-E333-27505-27507 | 1, L27505–27507 | The use of an expression, the form it took and the story told about it are separate questions. *Proverb collector's explanation.* | `references/voice/architecture.md#Why the second name fell out` |
| Omit | 1, L27505–27507 | A factual genealogy of the Telchines. | The story explains the form and application of a saying. |
| PT-723 · PT-E333 | 18, L27534, against first collection I.35, L27351 | Keep two explanations of the same proverb separate. One accounts for economy, the other makes a claim about power at table. Compare the dispute about portions at supper. *Two Alexandrian accounts of the portion.* | `references/framework/mechanisms.md#Who took the weaker man’s dinner?` |
| PT-724 · PT-E333 | 45, 49, L27562, 27566 | Separate loyalty from a mechanism of death, and an exploit from the means employed. Turn back to the competing accounts in Antony and Alexander. *Second Alexandrian collection beside the two Lives.* | `references/framework/inquiry.md#What the proverb has settled too soon` |
| Omit | 2–17, 19–44, 46–48, 50–51, L27508–27533, 27535–27561, 27563–27565, 27567–27568 | Babys, the name of Tyre supplied, the unfilling jar, customs and place, the suit that would never end, Dion’s small word, a boxer expecting divine assistance, a murderer diligent at the funeral, the disappearing coin and frank speech. | A fuller account of Babys here supplies a tale for the first list’s comparative. No independent biography from a second occurrence. The names and ritual explanations are reports. |

## Editorial notices

### E335 — Perrin on Plutarch

**7 · L27571–27574**. Delphi 2013 English, Ops/361.html. Chronology and purpose of a set of translations. Editorial testimony only.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Opening biographical notice, L27571–27574 | A secure year of birth or a claim about composition order for every essay. | The preface offers a period and an editorial interpretation of the collection. |
| Omit | L27572–27574 | Perrin’s account gives 50 Lives, explains the double pair and four singles, mentions 18 formal comparisons and quotes Trench on cross-reading the two collections. | Keep his account of the national motive, the probable sequence and his low estimate of the formal comparisons as critical interpretation. No assertion about Plutarch’s delight at Hadrian’s accession. |

### E336 — Stewart on Plutarch

**7 · L27575–27594**. Delphi 2013 English, Ops/362.html. A life reconstructed from available notices. Editorial testimony only.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Opening biographical notice, L27575–27577 | An exact birth date. | Stewart gives a probable range of AD 45–50. The edition's title date is an approximation. |
| Omit | L27576–27594, end caption L27622 | Stewart juxtaposes North and Clough on the Roman stay, speculates on the attack on Herodotus and quotes the embassy and the tiles. He gives North’s Chaeronea for the death. The last Delphi caption names Delphi. | Use duties from the political essays, the family account of grain from Antony and the mirror from Aemilius. The retellings add no witnesses. Leave the income, kinships, amplifications and last moments unsettled. |

## Shilleto

### B9 — Shilleto — On Education

**8 · L12–75**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00004.html#pgepubid00009. Parallel to M01.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M01, L75 | Note 43 transmits Wyttenbach's external and stylistic doubts. Keep the attribution qualification. | Record the reading with M01. Do not count the same passage twice. |
| Omit | Preface L2–8, iv–xx, L16–34, nn. 5, 11, 15–16, 21, 30, 43, L37, 43, 47–48, 53, 62, 75 | The three conditions for education, the two dogs, time for slackening the bow and the father accused under his son’s name. The father urged to watch over youths must learn to overlook individual faults. | Same argument as M01 under disputed authorship. Shilleto groups his chosen domestic ethics himself. He flags the tutor’s status, conflicting names and a softening of Sotades. His religious reservation belongs to his note. |

### B10 — Shilleto — On Love To One's Offspring

**8 · L76–100**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00005.html#pgepubid00010. Parallel to M35.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M35, L77, L100 | The appeal to animals has an opponent. The endnote warns that the discussion breaks off. | Record the reading with M35. Do not count the same passage twice. |
| Omit | i–v and nn. 44, 48, 53, 61, L77–83, 87, 92, 100 | Animal witnesses brought into court give way to fathers who heard the first stammer but never the great speech. The uncertain return and the crowds offering themselves as heirs matter more than the supposed sequence of milk and blood. | Parallel M35. The translator confesses obscurity and compression. Keep the poverty case at the break, without inventing the sequel. |

### B11 — Shilleto — On Love

**8 · L101–254**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00005.html#pgepubid00011. Parallel to M50.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M50, L120–122, L162 | The news of Ismenodora reaches an embedded conversation. Diogenes reports Pisias now dressed to lead the procession. | Record the reading with M50. Do not count the same passage twice. |
| Omit | i, vi–xiii, xvi–xxvi, nn. 63, 73, 114, 130–131, 148, 152–153, L102–162, 164, 174, 215, 231–232, 249, 253–254 | The poet’s willow is declined. A hasty messenger makes Zeuxippus quote Euripides. Anytus’ half of the cups almost makes Zeuxippus forget what he did to Socrates. Empone’s courage diminishes the spectators’ pity without diminishing the speaker’s outrage. | Parallel M50. Distinguish the recounted voice from the translator’s heading on the brothers, his choices over Pisias, the gap at Gorgo and his closing note defending Vespasian’s general character. |

### B12 — Shilleto — Conjugal Precepts

**8 · L255–344**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00008.html#pgepubid00012. Parallel to M12.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M12, L255–257, L279 | The greeting belongs with the precepts, and the shoe pinches only its wearer. | Record the reading with M12. Do not count the same passage twice. |
| Omit | Greeting, viii, xi, xvi, xx–xxii, xxxii–xxxiv, xl–xlviii and n. 190, L256–257, 265, 268, 273, 277–279, 289–291, 297–307, 344 | A wife’s contribution may be greater in the common purse, as water may exceed wine in the cup, yet the mixture goes by the man’s name. A ship’s joined members differ from the union of a living body. The gilt cup returns the censure to Pollianus. | Parallel M12. Preserve the inequality even in a plea for concord. The opposite treatments of infidelity address two different hearers. Keep the recollection of Jeremy Taylor with the translator. |

### B14 — Shilleto — Consolatory Letter To His Wife

**8 · L345–371**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00009.html#pgepubid00014. Parallel to M48.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M48, L346, L350–351, L354, L371 | The two years are explicit. A note conjectures a lost continuation, which supplies no further words. | Record the reading with M48. Do not count the same passage twice. |
| Omit | i–xi, nn. 191–192, 199–204, L346–359, 366–371 | Shilleto gives a niece at Tanagra where M48 and Waterfield have a granddaughter. His exhortation to joint patience is less pointed than the request that she steady both of them. The bow, the visitors of Theon’s sister, the two years and initiation remain. | Use the common situation without settling the kinship by majority. Distinguish what he supposes about the funeral from the later report and the translator’s warning about the text of §x. |

### B15 — Shilleto — That Virtue May Be Taught

**8 · L372–383**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00010.html#pgepubid00015. Parallel to M30.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M30, L373 | The crafts and the scarcity of virtuous products set up the problem of teachability. | Record the reading with M30. Do not count the same passage twice. |
| Omit | i–iii, nn. 210–212, L373–375, 381–383 | At the last question even trained servants need order. The tutor making goodness pleasant recurs more fully at the close of On Moral Virtue. | Parallel M30. The note distinguishes Herodotus’ reason and reports an alternative reading at the banquet and Wyttenbach’s conjecture about the extent of the piece. |

### B16 — Shilleto — On Virtue And Vice

**8 · L384–397**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00010.html#pgepubid00016. Parallel to M09.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M09, L385 | A garment keeps in warmth the wearer furnishes. | Record the reading with M09. Do not count the same passage twice. |
| Omit | i–iv, nn. 213–218, L385–397 | Try divorcing the vice that goes to bed with you. At the other end of the argument a good appetite will use even bread and cress, and good sense will find in wealth an opportunity to benefit others. | Parallel M09. Keep the Homeric line on the brightened house apart from Milton and Young in the notes. Compare the turn the line takes at On Love xviii. |

### B17 — Shilleto — On Moral Virtue

**8 · L398–450**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00010.html#pgepubid00017. Parallel to M31.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M31, L405–406, L410–411 | Reason defeated and reason in league with desire remain different in this rendering. | Record the reading with M31. Do not count the same passage twice. |
| Omit | i, iv–xii, nn. 226–248, L399, 402–420, 428–450 | The mean excludes a mixture of vices, an arithmetical midpoint and indifference. Keep the man piloting his ship apart from the man dragged sideways, the changing conclusion apart from the passion still present and the strength of fear apart from its presence. | Parallel M31. Shilleto names continence, temperance and their opposites. The boy’s pleasure and displeasure at the end join the command over the hands at a meal in B15. |

### B18 — Shilleto — How One May Be Aware Of One's Progress In Virtue

**8 · L451–528**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00011.html#pgepubid00018. Parallel to M05.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M05, L465, L511 | The dream test is ascribed to Zeno and illustrated with Stilpo. An editorial parallel is not another report by the same author. | Record the reading with M05. Do not count the same passage twice. |
| PT-725 · PT-progress | i–ii, viii, L452–454, 460, n. 271, L496, with On Love to One’s Offspring ii, L78 | Shilleto supplies the direct address missing at M05’s opening. The same Homeric bird comes back on the other side of praise. The shift turns on whom the hearer had forgotten to feed. | `references/voice/texture.md#Who goes hungry?` |
| Omit | iii–vii, ix–xvii, nn. 272, 286–287, 291, 303, L455–459, 461–473, 497, 511–512, 516, 528 | Notice the contrast between enjoying the perfumes and missing them, the invitation to examine Zeno’s sign for ourselves and Polycletus’ last attention to a joint. | Same course as M05. The additional witness offered for Stilpo and the gloss on sculpture are editorial. The foal beside its mother stands for the aspiring pupil here, for obedient appetite in B17. |

### B19 — Shilleto — Whether Vice Is Sufficient To Cause Unhappiness

**8 · L529–542**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00012.html#pgepubid00019. Parallel to M36.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M36, L530 | An opening gap and a line of Euripides about dowry precede the wealth without leisure. | Record the reading with M36. Do not count the same passage twice. |
| Omit | i–v and n. 304, L530–535 | A man parts with a mare for peace at home. Another gives up the peace of his home for the chance of getting a horse. Vice can do without Fortune’s help. | Same civic letting as M36. Withhold the confused transition from the dowry to the merchant where the translator expressly marks conjecture. |

### B20 — Shilleto — Whether The Disorders Of Mind Or Body Are Worse

**8 · L543–558**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00013.html#pgepubid00020. Parallel to M37.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M37, L547, L558 | The opening wish about ignorance reads oddly beside the argument about disguised vice and asking for aid. Avoid using that clause as a medical precept. | Record the reading with M37. Do not count the same passage twice. |
| Omit | ii–iv and nn. 315, 320, L546–549, 553, 558 | Shilleto’s wish for the sick man to be ignorant of his illness conflicts with the argument immediately before and after it. M37 L9051 retains both negatives, asking that he should not be unaware. Follow this sense. | Do not turn a contrary reading into an alternative teaching. The abrupt end, and Reiske questioning Xylander’s doubts, belong to the editorial record. |

### B21 — Shilleto — On Abundance Of Friends

**8 · L559–598**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00013.html#pgepubid00021. Parallel to M07.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M07, L560 | The swarm produced by Meno's ready reply turns a question about numbers into one about recognizing a single instance. | Record the reading with M07. Do not count the same passage twice. |
| Omit | i–ix, nn. 327, 336, 339, 347, L560–571, 578, 587, 590, 598 | The clash of rejoicing and mourning stands for the divided city in Sophocles, for self-restraint at war with desire in B17 and for the friend summoned at once to a wedding and a burial here. | Same course as M07. Preserve the concession about one specially close friend among others. Shilleto explains the missing hearth and the play on companion and other. |

### B22 — Shilleto — How One May Discern A Flatterer From A Friend

**8 · L599–822**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00013.html#pgepubid00022. Parallel to M04.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M04, L600, L613 | Blindness to one's own faults explains the demand. Unconscious imitation makes resemblance inconclusive. | Record the reading with M04. Do not count the same passage twice. |
| PT-726 · PT-imitation | xxii–xxiii and n. 428, L638–645, 754 | Set the promise of an unlimited hearing beside the two reservations of a friend who will actually undertake the business. Shilleto’s note says that in Homer both parts belong to a single voice. | `references/voice/texture.md#Two answers out of one speaker` |
| Omit | i–xxi, xxiv–xxxvii and nn. 355, 369, 396–397, 416, 424, 494–496, L600–637, 646–673, 681, 695, 722–723, 742, 750, 820–822 | At Syracuse the geometric dust disappears with favour. The flatterer who asks for corrections and accepts even the absurd ones flatters without speaking. A man advised to steady his friend in private must receive this advice privately too. | Parallel M04. Distinguish the three Ptolemies in the notes, the change from Bias to Pittacus and Shilleto’s troubled wording at the operation from the instruction at the end to stay with the patient. |

### B23 — Shilleto — How A Man May Be Benefited By His Enemies

**8 · L823–886**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00017.html#pgepubid00023. Parallel to M06.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M06, L824, L836 | Pulcher receives the advice. Hiero's wife supplies the comparison his enemy cannot. | Record the reading with M06. Do not count the same passage twice. |
| Omit | i–xi and n. 518, L824–842, 864 | Chilo again makes the friend bring an enemy with him. Nasica fears the day there is nobody left to fear. Cato’s watchers believe him. Before desiring what the rival has gained examine what he did to gain it. | Parallel M06. Here Antisthenes is named for the good friend or fierce enemy. B18 xi and B22 xxxvi name Diogenes. Keep the counsel to be just to enemies beside the last resort of turning envy on them. |

### B24 — Shilleto — On Talkativeness

**8 · L887–994**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00018.html#pgepubid00024. Parallel to M38.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M38, L923 | Three possible answers to a caller survive the change of English idiom. | Record the reading with M38. Do not count the same passage twice. |
| Omit | i–xxiii, nn. 563, 565, 571, 577, 594, 605, L888–927, 950, 952, 958, 964, 981, 992 | The guarded education of a king gives way to the unlimited series of friends. A slave who did precisely as he was told kept the host and all his guests waiting. A hurried correct answer can rob one man of a courtesy and another of the pleasure of conferring it. | Parallel M38. Different Zenos. Farewell in the exchange with Fabius can bear a second sense. Shilleto supplies the Napoleon analogy and cites Reiske at the profit of silence. Retain Pittacus here and the parallel attribution elsewhere. |

### B25 — Shilleto — On Curiosity

**8 · L995–1051**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00020.html#pgepubid00025. Parallel to M39.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M39, L1022 | An imperial letter tests the minor practice. Rusticus waits even when the speaker pauses. | Record the reading with M39. Do not count the same passage twice. |
| Omit | i–xvi, nn. 609, 616, 620, 627, 634–635, L996–1023, 1025, 1032, 1036, 1043, 1050–1051 | Turn the house to the morning. The inclination we cannot eject may be given other work. A pupil who wants to know the manner of Socrates travels to hear him. Oedipus insists on hearing when he already fears what the old man will say. | Parallel M39. Distinguish curiosity for learning from pleasure in another’s losses. The approving gloss on Taylor and the question about the burial of bad people belong to Shilleto. |

### B26 — Shilleto — On Shyness

**8 · L1052–1120**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00021.html#pgepubid00026. Parallel to M41.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M41, L1055 | Protect the neighbouring temple in pulling down the house. This translation calls the infirmity shyness. | Record the reading with M41. Do not count the same passage twice. |
| Omit | i–xix, nn. 636, 657–658, 661, 670, L1053–1081, 1102–1103, 1106, 1115 | The first invitation is dangerous because it will bring a return. Silence at bad music prepares a friend for greater refusals. Even Pericles went too far. What answer would an orator give if asked in return to disfigure his own speech? | Parallel M41. Compare the injunction on friendship in B22. Keep Cato’s refusal, the gentler alternative and Lysander’s recognition of his loss of influence distinct. The broken musical metaphor is marked by the translator. |

### B27 — Shilleto — On Restraining Anger

**8 · L1121–1202**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00022.html#pgepubid00027. Parallel to M32.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M32, L1121–1123, L1167 | Sylla and Fundanus belong to the same dialogue as Sulla and Fundanus. The vow enlarges a few days into months. | Record the reading with M32. Do not count the same passage twice. |
| PT-727 · PT-anger | xiv, L1160 with Delphi L8683 and Waterfield L103 | Stop at the friendly request. In the next reconciliation the injured party can answer the first approach by conceding to his visitor the very advantage it seemed to surrender. Delphi makes the requested correction explicit where Shilleto gives consideration. *Fundanus adducing two reconciliations for Sylla.* | `references/voice/architecture.md#Which of them was to correct the other?` |
| Omit | i–xvi, nn. 677, 694, 704–705, 708–710, L1123–1167, 1169, 1186, 1196–1197, 1200–1202 | Sulla suspected goodwill in Eros. Fundanus points to it in Sulla too. The wife’s complaint of indulgence and the slave’s ability to make a better case put domestic authority itself under scrutiny. Plato’s Helicon comes back from B26. | Parallel M32. Note the printed variants at envy and the translator’s later analogues. Distinguish Socrates’ upset table here from the reception by Pittacus in B29. |

### B29 — Shilleto — On Contentedness Of Mind

**8 · L1203–1310**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00023.html#pgepubid00029. Parallel to M33.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M33, L1203–1205, L1214 | Paccius receives advice. The boat, merchantman and trireme carry the same nausea. | Record the reading with M33. Do not count the same passage twice. |
| Omit | i–xx, nn. 730–733, 751, 756, L1205–1259, 1279–1282, 1300, 1305 | The verse on curiosity returns against the man who collected the worst things in his own lot. The ships change, then even the pilot ceases to furnish an adequate likeness. In §xix Shilleto has the scent perish quickly. Delphi L8864 has a question affirming its persistence. | Parallel M33. Follow Delphi for the censer. Both give the lasting delight of a good deed. The festival following Cronus differs too. The collection in §vii and the words of Stilpo in §xvii carry textual doubts. |

### B31 — Shilleto — On Envy And Hatred

**8 · L1311–1325**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00025.html#pgepubid00031. Parallel to M42.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M42, L1317 | The words “plotted against till he died” have less force than “killed him in the end” in the Delphi English. | Record the reading with M42. Do not count the same passage twice. |
| Omit | i–viii, nn. 762, 765, 767, L1312–1325 | They differ in what they live on, what quiets them, and how much hurt they would do. The very desire and means of granting a kindness may feed envy. Friends would cut off what stands in their light. | Parallel M42. The animal examples rest in part on reports and the final contrast on a choice of reading. Preserve the degree of certainty of the Life against both essays on Alexander. |

### B32 — Shilleto — How One Can Praise Oneself Without Exciting Envy

**8 · L1326–1410**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00025.html#pgepubid00032. Parallel to M43.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M43, L1340–1341 | A public charge can legitimate what a speaker normally ought to leave to others. Demosthenes is the example. | Record the reading with M43. Do not count the same passage twice. |
| Omit | i–xxii, nn. 771, 778, 789–790, 801–802, L1327–1372, 1376, 1383, 1394–1395, 1406–1407 | To check the overbold, Aristotle tells Alexander what sort of pride may rival his. In B29 xiii he writes it to Antipater to vindicate a different calling. Both arrangements recur in Delphi L9441 and L8815. | Parallel M43. Preserve both occasions as reported. The second line given to Patroclus is supplied by Shilleto. His note separates the shortened Demosthenes from the words of Pericles. |

### B33 — Shilleto — On Those Who Are Punished By The Deity Late

**8 · L1411–1522**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00026.html#pgepubid00033. Parallel to M44.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M44, L1412, L1414, L1416–1417 | The horse comes in Olympicus' addition to the objection already made by Patrocleas. | Record the reading with M44. Do not count the same passage twice. |
| Omit | i–xxii and nn. 806, 818–819, 833, 852, 865, 869, 873–878, L1412–1448, 1460–1461, 1475, 1494, 1507, 1511, 1515–1520 | A disputed turn at vii. Shilleto has Patrocleas assent and the narrator develop the case of Dionysius, Cassander and Marius. Delphi L9500 continues in Patrocleas’ voice. In xvii the narrator blames his use of Corax’s byname for his friend’s difficulty. | Parallel M44. Do not make a settled attribution out of the punctuation. The guide makes Orpheus an imperfect witness, and Thespesius cannot see the light. Even in the myth his voyage ends beside the tomb before he gets the mark that should assure recollection. |

### B34 — Shilleto — Against Borrowing Money

**8 · L1523–1549**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00028.html#pgepubid00034. Parallel to M57.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M57, L1534–1535 | The money-lender takes a bond in this version. In Delphi English the borrower gives one. Keep the temporal contrast without assigning both verbs to the same party. | Record the reading with M57. Do not count the same passage twice. |
| Omit | i–viii and nn. 881–882, 887–888, 891–894, L1524–1549 | The gold on Athena was made removable. The wooden wall of the oracle becomes a table in the house. The father who left the field also left a position in the city. The poet can leave his newly acquired comforts, the guarantors go down with the debtor. | Parallel M57. Keep the admission for necessity near the opening, and the shift from interest withheld at the loan to the bond concluded before the crop ripens. |

### B35 — Shilleto — Whether "Live Unknown" Be A Wise Precept

**8 · L1550–1578**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00029.html#pgepubid00035. Parallel to M77.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M77, L1552 | The appetite for a reputation peaks in handing the precept down to posterity. | Record the reading with M77. Do not count the same passage twice. |
| Omit | i–vii and nn. 895, 904–906, 909, L1551–1561, 1570–1572, 1575 | The reviler of ambition rows one way looking the other. Then divide the possible hearers. The man most in need of help is the one he will have put out of the physician’s sight. | Parallel M77. Distinguish this attack from the invited examination at B25. The break before the third road survives here. Shilleto’s annihilation comes after the refusal to make death simple extinction. |

### B36 — Shilleto — On Exile

**8 · L1579–1653**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00029.html#pgepubid00036. Parallel to M47.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M47, L1605 | Exclusion from one spot leaves choice elsewhere. Confinement to one spot would invalidate the advice. | Record the reading with M47. Do not count the same passage twice. |
| Omit | i–xvii and nn. 913, 934–942, L1580–1621, 1642–1650 | Pythagoras on choosing a life becomes advice to choose a city. Compare the rejection of custom as a sufficient explanation in B29 iv. A man who thinks planets better off than fixed stars may like the ferryboat better than an island. | Parallel M47. The exile’s actual freedom to move, the missing second answer of Theodorus and the later confession of Polynices limit the force of each example. |

### B37 — Shilleto — On Fortune

**8 · L1654–1678**. DigiCat, A. R. Shilleto, preface dated March 1888, OEBPS/text/00030.html#pgepubid00037. Parallel to M08.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M08, L1655 | Justice and sobriety interrupt the opening verse crediting fortune with all affairs. | Record the reading with M08. Do not count the same passage twice. |
| Omit | i–vi and nn. 946–947, 954–955, 958, L1655–1667, 1674–1675, 1678 | Two Alexanders and the councils of kings answer the line of Chaeremon. The painter who missed the foam could still tell what the sponge achieved. Iphicrates names the man who knows how to use the rest. | Parallel M08. Shilleto notes the choice of painter’s name. His Juvenal and the following index L1679–2236 belong to this edition. The index groups the Zenos under one heading despite n. 563. |

## Waterfield

### P62 — Waterfield — In consolation to his wife

**9E · L1–16**. Penguin, R. Waterfield, English only, text/part0061.html. Parallel to M48.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M48, L2–3, L7, L11 | The message reaches Tanagra, the nurse is asked to share with the toys, two years enter the reckoning. A heading elsewhere in the collection cannot change that interval. | Record the reading with M48. Do not count the same passage twice. |
| PT-728 · PT-girl | L3–4, 7, 10, 13–16 | Make the need reciprocal. Let what she herself has already done answer your most pressing fear. Risk applying to your conduct the very arguments with which the two of you have comforted others. | `references/voice/stance.md#If our reasons are of any service to us` |
| Omit | L2–16 | Waterfield makes the fear of losing the very memory follow the child’s feast. The reversals over Homer, marriage and children still lead to the shared rites. The argument on the caged bird has editorial supplements marked in the text. | Parallel M48 and B14. Do not use the translated idiom of complaint or supplied words as evidence of exact diction. |

### P63 — Waterfield — On being aware of moral progress

**9E · L17–56**. Penguin, R. Waterfield, English only, text/part0062.html. Parallel to M05.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M05, L47, L50 | Zeno's proposed sign in dreams is corroborated as an attribution. It is not a sufficient clinical test. | Record the reading with M05. Do not count the same passage twice. |
| PT-729 · PT-progress | L31–37 | The frozen voice of Antiphanes contrasts with a prompt lesson in practice. A second boxing image brings the very manner of disputing under examination. | `references/framework/mechanisms.md#Who is to hear in the summer?` |
| Omit | L18–30, 35, 38–56 | Waterfield supplies the opening address and comparison. The intervals in a reed shorten as effort fails. Aristotle writes to Antipater. At the close the judgment about the last touch is offered as an interpretation of Polyclitus. | Parallel M05 and B18. Observe the uncertainty at L50 about what exactly the dream signifies. The explanation at Delphi L5023 extends the image beyond Waterfield’s fingertips. |

### P64 — Waterfield — On the avoidance of anger

**9E · L57–110**. Penguin, R. Waterfield, English only, text/part0063.html. Parallel to M32.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M32, L59, L67–68, L110 | Extended acquaintance, lowered voice and trial of forbearance survive the change of idiom. At the close the possessor benefits most. | Record the reading with M32. Do not count the same passage twice. |
| Omit | L58–110 | After over a year away and over four months together here. Delphi L8586 has a year and the fifth month, Shilleto L1123 two years and five months. The interval and the long renewed acquaintance matter. No exact duration common to all. | Parallel M32 and B27. The estimate of the men who acquit philosophers of gall varies at L78 and B27 L1146. Arcesilaus’ missing bread prompts different jokes. The requested correction in Aristippus’ opening survives at L103 and Delphi L8683. |

### P65 — Waterfield — On contentment

**9E · L111–158**. Penguin, R. Waterfield, English only, text/part0064.html. Parallel to M33.

| ID and group | Passage | Disposition | Literal destination or reason |
|---|---|---|---|
| Omit | Parallel to M33, L112, L118 | The departure of Eros and the example of changing vessels carry over. | Record the reading with M33. Do not count the same passage twice. |
| PT-730 · PT-letter | L114–116, 148, 155–156 | The rebuke of Epicurus leaves his service about tomorrow unimpaired. Repeat a frightening admission, give the speaker the very security he could not offer, within a single change of verb. Let the consequence justify the care over a syllable. | `references/voice/texture.md#Alter the verb and keep the line` |
| Omit | L112–113, 117–147, 149–154, 156–158 | The warped instruments belong to public business at L125, to private business in Shilleto at L1223. Both bring the letter back from the faults of others to the interest of its recipient. The man who could take no peace in his present troubles used to see clean through yesterday’s pleasures. | Parallel M33. At L156–157 Waterfield agrees with Delphi L8864–8865 on the lingering scent and Zeus. At L149 the dog greets Odysseus, where Shilleto has him weep at its death. |
