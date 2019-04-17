Splunk3d wiki: Install/test details will go here. See screenshots below!

## Description
Splunk3D will provide 3D visualizations from Splunk search data and events. It will use procedural generation techniques (via seedable PRNG) to generate object properties - textures, shapes, etc - such that a given source or event type will be visually recognizable. Ultimately, the result should be a 3D display from which one could draw lots of information at a glance: "Lots of lava balls means lots of firewall denies", for example.

Most of the input-to-3D pipeline was already written for StageGhost (aka DronesoundTV - see [repository](https://github.com/diemastermonkey/stageghost)), so I need only connect that code to Splunk, and provide an interface and conduit between user and the visualization.

## Setup
* Probably not ready for you to replicate, yet. But...
* Make sure your Splunk, and Splunk Javascript SDK (w/Node.js) are working
* Also required: JQuery, Three.js, Tween.js
* Note: You can probably use your own webserver instead of Node
* Set Splunk server/creds in splunk3d.html, near line 100 (later, a form will be provided)

## Demo clips (d/l only)
https://github.com/diemastermonkey/splunk3d/blob/master/screenshots/splunk3d-dev-demo-001.ogv

## Screenshots
![](https://github.com/diemastermonkey/splunk3d/blob/master/screenshots/Screenshot%20from%202019-04-17%2000-40-22.png)
![](https://github.com/diemastermonkey/splunk3d/blob/master/screenshots/Screenshot%20from%202019-04-16%2010-45-30.png)
![](https://github.com/diemastermonkey/splunk3d/blob/master/screenshots/Screenshot%20from%202019-04-15%2012-59-47.png)
![](https://github.com/diemastermonkey/splunk3d/blob/master/screenshots/Screenshot%20from%202019-04-15%2013-01-38.png)
![](https://github.com/diemastermonkey/splunk3d/blob/master/screenshots/Screenshot%20from%202019-04-15%2013-03-21.png)
![](https://github.com/diemastermonkey/splunk3d/blob/master/screenshots/Screenshot%20from%202019-04-15%2013-04-13.png)
![](https://github.com/diemastermonkey/splunk3d/blob/master/screenshots/Screenshot%20from%202019-04-15%2013-10-13.png)

