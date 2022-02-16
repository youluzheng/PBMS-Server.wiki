## 快速启动

### 使用内置h2数据库

```sh
docker run -d \
  --name pbms-server \
  -p 9010:8080 \
  -v /your/path:/pbms/upload \
  -v /your/path/logs:/pbms/logs \
  -v /your/path/application.yml:/pbms/application.yml \
  -v /your/path/cert:/pbms/cert \
  -e PBMS_BASEURL=http://your.domain:9010 \
  -e pbms_email_host=your_host \
  -e pbms_email_port=your_port \
  -e pbms_email_username=your_username \
  -e pbms_email_password=your_password \
  -e pbms_datasource_password=your_password \
  --restart=always \
  youluzheng/pbms-server
```


### 使用mysql数据库
```sh
docker run -d \
  --name pbms-server \
  -p 9010:8080 \
  -v /your/path:/pbms/upload \
  -v /your/path/logs:/pbms/logs \
  -v /your/path/application.yml:/pbms/application.yml \
  -v /your/path/cert:/pbms/cert \
  -e PBMS_BASEURL=http://your.domain:9010 \
  -e pbms_email_host=your_host \
  -e pbms_email_port=your_port \
  -e pbms_email_username=your_username \
  -e pbms_email_password=your_password \
  -e pbms_datasource_username=your_username \
  -e pbms_datasource_password=your_password \
  -e pbms_datasource_url=your_url \
  -e pbms_datasource_driver=your_driver \
  --restart=always \
  youluzheng/pbms-server
```

> `cert`必须和`application.yml`在同一个目录下
## https

在[application.yml](https://gitea.965.life/PBMS/PBMS-Server/wiki/application-template.yml)中配置
```
server.ssl.key-store:                                         # 签名文件
server.ssl.key-store-password:                                # 签名密码
server.ssl.keyStoreType:                                      # 密钥仓库类型
```