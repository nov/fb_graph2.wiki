h1. Reading Inbox/Messages

h2. Get a User's Messages

```ruby
me = FbGraph2::User.me(ACCESS_TOKEN)
messages = me.inbox
```
