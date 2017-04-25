# Unity

## Unity Tool:
* [VR-Editor](http://www.vrnerds.de/unity-editor-vr-veroeffentlicht/) ist noch in einer Entwicklungsphase. [Anleitung](https://docs.google.com/document/d/1IFQve5gAOb1gQzIhhtEr3WLrctJhsoJxl6j07pg2DYA/edit)
   + [howToIntsall Video](https://www.youtube.com/watch?v=vAxPoVmhvaw)
   + [download from unity](https://blogs.unity3d.com/2016/12/15/editorvr-experimental-build-available-today/)
* test driven development TDD mit [NUnit and NSubstitute](https://www.youtube.com/watch?v=GIJptHunxow&t=1s)
    * das bespiel aus der Presentation [git repo](https://github.com/mstarks/unite-talk)
    * das tutorial auf dem er aufbaut [roll-a-ball-tut](https://unity3d.com/de/learn/tutorials/projects/roll-ball-tutorial)
    * um testtools für unity zu bekommen im assetstore `Unity Test Tools` eingeben
    * marcel: meine Einschätzung ist das test uns auf jedenfall langsamer machen was schlecht ist, aber wenn wir zu schwerer Gamelogik/Robotorlogik kommen sollten, würde ich test schreiben. cool ist auch, dass es etwas wie contious integration von Unity gibt. Soll heißen ihr commited etwas auf GitHub und der Server von Unity tut automatisch alle test ausführen im Hintergrund und benachrichtigt einen dann per Email. Frage ist ob die Konfiguration den Nutzen wert ist. Bislang scheint auf mich die konfiguartion aber sehr einfach.
* [continuousInegration mit Unity](https://github.com/integrations/unity-cloud-build)

## Unity -Skripte
+ [im playmode Änderungen abspeichern können](http://angryant.com/2009/11/04/copyinspector/)
   + einfache Lösung ohne Skript ist, Componente im playmode kopieren und dann als prefab einfügen.
## Unity - Anleitungen/Tutorials:

### Interaktion
* greifen und teleporter, <https://www.raywenderlich.com/149239/htc-vive-tutorial-unity>
* Gewicht von Gegenständen in VR simulieren, verschiedene greifen Ansätze
   + [Bericht](https://medium.com/@B__REEL/simulating-weight-in-vr-d161e87990b)
   + [repo](https://github.com/B-Reel/vr-weight)
+ verschiedene Arten Physik zu verwenden (z.B. Button drücken)
   + [Bericht](http://www.vrinflux.com/newtonvr-a-free-physics-based-interaction-system-for-unity-and-the-htc-vive/)
   + [repo](https://github.com/TomorrowTodayLabs/NewtonVR/)

### Physik
* Erfahrungswerte mit Physik bei kombination von [rigitbody und animationen](https://grovecodeblog.wordpress.com/2013/10/30/combining-physics-and-animation-in-unity/)

### Einstieg
* [Unity 5 Basics](https://www.youtube.com/watch?v=Ep0rlBQRcVc)

### Sonstiges
* Haare/Fell erzeugen:
   * Mit Kosten verbundene Lösungen(Assets) dafür dynamisch(beweglich):
      * [Fur Factory](https://www.assetstore.unity3d.com/en/#!/content/63526) -> 30€
      * [Hair Designer](https://www.assetstore.unity3d.com/en/#!/content/71471) -> 60€
      * [Quick Fur](https://www.assetstore.unity3d.com/en/#!/content/11866) -> 25€
   * Kostenlose Lösungen(Assets) dafür unbewelich:
      * [Fur Shader](https://forum.unity3d.com/threads/fur-shader.4581/)
   * Lösungen zum selber scripten:
      * Cloth-Componente in Unity, für Kleidung gedacht, aber damit lassen sich auch lange Haare/Tentakeln etc darstellen
        [siehe hier](https://docs.unity3d.com/Manual/class-Cloth.html)
      * Komplett eigenen Shader/Assets schreiben ([Youtube-Serie dazu](https://vimeo.com/7508405))->sehr zeitintensiv
   * Lösung innerhalb von Cinema4D/Blender:
      * Objekt erzeugen und halt per Animation und Bones. Eignet sich eig. auch nur für Tentakel/langes Haar etc.
      * evtl. Interessant für den ein oder anderen? [Erzeugung von Haaren per mesh planes (Blender)](https://vimeo.com/7508405) Geht angeblich so auch in Cinema4D -> Unsicher ob das so stimmt + Unbewegliches Haar(nur per Animation beweglich).
* Sichtbarkeit ändern->[etwa wie hier](http://answers.unity3d.com/questions/863381/how-do-i-change-the-transparency-of-objects.html)
* Animationen unterbrechen->[etwa wie hier](https://forum.unity3d.com/threads/how-do-you-allow-animations-to-interrupt-each-other.313216/)
* [objektorientiertes RPG](https://www.youtube.com/watch?v=36ruPSD7FJk&list=PLcarfczUMN93BfCyNt7l9u6pV_v6fA5Do)
   * 1Teil, navMesh, selbst pfadsuchender char
* [Making a Simple Game in Unity(Part 1)](https://www.youtube.com/watch?v=qwuPiaFU37w), [Part 2](https://www.youtube.com/watch?v=PqRA3fXVJ6M), [Part 3](https://www.youtube.com/watch?v=Tg4bgOR2HDM), [Part 4](https://www.youtube.com/watch?v=Pi78XUhheD0)

### Unity-Manual
* Handpuppe [Ragdoll](https://docs.unity3d.com/Manual/wizard-RagdollWizard.html)
   + generiert zu einem Boned-Charackter den zugehörigen rigitbody mit charackterJoints. Ziemlich genial wenn man einen humanoiden char hat der von den ViveController durch die gegen geworfen werden soll oder anderes.