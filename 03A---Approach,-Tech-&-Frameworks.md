## Approach, Tech & Frameworks

### Approach
Both image manager and devices need to communicate to the server to exchange data. This is the implementation used to solve this issue:
  Once the devices are connected and decide on which color to display, they send an. The image manager (camera and image selector) needs to recognize the devices by their color, position, width and height, and send it to the server.

### Tech Needed
* **Multiple mobile devices (phones, tablets, etc)**. Laptops and other screens can be used too, however I have not tested with them yet, but it is possible.
* **Camera**. It can be a built in camera on a computer or another phone, but a common usb webcam is recommended because of its flexibility to move around.

### Development Frameworks
* **JavaScript/HTML/CSS**
* **ReactJS** is a powerful modular user-interface library that is robust and stable for web apps, specially on mobile. Instagram uses React Native for its crossplatform app, and the push notification benchmark was the one that made me choose the ReactJS version for speed on this project. For more on how React Native is implemented on Instagram, please visit this [case study](https://engineering.instagram.com/react-native-at-instagram-dd828a9a90c7).
* **Socket.io** is a manager that provides the server via websockets.
* **TrackingJS** was used for color and phone tracking on the live video feed.
* **Libraries** Other libraries such as _jQuery_ and _lodash_ were used to write this code faster, I'm not gonna lie.