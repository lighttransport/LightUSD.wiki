W.I.P

## Sublayers(LayerStack)

https://openusd.org/release/glossary.html#usdglossary-sublayers

Include(merge) external layers(USD files) into the root Stage.

Sublayer is evaluated in its appearance order. i.e, the first element in the 'subLayers' array is evaluated(included) firstly.

Sublayer's Stage(Layer) metadata is not loaded into the root Stage.

Can specify Layer Offsets in Sublayer.

The layer itself as first and strongest.

### Pseudo code

```

def compose_subLayers(parent, sublayers):
   T.B.W.

input = load_usd(input_usd)
root.prims = compose_subLayers(input, input.sublayers)
root.metadata = input.metadata
```

