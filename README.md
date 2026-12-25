# ArticleAPI Go

Copy properties.env.example to properties.env for the API and test_properties.env.example to test_properties.env for tests. Set APP_DB_PASSWORD locally for each database. Both local files are ignored by Git.

Use a separate disposable database for tests. Tests delete article records. Run tests with APP_DB_NAME, APP_DB_USERNAME and APP_DB_PASSWORD unset in the shell so the test file takes effect.
