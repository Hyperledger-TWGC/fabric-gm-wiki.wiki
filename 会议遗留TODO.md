- Fabric组
  - 检查接口https://github.com/zhigui-projects/gm-crypto/blob/13ea42f5b80cf508c4a599b4233f48742aefa54a/x509/x509.go#L18
  - hashingAlgorithm reply
- 北大基础库组
  - 补充实现SKF， SDK Golang API，正在评估工作量
- 网安基础库组
  - [网安密码库2](https://github.com/Hyperledger-TWGC/fabric-gm-wiki/wiki/%E5%B7%B2%E7%9F%A5%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE#%E4%B8%AD%E5%9B%BD%E7%BD%91%E5%AE%89%E5%9B%BD%E5%AF%86%E7%AE%97%E6%B3%95%E5%BA%93) 协调合并已完成，正在补充changeLog
- 同济基础库组
- 等待认领
  - 调查X509在其他语言java，c++是否有非switch实现。如 milagro的golang版本, bouncy castle的golang版本
    - 桂军：java部分调研
  - 分组志愿者招募微信post
```
国密项目招募贡献者
经过一个多月的讨论和工作细化，TWGC下属的Fabrci国密改造小组现在将志愿工作进行划分，即将进入代码编写阶段。
具体划分如下：


3个基础库小组
TWGC国密基础库分别贡献自北京大学，苏州同济区块链研究院，中国网安，每个基础库有独立的维护者和贡献者，工作可能涵盖
      - 持续测试与继承
      -  bccsp 以及其他接口的实现
      -  grpc TLS部分改造

Fabric本体小组
为了让国密基础库能够适配到Fabric当中，Fabric本身需要在可配置/可插拔设计上进行改进和完善，工作可能涵盖
- 修改硬编码部分，包括写死的sha256，crypto/x509
- 非bccsp可配置部分，包括msp配置中的crypto_config， 通道全局变量HashingAlgorithm
- 与全球社区以及维护者沟通，讨论主干合并的要求与设计原则，定期rebase master与LTS 分支
- 改造的自洽性和完备性，包括修改持续测试案例，保证校验正确以及不破坏共识原则
- 使用文档
   - 引入基础库进行构建的指引
   - 兼容性建议与措施

实际的工作内容由组长与组员协商沟通决定，由初始成员分配任务，issue认领的方式进行开发
```


