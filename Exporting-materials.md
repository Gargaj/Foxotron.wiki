# Exporting materials

Foxotron currently supports two shading models: A modern, physically based (PBR) one, and a classic Phong-based "specgloss" one.

## Physically based

Foxotron supports the following common map types:
* Albedo
* Roughness
* Metallic
* Normal
* AO (Ambient Occlusion)

### Exporting PBR from Blender
You can export the above mentioned maps from Blender by setting your material up as a Principled BSDF shader like so:
![image](https://user-images.githubusercontent.com/1702533/108599612-7e850b80-7392-11eb-935c-885109ecbab1.png)
Note that Blender's BSDF doesn't currently support AO maps.

## SpecGloss / Phong

Foxotron supports the following common map types:
* Ambient
* Diffuse
* Specular
* Normal

### Exporting Phong from Blender
You can export the above mentioned maps from Blender by setting your material up as a Principled BSDF or Specular shader like so:
![image](https://user-images.githubusercontent.com/1702533/108599659-c441d400-7392-11eb-83b6-6b27dadecbb4.png)
"Base Color" is your Diffuse channel; Blender doesn't currently support an Ambient map.