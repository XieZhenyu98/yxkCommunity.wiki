### JWT实现登录。
&emsp;&emsp;Jwt是一种无状态的token方案。包括Header，payload和Signature三个部分。原来的token方案是cookie/session方案，即后端生成了token以后存一份到，然后发到前端，前端也存一份到浏览器。但是无论怎么存，反正服务器都要存一个东西，非常之麻烦且负担重。Jwt解决了这个问题。jwt是服务端使用特定密钥将用户信息加密为token发给前端，前端在每次请求带上这个token。后端接受到token后用密钥解密，如果解不出来，那么证明这个信息被篡改过，就不通过验证。
> JWT组成如下：
- Header：header有两部分组成：token的类型和算法的名称。例如：
```json
{
"alg": "HS256",
"typ": "JWT"
}
```
- Payload：包含声明，包含预定义的推荐标准声明和自定义声明。
  * iss：jwt签发者
  * sub：jwt所面向的用户
  * aud：接受jwt的一方
  * exp：jwt的过期时间，这个过期时间必须要大于签发时间
  * nbf：定义在什么时间之前，该jwt都是不可用的
  * iat：jwt的签发时间
  * jti：jwt的唯一身份标识，主要用来作为一次性token，从而回避重放攻击
- signature：由前两个部分在base64加密后通过header声明的加密方式通过服务器定义的一个secret加盐组合加密，生成第三个部分，如果前两个部分被篡改，那么解密时必然和第三个部分不匹配，就知道是被篡改过的了。

该系统的结构如图1所示。

![ jwt用户登录设计](https://img-blog.csdnimg.cn/20210309193014839.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM5MzU2OTA0,size_16,color_FFFFFF,t_70)

