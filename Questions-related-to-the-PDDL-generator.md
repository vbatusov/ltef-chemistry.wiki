ltef.py generates a pddl domain description based on the reaction file. Usage information [here](https://github.com/vbatusov/ltef-chemistry/blob/master/python/README.md).

## Works well:
* action name (discards non-alphanumeric characters)
* properly typed action parameters
* positive and negative action effects
* (precond.) everything that involves reagent molecular structure
* (precond.) all inequalities between distinct action parameters of the same type (I assume by looking at Andrea's files that pddl needs this)
* (precond.) typed existential quantification of non-parameters
* (precond.) under the existentials, all inequalities between atom names of same type, including action parameters
* (precond.) disjunctions for many-valued R-groups
* (precond.) disjunctions for RXN list atoms (e.g. `[H,C]`)
* (precond.) predicates for atoms where necessary (i.e., if atom type is not known for sure or not known at all)
* (precond.) single-atom catalysts

## Helpful notes
* PDDL atom names for R-groups begin with "r", e.g. `?r12`. PDDL atoms for non-R pseudoatoms are called by their type + AAM number, e.g. `?methyl5`. PDDL atom names for list atoms are formed by a concatenation of all involved atom names + AAM number, e.g. `[H,C]` yields `?hmethyl5`.
* Nomenclature of predicates and types is incomplete in the program. Data needs to be gathered from all reactions.

## Problems
* Catalysts do not have atom mapping numbers. This leads to PDDL atom name collisions (due to AAM==0 for all atoms). It is best to avoid reactions with multi-atom catalysts.
* List atoms without square brackets (example: [e2_anti-zaitsev](https://github.com/vbatusov/ltef-chemistry/blob/master/reactions/corrected_chris/rxn_test/e2_anti-zaitsev.rxn), the atom `TsO-, NH3, I-, H2O, ROH, Br-`, compare to previously mentioned `[H,C]`) are not handled. It is my strong opinion that there should be only one correct way of describing list atoms in RXN.
* No stereo, no charges, no isotopes.
* Collisions between types and predicates. Example: hydrogen. Andrea never uses `hydrogen` as a PDDL predicate, only as a type. But this makes it impossible to have expressions like `(or (hydrogen ?a1) (alkyl ?a1))`.
* Generic multi-atom R-groups are not handled, mainly because so far I have not seen any. But MarvinSketch allows to define complex R-groups, so this may be an issue in the future.

## Solutions?
Please feel free to edit this page to suggest solutions.

## Future work
* All of the above deals with PDDL domain descriptions. We also need to generate problem instances.
