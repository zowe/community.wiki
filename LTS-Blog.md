## Why LTS ?

Since Zowe was first released in 2019 it has been released each month with new and updated function and features.  Zowe is both a base product with function "out of the box" as well as a framework on top of which vendors, customers, and z/OS and open source hobbyists can build extensions.  Each release of Zowe replaces the previous install and requires reconfiguration as we as re-application of desktop and static API extension plugins.  

Different products extending Zowe also tend to ship their own Zowe distributions that they service by getting a new Zowe driver to bundle.  This means they have their own desktop and API layer surfacing their own function that doesn't include any other vendor's desktop plugins or API in the catalog. This goes against the grain of Zowe being a single integration platform where all offerings plug and play side by side in the same desktop and API catalog. 

## Architectural legacy

Discuss how the plugins and static definitions and configuration data were created

The Zowe Long Term Support release is designed to tackle these problems, by providing a way that Zowe convenience builds can be applied on top of previous installs preserving all configuration information and all plugin extensions.  A particular Zowe convenience build which starts the clock for LTS will also be delivered through an SMP/E FMID with subsequent convenience builds being delivered as rollup PTFs.  A number of software vendors will also distribute these through their SMP/E receive order servers, as well as downloads being available on zowe.org.  With LTS customers have the confidence that any customization and configuration of their Zowe instance will not be lost between updates, and that they can share a single Zowe across different extension offerings.  A single Zowe will also be able to be launched multiple times with different configurations.  Vendors will have the confidence from LTS that their extensions will not encounter any breaking API changes when new releases are created, and that their customers will not have to reinstall the vendor Zowe configuration when a PTF is applied"

Presenters:  Joe,  Bruce,  Sean,  Petr 