The `ml_vocabulary` functions allows to extract vocabulary sizes for individual responses to any of the questionnaires:

```
ml_vocabulary()
```

Vocabulary sizes are, by default, computed in two different scales:

* **Counts**: sum of the total number of items the child was reported to know.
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