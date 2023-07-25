# TLDR


```
slivar expr \
    --info "INFO.gnomad_af < 0.05 && CSQs(INFO.CSQ, VCF.CSQ, ['SIFT']).some(function(csq) { return csq.CONSEQUENCE == 'missense' && csq.SIFT < 0.05 })"
    ...
```

# Using CSQ information in slivar

The consequence field in the VCF is an unstructured, "|"-delimited field that contains transcript specific information about a variant. Most commonly, it indicates the effect (consequence) of the variant on each transcript--such as `missense`, `stop_gain`, etc.

`slivar` contains javascript in [js/csq.js](https://github.com/brentp/slivar/blob/master/js/csq.js) to facilitate working with these. That code can be concatenated with `js/slivar-functions.js` or your own javascript to provide the following functionality.

Note that there will often be **multiple** CSQs for each variant. The user must pass `INFO.CSQ` (or `INFO.BCSQ` or `INFO.ANN`) and `VCF.CSQ` (or `VCF.BCSQ` ...) which contains the list of field-names present in the each consequence, to the `CSQs` function as follows:

```javascript
CSQs(INFO.CSQ, VCF.CSQ, [])
```
where numeric is an array of fields that should be converted from `String` to `Number`--this will likely include any allele-frequencies along with scores such as SIFT but can be empty if the user does not need to access any of the numeric fields.

`CSQs` returns an array of `CSQ` objects, as such, it's common to check of `some` of them meet a criteria. In javascript, we can do this as:

```javascript
my_csqs.some(check_fn)
```
where `check_fn` is a function that accepts a single CSQ object:
```javascript
function check_fn(csq) {
    return csq.CONSEQUENCE == 'missense' && csq.SIFT < 0.05
}
```

Or we can put it all into a single expression with an anonymouse function to send to slivar:

```
slivar expr \
    --info "INFO.gnomad_af < 0.05 && CSQs(INFO.CSQ, VCF.CSQ, ['SIFT']).some(function(csq) { return csq.CONSEQUENCE == 'missense' && csq.SIFT < 0.05 })"
    ...
```
