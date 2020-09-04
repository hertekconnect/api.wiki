The REST API is rate limited to prevent (accidental) abuse. The rate limits should not affect your regular usage of the API. 

When you are rate limited, the REST API will respond with `HTTP 429 - Too many requests`. Try backing off the speed with which you do requests. The rate limit will start recovering when you reduce the number of requests / second.