When creating a mock, you can specify a **template path** including **variables**.

For example, if you set your path to:
```uri
/people/:person_id/books/:book_title
```
then requests like
```
/people/1/books/sapiens
```
will be being served by this mock.

Especially if you are defining a dynamic mock, the path variables `person_id` and `book_title` will be available to you in the script as parameters (see [creating a dynamic mock with Embedded Ruby](https://github.com/iridakos/duckrails/wiki/Creating-a-dynamic-mock-with-embedded-ruby) or [creating a dynamic mock with Javascript](https://github.com/iridakos/duckrails/wiki/Creating-a-dynamic-mock-with-javascript)).