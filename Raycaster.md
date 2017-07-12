Raycasters allow the user to target elements in 3D space. However, a raycaster should support working with different controllers (or the lack of such) depending on the environment in which the WebVR application is opened in. 

In order to ensure an optimal experience on every device, regardless of the user's setup, CentroUI has a raycaster with a fallback mechanism in order to ensure that the user can interact with the application and its UI.

### Support
CentroUI's raycaster covers support for:
* **Controllers** - Vive, Oculus, Daydream, GearVR
* **Mouse input**
* **Gaze**

The raycaster first checks for the existence of a controller, if there is none connected, it checks for a functioning mouse. If none is found, it falls back to gaze control.

### Using CnRayCaster

In the `<project root>/vr/client.js` folder, import the `CnRayCaster` and `THREE.js` :

```
// vr/client.js

import CnRayCaster from "centro-ui/utilities/cn-raycaster";
import * as THREE from 'three'
```

In the `init` function, create a new `THREE.scene()`:
```
// vr.client.js

function init(bundle, parent, options) {
    const scene = new THREE.Scene();
    //...
}
```

Lastly, add the following options to  the `new VRInstance()` instantiation:
 - Add a `raycasters: []` array with the `CnRayCaster` in it and pass it the scene object.
 - Enable `cursorVisibility`
 - Set the project scene to be the scene that was added.

```
// vr.client.js
 //...

function init(bundle, parent, options) {
    // Initialize a new Scene
    const scene = new THREE.Scene();
    const vr = new VRInstance(bundle, 'YourProjectName', parent, {
         // Add a raycaster array and initialize the CnRayCaster
        raycasters: [
            new CnRayCaster(scene)
        ],
        // Enable cursor visibility
        cursorVisibility: "visible",

        scene: scene,
        ...options,
    });

 //...
}

```

*Congratulations!* You now have a raycaster that works on all devices and with all controllers!

![Oculus touch demo](https://gifyu.com/images/200w_d1e743b.gif)