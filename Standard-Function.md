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

Here is the most simplifying structure of one function. Including standard spec file `f.yml` and a classic TypeScript project directory.

```bash
.
├── f.yml           # standard spec file
├── package.json    # project dependencies
├── src             # resources code dir
│   └── index.ts    # function entry, demo
└── tsconfig.json   # config for tsc
```

<a name="HYb7w"></a>
### Function Code

In Midway function is forming by class:

```typescript
import { Func, Inject, Provide } from '@midwayjs/decorator';
import { FaaSContext, FunctionHandler } from '@midwayjs/faas';

@Provide()						// The identity for IoC container to scan
@Func('index.handler')					// Function Handler identity
export class IndexService implements FunctionHandler {

  @Inject()
  ctx: FaaSContext;  					// Function context

  async handler() {					// Function body
    return 'hello world';				// return value
  }
}

```


<a name="5TR67"></a>
### Spec File

`f.yml` is 是函数的定义文件，midway faas 通过这个文件，在构建时生成不同平台所能认识的文件，示例中的文件内容如下。<br />

```yaml
service:
  name: serverless-hello-world				## Service name

provider:
  name: aws						## The provider you deploy
  
functions:						## Definition of functions
  index:						   ## first function name `index`
    handler: index.handler				   ## function entry
    events:						   ## event triggers
      - http:						     ## http trigger with GET /* support
          method: get
package:						## built artifact name
  artifact: code.zip

```


<a name="QQ9vW"></a>
## Function Develop
<a name="1ba3c167"></a>
### Local invoke

```shell
$ f invoke -f index
```

:::info
invoke commond is going to invoke local function directly, `-f` options used to specify function name.
:::

Due to we chose http trigger for this function, so our result would be wrapped by a JSON object.

```
--------- result start --------

{"headers":{"Content-Type":["application/json; charset=utf-8"],"content-type":"text/plain"},"statusCode":200,"body":"hello world","base64Encoded":false}

--------- result end --------
```


<a name="lLHJ8"></a>
## Deploy

TODO