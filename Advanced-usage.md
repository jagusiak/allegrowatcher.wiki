## Advanced usage

Here is list of advanced options.

### Get filters

To obtain possible filters for query, please run command:

`php allegro_watcher.php filters query`

where
_query_ - is query which will be run in allegro

Given command returns list of filters.

## Creating filter string

Filter string is created in format:

> filter1=value1,value2;filter2=[10,23];filter3=value3,value4;..

Each filter is delimited by ';'. Filters' names can be obtained by previous command. Filter value is set after sign '='. Values can be represented in two types:
* list - values delimited by ',' (if there is one value, it doesn't need separator)
* range - values written in format: [min,max], which represent range from min to max (it is indicated by '=[min,max]' in previous command).

Example
> price=[10,100];condition=new;state=3,6,10

it will choose positions with price between values 10 and 100, with condition new and states represented by values: 3,6,10 (can be read from previous command)

### Apply filters

To apply filters, use extended set command:

`php allegro_watcher.php set --filters="filter-string" "search" query-id`

where:
_filter-string_ - filter string (explained in previous section)
_search_ - query searched on allegro
_query-id_ - identifies query (if you will leave it empty, it will assign integer default value)


### Category filter

To use category filter, please add line 
> category=CATEGORY-ID

CATEGORY-ID can be obtained by running command:

`php allegro_watcher.php categories`

It will return list of id and related categories.
We suggest storing its output (command is really slow):

`php allegro_watcher.php categories > categories.txt`

To find category id, you may grep created file"

`grep CATEGORY-NAME categories.txt`