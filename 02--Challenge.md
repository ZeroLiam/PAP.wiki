## Challenge
Basically, this project has three main enemies:

* **Time of update** between the image manager (the one that sends the image, by URL or file upload) and the devices.
  First, the devices need to be discoverable and be registered through the image manager to the server. It depends mostly in the time they connect to the localhost: once the connection is made, the phones trigger a signal to the camera to notify they are ready to be seen and receive the picture.
  The original implementation had a system of color flickering, but in this case I assign randomly one color between magenta and cyan (please see the [Approach, Tech, & Frameworks](https://github.com/ZeroLiam/PAP/wiki/03A---Approach,-Tech-&-Frameworks) section for further explanation).
* **Send and receive** data between devices, server, and image manager(camera).
  The process should be done in less than five seconds, or as soon the camera can detect the phone. Once this is done the server should have the data from the phones and their acknowledgement on the camera field view, concluding by sending the image to all of them.
* **Screen glare and outside light** makes difficult to identify the devices by making encoded color transitions.
  Finally, mobile systems have screens with internal light on them, which makes it difficult to recognize the  color flickering or color assignment on them because in the camera the colors get lost on the glare. This is still the biggest challenge to solve regardless of the model of the device.