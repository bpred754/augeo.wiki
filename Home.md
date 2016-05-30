##Design
Due to the nature of web applications, [Augeo](http://augeo.io) uses many different technologies. For instance, [Augeo](http://augeo.io) is a single page application currently running on the MEAN stack. That is [MongoDB](https://www.mongodb.com/), [ExpressJs](http://expressjs.com/), [AngularJs](https://angularjs.org/), and [NodeJs](https://nodejs.org/en/). The client/ front end is written using AngularJs v1.5.3 and communicates with the server via [APIs](https://github.com/bpred754/augeo/tree/master/src/api) written using Node's Express framework. The [APIs](https://github.com/bpred754/augeo/tree/master/src/api) act as 'Controllers', if you're familiar with MVC (Model-View-Controller), and leverage [service](https://github.com/bpred754/augeo/tree/master/src/service) objects to perform business logic. [Augeo](http://augeo.io)'s [database layer](https://github.com/bpred754/augeo/tree/master/src/model) is implemented in MongoDB, a NoSQL solution that works seamlessly with NodeJS since they both employ JavaScript and JSON.

#### A Simple Request
To best understand how the application was designed, it might be easiest to walk through some examples. Lets start with the process for a user to login. First, the client must send a post request to [Augeo](http://augeo.io)'s server specifying a login with the user's credentials.

<p align="center">
  <img src="https://github.com/bpred754/augeo/blob/master/src/public/image/wiki/design/angular-to-node.png"/>
</p>

Once the NodeJs backend receives the login request, it is forwarded to the [user-api](https://github.com/bpred754/augeo/blob/master/src/api/user-api.js). From there, the [user-service](https://github.com/bpred754/augeo/blob/master/src/service/user-service.js) is leveraged to verify the user's credentials and to obtain the user's information.

<p align="center">
  <img src="https://github.com/bpred754/augeo/blob/master/src/public/image/wiki/design/node-to-mongo.png"/>
</p>

This is a simplified example of the login procedure, however it gives a high level overview of processing a request. At the time of writing, the [Augeo](http://augeo.io) application only has 2 [APIs](https://github.com/bpred754/augeo/tree/master/src/api). The [user-api](https://github.com/bpred754/augeo/blob/master/src/api/user-api.js), as seen in the example of above, and a [twitter-api](https://github.com/bpred754/augeo/blob/master/src/api/twitter-api.js) that is responsible for accessing and updating users Twitter information. All requests pertaining to these [APIs](https://github.com/bpred754/augeo/tree/master/src/api) will more or less follow the same flow.

#### Twitter REST Queue
When a person signs up with [Augeo](http://augeo.io), the first task is to retrieve all their past Twitter activity (i.e., Tweets and Mentions). Due to Twitter’s data restrictions requests can only be made periodically. Therefore, a [queueing system](https://github.com/bpred754/augeo/blob/master/src/queue/twitter-rest-queue.js) had to be implemented to reduce the amount of traffic to Twitter. Twitter has separate API end points for retrieving tweets and mentions, thus two [queues](https://github.com/bpred754/augeo/blob/master/src/queue/twitter-rest-queue.js) are used to simultaneously retrieve users data. The [API calls](https://github.com/bpred754/augeo/blob/master/src/interface/twitter-interface.js) have different rate limits, 1 request every 3 seconds for retrieving a user's tweets, and 1 request every minute for retrieving a user's mentions.

<p align="center">
  <img src="https://github.com/bpred754/augeo/blob/master/src/public/image/wiki/design/twitter-rest-queue.png"/>
</p>

Most APIs have some sort of rate limit for requests hitting their servers, so this system will be important when expanding [Augeo](http://augeo.io) to different [interfaces](https://github.com/bpred754/augeo/wiki/Vision).

#### Twitter Stream Queue
The [REST queue](https://github.com/bpred754/augeo/blob/master/src/queue/twitter-rest-queue.js) tackles the problem of retrieving _past_ Twitter activity, but it doesn't necessarily make sense to use the [REST queue](https://github.com/bpred754/augeo/blob/master/src/queue/twitter-rest-queue.js) to capture real time data. That is where the [Stream Queue](https://github.com/bpred754/augeo/blob/master/src/queue/twitter-stream-queue.js) comes into play. Twitter's API has a way to open up a stream connection with 3rd party applications. The [stream](https://github.com/bpred754/augeo/blob/master/src/queue/twitter-stream-queue.js) is configured in [Augeo](http://augeo.io) such that whenever a user tweets or is mentioned, an event will fire. Since it is possible for multiple users to have events triggered at the same time, the [Stream Queue](https://github.com/bpred754/augeo/blob/master/src/queue/twitter-stream-queue.js) will capture the events to ensure they are all accounted for.

<p align="center">
  <img src="https://github.com/bpred754/augeo/blob/master/src/public/image/wiki/design/twitter-stream-queue.png"/>
</p>

#### Schemas
MongoDB does not require schemas, however it is a component of the [Mongoose](http://mongoosejs.com/) library which gives structure to documents that reside in the collections. [Augeo](http://augeo.io) has 3 collections and corresponding Mongoose [schemas](https://github.com/bpred754/augeo/tree/master/src/model/schema), one for [Tweets](https://github.com/bpred754/augeo/blob/master/src/model/schema/TWEET.js), [Mentions](https://github.com/bpred754/augeo/blob/master/src/model/schema/MENTION.js), and [Users](https://github.com/bpred754/augeo/blob/master/src/model/schema/USER.js). Documents in the [Tweet collection](https://github.com/bpred754/augeo/blob/master/src/model/schema/TWEET.js) contain all pertinent information about the users tweet. The documents in the [Mention collection](https://github.com/bpred754/augeo/blob/master/src/model/schema/MENTION.js) contain a tweet ID that links to a tweet in the Tweet collection and a mentionee screen name (user being mentioned in tweet). Finally, the [User collection](https://github.com/bpred754/augeo/blob/master/src/model/schema/USER.js) contains documents for all the users that have signed up with [Augeo](http://augeo.io).

#### Natural Language Processing
Classifying users online activity into skills is the heart of [Augeo](http://augeo.io), and that is where Natural Language Processing (NLP) comes into effect. Specifically, the Naive Bayes [classifying algorithm](https://en.wikipedia.org/wiki/Naive_Bayes_classifier) is trained and used on user data. Currently, the classification process is relatively simple. Words are first categorized into 3 tiers for each skill where Tier 1 words are given more weight than Tier 2 words and Tier 2 words are given more weight than Tier 3 words. These words are then fed to the Naive Bayes training algorithm, and a [JSON file](https://github.com/bpred754/augeo/blob/master/classifier/TwitterClassifier.json) is produced that represents the classifier. As user activity comes into [Augeo](http://augeo.io)'s servers, the activity is ran by the classifier and classified accordingly. Since the algorithm isn't perfect, it is our intention to create a [flagging system](https://github.com/bpred754/augeo/milestones/Feature%20-%20Flagging) that allows users to request a classification change. With a combination of improving the [classification algorithm](https://github.com/bpred754/augeo/blob/master/src/classifier/twitter-classifier.js) and implementing a [flagging system](https://github.com/bpred754/augeo/milestones/Feature%20-%20Flagging), the result should give users a seamless [Augeo](http://augeo.io) experience.

#### Conclusion
A great design will ensure [Augeo](http://augeo.io) is maintainable and will reduce the amount of defects over the lifetime of the project. Therefore, we are welcome to feedback and other design considerations. If you have any ideas or suggestions please leave a comment in our [design forum](https://github.com/bpred754/augeo/issues/3) in the issues section of this repository. If you are interested in contributing to [Augeo](http://augeo.io), head over to our [contributing](https://github.com/bpred754/augeo/blob/master/CONTRIBUTING.md) page to gather details on [app installation](https://github.com/bpred754/augeo/wiki/Installation) and our coding standards.

