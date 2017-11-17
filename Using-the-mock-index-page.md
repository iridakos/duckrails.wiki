The mock index page displays your defined mocks.

[[https://github.com/iridakos/duckrails/blob/master/documentation/wiki/resources/images/duckrails-mock-index-page.png|alt=DuckRails index page]]

# Actions
Use the buttons of the `Actions` column to edit, delete or activate/deactivate a mock.

# Mock order
The mock order does not affect the behavior of the endpoints **unless you have mocks with the same http method and route path** as shown in the picture above. As you can see, both mocks are supposed to serve `get` requests to `/mocks`.

Let's see what happens:
[[https://github.com/iridakos/duckrails/blob/master/documentation/wiki/resources/images/duckrails-first-mock-request.png|alt=DuckRails first mock request]]

The first mock is being server.

Now, let's change the order. Click the `Change mock order` button.
[[https://github.com/iridakos/duckrails/blob/master/documentation/wiki/resources/images/duckrails-mock-order-page.png|alt=DuckRails mock order page]]

Drag with your mouse the first mock and place it under the second mock as shown here:
[[https://github.com/iridakos/duckrails/blob/master/documentation/wiki/resources/images/duckrails-mock-order-page-changed.png|alt=DuckRails mock order page changed]]

Save and request again `http://localhost:8080/mock`. Voilà!
[[https://github.com/iridakos/duckrails/blob/master/documentation/wiki/resources/images/duckrails-second-mock-request.png|alt=DuckRails second mock request]]
