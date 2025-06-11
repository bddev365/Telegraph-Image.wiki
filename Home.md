
## 使用 ZeroTrust 为 Telegraph-Image 增加 Token Auth 认证

### 1. 在 Cloudflare Page 中启用 access

Setting - General - Policy - Enable
![image](https://github.com/user-attachments/assets/c06ee3ef-34c7-44be-a07a-c29468ccb018)

### 2. 在 ZeroTrust 中新建 Service Token
Access - Service Auth - Create Service Token
名字和有效期可以自行决定
![image](https://github.com/user-attachments/assets/f613c0bd-d7ed-499a-a719-b0fa0a1c3179)

### 3. 新建 policy

建两个 policy，一条为默认阻挡所有访问，一条为放行携带了 token 的请求。

#### 阻挡 Policy

| 属性               | 值                             |
|-------------------|--------------------------------|
| name              | block all                      |
| action            | block                          |
| Session duration   | No duration, expires immediately|
| Include           | everyone                       |

#### 放行 Token Policy

| 属性               | 值                                  |
|-------------------|-------------------------------------|
| name              | token base                          |
| action            | service auth (注意不是 allow，选了 allow 不生效) |
| Session duration   | 24h （或者其他你指定的）          |
| Include           | Any Access Service Token            |

### 4. 在 application 里关联 policy
![image](https://github.com/user-attachments/assets/bddac9cd-6c41-4a40-a3f7-6296f7f2feb3)


### 5. 包含访问域名
注意在 application - Basic information - Public hostname 中域名要包含上所有的子域名和 dev 域名以及自定义域名。路径只设置 /upload 这样可以保证图片本身可以公开访问。虽然网站首页也能看到，但是上传时候会失败。

![image](https://github.com/user-attachments/assets/4bdffbf5-1344-4f3d-8b4c-7231fb6092a8)

### 6. 检查测试
````
curl -H "CF-Access-Client-Id: 1.access" \
     -H "CF-Access-Client-Secret: 2" \
     https://your-resource-url.com
````

把 1 和 2 换成自己的密钥即可。正常情况会展示资源内容。

如果不携带 token，则会返回 302 跳转到登录页面
````html
<html>
<head><title>302 Found</title></head>
<body>
<center><h1>302 Found</h1></center>
<hr><center>cloudflare</center>
</body>
</html>
````