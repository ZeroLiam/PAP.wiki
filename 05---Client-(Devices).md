# Client (Devices)

This is what is shown in `localhost:3000`. The devices should connect directly to this.

## Constructor
The constructor here is simple: three general variables to keep track of the scale of the image (should be outside of the state, because, again, **DO NOT** mess with React's lifecycle), and a state with an object for the data to be exchanged.

## componentDidMount - Where the magic happens

### On Connect
Here a local object gets the server preset once it's connected. The part `socketio.id` generates an ID of client, then send its to the server. It changes every time a new connection happens, even in refresh of the page. Don't worry, the ID is unique and the server pops out the clients that leave and keeps a track of them. The new ID is matched with its properties when the refresh happens and connects again to the server.

### Set Data
This is the one that prepares the object with all its properties and sends it to the camera over the server. Once the camera tracks the properties, the server is the one that matches those properties with the corresponding ID from the client, which is made by this part on the client.

### Set Position
After the camera identifies the device and the server resolves who is who, then this is the one that gets the updated object.

On `newDataState` is when the state of the client actually changes. Here, all the data received from the camera manager over the server updates the state characteristics, and `this.setState` transfer that data to the state object.

### Should Reload?
This triggers the window reload once the button for reload is clicked on the camera manager.

### Disconnect
In here, the state is cleared and it's ready for a new set of data. This is **very** important because the socket id gets popped out from the list on the server, so to make sure it doesn't have a conflict on a new connection it is healthy to clear the object on disconnect.

## Render, Scale, Position
Based on the data received, the client makes the render, scale and position for the image.

### Render Function
When the window is loaded, the object `maindiv` is created with the size of the viewport of the browser. This is important to display in full screen the image and the color on connection.

The new size, scale, and position are calculated here, then passed to the object `imgdiv`. This object creates the CSS with the new properties to display the image accordingly to size and position on the final render.

The clients have at the end only two `div`s, all the magic happens in the React lifecycle and the server.

Want to contribute? Collaborate and let me know if you can improve this project!