## Background

Zowe uses symantec versioning for its release numbering.  <Major Version>.<Minor Version>.<Patch Version>, see [Understanding the Zowe releases](https://docs.zowe.org/stable/troubleshoot/troubleshoot-zowe-release.html#zowe-releases).

The March 2020 release of Zowe the beginning of the Active Long Term Support phase for Zowe v1.  
The z/OS components were made available as an SMP/E distribution with the FMID of AZWE001 with the version 1.9.0 release, and subsequent releases of Zowe have updated the minor version, up to 1.20 that was made available in March 2021.  These are provided as program temporary fixes (PTFs) to allow customers to install them on top of the original 1.9.0.  They are rollup PTFs, so each release replaces the previous one in its entirety on disk, apart from exception of configuration data that can be re-used between releases.  

The Zowe command line interface also entered active LTS in March 2020.  It does not have a z/OS component and is released on-line at npmjs.com <how often> and a tgz made available to coincide with the z/OS component release for distribution zowe.org.  

Prior to Zowe v1 LTS there was a conformance program for vendors to certify their software as being compatible with Zowe.  This became the Zowe 1029 