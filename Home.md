# kMirrors
### Planar reflections for Unity’s Universal Render Pipeline.

![alt text](https://github.com/Kink3d/kMirrors/wiki/Images/Home00.png?raw=true)
*An example of global and local reflections.*

kMirrors is a system for defining and rendering planar reflection cameras in Unity's Universal Render Pipeline. It supports **Global** mode, where a single reflection camera can be used across an entire scene (useful for water and other large reflective surfaces) and **Local** mode, where a list of **Renderers** can be defined to receive reflections (useful for smaller surfaces like wall mirrors).

#### NOTE:
Currently recursive reflections are not supported. Any reflector surfaces reflected in another mirror will have an undefined reflection on its surface.

## Features
- Automatic camera creation and management.
- Generation of reflection and oblique matrices.
- Easy access to reflection textures via [kShading](https://github.com/Kink3d/kShading).

## Contents
- [Getting started](https://github.com/Kink3d/kMirrors/wiki/Getting-started)
- [Scripting API](https://github.com/Kink3d/kMirrors/wiki/Scripting-API)
- [How it works](https://github.com/Kink3d/kMirrors/wiki/How-it-works)