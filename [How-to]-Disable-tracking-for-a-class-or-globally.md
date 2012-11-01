If you need to disable tracking temporarily, for example in tests or `db/seeds.rb` then you can use `PublicActivity.enabled=` attribute like below:

```ruby
# Disable p_a globally
PublicActivity.enabled = false

# Perform some operations that would normally be tracked by p_a:
Article.create(:title => "New article")

# Switch it back on
PublicActivity.enabled = true
```

You can also disable public_activity for a specific class:

```ruby
# Disable p_a for Article class
Article.public_activity_off

# p_a will not do anything here:
@article = Article.create(:title => "New article")

# But will be enabled for other classes:
# (creation of the comment will be recorded if you are tracking the Comment class)
@article.comments.create(:body => "some comment!") 

# Enable it again for Article:
Article.public_activity_on
```

