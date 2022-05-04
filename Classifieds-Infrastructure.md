adverse.com - for sale but asking 10K - need new name.

mongodb - data source of truth - aws support for mongo sucks...
redis - signalR backplane (mass transit integration) - Azure SignalR also supported - SQS not supported
  -- elastic cache fully supports redis
rabbitmq - message bus - mass transit support sqs and azure service bus as well. Just not sqs
elasticsearch - search database

---------------------------------------------------

We could replace rabbit mq with AWS SQS.



Media asset storage - currently writes images straight to disk




Mongo Atlas - Compatible with MongoDB, free plan with unlimited renewels - low starting cost.
-----------------
@todo: Unlimited clusters - single cluster - one db probably
-----------------
cosmos db - Azure Cosmos DB for MongoDB API - 30days free trial unlimited renewal - prod starting at 24month
Mongo db atlas has free tier and provides latest mongo version. Also can be deployed on azure.
- Not to mention my code already works with mongo - unknown amount of work to use cosmos...


Bonsai - bonsai has free trier / dev cluster.
----------------
+ Created free tier cluster "classifieds" - limited to 1 cluster on free account.
----------------
elastic search - azure template to spin up elastic stake - 30 days free trial can also spin up through elastic search saas deployed on aws or azure - $16month standard plan
bonsai - free / dev cluster available - work considering for cost reduction I think.

elastic cloud password: labsss
ep: dsad


CloudAMQP - Compatible with Rabbit MQ set-up and offers free tier.
----------------
+ Created new instance "classifieds" under account.
----------------
Azure service bus | | Event Hub | Azure Functions - All options compatible with mass transmit / azure for message broker. - Azure bus will require some rework
CloudAMQP - Integrates directly with rabbit mq - basically is rabbit mq with hosted infrastructure. - no rework and free plan available!


Actually I don't think redis is needed because the API Gateway is taking care of it now.
- Confirmed - API gateway (Ocelot) supports signalR load balancing. So redis is not necessary.
----------------
I think for now using hosted redis is fine maybe in the future migrate to azure service backplane
-----------------
Azure SignalR Service - can be redis replaceplment for backplane - this service is fully supported by mass transit backplane
redis - redis labs - free tier that can be deployed on azure, aws, or gc


cdn
------------------------
Cloudinary looks like best choice - 25 free credits per month - 25,000 free transformations - prob more than enough for just starting out.
Also provides client-side integration using feature rich custom widget, which is pretty cool.
considerations:
- signed vs. unsigned - security
- asset ownserhip
- asset association to ads - i think they just get embedded as normal still
- limit transformations so url can't be hacked. !Important
- Replace media api with widget - adds features and removes need for media api.
-------------------------
azure - pay as you go
cloudflare - cdn free - not a cdn
netify - hosting static site
google photos - completely free
- users must be signed in to a valid Google Account. - this might require a wrapping api.
-- private by default only way to make public is to tag people - fuck.
filestack - 100 free monthly uploads
cloudinary - free plan  *

- cloidinary image upload: https://codepen.io/team/Cloudinary/pen/QgpyOK
- @todo: Configure cloudinary preset and use signed instead of unsigned.
- Validation error introspection/ logging -- discovered when modified ad image model for cloudinary support.


------------------------
static site hosting
------------------------
+ Create new account xxxx+classifieds-dev@gmail.com - will be used to host dev classified static site.
------------------------
github page - dist code - compiled - requires repo to be public.
-- allows custom domains
-- one "page" / site per account - will need to create separate account.
-- $7 month for pro account - probably worth it just for hosting static site alone.

gitlab pages - unlimited free
- supports pages.
article of running angular pa: https://medium.com/@atiaxi/publishing-a-standalone-angular-app-on-gitlab-pages-b58458d2c94

spa hosting options:

https://medium.com/medialesson/best-way-to-host-a-single-page-application-spa-in-microsoft-azure-3e70cbd075c3
- azure storage looks highly perfornant and cheap for static spa app.


-----------------------
identity management
-----------------------
azure active directory - free w/ commercial subscription
okta - 1,000 free users a month. - angular and .net core integration - no need to host identity server!
one login - $2 per user per month - expensive

okta - .net core 3 sample - https://github.com/okta/samples-aspnetcore/blob/master/samples-aspnetcore-3x/resource-server/okta-aspnetcore-webapi-example/Startup.cs


-----------------------
cities
-----------------------
http://www.zippopotam.us/ - free no api key needed - will probably need to be replaced with more solid / reliable solution like geo cities db
-----------------------

http://geodb-cities-api.wirefreethought.com/pricing - 2 req per second - free tier
http://battuta.medunes.net/ - free w/ quota
http://www.zippopotam.us/

----------------------
vehicle info
----------------------

https://www.carqueryapi.com/ - looks real promising requires callback
https://vpic.nhtsa.dot.gov/api/ -  a little more involved to hook everything together
edmunds - need to be a partner and not currently accepting new appicants

----------------------
container registry
----------------------
Tree scale (evaluate)
----------------------
Tree scale - free dev plan
azure - not free

-------------------------------
Ad curation
--------------------------------

What does this actually mean.
A small site needs to approve ads for display
- who approves those ads?
- I can approve those ads – right?
- To do so I need to create workflow and interface to do so.
-- Integrated with ml and ai to flag things?

WHat does this look like?

