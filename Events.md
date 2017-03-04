

Events
-------------
the node.raumkernel emits some events you can use to get information when the system changes states or a media renderer was found or is available for play. 
Following events are available. You may click on each event to get a dteailed description

 - systemHostFound(_host) 
	> Will be triggerd when the raumfeld host was found in the network
	
 - systemHostLost()
	> Will be triggerd when the raumfeld host dissapears from the network. This may happen if the host is beeing shut down or looses the connection to the network
	
 - deviceListChanged(_deviceList)
	 > Occurs when one of  the device lists was changed. This happens when a renderer or media server is beeing found or was removed. the _deviceList paramter itself is a JSON Object. You may investigate it with the debugger. In fact its a JSON represantive of the raumfeld deviceList xml.
	 
 - mediaRendererAdded(_deviceUdn, _device)
	 > This event tells you that a 'normal' media render has been added. In fact this media renderer is not usable by the raumfeld system anymore because they do not want any other renderers to be used with their system. 
	 The _deviceUdn parameter is a string and gives the UDN of the device. The _device parameter is the device class/object itself.
	 
 - mediaRendererRaumfeldAdded(_deviceUdn, _device)
	 > Here we are informred that the system has found a usable raumfled media renderer (a real renderer not a virtual/zone renderer). In fact we do not have to use any of this renderers because all the most stuff can be made with the virtual renderers.  
	 The _deviceUdn parameter is a string and gives the UDN of the device. The _device parameter is the device class/object itself.
	 
 - mediaRendererRaumfeldVirtualAdded(_deviceUdn, _device)
	 > When this event is triggerd a "virtual media renderer" was found. A virtual media renderer is a "zone renderer" On this renderer most of the actions can be executed. The virtual renderer combines all renderes in a zone. So if we want to raise the volume on a zone we can use this renderer. Even if we want to raise the volume on a room renderer in the zone we can use the virtual renderer because it has methods for changing the room volumes. 
	  The _deviceUdn parameter is a string and gives the UDN of the device. The _device parameter is the device class/object itself.
	 
 - mediaServerAdded(_deviceUdn, _device)
	 > Will be called when a media server was found. Only non-raumfeld media servers trigger this event.
	 So in fact its nearly useless for controlling the raumfeld system 
	 
 - mediaServerRaumfeldAdded(_deviceUdn, _device)

 - mediaRendererRemoved(_deviceUdn, _name)
 - mediaRendererRaumfeldRemoved(_deviceUdn, _name)
 - mediaRendererRaumfeldVirtualRemoved(_deviceUdn, _name)
 - mediaServerRemoved(_deviceUdn, _name)
 - mediaServerRaumfeldRemoved(_deviceUdn, _name)
 - zoneConfigurationChanged(_zoneConfiguration)
 - rendererStateChanged(_mediaRenderer, _rendererState)
 - rendererStateKeyValueChanged(_mediaRenderer, _key, _oldValue, _newValue)


