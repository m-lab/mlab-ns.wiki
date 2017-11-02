# mlab-ns Design Doc

## Introduction

M-Lab Naming Service (aka mlab-ns) is a distributed system based on Google AppEngine that ‘routes’ HTTP requests for tools hosted on M-Lab to the best server, according to different policies.
See this document for a list of requirements for mlab-ns
https://docs.google.com/document/d/1HipWaHmbE6P0dW4eoZb1p5pC8vaWXG8fapau2d2Lfpg/edit#heading=h.eiygbtl1au15

In a typical usage scenario, a user runs one of the measurement tools that are hosted on the M-Lab platform by clicking a link embedded within a web page or running a mobile app or a command-line app. The link points to the mlab-ns server hosted on Google AppEngine and includes the tool name e.g.:

http://mlab-ns.appspot.com/ndt

When the request arrives to mlab-ns, the geolocation of the user is automatically included in the HTTP headers by the Google AppEngine infrastructure. Note that the user is not required to consent to this information being sent. Finally, using this information, mlab-ns selects the best M-Lab server (according to various metrics) and redirects the user to the corresponding URL.
