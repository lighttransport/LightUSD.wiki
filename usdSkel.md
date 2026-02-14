
 From the OpenUSD source code (utils.cpp, skeletonQuery.cpp, bakeSkinning.cpp):                              
                                                                                                              
  skinnedPoint = Σ(w_i * skinningXform[i] * geomBindTransform * localPoint)                                   
                                                                                                              
  Where:                                                                                                      
  - skinningXform[i] = inv(bindTransforms[i]) * jointSkelTransform[i]                                         
  - jointSkelTransform[i] = concatenated joint transform in skeleton space (from UsdSkelConcatJointTransforms)
  - bindTransforms[i] = world-space bind pose of joint i (from Skeleton.bindTransforms)                       
  - geomBindTransform = world-space transform of the skinned mesh at bind time (from                          
  primvars:skel:geomBindTransform)                                                                            
                                                                                                              
  The result is in skeleton space

Per the UsdSkel spec (schemas.dox line ~720):                                            
                                                                                                              
  "When a primitive is skinned, any transform on the prim authored by way of the typical UsdGeomXformable     
  schema has no effect on the rendered results. Skinned geometry primitives are rendered in skeleton space."  
                                                                                                              
  The mesh's own xformOps are ignored for skinned prims. Instead,     
  geomBindTransform encodes where the mesh was in world space at bind time.                                   
                                                                                                              
  However, when baking skinned results back to gprim local space (as done in bakeSkinning.cpp), the mesh's    
  world transform IS used:                                                                                    
                                                                                                              
  // bakeSkinning.cpp:1543-1556                                                                               
  // localSkinnedPoint = skelSkinnedPoint * skelLocalToWorld * inv(gprimLocalToWorld)                         
  const GfMatrix4d skelToGprimXform =                                                                         
      skelLocalToWorldXform * _localToWorldXform.GetInverse();                                                
                                                                                                              
  So gprimLocalToWorld is used to transform results back into  
  the mesh's local space for storage/export, but NOT for final rendered positioning.