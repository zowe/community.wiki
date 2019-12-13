# The Zoweian
### December 2019

## Get Ready for Long Term Support (LTS) 
Heading into 2020 the focus of the Zowe squads is to prepare for a version 1 Long Term Support (LTS) release.  This will be a Zowe v1 driver that can be upgraded with subsequent releases without any breaking changes.  For a customer or software vendor who is extending Zowe using its APIs they can be confident that their offering built on top of the LTS will remain functional throughout all drivers released after the LTS.  The current planned LTS will be Zowe 1.10.

For its z/OS distribution, each month a Zowe release is created as a convenience build that can be installed using USS scripts.  As part of 1.10 LTS release Zowe will be available as an SMP/E distribution with an FMID of AZWE001.  Subsequent releases will continue to be distributed as convenience builds and for SMP/E customers made available as PTF releases.  To support LTS an upgraded Zowe release (through either convenience or SMP/E PTF) must preserve any customized configuration, API or desktop extensions.  An updated version of the Zowe conformance program will be made available and any software vendors who have build, or are building, Zowe extensions should engage with the Zowe community for early drivers and playbacks.

One of the themes of the LTS release is security. The blogs [Zowe API security](https://medium.com/zowe/zowe-api-security-securing-the-open-mainframe-1b31e1889909) and [Zowe CLI](https://medium.com/zowe/zowe-cli-token-authentication-mfa-and-sso-b88bca3efa35) both discuss the current capabilities and future plane for issues such as single-sign-on (SSO, multi-factor-authentication (MFA) and Zowe's use of JSON Web Tokens (JWT).


## Community Happenings
Bill Pereria's blog [Getting started with Zowe](https://medium.com/@williampereira_80651/getting-started-with-zowe-a-znextgen-webinar-3ab1140b1505) is a great high level overview of Zowe's components.  Bill's new youtube videos [Zowe CLI with grep](https://www.youtube.com/watch?v=L3IkLL-pV-8) and [Zowe CLI + VS Code](https://www.youtube.com/watch?v=rGH_U66b4-E) showcase these two great capabilities.

The [Zowe Visual Studio plugin](https://marketplace.visualstudio.com/items?itemName=Zowe.vscode-extension-for-zowe) had a great November passing 2,000 downloads and releasing 1.0 GA, growing since to now have over 2,600.  

## Release Highlights

`1.7 content and playback and talk about 1.7.1`

##Conferences##
Zowe has had a busy month at conferences.  In the open source community it was featured at the Open Source Summit in Lyon 

GSE UK

## #SquadGoals (Name to be changed)
Each squad will have two bullets to highlight anything they've been working on and to provide links to further content
### Squad 1
* Bullet
* Bullet

## Zowe Roadmap
We will share high priority items that one can expect next release - no more than 2-3 bullets
* Bullet 
* Bullet 



---------

Possible content to be folded in 
To be covered...

1.7 content and playback

**Notable**
Zorrow z/OSMF workflow for Zowe - nice story on different OMP projects collaborating together
z Trial write up

**Webinars**
Share webinar writeup
OMP Marist and Broadcom webinar writeup
Bill P's youtube channel for master the mainframe blogs

**Conferences**
Open Source Summit Lyon
GSE UK

**Blogs**
medium.com/zowe new blogs and include info on how to contribute

https://www.share.org/p/do/sd/sid=17375

**Playback hightlights**
File Editor - follow focus from tree to editor
Single window mode - file name in tab
Desktop startup parameterised to support the ability for extensions outside of Zowe
2k downloads - rename to Zowe Explorer.   Remove requirement of having CLI installed on machine.
Ability to create connections without CLI via dialog box actions
CICS new function
1.0 of VS code extension. 

**Upcoming**
Plug for Share   
`The Zowe open source community will be holding 4 hours of developer education at the winter SHARE in Fort Worth, Texas. The session will be held 9am to 1pm on Sunday February 23rd, 2020 covering the major components of Zowe. A Sunday morning session is a challenge to attend but many thanks to the SHARE organization for providing the meeting room and the block of time for this education.
Come with your questions! The instructors will be the Zowe developers creating and delivering Zowe. See session 27081 "Zowe Education for Exploiters: ISVs, SIs and DIY Customers" at https://events.share.org/Winter2020/Public/sessions.aspx . Please use this URL to reserve your seat: https://forms.gle/KwbWgczD3fAFLdsB8 . Also look for other Zowe sessions throughout the week of SHARE.`

