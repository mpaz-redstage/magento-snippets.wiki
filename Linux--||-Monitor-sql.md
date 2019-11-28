```
while true;do mysql -u redding1_devred -ppassword redding1_reddingmed -e 'select * from cron_schedule where job_code = "importexport_jobs_run_id_4"';sleep 1;done;
```