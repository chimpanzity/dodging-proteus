# IUScholarWorks deposit metadata (copy-paste sheet)

IUScholarWorks is Indiana University's institutional repository. You deposit as an IU affiliate
(Luddy School of Informatics), so this is not a moderated preprint server with a topical scope
committee: acceptance is not a scholarly-fit judgement. Ask for a DOI at deposit; a handle URL
alone is harder to cite.

Deposit form: https://scholarworks.iu.edu  ·  User guide: https://guides.libraries.indiana.edu/IUSWUserGuide

## Item type
Preprint (a draft not yet peer reviewed)

## Title
Dodging Proteus: Prescribing unexploitable play made language models more exploitable in a closed-loop matching pennies assay

## Author
Christopher Flynn Martin
- Affiliation 1: Department of Science and Research, Indianapolis Zoological Society, Indianapolis, IN, USA
- Affiliation 2: Department of Informatics, Luddy School of Informatics, Computing, and Engineering, Indiana University, Bloomington, IN, USA
- ORCID: 0000-0002-6510-4594
- Email: chris.f.martin@gmail.com

## Abstract
In repeated play against an adaptive opponent, six of the seven language models tested won less often under a prompt that supplied the equilibrium strategy. We introduce the Protean Adversarial Choice Assay (PACA), which embeds a language model in repeated matching pennies against Proteus, our implementation of an adaptive opponent that Lee and colleagues introduced in 2004 to study decision making in macaques; it detects and exploits statistical regularities in the player’s choice history. Seven language models each played 200-trial sessions under two prompts: a minimalist prompt stating only the objective, and an informed prompt that named the game and the exploitative opponent, prescribed the equilibrium strategy, and warned against exhibiting patterns across choices. Behavioral policy differed under informed framing in all seven models, and win rate was lower in six. Joint analysis of overall choice frequency and sequential dependence, using the Brown–Rosenthal framework developed for mixed-strategy play, revealed signatures concealed by win rate alone: predictable over-alternation, sometimes despite near-balanced choice frequencies, and a persistent bias toward one action. In the informed Anthropic sessions, written responses often diagnosed emerging patterns without fully correcting them. Because Proteus profits from whatever structure a model leaves behind, residual pattern becomes a measurable cost rather than merely a statistic, and that cost exposes a dissociation: stating a strategy does not guarantee executing it.

## Keywords
matching pennies; mixed-strategy equilibrium; large language models; machine psychology; sequential dependence; behavioral game theory; adaptive opponent; unpredictability

## Subject areas
- Primary: Psychology / Cognitive Psychology
- Secondary: Computer Science / Artificial Intelligence
- Also relevant: Behavioral Economics / Game Theory

## License
CC-BY-4.0 (matches the data license; permissive with attribution)

## File to upload
Martin_DodgingProteus_Preprint_2026-08.pdf - exported from Word, not from a substitute-font renderer, so the
embedded typeface is genuine Times New Roman. 26 pages.

## Related identifiers to enter (or add to the description if there is no field for them)
- Data: https://doi.org/10.17605/OSF.IO/FM8SP
- Code: https://github.com/chimpanzity/dodging-proteus
- Code archive: none yet. Planned before journal submission; you can add it to the record later,
  so leave this out at deposit rather than promising it.

## Ask for
A DOI. IUScholarWorks issues DOIs on request; every deposit gets a persistent handle, but the DOI
is what you cite and what other repositories can resolve.

## After the DOI is issued
Paste it into README.md, CITATION.cff, the OSF project description, and the Zenodo record, so all
four artifacts point at each other. Search for the token [IUSW-DOI] to find every slot.
