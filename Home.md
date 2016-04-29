### Links
* [staging site](https://mono-next.herokuapp.com/)
* [trello board](https://trello.com/b/ideNcy5a/monlogues)

### Database Setup Notes
* Create the test db: `$ padrino rake ar:create -e test` 
* Update the test db from app schema file: `$ padrino rake ar:schema:load -e test`
* Configure databases with postgres [pg_restore](http://www.postgresql.org/docs/9.4/static/app-pgrestore.html) or [createdb](http://www.postgresql.org/docs/9.4/static/manage-ag-createdb.html) utilities, or with the [ALTER database](http://www.postgresql.org/docs/9.1/static/sql-alterdatabase.html) command
  * `$ pg_restore -d mono_development prod-postgres.dump` to restore from production
  * `$ createdb -O postgres mono_test` to create an empty test db
  * test database owner should be postgres
  * development database owner should be root
* Create the schema file from development db: `$ padrino rake ar:schema:dump -e development`
  * This is an anti-pattern; use wisely. Instead, migrations should be used to change the database.

### Testing
* `bundle exec rake`
* `bundle exec guard`

#### Capybara browser tests
* Located in `test/features/`
* [Capybara homepage](https://github.com/jnicklas/capybara)
* [Selenium chromedriver](https://sites.google.com/a/chromium.org/chromedriver/getting-started)

### Debugging
* `$ bundle exec padrino rake routes` - display the routes that padrino knows about
* `$ bundle exec padrino console` to open application [Pry repl](http://pryrepl.org/)
  * `help` to display pry help
  * `Padrino.env` - any ruby code is immediately evaluated and displayed
  * `cd Monologues::Admin` to change to that object or scope
    * `Account.count`
    * `Account.first`
* `$ heroku run bundle exec padrino console` - same thing, but in production environment
* `$ heroku run bash` - run a shell on heroku in application directory

### Heroku / Deployment Notes
`$ heroku config` to see application config vars

***

restore local db to heroku (assuming env variable DATABASE_URL is already set)

    $ PGUSER=localdbuser heroku pg:push mono_development DATABASE_URL --app mono-next

***

manage and rollback releases

    $ heroku releases
    === mono-next Releases
    v23  Deploy 5cc2036            brandon@faloona.net  2015/11/01 17:06:54 (~ 2m ago)
    v22  Deploy 5cc2036            brandon@faloona.net  2015/11/01 17:06:24 (~ 3m ago)
    v21  Deploy 5cc2036            brandon@faloona.net  2015/11/01 17:05:27 (~ 4m ago)
    ...
    
    $ heroku releases:rollback v21
    Rolling back mono-next... done, v21
     !    Warning: rollback affects code and config vars; it doesn't add or remove addons. To undo, run: heroku rollback v23