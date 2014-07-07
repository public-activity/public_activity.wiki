Here's how to setup a dependent destroy relationship on a Model that uses the `trackable` association. If you have a namespaced app you'll need the to specify the `class_name`.

```Ruby
has_many :activities, as: :trackable, class_name: 'PublicActivity::Activity', dependent: :destroy
```