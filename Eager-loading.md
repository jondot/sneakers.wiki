Full discussion at https://github.com/jondot/sneakers/issues/15
- a tip by Benjamin Hüttinger,

```ruby
::Rails.application.eager_load!
```

Should resolve class loading problems when in threaded context.
