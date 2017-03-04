

Events
-------------
the node.raumkernel emits some events you can use to get information when the system changes states or a media renderer was found or is available for play. 
Following events are available.

 - systemHostFound(_host) 
	> Will be triggerd when the raumfeld host was found in the network
	
 - systemHostLost()
	> Will be triggerd when the raumfeld host dissapears from the network. This may happen if the host is beeing shut down or looses the connection to the network
	
 - deviceListChanged(_deviceList)
	 > 
	 
 - mediaRendererAdded(_deviceUdn, _device)
 - mediaRendererRaumfeldAdded(_deviceUdn, _device)
 - mediaRendererRaumfeldVirtualAdded(_deviceUdn, _device)
 - mediaServerAdded(_deviceUdn, _device)
 - mediaServerRaumfeldAdded(_deviceUdn, _device)

 - mediaRendererRemoved(_deviceUdn, _name)
 - mediaRendererRaumfeldRemoved(_deviceUdn, _name)
 - mediaRendererRaumfeldVirtualRemoved(_deviceUdn, _name)
 - mediaServerRemoved(_deviceUdn, _name)
 - mediaServerRaumfeldRemoved(_deviceUdn, _name)
 - zoneConfigurationChanged(_zoneConfiguration)
 - rendererStateChanged(_mediaRenderer, _rendererState)
 - rendererStateKeyValueChanged(_mediaRenderer, _key, _oldValue, _newValue)


