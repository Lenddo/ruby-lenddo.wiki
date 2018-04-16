# Handling Exceptions
Starting version `2.1.0` we added new types of exceptions to be raised by the SDK on different scenarios.

## Exceptions

| Exception | Description |
| --- | --- |
| `InternalErrorException` | This should not happen. If you find this occurring please contact Lenddo |
| `HostResolutionError` | This means that the request failed to resolve the host name. Please check the configuration of the SDK. (You will rarely or never experience this unless you change the host of the SDK) |
| `TimeoutException` | The request timed out while making a request to the API. |
| `UnknownException` | The exception received was not known to this SDK. Please contact Lenddo if you encounter this. Sometimes will find that the SDK may require an update which properly handles this error. |

## Handling Exceptions
The following example demonstrates how to handle exceptions while making a request for **Application Score**.

Please do not use the following code verbatim. You should handle these cases in the code below based on your business logic. For example, the section for `TimeoutException` should have the logic on how to handle the scenario when a timeout happens.

```ruby
require 'lenddo/errors/exceptions'

begin
  # You can change this with any request
  Lenddo::ServiceClient.application_score(@application_id, @partnerscript_id)
rescue Lenddo::Errors::HostResolutionError
  puts "Failed to resolve host."
rescue Lenddo::Errors::TimeoutException
  puts "Timeout making a request."
rescue Lenddo::Errors::InternalErrorException, Lenddo::Errors::UnknownException => e
  puts "Unhandled or Internal Error. Please contact Lenddo".
end
```
