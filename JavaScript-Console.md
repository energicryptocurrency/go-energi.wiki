Energi Node implements **a javascript runtime environment (JSRE)** that can be used in either interactive (console) or non-interactive (script) mode.

Energi's Node Javascript console exposes the full web3 JavaScript Dapp API and the admin API.

## Interactive use: the JSRE REPL Console
The Energi CLI `energi3` is a JavaScript console (**a Read, Evaluate & Print Loop** = REPL exposing the JSRE), which can be started with the `console` or `attach` subcommand. The `console` subcommands starts the Energi3 node and then opens the console. The attach subcommand will not start the Energi3 node but instead tries to open the console on a running Energi3 instance.

```
$ energi3 console
$ energi3 attach
```
 
The attach mode accepts an endpoint in case the Energi3 node is running with a non default ipc endpoint or you would like to connect over the rpc interface.

```
$ energi3 attach ipc:/some/custom/path
$ energi3 attach http://191.168.1.1:39796
$ energi3 attach ws://191.168.1.1:39795
```
 
Note that by default the Energi3 node doesn't start the http and websocket service and not all functionality is provided over these interfaces due to security reasons. These defaults can be overridden when the `--rpcapi` and `--wsapi` arguments when the Energi3 node is started, or with admin.startRPC and admin.startWS.

If you need log information, start with:

```
$ energi3 --verbosity 5 console 2>> /tmp/energi3.log
```
 
Otherwise mute your logs, so that it does not pollute your console:

```
$ energi3 console 2>> /dev/null
```
 
or

```
$ energi3 --verbosity 0 console
```
 
Energi3 has support to load custom JavaScript files into the console through the --preload argument. This can be used to load often used functions, setup web3 contract objects, or ...

```
energi3 --preload "/my/scripts/folder/utils.js,/my/scripts/folder/contracts.js" console
```
 
## Non-interactive use: JSRE script mode
It's also possible to execute files to the JavaScript interpreter. The console and attach subcommand accept the --exec argument which is a javascript statement.

```
$ energi3 --exec "eth.blockNumber" attach
```
 
This prints the current block number of a running Energi3 instance.

Or execute a local script with more complex statements on a remote node over http:

```
$ energi3 --exec 'loadScript("/tmp/checkbalances.js")' attach http://123.123.123.123:39796
$ energi3 --jspath "/tmp" --exec 'loadScript("checkbalances.js")' attach http://123.123.123.123:39796
```
 
Use the `--jspath <path/to/my/js/root>` to set a libdir for your js scripts. Parameters to `loadScript()` with no absolute path will be understood relative to this directory.

You can exit the console cleanly by typing exit or simply with CTRL-C.

## Caveat
The Energi3 JSRE uses the Otto JS VM which has some limitations:
* "use strict" will parse, but does nothing.
* The regular expression engine (re2/regexp) is not fully compatible with the ECMA5 specification.
Note that the other known limitation of Otto (namely the lack of timers) is taken care of. Energi3 JSRE implements both `setTimeout` and `setInterval`. In addition to this, the console provides `admin.sleep(seconds)` as well as a "blocktime sleep" method `admin.sleepBlocks(number)`.

Since `web3.js` uses the [`bignumber.js`](https://github.com/MikeMcl/bignumber.js) library (MIT Expat Licence), it is also autoloaded.

## Timers
In addition to the full functionality of JS (as per ECMA5), the Energi3 JSRE is augmented with various timers. It implements `setInterval`, `clearInterval`, `setTimeout`, `clearTimeout` you may be used to using in browser windows. It also provides implementation for `admin.sleep(seconds)` and a block based timer, `admin.sleepBlocks(n)` which sleeps till the number of new blocks added is equal to or greater than `n`, think "wait for n confirmations".
 
# Management APIs
Beside the official [DApp API](https://github.com/energi3/wiki/wiki/JSON-RPC) interface the Energi3 node has support for additional management API's. These API's are offered using [JSON-RPC](http://www.jsonrpc.org/specification) and follow the same conventions as used in the DApp API. The Energi3 package comes with a console client which has support for all additional API's.
[The management API has its own wiki page](https://github.com/energi3/wiki/Management-APIs).
