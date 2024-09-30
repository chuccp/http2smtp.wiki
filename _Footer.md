# 使用示例
##  GET请求示例
```powershell
curl 'http://127.0.0.1:12567/sendMail?token=#{token}&content=this%20is%20a%20test'
````
## POST请求
```powershell
curl -X POST 'http://127.0.0.1:12567/sendMail' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'token=#{token}' \
--data-urlencode 'recipients=a@gmail.com,b@gmail.com' \
--data-urlencode 'subject=test' \
--data-urlencode 'content=this%20is%20a%20test'
```

## 带附件的POST请求

```powershell
curl -X POST 'http://127.0.0.1:12567/sendMail' \
--form 'files=@"/111111.txt"' \
--form 'files=@"/22222222222222.txt"' \
--form 'token=#{token}"' \
--form 'content=1212'
```

# 参数说明
* token ：在后台管理界面创建，必填
* content：邮件的内容，必填
* subject：邮件主题，创建token的时候，会要求给一个主题，如果参数填写了主题，则优先使用参数提供的主题，选填
* recipients：接收邮件的邮箱，创建token的时候，会要求填写接收的邮箱，参数提供的邮箱地址为补充，选填
* files：附件，发送带附件的邮箱，可以使用该参数，选填