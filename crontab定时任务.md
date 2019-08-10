
* 加载laravel的定时任务
```
echo '* * * * * php /path-to-your-project/artisan schedule:run >> /dev/null 2>&1' > task.txt

crontab task.txt

```

* 开启定时任务
`crontab -l`

* 关闭定时任务
`crontab -r`
