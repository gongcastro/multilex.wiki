The `ml_vocabulary` functions allows to extract vocabulary sizes for individual responses to any of the questionnaires:

```
ml_vocabulary()
```

Vocabulary sizes are, by default, computed in two different scales:

* **Counts** (default): sum of the total number of items the child was reported to know.
* **Proportion**: proportion of the items the child was reported to known, from the total of items that were presented.

By default, four modalities of vocabulary size are computed:

* **Total**: total number of item the child was reported to know, summing both languages together.
* **L1**: number of items the child was reported to know in their dominant language (e.g., Catalan words for a child whose language of most exposure is Catalan)
* **L2**: number of items the child was reported to know in their non-dominant language (e.g., Spanish words for a child whose language of most exposure is Catalan)
* **Conceptual**: number of concepts the child know at least one item for (regadless of the language the item belongs to).
* **TE**: number of translation equivalents the child knows (how many concepts the child know one item in each language for).

Vocabulary sizes are also computed in two types:

* **Comprehension**: number of items the child understands
* **Production**: number of items the child says

This is what the default output looks like:

```
library(multilex)
library(dplyr)

ml_vocabulary()

# A tibble: 1,308 x 9
   id       time   age type   vocab_count_tot~ vocab_count_domi~ vocab_count_domi~ vocab_count_con~ vocab_count_te
   <chr>   <dbl> <dbl> <chr>             <int>             <int>             <int>            <int>          <int>
 1 bilexi~     1  32.8 produ~             1394               752               642              438            264
 2 bilexi~     1  32.8 under~             1842              1020               822              553            378
 3 bilexi~     1  31.4 produ~              424               184               240              332             92
 4 bilexi~     1  31.4 under~             1218               604               614              673            542
 5 bilexi~     1  30.5 produ~              278               162               116              190             88
 6 bilexi~     1  30.5 under~             1205               613               592              665            537
 7 bilexi~     1  33.0 produ~              525                22               503              502             21
 8 bilexi~     1  33.0 under~             1207               532               675              693            511
 9 bilexi~     1  37.5 produ~              277               106               171              190             87
10 bilexi~     1  37.5 under~             1247               618               629              679            565
# ... with 1,298 more rows

ml_vocabulary() %>% glimpse()
Rows: 1,308
Columns: 9
$ id                       <chr> "bilexicon_022", "bilexicon_022", "bilexicon_026", "bilexicon_026", "bilexic...
$ time                     <dbl> 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 2, 2, 1, 1, 1, 1, 1, 1, 2, 2, 2, 2, 1, 1, 1, 1...
$ age                      <dbl> 32.79023, 32.79023, 31.41568, 31.41568, 30.48680, 30.48680, 32.96499, 32.964...
$ type                     <chr> "produces", "understands", "produces", "understands", "produces", "understan...
$ vocab_count_total        <int> 1394, 1842, 424, 1218, 278, 1205, 525, 1207, 277, 1247, 563, 670, 71, 267, 1...
$ vocab_count_dominance_l2 <int> 752, 1020, 184, 604, 162, 613, 22, 532, 106, 618, 252, 338, 31, 134, 5, 106,...
$ vocab_count_dominance_l1 <int> 642, 822, 240, 614, 116, 592, 503, 675, 171, 629, 311, 332, 40, 133, 6, 261,...
$ vocab_count_conceptual   <int> 438, 553, 332, 673, 190, 665, 502, 693, 190, 679, 341, 361, 58, 172, 9, 265,...
$ vocab_count_te           <int> 264, 378, 92, 542, 88, 537, 21, 511, 87, 565, 219, 306, 13, 93, 2, 101, 0, 9...
```