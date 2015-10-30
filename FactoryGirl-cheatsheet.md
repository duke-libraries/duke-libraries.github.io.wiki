### Using FactoryGirl definitions in dummy app rails console in an Engine
```ruby
FactoryGirl.definition_file_paths = %w(../factories)
FactoryGirl.find_definitions
```