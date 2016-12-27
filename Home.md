Due to the nature of web applications, [Augeo](https://www.augeo.io/login) uses many different technologies. For instance, [Augeo](https://www.augeo.io/login) is a single page application currently running on the MEAN stack. That is [MongoDB](https://www.mongodb.com/), [ExpressJs](http://expressjs.com/), [AngularJs](https://angularjs.org/), and [NodeJs](https://nodejs.org/en/). The client/ front end is written using AngularJs v1.5.3 and communicates with the server via [APIs](https://github.com/bpred754/augeo/tree/master/src/api) written using Node's Express framework. The [APIs](https://github.com/bpred754/augeo/tree/master/src/api) act as 'Controllers', if you're familiar with MVC (Model-View-Controller), and leverage [service](https://github.com/bpred754/augeo/tree/master/src/service) objects to perform business logic. [Augeo](https://www.augeo.io/login)'s [database layer](https://github.com/bpred754/augeo/tree/master/src/model) is implemented in MongoDB, a NoSQL solution that works seamlessly with NodeJS since they both employ JavaScript and JSON.

#### A Simple Request
To best understand how the application was designed, it might be easiest to walk through some examples. Lets start with the process for a user to login. First, the client must send a post request to [Augeo](https://www.augeo.io/login)'s server specifying a login with the user's credentials.

<p align="center">
  <img src="https://github.com/bpred754/augeo/blob/master/src/public/image/wiki/design/angular-to-node.png"/>
</p>

Once the NodeJs backend receives the login request, it is forwarded to the [user-api](https://github.com/bpred754/augeo/blob/master/src/api/user-api.js). From there, the [user-service](https://github.com/bpred754/augeo/blob/master/src/service/user-service.js) is leveraged to verify the user's credentials and to obtain the user's information.

<p align="center">
  <img src="https://github.com/bpred754/augeo/blob/master/src/public/image/wiki/design/node-to-mongo.png"/>
</p>

This is a simplified example of the login procedure, however it gives a high level overview of processing a request. The application currently consists of the following APIs:

* [augeo-api](https://github.com/bpred754/augeo/blob/master/src/api/augeo-api.js) - high level API that routes requests to a specific API
* [github-api](https://github.com/bpred754/augeo/blob/master/src/api/github-api.js) - API responsible for Github specific requests
* [twitter-api](https://github.com/bpred754/augeo/blob/master/src/api/twitter-api.js) - API responsible for Twitter specific requests
* [user-api](https://github.com/bpred754/augeo/blob/master/src/api/user-api.js) - API responsible for Augeo user requests     

All requests pertaining to these [APIs](https://github.com/bpred754/augeo/tree/master/src/api) will more or less follow the same flow.

#### Twitter Event Queues
When a person signs up with [Augeo](https://www.augeo.io/login), the first task is to retrieve all their past Twitter activity (i.e., Tweets and Mentions). Due to Twitter’s data restrictions requests can only be made periodically. Therefore, a [queueing system](https://github.com/bpred754/augeo/blob/master/src/queue/twitter-event-queue.js) had to be implemented to reduce the amount of traffic to Twitter. Twitter has separate API end points for retrieving tweets and mentions, thus two [queues](https://github.com/bpred754/augeo/blob/master/src/queue/twitter-event-queue.js) are used to simultaneously retrieve users data. The [API calls](https://github.com/bpred754/augeo/blob/master/src/interface/twitter-interface.js) have different rate limits, 1 request every 3 seconds for retrieving a user's tweets, and 1 request every minute for retrieving a user's mentions.

<p align="center">
  <img src="https://github.com/bpred754/augeo/blob/master/src/public/image/wiki/design/twitter-rest-queue.png"/>
</p>

Most APIs have some sort of rate limit for requests hitting their servers, so this system will be important when expanding [Augeo](https://www.augeo.io/login) to different [interfaces](https://github.com/bpred754/augeo/wiki/Vision).

#### Twitter Stream Queue
The [Event queue](https://github.com/bpred754/augeo/blob/master/src/queue/twitter-event-queue.js) tackles the problem of retrieving _past_ Twitter activity, but it doesn't necessarily make sense to use the [Event queue](https://github.com/bpred754/augeo/blob/master/src/queue/twitter-rest-queue.js) to capture real time data. That is where the [Stream Queue](https://github.com/bpred754/augeo/blob/master/src/queue/twitter-stream-queue.js) comes into play. Twitter's API has a way to open up a stream connection with 3rd party applications. The [stream](https://github.com/bpred754/augeo/blob/master/src/queue/twitter-stream-queue.js) is configured in [Augeo](https://www.augeo.io/login) such that whenever a user tweets or is mentioned, an event will fire. Since it is possible for multiple users to have events triggered at the same time, the [Stream Queue](https://github.com/bpred754/augeo/blob/master/src/queue/twitter-stream-queue.js) will capture the events to ensure they are all accounted for.

<p align="center">
  <img src="https://github.com/bpred754/augeo/blob/master/src/public/image/wiki/design/twitter-stream-queue.png"/>
</p>

#### Github Event Queue
The [Github Event Queue](https://github.com/bpred754/augeo/blob/master/src/queue/github-event-queue.js) is used to capture [commits](https://github.com/bpred754/augeo/blob/master/src/model/schema/github/commit.js) pushed by the authenticated [Github](https://github.com) user. This queue is very similar to the [Twitter Event Queue](https://github.com/bpred754/augeo/blob/master/src/queue/twitter-event-queue.js), but instead of executing a [queue-task](https://github.com/bpred754/augeo/blob/master/src/queue-task/github/github-event-task.js) and disregarding it afterwards, a [queue-task](https://github.com/bpred754/augeo/blob/master/src/queue-task/github/github-event-task.js) will be placed back onto the [queue](https://github.com/bpred754/augeo/blob/master/src/queue/github-event-queue.js) to be executed again. We refer to this as a revolving queue. Since [Github](https://github.com) does not have a Stream API, the revolving queue will continuously poll [Github](https://github.com) for updates.

#### Fitbit Event Queue
The [Fitbit Event Queue](https://github.com/bpred754/augeo/blob/master/src/queue/fitbit-event-queue.js) is a revolving queue very similar to the [Github Event Queue](https://github.com/bpred754/augeo/blob/master/src/queue/github-event-queue.js), but with one major difference. Since Github has a rate limit on an application basis, requests can only be made periodically, no matter which user it is. With the Fitbit API, the rate limit is dependent on the user, not the application. Therefore, a request per user can be made every queue iteration. 

#### Schemas
MongoDB does not require schemas, however it is a component of the [Mongoose](http://mongoosejs.com/) library which gives structure to documents that reside in the collections. 

Currently, the application enforces the following schemas:

* [AUGEO_ACTIVITY](https://github.com/bpred754/augeo/blob/master/src/model/schema/augeo/activity.js) - Contains data specific to an [Augeo](https://www.augeo.io) activity that is generated by an interface (e.g., Twitter and Github).
* [AUGEO_USER](https://github.com/bpred754/augeo/blob/master/src/model/schema/augeo/user.js) - Contains data specific to an [Augeo](https://www.augeo.io) user including signup information and skill data.
* [GITHUB_COMMIT](https://github.com/bpred754/augeo/blob/master/src/model/schema/github/commit.js) - Contains all relevant information from a git commit that was pushed to Github.
* [GITHUB_USER](https://github.com/bpred754/augeo/blob/master/src/model/schema/github/user.js) - Contains user information from Github.
* [TWITTER_TWEET](https://github.com/bpred754/augeo/blob/master/src/model/schema/twitter/tweet.js) - Contains all relevant information from a tweet from Twitter.
* [TWITTER_USER](https://github.com/bpred754/augeo/blob/master/src/model/schema/twitter/user.js) - Contains user information from Twitter.

#### Natural Language Processing
Classifying users online activity into skills is the heart of [Augeo](https://www.augeo.io/login), and that is where Natural Language Processing (NLP) comes into effect. Specifically, the Naive Bayes [classifying algorithm](https://en.wikipedia.org/wiki/Naive_Bayes_classifier) is trained and used on user data. Currently, the classification process is relatively simple. Words are first categorized into 3 tiers for each skill where Tier 1 words are given more weight than Tier 2 words and Tier 2 words are given more weight than Tier 3 words. These words are then fed to the Naive Bayes training algorithm, and a [JSON file](https://github.com/bpred754/augeo/blob/master/classifier/TwitterClassifier.json) is produced that represents the classifier. As user activity comes into [Augeo](https://www.augeo.io/login)'s servers, the activity is ran by the classifier and classified accordingly. Since the algorithm isn't perfect, it is our intention to create a [flagging system](https://github.com/bpred754/augeo/milestones/Feature%20-%20Flagging) that allows users to request a classification change. With a combination of improving the [classification algorithm](https://github.com/bpred754/augeo/blob/master/src/classifier/app-classifier.js) and implementing a [flagging system](https://github.com/bpred754/augeo/milestones/Feature%20-%20Flagging), the result should give users a seamless [Augeo](https://www.augeo.io/login) experience.

#### Conclusion
A great design will ensure [Augeo](https://www.augeo.io/login) is maintainable and will reduce the amount of defects over the lifetime of the project. Therefore, we are welcome to feedback and other design considerations. If you have any ideas or suggestions please leave a comment in our [design forum](https://github.com/bpred754/augeo/issues/3) in the issues section of this repository. If you are interested in contributing to [Augeo](https://www.augeo.io/login), head over to our [contributing](https://github.com/bpred754/augeo/blob/master/CONTRIBUTING.md) page to gather details on [app installation](https://github.com/bpred754/augeo/wiki/Installation) and our coding standards.

