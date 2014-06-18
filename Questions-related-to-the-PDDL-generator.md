ltef.py generates a pddl domain description based on the reaction file. Usage information [here](https://github.com/vbatusov/ltef-chemistry/blob/master/python/README.md).

## Works well:
### Action names
based on RXN file name, characters not in `[a-zA-Z0-9_]` are discarded

E.g. `e2_antizaitsev`, `alkyne_hydrogenation_with_lindlars_catalyst`

### Action parameters
Parameters are typed. Types are either specific (e.g. `hydrogen`, `carbon`) or catch-all (`atom`). The latter usually requires a predicate to describe the atom.

`:parameters (?c_26 - carbon ?o_6 - oxygen ?h_24 - hydrogen ?k_7 - potassium ?tsonh3ih2orohbr_8 - atom ?c_21 - carbon)`

### Action effects
Positive and negative.

`:effect (and (not (bond ?o_6 ?k_7)) (bond ?o_6 ?h_24) (bond ?k_7 ?tsonh3ih2orohbr_8) (not (bond ?c_21 ?tsonh3ih2orohbr_8)) (not (bond ?c_21 ?c_26)) (doubleBond ?c_21 ?c_26) (not (bond ?c_26 ?h_24)))`

### Preconditions:
#### reagent molecular structure

#### inequalities between distinct action parameters of same type
I assume by looking at Andrea's files that pddl needs this

`:precondition (and (not (= ?c_21 ?c_26)) ...`

#### typed existential quantification of non-parameters

`... (exists (?h_4 - hydrogen ... ?c_13 - carbon ...) ...`

#### inequalities under the existentials
All inequalities between atom names of same type, including action parameters, excluding inequalities already specified at the top level.

`...(exists ...) (and (not (= ?h_11 ?h_16)) (not (= ?c_5 ?c_9)) (not (= ?h_11 ?h_2)) (not (= ?h_12 ?h_2)) ...`

#### disjunctions for many-valued R-groups

`... (or (alkyl ?r2_2) (hydrogen ?r2_2)) ...`

#### disjunctions for RXN list atoms
`[H,C]` ->  `... (or (hydrogen ?hmethyl_5) (methyl ?hmethyl_5)) ...`

#### predicates for atoms where necessary
I.e., if atom type is not known for sure or not known at all

#### arbitrary catalysts

## Helpful notes
* All atom names are made of a descriptive string followed by "_" and the atom's mapping number.
* PDDL atom names for R-groups begin with "r", e.g. `?r1_2`. PDDL atoms for non-R pseudoatoms are named by their type, e.g. `?methyl_5`. PDDL atom names for list atoms are formed by a concatenation of all involved atom names, e.g. `[H,C]` yields `?hmethyl_5`.

## Problems
* **Nomenclature of predicates** and types is incomplete in the program. Data needs to be gathered from all reactions.
* **Collisions between types and predicates**. Example: hydrogen. Andrea never uses `hydrogen` as a PDDL predicate, only as a type. But this makes it impossible to have expressions like `(or (hydrogen ?a1) (alkyl ?a1))`.
* ~~Catalysts do not have atom mapping numbers. This leads to PDDL atom name collisions (due to AAM==0 for all atoms). It is best to avoid reactions with multi-atom catalysts.~~ - [FIXED](https://github.com/vbatusov/ltef-chemistry/commit/4323e958f0015375342acb013629569fca36dc53)
* List atoms without square brackets (example: [e2_anti-zaitsev](https://github.com/vbatusov/ltef-chemistry/blob/master/reactions/corrected_chris/rxn_test/e2_anti-zaitsev.rxn), the atom `TsO-, NH3, I-, H2O, ROH, Br-`, compare to previously mentioned `[H,C]` from [amide_synthesis_from_carboxylic_acid](https://github.com/vbatusov/ltef-chemistry/blob/master/reactions/corrected_chris/rxn_test/amide_synthesis_from_carboxylic_acid.rxn)) are not handled. It is my strong opinion that there should be only one correct way of describing list atoms in RXN.
* No stereo, no charges, no isotopes.
* Generic multi-atom R-groups are not handled, mainly because so far I have not seen any. But MarvinSketch allows to define complex R-groups, so this may be an issue in the future.

## Solutions?
Please feel free to edit this page to suggest solutions, or, better yet, [open an issue](https://github.com/vbatusov/ltef-chemistry/issues?state=open).

## Future work
* All of the above deals with PDDL domain descriptions. We also need to generate problem instances.
