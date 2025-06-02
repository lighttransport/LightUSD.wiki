
## SharedArrayBuffer feature is not required.

WASM module is being built with no thread support by default, so works without SharedArrayBuffer feature.
(e.g. static-site hosting service like Github Pages, where Cross-Origin isolation headers cannot be appended)

We have a plan to make TinyUSDZ multithread, and provide WASM build with SharedArrayBuffer feature.

## HTTPAssetResolver

T.B.W.

## Three.js

Currently we only support Three.js for demo .

### UsdPreviewSurface

UsdPreviewSurface parameters are directly mapped to Three.js's MeshPhysicalMaterial material.

### MaterialX

TODO
