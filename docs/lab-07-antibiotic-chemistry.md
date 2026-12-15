# Lab 7: The chemistry of antibiotics

Goal: see on paper how a handful of antibiotics each grab one bacterial target, then run one kitchen demo of a molecule grabbing a metal ion and losing it to a competitor. Paper and jars only. No bacteria, no pills.

Nothing here is medicine. I'm a chemist, not a doctor. When and how to take an antibiotic is for a licensed clinician, and nothing on this sheet is a reason to start, stop or change any treatment.

## 1. Purpose: why these drugs hit bacteria and mostly spare you

The trick is to pick a target the bug has and you don't, or one where the bug's version differs enough from yours.

| Drug | Target | Why it's selective |
|---|---|---|
| Penicillins, cephalosporins (β-lactams) | Transpeptidases (penicillin-binding proteins) that cross-link the cell wall | Your cells have no peptidoglycan wall |
| Vancomycin | D-Ala-D-Ala end of the wall precursor (Lipid II) | Same: no wall to block |
| Aminoglycosides, tetracyclines, macrolides | Bacterial 70S ribosome (30S + 50S) | Your cytosolic ribosome is 80S, built differently |
| Quinolones (ciprofloxacin) | DNA gyrase, topoisomerase IV | Bacterial type II topoisomerases |
| Sulfonamides, trimethoprim | Folate synthesis: DHPS, then DHFR | Bacteria must make folate; you get it from food |

"Mostly" earns its keep. Aminoglycosides can hit our own decoding sites too, part of why they have toxicity (Ma et al., 2026). Selectivity is a difference in affinity, not a magic wall.

## Part A: paper and model work

**A1. Draw penicillin G.** Core: a four-membered β-lactam ring (N, C=O, two carbons) fused to a five-membered thiazolidine ring (S, plus a carbon carrying two methyls and a COOH). On the carbon beside the lactam carbonyl hangs the side chain, phenylacetyl (Ph-CH2-CO-NH-). Label the β-lactam, the thiazolidine and the side chain. Circle the lactam carbonyl carbon: that's where it happens.

**A2. Strain: β-lactam vs. ordinary amide.** An ordinary amide is flat. The nitrogen lone pair feeds the carbonyl, the C-N bond gets partial double-bond character, and the carbonyl carbon is a lazy electrophile. A flat amide wants ~120° angles; a four-membered ring squeezes them toward ~90°. In penicillin the fused rings lock the system bent: the bridgehead nitrogen is pyramidal, and the amide C-N is twisted and longer than in ordinary amides. So the lone pair can't line up with the carbonyl π system, the resonance that protects an ordinary amide is weak, and the carbonyl is a hungry electrophile. Explain this in three or four sentences of your own.

**A3. Arrow-pushing.**
(a) *Serine acylation.* The transpeptidase's active-site serine OH attacks the lactam carbonyl carbon; push the C=O π electrons onto oxygen. Push them back down, break the ring C-N bond, put the pair on nitrogen. The ring is open and the drug is ester-linked to the enzyme: the acyl-enzyme. A normal substrate's ester gets passed on quickly; penicillin's sits there, and the enzyme is stuck.
(b) *β-lactamase hydrolysis.* A serine β-lactamase does the same first step. Then water attacks the acyl-enzyme's ester carbonyl and the serine leaves. The drug comes off as opened, harmless penicilloic acid, and the enzyme goes again.
Clavulanate is a decoy β-lactam that gets acylated onto the β-lactamase and ties it up.

**A4. D-Ala-D-Ala vs. D-Ala-D-Lac.** Draw the dipeptide: two D-alanines joined by an amide, ending in COOH. Vancomycin grips it with five hydrogen bonds plus hydrophobic contacts. Beside it draw D-Ala-D-Lac, last residue D-lactate, so the link is an ester (-O-) instead of an amide (-NH-). Mark the hydrogen bond that is lost (the one the amide NH donated) and the lone-pair repulsion the ester oxygen brings against a vancomycin carbonyl.

**A5. Sulfanilamide on PABA.** PABA: benzene with NH2 and COOH para. Sulfanilamide: same ring, NH2 para to SO2NH2. Overlay them. What matches, what differs?

