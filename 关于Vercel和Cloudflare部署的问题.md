# 结论
暂时使用Vercel部署服务，用Cloudflare管理域名并进行反向代理。

# 原因
- Vercel贵，但是基建好，Cloudflare便宜，但是基建差
- 最主要的原因是Cloudflare上的workers访问不了openAI，已经被限制了
- 次要原因是Cloudflare查看日志什么的都太困难了
- 但是Vercel流量太贵了，所以Cloudflare先拦截一层流量

# 具体配置
![image](https://github.com/user-attachments/assets/e614c65d-5763-47ea-b520-7e1c0b2dec00)
![image](https://github.com/user-attachments/assets/4d8356c8-7e41-49d3-8b12-b9372fc2c65b)

# Vercel计费情况（免费限制）
![image](https://github.com/user-attachments/assets/0f4d939d-038b-4400-8b3e-010855bb30cc)

# 前车之鉴
https://idoubi.cc/posts/migrate-to-cloudflare/