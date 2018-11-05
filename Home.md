# Table of contents

 - [Overview](#overview)
 - [Development](#development)
   - [Modules](#modules)
 	 - [Commons](#commons)
 	 - [DisGover](#disgover)
 	 - [DAPoS](#dapos)
 - [Design Approach](#design)
 - [Getting Started with Disgo](#getting_started)
   - [Run](#run)
     - [Dev Box](#dev_box)
     - [As Service with Docker](#docker)
     - [As A Stand-Alone Service](#run_service)
     - [Configuration](#configuration)
 - [Develop](#develop)
   - [protoc](#protoc)
   - [Development tools](#development_tools) 
 - [Migrating a Disgo Node to become a Delegate](#run_as_delegate)
 - [Packages](#packages)
   - [Base Disgo Package](base_package) 
   - [Core Package](core_package) 
   - [Other directories](other_directories) 
     - [helper-files](helper) 
     - [config](config) 


# Welcome to disgo!

Boogie down with Dispatch Labs as we build **disgo**, the initial Golang implementation of the Dispatch protocol. If you're a developer interested in submitting pull requests, let's party like it's 1975.

<a name="overview"></a>
## Overview

The best place to begin with understanding Dispatch is [the whitepaper](https://dispatchlabs.attach.io/rJoHHA0Ez), but we'll give some cliffs notes here. The Dispatch protocol is built with 3 core principals in mind:

- Dispatch is scalable.
	> Using our own DAPoS consensus, we can achieve high transaction throughput, with no transaction fees

- Dispatch is backwards-compatible with Ethereum smart-contracts and the **EVM**.
	> By using a modified version of the EVM, Dispatch the Dispatch protocol is compatible with most Dapps currently under development
	
- Dispatch handles lots data.
	> Most business logic involves data too big to fit in a shared ledger. We extend the functionality of Ethereum smart-contracts to support accessing big off-chain data we call *artifacts*

<a name="configuration"></a>
### Configuration

Disgo's configuration is accessible from config/config.json. If is possible to set the local node's ports for HTTP access and the API port.

#### Rate Limiting

Disgo uses traffic volume to determine how long Hertz spent to perform a transaction is locked up. The range goes from 1 second to 24 hours. It is possible to configure the rate limits for testing purposes. The defaults are

```json
   "rateLimits": {
      "epochTime": 1538352000000000000,
      "numWindows": 240,
      "txPerMinute": 600,
      "avgHzPerTxn": 13162215217
   }
```

* epochTime is the size of each window where traffic is measured. The default is one minute in nanoseconds. For reference, one second is 1000000000 nanoseconds.
* numWindows are the number of windows considered when determining which direction traffic is headed. It is defaulted to 4 hours of 1 minute windows.

There is a base Hertz value below which the time that Hertz is locked up will remain 1 second. To determine this value we use the formula: *txPerMinute * avgHzPerTxn*.

<a name="development"></a>
## Development

Disgo is still in Testnet Alpha development. We are an open-source project and encourage community contribution! We're excited to talk to developers and will happily help curious engineers get aquatinted with the code base. Curious minds are encouraged to email us at devs@dispatchlabs.io.

If you're not a developer, but still want to follow along, check out our [development blog](https://medium.com/dispatchlabs/tagged/development) for weekly updates.

<a name="api"></a>
### API

The Disgo API is organized around [REST](https://en.wikipedia.org/wiki/Representational_state_transfer). To learn more about our API check out our [[API Reference]].

<a name="modules"></a>
### Modules
The disgo repository is composed of several smaller "building block" [[modules]]. The goal is to create usable components of common blockchain architectures, so future blockchain projects don't have to start from scratch.   

<a name="commons"></a>
#### [Commons](https://github.com/dispatchlabs/disgo/wiki/Commons)
[Commons](https://github.com/dispatchlabs/disgo/tree/master/commons) contains the common code that multiple components depend on. All projects in the repository depend on Commons.

<a name="disgover"></a>
#### [DisGover](https://github.com/dispatchlabs/disgo/wiki/Disgover)

[DisGover](https://github.com/dispatchlabs/disgo/tree/master/disgover) is our node discovery module. Built using libp2p, disgovery should solve the distributed system bootstrapping problem of finding other nodes in the network. Eventually, we'll expand on this module to support the discovery of non-node entities, like artifacts.

<a name="dapos"></a>
#### [DAPoS](https://github.com/dispatchlabs/disgo/wiki/Dapos)

The Dispatch protocol is built using a novel *Delegated Asynchronous Proof-of-Stake* consensus algorithm called DAPoS. The [dapos](https://github.com/dispatchlabs/disgo/tree/master/dapos) repo is the modular implementation of the consensus implemented in Go. 

<a name="DVM"></a>
#### [DVM](https://github.com/dispatchlabs/disgo/wiki/DVM)
The [DVM](https://github.com/dispatchlabs/disgo/tree/master/dvm)(Dispatch Virtual Machine) handles our state and transaction execution. It is backwards compatible with the EVM(Ethereum Virtual Machine). This is where our smart contracts live.


<a name="design"></a>
## Design Approach

One of the most important decisions is to ensure that the system is simple to develop on and flexible enough to change direction or have multiple options for the different components of the system.

The approach to accomplishing this was to use builder patterns to specify things like: the protocol to use for communication in the system or which algorithm to use for particular operations.

The individual components of the overall system are "pluggable". The intent is to make it possible to use these components individually, or pick and choose which ones to use, and avoid monolithic code.

<a name="getting_started"></a>
## Getting Started with Disgo

### ![](https://storage.googleapis.com/material-icons/external-assets/v4/icons/svg/ic_info_outline_black_24px.svg) Disgo is the Dispatch Node
__Run this code to be part of the best business enabling, open-source chain on the planet. Period.__

<a name="run"></a>
### ![](https://storage.googleapis.com/material-icons/external-assets/v4/icons/svg/ic_directions_run_black_24px.svg) Run

- Install `Go` for your platform. The 1-2-3 steps are [here](https://github.com/dispatchlabs/samples/tree/master/golang-setup)

<a name="dev_box"></a>
##### Dev Box
-`go get github.com/dispatchlabs/disgo`   
-`cd ~/go/src/github.com/dispatchlabs/disgo`   
-`go run main.go`    

<a name="docker"></a>
##### As Service with Docker
```
$ docker-compose build
$ docker-compose up -d
```
View log output:
```
$ docker logs --tail=400 disgo-service
```

<a name="run_service"></a>
##### As A Stand-Alone Service
- `go get github.com/dispatchlabs/disgo`
- `cd $GOPATH/src/github.com/dispatchlabs/disgo`
- `go build`
- `sudo mkdir /go-binaries`
- `sudo mv ./disgo /go-binaries/`
- `sudo cp -r ./config /go-binaries/`
- `sudo nano /etc/systemd/system/dispatch-disgo-node.service`

```shell
[Unit]
Description=Dispatch Disgo Node
After=network.target

[Service]
WorkingDirectory=/go-binaries
ExecStart=/go-binaries/disgo -asSeed -nodeId=NODE-Seed-001 -thisIp=35.227.162.40
Restart=on-failure

User=dispatch-services
Group=dispatch-services

[Install]
WantedBy=multi-user.target
```

- `sudo useradd dispatch-services -s /sbin/nologin -M`
- `sudo systemctl enable dispatch-disgo-node`
- `sudo systemctl start dispatch-disgo-node`
- `sudo journalctl -f -u dispatch-disgo-node`
- `sudo systemctl daemon-reload` if you change the service

<a name="develop"></a>
## ![](https://storage.googleapis.com/material-icons/external-assets/v4/icons/svg/ic_code_black_24px.svg) Develop

<a name="protoc"></a>
##### protoc (used for gRPC bindings in Disgover & DAPoS)
- Install [protoc](https://github.com/google/protobuf/releases) compiler manually or by homebrew 
 - `$ brew install protobuf`
- Install `protoc-gen-go plugin`: 
 - `go get -u github.com/golang/protobuf/protoc-gen-go`
- Build Go bindings from `.proto` file. 

```
For Disgover component:  
  $ cd dispatchlabs/disgover
  $ protoc --go_out=plugins=grpc:. proto/disgover.proto

For DAPoS component:  
  $ cd dispatchlabs/dapos
  $ protoc --go_out=plugins=grpc:. proto/dapos.proto
```

<a name="development_tools"></a>
##### Development tools
- Use [GoLand](https://github.com/dispatchlabs/samples/tree/master/docker-debug-go-goland) or [VSCode](https://github.com/dispatchlabs/samples/tree/master/docker-debug-go-vscode)

VS Code
- `mkdir .vscode`
- `cp helpers-files/vscode-launch.json .vscode/launch.json`

<a name="run_as_delegate"></a>
## Migrating a Disgo Node to become a Delegate

First, this is section is only for the Alpha release as the Election cycle for Delegates has not yet been completed. (Testnet 2.0 has set delegates, this will not effect that)

- Setup a Disgo Node - see `Setting up a the Disgo Node` above

- If you are updating your previous Node, please remove `config/config.json` and save your changes.  A new `config/config.json` will be generated and then you will be able to put your changes back in. 

- In this section of the JSON 

- ` "IsDelegate": false` - Set this to "true"
- `"DaposDelegates": [
    "test-net-delegate-1",
    "test-net-delegate-2",
    "test-net-delegate-3",
    "test-net-delegate-4"
  ],`  - This is for reference `

- `  "NodeId": ""` - Set your NodeId to a unique name.  Do NOT use a name from the DaposDelegates list above

- Restart your node.  It's now a Delegate



<a name="packages"></a>
## Packages

<a name="base_package"></a>
#### Base Disgo Package
The base package only contains main.go to start the Disgo node.

<a name="core_package"></a>
#### Core Package
The core package has the base startup functionality for the disgo node.  It provides the code to start the services and register the transport protocols to use.  It also defines which HTTP endpoints to expose at runtime along with the HTTP handlers that have the communication and request/response logic.

 - **server.go** is the entry point to starting the node.  It includes all of the configuration setup registering services and startup of services to listen for requests.  The server is started by calling the NewServer function which provides a handle to the server. [View the GoDocs for details](https://godoc.org/github.com/dispatchlabs/disgo/core#NewServer)
 - **api.go** registers the http endpoints to expose at runtime. [View the GoDocs for details](https://godoc.org/github.com/dispatchlabs/disgo/core#Api)
 - **bootstrap.go** reads in the config file and sets up all of the encryption requirements. If the required key files do not already exist in the config directory, bootstrap will generate all of the required files.  [View the GoDocs for details](https://godoc.org/github.com/dispatchlabs/disgo/core)
 - **pingpongservice** is useful test code that allows for validating the communication between nodes.  There is an exposed endpoint in api.go for calling this service and validating communication.

<a name="other_directories"></a>
## Other directories
 The other directories under Disgo are not runtime packages. These directories contain files for automating the setup of environments or assist in testing features. A brief description is provided for each.

<a name="helper"></a>
#### helper-files
 - **curls** directory contains curl commands that can be used to test a running disgo node from the command line.  The JSON could also be pasted into something like postman to do the same tests.
 - **docker** directory contains docker files for running disgo in a docker container. We are running these inside a Kubernetes cluster to easily manage multiple instances.
 - **config json** files are default configuration files to use in a Kubernetes cluster
 - **run-kubernetes-nodes.sh** does what you would expect. We want to make it easy for anyone to be able to spin up their own Kubernetes cluster and run with it!

<a name="config"></a>
#### config

This directory is created the first time you start the Disgo node.  As mentioned above, the bootstrap.go code will persist encryption keys and a configuration JSON file that dictates some of the behavior of the node when running.  This directory is expected to only be created once unless of course it is deleted. For an example of modifying the config file to run locally as a delegate see the section [Migrating a Disgo Node to become a Delegate](#run_as_delegate) above.

 
