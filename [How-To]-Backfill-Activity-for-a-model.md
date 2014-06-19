If you are adding `public_activity` to an existing app you may have old models that you'd like to fill-in the activity for.

Here's a simple migration that will fill in the create activity for all comments that existed on your site.

```ruby
class BackfillActivity < ActiveRecord::Migration
  def up
    Comment.find_each do |comment|
      comment.create_activity :create
    end
  end

  def down
    PublicActivity::Activity.delete_all
  end
end
```