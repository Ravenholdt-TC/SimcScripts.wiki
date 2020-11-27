# General Settings

Combinator gear YAML files support the following base options.

Required:

- `combinatorSlots` (Array of Strings): These are custom slot names used by Combinator, not simc. This array decides what we sim.

Optional:

- `combinatorExtension` (String): If set, this string is added to the output file after Combinator.\
  E.g.: `combinatorExtension: Legendaries` can generate a report called `Combinator-Legendaries_PR_Rogue_Subtlety`.
- `combinatorVariation` (String): If set, this string is added to the output file as a Variation.\
  E.g.: `combinatorVariation: Legendaries` can generate a report called `Combinator_PR_Rogue_Subtlety_Legendaries`.

# Slot Specification

TBD