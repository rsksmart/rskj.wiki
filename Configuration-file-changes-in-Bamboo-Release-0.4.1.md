We are polishing our configuration files, this time we took out some entries which were exclusive to the _peer_ and put them in a more general context, i.e.:

 * `peer.discovery.bind.ip` is now `bind.address`, this the interface for binding peer discovery and the wire protocol as well
 * `peer.listen.port` is now `peer.port`, we took out the _listen_ context to make the port a direct configuration of the _peer_
 * `peer.external.ip` is now `public.ip`, this is the IP/hostname broadcasted for discovery
 * `rpc.host` is now `rpc.address`, this is the binding interface for the rpc server
 
Also we added the following configuration entry for increasing security:
 
 * `rpc.host` is the expected value in the *Host* header of an http request for RPC messages. This is mandatory whenever you use a wildcard in `rpc.address`

You may want to take a look at the [migration tool](https://github.com/rsksmart/rskj/wiki/Configuration-file-migration-tool) we develop for making the upgrade easier.