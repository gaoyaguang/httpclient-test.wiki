Welcome to the httpclient-test wiki!

生成证书方法>>>>

C:\Users\xmcx>keytool -genkey -alias wsria -keyalg RSA -keystore d:/keys/wsriakey
keytool 错误: java.lang.Exception: 密钥库文件存在, 但为空: d:/keys/wsriakey

C:\Users\xmcx>keytool -genkey -alias wsria -keyalg RSA -keystore d:/keys/wsriakey
输入密钥库口令:
再次输入新口令:
您的名字与姓氏是什么?
  [Unknown]:  sso.wsria.com
您的组织单位名称是什么?
  [Unknown]:  ygcompany
您的组织名称是什么?
  [Unknown]:  yggroup
您所在的城市或区域名称是什么?
  [Unknown]:  北京
您所在的省/市/自治区名称是什么?
  [Unknown]:  北京
该单位的双字母国家/地区代码是什么?
  [Unknown]:  ZH
CN=sso.wsria.com, OU=ygcompany, O=yggroup, L=北京, ST=北京, C=ZH是否正确?
  [否]:  y

输入 <wsria> 的密钥口令
        (如果和密钥库口令相同, 按回车):
再次输入新口令:

C:\Users\xmcx>keytool -export -file d:/keys/wsria.crt -alias wsria -keystore d:/keys/wsriakey
输入密钥库口令:
存储在文件 <d:/keys/wsria.crt> 中的证书

C:\Users\xmcx>keytool -import -keystore "E:\java\jdk1.8.0_60\jre\lib\security\cacerts" -file D:/keys/wsria.crt -alias wsria
输入密钥库口令:
keytool 错误: java.io.IOException: Keystore was tampered with, or password was incorrect

C:\Users\xmcx>keytool -import -keystore "E:\java\jdk1.8.0_60\jre\lib\security\cacerts" -file D:/keys/wsria.crt -alias wsria
输入密钥库口令:
所有者: CN=sso.wsria.com, OU=ygcompany, O=yggroup, L=北京, ST=北京, C=ZH
发布者: CN=sso.wsria.com, OU=ygcompany, O=yggroup, L=北京, ST=北京, C=ZH
序列号: 8a2f681
有效期开始日期: Thu Jan 12 09:43:20 CST 2017, 截止日期: Wed Apr 12 09:43:20 CST 2017
证书指纹:
         MD5: 11:60:84:63:81:D4:D2:06:23:F8:99:2D:A2:17:24:8D
         SHA1: E6:3A:A2:9E:85:3C:DC:BD:15:5B:65:BD:11:B2:2E:59:4B:F1:AB:9A
         SHA256: 8C:6E:7A:5B:17:16:01:46:AA:EA:62:D0:CC:71:32:C2:4E:73:55:9C:9B:B7:2E:90:24:B7:84:58:F7:38:D7:05
         签名算法名称: SHA256withRSA
         版本: 3

扩展:

#1: ObjectId: 2.5.29.14 Criticality=false
SubjectKeyIdentifier [
KeyIdentifier [
0000: 8D 2C 24 82 61 3A AC F3   72 8D C7 5A 68 F6 88 2E  .,$.a:..r..Zh...
0010: F5 71 47 EE                                        .qG.
]
]

是否信任此证书? [否]:  y
证书已添加到密钥库中

C:\Users\xmcx>keytool -import -keystore "C:\Program Files\Java\jre7\lib\security\cacerts" -file D:/keys/wsria.crt -alias wsria
输入密钥库口令:
所有者: CN=sso.wsria.com, OU=ygcompany, O=yggroup, L=北京, ST=北京, C=ZH
发布者: CN=sso.wsria.com, OU=ygcompany, O=yggroup, L=北京, ST=北京, C=ZH
序列号: 8a2f681
有效期开始日期: Thu Jan 12 09:43:20 CST 2017, 截止日期: Wed Apr 12 09:43:20 CST 2017
证书指纹:
         MD5: 11:60:84:63:81:D4:D2:06:23:F8:99:2D:A2:17:24:8D
         SHA1: E6:3A:A2:9E:85:3C:DC:BD:15:5B:65:BD:11:B2:2E:59:4B:F1:AB:9A
         SHA256: 8C:6E:7A:5B:17:16:01:46:AA:EA:62:D0:CC:71:32:C2:4E:73:55:9C:9B:B7:2E:90:24:B7:84:58:F7:38:D7:05
         签名算法名称: SHA256withRSA
         版本: 3

扩展:

#1: ObjectId: 2.5.29.14 Criticality=false
SubjectKeyIdentifier [
KeyIdentifier [
0000: 8D 2C 24 82 61 3A AC F3   72 8D C7 5A 68 F6 88 2E  .,$.a:..r..Zh...
0010: F5 71 47 EE                                        .qG.
]
]

是否信任此证书? [否]:  y
证书已添加到密钥库中

=======================================================================

输入的密码是123456



删除证书

keytool -import -keystore "E:\java\jdk1.8.0_60\jre\lib\security\cacerts" -file D:/keys/wsria.crt -alias wsria
keytool -import -keystore "E:\java\jre\lib\security\cacerts" -file D:/keys/wsria.crt -alias wsria


keytool -delete -alias wsria -keystore "E:\java\jdk1.8.0_60\jre\lib\security\cacerts" -storepass changeit
keytool -delete -alias wsria -keystore "E:\java\jre\lib\security\cacerts" -storepass changeit
