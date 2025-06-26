# Detection rule conditions

This page details the elements of a rule's `CONDITIONS` and `EXTENDERS` sections. For details on rule construction as a whole, see [here](creating-a-detection-rule).

The `CONDITIONS` and `EXTENDERS` blocks are formed of one or more individual conditions, each of which requires at least one profile identifier.

Throughout this page, CDS refers to the coding sequence of a gene. In fungi some genes can have splice variants, in which case the translations can vary and the individual coding sequences are important.

There are a number of different types of keywords/functions available that can help create reasonably complex rules.

Every `CONDITIONS` block requires at least one condition, using at least one profile identifier. The very simplest condition is a single profile identifier. For example, `CONDITIONS AMP-binding` is a single condition where a CDS must be present that contains a hit for the `AMP-binding` profile.

By default, all conditions within a block use all CDS features located within the `CUTOFF` distance both up- and downstream of the current CDS.

## Operators
### `and` and `or`
For connecting multiple conditions, the `and` and `or` operators are available. These behave in the same way most programming languages work.
`A and B` requires both `A` and `B` to be present in one or more CDS features within `CUTOFF` distance of each other.
`A or B` requires either of the two.

Grouping conditions is possible by wrapping the conditions within parentheses, e.g. `A and (B or C)`. Multiple of these groups can be used in a single rule, e.g. `(A and B) or (C and D)`. They can be nested, e.g. `A and (B or (C and D))`. They can negated `A and not (B or C)`.

The `and` operator takes precedence over `or`. For example, `A or B and C` is the same as `A or (B and C)` and `A and B or C` is the same as `(A and B) or C`.

### `not`
The `not` unary operator is available when a particular condition must not be present for a cluster to be created, e.g. `A and not B`.
NOTE: a rule's `CONDITIONS` cannot be entirely negated, e.g. `not A` is invalid, along with `not

## Conditions
If not in the keywords below, all other conditions will be the identifier of a particular profile, with or without operators.

### `minscore`
This condition requires that the given profile has at least the given score, e.g. `minscore(250, A)` requires a hit with `A` with a score greater than or equal to `250`. This is useful for when a particularly good hit should be present to justify the creation of a somewhat ambiguous cluster type.

The given score cannot be lower than that specified in the profile's data. There is no upper limit to the score.

### `cds`
The `cds` condition is used when the conditions within must be within a single CDS feature instead of multiple.
For example, `cds(A and B) and C` requires that at least one CDS is present that has a hit for both `A` and `B`. `C` may be in that same CDS or it may be in other CDS features within the search area.

If multiple `cds` conditions are used for a rule, that does not require that each of the conditions must be satisfied by a different CDS feature. Conditions such as `cds(A and B) and cds(C and D)` will be satisfied by a single gene that has hits for all of `A`, `B`, `C`, and `D`.

This condition must contain at least two conditions to be meaningful. For example, `cds(A)` is identical to `A` and is not useful.

NOTE: all conditions within an `EXTENDERS` block are considered to be within a single `cds` condition.

### `minimum`
This condition is given a list of profile identifiers and a minimum quantity of those that must be present. For example, `minimum(2, [A, B, C])` would require that at least three of the listed profiles are present.

While all of the `minimum()` functionality can be replicated with simple conditions, e.g. `minimum(1, [A, B, C, D])` is equivalent to `A or B or C or D`. However, this becomes awkward very quickly. For example, the equivalent of `minimum(2, [A, B, C])` is much the lengthier `(A and B) or (A and C) or (B and C)`.

NOTE: the `minimum` condition cannot currently be used within a `cds` condition.