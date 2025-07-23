# Detection rules

## A general introduction

Protoclusters in antiSMASH are found using a rule based method. These rules define patterns which are required within co-located genes.

Rules are defined with a domain-specific language, for which the full grammar is described [here](https://github.com/antismash/antismash/blob/master/antismash/common/hmm_rule_parser/rule_parser.py).

Current rules are found [here](https://github.com/antismash/antismash/blob/master/antismash/detection/hmm_detection/cluster_rules), though if using a variant of antiSMASH they will found in the repository of that variant.

A reasonably complicated rule is the `transAT-PKS` rule, which is shown here:

```
RULE transAT-PKS
    CATEGORY PKS
    DESCRIPTION Trans-AT polyketide
    EXAMPLE NCBI CP006259.1 382565-499230 kirromycin
    EXAMPLE NCBI CP001511.1 5000-30000 toblerol
    CUTOFF 20
    NEIGHBOURHOOD 20
    CONDITIONS cds(PKS_AT and not ANY_KS)
               and (
                cds(ATd and ANY_KS)
                # handle CP001511 5k-30k as per https://doi.org/10.1002/ange.201709056
                or cds(tra_KS and PP-binding)
               )
    EXTENDERS cds(ANY_KS and not PKS_AT)
```

Not all of these sections are required in a rule, and there are more sections available. Included are the description and example genomes, which is important when creating and/or modifying rules as it provides a good test set. It also includes comments to help understand why a particular section exists.

The `CONDITIONS` field is the critical portion of the rule. For details on the construction of these conditions, see [here](#detection-rule-conditions). These defines the conditions under which a protocluster can be formed, described in terms of HMM profiles (for full genes or domains within genes) or dynamic, code-based detection specific kinds of patterns that cannot be captured by HMM profiles. This example, specifically, requires that a CDS/gene exists that has within it a `PKS_AT` and no `ANY_KS` (which is an alias, defined earlier in the file, for a variety of possibilities). It also requires that one of the two conditions separated by an `or` is present within the cutoff distance.

The `CUTOFF` field is the maximal range (in kilobases) that the algorithm will search up- and down-stream of a CDS/gene that satisfies at least one of the conditions specified. If all other portions of the `CONDITIONS` field can be satisfied by genes within that cutoff, a protocluster will be formed.

The `NEIGHBOURHOOD` field is used to provide genomic context for the protocluster, as often there are genes nearby that don't match the rule profiles themselves (e.g. tailoring enzymes).

The `EXTENDERS` field is similar to the `CONDITIONS` field and is used to extend the borders of the cluster core in cases where the extension conditions are less strict than the initial conditions for forming the cluster.

## Creating new rules

The first step in creating a rule is finding the components of the new cluster type that will form the `CONDITIONS`. After these components are identified, they will need to have a mechanism of detection. For this there's two methods; HMM profiles or dynamic, code-based profiles.

### Creating and using a HMM profile

HMM profiles are built from a selection of sequences. The process to select sequences won't be covered here, but be careful to avoid overfitting. The building of a profile itself is covered in the [HMMer User's Guide](http://eddylab.org/software/hmmer/Userguide.pdf) and requires the installation of the HMMer toolset. The simplified instructions are to use the command `hmmbuild <hmmfile> <input_sequence_file>`. For compatibility with the other profiles used in detection, ensure that the resulting profile format is the same. For antiSMASH's current state, this format is `HMMER3/f`. Converting the format can be done with `hmmconvert --outfmt 3/f <hmmfile>`, replacing the version with whichever format is required. The format of an HMM file is included in the first line of the file.

Once the profile is created, place the resulting file in the detection module's data directory, the current location for antiSMASH is [antismash/detection/hmm_detection/data](https://github.com/antismash/antismash/tree/master/antismash/detection/hmm_detection/data). Within that same directory is a file name `hmmdetails.txt`. This file contains a tab-separated line for each HMM profile, in the format `<name> <description> <cutoff> <filename>`. The profile name is the same as given in the `NAME` field within the HMM file and will be the name used within a rule's definition to refer to that HMM profile. The appropriate cutoff is given as an integer and, if not already determined, should ideally minimise false positives and maximise true positives.

### Creating dynamic profiles

Dynamic profiles are defined in python code. These current location of these profiles in antiSMASH, including some existing profiles to use as examples, is [antismash/detection/hmm_detection/dynamic_profiles](https://github.com/antismash/antismash/tree/master/antismash/detection/hmm_detection/dynamic_profiles), with one file per profile. The profiles must subclass `antismash.common.hmm_rule_parser.structures.DynamicProfile` and be assigned to a variable `profile` within that file. Once those conditions are satisfied, a dynamic profile is automatically included and will be available for use in a rule's definition.

### Finishing the rule

A rule can be created by adding your new rule text (following the specified grammar mentioned earlier) to one of the rule files. Depending on runtime configuration, not all rule files are used in an antiSMASH run, e.g. the "loose" ruleset is not enabled by default.

Once the rule has been added, running antiSMASH will automatically use that rule if the relevant file is included (e.g. `--hmmdetection-strictness` is set to `loose` to include rules defined in the `loose.txt` within the rules directory.

If any profiles are mentioned within the rules that are not defined in either the `hmmdetails.txt` file or as a dynamic profile, an error will be raised before analysis begins.

If a custom colouring is desired for the new rule type in the HTML output, update [the CSS skeleton](https://github.com/antismash/antismash/blob/master/antismash/outputs/html/css/secmet.scss). To reuse an existing rule's colouring, using "some-new-type" as an example rule name that you wish to have use the same style as "existing-type", add the following to that file:
```CSS
.some-new-type {
    @include existing-type;
}
```

Alternatively, if you want to add completely new colouring, instead add the following to that same file (using the same example name as above):

```CSS
.some-new-type {
    @include secmet(foreground, background, highlight);
}
```

Replace `foreground`, `background`, and `highlight` with any valid CSS colour definitions, e.g. a blue colour could be `blue`, `#0000FF`, or `rgb(0, 0, 255)`.

## Last steps

Test the rule against the known cases and against a few full genomes to ensure that the rule finds the known clusters and has minimal amounts of false positives.


***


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

### `repeatable`
This condition is a variant of `minimum`, where it allows for the quantity to be made up of repeated profiles.
For example, `repeatable(3, [A, B, C])` would be satisfied by one each of `A`, `B`, and `C`, as well as two `A` and one `B`.

NOTE: as with the `minimum` condition, `repeatable` cannot currently be used within a `cds` condition.