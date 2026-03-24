# 接口管理



## ESB yaml
> 命名：nodeman.yaml
> 
> 作用：用于注册到 ESB

### 格式

```yaml
- api_type: operate
  comp_codename: generic.v2.nodeman.nodeman_component
  name: subscription_delete
  label: test
  label_en: null
  dest_path: /backend/api/subscription/delete/
  path: /v2/nodeman/backend/api/subscription/delete/
  dest_http_method: POST
  suggest_method: POST
  is_hidden: true
```

### 新增方式

* 1⃣️ 在 [nodeman.yaml](nodeman.yaml) 加入新增的接口，
* 2⃣️ 将该 yaml 文件的同步到 ESB 仓库



## bk-apigateway 网关创建与资源同步

> 网关定义文件：`support-files/apigw/definition.yaml`
>
> 资源文件：`support-files/apigw/resources.yaml`
>
> 作用：创建 bk-apigateway 网关并同步资源

### 环境准备

在运行以下命令前，请确保以下环境变量已正确配置：

| 环境变量 | 说明 |
|---|---|
| `BK_APIGW_NAME` | 网关名称，默认为 `bk-nodeman`，在 `config/default.py` 中配置 |
| `BK_API_URL_TMPL` | API 网关地址模板，如 `http://bkapi.example.com/api/{api_name}` |
| `BK_APP_CODE` | 应用 ID |
| `BK_APP_SECRET` | 应用密钥 |
| `BK_NODEMAN_HOST` | 节点管理后台域名，用于网关后端转发 |

### 创建网关并同步资源

按顺序执行以下步骤：

**1. 同步网关基本信息（创建或更新网关）**

```shell
python manage.py sync_apigw_config --api-name bk-nodeman -f support-files/apigw/definition.yaml
```

**2. 同步网关环境配置**

```shell
python manage.py sync_apigw_stage --api-name bk-nodeman -f support-files/apigw/definition.yaml
```

**3. 同步网关资源**

```shell
python manage.py sync_apigw_resources --api-name bk-nodeman -f support-files/apigw/resources.yaml
```

**4. 发布版本**

```shell
python manage.py create_version_and_release_apigw --api-name bk-nodeman -f support-files/apigw/definition.yaml
```

**5. 获取并缓存网关公钥（用于 JWT 验证）**

```shell
python manage.py fetch_apigw_public_key --api-name bk-nodeman
```

### 更新资源文件

当 `docs/workflows/release/api/nodeman.yaml` 有接口新增或修改时，需要同步更新 `support-files/apigw/resources.yaml`：

```shell
python manage.py generate_api_js --is_apigw_yaml -f support-files/apigw/resources.yaml
```

执行后重新运行步骤 3 和 4 完成同步。

### 旧版 apigw yaml

> 命名：apigw.yaml（旧格式，现已迁移到 `support-files/apigw/resources.yaml`）

```yaml
  /core/api/encrypt_rsa/fetch_public_keys/:
    post:
      description: 获取公钥列表
      operationId: rsa_fetch_public_keys
      tags:
      - rsa
      x-bk-apigateway-resource:
        allowApplyPermission: true
        authConfig:
          userVerifiedRequired: false
        backend:
          matchSubpath: false
          method: post
          path: /core/api/encrypt_rsa/fetch_public_keys/
          timeout: 30
          transformHeaders: {}
          type: HTTP
          upstreams: {}
        disabledStages: []
        isPublic: true
        matchSubpath: false
```

## 前端 API modules
> 作用：用于前端请求后台

### 格式

```js
import { request } from '../base';

export const fetchPublicKeys = request('POST', 'encrypt_rsa/fetch_public_keys/');

export default {
  fetchPublicKeys,
};
```

### 新增方式

* 后台定义好接口后，执行 `python manage.py generate_api_js`，该命名会生成代码到 `frontend/src/api/modules`

* 和后台代码一并提交，前端基于该分支进行开发联调


