A custom component can also be used to interface with other JavaScript libraries, for example [MQTT.js](https://github.com/mqttjs/MQTT.js).

To start, add the _MQTT.js_ script in the head of the _index.html_

```html
<head>
<!--AFrame version 1.7.0-->
  <script src="https://aframe.io/releases/1.7.0/aframe.min.js"></script>
<!--Orbit Control-->
  <script src="https://unpkg.com/aframe-orbit-controls@1.3.2/dist/aframe-orbit-controls.min.js"></script>
<!--MQTT.js 4.3.7-->
  <script src="https://unpkg.com/mqtt@4.3.7/dist/mqtt.min.js"></script>
  <script src="./resources/js/custom-components.js"></script>

<!-- Styles -->
    <link rel="stylesheet" type="text/css" href="resources/css/pure-drawer.css" />
    <link rel="stylesheet" type="text/css" href="resources/css/style.css" />
</head>
```

Then, in the `custom-components.js`, create a new component

```js
AFRAME.registerComponent("mqtt", {
  schema: {
    inputConnect: { type: "selector" },
    inputDisconnect: { type: "selector" },
  },

  init: function () {
    this.data.inputConnect.addEventListener("click", (event) => {
      //Create a new client with ID of the marker
      client = mqtt.connect("ws://MQTT BROKER:8080");
      client.on("connect", () => {
        console.log("Connected");
        this.startMqtt(client); //if connected, subscribe to the topics
      });
      client.on("error", (error) => {
        console.log(error);
      });
    });
    this.data.inputDisconnect.addEventListener("click", (event) => {
      this.stopMqtt(client);
    });
  },

  startMqtt: function (client) {
    client.subscribe("TOPIC/TO/SUBSCRIBE");

    client.on("message", (topic, message) => {
      //Called each time a message is received
      console.log("Received message:", topic, message.toString());
    });
  },
  stopMqtt: function (client) {
    client.end(true);
    console.log("connection closed");
  },
});
```

The [schema](https://aframe.io/docs/1.5.0/introduction/writing-a-component.html#defining-properties-with-the-schema) is used for passing data from the HTML to the component. In this case, the _schema_ is used to pass the IDs of the two radio buttons (alternatively, it is possible to pass the IDs of two _box entities_).
The [init](https://aframe.io/docs/1.5.0/core/component.html#init) method is triggered as soon as the scene is ready. When the user selects a radio button, an event is fired ant it decides whether to connect or disconnect from the MQTT broker. If the connection is successful, the function `startMqtt` subscribe to the topic and retrieve the data from it. The `stopMqtt` function is used to close the connection with the Broker.

We are going to use the same GUI used above to control this component. To the `section` add a new `fieldset`

```html
<fieldset style="border-radius: 1em">
  <legend>MQTT</legend>
  <input type="radio" id="mqtt-connect" name="mqtt" value="connect" /><label
    for="mqtt-connect"
  >
    Connect
  </label>
  <input
    type="radio"
    id="mqtt-disconnect"
    name="mqtt"
    value="disconnect"
    checked
  /><label for="mqtt-disconnect"> Disconnect</label>
</fieldset>
```

Finally, we can add the component _mqtt_ to the `a-scene` by also adding the radio buttons of the new fieldset as `inputConnect` and `inputDisconnect` of the component schema

```html
<a-scene 
  xr-mode-ui="enabled:false" 
  renderer="antialias: true;
            colorManagement: true;
            physicallyCorrectLights: true;
            logarithmicDepthBuffer:true;" 
  webxr="overlayElement:#dom-overlay;"
  mqtt="inputConnect:#mqtt-connect;inputDisconnect:#mqtt-disconnect">
```

Once the address of the broker and the topic to subscribe to are defined, we can test the connection and observe the received message logs in the console.
The received data can be utilized to control the model itself. In this case, we will use the data to change the colour of the floor in various rooms based on the level of CO2.

In the `custom-componet.js`, modify the _mqtt_ by adding a new function `co2Sense` after the `stopMqtt` and, in the `startMqtt`, a call to the function `co2Sense`

```js
[more code]

startMqtt: function (client) {
    client.subscribe("TOPIC-SUBSCRIBE");
  
    client.on("message", (topic, message) => {
        //Called each time a message is received
      console.log("Received message:", topic, message.toString());
      if (topic.includes("TOPIC-SUBSCRIBE")) {
          this.co2Sense(message);
      }
    });
  },
stopMqtt: function (client) {
      client.end(true);
      console.log("connection closed");
    },

co2Sense: function (msg) {
    let jsonObj = JSON.parse(msg.toString());
      
      
  const colorScaleFunction = d3
  .scaleThreshold()
  .domain([450, 525, 600, 675, 750, 850])
  .range([
    [105 / 255, 179 / 255, 76 / 255],  // Green
    [170 / 255, 204 / 255, 51 / 255],  // Yellow-green
    [250 / 255, 183 / 255, 51 / 255],  // Yellow
    [255 / 255, 140 / 255, 51 / 255],  // Orange
    [255 / 255, 80 / 255, 51 / 255],   // Red-orange
    [255 / 255, 13 / 255, 13 / 255]    // Red
  ]);
//Let's find the model of the surfaces
let modelElement = document.querySelector("#_imreddSurfaces");
      console.log(modelElement.object3D);
//create an array with all the rooms/surfaces
let rooms = document.querySelector("#_imreddSurfaces").object3D.children[0].children;
console.log(rooms);

//for each room, if the name start with suf_ create a new name (to macht the MQTT data)
//ideally the MQTT message and the name of the room will match
let roomCounter = 1;
rooms.forEach((room) => {
  if (room.name.startsWith("suf_")) {
    let roomKey = `room${roomCounter}`;
    console.log(room.name);
  // if the MQTT message contains the name of the room
  if (jsonObj[roomKey]) {
    // Create a new material for the room
    let newMaterial = room.material.clone();
    newMaterial.color.fromArray(
      colorScaleFunction(parseInt(jsonObj[roomKey].co2))
    );

    // Assign the new material to the room
    newMaterial.clippingPlanes = [localPlane];
    room.material = newMaterial;
    //GLTF has a UserData field that we can fill with custom data.
    room.userData.data=jsonObj[roomKey]

  }
    roomCounter++;
  }
});
        },
  });

```

Before running this component we need to import the new function `colorScaleFunction` from the [D3js Library](https://d3js.org/), therefore we need to add it to the _head_ `index.html` just before the _MQTT_ one

```html
<!--D3.js-->
<script src="https://d3js.org/d3.v7.min.js"></script>
<!--MQTT.js 4.3.7-->
<script src="https://unpkg.com/mqtt@4.3.7/dist/mqtt.min.js"></script>
```

![D3 surfaces](https://github.com/vsigno/00WebXR/blob/main/assets/img/ws01-04.jpg)