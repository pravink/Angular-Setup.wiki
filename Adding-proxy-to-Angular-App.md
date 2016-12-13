Welcome to the Angular-Setup wiki!
Add below in bower.rc
{
  "directory" : "bower_components",
   "registry": "http://bower.herokuapp.com",
  "proxy":"http://XBBLM4A:Sept@2016@proxy.pershing.com:8080/",
  "https-proxy":"http://XBBLM4A:Sept@2016@proxy.pershing.com:8080/",
    "strict-ssl": false,
  "shallowCloneHosts": [
    "git.bnymellon.net",
    "dev-gitlab.bnymellon.net"
  ]
}