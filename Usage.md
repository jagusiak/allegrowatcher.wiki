## How to use?

To list possible commands please run:

`php allegro_watcher.php`

### Setup allegro key

To run application, you need to pass allegro api key. It can be obtained in allegro profile: [allegro api key](http://allegro.pl/myaccount/webapi.php/).

Run command:

`php allegro_watcher.php config key YOUR_CODE`

### Setup country code (OPTIONAL)

You would need to change your allegro country (by default - it is polish). You can obtain possible country codes using command:

`php allegro_watcher.php codes`

Run command (to set country)

`php allegro_watcher.php config code COUNTRY_CODE`

**NOTE: Allegro doesn't have shop in many countries!**

### Create allegro query

To create allegro query run following command:

`php allegro_watcher.php set "search" query-id`

where:
_search_ - query searched on allegro
_query-id_ - identifies query (if you will leave it empty, it will assign integer default value)

If you would run command `set` using existing _query-id_, previous query will be updated with new values.

### List available queries

To list all queries run this command:

`php allegro_watcher.php show`

### Remove query

To remove query run this command:

`php allegro_watcher.php del query-id`

where
_query-id_ - identifier of query (explained earlier)

### Add subscriber

To add subscription to given query, run query:

`php allegro_watcher.php subscribe email-address query-id`

where
_email-address_ - address where emails will be sent
_query-id_ - identifier of query (explained earlier)

You may add custom message to email by adding additional command parameter:

`php allegro_watcher.php subscribe --message="Custom message" email-address query-id`

### List all query subscription

To list all subscription, run command:

`php allegro_watcher.php emails query-id`

where
_query-id_ - identifier of query (explained earlier)

### Remove subscription

To remove subscription, please use command:

`php allegro_watcher.php unsubscribe email-adress query-id`

where
_email-address_ - address where emails will be not sent
_query-id_ - identifier of query (explained earlier)

### Running queries

To execute query, run command:

`php allegro_watcher.php run query-id`

where
_query-id_ - identifier of query (explained earlier)

This operation will send email with new position on allegro (determined by query). Running it again, will only send information only with new position (added after previous run).

To run all queries, use shorter command:

`php allegro_watcher.php run`
