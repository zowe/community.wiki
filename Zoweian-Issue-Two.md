# The Zoweian
### December 2019

## Getting Ready for Long Term Support (LTS) 
Heading into 2020 the focus of the Zowe squads is to prepare for a version 1 Long Term Support (LTS) release.  Why LTS?
* This will establish a foundation which offers adopters easy (or seamless) subsequent release upgrades, essentially eliminating the possibility of "breaking changes".  
*  Customers or software vendors who leverage Zowe can be confident that any offering built on top of the LTS will remain functional with all drivers delivered after the LTS.  

Look for more information on LTS and how this affects the Zowe conformance program in future playbacks and blogs.
Questions?  Concerns? Interested in learning more? Contact the Zowe Onboarding squad on [slack](https://openmainframeproject.slack.com/archives/CC60ALD61) or by [e-mail] (mailto:zowecommunity1@openmainframeproject.org)

## Community Happenings

The [Zowe Visual Studio plugin](https://marketplace.visualstudio.com/items?itemName=Zowe.vscode-extension-for-zowe) had a great November releasing 1.0 GA, and has currently over 2,600 unique downloads. 

The [IBM Z Open Editor](https://ibm.github.io/zopeneditor-about/) had plenty of new functionality added as well, including JCL Syntax Completion added by Bill Pereira. When used with the Zowe VSCode plugin, the user can expect a development experience like one would get on many other platforms. 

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
A number of features for CICS web service support were added.

### Web UI Squad
Improvements continue to be added to the File Explorer for working with Data Sets and Unix Files (deletion, displaying properties, SJ for spool output, ...).  
The Web Desktop is being reworked to support LTS and the ability to lifecycle extension plugins from outside of the runtime directories.

### API Mediation Layer
Support is being added for Open API 3.0.  

### Install and Packaging Squad
* To prepare for LTS release one of the big refactors is to separate configuration data from runtime data.  Much of this function will drop in the 1.8 release and folks who want to learn more, especially how this affects plugins to the Zowe desktop or the API mediation layer, or how this convenience build updates and SMP/E PTFs are changing, discussions and designs are on [slack zowe-install-rework channel](https://openmainframeproject.slack.com/archives/CH9R3FD1V)
