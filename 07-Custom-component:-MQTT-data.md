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
            logarithmicDepthBuffer:true;" 
  webxr="overlayElement:#dom-overlay;"
  mqtt="inputConnect:#mqtt-connect;inputDisconnect:#mqtt-disconnect">
```

Once the address of the broker and the topic to subscribe to are defined, we can test the connection and observe the received message logs in the console.
The received data can be utilized to control the model itself. In this case, we will use the data to change the colour of the floor in various rooms based on the level of CO2.

In the `custom-componet.js`, we need to modify the _mqtt_ by adding a new function `co2Sense` after the `stopMqtt`. We are going also to change the `startMqtt` in this case as the name of the sensors and the name of the rooms are not the same so we will map them using a `key,value` dictionary

```js
[more code]

startMqtt: function (client) {
    client.subscribe("TOPIC/TO/SUBSCRIBE/#"); //use # to the root of the topic

//Let's find the model of the surfaces
let modelElement = document.querySelector("#_imreddSurfaces");

//create an array with all the rooms/surfaces
let rooms = modelElement.object3D.children[0].children;

//for each room, if the name start with suf_ create a new name (to match the MQTT data)
//ideally the MQTT message and the name of the room will match

let roomCounter = 1;
let dictRooms=new Map(); //create a Map key value for the rooms 

rooms.forEach((room) => {
  if (room.name.startsWith("suf_")) {
    let paddedCounter = String(roomCounter).padStart(2, '0'); // ensures to format with 2 digits
    let roomKey = `room_sensor_${paddedCounter}`; //this is the name of the sensor in the MQTT topic
    dictRooms.set(roomKey,room) //add an entry in the dictionary
    roomCounter++}}) //plus 1 for the counter

//console.log(dictRooms);

  client.on("message", (topic, message) => {
      //Called each time a message is received
      console.log("Received message:", topic, message.toString());
       if (topic.includes("TOPIC/TO/SUBSCRIBE")) { //no # here
          this.co2Sense(topic,message,dictRooms); //pass the topic, the message and the dictionary
      }
    });
  },

stopMqtt: function (client) {
      client.end(true);
      console.log("connection closed");
    },

co2Sense: function (topic,msg,dictRooms) {
//Room key from topic
  const roomKey = topic.split("/").pop(); //keep the last part of the topic

//Look up the mesh in the dictionary
  const room = dictRooms.get(roomKey);
  if (!room) {
    console.log("No room mesh for key:", roomKey);
    return;
  }

//Parse the message received
  let jsonObj = JSON.parse(msg.toString());
       
///Create a D3 Function to change the colour of the model depending on the value received      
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

// Clone the material of the room (all the rooms have the same material so they need to be clone to change the colour individually)
  let newMaterial = room.material.clone();
   newMaterial.color.fromArray(
      colorScaleFunction(parseInt(jsonObj.co2)) //use the co2 to change the colour, other values, by adjousting the domain, can be used
    );

 newMaterial.clippingPlanes = [localPlane]; //clipping plane need to be added again
    room.material = newMaterial; //apply the new material to the room
    room.userData.data=jsonObj; //add the entire message to the userData field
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