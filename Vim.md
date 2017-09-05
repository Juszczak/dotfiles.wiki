### Normal
* `gf` - _goto file_ 

### Visual

HTML tags selection:

* `vat` - _**a** **t**ag block_
* `vit` - _**i**nner **t**ag block_

Code selection:
* `vab` - **a** **b**lock with ()
* `vaB` - **a** **b**lock with {}
* `vib` - **i**nner **b**lock with ()
* `viB` - **i**nner **b**lock with {}

Strings: [**i**/**a**]
* `vi'` - select **i**nner `'string'` without `''`
* `va'` - select **a** `'string'` with `''`
* `vi"` - select **i**nner `"string"`
* `vi>`

### Fold [**z**]
* `zf` - create **f**old (motion/visual)
* `zF` - create **f**old (count)
* `zd` - **d**elete fold under the cursor
* `zD` - **d**elete fold under the cursor recursively
* `zE` - **e**liminate

### Special

#### Location
* `:lop[en]` - open
* `:lcl[ose]` - close

#### Quickfix
* `:cope[n]` - open
* `:ccl[ose]` - close

### Utils
* `ga`/`:as[cii]` – get ASCII code of character under the cursor