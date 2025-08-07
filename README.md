Run scheduler or make a Cronjob from crontab to trigger 'zip_maker.sh' 
Firstly create a .sh file via nano or vim, and enter the 'zip_maker.sh' script in it and save.
Then create another .sh file for scheduler and enter the 'sys_utilization_monitoring' script in it and save.
make both these .sh file , make them executable by running command 'chmod +x /home/iris/[file-name].sh'
Then trigger zip_maker.sh file (or the file that you named with the zip_maker.sh script) via scheduler or cron in wiki
