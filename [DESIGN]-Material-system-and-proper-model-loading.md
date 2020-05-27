***
### **Agreements** 
**Model** is a group of meshes. 

**Mesh** is group of vertex.
***
# **Vision**
## **Model Loading**

Any model should be loaded from any file format with any tree composition. This tree composition should convert into an engine-mesh tree. Every mesh can have several materials. One model file is a solid graphic object with a shared material id, shared transformations, and entity variables. In core realization loaded model is a shared structure.

## **Material System** 

Material is an engine-defined structure. It is can store in a separate XML file. For applying in graphic objects exist the tag, contains a listing of materials path. Each material path node also marked by material id. Material id for every surface defines by the file model. It is the user`s business to set these materials correctly.

In core realization, every material is a shared object. Material includes texture, shader pipeline, and shader-specific options. In core realization, the same shader pipelines have to execute in the same OpenGL program call.

## **Shader Pipeline**

Shader pipeline is a full set of shaders. It is can store in a separate XML file. Shader pipeline XML path can be set for the material.

***

# **Technical Notes**

**Material XML file format:**
```
<Material>
    <Texture2D path="mda\kirpichi.png"/>
    <ShaderPipeline path="pipelines\some_pip.xml"/>
    <UniformSetup>
        <Uniform name="reflection" type="float" value="0.25"/> 
        <Uniform name="shines" type="float" value="1.2"/>  
        <Uniform name="color" type="vec3" value="0.1;0.5;0.2"/>     
    <UniformSetup/>
<Material/>
```
**GraphicObject Material list format:**
```
<GraphicObject...>
...
<MaterialList>
    <Material id="1" path="lolich\materials\pisun.xml"/>
    <Material id="2" path="lolich\materials\somekek.xml"/>
    <Material id="3" path="lolich\materials\bird.xml"/>
    <Material id="4" path="lolich\materials\cheburek.xml"/>
<MaterialList/>
...
<GraphicObject/>
```

**Shader Pipeline XML format:**
```
<ShaderPipeline>
    <ShaderSetup type="vertex" path="shaders\default.vrx">
    <ShaderSetup type="fragment" path="shaders\default.frag">
    <UniformSetup>
        <Uniform name="reflection" type="float" value="0.25"/> 
        <Uniform name="shines" type="float" value="1.2"/>  
        <Uniform name="color" type="vec3" value="0.1;0.5;0.2"/>     
    <UniformSetup/>
<ShaderPipeline/>
```
