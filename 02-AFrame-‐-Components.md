HTML attributes (or components in AFrame) are used to extend _AFrame_ functionalities. For example, by adding the inbuilt component `stats` to the `a-scene` it is possible to overlay some useful information about the scene, such as frames per second, the number of textures and triangles and other performance values. The component `xr-mode-ui="enabled: false"` is used to disable the XR button on the bottom right corner of the scene.

```html
<a-scene stats xr-mode-ui="enabled:false"></a-scene>
```

> [!NOTE] 
> Each _component_ can have additional properties. E.g. the _xr-mode-ui_ component has a property `enabled` that accepts values _true_ and _false_. Additional properties are defined by a [schema](https://aframe.io/docs/1.6.0/introduction/writing-a-component.html#schema-and-api), before the registration of the component. More information on AFrame components [here](https://aframe.io/docs/1.6.0/introduction/writing-a-component.html#example-hello-world-component).

![Add stats to the scene and remove the XR button](https://github.com/vsigno/00WebXR/blob/main/assets/img/aframe01.jpg)

An _AFrame_ scene can be embedded in any web page using the component `embedded`. We just need to set the size of the `a-scene` element in the CSS of the page (between the `style` element in the `head` of the page or in an external CSS)

```html
<style>
  a-scene {
    height: 60vh;
    width: 50vw;
  }
</style>
```

The `embedded` component needs to be added to the `a-scene`. It is possible to wrap the entire `a-scene` in a DIV element if we need more control over the composition of the web page

```HTML
<body>
  <div id="myEmbeddedScene">
    <a-scene embedded stats xr-mode-ui="enabled: false" >
      <!-- ... -->
    </a-scene>
  </div>
</body>
```

> [!NOTE]
> it is possible to wrap the entire `a-scene` in a DIV element if we need more control over the composition of the web page

To control the FOV (field of view) and height of the point of view we need to define a `a-camera` element.

- Just before the end of the AFrame `a-scene` add a `a-camera`
- add the components
  - `fov=60`
  - `position="0 2 0"`

```HTML
<!-- ... -->
<a-camera fov="60" position="0 2 0"></a-camera>
<!-- ... -->
```

![New FOV and embedded scene](https://github.com/vsigno/00WebXR/blob/main/assets/img/aframe01b.jpg)

> [!NOTE]
> multiple `a-scene` can be displayed in the same page using the embedded component and correct CSS styling.