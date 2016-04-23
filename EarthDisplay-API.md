# Rough interface...

Try to send tweets in big arrays so we don't have a lot of overhead sending tweets one at a time.
```
DisplayTweets([{
  timestamp: Date / number (optional),
  link: (optional),
  username: (optional),
  tweet: String (required)
}])
```