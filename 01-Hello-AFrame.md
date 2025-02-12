[AFrame](https://aframe.io/docs/1.6.0/introduction/) is a HTML-based framework to develop virtual reality experiences and not only. Behind the scene, it is [Three.js](https://threejs.org/) doing all the heavy lifting. A _Hello World scene_ in AFrame requires just few HTML lines to run

Create a new `index.html`

```HTML
<!DOCTYPE html>
<html>
  <head>
  <!--AFrame version 1.6.0-->
  <script src="https://aframe.io/releases/1.6.0/aframe.min.js"></script>
  </head>
    <body>
    <a-scene>
      <a-box position="-1 0.5 -3" rotation="0 45 0" color="#4CC3D9"></a-box>
      <a-entity geometry="primitive: box;  width: 1; height: 1; depth: 1"
          material="color: red; shader: standard;"
          rotation="0 45 0" position="-1 1.7 -3"></a-entity>
      <a-sphere position="0 1.25 -5" radius="1.25" color="#EF2D5E"></a-sphere>
      <a-cylinder position="1 0.75 -3" radius="0.5" height="1.5" color="#FFC65D"></a-cylinder>
      <a-plane position="0 0 -4" rotation="-90 0 0" width="4" height="4" color="#7BC8A4"></a-plane>
      <a-sky color="#ECECEC"></a-sky>
    </a-scene>
  </body>
</html>
```

> [!NOTE]
> The point of view of the scene is set at the position of a virtual camera. If an `a-camera` is not provided, _AFrame_ will create one at the origin of the scene. The camera can be controlled using _W A S D_, and the default `looks-control` system can be activated by holding the left mouse button.

![Hello AFrame](https://github.com/vsigno/00WebXR/blob/main/assets/img/aframe00.jpg)

At the top of the `index.html` file, the _AFrame_ library is loaded. In the `body` of the page, the HTML tag `a-scene` defines the _AFrame_ scene. _AFrame_ is based on a [entity-component system](https://en.wikipedia.org/wiki/Entity_component_system): the scene contains a series of objects, called _entities_ `a-entity`. They could be generic or based on primitives (e.g. box, sphere, cylinder, plane and sky).

An `a-entity` by itself does not display anything. It is just a placeholder, a _general-purpose object_ that needs one or more components to define:

- its appearance (e.g. geometry, position, rotation, colour)
- its behaviour (e.g. animation, event listeners), and/or other functionality

For example, the primitive `a-box` can be written also as `a-entity geometry="primitive: box"`.

In addition to the standard console, it is possible to access an additional debug interface by pressing `Ctrl+Shift+Alt+i` (`Ctrl+Shift+Option+i on MacOs`). This custom interface can be used to control the scene, however, to save the values and update the code the external add-on [aframe-watcher](https://github.com/supermedium/aframe-watcher) is needed.

![Console Aframe](https://github.com/vsigno/00WebXR/blob/main/assets/img/aframe00b.jpg)