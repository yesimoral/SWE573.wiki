In this page, you can find the description of the architectural design of the system and related diagrams.

Structure of Angular Applications

Almost every Angular application has the following structure.

![](http://tutorialspointexamples.com/wp-content/uploads/2016/03/angularjs-architecture1.jpg)

**Controllers**

1. mapController()
2. twitterController()

**Views**

1. Dashboard (connected to twitterController)
2. WorldMap (connected to mapController)
3. TimeMap (connected to mapController)
4. TweetTimer (connected to twitterController)

![](https://github.com/yesimoral/SWE573/blob/master/myFollowerz.JPG)

**Twitter API**
1. The REST APIs provide programmatic access to read and write Twitter data. Create a new Tweet, read user profile and follower data, and more. The [twitter REST API](https://dev.twitter.com/overview/api) identifies Twitter applications and users using OAuth; responses are in JSON format.

**OAuth**
Twitter uses [OAuth](https://dev.twitter.com/oauth) to provide authorized access to its API. This is the most common form of resource authentication in Twitter’s OAuth 1.0a implementation. A signed request identifies an application’s identity in addition to the identity accompanying granted permissions of the end-user the application is making API calls on behalf of, represented by the user’s access token.