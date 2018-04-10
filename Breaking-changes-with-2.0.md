## What is the difference of 1.X.X with 2.0 version
Version 1.x will only return the parsed JSON response body which is a `Hash`

Version 2.x will return a `Response` object with the following new methods:

- `#response_code` - a `Fixnum` value, 
- `#status` - a `String` value
- `#body`- a `Hash` which is the parsed JSON response body

## New Features
Allow the end user to check the HTTP code and status.

```ruby
require 'lenddo/white_label_client'
 
application_id = "GENERATED_UNIQUE_ID"
oauth_key = "USER_ACCESS_TOKEN"
 
response = Lenddo::WhiteLabelClient.partner_token(@application_id, provider = "Facebook", @oauth_key, oauth_secret = nil, token_data = {})
=> #<Lenddo::Response:0x0000000555dc00 @http_response>

response.response_code
=> 200

response.status
=> '200 OK'

response.body
=> {"profile_id": "100000000000000FB"}
```