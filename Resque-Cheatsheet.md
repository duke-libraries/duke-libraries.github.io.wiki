To view the id's and classes associated with each failed job:
```
 Resque::Failure.each { |id, item| puts "#{id} .. #{item['payload']['class']}" }; puts
```
Failed job top-level keys:
```
Resque::Failure.all.keys
 => ["failed_at", "payload", "exception", "error", "backtrace", "worker", "queue"] 
```
Failed job "payload" keys:
```
Resque::Failure.all['payload'].keys
 => ["class", "args"] 
```