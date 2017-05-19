# Geth

## Comandos

### Conectarse a una red
Por defecto Geth se conecta a la red Ethereum productiva, podemos cambiar este comportamiento

Conectar a tesnet

geth --testnet 

Conectar y seleccionar un directorio particular para descargar la blockchain

geth --testnet --fast --datadir F:\ethereum

Minar

geth --testnet --fast --datadir F:\ethereum --mine

Crear una cuenta

geth --testnet --fast --datadir F:\ethereum account new 

Habilitar comandos RPC (para Web3)

geth --rpc  --rpccorsdomain="*" console 2>> geth.log

Utilizar la consola

geth --testnet --fast --datadir F:\ethereum --rpc --rpccorsdomain="*" console 2


### desbloquear una cuenta
web3.personal.unlockAccount(eth.accounts[0])
web3.personal.unlockAccount(eth.coinbase)


## Instalación
### Instalación en Linux

### Instalación en Windows

### Instalación en MacOS


