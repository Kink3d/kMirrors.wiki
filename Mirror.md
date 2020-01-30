#### BACK > [Scripting API](https://github.com/Kink3d/kMirrors/wiki/Scripting-API)
---

Mirror instance **Component**. See [Getting started](https://github.com/Kink3d/kMirrors/wiki/Getting-Started) for more information.

## Public Properties

**offest** (float [get]) - Offset value for oplique near clip plane.

**layerMask** (LayerMask [get]) - Which layers should the Mirror render.

**scope** (OutputScope [get]) - Global output renders to the global texture. Only one Mirror can be global. Local output renders to one texture per Mirror, this is set on all elements of the Renderers list.

**renderers** (List Renderer [get]) - Renderers to set the reflection texture on.

**textureScale** (float [get]) - Scale value applied to the size of the source camera texture.

**allowHDR** (MirrorCameraOverride [get]) - Should reflections be rendered in HDR.

**allowMSAA** (MirrorCameraOverride [get]) - Should reflections be resolved with MSAA.