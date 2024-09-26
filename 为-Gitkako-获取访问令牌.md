## 为什么需要提供访问令牌？

<img src="https://user-images.githubusercontent.com/7480839/63638623-504f3e80-c6bd-11e9-9988-30bbb2c282e6.png"  width="560" />

当您访问私有仓库或超过[GitHub API 速率限制](https://developer.github.com/v3/#rate-limiting)时，应该会收到上述警告。需要一个访问令牌来通过它。

获取访问令牌有两种方式。
1. [OAuth](#OAuth) - 推荐
2. [手动](#Manually) - 如果 OAuth 不起作用，或者您希望避免请求组织仓库的权限，请使用此方法。

### OAuth
1. 点击 `Create with OAuth`，您将被重定向到 Gitako 的 GitHub OAuth 页面。

    <img src="https://user-images.githubusercontent.com/7480839/63638796-3dd60480-c6bf-11e9-932c-810fe82b0f30.png"  width="560" />

2. （可选）点击您希望 Gitako 访问的组织的 `Request` 或 `Grant`。
3. 确认 `Authorize GitakoExtension`。
4. 您将被重定向回来，并看到文件树正常工作。

### 手动
1. 首先前往 https://github.com/settings/tokens （如果您使用的是其他平台，例如 GitHub 企业版，请使用相应的 URL），点击 `Generate new token`。
2. 输入令牌名称，勾选 `repo` 范围：

    <img src="https://user-images.githubusercontent.com/7480839/47603025-db699480-da18-11e8-8ade-87dd7a5b7a22.png"  width="480" />

3. 点击 `Generate token` 并将生成的令牌粘贴到 Gitako 设置中，保存。

## 隐私与安全
Gitako 将您的令牌存储在 [Chrome 本地存储](https://developer.chrome.com/apps/storage) 中（不是 HTML5 LocalStorage API），因此您的令牌不会被暴露给任何其他扩展或网站脚本。Gitako 不会上传您的令牌，它只会在访问 GitHub API 时使用。
