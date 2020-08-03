<a name="Dv8mj"></a>
## create a function

first of all, just type:

```bash
f create
```

Then, let's select `faas-standard`:

```bash
Generating boerplate...
? Hello, traveller.
  Which template do you like? …

 ⊙ Boilerplate
❯ faas-standard - A serverless boilerplate for aliyun fc, tencent scf and so on
  faas-layer - A serverless runtime layer boilerplate

 ⊙ Examples
  faas-react - A serverless example with react
  faas-vue - A serverless example with vue
```

As we see:

<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/501408/1586174778951-76ccbb2b-d1f7-4505-a3b6-6961df34c9e6.png#align=left&display=inline&height=326&margin=%5Bobject%20Object%5D&name=image.png&originHeight=652&originWidth=1580&size=94474&status=done&style=none&width=790)<br />

Install dependencies.

```bash
npm install
```

<a name="B36gc"></a>
## Directory Structure

Here is the most simplifying structure of one function. Including standard, `f.yml` 标准化函数文件，以及 TypeScript 的项目结构。<br />

```bash
.
├── f.yml           # 标准化 spec 文件
├── package.json    # 项目依赖
├── src
│   └── index.ts    # 函数入口
└── tsconfig.json
```

<br />
<br />我们来简单了解一下文件内容。<br />

- `f.yml`  函数定义文件
- `tsconfig.json` tsc 配置文件（没有 IDE 会报错）
- `src` 函数源码目录
- `src/index.ts` 示例函数文件



<a name="HYb7w"></a>
### 函数文件

<br />我们首先来看看函数文件，传统的函数是一个 `function` ，为了更符合 midway 体系，以及使用我们的依赖注入，这里将它变成了 class。<br />

```typescript
import { Func, Inject, Provide } from '@midwayjs/decorator';
import { FaaSContext, FunctionHandler } from '@midwayjs/faas';

@Provide()											// 提供 IoC 容器扫描标识
@Func('index.handler')					// 标注函数
export class IndexService implements FunctionHandler {

  @Inject()
  ctx: FaaSContext;  						// 函数执行上下文

  async handler() {							// 函数体
    return 'hello world';				// 函数返回值
  }
}

```


<a name="5TR67"></a>
### 函数定义文件

<br />`f.yml` 是函数的定义文件，midway faas 通过这个文件，在构建时生成不同平台所能认识的文件，示例中的文件内容如下。<br />

```yaml
service:
  name: serverless-hello-world				## 函数组名，可以理解为应用名

provider:
  name: aliyun												## 发布的平台，这里是阿里云
  
functions:														## 函数的定义
  index:															## 第一个函数名，名叫 index
    handler: index.handler						## 函数的入口为 index.handler
    events:														## 绑定的触发器，这里为 http 触发器，用到的方法为 get
      - http:
          method: get
package:															## 构建出来的压缩包文件名
  artifact: code.zip

```


<a name="QQ9vW"></a>
## 开发函数
<a name="1ba3c167"></a>
### 本地调用

<br />脚手架代码创建完毕后，我们可以尝试调用一下。<br />
<br />输入以下命令。<br />

```shell
$ f invoke -f index
```


:::info
invoke 命令是用于本地简单的调用一下函数， `-f` 参数用于指定一个函数名，第一次调用时，会让用户选择需要发布到哪个平台。
:::

<br />由于我们的示例为 http 触发器，所以输出结果如下，我们的 `hello world` 会被包裹在一个大 JSON 中。<br />

```
--------- result start --------

{"headers":{"Content-Type":["application/json; charset=utf-8"],"content-type":"text/plain"},"statusCode":200,"body":"hello world","base64Encoded":false}

--------- result end --------
```


<a name="lLHJ8"></a>
## 部署函数

<br />部署函数分为两步，一是打包（package）二是部署发布（deploy），直接使用发布命令即可打包并部署函数：
```shell
$ f deploy
```
支持所有 `package` 命令的参数<br />

| 参数 | 释义 |
| --- | --- |
| --resetConfig | 修改账户、部署区域等配置 |



