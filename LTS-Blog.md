<JRW> Cross reference with conformance program and what has changed   
<Tim> Timeline for when this will be implemented   
<All> Update https://www.openmainframeproject.org/wp-content/uploads/sites/11/2019/07/Zowe-Conformance-Program-Test-Evaluation-Guide-20190730.pdf and get source from John and put in github ?   

## Why LTS ?

Zowe was first released in 2019 and since then, each month new and updated functions and features have been released.  Zowe is both a base product with function "out of the box" as well as a framework on top of which vendors, customers, and z/OS and open source hobbyists can build extensions.  

Each release of the z/OS component of Zowe replaces the previous install and requires reconfiguration as well as re-application of extension plugins.  Zowe was originally only available as a convenience build with a shell script installer.  Customers asked for an SMP/E distribution with maintenance being applied through PTFs similar to other z/OS software.  

Different products extending Zowe have started to ship their own Zowe distributions that they service by getting a new Zowe driver to bundle and install into their own independent and isolated file structure.  This means they have their own desktop and API layer surfacing their own function that doesn't include any other vendor's desktop plugins or API in the catalog. This goes against the grain of Zowe being a single integration platform where all offerings plug and play side by side in the same desktop and API catalog. 

## How does LTS address this ?

The Zowe Long Term Support (LTS) release is designed to tackle these problems, by providing a way that Zowe convenience builds can be applied on top of previous installs preserving all configuration information and all plugin extensions.  A particular Zowe convenience build which starts the clock for LTS will also be delivered through an SMP/E FMID with subsequent convenience builds being delivered as rollup PTFs.  A number of software vendors will also distribute these through their SMP/E receive order servers, as well as downloads being available on zowe.org.  With LTS, customers have the confidence that any customization and configuration of their Zowe instance will not be lost between updates, and that they can share a single Zowe across different extension offerings.  

A single Zowe will also be able to be launched multiple times with different configurations.  Vendors will have the confidence from LTS that their extensions will not encounter any breaking API changes when new releases are created, and that their customers will not have to reinstall the vendor Zowe configuration when a PTF is applied.

## Architectural legacy

Zowe installs most of its software into a USS file directory known as the runtime folder.  This contains the executable software, and it also contains data that varies from install to install with information such as ports, IP addresses, certificates, and other configuration data.  The configuration data is specified at install time through a .yaml file and during install copied across into the appropriate runtime files.

When a new install of Zowe is put on top of the runtime folder all previous configuration data is overwritten.  Because it is only able to be specified at install time the installer must start from scratch.  This means that maintenance through either a convenience build or SMP/E PTFs cannot be applied in a way that can be rolled back.

Static extensions to the API mediation layer can introduce APIs that appear on the API catalog and benefit from the reverse proxy and authentication capabilities of the API mediation layer.  These are introduced into Zowe with .yml files in the `api-mediation-layer/api-defs` runtime directory.  If a customer install takes a vendor product and extends their base Zowe with a vendor product by adding to this folder, because it is overwritten when an update of base Zowe is applied, they must reconfigure the extension each time.  

Extensions to the Zowe desktop are done by adding directories to the `zlux-app-server/plugins` folder in the Zowe runtime folder.  This folder is overwritten when a new Zowe build is installed on top of the existing build so the extensions need to be re-applied.

Data such as certificates, local persistent data from the Zowe desktop, logs, and other data that are held in the Zowe runtime folder will also be lost when an updated Zowe release is applied on top of an existing Zowe instance.

Because configuration data for ports, IP addresses, are held in the Zowe runtime folder it is not possible to launch a second Zowe instance from the same Zowe runtime on a different set of ports.  This means that each Zowe instance has to have its own runtime installed, rather than different instances sharing a single install.

## Solutions

With the LTS release Zowe has been re-architectured such that
* Configuration Data is held outside of the runtime folder in a instance.env file within an instance-dir folder.  This is created at initial install of the first Zowe and preserved during updates 
* The certificates have been moved out of the runtime folder in a new keystore directory that is not overwritten during updates of Zowe and can be shared between Zowe instances.  
* Static API definitions to the API mediation layer are defined in the instance-dir folder
* Plugins to the Zowe desktop are defined in the instance-dir folder
* The LTS release of Zowe will be distributed as an SMP/E with FMID of AZWE001.  Subsequent builds will be released as SMP/E PTFs. 

## How does this affect extenders of Zowe

### API   
Extenders of Zowe providing extensions to the API catalog through the static extension mechanism have written this by adding folders to the `zowe-runtime/api-mediation-layer/api-defs` folder.  This will still be supported but is deprecated, and may be removed in future.  This folder is overwritten when SMP/E PTFs are applied so the extensions are lost.  

The preferred technique is for the folder containing the static api extension .yml file to be held outside of the zowe-instance-dir and to have the zowe-instance.env file updated

### Zowe desktop
Extenders of Zowe providing plugins to the Zowe desktop have written this by adding folders to the `zlux-app-server/plugins' folder.  This will still be supported but is deprecated, and may be removed in future. This folder is overwritten when SMP/E PTFs are applied so the extensions are lost.  

The preferred technique is for the folder containing the plugins to be held inside of the zowe-instance-dir and outside of the zowe runtime directory

## How does this affect users of Zowe
Users installing Zowe will have an updated install experience where the configuration data is no longer specified before install.  The install needs to know the runtime folder and the instance folder, and the instance folder contains a configuration file zowe-instance.env that holds data related to runtime information (ports, IP addresses, subsystem names, ...) that can be set each time Zowe is launched.

More than one instance folder can be created with different configuration data, allowing the same Zowe install to be launched more than one, independently, with different configuration information.

The keystore containing the certificates is not held inside the Zowe runtime which allows it to be re-used across Zowe instances and to preserve the certificates and the keystore when Zowe is updated through PTFs

## How does this affect Zowe Conformance ?
A new proposal for Zowe conformance criteria will be published at the time when LTS is first implemented in 1Q 2020. That proposal will be circulated through the community and give all participating offerings the opportunity to review and surface any concerns with the proposed changes. One month from the time the proposal for vNext conformance criteria is published, the program will be implemented giving participating offerings the opportunity to be conformant on day 1. Once the new conformance program is implemented, participating offerings will have 60 days to re-certify before enforcement of the conformance marks will begin. 
    
