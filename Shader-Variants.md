There are Multiple shader variants available. The Custom UI makes it easy to setup a Material within Unity.

![Variants](https://github.com/user-attachments/assets/a6e26f7e-73d0-48c7-b8c7-95830dc5f9da)

The Variants can also be selected via the UI:

![rendering](https://github.com/user-attachments/assets/3ad47573-4fb2-4ac1-a046-cc0228cb60eb)


The Variants are:
* BasicPBR
* BasicPBRCoutout
* BasicPBRTransparent
* Metallic
* MetallicCoutout
* MetallicTransparent
* BasicPBR
* BasicPBRCoutout
* BasicPBRTransparent
* Specular
* SpecularCoutout
* SpecularTransparent

# The "`*PBR*`" Variants

## BasicPBR* Variants
The Basic variants should be setup using Black and White Maps for each physical property.
The logic uses a Specular Shader. The textures are converted into a specular smoothness map.
The "Specular Corrective" input is used to reduce the overreflection due to the texture conversion.

## PackedPBR* Variants
Works the same as the BasicPBR variant. But it only uses one packed Texture as PBR Data.
The Channels are
* Red: Metallic
* Green: Specular
* Blue: Roughness

# Metallic* Variants
The Shader uses the same setup as the Unity Standard shader
The "Metallic" textures uses the Packorder:
* Red: Metallic
* Green: -
* Blue: -
* Alpha: Smoothness

# Specular* Variants
The Shader uses the same setup as the Unity Standard Specular shader.
The Specular textures uses a "Specular Map" as input.
This "Specular Map" can be used as Color-Filter for the reflection. It is a sRGB image with the Alpha-Channel used as smoothness

### #  `*Cutout*` and `*Transparent*` Variants
The transparency is handled by a Black and White Texture "AlphaMap"
## Cutoff
![Cutoff](https://github.com/user-attachments/assets/a2f2659b-495f-4bc7-a9c3-10d09e644a61)

## Transparent
![Transparent](https://github.com/user-attachments/assets/55b1cb5e-5456-463b-bb9b-3b8bea99adfd)

