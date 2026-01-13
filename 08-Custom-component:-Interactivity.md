A custom component can be used to interact with the scene using the mouse cursor or touch gestures. First of all we need to inform the `a-scene` that we are going to use the raycaster component only on the entities of [class](https://www.w3schools.com/html/html_classes.asp) `.collidable` and with origin from the mouse cursor

```html
<a-scene 
  xr-mode-ui="enabled:false" 
  renderer="antialias: true;
    colorManagement: true;
    logarithmicDepthBuffer:true;" 
  webxr="overlayElement:#dom-overlay;"
  mqtt="inputConnect:#mqtt-connect; inputDisconnect:#mqtt-disconnect"
  cursor="rayOrigin: mouse"
  raycaster="objects: .collidable">
```
And add a `class="collidable"` to the _imreddSensors_ and the _imreddSurfaces_ entities

```html
<a-entity
  id="_imreddSensors"
  class="collidable"
  clipping
  gltf-model="#imreddSensors"
  scale="1 1 1"
  position="0 -1.5 0"
  rotation="0 0 0"
></a-entity>
```
Finally, in the `custom-components.js` we can add our last custom AFrame component that will trigger the drawer to open when we slick on one of the surface and it will retrieve the data that we previously stored inside the model.

On the very top of the `custom-components.js` add the following global variable

```js
let jsonObj
let drawerOpen
```

Then add the new component

```js
 AFRAME.registerComponent("clickhandler", {
    init: function () {
      var el = this.el;
      var rayEl = document.querySelector("[raycaster]").components;
      //as soon as I click or tap, the follwoing function is running
      el.addEventListener("click", function (evt) {
        let intersects = rayEl.raycaster.intersectionDetail.intersections;
        if (intersects.length > 0) {
          for (var interObj of intersects) {
            var onRightSide = localPlane.distanceToPoint(interObj.point) > 0;
            if (onRightSide) {
              //if the object I click as name starting with suf_
              if (interObj.object.name.startsWith("suf_")) {
              console.log(interObj.object.name);
            
            // Store the relevant data in component properties
              this.selectedObject = interObj.object;
              console.log(this.selectedObject.userData);
              

              if(!this.selectedObject.userData.data){
                return}

              //open the drawer
              var Chkinput = document.getElementById("pure-toggle-right");
              Chkinput.click();
              drawerOpen = true;

              

              //run the function below and pass the object selected data
              this.updateDrawer(this.selectedObject.userData.data);
              }
              break; //this break the for loop, as we need just the first intersection
            }
          }
        }
      }.bind(this)); //to use the variable between functions, we use this standard js function
    },
    tick: function () {
      //this function happens every frame, but just if the drawer is open and if there is an object selected to avoid performance issue
      if (drawerOpen && this.selectedObject) {
        // Continuously update the drawer content with the latest data
        this.updateDrawer(this.selectedObject.userData.data);
    }},

    updateDrawer: function (data) {
      document.getElementById("spaceId").innerHTML = `Space: ${this.selectedObject.name}`;
      document.getElementById("temperature").innerHTML = `Temperature: ${data.temperature}&deg;C`;
      document.getElementById("humidity").innerHTML = `Humidity: ${data.humidity}%`;
      document.getElementById("co2").innerHTML = `CO<sub>2</sub>: ${data.co2} ppm`;
      document.getElementById("lights").innerHTML = `Light: ${data.light_on}`;
      document.getElementById("update").innerHTML = `Last Update: ${data.time}`;

    }

  });

```

As in the previous example we can add the component `clickhandler` to the main `a-entity` we want to interact with, in this case the _imreddSensors_ and the _imreddSurfaces_

```html
<a-entity id="_imreddSurfaces" 
  clipping 
  gltf-model="#imreddSurfaces" 
  scale="1 1 1" 
  position="0 -1.5 0" 
  rotation="0 0 0" 
  class="collidable" 
  clickhandler></a-entity>

<a-entity id="_imreddSensors" 
  clipping 
  gltf-model="#imreddSensors" 
  scale="1 1 1"
  position="0 -1.5 0" 
  rotation="0 0 0" 
  class="collidable" 
  clickhandler></a-entity>
```

![Final Result](https://github.com/vsigno/00WebXR/blob/main/assets/img/ws01-Final.jpg)