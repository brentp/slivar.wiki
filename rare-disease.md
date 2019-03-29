# using slivar for rare disease research

## denovo

for *de novo* variants, this command:

```
slivar expr \
    --ped $ped \
    --vcf $vcf \
    --pass-only \
    --js functions.js \
    --info 'variant.FILTER == "PASS" && (!variant.is_multiallelic) && INFO.gnomad_popmax_af < 0.001' \
    --trio 'DN:trio_denovo(kid, dad, mom) && !("gnomad_popmax_af_controls_filter" in INFO)' \
    -g ./gnomad.hg37.zip \
    -g ./spliceai.hg37.zip \
  | bcftools csq -f $ref37 -g $gff -l -
```

works quite well. Note that it:

+ annotates with the gnomad and spliceai files (via -g) linked [here](https://github.com/brentp/slivar/releases/tag/v0.0.6) and then uses the gnomad allele frequency for filtering.
+ filters out variants that are PASS in the query VCF, but non-PASS in gnomad. This turns out to be quite a good filter.
+ uses [function.js](https://github.com/brentp/slivar/blob/master/js/slivar-functions.js) to define `trio_denovo`.
+ pipes to `bcftools csq` for annotation with e.g. `missense`, `stop_gained`, etc.

This command results in **~3-6 high-quality candidate variants** per trio exome and **takes ~30 seconds** to run (faster on a fast disk).

## compound heterozygotes

`slivar` provides some machinery for finding compound heterozygotes in trios using **phase-by-inheritance**. It also reports variant-pairs where 1 side is a de novo. It assumes the input has already been filtered to high-quality variants. The steps are:
1. use slivar to filter to rare heterozygous (or denovo) variants
1. pipe to an effect annotator like bcftools csq, VEP, or snpEff
1. pipe to `slivar compound-hets`

for example:
```Bash
slivar expr \
    --ped $ped \
    --vcf $vcf \
    --pass-only \
    --js functions.js \
    --info 'INFO.MQ > 40 && variant.FILTER == "PASS" && (!variant.is_multiallelic) && INFO.gnomad_popmax_af < 0.005' \
    --trio 'recessive:trio_hets(kid, dad, mom) && !("gnomad_popmax_af_controls_filter" in INFO)' \ 
    -g ./gnomad.hg37.zip \ 
  # annotate with bcftools. this can also be VEP or snpEff
  | bcftools csq -f $ref37 -g $gff -l - \
  # tell slivar that the gene info is in the 2nd column of the BCSQ INFO field
  |  ./src/slivar compound-hets -p $ped -f BCSQ -i 2  \
  > comphets.vcf
```

here, `trio_hets` defined in `functions.js` finds variants that are heterozygous in the kid and 1 (and only 1) parent. The result is annotated using `bcftools` and then sent to `slivar compound-hets`. 

The `-f BCSQ` argument tells `slivar` that the effect is in the `BCSQ` field in the INFO column of the VCF (this will be, for example `CSQ` on a VEP annotated VCF). 
The `-i 2` argument tells `slivar` that the 2nd (| delimited) column in the BCSQ record contains the gene name used for grouping. 
`slivar` then finds pairs of variants that are both het in the kid and het opposite parents so that we know they came from opposite haplotypes (this is `phase-by-inheritance`). 

The output is a VCF of only comp-het variants with an extra INFO field of e.g.
```
slivar_comphet=16/1250304/CGAG/C/$gene/$sample
```
which indicates that the current variant is compound-heterozygous in `$sample` with the variant at `16:1250304` in `$gene`. 

Even with a less stringent frequency filter of `< 0.005` and no filter on variant function (e.g. allowing synonymous). This can reduce the number of candidate pairs of variants down to about 1 dozen in a standard trio.


## Full analysis for trios with unaffected parents

With a `my.js` file containing:
```javascript
// hi quality variants
function hq(kid, mom, dad) {
    return kid.DP > 7 && mom.DP > 7 && dad.DP > 7 \
         && mom.GQ > 10 && dad.GQ > 10 && kid.GQ > 10 \
         && !('gnomad_popmax_af_filter' in INFO) && variant.FILTER == 'PASS' \
         && (!variant.is_multiallelic)
}
```

we can find single-variant denovos, x-linked denovos, recessives for X and autosome with:
```
slivar expr --vcf $bcf --ped $ped \
     --pass-only \
    --js my.js \
    -g gnomad.hg37.zip \
     --trio "denovo:hq(kid, mom, dad) && mom.alts == 0 && dad.alts == 0 && kid.alts == 1 && kid.AB > 0.25 && kid.AB < 0.75 && INFO.gnomad_popmax_af_controls < 0.001 && ((mom.AD[1] + dad.AD[1])  
< 2)" \
   --trio "x_denovo:hq(kid, mom, dad) && kid.sex == 'male' && mom.alts == 0 && dad.alts == 0 && kid.alts >= 1 && kid.AB > 0.3 && INFO.gnomad_popmax_af_controls < 0.01 && ((mom.AD[1] + dad.AD[1]]
) < 2)" \
     --trio "recessive:hq(kid, mom, dad) && mom.alts == 1 && dad.alts == 1 && kid.alts == 2 && INFO.gnomad_popmax_af_controls < 0.01" \
     --trio "x_recessive:hq(kid, mom, dad) && mom.alts == 1 && dad.alts == 0 && kid.alts >= 1 && variant.CHROM == 'X' && INFO.gnomad_popmax_af < 0.01 && kid.sex == 'male' && mom.AB > 0.2 && momm
.AB < 0.8 && kid.AB > 0.3" \
    -o vcfs/$sample.bcf
```

and we can then find compound-heterozygotes with:

```
slivar expr --vcf $bcf --ped $ped \
    --js my.js \
     -g gnomad.hg37.zip \
     --pass-only \
     --trio "lenient_denovo:hq(kid, mom, dad) && mom.alts == 0 && dad.alts == 0 && kid.alts == 1 && kid.AB > 0.25 && kid.AB < 0.75 && INFO.gnomad_popmax_af_controls < 0.01 && ((mom.AD[1] + dad..
AD[1]) < 2)" \
     --trio "lenient_ar:hq(kid, mom, dad) && (mom.alts == 1 || dad.alts == 1) && kid.alts >= 1 && mom.alts != -1 && dad.alts != -1 &&  (kid.AB > 0.25 && kid.AB < 0.75) && INFO.gnomad_popmax_af__
controls < 0.005" \
      | bcftools csq -s - --ncsq 40 -g $gff -l -f $fasta - -O u \
      | slivar compound-hets -p $ped > vcfs/$sample.ch.vcf
```