I need a ui
- wedon't add to es until approved
- approval ads to index instead of ad creation
- add ad approval to current interface for nbow.
-- requires ui
-- requires api endpoint
-- require okta policy / permission
- Do I need a reason and approver for this ad - yes
- To not have the company liable I need to have track record and reason ads become approved.


----------------------
logging
---------------------
Loggly - free account - best option - fixed price per month / year
---------------------
loggly - free for only 14 days
- email: xxx - requires business email
- username: xxx
sumo logic - looks like good option - has seriolog integration
- https://github.com/SumoLogic/sumologic-net-appenders
- unlimited free account - best for small projects
- downside - cost $90 per month... - after outgrow free :/
- registered using - xxx - required "professional email"
data dog - low cost for log management + .net core seilog sink integration


azure vm build box:
username: xxx
password: xxx

--------------------
builds /devops
--------------------

Currently using azure pipelines but azure pipelines is expensive.
Possibly seek alternative such as git labs which is much more affordable.

---------------------
Reporting / tracking
--------------------

google v4 api:
https://developers.google.com/analytics/devguides/reporting/core/v4/user-reporting

events:
https://developers.google.com/analytics/devguides/collection/analyticsjs/events


------

containership - kubernetes free hosting - small projects (out of business)

serverside rendering with nrwl:
https://blog.nrwl.io/nx-workspace-schematics-server-side-rendering-ssr-with-angular-universal-afc04ead55

https://github.com/angular/universal/issues/974



free stack of cloud tech?
https://github.com/public-apis/public-apis

dev.classifieds-ui.com CNAME xxx.gitlab.io.

docker example for angular app:

https://github.com/alisonbuss/nx-monorepo-docker/blob/master/infrastructure/Dockerfile



Web sockets issue on azure web service linux container app
- https://github.com/MicrosoftDocs/azure-docs/issues/49245


-------------------

Add routes dynamically angular

https://medium.com/@davidgolverdingen/adding-routes-dynamically-to-lazy-loaded-modules-in-angular-a8daecfaebf9



Scredte management
-----
azure - costs money per key oer use
vault - by hashicorp - free - not cloud
secret hub - free

over usage for bonsai
- need to delete all cities - use service instead
- replace logging w/ free solution like sumo i think.


\
intergalactic
market place

- galacticadvenue
- galadtic / galadtik
- advenue
- advancer / adlancer
- admirers.com
- adsweet.com
- adison.com
- adtica


multi environment angular set-up?

https://itnext.io/multi-environment-setup-for-your-angular-app-a211d72f1ff1

nested realtive forms using control value accessor:

https://medium.com/angular-in-depth/angular-nested-reactive-forms-using-cvas-b394ba2e5d0d

--------------------------------------

Cloudinary - asset management / cdn - Currently used to upload classified ad images.



------------
docker classifieds ui commands
------------

docker build --tag classifieds-ui:1.0 .

docker run --publish 4000:4000 --detach --name classifieds-ui classifieds-ui:1.0



install runner

curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh | sudo bash
sudo apt-get -y install gitlab-runner

--------------------
Payments
--------------------

crypto
- bitcoin
- etherum
- ...

cc
- auth.net
- ccbill
- ect.

https://github.com/thrasher-corp/gocryptotrader

product - price
- standard product - nothing special needed
  - availability_date -- when this product becomes available for sale.
  - expiration_date - when this product expires
  -- separate product for each month - fine.
  
----------------------------------------------------

- golang - commerce module

(elastic and s3) 
- anytime product is changed version changes - previous version is flagged not active and new version becomes active version for (sku, site_id).
  
adult_subscription - for now this will work
- price
- discontinued

- need to maintain verioning manually because does not currently exist for an ad - should add as feature -- see how ad changed over time - history.

- will need ability to do between for ad search... unless we just remove availability and expiration for now.

- could just make this an ad...

- i think it is possible in elastic to get the highest version... without an active flag.

- user can no longer own a product that has expired? - when digital
- product will still be shown in order history.

- /user/products   --- get all products that have been purchased by user.
- cassandra query - get all orders, than get all items matching order

if(has target product) {
}

- access control for pages
- query something
- 

- gaurds in angular at a generic level for blocking access to specific pages based on whether user has product?
-- or do we abstract into permissions -- roles and permissions based on product purchases.?

GET /videos


Video
- id -- use id as prefix - place all video formats in there
- title
- vocabularies
--> forget a separate model ->- just make ads support videos

- ad type adult_video??? -- define metadata associated with this type - don't think we even need anything really...

AdVideo
- Id
- Path
- Weight
- Poster: AdImage

----------------------------------------------------

- we might be better off combining orders and line_items... maybe
orders - cassandra?
- id
- site
- user_id (user)
- final_total_cost
- created_date

partition key (site, user_id)
clustering key (created_date)

order_items
- id
- site
- order_id (guid)
- entity
- entity_id
- user_id
- individual_cost
- quantity
- total_cost
- weight
- attributes map<string, string>

partition key (site, entity, entity_id, user_id)
clustering key (weight)

payments
- id
- user_id
- status
- entity 'order'
- entity_id - ssssssssss
- type (cc, crypto, etc)
- subtype (bitcoin, authorize.net, etc)
- amount
- attributes map<string, string>


Save Order
- followed by paying for order.

POST /payment
{
	type: 'cc'
	subtype: 'authorize.net,
	entity: '',
	entity_id: 'aaa-ccc-cccccc',
	amount: 123.00,
	attributes
}

before save process payment

save payment to db.

