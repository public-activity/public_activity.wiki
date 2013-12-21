**THIS PAGE TARGETS THE 1.0+ VERSIONS, THIS FEATURE IS NOT AVAILABLE PRIOR TO THAT VERSION**

***

Besides the few fields that every Activity has (`key;owner;recipient;trackable;parameters`), you can also set custom fields. This could be very beneficial, as `parameters` are a serialized hash, which cannot be queried easily from the database. That being said, use custom fields when you know that you will set them very often and search by them (don't forget database indexes :) ).

# Setup
**Skip this step if you are using ActiveRecord and Rails 4**

The first step is similar in every ORM available:

```ruby
PublicActivity::Activity.class_eval do
  attr_accessible :custom_field
end
```

place this code under `config/initializers/public_activity.rb`, you have to create it first.

To be able to assign to that field, we need to move it to the mass assignment sanitizer's whitelist.

## Migration
If you're using ActiveRecord, you will also need to provide a migration to add the actual field to the `Activity`. Taken from [our tests][tests-migration]:

```ruby
class AddCustomFieldToActivities < ActiveRecord::Migration
  def change
    change_table :activities do |t|
      t.string :custom_field
    end
  end
end
```

# Assigning custom fields
Assigning is done by the same methods that you use for normal parameters: `#tracked`, `#create_activity`, `#activity`. You can just pass the name of your custom variable and assign its value. Even better, you can pass it to `#tracked` to tell us how to harvest your data for custom fields so we can do that for you.

```ruby
class Article < ActiveRecord::Base
  include PublicActivity::Model
  tracked custom_field: proc {|controller, model| controller.some_helper }
end
```

[tests-migration]: https://github.com/pokonski/public_activity/blob/master/test/migrations/004_add_nonstandard_to_activities.rb