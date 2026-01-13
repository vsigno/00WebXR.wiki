Any _AFrame_ scene can be modified just using HTML. To add a blue sphere on the top of the existing one:

- add a new `a-sphere` within the `a-scene`
- add the components:
  - `position="0 3.5 -5"`
  - `radius="1"`
  - `color="blue"`

```HTML
<a-scene embedded xr-mode-ui="enabled: false">
      <a-sphere
          position="0 3.5 -5"
          radius="1"
          color="blue">
      </a-sphere>
      <a-box position="-1 0.5 -3" rotation="0 45 0" color="#4CC3D9"></a-box>
```

>[!NOTE]
> The order of the `a-entity` defines their execution time. In this specific example, the order is not important, however, in a certain case, such as the following example based on the _Asset Management System_, or when additional components are linked among each other, the order of execution is critical to avoid errors (e.g. reference to an entity called before being declared).

![A new blue sphere](https://github.com/vsigno/00WebXR/blob/main/assets/img/aframe02.jpg)

It is also possible to import external assets, like images and digital models. A good practice is to add the models to the [Asset Management System](https://aframe.io/docs/1.6.0/core/asset-management-system.html) `a-assets` of the scene. The _Asset Management System_ is used to preload 3D models, sounds, images, videos etc. that will be used in the scene. Download the panoramic image and place it in the project folder (e.g. `./resources/imgs/`)

- remove the geometry entities within the `a-scene` element
- remove the style for the `a-scene`
- create the _Asset Management System_ using `a-assets` tag after the `a-scene` tag
- add the image tag with an unique ID and the path to the image `img id="sky" src="./resources/imgs/quad.webp"`
- add an `a-sky` entity `a-sky radius="1.6" src="#sky"`, the radius must be the same height of the camera used to take the panorama image
- add a `a-camera` entity `a-camera position="0 0 0"`, by default _AFrame_ set the camera height to _1.6_

```html
<a-scene>
  <a-asset>
    <img id="sky" src="./resources/imgs/UCLquad.webp" />
  </a-asset>

  <a-sky radius="1.6" src="#sky"></a-sky>
  <a-camera wasd-controls-enabled="false" position="0 0 0"></a-camera>
</a-scene>
```

![Panoramic sphere](https://github.com/vsigno/00WebXR/blob/main/assets/img/aframe03.jpg)

>[!NOTE]
> _jpg_ or _png_ file formats can be used as well, however, _webp_ is a more optimised format for web applications. More information on the format can be found [here](https://developers.google.com/speed/webp). A great web-based tool to convert _jpg_ and _png_ in _webp_ is [Squoosh](https://squoosh.app/)

More complex geometries can be added to the scene using [GLTF model](https://www.khronos.org/gltf/)

- remove the `sky` image and set the `a-sky` to a solid colour
- update teh `camera` using a _fly mode_ `wasd-controls="fly: true"`
- Load the three _GLB_ models, `IMREDD_Draco.glb`, `IMREDD_Surfaces.glb` and `IMREDD_Sensors.glb`, to a folder of the project (e.g. `./resources/models/`), and add them to the [Asset Management System](https://aframe.io/docs/1.6.0/core/asset-management-system.html) `a-asset`

```html
<a-asset>
  <img id="sky" src="./resources/imgs/UCLquad.webp" />

  <a-asset-item id="imredd" src="resources/models/IMREDD_Draco.glb"> </a-asset-item>
  <a-asset-item id="imreddSurfaces" src="resources/models/IMREDD_Surfaces.glb">
  </a-asset-item>
  <a-asset-item id="imreddSensors" src="resources/models/IMREDD_Sensors.glb">
  </a-asset-item>
</a-asset>
```

- create an empty `a-entity` that will contains the three models
- add the three models to the `a-scene` using an empty `a-entity` with attribute `gltf-model` pointing at the unique ID of _glb_ file

```html
<a-entity id="container">
  <a-entity
    id="_imredd"
    gltf-model="#imredd"
    scale="1 1 1"
    position="0 -1.6 0"
    rotation="0 0 0"
  ></a-entity>

  <a-entity
    id="_imreddSurfaces"
    gltf-model="#imreddSurfaces"
    scale="1 1 1"
    position="0 -1.5 0"
    rotation="0 0 0"
  ></a-entity>

  <a-entity
    id="_imreddSensors"
    gltf-model="#imreddSensors"
    scale="1 1 1"
    position="0 -1.5 0"
    rotation="0 0 0"
  ></a-entity>
</a-entity>
<a-sky color="#304FB5"></a-sky>
<a-camera wasd-controls="fly: true" position="0 0 0"></a-camera>
```

>[!NOTE]
> if not provided, _AFrame_ considers the following parameters as default: `position="0 0 0"`, `scale="1 1 1"`; `rotation="0 0 0"`

>[!NOTE]
> _AFrame_ supports also _.FBX_, _.OBJ_ and _.DAE_ file formats, however, _.GLTF_, and its binary format _.GLB_, are more efficient formats to transmit digital models over the web. These formats can be compressed even more using [Draco](https://google.github.io/draco/)

`a-scene` has an attribute _renderer_ that can be use to improve the final aspect of the scene, however, certain settings (e.g. _antialias_ or _physicallyCorrectLights_) might be too demanding on older hardware

```html
<a-scene
  renderer="antialias: true;
    colorManagement: true;
    logarithmicDepthBuffer:true;
    physicallyCorrectLights: true;">

```

![3D model](https://github.com/vsigno/00WebXR/blob/main/assets/img/ws01-00.jpg)

>[!NOTE]
> it is possible to reduce the size of the digital model even more using a DRACO compression. This is done from the modelling software (e.g. Blender)
