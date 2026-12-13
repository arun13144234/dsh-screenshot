# Changelog

## v0.4.0 — 修好了那个"点了没反应"

### 这次修的

**新版 harness 上截图按钮变成哑巴了。** 症状很迷惑人：按钮在那儿，悬停有提示，点下去什么都不发生 ——
不报错、不隐藏窗口、不截图。像是点击事件丢了，其实请求发出去了，只是被打回来一个空的 `HTTP 400`。

原因在 harness 换代时改了一条约定：以前插件在路由里自己调

```js
ctx.connection.requestRejection(req)   // 0.2.x
```

现在改成注册时声明 `auth`，由服务器先完成准入，再把结果作为第三个参数交给处理函数：

```js
handler: async (req, res, peer) => {   // 0.3.0+
  if (peer?.principal.kind !== 'owner') return forbidden(res)
  ...
}
```

`ctx.connection` 在新版里没了，旧代码一进处理函数就抛异常，服务器把这次拒绝兜成一条没有正文的 400。
客户端拿不到 JSON，只能干瞪眼。

**修法**：`inject` 去掉 `connection`，路由加 `auth: 'required'`，处理函数接收 `peer` 并检查
`principal.kind === 'owner'`。行为不变，只是按新契约说话。

### 顺手改的

失败不再是"无声"的。以前错误只在 tooltip 里躺 6 秒，很容易当成没点中。现在：

- 图标旁边直接出现红字：`HTTP 403：路由拒绝了请求`、`请求超时 12s：Host 未响应`、`请求失败：<原始错误>`
- 12 秒没响应就主动放弃，不会让图标一直卡在"正在截图…"
- 红字停留 20 秒，同时往控制台打一行 `[dsh-screenshot] ...`

对排障的人差别很大 —— 这次能定位到 400，就是因为先让它把错误说出来。

### 兼容性

| DSH | 插件 |
|---|---|
| 0.3.0-rc.1 及更新 | **0.4.0** |
| 0.2.x | 0.3.0 及更早 |

版本对不上时就是那句 `HTTP 400`。看到它，升级插件，别怀疑自己的鼠标。

### 升级方式

```powershell
cd F:\deepseek\dsh-screenshot-github
git pull
# 然后在 Harness 里重新安装这个目录：
#   plugin_manager install_bundle  target=F:\deepseek\dsh-screenshot-github
```

装完把 App 完全退出再打开一次 —— Host 那半边只在进程启动时加载，刷新页面换不掉它。
