**# CHALLENGE -  Notify users via a posting digest

## ISSUE - Notify frequency, and composition of message

The challenge is how to structure the message body and if it is possible to merge postings into one email rather than send out a lot of messages. Is gcNotify an option?

### Message composition

* body

standard message type
able to merge multiple messaages

* message elements

sender, recipient
topic - one line
topic url link

### investigation

* gcNotify
* alternatives
* custom

### Recommendation:

https://docs.notifications.service.gov.uk/rest-api.html#architecture-for-getting-received-text-messages


## ISSUE - Voting

Many similar products have the concept of voting for posts and comments. The pros and cons are discussed here:

### Post Voting

* pro : indicates community resonance on a topic
* con : becomes a popularity contest and can result in potential posters wishing to reduce the risk of being identified with a posting that receives a lot of downvotes

### Comment Voting
* pro  : unlike post voting which is sharing a suggestion/experience within a community a comment is a reaction to that post. Allowing a vote shows the uptake in an opinion/experience 
* con : similar to the con on a post vote, allowing voting on a comment can chill opinions that are not favourable. The aim should not be to diminish contributions.

### Recommendation:

Do not allow voting on a posting as we wish to foster contributions of experiences and practices. 
Initially allow voting on comments to gauge the impact of this. Seek user feedback for this feature.

Use  tags on posts to show interest as opposed to upvoting and downvoting.

Tagged posts will show higher up in the feed and users can select which tags they want to show.

Why not tags and voting? 

Simple is better. The user wants to see say a post that is a “Quick Read”. They select that they want to see posts with the “Quick Read” tag and the one at the top of the list is most popular based on tags (without voting). If voting was also introduced, it would add complexity and be somewhat redundant.


### Reference:
[Article](https://www.businesstoday.in/magazine/features/story/reddit-powerful-tool-as-well-as-destroyer-of-reputation-59095-2016-03-03)

**# CHALLENGE -  Users can subscribe for email digests of community posts that interest them**
## ISSUE -  How to trigger the Update Notification Frequency?

The user profile is stored in the Mongodb server. One setting is "**Update Notification Frequency**".  
We need to create some logic that polls the current time and checks the database in regular intervals for a match which triggers a buildEmailDigest function which tallies up how many posts were created in that time interval and packages them up and sends out a link to the subscriber letting them know
they then click that link to see their '**MyNewPosts**' page.

### investigate these links and topics
*  [Send and Schedule emails from a node.js app](https://blog.greenroots.info/send-and-schedule-e-mails-from-a-nodejs-app)
*  [node-cron vs node-schedule](https://blog.logrocket.com/comparing-best-node-js-schedulers/)
*  [Using CHES - Specification](https://bcgov.github.io/common-service-showcase/services/ches.html)
*  [CHES showcase app](https://chess.apps.silver.devops.gov.bc.ca/app/)
*  long polling in MERN
*  callbacks
*  socket.io 

**# CHALLENGE -  Hosting on OpenShift**
## ISSUE -  How to learn and onboard to the BCGov PaaS openShift Platform?

Currently for our solution we are developing on local machine and testing on Netlify. Our intended deployment path is to rehost on the BC Gov OpenShift platform.

### What will help us solve this challenge?
1. leverage the knowledge of in house staff (Poornima).

### investigate these links and topics

* [OpenShift Adoption](https://developer.gov.bc.ca/topic/featured/Service-Overview-for-BC-Government-Private-Cloud-as-a-ServiceOpenshift-4-Platform)
* [Developing for OpenShift](https://github.com/bcgov/CITZ-IMB-Capstone2020/blob/master/docs/Solution%20Readme.md#deploying-to-openshift)

**# CHALLENGE -  Using IDIR authentication**
## ISSUE -  How to integrate KeyCloak?

Currently in our solution we have a user sign on page that asks users for their user credentials which are stored in the user table of our mongodb . The password is bcrypt'd and we use JWTs for token based authorization. In our preferred Identity management system we wish to incorporate the BCGov KeyCloak standard.

### What will help us solve this challenge?

### investigate these links and topics
*  [developer.bcgov resources](https://developer.gov.bc.ca/Authentication-and-Authorization/Request-SSO-Client-Creation)
*  [Realm-o-matic](https://github.com/bcgov/realm-o-matic)
*  [Keycloak] (https://scalac.io/blog/user-authentication-keycloak-1/)
*  [Vue Scaffolding example](https://github.com/bcgov/vue-scaffold)
*  [JAG File Submission project](https://github.com/bcgov/jag-file-submission)