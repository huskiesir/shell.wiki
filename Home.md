# 背景介绍
各位在https访问的时候，是不是经常遇到不安全的链接这种提示？比如：

<img width="558" alt="image" src="https://github.com/huskiesir/shell/assets/45967454/14033578-d678-4fb9-b817-c1113b18989a">


针对这种情况，就需要我们提供ssl证书，本文章就拿自签名证书这种情况来说。我们需要把ssl应用证书的公钥、私钥配置在nginx上，然后把生成的根证书添加到个人电脑上，只有这样在访问https网站的时候，才不会提示不安全的链接。为此，专门写了这个shell脚本来自动生成相关的证书文件。

# 使用介绍
直接执行该shell脚本即可，整个过程是通过与使用者交互，来自动生成相关的ssl应用证书与根证书。
```
sh create_crt.sh
```
交互过程中会让我们填写生成证书所需要的信息。在我们填写好信息后，脚本会自动产生3个文件：分别是CA-xxx.crt、xxx.crt、xxx.key。

我们将xxx.crt、xxx.key配置在nginx的conf文件中，具体配置方法这里不多赘述了。重点是我们的根证书怎么使用。

## windows客户端使用举例：
1. 将CA-xxx.crt文件下载到windows上后，右键 > 安装证书
2. 存储位置选择本地计算机
<img width="572" alt="image" src="https://github.com/huskiesir/shell/assets/45967454/17b2fcce-f63a-4481-9049-e83c99f847d8">

3. 选择证书存储位置 > 受信任的根证书颁发机构 > 确认 > 完成 > 导入成功。
<img width="573" alt="image" src="https://github.com/huskiesir/shell/assets/45967454/5fbb07bf-ba7e-4aa9-a744-a358ae8e662f">

<img width="568" alt="image" src="https://github.com/huskiesir/shell/assets/45967454/08d7bf56-28a3-4161-9d22-e57501de9855">

4. 接下来就可以去访问你的https应用链接了，不会再提示不安全。

## Macos客户端使用举例：
1. 双击证书 > 自动弹出钥匙串访问
2. 弹出钥匙串后继续双击 > 信任 > 始终信任 > 关闭该窗口后会提示你输入你的电脑密码 > 确认更改
<img width="914" alt="image" src="https://github.com/huskiesir/shell/assets/45967454/c0320766-db46-400d-b811-4964471f0b2a">

<img width="903" alt="image" src="https://github.com/huskiesir/shell/assets/45967454/491c3f1a-cf84-44ca-b98f-8a40755acb45">

<img width="910" alt="image" src="https://github.com/huskiesir/shell/assets/45967454/633b9223-d94e-47df-9b7a-a5fbde99a7ab">

3. 接下来就可以去访问你的https应用链接了，不会再提示不安全。


