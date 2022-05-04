dotnet nuget push Oddz.IdentityServer4.Contrib.MongoDB.3.0.1.nupkg -k lava -s https://api.nuget.org/v3/index.json

https://fullstackmark.com/post/21/user-authentication-and-identity-with-angular-aspnet-core-and-identityserver
https://blog.nrwl.io/building-angular-and-react-applications-together-with-nx-78b5578de598
https://alligator.io/angular/infinite-scroll/
https://dottutorials.net/dotnet-core-web-api-multipart-form-data-upload-file/
https://malcoded.com/posts/angular-file-upload-component-with-express/
https://www.freakyjolly.com/angular-7-6-material-autocomplete-example-with-remote-server-side-results/
https://docs.stackshare.io/docs/leads


patterns

https://angular-academy.com/angular-architecture-best-practices/


mongod 
brew services start elastic/tap/elasticsearch-full
brew services start elastic/tap/kibana-full
brew services start rabbitmq
brew services start redis

To have launchd start redis now and restart at login:
  brew services start redis
Or, if you don't want/need a background service you can just run:
  redis-server /usr/local/etc/redis.conf


jobs adam

https://www.indeed.com/jobs?q=Angular&l=Detroit%2C%20MI&start=10&advn=3752356117023190&vjk=b8a04dcb31295094

signal r wss - user correct as well

https://kimsereyblog.blogspot.com/2018/07/signalr-with-asp-net-core.html

Is this really what needs to be done...

https://mikebridge.github.io/post/identityserver4-signalr/



{
    "Email": "demo@gmail.com",
    "Password": "xxx",
    "ConfirmPassword": "xxxx",
    "Name": "Alejandro",
    "LastName": "Ruiz",
    "City": "Guadalajara"
}


        appLifetime.ApplicationStarted.Register(() => _bus.Start());
        appLifetime.ApplicationStopping.Register(() => _bus.Stop());
        
        
        
-------------------------------------------------------------------------

Architect selects tools, frameworks, paradigms best suited for the job. Example: the person that draws a blueprint has selected the shape and materials for a house.

Engineer solves a real-world problem using software/algorithmic principles and coordinates with stakeholders. Example: a foreman consumes a blueprint but decides in which order things will be done, best practices for assembling components of the house, guides implementation etc.

Developer implements the solution; they are developing the software by bugfixing, refactoring, etc. Example: general laborers hammer in the nails when it is time to frame a house and tear down walls when it is time to remodel.

All of these are not titles but modes of operation that a single person can be working in at any given time. Each person will have varying degrees of proficiency at each important task and so when it comes time to titleize, may prefer a specific title.



https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/testing?view=aspnetcore-3.1



https://graphql-dotnet.github.io/docs/getting-started/authorization
https://www.codeproject.com/Articles/1279833/GraphQL-on-Unstructured-Data-Context
https://mongodb.github.io/mongo-csharp-driver/2.10/reference/driver/crud/linq/



https://stackoverflow.com/questions/52669936/mongodb-graphlookup-using-aggregatefluentextensions



mongo hierarchical query:


db.getCollection("Terms").aggregate([
{ $match: { ParentId: { $eq: null }, VocabularyId: { $eq: "5dfd097acb38b113cc858508" } } },
{
   $graphLookup: {
      from: "Terms",
      startWith: "$_id",
      connectFromField: "_id",
      connectToField: "ParentId",
      as: "Children",
      maxDepth: 0
   },
},
{ $sort: { Weight: 1 } }
])
-----------------------------------------------------

Implement oclet as a api gateway since we starting to steadily accumate services and need a unification I think
at this point.
This project can best be described as an in-depth case study using
.NET Core microservices to create a classified ads system.

------------------------------------------------------------------------
Technology Overview
------------------------------------------------------------------------
.NET Core 3
Docker - containerization
Swagger - Service documentation
MassTransit - Powerful .NET Core Message broker abstraction layer
MongoDB - Act as source for truth for most data in system.
Elastic - Replication of source data for search capabilities.
RabbitMQ - message broker
IdentityServer4 - oauth2 authentication
* Ocelot - API Gateway
* Redis caching
* Botsharp || Articulate - seems very well done and robust

------------------------------------------------------------------------
Planned
------------------------------------------------------------------------

