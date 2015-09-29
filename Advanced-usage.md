## Advanced usage

Here is list of advanced options.

### Get filters

To obtain possible filters for query, please run command:

`php allegro_watcher.php filters query`

where
_query_ - is query which will be run in allegro

Given command returns list of filters.

## Creating filter string

Filters string is created in format:

> filter1=value1,value2;filter2=[10,23];filter3=value3,value4;..