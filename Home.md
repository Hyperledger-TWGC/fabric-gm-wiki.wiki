Welcome to the fabric-gm wiki!


欢迎来到 Fabric国密改造开放治理项目 wiki

### 索引

- [倡议书](./倡议书)
- [会议信息](./每周例会信息)
- [项目路线](./项目路线)
    - [已知开源项目](./已知开源项目)
    - [Fabric Maintainer](./Fabric主干维护者观点收集)
    - [TWGC](./TWGC观点收集)
    - [区块链厂商和用户](./区块链用户观点收集)
- [意向贡献者](./意向志愿者名单)
### 备注
- 指定使用的OID`1.2.156.10197.1.501 SM2Sign-with-SM3`
- SM2Engine统一使用C1C3C2模式
- 给IETF的TLS 1.3国密支持[提案](https://github.com/alipay/tls13-sm-spec#chinese-algorithm-standards), by @alipay  
- TWGC [解析《金融分布式账本技术安全规范》](https://github.com/Hyperledger-TWGC/fabric-evaluation-JRT0184)
- TWGC Github 当中国密相关项目标识为`gm`
- CFCA签发的证书本身会携带根证书并形成证书链，Go标准库没有没有生成证书链的功能，只有读取证书链的功能