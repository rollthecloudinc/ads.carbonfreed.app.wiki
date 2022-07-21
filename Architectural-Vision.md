This document will the contain the vision for classifieds-ui.com. The classifieds ui website will be a druid classifieds web app. The web app will be focused on giving users full flexibility to layout content as they choose free from the shackles of traditional forms. This will be achieved by using a slimmed down version initially of the below standalone editor.

https://demo.druidcloud.io/pages/create-panel-page

The Editor itself is part of the below project.

https://github.com/ng-druid/platform

The druid editor experience will be at the fore front of the publishing experience for ad creators.

Furthermore, the entire web app itself will be built using editor. Similar to how the explorer is created here the same can be achieved with ad content instead. The site could even go as far as to allow users to create their own pages like explorers for their own ad content specific to their ads for ad groups or all ads under one or multiple organizations. In theory separate mini sites could exist for each organization theme customized. However, I don't believe this will be in the initial MVP.

Code in classifieds-ui will be minimized to plugins specific to classifieds. Everything else will be generisized enough to be built into the druid Angular project. Most of which is probably already there unless we start getting picky.

The MVP will at minimum enable users to conduct the following activities:

1. publish ads
2. search ads
3. anonymous communication

# Panel Page as Ad

Ads will be created using a trimmed down version of the druid editor.

https://uhf0kayrs4.execute-api.us-east-1.amazonaws.com/pages/create-panel-page

There are some things that need to be done to achieve this on the editor side.

The first is be able to theme the editor differently easily. Different icon and replace gray with yellowish color would probably be enough for now. I imagine the site using a yellow and black type theme like in a classifieds book. That has always kind of been the plan. Although the current site on gitlab is styled much different using more space theme. So we could also go that direction as well. Either way need to be able to change the two main things easily without hacking platform obviously. It would also be good to monitor this for misuse and possibly enforce upload restriction limits for ads.

## Properties

* path: The path will be used as the category. Highly considering freeform since pre-render will automatically translate paths to s3 folder hierarchy.

## Content Type

### Snippet

usages
* Title
* Description
* Location (possibly)

Fields will be snippets slimmed down to text and markdown NOT html and script option. Either need to auto select and disable or completely hide disabled features in the editor. Need to determine how to disable certain features in a plugin. What is the best global strategy for druid to accomplish this with minimum fuse.

* hide content type select auto enforce markdown
* hide script textarea and span text textarea across space once occupied by script textarea.

If users can include location in any form on the ad than a process will be needed to infer the location from the content. In contract to having a dedicated selector to those a location. This could be achieved by allowing panel pages themselves to be included in content selector. When a panel page is included in this way its rendered state is what would be displayed in the editor pane. In this case there could be a panel page that has just auto complete tied to datasource for location. Which is actually something I already have on one of the demos for a location explorer.

^ I really like this idea - using panel pages as content types. Think of the possibilities!

### Media

usages:

* upload binary files
  * image
  * video
  * audio
  * pdf
  * etc.

Druid currently supports image uploads through the older golang rest vert-go api. That api is going away and being replaced with zero-trust signed urls. This allows direct communication fro the browser to cloud services with no middle layer required. Eliminates a server significantly reducing cost on multiple levels from infrastructure to developer time. This requires adding a crud plugin to support binary file uploads like images which would replace the verti-go api.

In the future druid will support video links like embedded youtube videos and actual video files. Possibly even 3d rendering. However, I don't consider these features part of the mvp.

# Search Ads

Searching will be derivative in concept of this demo page.

https://ng-druid.github.io/dev-test-virtual-list-flex-v1/character/1011334

The exception is that master pages will be their own dedicated pages instead of embedded in the explorer. MVP search is free form text field and location.

This can probably just be done with a dedicated open search template or Athena table search for cost optimization. Open search is already all setup so will probably just with that for now.

In the future users will be able to build their own search pages and filters dedicated to a specific category acting like a mini site for org with many ads.

# Anonymous Communication

Users will be able to begin their conversation with another anonymously via text and/or email.

A leads type system could be developed to help manage this for orgs but not part of initial mvp.

This will probably be achieved using aws sns though the details are bit fuzzy at the moment due to my lack of familiarity with that service.

It might just be better to take a hybrid approach for now. Vert-go already has all the chat / stream stuff worked out. Which is a critical piece of this. It.s all not a bad idea nor project to have in the ecosystem. Not to mention I don't have to deal with sns costs or anything like that. Instead the websocket which has ;ready been worked through can be used. Although it probably needs some love and setup on prod.

The chat with websocket and cassandra would probably suffice for now as a simple chat solution that can be replaced or expanded on in the future. Rather spend time working on websocket integration into druid. Being able to generate panes from a websocket in real time or attach data coming from a websocket as panes pre-prended to existing data set on the page. That would effectively allow a panel page to be created that is a real time chat interface using panel pages.

# Mini Sites

Not part of initial MVP but in the future orgs will be able to create dedicated mini sites hosted on classifieds ui cloud.

Users will be provided with the full capabilities of druid editor to build whatever pages they want on their dedicated mini classifieds site.

Users will also be able to create ad groups and forms.

blockers for forms:
* ng-druid.form validation
* ng-druid.refinery (data persistence)
* panel page derivative implementation
* nested repeating forms data conversion algorithm bug fix

For example, a real estate company could create a real estate mini site that ingests their mls listings and displays them as part of the druid ecosystem.

An apartment complex could create a mini site that lists all their current openings.

A dealership could create a website with their vehicle inventory.

A store could list it inventory.

A restaurant or bar could list its menu.

Anyone really with an idea but no programming experience could realize a web page, pop-up or otherwise.

Where all this data also becomes searchable in the main classifieds site or up the organizational hierarchy.

# Dedicated Repos

Future plans to host mini sites as dedicated repos. Users with knowledge of Angular could alter the code being hosted by the druid ecosystem. They could also install other modules either manually or part of the druid cloud marketplace.

The code could either be hosted in their own dedicated repo or one auto generated. At this point it would also be possible to setup different dns routing to host the mini site. At which point the site is no longer a mini site but compleltely different web experience sitting on top of the druid architecture and cloud infrastructure.

# Commerce

Future plans to allow commerce to be conducted on druid ecosystem.

Would like to provide users with flexibility of payment processing vendor but also provide worthy default like strip / firebase.