Implement Ocelot API Gateway
- basic setup and configuration
- auth and authorization using identity server
- caching using redis
- integrate logging - research compatibility with serilog
- tracing / butterfly
- quality of service integration using poly
- headers and claims transformations - research / audit
- aggregation if necessary (I don't think this is needed right now).


Gateway architecture

- FE.Classifieds (generic)
-- ads
-- taxonomy
-- cities

FE.{{ad_domain}}
-- ... fe services specific to business domain ie. real estate, rentals, autos/transit, etc.

Backend - separate back-end for everything? - I think this makes sense. I don't
think we need to subdivide the services for the back-end since the administrative features
will not be separate apis. They will probably just be different end-points on the existing
api projects with polocies using roles (ideally) to protect them.

-----------------------------------------

CAAP (conversation as a platform) - evaluate options
Continue working on / flushing out feature sets and taxonomy api.
Build marketing profiles api and integrate into 
Front-end error and exception handling
front-end logging
ui unit tests
ui cyprus system tests
api unit and integration tests


-------------------------------------------------------------------------
AI / chat UI - Conversation as a platform (CaaP)
-------------------------------------------------------------------------

I think it would be neat and creative, different to provide a search that
works like a chat. For example, the chat could work something ike this.

C: Hello, what type of ad are looking for today?
U: 1.) I am looking for a [tv] - tv identified does not map to type default to genric ad search
   2.) I am looking for a [apartment] -- apartment identified and maps to type - rentals search
   
C: What location are you searching?
   1.) city name -- matches city name
   
c: Would you like to add a search radius?
	1.) Y
	  A. What is your search radius for the specified location?
	  A: 10 miles - match distance and units
	2.) N
	
- BotSharp
- Articulate UI
- Botpress
- Rasa UI


--------------------

create ad intent
	
	
Architecture
-----------------

Intent - Find Ad - Create {type} of ad
Intent - Create Ad
Intent - Login
Intent - Create Vocabulary
Intent - Create Profile (company, agent, dealership, etc.)
	


------------------------------------------------------------------------
Business Overview
------------------------------------------------------------------------

The foundation of this project is built on a generic ad. A generic ad will
be the parent for all other ad types. The base ad will have
the following features.

1.) Title
2.) Description
3.) Location (city / lat and long)
4.) Media (images)
5. Feature Sets (Vocabulary abstraction)

The above attributes form the foundation of an ad. Other ad types will be introduced
that extend and ad their own domain driven properties on a case by case basis. Three
rules will govern introduction of new ad types.

1.) New types will be opinionated regarding the properties applicable to their domain.
2.) New types will be created in isolation of others and ideally the base type.
3.) Logic will be shared as it makes sense to do so but in violation of overal, microservice system architecture.

----------------------------------------
Feature Sets Explaination and Plan

Feature sets are one or more embedded vocabularies meant to support boolean
type features of the ad. A primary example are rental amenities. The top
level vocabulary would be amenities. Vocabularies are a hierarchical tree of
terms. Terms represent the items in a vocabulary. A simple example for amenities
would be pool, or fitness area. In addition terms can be groups. Groups provide a way
to categorize sets of terms under the same vocabulary. Given the previous example
a group that could be used for pool would be out door and fitness indoor or perhaps
dishwasher under a group of kitchen.

Features can be directly matched in searches. For example, a checkbox can be provided
for users to find all rentals with a dishwasher by matching all ads that contain a dishwasher
feature. This is a more concrete search than simply searching the entire ad details for features.

We could also implement a feature discovery mechanism using ML to extract features from an ad description.

The initial implementation of this is going to be based on having a dedicated, read only vocabularies
allowing users to check or uncheck a known set of features. Future implementations will include being
able to create ones own vocabulary and add features to ads when creating an ad that are not part of 
target or selected vocabulary.

FEATURE HOSITING - features can be hoisted to the top of ads and aggregated together without
groups to market specific, business centric, important features on the first page / tab of the ad.
Feature hoisting will not remove the feature from the default feature set tab which it resides.

UI: My initial thought is that each feature set will be separate tab on the ad. Perhaps this
functionality could be configured at runtime. Either a separate tab or perhaps in a nicely laid
out table below the description or something.

-----------------------------------------------------------------------
Planned Ad Domains
-----------------------------------------------------------------------

Generic Ad
- Rental Ad (Ex. Rentals.AdsApi)
- Auto Ad (Ex. Autos.Ad Autos.AdsAPi)
- RealEstate Ad (Ex. RealEstate.AdsApi)
- Job / Service Ad (Ex. Jobs.AdsApi)

Extensions:
- Auctions ?
- Purchasing ?
- Contact / Email functionality
- Favorite / save for later feature
- Rating feature - for profiles
- Review feature for profiles
- standardize pricing features

-----------------------------------------------------------------------
UI Design
-----------------------------------------------------------------------

home  |  general  |  real estate  |   rentals  |   jobs

Account
--------------
My Ads
My Profiles
Conversations

