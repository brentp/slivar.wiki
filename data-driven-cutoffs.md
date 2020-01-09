`slivar ddc` is used to find which cutoffs can be used to filter a VCF.
It allows looking at individual FILTER fields and at INFO and FORMAT fields.
It uses transmitted variants and mendelian violations in trios as a proxy for
true and false positives: a *good* filter will retain most transmitted variants
and remove many violations.

The give below shows usage:

![](http://home.chpc.utah.edu/~u6000771/slivar-better.gif)