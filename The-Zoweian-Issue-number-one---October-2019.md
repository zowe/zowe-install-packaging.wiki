Welcome to the first issue of the Zoweian.  This is a monthly roundup of activity going on in the Open Mainframe Project's Zowe, giving a summary of what's happened in the previous month, what's happening looking forward, and any topics of interest and activity in the community.  

Zowe is open source and if anyone feels something is missing or would like to get involved in providing content to a future monthly Zoweian please reach out to the [onboarders squad slack channel](https://openmainframeproject.slack.com/messages/CC60ALD61).  

**Releases**  

In October Zowe 1.6.0 was released.  This is the 7th release of the [Zowe convenience build](https://d1xozlojgf8voe.cloudfront.net/legal.html?version=1.6.0) since GA in February earlier this year.  There were problems encountered using the Web Desktop with node 8.16.1 so the recommendation is to stay with node 8.16.0.

The 1.6.0 build is also available as a [Zowe SMP/E package](https://d1xozlojgf8voe.cloudfront.net/legal.html?type=smpe&version=1.6.0alpha1).  The SMP/E package is currently in alpha mode and covered more below in the write up for the Install and Packaging squad.  

The updated content for 1.6.0 release is summarized in the [zowe.org documentation](https://docs.zowe.org/stable/getting-started/summaryofchanges.html#version-1-6-0-october-2019). 

The next release 1.7.0 is scheduled for November 12th.  When each release is ready there is a zoom meeting playback each squad will demo and discuss their new and updated content.  For 1.7.0 release this will take place on November 11th at 9am EST using [Zoom meeting](https://zoom.us/j/248804900) and is open to anyone and everyone.

Details of all meetings for all development squads are published on the [Open Mainframe Project Zowe calendar](https://lists.openmainframeproject.org/g/zowe-dev/calendar).    

**Long Term Support**  

The Zowe leadership committe (ZLC) is driving the squads to commit to a [LTS (long term support)](https://github.com/zowe/zlc/issues/72) release and which items would be included in that.  All git issues being considered for the LTS release are flagged with the LTSR tag and can be seen in an aggregated [ZenHub board](https://github.com/zowe/zlc/issues/72#workspaces/community-5c93e02fa70b456d35b8f0ed/board?labels=ltsr&repos=145870120,151615191,155383451,144619729,144599701,144592776).  

**Broadcom Hackathon**  

Broadcom hosted a hackathon with 39 teams spread between different labs raging from Lisle France, Prague Czech Republic, Phoenix Arizona USA and Plano California USA.  Great [social media updates](https://www.linkedin.com/search/results/content/?keywords=%23zowe%20hackathon&origin=SWITCH_SEARCH_VERTICAL) at 
 and a wonderful [video about Mainframe Michelle](https://www.youtube.com/watch?v=ib8HTG0KyBA) that shows much fun the folks clearly had working on this exciting effort.  A summary of the hackathon is written up as a great [blog post](https://medium.com/zowe/zowe-hackathon-2019-92d41bb5be08) on the [Zowe medium site](https://medium.com/zowe).  

**Zowe tutorials**  

Bill Pierera of the Zowe onboarders squad continued to post great content on youtube including a great [Part 3 - Challenge 6 with Zowe](https://www.youtube.com/watch?v=kUMKi2Rbhco&list=PLM85SdWDWtebAYgfsgSkNsy7AkSSj5_X3) tutorial showing the VS code Zowe plugin.   Bill also did a live stream of Zowe as part of his effort to show how to [Master the Mainframe](https://www.youtube.com/watch?v=SdUsAI52QmY) using Zowe.  

**Blogs**  

The [Medium.com/Zowe](https://medium.com/zowe) site is continuing to grow its content with some expert authors from across the Zowe squads.  Last month there were articles on [Error Handling REST APIs](https://medium.com/zowe/handling-errors-in-a-zowe-rest-api-1719554ddd6),  [Using the Zowe CLI npm package](https://medium.com/zowe/how-to-quickly-build-applications-using-the-zowe-cli-npm-package-part-1-98998ea81d5d), an explanation of the [Zowe conformance program](https://medium.com/zowe/zowe-conformance-program-7f1574ade8ea), some great tips for [adopting Zowe in an enterprise z shop](https://medium.com/zowe/3-tips-for-adoption-of-zowe-in-enterprise-a1d304687e6a), as well as great write ups of the [Broadcom Zowe hackathon](https://medium.com/zowe/zowe-hackathon-2019-92d41bb5be08) and a [CA Brightside Zowe workshop](https://medium.com/zowe/brightside-zowe-workshop-sharing-the-experience-b63501d911de) writeup describing how a new team were able to use Zowe to put together a DevOps pipeline from scratch in just two days !  Huge thanks to Gene Johnson, Petr Plavjanik, Antonio Diaz, Petr Galik, Dan Kelosky and Goran Begic for the great content.

**Conferences and Zowe in the news**

Zowe featured at the [DevOps Enterprise Summit](https://www.linkedin.com/posts/dmcnierney_zowe-does19-devops-activity-6595276449115095040-GoDu) in Las Vegas with keynotes, breakouts, and technical sessions.  

At the IDUG DB2 conference in Rotterdam there was a full day of [Zowe content](https://www.linkedin.com/feed/update/urn:li:activity:6592481589438005249/
) on October 22nd with four back to back talks.  

The Open Mainframe Project's director John Mertic was interviewed by the [Irish Times](https://irishtechnews.ie/linux-foundations-open-mainframe-john-mertic/) where he gave a great write up of all the great things that are going on in when [mainframe and open source meet](https://www.linkedin.com/posts/the-open-mainframe-project_linux-foundations-ambitious-open-mainframe-activity-6594666449099382784-84LC)  

**Web UI Squad**

The Web UI squad look after the web desktop and have their weekly stand-up meeting every [Friday 9am EST](https://zoom.us/j/226432549).  Items being worked on enhancing the iFrame support for app2app (one desktop plugin communicating with another) as well as improvements to the  File Explorer.  All items being worked on are visible in the github.com/zowe/zlux [issue list](https://github.com/zowe/zlux/issues).    

**Visual Studio**

The Visual Studio plugin is close to [2000 unique downloads](https://marketplace.visualstudio.com/items?itemName=Zowe.vscode-extension-for-zowe). The CLI squad are working hard to get to GA and you can see the great progress being made towards this in the [github milestone](https://github.com/zowe/vscode-extension-for-zowe/milestone/12)

**Command line interface**

The CLI squad have welcomed new members to their squad 
One of the great things about the CLI is that it can be extended through plugins, one of which is support for connectivity to CICS.  When this was first created it supported programs and transactions, however customers have asked for the list of resource types to be extended to cover web services.  The squad are including [URI map](https://github.com/zowe/zowe-cli-cics-plugin/milestone/21). The CLI team are using milestones to help aggregate related git issues and track and plan items together with more visibility.  

**API mediation layer**

The API mediation squad are working to clean up many of the logs between the different components to make diagnosing issues and servicing easier and more centralized.  The squad's issues are tracked in [https://github.com/zowe/api-layer](https://github.com/zowe/api-layer) and if you'd like to reach out to the team they have an active [slack channel](https://openmainframeproject.slack.com/messages/CC5UUL005) and have a public [zoom](https://zoom.us/j/814009271) hosted call every Tuesday at 8am EST.  

**Install and Packaging Squad**

This squad is touchingly named Cupids, an acronym for Componentize, Update, Package, Install, Distribute, Service.  As Zowe  moves towards having a Long Term Support release a big piece of work is to refactor Zowe that it is available through SMP/E with maintenance delivered as PTFs (the first five releases of Zowe were only available as USS shell script installable wrapping a .pax file that had no upgrade path and required re-install if any configuration changes were required).  For anyone who is interested in enterprise installing of Zowe, or anyone building extensions to Zowe who wants to give input into or see how they can pre-req the Zowe FMID and have their configuration preserved during base maintenance please join the Cupids scrums or [slack channel](https://openmainframeproject.slack.com/messages/CH9R3FD1V) 

**Staying in touch**  

All Zowe meetings are open to everyone and anyone and the schedule is on the [open mainframe project calendar](https://lists.openmainframeproject.org/g/zowe-dev/calendar).  

As this is the first issue of the Zoweian we may have left out things that happened in October.  Apologies if that's the case and please get in [touch](mailto://zowecommunity1@openmainframeproject.org) if you'd like this updated or if you have something you'd like to see covered in the November issue.
