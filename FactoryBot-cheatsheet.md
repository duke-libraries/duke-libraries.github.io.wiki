### Using FactoryBot definitions in dummy app rails console in an Engine
```ruby
FactoryBot.definition_file_paths = %w(../factories)
FactoryBot.find_definitions
```