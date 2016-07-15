自google上找到已經封裝好的 Ftp.rb、SFtp.rb，放置於 lib/assets/, 自動載入FTP class
```ruby
# config/application.rb 
config.autoload_paths += Dir["#{Rails.root}/lib/assets/"]
```
```rails
#Sample
#FTP
config = {
  host: 'your.ip.address',
  user: 'ftp_account',
  password: 'ftp_password',
  port: 22,
  local_path: "#{Rails.root}/",
  directory_path: "/home/ubuntu/"
}
# 將 Hash 轉 Object, 以便 obj.attr
ftp_conn = OpenStruct.new config
# 下載
Sftp.download(ftp_conn, ftp_conn.localPath, "README.md")
# 上傳
Sftp.upload(ftp_conn, ftp_conn.localPath, "README.md")
```