do I want failed payment records in db - yes

order fullfilment models/flows
- place user in group.
-- group associated with role that has policy to access content in restricted bucket / folder.

--------------------
Pricing / Subscriptions /Plans
---------------------

pricing matrix

- vendor that can handle monthly and annual billing

subscriptions as basically roles

Pricing tiers
-- See users who viewed ads.
-- manage ad meta data / create own ad types ???
-- dedicated profile and organization pages???
-- social media posting???
- advertising removal? - no ads on dedicated sites??? - ads / split revenue.

-- featured ads

- grants / permissions / features ???
-- options such as limits on the feature

- frequency
- limit
- current ? -- compare

one tier inherits from the other tier - overlaps are overriden by highest tier.

websocket will be needed to sync features on front-end after action that changes features with limits.

pricing matrix
- subscriptions models
-- features
---- frequency  (year|month|day?)
---- limit (undefined = unlimited/null | number)
---- [current] current count - number

Free
- Post Ads
-- X Limit a month
- View Ads
- Picture limit

Basic
- Analytics
  -
- Unlimited ad postings
- Unlimited conversations
- Image galleries? - 20 limit???? per ad ?

$3 month

+ Additional searchable meta data?

Professional
- 1 Organization ????
- 1 Profile ???
- one ad profile
- dedicated site
- branding / theming options
-- dedicated hosting -- lambda?

- 
// - Aggregated analytics

$6 month


Enterprise
- Unlimited Organizations
- Unlimted ad profiles
- Aggregated analytics
-- dedicated sites
-- branding / theming options
-- dedicated hosting -- lambda?

$12 month

--------------------
safe gauards are needsed to prevent fraud with this model
we also need to inplement quotes  and quotas
--------------------

alternate / aditive priving model based on what you use.

- get ad (rest call) elastic search | mongo | sqs
- display ad - might not cost anything - javascript driven. - include in cost?

- ad caching strategies


------------------------
- conversations


-----------------------
-----------------------

- Individual
- Business
  - Individual
  - Small Business
  - Enterprise



-------------------
Analytics
-------------------

Ad Views
Unique Ad Views
Ad Interests -- people who show interest
Ad interactions (tab clicks, hot maps?)
Ad search hits?
Ad viewport hits

- beacons on front-end? - won't catch hits directly to the api though.... :/
-- will allow ad to be cached and catch hits

-- maybe
AdAnalyticsController

POST AdHit(id)

-- call ja

returns 1x1 pixel image???


-------------
gitlab multiple build
------------

https://stackoverflow.com/questions/50637641/how-to-push-multiple-images-needed-for-docker-compose-to-gitlab-registry-in-gitl


grouped builds:
https://gitlab.com/gitlab-org/gitlab-foss/-/issues/20280

parent-child pipelines: https://docs.gitlab.com/ee/ci/parent_child_pipelines.html


gitlab deploy token:

classifieds
------------
username: lab1
pwd: lab2

pass variables to did https://gitlab.com/gitlab-org/gitlab-foss/-/issues/19327



---------------
Sidecar possibilities
----------------

https://github.com/cvallance/mongo-k8s-sidecar


serveless config aws creds in build step:

serverless config credentials --provider aws --key 1234 --secret 5678




clpoud watch: https://github.com/aws/aws-logging-dotnet



google account:

xxxx -> recovery outlook


---------------

aws account using:

xxxx


https://stackoverflow.com/questions/58340979/how-to-add-global-route-prefix-in-asp-net-core-3

------------------------------
AWS Lambda deployment
-----------------------------

Lambda - each microservice becomes a separate lambda function.
Create load balancer and associate it with each lamba function.
-- API gateway is free - best to go that route.
-- ad okta to specific endpoints.
-- deploy with - serverless.template CloudFormation template
-- use sqs instead of rabbitmq for message broker.
-- api gateway has integration w/ oauth2 identity provider.

-- mongo and elastic costs
-- logging solution


use layers for express. - do need to include in deployment package.
possibility: https://github.com/lambci/node-custom-lambda

https://github.com/lambci/yumda



Role and policy per lambda are important
This enables lambda to be able to write to cloud watch.
Without this the logs won't be created - took forever to figure out.



classifieds-api
- stages
-- dev
-- staging
-- prod

versions and aliases
ie: - classifieds-ads-api-dev
    - classifieds-ads-api-staging
    - classifieds-ads-api-prod
 
----------------------------

upload file to :

https://docs.aws.amazon.com/AmazonS3/latest/dev/HLuploadFileDotNet.html

using object stream.
 
 
    
-----------------------------

aws sqs lambda

https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html

Amplify w/ nx

https://dev.to/beavearony/getting-started-with-a-angularnx-workspace-backed-by-an-aws-amplify-graphql-api---part-1-24m0


----------------------------

Websocket apo gateway implemention

https://github.com/normj/netcore-simple-websockets-chat-app/blob/master/SendMessage/Function.cs  -- example - ref only

This is option with most value.


REST API for fetching initial conversation? - maybe...


- create authorizer for cognito / identity pool. -- only iam exists right now :/

- register connection - store in persistent location like dynamo.
-- connectionId - identity?

-- $connect -> auth
-- $default -- actions that get routes
-- ...
-- $disconnect


-- auth user
-- when connected add connection id entry to database w/ user and recipient id metadata.
-- when send add message  - publish message -- handler -> create message in conversations table.
                                            -- send message to recipient -- via POST api?
