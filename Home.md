Welcome to the node-raumkernel wiki!


Available events on the raumkernel object

systemHostFound                    function(_host)              
systemHostLost                     function()                   
deviceListChanged                  function(_deviceList)        
mediaRendererAdded                 function(_deviceUdn, _device)
mediaRendererRaumfeldAdded         function(_deviceUdn, _device)
mediaRendererRaumfeldVirtualAdded  function(_deviceUdn, _device)
mediaServerAdded                   function(_deviceUdn, _device)
mediaServerRaumfeldAdded",           function(_deviceUdn, _device)
mediaRendererRemoved",               function(_deviceUdn, _name)  
mediaRendererRaumfeldRemoved",       function(_deviceUdn, _name)  
mediaRendererRaumfeldVirtualRemoved",function(_deviceUdn, _name)  
mediaServerRemoved",                 function(_deviceUdn, _name)  
mediaServerRaumfeldRemoved",         function(_deviceUdn, _name)  
zoneConfigurationChanged",             function(_zoneConfiguration) 
rendererStateChanged",               function(_mediaRenderer, _rendererState)             
rendererStateKeyValueChanged",       function(_mediaRenderer, _key, _oldValue, _newValue) 


Where is the data stored


How to do action on renderers
