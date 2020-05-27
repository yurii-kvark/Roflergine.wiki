## **Model Loading**

Any model should be loaded from any file format with any tree composition. This tree composition should convert into an engine-model tree. Every model can have several materials. One model file is a solid graphic object with a shared material id, shared transformations, and entity variables. In core realization loaded model is a shared structure.

## **Material System** 

Material is an engine-defined structure. It is can store in a separate XML file. For applying in graphic objects exist the tag, contains a listing of materials path. Each material path node also marked by material id. Material id for every surface defines by the file model. It is the user`s business to set these materials correctly.

In core realization every material is a shared object. Material includes texture, shader pipeline, and shader-specific options. In core realization the same shader pipelines have to execute in the same OpenGL program call.

## **Shader Pipeline**

Shader pipeline is a full set of shaders. It is can store in a separate XML file. Shader pipeline XML path can be set for the material.