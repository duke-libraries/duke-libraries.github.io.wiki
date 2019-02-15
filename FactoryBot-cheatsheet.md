#### Using FactoryBot definitions in dummy app rails console in an Engine
```ruby
FactoryBot.definition_file_paths = %w(../factories)
FactoryBot.find_definitions
```

#### When running rails console in project directory using `bundle exec rails c`
```ruby
FactoryBot.definition_file_paths = %w(spec/factories)
FactoryBot.find_definitions
```
