# using slivar for rare disease research

## compound heterozygotes

`slivar` provides machinery for finding compound heterozygotes in trios using **phase-by-inheritance**. It also reports variant-pairs where 1 side is a de novo. It assumes the input has already been filtered to high-quality variants. The steps are:
1. use slivar to filter to rare heterozygous (or denovo) variants
1. pipe to an effect annotator like bcftools csq, VEP, or snpEff
1. pipe to `slivar compound-hets` which uses the annotation from VEP to group variants by gene.


The output is a VCF of only comp-het variants with an extra INFO field of e.g.
```
slivar_comphet=$sample/$gene/$uniqid/$chrom/$pos/$ref/$alt 
```
which indicates that the current variant is compound-heterozygous in `$sample`, ` with the variant at `$chrom:$pos` in `$gene`. 

Even with a less stringent frequency filter of `< 0.005` and no filter on variant function (e.g. allowing synonymous). This can reduce the number of candidate pairs of variants down to about 1 dozen in a standard trio.
The `$uniqid` is an integer that uniquely identifies a variant-pair in a sample.

## Full analysis for trios with unaffected parents

The following commands encapsulate the current best-practices for finding denovos, x-linked denovos, recessives for X and autosome (including compound hets). For exomes, **these 2 commands will often result in <20 variants per trio without even considering the variant effect (missense/synonymous/etc)**. And a majority of those variants are pairs of a compound-het so the number of unique genes is often under < 10.
The commands use the javascript functions in a file named [my.js](https://raw.githubusercontent.com/brentp/slivar/master/js/my.js) those are easily modified to allow more/less stringency or different logic.

```
## set these variables
vcf=path/to/vcf
ped=path/to/ped
fasta=/path/to/fasta
gff=Homo_sapiens.GRCh37.82.gff.gz # ftp://ftp.ensembl.org/pub/grch37/release-84/gff3/homo_sapiens/
name=mycohort
## end variables
bcftools norm -m- -f $fasta -w 10000 $vcf -O u \ # decompose and normalize if needed.
 | slivar expr --vcf /dev/stdin --ped $ped \
     --pass-only \
    --js my.js \
    -g gnomad.hg37.zip \
    --trio "denovo:denovo(kid, mom, dad) && hqrv(variant, INFO, 0.001)" \
    --trio "x_denovo:x_denovo(kid, mom, dad) && hqrv(variant, INFO, 0.01) && (variant.CHROM == 'X' || variant.CHROM == 'chrX')" \
    --trio "recessive:recessive(kid, mom, dad) && hqrv(variant, INFO, 0.01)" \
    --trio "x_recessive:x_recessive(kid, mom, dad) && hqrv(variant, INFO, 0.01) && (variant.CHROM == 'X' || variant.CHROM == 'chrX')" \
     | bcftools csq -s - --ncsq 40 -g $gff -l -f $fasta - -o vcfs/$name.vcf

# find compound hets, including where 1 end is a denovo
bcftools norm -m- -f $fasta -w 10000 $vcf -O u \ # decompose and normalize if needed.
 | slivar expr --vcf /dev/stdin --ped $ped \
    --js my.js \
     -g gnomad.hg37.zip \
     --pass-only \
     --trio "lenient_denovo:denovo(kid, mom, dad) && hqrv(variant, INFO, 0.005)" \
     --trio "lenient_ar:lenient_ar(kid, mom, dad) && hqrv(variant, INFO, 0.01) && INFO.gnomad_nhomalt_controls < 4" \
      | bcftools csq -s - --ncsq 40 -g $gff -l -f $fasta - -O u \
      | slivar compound-hets -s lenient_denovo -s lenient_ar -p $ped > vcfs/$name.comp-hets.vcf
```
Note that for multi-sample VCFS, `-s` arguments to `compound-hets` make sure that only the trio(s) that passed the filters in the upstream `slivar` command are used to compose the 2 ends of a compound heterozgyote.

The [TSV command](https://github.com/brentp/slivar/wiki/tsv:-creating-a-spreadsheet-from-a-filtered-VCF)  can be used to get these filtered VCFs into spreadsheets for final evaluation. See it's [wiki page](https://github.com/brentp/slivar/wiki/tsv:-creating-a-spreadsheet-from-a-filtered-VCF) for more detail