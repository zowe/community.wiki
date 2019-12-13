# The Zoweian
### December 2019

## Get Ready for Long Term Support (LTS) 
Heading into 2020 the focus of the Zowe squads is to prepare for a version 1 Long Term Support (LTS) release.  This will be a Zowe v1 driver that can be upgraded with subsequent releases without any breaking changes.  

For a customer or software vendor who is extending Zowe using its APIs they can be confident that their offering built on top of the LTS will remain functional throughout all drivers released after the LTS.  

More information on LTS and how this affects the Zowe conformance program will be covered in future playbacks and blogs.  For anyone who wants to learn more please contact the Zowe onboarders squad on [slack](https://openmainframeproject.slack.com/archives/CC60ALD61) or by [e-mail] (mailto:zowecommunity1@openmainframeproject.org)

## Community Happenings

The [Zowe Visual Studio plugin](https://marketplace.visualstudio.com/items?itemName=Zowe.vscode-extension-for-zowe) had a great November releasing 1.0 GA, and has currently over 2,600 unique downloads. 

For [SHARE conference in Fort Worth, Texas](https://event.share.org/home) on 2/24/20 through 2/28/20 there is a new track [Open Source on Z](https://events.share.org/Winter2020/Public/Sessions.aspx?nav=true&TrackID=136) that includes around [20 sessions around Zowe](https://events.share.org/Winter2020/Public/Sessions.aspx?Keyword=zowe&View=Sessions_summary).  Preceding the main conference On Sunday Feb 23rd there is a 4 hour deep dive [Zowe Education for Exploiters, ISVs, SI and DIY customers](https://events.share.org/Winter2020/Public/SessionDetails.aspx?FromPage=Sessions.aspx&SessionID=10361&SessionDateID=53) that folks can [register to attend](https://forms.gle/KwbWgczD3fAFLdsB8) and all are welcome.  

## Releases

1.7 release was made available on [] with [updated content](https://docs.zowe.org/stable/getting-started/summaryofchanges.html#version-1-7-0-november-2019).   

A 1.7.1 fix release was delivered that included a [single fix](https://github.com/zowe/zss/pull/114).  

## Blogs

One of the themes of the LTS release is security. The blogs [Zowe API security](https://medium.com/zowe/zowe-api-security-securing-the-open-mainframe-1b31e1889909) and [Zowe CLI](https://medium.com/zowe/zowe-cli-token-authentication-mfa-and-sso-b88bca3efa35) both discuss the current capabilities and future plane for issues such as single-sign-on (SSO, multi-factor-authentication (MFA) and Zowe's use of JSON Web Tokens (JWT).

Bill Pereria's blog [Getting started with Zowe](https://medium.com/@williampereira_80651/getting-started-with-zowe-a-znextgen-webinar-3ab1140b1505) is a great high level overview of Zowe's components.  Bill's new youtube videos [Zowe CLI with grep](https://www.youtube.com/watch?v=L3IkLL-pV-8) and [Zowe CLI + VS Code](https://www.youtube.com/watch?v=rGH_U66b4-E) showcase these two great capabilities.  

Alex Dumitru has written up how to [Quickly Build a Mainframe Web App with ExpressJS and Zowe CLI](https://medium.com/zowe/building-a-mainframe-web-application-using-zowe-cli-23d7016a0a9c).  CLI is often perceived as just a command line interface driven by batch scripts, however as Alex shows the node classes themselves are versatile enough to serve web pages through ExpressJS.

For z/OS System Programmers who are wondering what Zowe can do for them there are two great new blog posts.  Diego Rodriguez [VS Code and Zowe for z/OS System Programmers](https://medium.com/zowe/bridging-the-gap-between-z-os-systems-programmers-open-source-tools-b7eaddcc77df) and Jessielaine Punongbayan [Beginner's Guide](https://medium.com/zowe/beginners-guide-how-to-access-mainframe-via-zowe-in-10-easy-steps-fbec14ed6ed2) both show how easy and powerful it is to use the Zowe VS Code plugin to work with JCL and Rexx in datasets, submit jobs, query JES output, and be a productive system programmer using Zowe's open source tooling.  

## Conferences

Zowe was featured featured at the [Open Source Summit in Lyon, France](https://events19.linuxfoundation.org/events/open-source-summit-europe-2019/attend/about/) where the [Open Mainframe Project](https://openmainframeproject.org) had a booth showcasing Zowe's capabilties as well as Zorrow, Feliong, and other open source projects coming to the mainframe.  

[Guide Share Europe UK](http://conferences.gse.org.uk/2019) included five presentations on Zowe.  There's a write up on [Linkedin](https://www.linkedin.com/feed/update/urn:li:activity:6598188864509140992/), that covers the depth and content of the conference presentations.  

## #SquadGoals (Name to be changed)

All squad meetings are open for everyone and anyone to attend and the schedule is always on the [Zowe calendar](https://lists.openmainframeproject.org/g/zowe-dev/calendar).

### CLI Squad
* Bullet
* Bullet

### Web UI Squad

### API Mediation Layer

### Install and Packaging Squad
* To prepare for LTS release one of the big refactors is to separate configuration data from runtime data.  Much of this function will drop in the 1.8 release and folks who want to learn more, especially how this affects plugins to the Zowe desktop or the API mediation layer, or how this convenience build updates and SMP/E PTFs are changing, discussions and designs are on [slack zowe-install-rework channel](https://openmainframeproject.slack.com/archives/CH9R3FD1V)

## Zowe Roadmap
We will share high priority items that one can expect next release - no more than 2-3 bullets
* Bullet 
* Bullet 


------ BACKUP -------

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



Jessielaine Punongbayam and Richelle Anne Craw, both experienced z/OS system programmers, showed how they used the CLI to create scripts for large scale rollout of userID updates as well as z/OS job monitoring on their mobile phones.  Alexandru Dumitry and Joe Winchester together presented a Zowe overview to a packed room in the application deveoloper track, showcase how the Zowe CLI can be used to build a devops pipeline working with z/OS batch and CICS COBOL programs.  Petr Plavjanik from the API mediation layer squad gave a deep dive on extending Zowe's API layer with static and dynamic registration techniques.  Vendors were also showcasing their commercial products built around Zowe technology, with IBM's Amit Tolmare showing the Z Open Editor. Broadcomm's Gerald Pfeiffer, Eliot Jalley and Dejan Milinkovic showed how Brightside, CA Endavor bridge, and Che 4 Z deliver value on top of the base product.  

At the executive level Greg Lotko of Broadcomm gave a powerful keynote showing how important the relationship between the mainframe and open source is and where Zowe fits into the picture, while Steve Wallin from IBM at the CICS 50th birthday party reiterated the commitment IBM has to open source across the z/OS portfolio.

