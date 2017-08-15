## Approach, Tech & Frameworks


### Approach
Both image manager and devices need to communicate to the server to exchange data. This is the implementation used to solve this issue:
1. As soon as a client connects the server assigns them an ID, a color, and a default image (just in case).
2. Then, once the devices are connected and decide on which color to display, they send an object back to the server. This object contains the data for the phone as a client, including `image`, `color`, `connection`, `position x`, `position y`, `width`, `height`, and `display`.
3. The server gets the object from the clients once they emit a function called `devices`. Here, they prepare a local object called `clientObj`, and once it's ready it orders the camera to recognize that device with those characteristics by triggering `getcolors`.
4. The image manager (camera and image selector) needs to recognize the devices by their color, position, width and height. To initiate this functionality, the Uploader component is available for use: you input a URL and when it's ready you can send the image to the phones.
5. Once an image is chosen, the app takes roughly four (4) seconds to recognize the position, and when it finishes it sends the object back to the clients.
6. Each object contains a modified position for the phones in respect of the camera view, so when the object is back to the device it is the client/device that decides how to scale and where to put the image.

### Note about ReactJS
Most of the time I had to code a local object or variable copying something that is sent; the case is that I cannot modify the state of the component in React because it creates conflict in their lifecycle, in consequence this breaks the app. These issues can come up in situations for the camera, since it's recording live and pushing data to `event.data`, the morphosis of the React state cannot keep up or re-render on time, causing a chaos.

TL;DR don't break it unless you know how to handle React lifecycle.

### Tech Needed
* **Multiple mobile devices (phones, tablets, etc)**. Laptops and other screens can be used too, however I have not tested with them yet, but it is possible.
* **Camera**. It can be a built in camera on a computer or another phone, but a common usb webcam is recommended because of its flexibility to move around.

### Development Frameworks
* **JavaScript/HTML/CSS**
* **ReactJS** is a powerful modular user-interface library that is robust and stable for web apps, specially on mobile. Instagram uses React Native for its crossplatform app, and the push notification benchmark was the one that made me choose the ReactJS version for speed on this project. For more on how React Native is implemented on Instagram, please visit this [case study](https://engineering.instagram.com/react-native-at-instagram-dd828a9a90c7).
* **Socket.io** is a manager that provides the server via websockets.
* **TrackingJS** was used for color and phone tracking on the live video feed.
* **Libraries** Other libraries such as _jQuery_ and _lodash_ were used to write this code faster, I'm not gonna lie.

### Diagram

![PAP Diagram](https://drive.google.com/open?id=0B5zy3ARus4EXM05yYVhSUE5oVTA)
In case the image doesn't show, here's the link to the diagram: [PAP Diagram](https://drive.google.com/open?id=0B5zy3ARus4EXM05yYVhSUE5oVTA)