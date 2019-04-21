Splunk3d wiki: Install details pending. Screenshots/video below!

## Description
Splunk3D will turn Splunk search results into 3D visualizations. It will use procedural generation techniques (via seedable PRNG) to generate object properties - textures, shapes, etc - such that sources and events will be visually recognizable. Ultimately, the result is an informative 3D display: "Lots of lava balls shooting out of a green pool? Must be many firewall denies from new sources today", for example.

Most of the input-to-3D pipeline is already written (for StageGhost aka DronesoundTV - see [repository](https://github.com/diemastermonkey/stageghost)), so I need only connect that to Splunk, and provide an interface and conduit between user and visualization.

## Setup
* Possibly ready to replicate, but may lack proper licenses
* Make sure your Splunk, and Splunk Javascript SDK (w/Node.js) are working
* Also required: JQuery, Three.js, Tween.js (included)
* Set server/creds in splunk3d.html, near the top (later, a form will be provided)
* Note: You can probably use your own webserver instead of Node

## Demo clip (download only)
https://github.com/diemastermonkey/splunk3d/blob/master/screenshots/splunk3d-dev-demo-002.ogv

## Screenshots
![] (https://github.com/diemastermonkey/splunk3d/blob/master/screenshots/Screenshot%20from%202019-04-21%2010-58-25_Legend_Simple_1.png)
![](https://github.com/diemastermonkey/splunk3d/blob/master/screenshots/Screenshot%20from%202019-04-18%2019-23-12.png)
![](https://github.com/diemastermonkey/splunk3d/blob/master/screenshots/Screenshot%20from%202019-04-18%2019-30-39.png)
![](https://github.com/diemastermonkey/splunk3d/blob/master/screenshots/Screenshot%20from%202019-04-17%2000-40-22.png)
![](https://github.com/diemastermonkey/splunk3d/blob/master/screenshots/Screenshot%20from%202019-04-16%2010-45-30.png)
![](https://github.com/diemastermonkey/splunk3d/blob/master/screenshots/Screenshot%20from%202019-04-15%2013-01-38.png)
![](https://github.com/diemastermonkey/splunk3d/blob/master/screenshots/Screenshot%20from%202019-04-15%2013-03-21.png)
![](https://github.com/diemastermonkey/splunk3d/blob/master/screenshots/Screenshot%20from%202019-04-15%2013-10-13.png)

