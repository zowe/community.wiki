## Background

Zowe uses symantec versioning for its release numbering.  <Major Version>.<Minor Version>.<Patch Version>, see [Understanding the Zowe releases](https://docs.zowe.org/stable/troubleshoot/troubleshoot-zowe-release.html#zowe-releases).

The March 2020 release of Zowe the beginning of the Active Long Term Support phase for Zowe v1.  
The z/OS components were made available as an SMP/E distribution with the FMID of AZWE001 with the version 1.9.0 release, and subsequent releases of Zowe have updated the minor version, up to 1.20 that was made available in March 2021.  These are provided as program temporary fixes (PTFs) to allow customers to install them on top of the original 1.9.0.  They are rollup PTFs, so each release replaces the previous one in its entirety on disk, apart from exception of configuration data that can be re-used between releases.  

The Zowe command line interface also entered active LTS in March 2020.  It does not have a z/OS component and is released on-line at npmjs.com <how often> and a tgz made available to coincide with the z/OS component release for distribution zowe.org.  

Prior to Zowe v1 LTS there was a conformance program for vendors to certify their software as being compatible with Zowe.  This became the Zowe 2019 conformance program and there were 22 badges issued. https://www.openmainframeproject.org/projects/zowe/conformance/2019-2.  When v1 conformance began all of these were contacted to ask for v1 conformance.  One year later 6 of these have not yet submitted for v1 conformance.  There are 46 v1 conformance badges between 5 vendor companies.  

Within active LTS the Zowe API must remain functional, so that for a vendor who has achieved a v1 conformance badge in March 2020 their extension remains functional in March 2021 (and beyond) installed on a v1 base. 

Within v1 LTS seven updates were made to the Zowe conformance program for APIML and Zowe Desktop but they were not breaking changes, so they introduced new best practices way for vendors to exploit new Zowe functionality.  This occurred with single-sign-on, API gateway path formatting, and more...  

## Major version change

A major version change begins with the current release of vNext, e.g v2 current LTS.  After a period of around six months this may be rolled over to become v2 active LTS, and the previous release becomes maintenance.  The active LTS release would become the frequently updated software and the maintenance release would have fewer updates.  During current LTS the vNext codebase can be iterated without APIs being hardened (until active LTS starts), the conformance program can begin being edited with vendor feedback, although badge submission can't occur until the APIs have hardened to allow for freedom to innovate.

### Considerations

- Conformance program.  How will v2 conformance affect the vendors who have achieved v1 conformance ?
- SMP/E.  The current FMID is AZWE001.  Version two would be AZWE002.  A different base would mean isolation from v1 so APIML, Zowe Desktop apps would be on either v1 or v2 base
- Marketing.  A v2 is often associated with a major splash or headline that can be used to promote its availability.  Rather than "breaking API now here" being the tagline, v2 could/should be concurrent with a major piece of end user function to attract attention and compel users and vendors to want to begin adoption.  

## Client and Server

The Zowe CLI and Zowe Explorer are desktop client installs.  Could they go to v2 and the z/OS components remain at v1 ?  Issues:

- CLI authentication uses API token based auth for single sign-on.  Would v2 client need to remain working with v1 APIs and these need to be backward compatible ?  This is also known as n+/-2 where the APIs can only be changed across this range of client -> server interopability


  