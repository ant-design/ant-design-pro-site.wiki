### 1. 更新最新代码

更新 `ant-design-pro-site` 的代码以及 `ant-design-pro submodule` 的代码

```bash
$ git pull --rebase origin master
$ git submodule update
```

### 2. 本地跑通 `lint`

```bash
$ npm run lint
```

### 3. 确定当前版本号

### 4. 准备无误发布站点

```bash
npm run site
```

### 5. 站点发布成功，发布组件包

```
npm run components-publish
```

 