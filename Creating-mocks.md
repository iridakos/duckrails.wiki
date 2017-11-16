With DuckRails you can defined either static or dynamic mocks.

# Static mocks

Mocks that always respond with the same body and headers.

# Dynamic mocks

Mocks whose body and headers can dynamically change. This can be achieved by using either `Embedded Ruby` or `Javascript` as the mock's response body type. The script will be being evaluated on each request of the endpoint and respond accordingly.

# How to

* [Create a simple static mock]()
* [Create a dynamic mock with embedded ruby]()
* [Create a dynamic mock with javascript]()
* [Create a mock that wraps and existing API endpoint]()
* [Create an advanced mock]()