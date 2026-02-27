# Openclaw本地部署

> openclaw官网： https://github.com/openclaw/openclaw
>
> openclaw官方的快速部署文档（mac/Linux + Windows）： https://docs.openclaw.ai/start/getting-started
>
> 我个人部署时的参考文档（Windows）： https://cloud.tencent.com/developer/article/2628358

---

## 1. 前置

需要Node.js版本大于22.0

> https://nodejs.org/en/download/current

---

## 2.获取Kimi K 2.5 Api Key（如果你已经订阅了其他模型，这一步可以略过）

我目前使用的是月之暗面（Moonshot AI）的Kimi K2.5，新用户完成组织认证之后有15元的免费额度，用于测试功能还算够用

> https://platform.moonshot.cn

登录之后进入用户中心 - 组织管理 - 组织认证，个人认证成功后就会获得15元的额度

[![企业微信截图_20260227102608.png](https://picui.ogmua.cn/s1/2026/02/27/69a1007eea835.webp)](https://picui.ogmua.cn/s1/2026/02/27/69a1007eea835.webp)

[![企业微信截图_20260227102608.png](https://picui.ogmua.cn/s1/2026/02/27/69a100ea79fbf.webp)](https://picui.ogmua.cn/s1/2026/02/27/69a100ea79fbf.webp)

之后进入组织管理 - API Key管理 - 新建 API Key，创建一个新的API Key，**需要在弹出的窗口里复制保存好你的API Key**，在下文中用于部署openclaw

[![企业微信截图_20260227102608.png](https://picui.ogmua.cn/s1/2026/02/27/69a1016c16e6b.webp)](https://picui.ogmua.cn/s1/2026/02/27/69a1016c16e6b.webp)

---

## 3.本地部署openclaw（Windows/PoweShell）

### 0.更改 PowerShell 执行策略

1. **以管理员身份打开 PowerShell**

   - 点击“开始”，输入 `PowerShell`
   - 右键点击 **Windows PowerShell**，选择 **“以管理员身份运行”**

2. **查看当前执行策略**（可选）

   ```
   Get-ExecutionPolicy
   ```

   通常你会看到 `Restricted`（禁止所有脚本）。

3. **更改执行策略为 RemoteSigned**（推荐，最常用且安全）

   ```
   Set-ExecutionPolicy RemoteSigned
   ```

   - 系统会询问是否确认更改，输入 `Y` 并回车。
   - `RemoteSigned` 策略允许运行本地编写的脚本

4. **验证更改**

   ```
   Get-ExecutionPolicy
   ```

   应该显示 `RemoteSigned`

### 1. 安装openclaw

* 直接安装

命令行执行

```
iwr -useb https://openclaw.ai/install.ps1 | iex
```


安装成功后可以执行一下

```
openclaw -v
```

来验证是否安装成功

### 2.运行新用户引导

执行命令，运行openclaw的新用户引导

```
openclaw onboard --install-daemon
```

openclaw首先会提醒一下风险，选yes就行了

[![企业微信截图_20260227105000.png](https://picui.ogmua.cn/s1/2026/02/27/69a1065dc3556.webp)](https://picui.ogmua.cn/s1/2026/02/27/69a1065dc3556.webp)

之后选择指引模式，这里选Quick Start简单一点就行

[![企业微信截图_20260227105000.png](https://picui.ogmua.cn/s1/2026/02/27/69a10691cff8c.webp)](https://picui.ogmua.cn/s1/2026/02/27/69a10691cff8c.webp)

接下来是选择模型，我这里选择的是Moonshot AI(Kimi K2.5) - Kimi API Key(.cn) - 输入你之前复制保存的API Key

如果你已经有了其他模型的API Key，这里可以选择你拥有的模型

[![企业微信截图_20260227105000.png](https://picui.ogmua.cn/s1/2026/02/27/69a1073c12986.webp)](https://picui.ogmua.cn/s1/2026/02/27/69a1073c12986.webp)

接下来是把openclaw部署到一些聊天软件里，这里可以跳过，因为即使不做这一步，最后部署完成后openclaw也会提供一个自带的web界面来进行交互

[![企业微信截图_20260227105000.png](https://picui.ogmua.cn/s1/2026/02/27/69a107c81087f.webp)](https://picui.ogmua.cn/s1/2026/02/27/69a107c81087f.webp)

这一步是给openclaw添加一些skills，我这里都跳过了，有兴趣的话也可以尝试一下

[![企业微信截图_20260227105836.png](https://picui.ogmua.cn/s1/2026/02/27/69a108973642e.webp)](https://picui.ogmua.cn/s1/2026/02/27/69a108973642e.webp)

这一步是安装核心网关服务（我这里安装过了所以选择的是ReInstall）

[![企业微信截图_20260227110258.png](https://picui.ogmua.cn/s1/2026/02/27/69a1092710eb6.webp)](https://picui.ogmua.cn/s1/2026/02/27/69a1092710eb6.webp)

安装完成后可以选择你的openclaw机器人在哪里运行，第一个选项是直接在当前的cmd里运行，我的建议是用选第二个，在Web里看起来更好

[![企业微信截图_20260227110258.png](https://picui.ogmua.cn/s1/2026/02/27/69a1098f6cdf5.webp)](https://picui.ogmua.cn/s1/2026/02/27/69a1098f6cdf5.webp)

安装完成后就可以开始聊天了

[![企业微信截图_20260227105836.png](https://picui.ogmua.cn/s1/2026/02/27/69a10abb1ae83.webp)](https://picui.ogmua.cn/s1/2026/02/27/69a10abb1ae83.webp)

---

## 4.部署完成后再次唤醒openclaw

运行下面的命令，开启核心网关服务

```
openclaw gateway restart
```

核心网关服务开启完成之后，运行如下的命令开启WebUI

```
openclaw gateway status
```

---

