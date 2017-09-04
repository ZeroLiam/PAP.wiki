# Server
## Require

The server needs `express`, `http`, and `socket.io` modules for starters. It also has a `config` object with the host, port, and protocol needed to assemble the connection.

## REMEMBER TO CHANGE THE `host` ON THE CONFIG OBJECT TO SEE THIS PROJECT/SERVER RUNNING!
For example, on `src/lib/config.js` and in the `config` object of the server, have the following setup:

```@javascript
const config = {
    host: 'your.machine.ipaddress.here',
    port: '3001', //or any port you want
    protocol: 'echo-protocol'//to receive/send strings, objects, json, etc
}
```

Variables for objects are needed for the camera, another from devices/clients, and a test image url just in case the url uploaded fails.

The server also generates a random color and sends it to the client once it's connected. TrackingJS also provides a way to register a new color, something that I tried to implement but that's another beast to tame, and I was using my time to make the alignment work. Feel free to extend this feature.

## On connection
* Makes an object assigning an ID, a color from `getRandomPresetColor()`, a `connected: true` notification, a message, and just in case, a predetermined image, then it sends it back to the client who connected.

It has the following listeners for the devices and the camera:

### Set Data
* Sends the generated data to the specific client id by accessing to the list of clients connected.

### Disconnect
* On disconnect it pops the client out of the list of clients for the camera, so we don't have the problem of the app breaking because a minion was gone with the wind.

### Get Colors
* Instead of a request, this actually sends all the updated devices to BigBro™ (a.k.a. the camera manager).
* Once the camera recognizes them, it sends back an object updated with `width`, `height`, `position` to this server. I called it `dummy` as in `dummy dolls` for all the devices, and it sends back the object from the camera to the device.
Seriously, I don't want to offend your device.

### On reloadClients
* A button on the camera url is available in case you want to try again with more phones, other positions, or even a new image, this function reloads all the clients including the camera.

## Simple?
I think so, but if you know a better way, again, feel free to do so.
