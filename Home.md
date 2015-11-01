## Links
* [staging site](https://mono-next.herokuapp.com/)
* [trello board](https://trello.com/b/ideNcy5a/monlogues)

## Testing

### Setup
* Create schema file from db: `padrino rake ar:schema:dump -e development`
* Create test db: `padrino rake ar:create -e test` 
* Update test db from schema file: `padrino rake ar:schema:load -e test`