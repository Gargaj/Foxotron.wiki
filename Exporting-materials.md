# Exporting materials

Foxotron currently supports two shading models: A modern, physically based (PBR) one, and a classic Phong-based "specgloss" one.

## Physically based

Foxotron supports the following common map types:
* Albedo
* Roughness
* Metallic
* Normal
* Emissive
* AO (Ambient Occlusion)

### Exporting PBR from Blender
You can export some of the above mentioned maps from Blender by setting your material up as a Principled BSDF shader like so:

![image](https://user-images.githubusercontent.com/1702533/108599612-7e850b80-7392-11eb-935c-885109ecbab1.png)

Note that Blender's BSDF doesn't currently support AO maps.

### Exporting PBR from 3ds max
You can export some of the above mentioned maps from 3ds max by setting your material up a Physical Material in the Slate material editor like so:

![image](https://user-images.githubusercontent.com/1702533/108600436-7f6c6c00-7397-11eb-8b4a-073ce0d77aa9.png)

## SpecGloss / Phong

Foxotron supports the following common map types:
* Ambient
* Diffuse
* Specular
* Emissive
* Normal

### Exporting Phong from Blender
You can export some of the above mentioned maps from Blender by setting your material up as a Principled BSDF or Specular shader like so:

![image](https://user-images.githubusercontent.com/1702533/108599659-c441d400-7392-11eb-83b6-6b27dadecbb4.png)

"Base Color" is your Diffuse channel; Blender doesn't currently support an Ambient map.

### Exporting Phong from 3ds max
You can export some of the above mentioned maps from 3ds max by setting your material up a Standard material in the Slate material editor like so:

![image](https://user-images.githubusercontent.com/1702533/108599802-a3c64980-7393-11eb-844d-26d2a6013096.png)