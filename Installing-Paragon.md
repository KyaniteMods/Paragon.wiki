## Installation
Latest versions: ```fabric-2.1.0-1.19x``` & ```forge-2.1.0-1.19x```
### Repository (add to repositories)
````gradle
maven {
    name = "Modrinth"
    url = "https://api.modrinth.com/maven"
    content {
        includeGroup "maven.modrinth"
    }
}
````
### Fabric (remove include if you dont want Paragon packed into your jar)
````gradle
include modImplementation("maven.modrinth:paragon:fabric-version")
````
### Forge
````gradle
implementation fg.deobf('maven.modrinth:paragon:forge-version')
````
If using Architectury, use the Fabric implementation in common build.gradle.