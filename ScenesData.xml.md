## Decription
SceneData contains data of background elements of a stage. A scene can contain peds, vehicles or objects. One can customize those elements by applying scenarios or animations to peds, defining if a vehicle is supposed to have it's emergency lights off etc. There are different types of a scene, you can decide if you want to create an ordinary static scene (entities are statically placed) or make use of a dynamic scene with entities moving on predefined paths.
## Structure
```xml
<?xml version="1.0" encoding="utf-8"?>
<ArrayOfSceneData xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">

<SceneData>
  <ID>scene_sus_interrogation</ID>
  <SceneType>Scene</SceneType>
  <Items>
      <!--PEDS-->
      <SceneItem>
        <ID>cop_barrier2</ID>
        <Model>s_m_y_cop_01</Model>
        <Type>Ped</Type>
        <Scenario>WORLD_HUMAN_COP_IDLES</Scenario>
        <Spawn>
          <Position>
          <X>142.054489</X>
          <Y>-1636.13293</Y>
          <Z>29.2996674</Z>
        </Position>
        <Heading>117.653893</Heading>
        </Spawn>
      </SceneItem>
  </Items>
  </SceneData>
</ArrayOfSceneData>
```