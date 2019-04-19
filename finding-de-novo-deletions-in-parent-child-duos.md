## duo-del
`slivar duo-del` finds **structural deletions** in parent-child duos using non-transmission of alleles.
For example, given genotypes of `1/1` for the parent and `0/0` for the child,
we can infer that the child must have lost this portion of DNA relative to the parent (a deletion).

In reality, this is **most likely a genotyping error**, but we can filter by:
* using only high-quality variants 
* removing problematic regions (LCRs, self-chains)
* require consecutive signals like this to infer lost regions
* removing apparent candidates interspersed with heterozygote calls in the child. 

## Usage

```
slivar duo-del \
   --ped $ped \
   --exclude selfchain.bed \
    $vcf > deletions.bed
```
Here `deletions.bed` should contain few, high-quality candidates, often only 1 candidate per 20 families in high-quality exomes.

The use of an exclude file like `selfchain.bed` is **strongly recommended**. 
One can be made (for hg38) with:
```
(wget -O - http://hgdownload.cse.ucsc.edu/goldenpath/hg19/database/chainSelf.txt.gz \
      | zcat - \
      | awk 'BEGIN{FS=OFS="\t"} $13 > 90 { print $3,$5,$6; print $7,$10,$11 }' \
      | sed -e 's/^chr//' ;
 wget -O - https://github.com/lh3/varcmp/raw/master/scripts/LCR-hs37d5.bed.gz \
      | zcat - ) \
      | sort -k1,1 -k2,2n -k3,3n | bedtools merge > selfchain-LCR.hg19.bed
```
and for hg19 with:
```
(wget -O - http://hgdownload.cse.ucsc.edu/goldenpath/hg38/database/chainSelf.txt.gz \
      | zcat - \
      | awk 'BEGIN{FS=OFS="\t"} $13 > 90 { print $3,$5,$6; print $7,$10,$11 }';
 wget -O - https://github.com/lh3/varcmp/blob/master/scripts/LCR-hs38.bed.gz \
      | zcat - ) \
      | sed -e 's/^chr//' \
      | sort -k1,1 -k2,2n -k3,3n | bedtools merge > selfchain-LCR.hg38.bed
```

note that this is has the effect of looking for loss-of-heterozygosity, but the parent-child (lack of) transmission information gives more power than simply looking for LOH.
