__TODO:__ use [proto buffer](https://github.com/protocolbuffers/protobuf) instead of this class.

Reads config file ```src/main/resources/static/buildbots.txt``` and creates a list of data that is needed for initializing and running instances of ```BuildBotClient```. 

Each client requires a BuildBot name, an initial id from where to start fetching and a delay (request frequency) __in seconds__. 


The config file ```src/main/resources/static/buildbots.txt``` contains information about the BuildBots to fetch from.

```
BuildBot A info
BuildBot B info
```

The BuildBot info should be of the following form:
```
BuildBot name
initial id
delay
```

An example of the standard config file:
```
clang-x86_64-debian-fast
600
0
mlir-nvidia
600
0
llvm-clang-x86_64-win-fast
600
0
mlir-windows
600
0
```
