# 1. Types of Extensions

- [User with existing server surfaces its capabilties through Zowe](#Onboard)

## Onboard
** The onboarder has a server ACME installed outside of Zowe with an existing REST API, and existing web UI pages **
This is likely to be an address space on z/OS.  Possible patterns of wanting to exploit Zowe's capabilities are:

CLI - Provide a CLI plugin with a ACME profile and an ACME group that operates independently from other CLI groups   
    - Provide a CLI plugin that surfaces ACME commands through a --zowe profile so calls ACME server behind the gateway (future pattern not currently supported by CLI)   
UI  - Provide an MVD plugin so web UI pages served by the ACME server can be launched in iFrames in the MVD desktop   
    - Provide an MVD plugin with that is an angular/react plugin  

API