国密只支持基础sdk fabric-sdk-$language

不做优先级排序，按照社区贡献程度决定

Java-sdk
- 参考SM的java实现《聚龙链》：https://github.com/JulongChain/julongchain-csp-sdt
- design：
- Plan A：做一个Fork，然后实现Crypto*.java
- Plan B: Reflect class.forname, java-gm -> jar

golang-sdk
- [fabric-go-sdk-gm](https://github.com/bolenzhang/fabric-go-sdk-gm)
    - 基于tjfoc，单证书TLS，测试于1.4.1， 1.4.2， 1.4.7

多语言基础库
- nodejs: https://github.com/Hyperledger-TWGC/node-gm
- java: https://github.com/Hyperledger-TWGC/java-gm