<a name="eSI5S"></a>
### 部署到阿里云云函数（FC）
<a name="DTLyo"></a>
#### 账号配置
阿里云部署首次需要配置 `accountId`、`accountKey`、`accountSecret`<br />![](https://cdn.nlark.com/yuque/0/2020/png/501408/1585718654967-11e1bcbd-5a56-4239-99e1-5a1472ad49fd.png#align=left&display=inline&height=514&margin=%5Bobject%20Object%5D&originHeight=514&originWidth=1152&size=0&status=done&style=none&width=1152)<br />
<br />相关配置获取，可参照下方图片：<br />![](https://cdn.nlark.com/yuque/0/2020/png/501408/1585718654949-9c14958c-3aff-403a-b89b-d03a3a95cd18.png#align=left&display=inline&height=696&margin=%5Bobject%20Object%5D&originHeight=696&originWidth=1832&size=0&status=done&style=none&width=1832)<br />点击此处跳转阿里云[安全设置页](https://account.console.aliyun.com/#/secure)。

---

![](https://cdn.nlark.com/yuque/0/2020/png/501408/1585718654950-19a811c5-2cf3-4843-a619-cfd744430fae.png#align=left&display=inline&height=184&margin=%5Bobject%20Object%5D&originHeight=592&originWidth=2406&size=0&status=done&style=none&width=746)<br />点击跳转阿里云个人 [AccessKey 页面](https://usercenter.console.aliyun.com/#/manage/ak)。
<a name="OLo8R"></a>
#### 
<a name="I92PA"></a>
#### HTTP 触发器 域名配置

<br />由于阿里云默认提供的域名为了避免网络黑灰产等情况，直接通过浏览器访问会自动添加下载header，表现出来的行为就是下载了一个文件。<br />
<br />如果要部署为可以正常访问的站点或接口，那么需要在f.yml里面配置您的域名，配置规范如下<br />**
```bash
custom:
  customDomain:
    domainName: 'example.com'
```


> 由于国内个人域名要求备案，因此选择部署区域为国内（如 cn-hangzhou / cn-zhangjiakou ）等，所配置的域名均需要**备案**。
> 如果您的域名没有备案，请选择部署到 cn-hongkong 等非大陆区域。

<a name="2cN3A"></a>
### 
<a name="4EjyO"></a>
### 部署到腾讯云云函数（SCF）


1. 用户信息认证：
   - 腾讯云在部署时，如果是首次部署，则控制台会展示相应二维码，扫码即可完成认证，后续会默认复用该配置
   - 后续如想修改部署时的使用的用户，可手动在 serverless.yml 中设置当前用户的认证信息，教程：[https://cloud.tencent.com/document/product/1154/38811](https://cloud.tencent.com/document/product/1154/38811)
2. 部署网关设置
   - 腾讯云在部署时，会为函数默认创建网关触发器
   - 如果想避免重复创建，可按下列教程操作


<br />发布完成后，控制台会默认显示腾讯云此次创建的网关 serviceId（如下图所示）<br />![](https://cdn.nlark.com/yuque/0/2020/png/501408/1585718654982-dd6daae9-9318-419b-9c04-83c28e0e3326.png#align=left&display=inline&height=410&margin=%5Bobject%20Object%5D&originHeight=410&originWidth=2670&size=0&status=done&style=none&width=2670)<br />
<br />此时需要修改 serverless.yml 的配置文件，serviceId 可以配在以下两处：<br />

1. provider


<br />此处配置则对**所有函数生效**，所有函数共享一个网关 serviceId<br />

```yaml
provider:
  name: tencent
  serviceId: <控制台返回的 ServiceId>
```


2. events/http


<br />此处配置则对**指定函数生效**<br />

```yaml
functions:
  index:
    initializer: index.initializer
    handler: index.handler
    events:
      - http:
          method: get
          serviceId: <控制台返回的 ServiceId>
```

<br />

<a name="7AWIB"></a>
## 最后

<br />本项目 Github: [https://github.com/midwayjs/midway](https://github.com/midwayjs/midway)， 开源是为了给前端和 Node.js 的发展献一份力，**还请到 Github 体验一下，并且帮忙点个 Star~ **🙇‍♂️**感谢~ **
