# Cinema 4D nach Unity Hinweise/Grenzen

# Unity Guides
+ [How to Import General](https://docs.unity3d.com/Manual/HOWTO-importObject.html)
    + nicht empfohlen: [c4d import von Objects](https://docs.unity3d.com/Manual/HOWTO-ImportObjectCinema4D.html)
        + c4d und unity müssen auf einem rechner installiert sein
            + und dies nicht nur bei erstellung sondern auch weiterhin um das unity Projekt korrekt zu laden. Dies bedeutet, Jemand der das Projekt öffnen möchte muss Cinema4D installiert haben, wenn .c4d Dateien enthalten sind.
            + hinweis: c4d Dateien werden intern von Unity in fbx dateien umgewandelt.
    + empfholen: [fbx import](https://docs.unity3d.com/Manual/HOWTO-exportFBX.html)


# Allgemeine Hinweise
+ Cameras and Lights are not currently imported in to Unity

## Texturen
+ You must store Textures in a folder called Textures, placed inside the Assets folder (next to the exported Mesh) within your Unity Project. This enables the Unity Editor to find the Textures and connect them to the generated Materials. For more information, see documentation on [Importing Textures](https://docs.unity3d.com/Manual/class-TextureImporter.html)
+ [anleitung worauf man achten muss bei Texturen](https://forum.unity3d.com/threads/c4d-unity-not-importing-textures.21072/)
    + eindeutige namen geben
        + OK. Yup, the first issue is you need to include your texture files in your assets folder.Secondly, make sure you define unique names for your materials. Right now, they're all called "mat"Next, the way you have your materials constructed uses a lot of C4D side work for the final render. Namely, you've got the same texture defining your color channel, but you're 'tinting' that texture within the color channel. So even if Unity brings in both materials, it only "sees" the same texture file (and it's not tinted for your gold).What you'll probably want to do is do some baking of your textures. Baking will 'bake' in the tint of the texture file and create an entirely new texture file with the right color in it. In C4D, select your object, choose Render>Render Object. Click "Keep UVs" (if you have a primitive or if you've laid out your UVs), click Single Texture, and click "Replace Objects". Change your Width and Height to 1024 (or 2048 or 4096 if you need the texture really high rez). Be sure to define a Path Name (or it can be tough to track down where it puts the new material). Hit Bake.This will create a new material (named after the object), and in that Material will have a new texture file applied to the color channel.Now, save, move your updated .C4D file and your new baked textures into your Unity Assets folder and you should be set.BTW, stuff like luminance, reflectivity, and specular won't transfer over to Unity. You'll need to redifine that stuff in the shaders on the Unity side.Another post script: baking can also be used to bake in shadows (which you wouldn't want to do here because you're animated); but if you bake shadows, remember it bakes into the Luminance channel and you have to move that texture into the Color channel.If you'd like me to send you my unity file after the above process, let me know and I'll zip it up. 
        + That's what I meant earlier - although the FBX format allows you to include various media assets directly in the file, Unity relies on the textures being manually imported. So what I usually do is:

              + Export as FBX, no media included
              + Import FBX to Unity, in the import dialog I almost always uncheck "import materials"
              + Import the texture separately adjusting import settings as needed
              + Create a new material and plug the texture in (in case it's not a shared material)
              + Assign to the gameObjects MeshRenderer.

In case you want just plain colors on your mesh you will most likely need to assign default diffuse materials where you need to assign the colors to and put them in the corresponding material slot ( = the index in the materials array).
+ [fbx import](https://docs.unity3d.com/Manual/HOWTO-exportFBX.html)
    + spricht von einem texture Ordner
+ [c4d import von Objects](https://docs.unity3d.com/Manual/HOWTO-ImportObjectCinema4D.html)

## Animationen
+ FK IK (ForwardKinematic, InverseKinematic)
    + [fk ik](https://www.youtube.com/watch?v=pGuR4xyi7MQ)
    + unity unterstützt ik
    + fk muss manuel gebacked werden.

+ Unity does not import Point Level Animations (PLA) at the moment. Use `Bone-based` animations instead