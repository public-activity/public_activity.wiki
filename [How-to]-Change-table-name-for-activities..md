The default ActiveRecord table name for Activity model is `activities`. 

If for some reason you want to change it (for example: you already have an `activities` table in your existing application). You can do that through the config block:


Create `config/initializers/public_activity.rb` file and save the following code in it:

```ruby
PublicActivity::Config.set do
  table_name "my_activities"
end
```

where `my_activities` is your own name.

