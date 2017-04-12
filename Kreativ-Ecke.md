# Cinema 4D nach Unity Hinweise/Grenzen

## Allgemeine Hinweise
+ Cameras and Lights are not currently imported in to Unity
+ unity unterstützt nur ik-animationen (Invers Kinematic)
    + fk-animationen müssen vorher manuel in C4D gebacked werden.
+ Unity does not import Point Level Animations (PLA) at the moment. Use `Bone-based` animations instead

## Ablauf um texturiertes animiertes Object aus Cinema zu Unity zu bringen 
### Was muss ich in Cinema4D machen?
+ [Bake textures]( https://www.youtube.com/watch?v=C4jqEiGIjVU)
+ in einer Animation, alle Animationen abspielen. (diese werden dann in Unity von einander getrennt) 
+ als fbx-Datei exportieren

[test](https://www.youtube.com/watch?v=qkjm_N_YBgI)

### Was muss ich in Unity machen?
+ fbx-Datei in `Project` Bereich reinziehen oder per `Assets/Import New Asset` importieren.
    + ein eigner Materials ordner wird erstellt darin dem Materials die jeweiligen Texturen zuweisen.
+ animationen auftrennen und auf `Apply` drücken
    + [Unity animation properties](https://unity3d.com/de/learn/tutorials/topics/animation/animation-properties?playlist=17099)

+ Sehr gute einführende Videos wie man mit Texturen bzw Materials umzugehen hat und wie diese auf Objekte in unity abgebildet werden. 
    + [Unity Materials](https://unity3d.com/de/learn/tutorials/topics/graphics/materials?playlist=17102)
    + [Unity Textures](https://unity3d.com/de/learn/tutorials/topics/graphics/textures?playlist=17102)
    + [Unity Meshes](https://unity3d.com/de/learn/tutorials/topics/graphics/meshes?playlist=17102)
    + [Unity MeshRenderer](https://unity3d.com/de/learn/tutorials/topics/graphics/mesh-renderers-and-mesh-filters?playlist=17102)

# Weiterführendes bzgl importieren in Unity
+ You must store Textures in a folder called Textures, placed inside the Assets folder (next to the exported Mesh) within your Unity Project. This enables the Unity Editor to find the Textures and connect them to the generated Materials. For more information, see documentation on [Importing Textures](https://docs.unity3d.com/Manual/class-TextureImporter.html)

+ [c4d import von Objects](https://docs.unity3d.com/Manual/HOWTO-ImportObjectCinema4D.html)


## Unity Guides
+ [How to Import General](https://docs.unity3d.com/Manual/HOWTO-importObject.html)
    + empfholen: [fbx import](https://docs.unity3d.com/Manual/HOWTO-exportFBX.html)
    + nicht empfohlen: [c4d import von Objects](https://docs.unity3d.com/Manual/HOWTO-ImportObjectCinema4D.html)
        + c4d und unity müssen auf einem rechner installiert sein
            + und dies nicht nur bei erstellung sondern auch weiterhin um das unity Projekt korrekt zu laden. Dies bedeutet, Jemand der das Projekt öffnen möchte muss Cinema4D installiert haben, wenn .c4d Dateien enthalten sind.
            + hinweis: c4d Dateien werden intern von Unity in fbx dateien umgewandelt.