**A6. Calculation.** Swapping D-Ala-D-Ala for D-Ala-D-Lac drops the binding constant about 1000-fold. With ΔG = −RT ln K at 310 K and R = 1.987 × 10⁻³ kcal mol⁻¹ K⁻¹, how much binding free energy does that cost? Hint: ΔΔG = RT ln(K_strong / K_weak).

**Optional models.** Toothpicks and gumdrops or a kit: build the β-lactam with short sticks to feel the angles, an ordinary amide flat, and the two dipeptides side by side with a different color for NH vs. ester O.

## Part B: tea, iron and vitamin C (kitchen chelation demo)

This is an **analogy** for tetracycline and metal ions, not the drug. Tetracyclines travel as Mg²⁺ complexes and bind the ribosome through Mg²⁺. In the gut, calcium from dairy (also magnesium, zinc, iron) ties the drug up, which is why the label says not to take it with dairy. Here the metal is iron and the grabber is black-tea tannins.

**You need:** 2 black tea bags, plain steel wool (no soap), white vinegar, 3% hydrogen peroxide, a vitamin C tablet or powder, a small saucepan, 6 clear jars not used for drinking afterward, labels, paper towels, goggles. Ferric tannate is basically ink; it stains.

**Steps**
1. Brew strong black tea: 2 bags in ~250 mL hot water, 5 min. Remove bags, cool. No milk.
2. Steel wool in ~100 mL vinegar, simmer gently, ventilated, 5–10 min. Pour off the liquid, leaving the wool; cool.
3. Add 3% peroxide a few drops at a time. Brownish red means Fe(II) has gone to Fe(III).
4. **Jar 1:** ~50 mL tea. Reference.
5. **Jar 2:** ~50 mL tea + ~50 mL iron(III) solution. It should go dark grey-black: iron(III) bound by tea polyphenols.
6. **Jar 3:** ~50 mL tea, dissolve ~half a vitamin C tablet, then ~50 mL iron solution. Compare with Jar 2.
7. **Jar 4, acid control:** ~50 mL tea + plain vinegar, no iron. Shows what acid alone does to tea color.
8. **Jar 5:** iron(III) solution alone.
9. Record every color. Optionally add vitamin C to Jar 2 after it turns black and see whether it lightens.

**What it means.** In Jar 2 the polyphenols grab Fe(III) and the complex is black. If Jar 3 stays lighter, the vitamin C kept that complex from forming. Color alone can't tell you how: vitamin C is a reducing agent that can turn Fe(III) back to Fe(II), and it can also bind iron. The lesson that carries over is the general one: a ligand holding a metal can lose it when something else competes for the metal or changes it. Same shape as tetracycline and calcium; different molecules.

Lemon or vinegar lightening plain tea is mostly a pH effect on the pigments, not chelation. That's why Jar 4 is there.

## Safety

- Kitchen materials only, plus vitamin C and steel wool. Goggles for simmering and peroxide.
- Hot vinegar fumes: gentle simmer, ventilation. 3% peroxide irritates eyes.
- Don't swallow any tablet for this lab; keep tablets away from kids and pets.
- **Do not culture bacteria at home.** A plate or broth grows whatever lands on it, pathogens included.
- **Do not open, crush, dissolve or experiment on real antibiotic pills, and don't use leftovers.** Old antibiotics go to a pharmacy take-back.
- No jar is a drink. Label them.
- Medicine note, out of character: I'm not a doctor. Which antibiotic, when, with or without food, is for a licensed clinician or pharmacist. Nothing here suggests starting, stopping or changing any treatment.

## Cleanup

Black solutions are iron and tea: flush with plenty of water. Wipe stains promptly. Dry steel wool goes in the trash.

## Where the field goes

