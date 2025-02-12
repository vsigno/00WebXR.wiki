To change the position of the cross-section, we can use the keys `1` and `2`. However, this approach can be improve by incorporating a GUI (Graphic User Interface) to the visualisation that allow us also to control the direction of the cross section.

It is important to remember that the context in which the model is display and the rest of the web page is different. Fortunately, A-Frame offers a built-in component that allows you to overlay HTML code within the WebGL context.

In this section we also going to setup another feature of the page that we will need later: a slide Drawer

### Pure Drawer

There are several ways of creating a drawer using various web technologies. In this example, we are using one solution that is based exclusively on CSS, [pure-drawer](https://mac81.github.io/pure-drawer/).

The first step is to download the [pure-drawer.css](https://github.com/mac81/pure-drawer/blob/master/src/css/pure-drawer.css) and create a new `stylesheet` named `style.css`, and place both of them in the head of the index.

The content of the `style.css` will be the following:

```css
/*Menu Text*/

.container-content{
    overflow: auto;
    height: calc(100vh - 100px);
    margin-top: 100px;
  }
  .title-menu{
    margin: 0px 15px 0 15px;
    font-family: 'Inter';
    font-style: normal;
    font-weight: 700;
    font-size: 40px;
    line-height: 48px;
    color: #FFFFFF;
    text-shadow: 0px 4px 4px rgba(0, 0, 0, 0.25);
  }

  .red-text{
    color: rgb(241, 64, 64);
  }
  .white-text{
    color: white;
  }

  .subtitle-menu::first-line{
    
    line-height: 30px;
  }
  .subtitle-menu{
    margin: 0px 15px 0 15px;
    font-family: 'Inter';
    font-style: italic;
    font-weight: 400;
    font-size: 18px;
    line-height: 22px;
    color: #FFFFFF;
    text-shadow: 0px 4px 4px rgba(0, 0, 0, 0.25);
  }
  
  .content-menu{
    margin: 23px 15px 23px 15px;
    font-family: 'Inter';
    font-style: normal;
    font-weight: 400;
    font-size: 18px;
    line-height: 28px;
    color: #FFFFFF;
  }

  /* unvisited link */
a {
  text-decoration: none;
  color: #1FC08E;
  font-weight: 700;
}

/*  link red */
a:link {
  color: #1FC08E;
  font-weight: 700;
}

/* visited link green */
a:visited {
  color: #1FC08E;
}

/* mouse over link hotpink*/
a:hover {
  color: #1FC08E;
}

/* selected link blue */
a:active {
  color: #1FC08E;
}
```


```html
<!-- Styles -->
  <link rel="stylesheet" type="text/css" href="resources/css/pure-drawer.css" />
  <link rel="stylesheet" type="text/css" href="resources/css/style.css" />
```

Next, we need to modify the HTML to accommodate the drawer, its content, and the A-Frame scene.

The basic structure for the drawer is as follows (as from he [documentation](https://mac81.github.io/pure-drawer/documentation.html))

```html
<div class="pure-container" data-effect="pure-effect-slide">
    <input type="checkbox" id="pure-toggle-right" class="pure-toggle" data-toggle="right" />
    <label class="pure-toggle-label" for="pure-toggle-right" data-toggle-label="right">
        <span class="pure-toggle-icon"></span>
    </label>

    <div class="pure-drawer" data-position="right">
        Put your off canvas content here
    </div>
    <div class="pure-pusher-container">
        <div class="pure-pusher">
            Put your site content here
        </div>
    </div>
    <label class="pure-overlay" for="pure-toggle-right" data-overlay="right"></label>
</div>
```

Our placeholder and the rest of the page will look like this

```html
<body style="margin : 0px; overflow: hidden;">
    <div class="pure-container" data-effect="pure-effect-slide">
        <input type="checkbox" id="pure-toggle-right" class="pure-toggle" data-toggle="right" />
        <label class="pure-toggle-label" for="pure-toggle-right" data-toggle-label="right">
            <span class="pure-toggle-icon"></span>
        </label>
        <div class="pure-drawer" data-position="right">
            <div class="container-content">
                <p class="title-menu"> IMREDD<span class="red-text"> Data</span></p>
                <p class="subtitle-menu">A WebXR Dashboard for Building Data </p>
                <p class="content-menu">
                <p id="spaceId" class="content-menu">Space: </p>
                <p id="temperature" class="content-menu">Temperature: </p>
                <p id="humidity" class="content-menu">Humidity: </p>
                <p id="co2" class="content-menu">CO<sub>2</sub>: </p>
                <p id="lights" class="content-menu">Light: </p>
                <p id="update" class="content-menu">Last Update: </p>
                <br />
                </p>
            </div>

        </div>
        <div class="pure-pusher-container">
            <div class="pure-pusher">

              <a-scene xr-mode-ui="enabled:false" renderer="antialias: true;
                colorManagement: true;
                physicallyCorrectLights: true;
                logarithmicDepthBuffer:true;">
                    <a-asset>
                        <a-asset-item id="imredd" src="resources/models/IMREDD_Draco.glb"> </a-asset-item>
                        <a-asset-item id="imreddSurfaces" src="resources/models/IMREDD_Surfaces.glb">
                        </a-asset-item>
                        <a-asset-item id="imreddSensors" src="resources/models/IMREDD_Sensors.glb">
                        </a-asset-item>
                    </a-asset>

                    <a-entity id="container">
                        <a-entity id="_imredd" clipping gltf-model="#imredd" scale="1 1 1" position="0 -1.6 0"
                            rotation="0 0 0"></a-entity>

                        <a-entity id="_imreddSurfaces" clipping gltf-model="#imreddSurfaces" scale="1 1 1"
                            position="0 -1.5 0" rotation="0 0 0"></a-entity>

                        <a-entity id="_imreddSensors" clipping gltf-model="#imreddSensors" scale="1 1 1"
                            position="0 -1.5 0" rotation="0 0 0"></a-entity>
                    </a-entity>
                    <a-sky color="#304FB5"></a-sky>
                    <a-entity camera look-controls="enabled:false" orbit-controls="
              dampingFactor:0.1; 
              target: 0 0 0; 
              minDistance: 5; 
              maxDistance: 80.8; 
              initialPosition: 25 25 25;
              rotateSpeed:0.5">
                    </a-entity>
                </a-scene>
   
</div>
        </div>
        <label class="pure-overlay" for="pure-toggle-right" data-overlay="right"></label>
    </div>
</body>
```


![Open Drawer](https://github.com/vsigno/00WebXR/blob/main/assets/img/aframe06b.jpg)