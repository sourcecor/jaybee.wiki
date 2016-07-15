※環境 = (capistrano部署 + whenever(0.97) + rake(job) )
###工作定義
使用rake，將副檔名(.rake)放置目錄(lib/tasks)
example：
```ruby
# /lib/tasks/job.rake
namespace :daily do
  desc "Test Crontab"
  task :go => [:log]
  # defined :log task
  task :log => :environment do
    Log.create(log:"Call from Task.")
  end
end
```
###測試 Task
```rails
bundle exec rake daily:go
```
###排程定義
修改 config/schedule.rb
```ruby
every 2.minutes do  ## 每2分鐘執行一次
  rake 'daily:go'
end
```
定義的方式參考 https://github.com/javan/whenever

###部署
專案使用 capistrano, 所以只要
```ruby
cap production deploy
```
就會部署成功後，對ubuntu crontab自動產生排程定義, 查看
```ruby
crontab -l
```