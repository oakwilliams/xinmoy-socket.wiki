# 2.01 App\\Server
* Must inherit from `Xinmoy\Server\Server`.
## 2.01.1 Methods
```
App\Server::onWorkerStart($server, $worker_id)
```
Called when worker started.

**Parameters**
* **server**: server
* **worker_id**: worker id

**Return**
```
App\Server::onConnect($server, $fd, $reactor_id)
```
Called when connected.

**Parameters**
* **server**: server
* **fd**: file descriptor
* **reactor_id**: reactor id

**Return**
```
App\Server::onClose($server, $fd, $reactor_id)
```
Called when closed.

**Parameters**
* **server**: server
* **fd**: file descriptor
* **reactor_id**: reactor id

**Return**
```
App\Server::on<Type>($server, $fd, $reactor_id, $data)
```
Called when received a `<type>` message.

**Parameters**
* **server**: server
* **fd**: file descriptor
* **reactor_id**: reactor id
* **data**: data

**Return**
```
App\Server::close($fd)
```
Close.

**Parameters**
* **fd**: file descriptor

**Return**
```
App\Server::closeMany($fds)
```
Close many.

**Parameters**
* **fds**: file descriptors

**Return**
```
App\Server::send($fd, $type, $data = null)
```
Send.

**Parameters**
* **fd**: file descriptor
* **type**: type
* **data**: optional, data

**Return**
```
App\Server::sendError($fd, $e)
```
Send error.

**Parameters**
* **fd**: file descriptor
* **e**: exception

**Return**
```
App\Server::sendToGroup($group, $type, $data = null)
```
Send to group.

**Parameters**
* **group**: group
* **type**: type
* **data**: optional, data

**Return**
```
App\Server::sendToAll($type, $data = null)
```
Send to all.

**Parameters**
* **type**: type
* **data**: optional, data

**Return**