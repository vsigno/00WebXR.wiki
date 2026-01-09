The current camera does not allow us to explore the models properly, however, moving the camera to a new position will solve just half of the problem. A better solution is to use a different camera, like the _ThreeJS_ [OrbitControls](https://threejs.org/examples/#misc_controls_orbit). A ready-made component for _AFrame_ can be used to add this camera in the scene [aframe-orbit-controls](https://www.npmjs.com/package/aframe-orbit-controls)

- add the script after the _AFrame_ library

```html
  <!--AFrame version 1.7.0-->
  <script src="https://aframe.io/releases/1.7.0/aframe.min.js"></script>
  <!--Orbit Control-->
  <script src="https://unpkg.com/aframe-orbit-controls@1.3.2/dist/aframe-orbit-controls.min.js"></script>
```

- remove the existing camera and add a new one with the component `orbit-controls`

```html
<a-entity camera 
  look-controls="enabled:false" 
  orbit-controls="
  dampingFactor:0.1; 
  target: 0 0 0; 
  minDistance: 5; 
  maxDistance: 80.8; 
  initialPosition: 25 25 25;
  rotateSpeed:0.5">
</a-entity>
```

> [!NOTE] 
> the full list of attribute is provided at [https://www.npmjs.com/package/aframe-orbit-controls](https://www.npmjs.com/package/aframe-orbit-controls) 

> [!WARNING] 
> The `orbit-controls` component will not work in VR