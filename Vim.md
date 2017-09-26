### Normal
* `gf` - _goto file_ 
* `ciw` - change current word

### Insert

* `<C-h>` - delete back one character (backspace)
* `<C-w>` - delete back one word
* `<C-u>` - delete back to start of line

* `<C-i>` - insert a tab
* `<C-j>` - begin new line
* `<C-m>` - enter
* `<C-r> register` - insert the content of the `register` [[register|VimRegiters.md]] (`:help i_CTRL-R`)

* `<C-t>` - insert one indent at the start of the current line
* `<C-d>` - delete one indent at the start of the current line


### Visual

HTML tags selection:
* `vat` - _**a** **t**ag block_
* `vit` - _**i**nner **t**ag block_
* `"*y` - copy selection to system clipboard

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

### Command
* `:sort` - sort lines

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
* `:ln[ext]` - next location list item
* `:pn[ext]` - previous location list item

#### Quickfix
* `:cope[n]` - open
* `:ccl[ose]` - close
* `:cn[ext]` - next quickfix file
* `:cp[revious]` - previous quickfix file

### Utils
* `ga`/`:as[cii]` – get ASCII code of character under the cursor