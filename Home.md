# Networking in Haxe

Creating clients and servers can often be a complex task. I'm hoping that hxnet can help you simplify the creation of networked code.

## Example Echo Server

Let's say you want to create a basic telnet echo server. We can do so by extending the Telnet protocol and overriding the `lineReceived` function.

```haxe
class Echo extends hxnet.protocols.Telnet
{

	override private function lineReceived(line:String)
	{
		writeLine(line);
	}

	static public function main()
	{
		var server = new hxnet.tcp.Server(new hxnet.base.Factory(Echo), 4000);
		server.start();
	}

}
```

The main function creates an instance of a TCP server (port 4000) and uses the base Factory class to create a new instance of Echo for every client connection. Then it calls `start` which is a shortcut for listening on a port and updating infinitely.

## Example Client

You may want to connect to a server to retrieve data. By default hxnet blocks on all connections which can be a problem with gui applications because it will lock up the rendering. We can fix that by setting `blocking` to false.

```haxe
class Client extends hxnet.protocols.Telnet
{

	override private function lineReceived(line:String)
	{
		trace(line);
	}

	static public function main()
	{
		var client = new hxnet.tcp.Client();
		client.protocol = new Client(); // set the protocol we want to use
		client.connect("localhost", 4000);
		client.blocking = false; // important for gui clients

		while (true)
		{
			client.update();
			// add application logic here
		}
	}

}
```