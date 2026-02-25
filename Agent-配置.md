本项目使用Dify AI 工作流作为调用AI Agent 方式，可最快速度适配最新的大模型API 并无需修改任何代码

# Dify 中导入DSL 文件
Agent 配置示例路径 ```script/dify/bitstrat_deepseek.yml```

登录Dify后台后，选择 ```导入DSL 文件``` 即可<br>
<img width="573" height="384" alt="image" src="https://github.com/user-attachments/assets/e1474e49-8ebc-4a9e-a524-d1f0bb2cdd14" />

配置完成后选择访问API，并复制api 密钥<br>
<img width="2526" height="983" alt="image" src="https://github.com/user-attachments/assets/8cf2a089-b5e2-41f2-8e75-8867d4ed5c97" />

登录后台在 系统管理- AI策略 新增ai策略<br>
<img width="2100" height="1188" alt="image" src="https://github.com/user-attachments/assets/cf05642b-7e90-4350-8c80-933d5b069e79" />

# 配置项：
名称: Agent 显示的名称
api地址：Dify API 地址 https://yourDifyDomain/v1/workflows/run<br>
token： dify Api密钥<br>
price： 定价，每1M token 在系统中的计费金额<br>
图片：Agent 的Icon<br>
callback：dify 执行完毕流水线后回调的地址，https://yourDomain/prod-api/ai/callback<br>
类型：AI分析，Agent 分析模块使用，AI 操盘 AI任务使用<br>

