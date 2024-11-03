W.I.P

## Sublayers(LayerStack)

https://openusd.org/release/glossary.html#usdglossary-sublayers

Include(merge) external layers(USD files) into the root Stage.

Sublayer is evaluated in its appearance order. i.e, the first element in the 'subLayers' array is evaluated(included) firstly.

Sublayer's Stage(Layer) metadata is not loaded into the root Stage.

Can specify Layer Offsets in Sublayer.

The layer itself as first and strongest.
(e.g. The root layer is strongest against sublayer)

### Pseudo code

```py
def combine_prim(prim: Prim, src: Prim):
   if prim.name != src.name:
      return

   # if prim doesn't have typeName, set it from src's typeName
   if prim.type is empty:
      prim.type = src.type

   # recursively process Prim tree
   for child in children:

   # append properties
   for src_prop in src.props:
      if not prim.props.has(src_prop):
         prim.props.append(src_prop)

   # recursively process combine_prim()
   for child_name in prim.children.names():
      if src.children.has(child_name):
         prim.children[child_name] = combine_prim(prim.children[child_name], src.children[child_name])

   # append src's child prims
   for src_child in src.children:
      if not prim.children.has(src_child.name):
         prim.children.append(src_child)           
   
def compose_subLayers(parent, sublayers):
   T.B.W.

input = load_usd(input_usd)
root.prims = compose_subLayers(input, input.sublayers)
root.metadata = input.metadata
```

