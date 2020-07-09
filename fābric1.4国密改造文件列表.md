参照项目是
fābric1.4 改造大概有这么多文件改动

1 bccsp文件夹
1.1 bccsp/factory
需要修改的文件有5个
1.1.1 修改bccsp/factory/factory.go
1.1.2 新增bccsp/factory/gmfactory.go
1.1.3 修改bccsp/factory/nopkcs11.go
1.1.4 修改bccsp/factory/opts.go
1.1.5 修改bccsp/factory/pkcs.go
bccsp/factory 文件夹需要修改的就这些。
1.2 新增bccsp/gm文件夹
1.3 bccsp/idemix
可见bccsp/idemix文件里一共有6个文件需要修改。
1.3.1 bccsp/idemix/bridge/revocation.go
1.3.2 bccsp/idemix/bridge/signaturescheme.go
1.3.3 bccsp/idemix/handlers/mock/revocation.go
1.3.4 bccsp/idemix/handlers/mock/signature_scheme.go
1.3.5 bccsp\idemix\handlers\idemix.go
1.3.6 bccsp\idemix\handlers\revocation.go

1.4 bccsp/sw
可见需要修改7个文件，新增4个文件。
1.4.1 bccsp\sw\conf.go
1.4.2 bccsp\sw\ecdsa.go
1.4.3 bccsp\sw\fileks.go
1.4.4 bccsp\sw\keyderiv.go
1.4.5 bccsp\sw\keygen.go
1.4.6 bccsp\sw\keyimport.go
1.4.7 bccsp\sw\new.go

1.5 bccsp/utils
新增文件bccsp/utils/sm2.go
fabric/bccsp/utils/keys.go
fabric/bccsp/utils/ecdsa.go
1.6 bccsp/
1.6.1 bccsp\hashopts.go
1.6.2 bccsp\opts.go
###四
----------------------------
2  common
2.1 common\crypto
2.1.1 common\crypto\tlsgen\ca.go
2.1.2 common\crypto\tlsgen\key.go
2.2 common\tools
2.2.1 common\tools\cryptogen\ca\generator.go
2.2.2 common\tools\cryptogen\csp\csp.go
2.2.3 common\tools\cryptogen\msp\generator.go
2.2.4 common\tools\cryptogen\main.go
2.2.5 common\tools\idemixgen\idemixca\idemixca.go
2.2.6 common\tools\idemixgen\idemixgen.go
======
3 core
core/chaincode内有一个文件需要修改。
core/comm 文件夹内有6个文件需要修改
core/peer 文件夹内有1个文件需要修改。
3.1 core/chaincode
3.1.1 core\chaincode\accesscontrol\mapper.go
3.2 core/comm
3.2.1 core\comm\client.go
3.2.2 core\comm\config.go
3.2.3 core\comm\connection.go
3.2.4 core\comm\creds.go
3.2.5 core\comm\server.go
3.2.6 core\comm\util.go
3.3 core/peer
3.3.1 core\peer\config.go
----------------------------------
4 gossip
4.1 gossip/comm
4.1.1 gossip\comm\comm_impl.go
4.1.2 gossip\comm\crypto.go
----------------------------------
5 idemix
5.1 idemix\revocation_authority.go
5.2 idemix\signature.go
------------------------------------
6 msp
6.1 msp\cert.go
6.2 msp\identities.go
6.3 msp\mspimpl.go
6.4 msp\mspimplsetup.go
6.5 msp\mspimplvalidate.go

---------------------------------------
7 orderer
7.1 orderer\common\cluster\connections.go
7.2 orderer\consensus\kafka\config.go
7.3 fabric/orderer/common/cluster/util.go

---------------------------------------
8 peer 
8.1 peer/chaincode
8.1.1 peer\chaincode\common.go
8.2 peer/common
8.2.1 peer\common\common.go
8.2.2 peer\common\ordererclient.go
8.2.3 peer\common\peerclient.go
---------------------------------------
9 vendor
9.1 vendor\github.com\Shopify\sarama\broker.go
9.2 vendor\github.com\Shopify\sarama\config.go
9.3  vendor/github.com/tjfoc/