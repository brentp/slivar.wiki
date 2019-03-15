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
+ uses [function.js](https://github.com/brentp/slivar/blob/master/js/functions.js) to define `trio_denovo`.
+ pipes to `bcftools csq` for annotation with e.g. `missense`, `stop_gained`, etc.

This command results in **~4-8 high-quality candidate variants** per trio exome and **takes ~30 seconds** to run (faster on a fast disk).