-- when when message added to conversation


foreach(send to all connected clients)
-- api for sending info to client -- https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-how-to-call-websocket-api-connections.html



-----------------------------------

ChatConversations
Id: {UserId}-{Recipientid}
Messages: [
	{ message: "", reply: boolean,  }
]

---------------

ChatMessages --
Id = guid
SentAt -- time (ordering key)

POST chat/message { recipientId: '', message: '' }
GET chat/conversation    [] - conversation for authenticated user 

First fetch conversation
Connect to websocket
-> connect -> authorizer -> add connection to persistent mechanism
-> ... (success)
-> send message -> add to chat messages table -> publish to recipient connection
-> disconnect -> remove connection from persistent mechanism.
   


-----------------------------------

database.addMessage(data)

foreach(connections(recipientId) as conn) {
	POST https://{api-id}.execute-api.us-east-1.amazonaws.com/{stage}/@connections/{connection_id = conn.id} body = {MESSAGE}
}


----------------------------

cassandra credentials: (xxx)

username: lab
password: lab


username: lab
password: lab


dev guide: https://docs.aws.amazon.com/mcs/latest/devguide/ManagedCassandraService.pdf

policy example:

{
 "Version":"2012-10-17",
 "Statement":[
 {
 "Effect":"Allow",
 "Action":[
 "cassandra:Select",
 "cassandra:Modify"
 ],
 "Resource":[
 "arn:aws:cassandra:us-east-1:111122223333:/keyspace/mykeyspace/table/mytable",
 "arn:aws:cassandra:us-east-1:111122223333:/keyspace/system*"
 ]
 }
 ]

----------------------------

ready to run / optimizing .net binaries

https://www.hanselman.com/blog/MakingATinyNETCore30EntirelySelfcontainedSingleExecutable.aspx

release info

https://devblogs.microsoft.com/dotnet/announcing-net-core-3-0-preview-6/?WT.mc_id=-blog-scottha


Need to compile on box using Amazon Linux image.

---------------------------

----------------------------

Ellasanda = cassandra + elasticsearch

http://doc.elassandra.io/en/latest/architecture.html

----------------------------
Lambda deployment command snippet
-----------------------------

dotnet lambda deploy-function \
--region us-east-1 \
--function-name $FUNCTION_NAME \
--function-handler $FUNCTION_HANDLER \
--function-memory-size $MEMORY_SIZE \
--function-timeout $TIMEOUT \
--function-runtime dotnetcore3.1 \
--project-location $PROJECT_LOCATION \
--function-role classifieds-dev-us-east-1-lambdaRole
--framework-msbuild-parameters "-p:OutputType=library"
--s3-bucket $AWS_S3_BUCKET
--s3-prefix $AWS_S3_PREFIX

-----------------------------------------------------

http://p.agnihotry.com/post/the_free_stack_aws/

-----------------------------------------------------

cognito list users:

https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_ListUsers.html

-----------------------------------------------------

APO Gateway s3 upload tutorial:

https://docs.aws.amazon.com/apigateway/latest/developerguide/integrating-api-with-aws-services-s3.html


----------------------------------------------------

Api gateway only.

GET - cloudfront

/POST ad



/GET -- ads -- elastic search 
/GET - ad features
- mapping template.

/Media POST - upload image

/taxonomy/vocabularies --- elastic search


find - cloud front - cached resources

POST and PUT s3 - backed by cloud front for serving assets

search proxy
- ads
- vocabularies



-----------------------

chat

authorizer

---------------------------------------------------

cassandra connect:

cqlsh host 9142 -u xxxx -p  --ssl

create index:

// CREATE INDEX IF NOT EXISTS SenderId_RecipientId ON ClassifiedsDev.ChatMessages ( KEYS ( SenderId, RecipientId ) )

CREATE INDEX SenderIdx ON ClassifiedsDev.ChatMessages (SenderId)


----------------------------------------------------

Aws Mono Repo c#

Solution
- Project
--

----------------------------------------------------

Testing chat using websocket cmd lib

websocat -q -uU wss://5b1dxqpji3.execute-api.us-east-1.amazonaws.com/dev?token=xxx > /dev/null

----------------------------------------------------

AdsApi

dotnet lambda deploy-function --region us-east-1 --function-name "classifieds-ads-api" --function-handler "Classifieds.AdsApi::AdsApi.Handler::FunctionHandlerAsync" --function-memory-size 512 --function-timeout 30 --function-runtime dotnetcore3.1 --project-location src/Classifieds.AdsApi --function-role classifieds-ads-api-us-east-1-lambdaRole --framework-msbuild-parameters "-p:OutputType=lambda" --s3-bucket classifieds-dev-serverlessdeploymentbucket-hqb1affprtcz --s3-prefix serverless/classifieds/dev/ --append-environment-variables "p:EnvironmentName=Development" --framework netcoreapp3.1


TaxonomyApi

dotnet lambda deploy-function --region us-east-1 --function-name "classifieds-taxonomy-api" --function-handler "Classifieds.TaxonomyApi::TaxonomyApi.Handler::FunctionHandlerAsync" --function-memory-size 192 --function-timeout 10 --function-runtime dotnetcore3.1 --project-location src/Classifieds.TaxonomyApi --function-role classifieds-taxonomy-api-us-east-1-lambdaRole --framework-msbuild-parameters "-p:OutputType=lambda" --s3-bucket classifieds-dev-serverlessdeploymentbucket-hqb1affprtcz --s3-prefix serverless/classifieds/dev/ --framework netcoreapp3.1


UsersApi

dotnet lambda deploy-function --region us-east-1 --function-name "classifieds-users-api" --function-handler "Classifieds.UsersApi::UsersApi.Handler::FunctionHandlerAsync" --function-memory-size 192 --function-timeout 10 --function-runtime dotnetcore3.1 --project-location src/Classifieds.UsersApi --function-role classifieds-users-api-us-east-1-lambdaRole --framework-msbuild-parameters "-p:OutputType=lambda" --s3-bucket classifieds-dev-serverlessdeploymentbucket-hqb1affprtcz --s3-prefix serverless/classifieds/dev/ --framework netcoreapp3.1

Chat

dotnet lambda deploy-function --region us-east-1 --function-name "classifieds-chat" --function-handler "Classifieds.Chat::Chat.Function::FunctionHandlerAsync" --function-memory-size 512 --function-timeout 30 --function-runtime dotnetcore3.1 --project-location src/Classifieds.Chat --function-role classifieds-chat-us-east-1-lambdaRole --s3-bucket classifieds-dev-serverlessdeploymentbucket-hqb1affprtcz --s3-prefix serverless/classifieds/dev/ --framework netcoreapp3.1


Medi#!/bin/sh
curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh | sudo bash
sudo apt-get -y install gitlab-runner
curl -sSL https://get.docker.com/ | sh
docker run -d --name gitlab-runner --restart always \
  -v /srv/gitlab-runner/config:/etc/gitlab-runner \
  -v /var/run/docker.sock:/var/run/docker.sock \
  gitlab/gitlab-runner:latest
docker run --rm -v /srv/gitlab-runner/config:/etc/gitlab-runner gitlab/gitlab-runner register \
  --non-interactive \
  --executor "docker" \
  --docker-image amazonlinux:latest \
  --url "https://gitlab.com/" \
  --registration-token "xxxx" \
  --description "docker-runner" \
  --tag-list "docker,aws,classifieds,xxx" \
  --run-untagged="true" \
  --locked="false" \
  --access-level="not_protected" \
  --docker-volumes "/certs/client" \
  --docker-privilegeda

dotnet lambda deploy-function --region us-east-1 --function-name "classifieds-media-api" --function-handler "Classifieds.MediaApi::MediaApi.Handler::FunctionHandlerAsync" --function-memory-size 192 --function-timeout 10 --function-runtime dotnetcore3.1 --project-location src/Classifieds.MediaApi --function-role classifieds-media-api-us-east-1-lambdaRole --framework-msbuild-parameters "-p:OutputType=lambda" --s3-bucket classifieds-dev-serverlessdeploymentbucket-hqb1affprtcz --s3-prefix serverless/classifieds/dev/ --framework netcoreapp3.1




-----------------

Explore alternative packaging 


dotnet lambda package --project-location src/Classifieds.Chat --msbuild-parameters "-p:OutputType=lambda --self-contained true -r osx.10.13-x64" --framework netcoreapp3.1





ControlConnection: 05/04/2020 22:18:01.577 +00:00 #WARNING: Metadata.GetReplicas was called but there was no token map.


Cassandra.NoHostAvailableException: All hosts tried for query failed (tried 3.83.171.140:9142; 3.83.171.141:9142; ...), see Errors property for more info


--------------------

Go dynamic linksing mac

https://developpaper.com/go-uses-dynamic-link-library-shared-link-library-to-compile-and-generate-dynamic-link-executable/

bazel go monorepo

https://medium.com/@tduble94/create-go-monorepo-with-go-modules-and-bazel-95f00cf571d3

update repos

bazel run //:gazelle -- update-repos github.com/awslabs/aws-lambda-go-api-proxy


Update bazel workspace after installing package using go get

bazel run //:gazelle -- update-repos -from_file=go.mod

apple silicon chip bazel support - issuesm debugging, etc.

https://github.com/bazelbuild/rules_go/issues/2795

-------------------------------------------------------

wrp my-project


... scafs project


wrp api blogs

...

bulids as api…

how to deal with aws yml


-------------------------------------------------

EntityManager

save(entity)

- storage -- storeage adaptors
-- s3 --> saves to s3 file w/ config


POST /entity

-----------------------------------------------

vocab mapping elastic

PUT /classified_vocabularies
PUT /classified_vocabularies/_mapping
{
	"properties": {
		"userId" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        }
	}
}

