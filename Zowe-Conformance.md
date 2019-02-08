# 1. Types of Extensions

- [User with existing server surfaces its capabilties through Zowe](#Onboard)

## Onboard
** The onboarder has a server ACME installed outside of Zowe with an existing REST API, and existing web UI pages **
This is likely to be an address space on z/OS.  Possible patterns of wanting to exploit Zowe's capabilities are:

**CLI**  
Provide a CLI plugin with a ACME profile and an ACME group that operates independently from other CLI groups   
**UI**      
Provide an MVD plugin so web UI pages served by the ACME server can be launched in iFrames in the MVD desktop    
Provide an MVD plugin with that is an angular/react plugin served by the zLUX server, talking to ACME APIs (noIFrame)   
**API**   
Provide an API catalog entry for ACME's REST APIs.  
Discoverable / SSO  

Boxnote with Conformance Template: (https://ibm.box.com/s/401s4s2rdpkgxekhu53zpe3ss53b2jlk)