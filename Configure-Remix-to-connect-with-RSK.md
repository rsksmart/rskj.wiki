Remix is a browser-based compiler and IDE that enables users to build contracts with Solidity language and to debug transactions.

To try it out, visit https://remix.ethereum.org.

![remix](https://github.com/rsksmart/rskj/wiki/img/remix/remix.png)

*For this module, it is supposed that you have an RSK node running. If not, you can read [this section to install one](https://github.com/rsksmart/rskj/wiki/Install-RskJ-and-join-the-RSK-Bamboo-Mainnet-Beta).*

Configure Remix to use it with RSK node:

1. Open Remix https://remix.ethereum.org.
2. In the _Run_ tab(right menu), select Environment -> _Web 3 provider_.
3. In the first pop up select _OK_.
4. In the second pop up insert your Web3 provider endpoint. For example: if you have a local RSK node listening to RPC methods in port 4444, you should write: `http://localhost:4444`. Then, select _OK_.

![remix provider](https://github.com/rsksmart/rskj/wiki/img/remix/provider.png)

5. You'll see your node's accounts and the chainId (in this case 33, an RSK RegTest node).

![remix connected](https://github.com/rsksmart/rskj/wiki/img/remix/connected.png)

Now your remix is ready to use!

> Important:
> If Remix is not connecting to your node:
> - Check CORS configuration. It can be full enabled using '\*'. 
> - Check RPC endpoints required. `personal` module is required!
>
> More about RPC and CORS [here](https://github.com/rsksmart/rskj/wiki/Configuration-file-reference#rpc).