![Arlo the Armadillo](https://vignette.wikia.nocookie.net/sonic/images/7/79/Arlothearmadillo.png)

The SONiC Management Framework provides mechanisms for configuring and operating the various functions of a SONiC switch. It also provides developers with a straightforward way to add new features.

The Management Framework supports an industry-standard style command line interface (CLI), as well as object-based administration via a REST interface and Google Network Management Interface (gNMI). 

# Documentation
In the initial "Arlo" release, the Management Framework supports the following features:
- Platform
- System
- Physical interfaces
- Access control lists (ACLs)
- Link layer discovery protocol (LLDP)

## Command reference
The [Command reference](https://github.com/project-arlo/sonic-mgmt-framework/wiki/Command-Reference) contains a comprehensive list of supported CLI commands.

## Object reference
The [Object reference](https://github.com/project-arlo/sonic-mgmt-framework/wiki/YANG-Object-Reference) contains the list of supported YANG objects. The current set of objects supported are from the [OpenConfig project](https://github.com/openconfig/). 

## Feature testing
The [Feature testing](https://github.com/project-arlo/sonic-mgmt-framework/wiki/Feature-Testing) contains general descriptions of the testing performed on the various features supported in the Arlo release.