Every drug here hits something the bug needs, and bugs answer: β-lactamases cut the ring, enterococci swap the wall peptide's end, pumps throw drugs out, ribosomes get methylated. One different idea came from my late work with colleagues at Altermune. Kristian SA et al., "Retargeting pre-existing human antibodies to a bacterial pathogen with an alpha-Gal conjugated aptamer," *J Mol Med* 93(6):619–631 (2015), describes an alphamer: a DNA aptamer with the α-Gal sugar on one end. The aptamer end grabs group A *Streptococcus*, the α-Gal end recruits anti-Gal antibodies people already carry, and the immune system does the killing. Fair labeling: the paper calls itself a first in vitro proof of concept and says animal infection models still need testing.

## Answers

**A1.** β-lactam: four-membered ring with N and C=O. Thiazolidine: five-membered ring with S, gem-dimethyl carbon and COOH. Side chain: Ph-CH2-CO-NH-.

**A2.** Ordinary amide: planar N, strong resonance, lazy carbonyl. β-lactam: ~90° angles, locked bent, pyramidal N, twisted longer C-N, poor lone-pair overlap, weak resonance, reactive carbonyl; opening also releases strain.

**A3.** (a) Ser-OH → C(=O); C=O π → O; O electrons back, C-N breaks, N takes the pair. Product: opened drug ester-linked to Ser. (b) Same acylation; H2O → acyl carbonyl; Ser-O leaves; penicilloic acid + free enzyme.

**A4.** D-Ala-D-Ala: amide NH link, five H-bonds to vancomycin. D-Ala-D-Lac: ester O replaces NH; one H-bond lost, lone-pair repulsion added; ~1000-fold weaker binding.

**A5.** Both: NH2 para on benzene. PABA ends in COOH, sulfanilamide in SO2NH2. Close enough that DHPS takes the drug instead of PABA.

**A6.** ΔΔG = RT ln 1000. RT = 1.987e-3 × 310 = 0.6160 kcal/mol. ln 1000 = 6.908. ΔΔG = **4.26 kcal/mol**, about 4.3. ("About 4.2" fits ~300 K, where it is 4.12.)

## Sources

Checked by web fetch this run unless marked.

1. NobelPrize.org, Physiology or Medicine 1945 (Fleming, Chain, Florey). https://www.nobelprize.org/prizes/medicine/1945/summary/
2. Wikipedia, "Penam" (strain, amide resonance, pyramidal N, twisted C-N). https://en.wikipedia.org/wiki/Penam
3. Ma H et al., "Antibiotic Mechanisms and Resistance," *Antibiotics* 2026, 15:351. https://pmc.ncbi.nlm.nih.gov/articles/PMC13113030/
4. Stogios PJ, Savchenko A, *Protein Sci* 2020, 29:654–669 (1,000-fold drop, loss of one H-bond). https://pmc.ncbi.nlm.nih.gov/articles/PMC7020976/
5. Peczuh Research Group, UConn, "Resistance: How VanA Strains Get Away With It" (2015): five H-bonds; lost H-bond plus lone-pair repulsion. https://mark-peczuh.scholar.uconn.edu/2015/08/23/resista
6. Walsh CT, *Science* 1993, 261:308–309. Record only (PubMed 8392747); text not loaded, nothing quoted. https://pubmed.ncbi.nlm.nih.gov/8392747/
7. Carter HE et al., *Int J Mol Sci* 2023, 24:2879 (water–metal ion bridge). https://www.mdpi.com/1422-0067/24/3/2879
8. MedlinePlus, "Tetracycline" (avoid dairy; separate from calcium, magnesium, zinc, iron). https://medlineplus.gov/druginfo/meds/a682098.html
9. "TEA TIME: make your own black ink." http://www.geocities.ws/mrsdelbar/tea-time.htm
10. "Tannin in tea – Chemistry with Cabbage" (vitamin C first prevents the black). https://lorellywilson.co.uk/tannin-in-tea/
11. Naumovski N, Mellor D, The Conversation, 2018 (lemon lightens tea by acidity). https://theconversation.com/ive-always-wondered-why-does-lemon-juice-lighten-the-colour-of-tea-91324
12. Kristian SA et al., *J Mol Med* 2015, 93:619–631. Shelf: /workspace/mullis-seed/sources/kristian_2015_jmolmed_PMC4469262.txt

Not verified: whether vitamin C added after the black forms will lighten it (step 9 is an open observation), and how much of vitamin C's effect is reduction vs. binding.
