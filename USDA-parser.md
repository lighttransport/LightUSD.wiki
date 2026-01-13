# newline between Property metadata begin('(')

OpenUSD does not allow newline before Property metadata begin('('), but currently tinyusdz parser accepts it.

We think USD ASCII parser should allow newline, since Prim metadata allows newline before metadata begin.

here is the failure case in OpenUSD, but the success in TinyUSDZ

```
#usda 1.0

def "bora" {
        rel material:binding = None
        (
            bindMaterialAs = "weakerThanDescendants"
        )
}

```