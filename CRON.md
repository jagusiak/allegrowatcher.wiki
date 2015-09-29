## CRON

We suggest setting cron job with allegrowatcher to run periodic subscription.

It can be done by command:

`cronatb -e`

Please add line:

`0 21 * * * php /path_to_allegro_watcher/allegro_watcher.php run`

and save. With this configuration, script will be run every day on 9 p.m. Please read more about cron for more conscious configuration ([cron setup](http://www.cyberciti.biz/faq/how-do-i-add-jobs-to-cron-under-linux-or-unix-oses/))  