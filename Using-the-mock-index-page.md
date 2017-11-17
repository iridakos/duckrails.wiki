The mock index page displays your defined mocks.

[[https://github.com/iridakos/duckrails/blob/master/documentation/wiki/resources/images/duckrails-mock-index-page.png|alt=DuckRails index page]]

# Actions
Use the buttons of the `Actions` column to edit, delete or activate/deactivate a mock.

# Mock order
The mock order does not affect the behavior of the endpoints **unless you have mocks with the same http method and route path** as shown in the picture above. As you can see, both mocks are supposed to serve `get` requests to `/mocks`.

Let's see what happens:
[[https://github.com/iridakos/duckrails/blob/master/documentation/wiki/resources/images/duckrails-first-mock-request.png|alt=DuckRails first mock request]]
