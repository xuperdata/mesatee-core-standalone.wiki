### 可信账本指令(Trusted Leger Instructions)设计

正在设计中(Under Designing)。

合约的c++ SDK作为用户端，TEE作为服务端，通过以下指令和数据类型作为ABI。

####  数据类型

* i64: 64bits 整数， 格式为：  |i: 1子节前缀|8子节|
* bytes: 字符数组,  格式为：  |s: 1子节|size: 4子节| data| 

#### 数据编码
可以参考以太坊RLP编码

#### 指令

##### 加解密以及授权

----

| 指令号 | 指令名称 | 参数1 | 参数2      | 参数3       | 参数4      | 参数5                   |
| ------ | -------- | ----- | ---------- | ----------- | ---------- | ----------------------- |
| 1      | enc      | sigature   | public_key | {k: plain_text}  |            |                         |
| 2      | dec      | sigature   | public_key | {k: cipher_text} |            |                         |
| 3      | aut      | sigature   | public_key | ciphertext | to | kind(access\|ownership) |

例如： 对于一个加密的请求, 签名为sig, 参数为plaintext，TEE接收到的请求信息为：

i1s3sig9plaintext

##### 二元运算

-----

| 指令号 | 指令名称 | 参数1      | 参数2       | 参数3      | 参数4       |
| ------ | -------- | ---------- | ----------- | ---------- | ----------- |
| 101    | add      | commitment | l | commitment2 | r |
| 102    | sub      | commitment | l | commitment2 | r |
| 103    | mul      | commitment | l | commitment2 | r |
| 104    | ge       | commitment | l | commitment2 | r |
| 105    | le       | commitment | l | commitment2 | r |