feature sets index

PUT /classified_ads/_mapping
{
	"properties" : {
        "featureSets" : {
            "type" : "nested",
            "properties" : {
                "terms" : {
                    "type" : "nested",
                    "properties" : {
                        "humanName" : {
                            "type" : "text"
                        }
                    }
                }
            }
        }
    }
}


classified ads index:

{
  "classified_ads" : {
    "mappings" : {
      "properties" : {
        "attributes" : {
          "type" : "nested",
          "properties" : {
            "computedValue" : {
              "type" : "text",
              "fields" : {
                "keyword" : {
                  "type" : "keyword",
                  "ignore_above" : 256
                }
              }
            },
            "displayName" : {
              "type" : "text",
              "fields" : {
                "keyword" : {
                  "type" : "keyword",
                  "ignore_above" : 256
                }
              }
            },
            "intValue" : {
              "type" : "long"
            },
            "name" : {
              "type" : "text",
              "fields" : {
                "keyword" : {
                  "type" : "keyword",
                  "ignore_above" : 256
                }
              }
            },
            "type" : {
              "type" : "long"
            },
            "value" : {
              "type" : "text",
              "fields" : {
                "keyword" : {
                  "type" : "keyword",
                  "ignore_above" : 256
                }
              }
            }
          }
        },
        "cityDisplay" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        },
        "description" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        },
        "featureSets" : {
          "type": "nested",
          "properties" : {
            "humanName" : {
              "type" : "text",
              "fields" : {
                "keyword" : {
                  "type" : "keyword",
                  "ignore_above" : 256
                }
              }
            },
            "id" : {
              "type" : "text",
              "fields" : {
                "keyword" : {
                  "type" : "keyword",
                  "ignore_above" : 256
                }
              }
            },
            "machineName" : {
              "type" : "text",
              "fields" : {
                "keyword" : {
                  "type" : "keyword",
                  "ignore_above" : 256
                }
              }
            },
            "terms" : {
              "type": "nested",
              "properties" : {
                "children" : {
                  "properties" : {
                    "group" : {
                      "type" : "boolean"
                    },
                    "humanName" : {
                      "type" : "text",
                      "fields" : {
                        "keyword" : {
                          "type" : "keyword",
                          "ignore_above" : 256
                        }
                      }
                    },
                    "id" : {
                      "type" : "text",
                      "fields" : {
                        "keyword" : {
                          "type" : "keyword",
                          "ignore_above" : 256
                        }
                      }
                    },
                    "level" : {
                      "type" : "long"
                    },
                    "machineName" : {
                      "type" : "text",
                      "fields" : {
                        "keyword" : {
                          "type" : "keyword",
                          "ignore_above" : 256
                        }
                      }
                    },
                    "parentId" : {
                      "type" : "text",
                      "fields" : {
                        "keyword" : {
                          "type" : "keyword",
                          "ignore_above" : 256
                        }
                      }
                    },
                    "selected" : {
                      "type" : "boolean"
                    },
                    "vocabularyId" : {
                      "type" : "text",
                      "fields" : {
                        "keyword" : {
                          "type" : "keyword",
                          "ignore_above" : 256
                        }
                      }
                    },
                    "weight" : {
                      "type" : "long"
                    }
                  }
                },
                "group" : {
                  "type" : "boolean"
                },
                "humanName" : {
                  "type" : "text",
                  "fields" : {
                    "keyword" : {
                      "type" : "keyword",
                      "ignore_above" : 256
                    }
                  }
                },
                "id" : {
                  "type" : "text",
                  "fields" : {
                    "keyword" : {
                      "type" : "keyword",
                      "ignore_above" : 256
                    }
                  }
                },
                "level" : {
                  "type" : "long"
                },
                "machineName" : {
                  "type" : "text",
                  "fields" : {
                    "keyword" : {
                      "type" : "keyword",
                      "ignore_above" : 256
                    }
                  }
                },
                "parentId" : {
                  "type" : "text",
                  "fields" : {
                    "keyword" : {
                      "type" : "keyword",
                      "ignore_above" : 256
                    }
                  }
                },
                "selected" : {
                  "type" : "boolean"
                },
                "vocabularyId" : {
                  "type" : "text",
                  "fields" : {
                    "keyword" : {
                      "type" : "keyword",
                      "ignore_above" : 256
                    }
                  }
                },
                "weight" : {
                  "type" : "long"
                }
              }
            },
            "userId" : {
              "type" : "text",
              "fields" : {
                "keyword" : {
                  "type" : "keyword",
                  "ignore_above" : 256
                }
              }
            }
          }
        },
        "id" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        },
        "images" : {
          "type" : "nested",
          "properties" : {
            "id" : {
              "type" : "text",
              "fields" : {
                "keyword" : {
                  "type" : "keyword",
                  "ignore_above" : 256
                }
              }
            },
            "path" : {
              "type" : "text",
              "fields" : {
                "keyword" : {
                  "type" : "keyword",
                  "ignore_above" : 256
                }
              }
            },
            "weight" : {
              "type" : "long"
            }
          }
        },
        "location" : {
          "type" : "geo_point"
        },
        "profileId" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        },
        "status" : {
          "type" : "integer"
        },
        "title" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        },
        "typeId" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        },
        "userId" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        }
      }
    }
  }
}


