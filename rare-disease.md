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

### Human-readable output

In order to get these VCFs into a spreadsheet format that a clinician might use, one can use the `slivar tsv` subcommand.
This command can also use the gene annotations from VEP or bcftools and add other annotations using the gene name. For example, we can create a gene -> pLI lookup with this command:
```
wget -qO - https://storage.googleapis.com/gnomad-public/release/2.1.1/constraint/gnomad.v2.1.1.lof_metrics.by_gene.txt.bgz | zcat \
       | cut -f 1,21,24 | tail -n+2 | awk '{ printf("%s\tpLI=%.3g;oe_lof=%.5g\n", $1, $2, $3)}' > pli.lookup
```
The `slivar tsv` command allows specifying many of these gene -> value lookups. For example, it's often useful to have the gene description:
```
wget -qO - ftp://ftp.ncbi.nlm.nih.gov/pub/clinvar/gene_condition_source_id | cut -f 2,5 | grep -v ^$'\t' > clinvar_gene_desc.txt
```


```
slivar tsv \
  -s denovo \ # indicate which INFO fields were added in previous slivar commands
  -s x_denovo \ 
  -s recessive \
  -s x_recessive \
  # any info fields to add
  -i gnomad_popmax_af -i gnomad_popmax_af_filter -i gnomad_nhomalt \
  # or CSQ if VEP was used
  -c BCSQ \ 
  # this will lookup the pLI and description using the gene and add a column for each
  -g pli.lookup \
  -g clinvar_gene_desc.txt \
  -p $ped \
  vcfs/$name.vcf > $name-variants.tsv
   
# repeat for compound-hets VCF
slivar tsv \
  -s slivar_comphet \
  -i gnomad_popmax_af -i gnomad_popmax_af_filter -i gnomad_nhomalt \
  -c BCSQ \
  -g pli.lookup \
  -g clinvar_gene_desc.txt \
  -p $ped \
  vcfs/$name.comp-hets.vcf > $name-compound-hets.tsv
```

these 2 files will contain the same columns so they can be concatenated as needed.
