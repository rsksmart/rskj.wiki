# Comenzando con Smart Contacts

## Smart contract:
Una pieza de código que corre sobre una blockchain, constan de bytecodes y una interface JSON
los contractos se guardan en la blockchain como una trasacción
por lo tanto tienen un address único

## Solidity:
El principal lenguaje en el que se escriben los smartcontracts
https://github.com/ethereum/solidity
https://solidity.readthedocs.io/en/develop/

## EVM: 
La máquina virtual donde corren los contratos

## GAS: 
Es el costo de ejecutar un contrato, el gas se paga en ethers la relación gas / ether cambia dinámicamente
este costo se deduce de la cuenta que inicia la transacción
es posible poner un límite de gas a las transacciones para evitar gastos excesivos, por ejemplo, si hay un bug
https://ethereum.gitbooks.io/frontier-guide/content/costs.html

## DApps: 
Aplicaciones descentralizadas, es el nombre que también se le a los smart contracts.

## Cliente: 
Para poder publicar contratos es necesario ser parte de la red utilizando un cliente, en el caso de RSK necesitamos [descargar el cliente y correr el nodo localmente](/runningnode.md).

## Geth: 
Es un cliente que se conecta a una red Ethereum

## Testnet: 
Es una buena idea poner a punto nuestros contratos antes de publicarlos en la red productiva, para esto existe la Testnet, que es una red real idéntica a la productiva en la cual podemos hacer todas nuestras pruebas sin gastar Gas.

## Browser compiler: 
Existe un compilador en browser para no tener la necesidad de instalar un compilar Solidity en nuestra máquina
https://remix.ethereum.org

## TestRPC: 
Una blockchain en memoria que corre totalmente local y nos sirve para probar sin necesidad de conectarnos a una red real y esperar por la sincronización, el minado y demás
```javascript
npm install -g ethereumjs-testrpc
```

## Cómo empezar:
* browser compiler
* probar normal
* conectar a testrpc
* conectar a testnet

## Crear el primer contrato:
Para crear el primer contrato necesitamos:

Escribir el contrato en Solidity y utilizar un compilador para generar los Bytecodes y la interface
Publicar el contrato en una blockchain en forma de transacción

## Escribir el contrato:

Se puede escribir con cualquier editor de texto si bien existen diferentes herramientas para hacerlo:
### Browser compiler: un compilar en browser que permite también compilar y publicar
https://remix.ethereum.org

### Geth: es un cliente para Ethereum que permite también compilar => get => eth.compile.solidity("")
https://ethereum.gitbooks.io/frontier-guide/content/compiling_contract.html

### Otros editores:
* Atom
* Visual Studio 
* IntelliJ
* Visual Studio Code
* Vim
https://solidity.readthedocs.io/en/develop/

## Truffle: es un entorno que permite compilar, probar y publicar contratos, se puede conectar a Testnet, TestRPC, o cualquier red Ethereum
https://github.com/trufflesuite/truffle

Empezando con [Truffle](/truffle.md)


## Publicar: Los contratos se publican como transacciones en una red, no es una buena idea hacerlo sobre la red productiva por muchos motivos.
Existe una red read pública para hacer pruebas llamada Testnet, para utilizarla necesitamos un nodo conectado la red (por ejemplo correr Geth localmente)

```javascript
geth --testnet
```

podemos consultar el estado de la red [acá]( https://testnet.etherscan.io/)
para publicar nuestro contrato en Testnet vamos a necesitar tener saldo en nuestra cuenta

### Conseguir crédito en la Testnet:

http://faucet.ropsten.be:3001/
https://blog.b9lab.com/here-at-b9lab-we-just-built-a-faucet-on-the-ethereum-testnet-morden-fda93415e719



##Web3:
Una API que permite interactuar desde un browser con Ethereum