---------------------------------------


editors: 

https://ourcodeworld.com/articles/read/309/top-5-best-code-editor-plugins-written-in-javascript


pages - dynamic pages
blocks? - dynamic blocks that be injected into layout?

entity displays

- view
 -- nested swappable displays by entity / type / rules???
 
 
 type overlays - override type data such as snippets per profile / context?
 
 
 
 cloud front invalidation api (php)
 
 https://docs.amazonaws.cn/en_us/sdk-for-php/v3/developer-guide/cloudfront-example-invalidation.html
 
 
 -------------------------------------
 
 test request
 
 " {\"terms\":[{\"children\":[{\"children\":[],\"id\":\"5e90a0e13aef90dad981b8b0\",\"parentId\":\"5e90a0dd3aef90dad981b8af\",\"machineName\":\"child 1\",\"humanName\":\"child 1\",\"weight\":1,\"group\":false,\"level\":1,\"selected\":false},{\"children\":[],\"id\":\"5e90a0e63aef90dad981b8b1\",\"parentId\":\"5e90a0dd3aef90dad981b8af\",\"machineName\":\"child 2\",\"humanName\":\"child 2\",\"weight\":2,\"group\":false,\"level\":1,\"selected\":false}],\"id\":\"5e90a0dd3aef90dad981b8af\",\"machineName\":\"root 1\",\"humanName\":\"root 1\",\"weight\":1,\"group\":false,\"level\":0,\"selected\":true}],\"machineName\":\"my_new_cvocab\",\"humanName\":\"My new vocab\", \"id\": \"04a5ec9a-9bc7-11ea-b40e-1e96a8c2ad8a\"}"