-----------------------------------------------------------------------
Marketing
-----------------------------------------------------------------------

Individual users typical post generic ads. Those ads that are real estate
, rentals, autos, and jobs will have a company or individual like a 
real estate agent associated with them. Therefore, I think it makes
sense to try and abstract that concept so it can easily be reused with
common attributes that would make up a marketing profile. Real estate
also has two dimensions. In real estate there would typically be a company
and agent or broker. So that relationshop needs to be taken into account as well.

I think a good term for this is a profile The module can be named marketing, The purpose
of these are to be associated with ads and provide marketing visibility. So Marketing.ProfilesApi
seems to make sense.

Users will be associated with profiles. Ads can be associated with none, one, or many marketing profiles.

Marketing.ProfilesApi
------------------------------------
GET /profiles/{id} - Get a profile by id.
POST /profiles - Create profile
PUT /profiles - Update profile - requires write permission

* restrict number of profiles normal user can create. Prevent flood?

Profiles should also have the ability to add links with contextual info. For example
a link to youtube video or company website maybe.

Profile
- name (company name or person name)
- logo (company logo or person image)
- phone Array ? probably just embded
- email - if they want to provide on site?

Should profiles be allowed to have physical locations? This would make it possible
to have a company and list the locations below, hours, etc. like a dealership or
find closest dealership. Would this be better as a separate API?

Where does the relationshop between profiles and ads belong?

These can probably be cached.

-----------------------------------------------------------------------
Taxonomy (reuseable categorized groups of data) likely added to search indexing
-----------------------------------------------------------------------

I have always thought drupal has the best terminology in this space so lets
models it of of that.

Classifieds.TaxonomyApi
-----------------------------
- vocabulary
- term (hierarchical) - determine best strategy to store data.
-----------------------------

VocabulariesController {
}
I think we just need this.

GET /vocabularies/{id}/terms - Get full term tree - I think this is fine
GET /vocabularies/{id}/terms/{id} - Get terms below specified term in vocabulary.

both of these should probably support searching to return a subset - flat?

- group - a term can act as a group. When a term is a group it will logically group
together all the terms below it visually in the ui.

These can be cached as well. Will need to look into caching strategy.

I don't really need a ui for this. I can prombly create a console app
that will generate the vocabularies from a csv or something.

-----------------------------
- requests to alter / add can be made?
- users can ad their own custom ones to ads.

-----------------------------

- Add new terms to feature set when creating ad
- Move terms around using grag and drop behavior.
- Move parent "sections" around in layout / weight. - vocabs can have weight this means for page arrangement.
- Create feature set / vocabulary libraries
- Create vocabulary viewer to create new vocabs and populate new terms. Should be useable within ad and outside.
- implement hoisting
- add validation for vocabs and terms
- integrate feature sets into elastic search to be searched against.


-----------------------------------------------------------------------
Hierarchical Ads / Tree
-----------------------------------------------------------------------

I can't really see more than two levels here. So I think a simple parentId
would work well.


This can also lead way to configurable ads.

ads
- options[] (term) - children are "values" - Array<Term>

- configuration ?

- allow user to assign terms to ad === options: Array<Term> = []
- child ads will allow selection of value for each option associated.


ex. vocab -- color_options
               -- term = white
               -- term = blue
               -- term = red
               
             size_options
               -- term = s
               -- term = xm
               -- term = large
               
ad child:   color = white | size = s

ad child --- display each option as select - stores value (term)

Match child to configuration of parent.

-----------------------

parent

+ Option

--------------
autocomplete - select
--------------

----------------------
child

- option drop down
- option drop down
- option drop down

----------------------

-- options indexing a searching -- contextrual awareness of options based on category maybe?

-- add categories.?
-- faceted searching from options?

------------------------------------------------------------------
Image galleries
------------------------------------------------------------------

Instead of images the field will be galleries. Galleries
will be stored as part of the ad.

galleries: Array<Gallery>

Gallery {
	media: Array<Media>
}


-----------------------------------------------------------------------
Rentals
-----------------------------------------------------------------------

RentalAdsController
GET /ad

* title
+ address
+ prices w/ extra meta data or hierarchical ad relationships?
  - models / units
- floor plans (images) - categorization
- amenities
  - amenity categorization
- features

management company
- complex / building
-- agents /contacts

(2 levels)
- management company
-- agents

------------------------------------------------------------------------
Autos
------------------------------------------------------------------------

AutoAd -- fielded data for the namespace - could be handled by taxonomy indirectly
--------------
make
model
year
-------------

specifications
features
- taxonomy
  - exterior
  - interior
  - safety
  - mechanical
  - etc.

