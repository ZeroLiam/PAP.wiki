# Installation
## Requisites
1. On your terminal, install NodeJS [via package manager](https://nodejs.org/en/download/package-manager/) or by [download](https://nodejs.org/en/download/).
2. After installing Node, install npm by following their [guide online](https://www.npmjs.com/get-npm)
3. Finally, clone the PAP repo like on the following part.

## With the repo
 1. Git clone the project on your terminal `git clone https://github.com/ZeroLiam/PAP.git`
 2. First, go to the server on `PAP/socketio-server/`. Do an NPM install to make sure you have all the resources needed to run it. Use `npm install --save-dev`.
 3. Second, go to the `PAP/phoneaspixelweb/` directory. Do the same NPM install (`npm install --save-dev`) on this folder.
 4. **_LISTEN!_** As soon as you do it, and in order to avoid errors when running the app, go to the `package.json` file and modify the line
 ```javascript
    "start": "react-scripts start"
 ```
 with
 ```javascript
    "start": "node node_modules/react-scripts/scripts/start.js start"
  ```
  5. Once this is done, go to the folder for the server (`PAP/socketio-server/`) and run
  ```javascript
     node ws_server.js
  ```
  6. In another terminal window or tab, go to the react app (`PAP/phoneaspixelweb/`) and run
  ```javascript
     npm start
  ```
  7. When it opens the browser, you'll see the whole background with a color. That's fine, that means that a client was created, however, we need to go to the image/camera-manager to preset an image to send to the phones. To do so, go to `localhost:3000/cam`.
  8. On your phone(s), type `your.server.computer.ipaddress:3000` on a browser and put them in front of the camera view.
  9. You're ready to play!