cmd:

SLS_DEBUG=* serverless invoke local --function taxonomy-api --path ./api/taxonomy/test_data/update_vocab.json
SLS_DEBUG=* serverless invoke local --function profiles-api --path ./api/profiles/test_data/get_profilenavitems.json

--------------------------------------

EntityApi
SearchApi
IndexEntity
ValidateEntity

--------------------------

proxy function
combinator - execute two queries - will require another function still... --- call function pipeline

{{ items := (query "profilenavitem" . ) }} -> execute separate query (nested query)
{{ ids := (lambda "xxxxx" $ids) }}


{
	queries: [
		{"query"}
		{"func": "name_of_function"}
		{"query"}
	]
}

------------------

Entity Ownership
Entity Workflows
Entity Permissions

indexer
media upload
fix location
update rules for models and fix broken api endpoints if any exist
manage ad state - initial submitted - change - restricted to admin

------------------------------------------------------

s3 ducket policy cloud front

{
    "Version": "2008-10-17",
    "Id": "PolicyForCloudFrontPrivateContent",
    "Statement": [
        {
            "Sid": "1",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::cloudfront:user/CloudFront Origin Access Identity ELFT9608GTDA6"
            },
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::classifieds-ui-dev/*"
        }
    ]
}

-------------------------------------------------------

cache control


https://varvy.com/pagespeed/cache-control.html#headers

# One year for image files
<filesMatch ".(jpg|jpeg|png|gif|ico)$">
Header set Cache-Control "max-age=31536000, public"
</filesMatch>

# One month for css and js
<filesMatch ".(css|js)$">
Header set Cache-Control "max-age=2628000, public"
</filesMatch>

------------------------------------------------------

taking photos:

https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Taking_still_photos

------------------------------------------------------

features aggregate query

GET /classified_ads/_search
{
    "aggs": {
        "features": {
            "aggs": {
                "feature_names": {
                    "terms": {
                        "field": "featureSets.terms.humanName.keyword"
                    }
                }
            },
            "nested": {
                "path": "featureSets.terms"
            }
        }
    },
    "query": {
        "bool": {
            "filter": [
                {
                    "term": {
                        "typeId.keyword": {
                            "value": "5665f5f8-5533-4aa1-96f4-b78e02714de0"
                        }
                    }
                }
            ]
        }
    },
    "size": 0
}


with search

	
{
    "aggs": {
        "features": {
            "aggs": {
                "features_filtered": {
                    "aggs": {
                        "feature_names": {
                            "terms": {
                                "field": "featureSets.terms.humanName.keyword"
                            }
                        }
                    },
                    "filter": {
                        "bool": {
                            "should": [
                                {
                                    "match": {
                                        "featureSets.terms.humanName": {
                                            "query": "grill"
                                        }
                                    }
                                }
                            ]
                        }
                    }
                }
            },
            "nested": {
                "path": "featureSets.terms"
            }
        }
    },
    "query": {
        "bool": {
            "filter": [
                {
                    "term": {
                        "typeId.keyword": {
                            "value": "5665f5f8-5533-4aa1-96f4-b78e02714de0"
                        }
                    }
                }
            ]
        }
    },
    "size": 0
}

------------------------------------

angular 

dynamic content viewer

https://stackblitz.com/edit/angular-dynamic-content-viewer?file=app%2Fapp.module.ts

------------------------------------

routerLink

https://github.com/jfcere/ngx-markdown/issues/125




------------------------------------



chat

- leads go to profiles??? - this sounds right.
leads
- senderid
- owner (profile)
- ownerid) {id}
- target (ad)
- targetId {id}
- email
- phone
- message
- createdat

------------------------
leads
------------------------
(profile_id,ad_id)created
profile_id
ad_id
sender_id
email
phone
message
created

- list all leads for profile 123



pages
- route
- block

blocks

- display all ad leads for owner (profile=123)
(owner,ownerid,target,targetid),createdat

- get all favorites for user 1

(userid, typeid, listname)

- display all favorites lists for user 1

(userid, typeid) listname, createdat


flags -- ie (favorites, wishlist, etc) -- dynamic flags???? 
- userId
- typeId [wishlist, favorites, cart, etc, conversations) ---
- listname
- target (ad) -- cart could use this??? - possibly?  userId |entity - metadata - price???? - hmm...
- targetId
- metadata (json field)
- createdat

flag -> order (ecomm)

- get all users

-- subscribe to notifictions for search matches (new items) -save searches - houses in x area between x and y price , etc.

lead -> conversation (right)??? - sounds right?? - reusablity but should create separate branch so lead -> conv don't bix with straight up chats??? - prob


-- start simple?? - probably best
pages (possibly)
(site)path
- site
- path
- title
- body (markdown) -- parse on server or front-end - who knows???
  -- allow component embedding??? - possibly.
  -- we could extend markdown with server and client functions??? - maybe.
- createdat

https://github.com/bertrandg/angular-split/blob/master/projects/angular-split/src/lib/component/split.component.ts -- splitting panels in angular

--------------------


grid
--------------------------
(site)group, weight   rows|cols|x|y
(site)group, weight   rows|cols|x|y


      <div formArrayName="panels">
        <div formControlName="{{i}}">
          <div class="panel" formArrayName="panes">
            <ng-container *ngFor="let pane of panelPanes(i).controls; let j = index">
              <classifieds-ui-editable-pane (edit)="onPaneEdit(i, j)" (delete)="onPaneDelete(i, j)" [providerName]="panelPaneProvider(i, j)" [settings]="panelPaneSettings(i, j)"></classifieds-ui-editable-pane>
            </ng-container>
          </div>
        </div>
      </div>

-----------------

https://netbasal.com/the-need-for-speed-lazy-load-non-routable-modules-in-angular-30c8f1c33093
https://medium.com/@MokkappsDev/manually-lazy-load-modules-and-components-in-angular-99b845104ef9



-----------------

grid-builder.component
content-editor.component




path

  
  https://medium.com/@techinscribed/authenticated-serverless-websockets-using-api-gateway-golang-lambda-6e661216638


- layout

- where to display page links??? - how using layouts - attachments - entity? - layout is entity


- abuase detection strategy???

websocat -q -uU wss://61rdyvvayj.execute-api.us-east-1.amazonaws.com/dev?Auth=pass> /dev/null

- entity/builder

- extend
- add | modify based on request params rules

[
	{
		"match": {
			"singularName": "ad"
		}
		"add": [
			{
				finders: {
					"features": {
						"factory": "elastictemplatefinder"
					}
				}
			}
		]
	}
]

[
	{
		"rule": "chat*",
		"manager": {
			"finders": {
				"default": {
					"factory": "cqltemplatefinder",
					"config": {
						"aliases": {
							"recipientid": "recipientId",
						}
					}
				}
			}
		} 
	}
	{
		"rule": "ad*|profile*|vocabulary*",
		"manager": {
			"finders": {
				"default": {
					"factory": "elastictemplatefinder",
					"ifconfig=ad": {
					}
				}
			}
		}
	}
]

-----------------------------------------------------------


[
	{
		"name": "adefault"
		"rule": "ad*|profile*|vocabulary*",
		"manager": {
			"finders": {
				"default": {
					"factory": "elastic/templatefinder"
				}
			},
			"loaders": {
				"default": {
					"factory": "s3/loader",
					"config": {
						"bucket": "classifieds-ui-dev"
					}
				}
			},
			"storages": {
				"default": {
					"factory": "s3/storage",
					"config": {
						"bucket": "classifieds-ui-dev"
					}
				},
				"elastic": {
					"factory": "elastic/storage"
				}
			}
		}
	}
	{
		"rule": "adfeatures",
		"manager": {
			"extends": "addefault",
			"finders": {
				"features": {
					{
						"factory": "elastic/templatefinder",
						"config": {
							"collectionKey": "",
							"objectKey": ""
						}
					}
				}
			}
		}
	}
]

func NewDefaultManager(config DefaultManagerConfig) EntityManager {
	return EntityManager{
		Config: EntityConfig{
			SingularName: config.SingularName,
			PluralName:   config.PluralName,
			IdKey:        "id",
		},
		Creator: DefaultCreatorAdaptor{
			Config: DefaultCreatorConfig{
				Lambda: config.Lambda,
				UserId: config.UserId,
				Save:   "default",
			},
		},
		Finders: map[string]Finder{
			"default": ElasticTemplateFinder{
				Config: ElasticTemplateFinderConfig{
					Index:         config.Index,
					Client:        config.EsClient,
					Template:      config.Template,
					CollectionKey: "hits.hits",
					ObjectKey:     "_source",
				},
			},
		},
		Loaders: map[string]Loader{
			"default": S3LoaderAdaptor{
				Config: S3AdaptorConfig{
					Session: config.Session,
					Bucket:  "classifieds-ui-dev",
					Prefix:  config.PluralName + "/",
				},
			},
		},
		Storages: map[string]Storage{
			"default": S3StorageAdaptor{
				Config: S3AdaptorConfig{
					Session: config.Session,
					Bucket:  "classifieds-ui-dev",
					Prefix:  config.PluralName + "/",
				},
			},
			"elastic": ElasticStorageAdaptor{
				Config: ElasticAdaptorConfig{
					Index:  config.Index,
					Client: config.EsClient,
				},
			},
		},
	}
}



------------------------------------------------

angular plugin system:

https://medium.com/angular-in-depth/building-extensible-dynamic-pluggable-enterprise-application-with-angular-aed8979faba5
https://www.angulararchitects.io/aktuelles/architecture-with-angular-ivy-part-2-higher-order-and-dynamic-components/

---------------------------------------------

playing card detection

https://github.com/geaxgx/playing-card-detection
https://github.com/predrag-njegovanovic/poker-hand-recognition/tree/master/src






pagePlugin (page|form)
|| pageDisplay ???

https://stackoverflow.com/questions/60971689/how-to-dynamically-lazy-load-module-angular-9
https://www.reddit.com/r/angular/comments/dyi5sy/dynamically_loading_angular_libraries_as_plugins/


-------------------------------------

Can't resolve errors

https://stackoverflow.com/questions/51087330/angular-6-many-cant-resolve-errors-crypto-fs-http-https-net-path-stream/52367183#52367183
