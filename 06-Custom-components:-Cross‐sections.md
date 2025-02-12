As we have seen, _AFrame_ components are used to further extend the functionalities of the scene (e.g. `orbit-controls`). It is possible to create custom components in JavaScript. Before its use, a component needs to be [registered](https://aframe.io/docs/1.5.0/introduction/writing-a-component.html#example-hello-world-component) using a specific syntax

```js
AFRAME.registerComponent("name-of-the-component", {
  init: function () {
    myFunction;
  },
});
```

The first component we are going to write is used for creating cross sections of the model.
Create a new file `custom-components.js` in the `./resources/js/` folder

```js
//Global Variables
var localPlaneConstant = -0.1; //starting point of the cross plane
const localPlane = new THREE.Plane(
  new THREE.Vector3(0, -1, 0),
  localPlaneConstant
);

AFRAME.registerComponent("clipping", {
  init: function () {
    // https://www.w3schools.com/jsref/event_onkeydown.asp
    window.addEventListener("keydown", this.onKeydown);

    var el = this.el;
    var sceneEl = document.querySelector("a-scene");

    el.addEventListener("model-loaded", () => {
      const object = el.getObject3D("mesh");
      if (object) {
        object.traverse(function (node) {
          if (node.isMesh) {
            //console.log(node);
            //https://threejs.org/docs/#api/en/materials/Material.clippingPlanes
            node.material.clippingPlanes = [localPlane];
          }
        });
      }
    });
    sceneEl.renderer.localClippingEnabled = true; //this make the magic
  },

  onKeydown: function (evt) {
    if (evt.key == "1") {
      console.log(localPlaneConstant);
      localPlaneConstant += 0.5;
      localPlane.constant = localPlaneConstant;
      console.log(localPlane.constant);
      console.log("UP");
    }
    if (evt.key == "2") {
      console.log(localPlaneConstant);
      localPlaneConstant -= 0.5;
      localPlane.constant = localPlaneConstant;
      console.log(localPlane.constant);
      console.log("DOWN");
    }
  },
});
```
Save the file and load it in the `index.html` file, just after the `Orbit Control` script

```html
<script src="./resources/js/custom-components.js"></script>
```

Apply the component to the three models by adding the attribute `clipping`

```html
<a-entity
  id="_imredd"
  clipping
  gltf-model="#imredd"
  scale="1 1 1"
  position="0 -1.6 0"
  rotation="0 0 0"
></a-entity>
```

![Cross Section](https://github.com/vsigno/00WebXR/blob/main/assets/img/ws01-01.jpg)