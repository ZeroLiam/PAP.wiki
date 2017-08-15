#Camera Manager
## Setup
On this component, the basic structure is:
1. A constructor that has global variables for video, camera, context, video's width and height, a local object (from the device object from the server), and an image source.
2. In the same constructor, a state with the data (which will be the permanent object from the device data), another image source, and an approval for sendImage. Remember on [Approach, Tech & Frameworks](https://github.com/ZeroLiam/PAP/wiki/03A---Approach,-Tech-&-Frameworks) when I said that modifying the state can mess with React's lifecycle and the app? Well, after struggling with the image and trying to get to load for a canvas to make the alignment work, I realized that you **CANNOT** modify a state during a load callback.

> "TL;DR, *DO NOT* mess with React's lifecycle" - Young Liselot after not sleeping for a long time

## On Update Image
This is triggered by the upload/url component and starts the camera once we have the image loaded.

## Receiving/Sending Data to Server
Remember that you shouldn't mess with the lifecycle? Well, PROTIP: If you're making an ajax call or anything related to the server, this is done in the `componentDidMount` part of the lifecycle.

> "Comply with React's Lifecycle and your life will be better too" - Inner voice in my head
### More on React's Lifecycle

[React's Lifecycle on TutorialsP Point](https://www.tutorialspoint.com/reactjs/reactjs_component_life_cycle.htm). To me this is the best guide.

## Camera Tracker

Listen, this looks long but it isn't.

The function camtrack makes a `dummy` object (dummy as in dummy dolls, we talked about this in the server, don't get offended). This object contains the `position` and `size` for the colors to be tracked by the camera.

Here we finally use the TrackingJS component. A variable called `colors` is a ColorTracker that contains the magenta and cyan used by the app, and it's ready to capture everything on those tones on the camera view.

The `track` event creates the canvas and context to see where the phones are in the camera's view. For each event, it creates a box with the corresponding color and stores the size and position found on the camera.

After that, a 4.5 second timer is set to get the final positions from the devices. **Don't move the phones after this!** Once it's done, it sents the newly found data to the server, and the server sends it to the devices in order to display the image accordingly.

For more on the server, please go to the [server section](https://github.com/ZeroLiam/PAP/wiki/04---Server).

## Create Custom Color for Color and Object Tracking
You can create your own color and pass it to the Camera Tracker if you want. Since I was using more time in the alignment bug, I could not implement it but the function is written. Feel free to use it.

## Uploader component
This baby uses a url input and a send button to distribute the image chosen by the user to the devices. It can implement a feature for uploading files, it has the feature

## Reload Clients
Hey, if you wanna try again, just press this button to reload everyone connected.