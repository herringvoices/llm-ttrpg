# Awakening Earth — Novel Edition

**Decision record:** 2026-12-09. Consolidates the novel-development discussion into a durable author-facing reference.  
**Scope:** Novel continuity and magical-system design. The setting decisions and qualitative principles below are adopted for this edition; explicitly marked numerical calibrations and prospective protagonist milestones are working defaults, not proven balance or finalized plot. This document takes precedence over conflicting earlier setting assumptions **for the novel edition**. It does not migrate existing campaigns, change TypeScript behavior, or supersede an established campaign's save history.

Related: [setting premise](setting-premise.md), [institutions/economy/society](institutions-economy-society.md), [power design](power-design-and-discovery.md), [v2 progression](awakened-progression-types.md), and [authored power exemplars](../../packages/reference-game/src/powers.ts).

## 1. World and timeline

- Year 0: Earth awakens instantaneously and globally. Established extraterrestrials deliberately activate planetary magic to bring humanity into the wider magical galaxy. Retain the magical seed deposited in the Pacific and reaching the core, and the prior setting's expected dangers and self-interested uplift context unless later explicitly revised.
- Year 2: approximate opening of the novel. Approximately one person in 500 (0.2%) is Awakened, with the proportion increasing. This replaces the older 0.5% early-era estimate in this continuity; no precise year-zero population curve is established. At illustrative populations of 350 million and 8.3 billion, this is about 700,000 US Awakened and 16.6 million worldwide; not all are adults, combat-capable or professional responders.
- Year 5: the extraterrestrials plan their first check-in on Earth. This is author knowledge, not a public countdown or a promise that the first novel must reach that date.
- Earth's System, individualized powers and progressively anime-like reality/culture are genuine peculiarities of the way magic manifested on Earth. Aliens did not install or design the System. Other magically developed species generally share the same powers or draw from a species-specific pool. The visitors' exact knowledge of Earth's peculiarities and reactions are not yet established.
- Humanity remains unaware of the extraterrestrial origin at the novel's opening. Discovery needs credible in-world evidence. The precise mechanism of Earth's peculiarities, or whether the System is conscious, is not settled. Do not make the collective-imagination hypothesis established truth.

Ordinary modern life continues: work, school, family, healthcare, government, rent, ordinary entertainment and law. Preserve existing Gate ecology, inherent monster aggression, growth of surviving monsters, magical resistance, responder licensing, distinct professional certification, loot (one core and one complete magical item ordinarily; intact preserved bodies usually preclude loot), and the developing magical economy. Public responders, independents and larger firms coexist. Institutions develop unevenly; no universal academy or guild. Potential year-two developments include dedicated emergency units, specialized insurance, magical-item appraisers and retailers, university research and training, competitive certification, celebrities and supernatural sports. These are plausible worldbuilding directions, not universal mandates.

### Genre shift

The world itself increasingly resembles anime and progression fantasy. Tournaments, practical challenges, personalized uniforms, rivalries, eccentric titles, thematic powers and elaborate examinations become more prevalent. People remember life before the Awakening and notice the incongruity; some love it, some resent it, others take it for granted. Treat this as an actual Earth-specific magical peculiarity, not merely the author's preferred presentation. The exact extent of metaphysical influence versus social adaptation remains open. Avoid literal protagonist immunity, compulsory trope behavior, or constant fourth-wall jokes. Keep sincere characters and real stakes.

Illustrative tone: “You know, before the world went weird, the entrance exam wouldn't be a tag-team tournament. It would have probably been, like... an exam...”

## 2. The System

Universal human access, including unawakened people. The System is a supernatural interface to progression rather than an alien administrator or an explanation for magic. It exposes personal attributes, skills and SP, Character Level and XP (unawakened ordinarily Level 0), and after awakening, type, mana, powers, functions, PP/PL, earned point allocation and level-up notifications. Skills and ordinary human development exist before awakening; ordinary unawakened activity does not grant Character XP under the retained progression rules.

