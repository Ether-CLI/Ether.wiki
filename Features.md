### Search:

Searches for available packages:

    ether search <name>
    
Example result:

```
Searching [Done]
Total results: 197
Not all results are shown.
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

vapor/vapor: A server-side Swift web framework.

vapor/fluent: Swift models, relationships, and querying for NoSQL and SQL databases.

vapor/sockets: Pure-Swift Sockets: TCP, UDP; Client, Server; Linux, macOS.

vapor/redis: Pure Swift Redis client.

matthijs2704/vapor-apns: Simple APNS Library for Vapor (Swift)

vapor-community/example: Starting point for using the Vapor framework.

vapor/leaf: An extensible templating language built for Vapor. 🍃

vapor/engine: HTTP, WebSockets, Streams, SMTP, etc. Core transport layer used in https://github.com/vapor/vapor

vapor/jwt: JSON Web Tokens in Swift by @siemensikkema.

vapor/toolbox: Simplifies common command line tasks when using Vapor

vapor/console: Swift wrapper for Console I/O

vapor/mysql: Robust MySQL interface for Swift

vapor-community/slack-bot: An example Slack Bot application built with Vapor in Swift.

vapor-community/postgresql: Robust PostgreSQL interface for Swift

vapor-community/forms: Brings simple, dynamic and re-usable web form handling to Vapor.

SwiftyBeaver/SwiftyBeaver-Vapor: SwiftyBeaver Logging Provider for Vapor, the server-side Swift web framework

vapor-community/postgresql-provider: PostgreSQL Provider for the Vapor web framework.

vapor-community/todo-example: An example implementation for http://todobackend.com

vapor-community/chat-example: Realtime chat example built with Vapor.

vapor/crypto: Cryptography modules (formerly CryptoKitten)
    
```

### Install

Installs a package with its dependencies:

    ether install <name>

Example output:

```
Installing Dependency [Done]
📦  10 packages installed
```

Package.swift:

```
dependencies: [
    .Package(url: "https://github.com/vapor/console.git", majorVersion: 2),
    .Package(url: "https://github.com/vapor/json.git", majorVersion: 2),
    .Package(url: "https://github.com/vapor/core.git", majorVersion: 2),
    .Package(url: "https://github.com/vapor/vapor.git", Version(2,0,2)) <=== Added Package
]
```

**Note:**

The install command has a rather interesting method of getting the proper package. Because you can have packages with the same name by different authors, Ether will run a search based on the argument you pass in and get the most stared result. If the name contains a slash (`/`), then the URL will created directly without a search like this:

    https://github.com/<NAME>.git

Note that this is case sensitive.

### Fix Install

Fixes the install process when an error occurs during `install`

    ether fix-install

Example Output:

```
This may take some time...
Fixing Installation [Done]
```

### Remove

Removes the package and its dependencies from the project:

    ether remove <name>
 
Example output:

```
Removing Dependency [Done]
📦  2 packages removed
```

### Update

Updates the packages. This only needs to be run if packages are manually added.

    ether update

Example output:

    Updating Packages [Done]

You can pass in the `--self` flag to update Ether to the latest version:

    ether update --self

Example output:

    Updating Ether [Done]

### Template

Saves the current state of the project as a template that can be used later when creating a new project.

    ether template <name>

Example output:

    Saving Template [Done]

### New

Creates a project. It can be a Swift package, a Swift executable, or a project from  a previously saved template.

    ether new <name>

Example output:

    Generating Project [Done]

### Version Latest

Sets all packages to their latest versions:

    ether version latest

Example output:

    Updating Package Versions [Done]

### Version All

Outputs the name of each package installed and its version

    ether version all

Example output:

```
Getting Package Data [Done]
Bits: v1.0.0
Console: v2.1.0
Core: v2.0.2
Debugging: v1.0.0
JSON: v2.0.2
Node: v2.0.4
```