mileage
trim
drive type
style
condition

- dealers (company)

------------------------------------------------------------------------
Jobs
------------------------------------------------------------------------

business / company



https://medium.com/angular-in-depth/ngrx-parameterized-selector-e3f610529f8


https://readthedocs.org/projects/ocelot/downloads/pdf/latest/

- rerouting
- load balancing
- caching - multiple providers including redis
- auth and authorization
- tracking
- mvp web socket support
+ aggregation support ( don't really need this currently).



- adverse.com --- ad conversation - bot, natural language
- clasverse.com



https://github.com/msfullstackdev/aspnetcore-graphql-elasticsearch/blob/master/CS.API/Controllers/GraphQLController.cs


---------------

mongo start issues with ssl

https://stackoverflow.com/questions/59006602/dyld-library-not-loaded-usr-local-opt-openssl-lib-libssl-1-0-0-dylib

switch to oder version: brew switch openssl 1.0.2s


--------------

https://netbasal.com/handling-multiple-checkboxes-in-angular-forms-57eb8e846d21

--------------------------

starts interactive learning

docker-compose run rasa



https://github.com/dypsilon/frontend-dev-bookmarks/blob/master/architecture/design-patterns.md
https://codeburst.io/how-to-pure-css-masonry-layouts-a8ede07ba31a



---------------------------------

Possible need for partial and full entities. If partial entity
inside cache override with full.

Determining which items should be shown in list type views. Entities might be in store
that aren't shown in specific views. How to differentiate between those to show in various
contexts.

https://github.com/ngrx/platform/issues/866



micro fe

https://medium.com/javascript-in-plain-english/create-micro-frontends-using-web-components-with-support-for-angular-and-react-2d6db18f557a
https://www.softwarearchitekt.at/aktuelles/6-steps-to-your-angular-based-microfrontend-shell/



tls / certs ids4

http://docs.identityserver.io/en/latest/topics/mtls.html


token reresh:

https://www.scottbrady91.com/OpenID-Connect/Silent-Refresh-Refreshing-Access-Tokens-when-using-the-Implicit-Flow

API Gateway:

butterfly - tracing

dotnet Butterfly.Web.dll --EnableHttpCollector=true --Storage=elasticsearch

PROBLEM: Butterfly only compatible with elastic 5.x (we are on 7) - index creation errors


-------

elastic nested query

https://qbox.io/blog/handling-relationships-using-nested-objects-elasticsearch
http://joelabrahamsson.com/elasticsearch-nested-mapping-and-filter/
https://discuss.elastic.co/t/storing-a-tree-of-documents/134665/4
https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-terms-query.html#query-dsl-terms-lookup
https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-terms-set-query.html
https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-parent-id-query.html
https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-nested-query.html
https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-nested-query.html#multi-level-nested-query-ex
https://iridakos.com/programming/2018/10/22/elasticsearch-bucket-aggregations

Modeling parent and child relationships inside nest:

https://www.elastic.co/guide/en/elasticsearch/client/net-api/current/parent-child-relationships.html

--------------------------------------------------------

(complete) Display username in conversations
Display conversations and vocabularies only for logged in users.
( complete) Remove conversations with onself - causes error when clicked.
( complete) Display only vocabularies created by user in vocabularies browser.
Display vocabularies created by user and globally accessible when creating an ad.
Add ability to edit ads - do we want to store revisions / history? - could we get away with delete and copy existing ad instead?
Probably need some type of simple management console for users to manage ads.
Create Cloud based Dev Environment
Create home page
Ad-verse theming - dark, space / galaxy theme
Audit and complete filtering
Test data for manual testing e2e
Images not displaying in gallery on mobile view
Disable filters including location, and search string on mobile view when viewing ad.
Cloud compatible solution for saving images - right now they save to the docker box which I don't think is a good solution. Probably cdn best option.
Contact us page. - could probably just be simple form that emails use. Set-up on vendor ect.
(complete) Shared services for speaking to other services? - c# - rather than scattered calls - Created shared AuthApi
register / signup page - Angular - I think endpoint already is good enough.- gaurd with caphcta? - maybe - email completely hidden.
Mobile top menu styling
As a user I should be able to remove feature sets I have selected from an ad.
As a user I should be able to remove terms added to a feature set / vocabulary on ad create and vocabulary create/edit pages.
New item save appearing in ad description for ad 5e56556642a3862f8e3c4749
Gallery cut off in desktop view when text body content doesn't push div container down because body content to small.

mongo atlas classifieds user pass: cccc

forms: https://github.com/angular/angular/issues/31958







