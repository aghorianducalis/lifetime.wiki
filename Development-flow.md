
## Tests

```bash
art migrate:fresh --seed --env testing
php artisan optimize:clear
php artisan queue:restart

art migrate:fresh --seed --env testing && art optimize:clear && art queue:restart

art test --filter Client.*CityController.*indexCities
```

* Avoid setUp(), initialize local variables in test functions instead.
* Move the reusable code into separate functions
* for assertJsonStructure() data use separate function e.g. private function getRequiredUnitResourceFields()
* use @dataProvider https://blog.martinhujer.cz/how-to-use-data-providers-in-phpunit/ 
* use traits in tests