Other people's sheets, object analysis, inventory, generated quests and rewards are not baseline System functions; these remain possible individualized powers (retaining useful elements of Liam's original Quest/Analyze/Help/Inventory concept without giving everyone those powers). No automatic omniscience, private-thought access or factual verification.

Working interface proposal: show scope, limitations, manifestation strength, functional descriptions, costs or estimated mana expenditure, and progress to the next milestone. Exact extent of formula disclosure is open. The System does not enumerate every creative use; discovering flight from cardboard platforms should remain an achievement. Societal effects may include quantification of aptitude, education and hiring practices, dating profiles, and disputes about what stats mean. No universal mandatory public sharing is implied.

## 3. Progression — retain the current chat-v2 design

The author elected to retain progression rather than redesign it. The [v2 progression design](awakened-progression-types.md) is the repository reference; the following records the chat-v2 calibration used in this discussion, distinct from any older running implementation.

- Character XP threshold: 0 at L0, 2 at L1, L^3 at L>=2. Skills use 2 SP for SL1, SL^3 at SL>=2, otherwise SL0. Practice and meaningful experience contribute to advancement; no arbitrary daily practice caps or novelty requirement.
- All types manifest their first power at Character Level 1 with 5 PP. Prime gains additional powers at prime Character Levels 2, 3, 5, 7, 11, 13...; Periodic at 5, 10, 15...; Fibonacci at 8, 13, 21, 34, 55... (existing provisional specialist schedule).
- Individual power PP thresholds: Prime ceil(1.25 PL^3), Periodic PL^3, Fibonacci ceil(0.8 PL^3). Character XP and each power's PP are separate ledgers. Hybrid and Milestone powers gain coherent new functions at PL5, 10, 15...; Scaling powers develop numerically without automatic new functions. Power growth preserves the power's core principle.
- Existing provisional manifestation strength: standard MS = 1 + floor(character level at manifestation / 2); Prime MS = max(1, standard MS - 1).
- Keep the multiple-power cumulative level-up PP allocation budget floor((5 + 0.5 * number of powers) * character level), plus explicitly earned bonuses; direct practice PP is additional. Seed later powers at minimum PL1 PP (Prime 2, Periodic/Fibonacci 1), drawn from that budget.
- Focused practice rates retained as existing playtest defaults: 1 SP/hour; PP/hour Prime 0.5, Periodic 1, Fibonacci 2. Relevant uncertain checks grant 0.25 * Potential Effect SP on failure or 0.50 * Potential Effect SP on success. Do not double count the same learning evidence.
- On crossing into Character Level L>=2, universally gain +1 to each attribute, then choose Physical, Mental, or Social to receive an additional floor(L/10) to EACH of its six attributes. Round down at each individual level-up; choose independently at every eligible level (CL10+). CL1 retains the natural baseline. This author-approved December 12, 2026 rule supersedes earlier universal scaling. Cumulative discretionary AP entitlement at L>=2: max(0, floor(4*L - 1.5*manifested powers)); zero below L2. Grant only the increase in entitlement. Each level grants 5 SP, separate from practice (including first awakening's 5 threshold SP under chat-v2).
- Prime favors breadth, Periodic balances breadth and depth, Fibonacci specializes. These do not impose classes, attribute restrictions or mandatory power themes.

Retaining existing progression does not declare all legacy playtest values scientifically exact. It does mean not changing the progression curves merely to accommodate the new magical cost model.

## 4. Attributes and interpretation

Keep the existing 18 attributes, average ordinary adult human reference 30, species-neutral numerical scale and revised universal/group gains above. Authored powers may enhance attributes (for example, supernatural Strength), independently of natural advancement; specific magnitudes, duration, costs, and stacking remain power-specific and require author approval. Attributes measure actual capability rather than percentile rank. Unawakened people can develop normally, while awakening permits supernatural improvement. General leveling improves all attributes, producing broad superhuman development at higher levels. Learned skills, knowledge, equipment, circumstances and personality remain distinct; intelligence does not confer facts, empathy does not confer morality, and attractiveness does not guarantee universal preference.

| Group | Attribute | Meaning | Not equivalent to |
| --- | --- | --- | --- |
| Physical | Strength | Force the body exerts | Fighting technique |
| Physical | Endurance | Resistance to fatigue/exertion | Injury resistance |
| Physical | Durability | Resistance to damage and bodily strain | Pain tolerance |
| Physical | Agility | Movement speed, balance, coordination, physical reaction time | Fine manipulation |
| Physical | Perception | Sensory acuity and noticing stimuli | Interpretation |
| Physical | Fine Motor Skills | Precise small movements | Craft knowledge |
| Mental | Critical Thinking | Reasoning, deduction, evaluation | Acquired knowledge |
| Mental | Learning | Rate of acquiring competencies and knowledge | Existing expertise |
| Mental | Focus | Directing and sustaining attention | Motivation |
| Mental | Memory | Retention and retrieval | Comprehension |
| Mental | Creativity | Generating novel ideas and possibilities | Artistic proficiency |
| Mental | Improvisation | Adaptation and applying resources under changing conditions | Preparation |
| Social | Presence | Commanding attention and projecting oneself | Authority/reputation |
| Social | Empathy | Understanding others' emotional experiences | Kindness/morality |
| Social | Attractiveness | General physical/aesthetic appeal | Universal desirability |
| Social | Cool | Emotional regulation and composure | Absence of emotion |
| Social | Social Fluency | Interpersonal facility | Etiquette knowledge |
| Social | Self-Awareness | Understanding one's emotions, motives and tendencies | Wisdom/virtue |

Proposed shared interpretive anchors: 10 severely limited; 20 below average; 30 ordinary; 40 above average; 50 exceptional; 70 peak-human territory; 100 superhuman; 200 profoundly superhuman. These are qualitative anchors, not hard biological ceilings or linear capability multipliers for every stat.

| Attribute | 30 (ordinary) | 70 (peak-human territory) | 100 (superhuman territory) |
| --- | --- | --- | --- |
| Strength | 100 lb bench | 500 lb bench | 800 lb bench |
| Endurance | Ordinary stamina | Elite endurance | Supernatural stamina |
| Durability | Ordinary susceptibility | Exceptional resilience | Survives otherwise devastating impacts |
| Agility | Ordinary coordination | Elite athletic movement | Supernatural reaction/movement |
| Perception | Ordinary senses | Exceptional observation | Notices otherwise imperceptible details |
| Fine Motor Skills | Everyday dexterity | Exceptional precision | Supernatural precision |
| Critical Thinking | Ordinary reasoning | Brilliant analysis | Extraordinary inference |
| Learning | Ordinary acquisition | Rapid acquisition | Supernatural acquisition |
| Focus | Ordinary concentration | Exceptional attention | Near-total deliberate attention control |
| Memory | Ordinary recall | Extraordinary retention | Near-perfect retention of attended information |
| Creativity | Ordinary imagination | Exceptional originality | Extraordinary conceptual generation |
| Improvisation | Ordinary adaptability | Exceptional resourcefulness | Near-instant adaptation |
| Presence | Ordinary presence | Exceptionally commanding | Almost tangible presence |
| Empathy | Ordinary emotional insight | Extraordinary understanding | Detects extremely subtle cues |
| Attractiveness | Ordinary appearance | Exceptionally attractive | Unnaturally compelling appearance |
| Cool | Ordinary composure | Exceptional regulation | Composure under extraordinary pressure |
| Social Fluency | Ordinary aptitude | Remarkable facility | Supernatural adaptability |
| Self-Awareness | Ordinary introspection | Exceptional self-understanding | Extraordinary internal clarity |

Strength retains chat-v2 one-repetition benchmarks for A>=30: curl 20+2(A-30) lb (one arm); bench 100+10(A-30); squat 150+15(A-30); deadlift 175+17.5(A-30). Below 30 use contextual judgment. Strength 70 and 100 are the established peak-human and superhuman bands in that ruleset. Other attributes' quantitative mapping is still provisional; no stat alone grants unrelated supernatural abilities such as telepathy.

## 5. Magic is not science

Magic is fundamental, not technology or a closed physical theory. Researchers can observe and study its regularities, but they cannot reduce every power to universal equations. Standard operation formulas are universal **when the function actually performs the corresponding operation**. They are not a complete taxonomy, a spell list, a class system or a requirement for all magical phenomena.

Borrow useful Creation/Alteration/Destruction and other mechanics from Tripartite Story without importing its color philosophies, lineages, discipline-based leveling, mandatory familiarity, physical-world cosmology, or automatic casting heat. Other powers may follow unique supernatural rules, including speaking to fish, turning into a cat, growing tentacles when drinking sugary beverages, walking on clouds, or generating quests. A bespoke ability can be mana-free or use an entirely different cost/condition. It need not be forced into an operation merely because a superficially similar physical outcome exists. A single power can have both standard and bespoke functions.

Standard operation families:
- Creation: bring matter into existence.
- Physical Alteration: modify existing matter, shape, movement, composition, temperature or applied physical force.
- Abstract Alteration: change properties or intangible conditions where appropriate.
- Physical Destruction: remove matter.
- Abstract Destruction: remove or suppress properties or conditions.
- Connection: establish supernatural links.
- Tempics: alter passage of time.
- Sensory, Mental and Emotional Glamour: interact with perception, thought/communication, or emotion respectively.

Domain, function, targeting conditions, core principle and limitations still belong to the manifested power. The existence of a universal formula never grants a function that a power does not possess.

## 6. Mana and cost model — working numerical calibration

Retain the current mana pool and regeneration as initial calibration:
- Max MP = Endurance + Cool.
- Natural regeneration = Max MP / 600 per second, or Max MP / 10 per minute; regeneration continues during use unless an established rule says otherwise. From empty to full takes ten minutes without expenditure.
- Starting with 30 in each contributing attribute and no discretionary investment, example maximum pools at Character Levels 1, 5, 10, 15, 20, 30 are 60, 80, 128, 200, 298, 568 respectively.
- A sustained effect at or below natural regeneration is sustainable from a mana perspective, not automatically physically feasible or free of other limitations. At rate c > regeneration r, full-pool duration is Max MP/(c-r) minutes if rates remain constant and there is no startup cost.

For a standard operation, final cost (or final rate) = B * Km * Kf * E * R:
- B: universal base operation cost.
- Km: material familiarity from applicable knowledge/skill.
- Kf: form, conceptual or functional familiarity from a distinct applicable skill.
- E: power efficiency (inefficiency multiplier).
- R: inherent restrictions relative to that operation/function.
- Omit inapplicable familiarity channels (multiplier 1). Retain fractional mana internally. Comparable actions use the same base coefficients. Permanent physical changes are one-time costs; magically maintained effects incur a rate for the duration. Ordinary physics resumes when magical intervention ceases unless a power establishes a lasting change or exception.

### Skill-based familiarity

No separate familiarity ledger. Existing skills supply familiarity, including knowledge obtained before Awakening. Knowledge reduces costs; practical competence supports control, precision and execution and may also reduce a distinct form cost. A power may provide instinctive baseline use even without academic understanding.

For a relevant skill of level SL and specificity S (1 broad to 4 narrow), proposed familiarity multiplier:

K = 1 + 2 / (1 + SL*S/4)

Untrained applicable channel: x3. Expertise approaches x1 with diminishing returns. Examples: [Knowledge (Science)] S1; [Knowledge (Materials)] S2; [Knowledge (Paper)] S3; [Knowledge (Corrugated Cardboard)] S4. [Knowledge (Earth)], [Knowledge (Anatomy)], [Knowledge (Physics)], [Origami], [Structural Engineering], [Paper Flight], [Linguistics] and other skills may apply according to actual action. Use strongest applicable skill per distinct channel, not a stack of overlapping expertise. A sufficiently advanced broad skill can outperform a lower-level narrow skill. SL4/S3 gives x1.5, two distinct such channels give x2.25.

### Inherent power efficiency

Proposed E = 1/sqrt(PL*MS), with positive PL and manifestation strength MS. Higher PL and MS reduce mana expenditure with diminishing returns, independent of the capacity to expend mana. This does not replace separate scope, range, throughput, precision or other hard limits.

### Function restrictions

A restriction is a meaningful limitation **within the operation performed**, not the absence of another operation. Papermancy's inability to create paper is not an alteration discount. Modifiers should generally be per function, remain intrinsic once established, and multiply only when distinct rather than overlapping.

Working reference multipliers:

| Restriction | R component |
| --- | ---: |
| Unrestricted within operation | 1.00 |
| Broad material family | 0.65 |
| Specific material (paper/cardboard treated as one domain for this example) | 0.40 |
| Specific object type (pillows) | 0.25 |
| Physical contact | 0.80 |
| Meaningful sustained condition | 0.50 |
| Brief difficult activation window (sneezing) | 0.20 |

Other genuine domain, target, range, environment, direction, duration, repertoire or activation restrictions can get calibrated individually. Do not discount normal operation requirements or count the same constraint twice. A sneeze-only pillow creator has R=0.25*0.20=0.05; under equal circumstances creates a pillow at 5% of unrestricted Creation's cost. Clever workarounds and cross-power synergies do not retroactively revoke intrinsic bonuses. If the function genuinely expands, reevaluate the changed restriction, not unrelated functions.

### Standard operation formulas

Use kg, meters, Celsius temperature differences, Newtons and minutes for the sustained formulas below. All coefficients are **first-pass design calibration**, not imported exact Tripartite mana units. Distance term D_b(d)=2*(b^(d/10)-1), with d>=0.

- Creation (one-time): B = m + D_2(d) + m*abs(deltaT)/20, where deltaT is relative to ambient temperature.
- Physical Alteration (one-time, before anchoring extension): B = 0.5*m + D_1.66(d) + m*abs(deltaT)/80 + F/200, where deltaT is actual change from initial temperature, F is relevant applied force.
- Sustained Physical Alteration: B_per_min = 0.1*m + D_1.66(d) + F/100, before anchoring extension.
- Physical Destruction: B = 0.25*m + D_1.33(d). Magical resistance and target eligibility remain independent constraints.
- Sustained Abstract Alteration for a multiplicative change in a suitable measurable property: B_per_min = 0.1*m*abs(alpha-1) + D_1.66(d), where alpha is the property multiplier (e.g., 2 for doubled durability). This is not a universal model for all abstract effects.

Use the Tripartite-inspired dependencies for the remaining operations without committing new numerical coefficients yet: Abstract Destruction (amount suppressed, target and duration); Connection (mass, distance, force transferred); Tempics (affected mass, dilation magnitude and duration); Sensory Glamour (area, senses, observers, duration); Mental Glamour (targets, clarity, resistance, duration); Emotional Glamour (targets, intensity, resistance, duration). Do not extrapolate formulas to arbitrary bespoke powers.

Known calibration gap: a brief force/impulse, acceleration and mechanical work are not fully modeled by the discrete force term; duration, extreme force, extreme distance, reinforcement, resistance, mixed materials, simultaneous targets and high-level efficiencies need balance testing. Do not claim mana cost alone determines feasibility. No added mandatory heat mechanic.

## 7. Physical force anchoring

Three modes apply to standard magic that exerts physical force; not every supernatural effect must have an anchoring mode. Access is a property of the function, not a universal caster option.

- Somatic (body-anchored): equal/opposite reaction on caster. The caster may be displaced, experience recoil or transfer load through their stance; body mass, durability, leverage and bracing matter. Internal forces cannot lift a closed caster/platform system.
- External: equal/opposite reaction on a designated physical anchor. The anchor is not fixed in space by magic. It can move, tip, break, or transmit forces via attachments, friction, foundation, ground or surrounding structure. Torque and force distribution must be accounted for. Manipulation and anchor domains can differ.
- Free (unanchored): applied force does not produce a corresponding mundane reaction on caster or an external physical object. Useful for hovering, self-flight via a controlled platform, open space and avoiding recoil; higher force cost. No need to invent a physical sink for every magical exception.

Working anchoring extension: for sustained Physical Alteration, B_per_min = 0.1*m + D_1.66(d) + A*F/100 + Ca. For discrete force operations, use A*F/200 in place of F/200; treatment of remote-anchor setup for discrete operations is provisional. Modify only force-related costs, not unrelated temperature or knowledge terms.

| Mode | A | Ca (sustained, per minute) |
| --- | ---: | --- |
| Somatic | 0.5 | 0 |
| External | 0.5 | 0.5*D_1.66(da) |
| Free | 1.0 | 0 |

da = caster-to-anchor distance. A distant external anchor can cost more than Free. The final familiarity, efficiency and restriction multipliers apply afterward. Mode already affects base expenditure: merely being somatic-only or external-only earns no additional automatic restriction discount. Additional restrictions within a mode (trees only, previously touched anchors, pulling only, standing still, own created objects only) may warrant a function-specific R component.

A valid anchor must be eligible, in range, and capable of accepting the reaction; weak anchors can fail. Destruction or loss of an active anchor terminates that force unless another available mode/anchor explicitly takes over. External anchoring to clothing attached to the caster effectively transmits reaction to the caster. A floating anchor accelerates oppositely. Flight supported by an external ground anchor can be more efficient than Free flight while the connection remains feasible.

### Distributed anchoring

A developed external function may support multiple anchors; this is a coherent possible milestone, not universal starting access. Divide reaction among anchors with fractions wi>=0 summing to 1. Reaction forces sum to the equal/opposite applied force, and torque must also be resolved. For each force application, preserve the full underlying force cost; distribute remote-anchor distance cost proportionally to load share (candidate Ca=0.5*sum(wi*D_1.66(dai)) + maintenance for additional connections, maintenance coefficient not yet fixed). Do not multiply the same force cost by number of anchors, and do not allow cancellation of opposing forces to erase mana expenditure. Two opposite force applications may cancel net reaction at a common anchor but each costs mana.

Potential examples: 12,000 N distributed evenly across four anchors creates 3,000 N reaction per anchor, subject to actual physical feasibility; an attached reinforced paper card can transfer load to a wall, but its adhesive and wall still need to support it. A somatic user pulling a fixed wall may move toward it; a Free user can lift a platform without self-recoil; a remote anchor can fail when overloaded. These distinctions generate professions, combat styles, training and environmental preferences.

## 8. Protagonist — Papermancy route

Preferred direction: female protagonist (tentative identity), Periodic Awakened, following Evan Reed's thematic power progression rather than Copy/Paste. The earlier illustrative name Charlotte Bennett, weight 135 lb, sheet and suggested personality/financial motives are brainstorming only, not assigned facts. Opening awakening versus previously awakened, age, name, background and plot remain open; awakening near the novel opening is a suggested approach.

| Character Level | Power | Established inspiration |
| --- | --- | --- |
| 1 | Papermancy | Move, shape, fold and reinforce manufactured paper/cardboard, not wood, cloth or all cellulose. Physical Alteration and sustained reinforcement (Abstract Alteration). |
| 5 | Inkweaving | Manipulate existing writing/printing ink, absorb meaning from written ink at supernatural speed, express conceived meaning directly as text. Physical ink manipulation may use standard cost model; reading/expression may have bespoke rules. |
| 10 | Semantics | Comprehend and express communicated meaning across linguistic, biological, technological and magical forms, progressively finer conveyed subtext. Not unrelated thoughts, omniscience, truth verification, compulsion or automatic expertise. |
| 15 | Undetermined | Possible thematic continuation of physical media, information and meaning; not preassigned. |

Reference: Reed's Paperbound campaign at the time of discussion had Papermancy PL3 (40 m, 100 kg mana-free legacy allowance), Inkweaving PL2 (75 mL, 15 m, 40,000 words/s via 20,000*PL), Semantics PL2. Those are inspiration from an existing save, not automatically new-edition parameters. Preserve the save; revise novel-specific costs. Replace the arbitrary 100 kg free manipulation allowance in the novel with low-cost manipulation potentially sustainable through regeneration, unless later explicitly retained. Final range, mass, reading cost/speed, reinforcement magnitude and hard limits are to be calibrated. Rapid reading transfers genuine understanding but does not automatically grant practical mastery or perfect recall.

Papermancy begins with Free force manipulation as preferred design, allowing flight to emerge from force, control, material strength, reinforcement and affordability rather than an arbitrary flight unlock. Proposed, not locked, PL5 external Paper Anchoring (another eligible paper/cardboard object may anchor a force); PL10 Distributed Anchoring (multiple paper anchors). These are individual **Power Levels**, not the Character Level milestones for Inkweaving or Semantics. Carrying playing cards as portable anchor points, attaching them to load-bearing structures, and building force-distribution networks are potential applications. No new capabilities are automatic if their function is not manifested.

Synergy: Inkweaving accelerates knowledge acquisition; knowledge and practical skills improve Papermancy's mana efficiency and control; practice improves power development; Semantics extends accessible communication. Relevant skills include [Knowledge (Paper)], [Origami], [Structural Engineering], [Knowledge (Physics)], [Paper Flight], paper engineering and material science. General capability does not remove domain limits.

### Worked Papermancy and Creation examples

At PL1/MS1, R=0.40, two distinct SL4/S3 familiarity channels give 2.25 combined and total multiplier 0.90. For controlled paper mass m and supported additional load l, stationary levitation force F=(m+l)*9.81 N near Earth surface. Apply anchoring formula and compare against a 60 MP pool regenerating 6 MP/min. Excludes startup, reinforcement, acceleration, maneuvering and scope limits. With m=5 kg, l=75 kg, d=3 m, da=10 m, costs are approximately 4.27 somatic, 4.87 external, 7.80 Free MP/min (somatic self-lift remains impossible). Use exact formula rather than illustrative rounded values.

For a 1 kg pillow at d=1 m, ambient temperature, PL1/MS1 and two untrained applicable familiarity channels, B=1+2*(2^0.1-1), K product=9. Multiply by R=1 for universal Creation, 0.65 for broad textiles, 0.25 pillows, 0.20 sneeze-only, 0.05 sneeze-only pillows. Permanent output may have major economic consequences, not automatically wealth or unlimited throughput.

## 9. Alternative power preserved: Copy/Paste

Not the selected protagonist route, but retain as a possible other character or alternate novel concept. Existing authored exemplar: instantaneous mana-free copying of a liftable nonliving object into a supernatural clipboard and pasting temporary physical duplicates; original unaffected, new clipboard target does not dismiss existing duplicates, dismissal at will. Max individual copied mass and active duplicate mass = user mass * PL; one slot at PL1 plus a slot at each prime PL. Potential later milestones discussed: PL5 transformed/consumed/destroyed/expended duplicates stop counting against mass budget while consequences persist; later living-target duplication (older candidate PL11, consider PL10 to align with current functional milestone schedule). These are candidate extensions, not confirmed implementation; identity, dismissal, magical item duplication and lifecycle edge behavior remain open. Do not mistake this bespoke power for unrestricted permanent Creation.

## 10. Status and follow-up

Adopted direction: year-two story, 1/500 Awakened, year-five alien check-in, Earth-specific System/individualization/genre shift, non-exhaustive universal operations, skill-based familiarity, operation-relative restrictions, retained progression, three force-anchoring modes and preferred Periodic Papermancy route.

Working numerical defaults: mana capacity/regeneration, attribute interpretations, familiarity equation, PL/MS efficiency, restriction examples, standardized costs and anchoring coefficients. Balance-test them before treating them as final; especially force versus impulse/work, distance at high range, reinforcement, magical resistance, overlapping restrictions, multi-anchor maintenance and industrial throughput. Remaining qualitative attribute benchmarks can be made more concrete without changing progression.

Open creative decisions: protagonist identity and opening circumstances; exact novel power parameters and milestone functions; System disclosure and possible consciousness; details of genre shift and alien encounter; formula applicability to unusual effects. Do not prematurely force every power into a standard operation.

This specification is documentation only. Implementation, migrations, tests and applying these changes to existing game campaigns require separate explicit work.
