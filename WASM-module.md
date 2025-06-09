
## Project folder

Located in `web` folder

https://github.com/lighttransport/tinyusdz/tree/dev/web

## SharedArrayBuffer feature is not required.

WASM module is being built with no thread support by default, so works without SharedArrayBuffer feature.
(e.g. static-site hosting service like Github Pages, where Cross-Origin isolation headers cannot be appended)

We have a plan to make TinyUSDZ multithreaded, and provide WASM build with SharedArrayBuffer feature.

## HTTPAssetResolver

T.B.W.

## Three.js

Currently we only support Three.js for demo .

### UsdPreviewSurface

UsdPreviewSurface parameters are directly mapped to Three.js's MeshPhysicalMaterial material.

| UsdPreviewSurface Parameter    | three.js MeshPhysicalMaterial Property | Notes                                                            |
|-------------------------------|---------------------------------------|------------------------------------------------------------------|
| diffuseColor                  | color                                 | Both define the base color/albedo.                               |
| emissiveColor                 | emissive                              | For self-illumination.                                           |
| roughness                     | roughness                             | Controls surface roughness.                                      |
| metallic                     | metalness                             | Controls metallic appearance.                                    |
| clearcoat                     | clearcoat                             | MeshPhysicalMaterial supports clearcoat.                         |
| clearcoatRoughness            | clearcoatRoughness                    | MeshPhysicalMaterial supports clearcoatRoughness.                |
| opacity                      | opacity                                | Set transparent = true if opacity < 1.                           |
| ior (indexOfRefraction)       | ior                                   | Supported by MeshPhysicalMaterial (three.js r125+).              |
| normal                        | normalMap                             | For normal mapping.                                              |
| occlusion                     | aoMap                                 | Ambient occlusion. Texture only                                  |
| displacement                  | displacementMap/ displacementScale    | Displacement mapping. Texture only                               |

#### Note on  displacement mapping

Mesh subdivision is not supported well. 
To make displacement mapping work nicely, Meshes must be tessellated finely before creating USD, or tesselate in JavaScript layer.
 
#### TODO

* [ ] Support specularWorkflow
* [ ] Support refraction(refractive transmission)

### MaterialX

TODO

## WASM binary size

* 1.6 MB with `-Oz`
  * 700 kb when gzipped
* 6~7 MB with `-Oz` + ASYNCIFY
