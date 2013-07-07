**Read this if you have been using versions older than 0.4.**

There are a couple of major differences between 0.3 and 0.4 version. To upgrade, follow these steps:

1.  Add `include PublicActivity::Model` above `tracked` method call in your tracked models, like this:

    _ActiveRecord:_

    ```ruby
    class Article < ActiveRecord::Base
      include PublicActivity::Model
      tracked
    end
    ```

    _Mongoid:_

    ```ruby
    class Article
      include Mongoid::Document
      include PublicActivity::Model
      tracked
    end
    ```

2.   _public_activity_'s config YAML file is no longer used (by default in `config/pba.yml`). Move your YAML contents to your `config/locales/*.yml` files.

     <br/>**IMPORTANT**: Locales are no longer rendered with ERB, this has been removed in favor of real view partials like in actual Rails apps.
     Read [Activity views](#activity-views) section above to learn how to use those templates.<br/>

3.   **(ActiveRecord only)** Generate and run migration which adds new column to `activities` table:

     ```bash
     rails g public_activity:migration_upgrade
     rake db:migrate
     ```