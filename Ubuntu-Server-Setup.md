I got Hansel running on a Ubuntu 14.04 DigitalOcean box.

SSH into your machine and follow these steps.

## Install Swift

Download the latest `3.0-DEVELOPMENT-SNAPSHOT`: https://swift.org/download/#latest-development-snapshots

    cd ~
    wget https://swift.org/builds/development/ubuntu1404/swift-DEVELOPMENT-SNAPSHOT-2016-03-01-a/swift-DEVELOPMENT-SNAPSHOT-2016-03-01-a-ubuntu14.04.tar.gz

Extract:

    tar xzf swift-DEVELOPMENT-SNAPSHOT-2016-03-01-a-ubuntu14.04.tar.gz
    mv swift-DEVELOPMENT-SNAPSHOT-2016-03-01-a-ubuntu14.04 swift

Add the Swift executable to your `PATH`:

    vim ~/.bashrc
    export PATH=/home/<USERNAME>/swift/usr/bin/:"{$PATH}"
    source ~/.bashrc

Install Swift's dependencies:

    sudo apt-get update
    sudo apt-get install clang libicu-dev

Sanity check:

    swift --version

## Create hansel application boilerplate

    mkdir HelloWorld
    cd HelloWorld

You just need to make two files:
    
``` swift
// HelloWorld/Sources/main.swift
import Hansel

let handler: Handler = { request in 
  return Response().html(
    d.div(
      d.h1("Hello world"),
      d.p("Your IP address is: \(request.ip)")))
}

Server(Batteries.logger(handler)).listen()
```

``` swift
// HelloWorld/Package.swift
import PackageDescription
let package = Package(
  name: "HelloWorld",
  dependencies: [
    .Package(url: "https://github.com/danneu/hansel.git", majorVersion: 0)
  ]
)
```

Build and launch the server:

    swift build --configuration release
    .build/release/HelloWorld --port 80

Your hansel app is now running on the internet. 

You should be able to navigate to `http://<SERVER_IP_ADDRESS>` and see it.