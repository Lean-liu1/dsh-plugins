# 我的 DSH 插件索引

这是一个 [DSH 插件市场格式 1](https://github.com/deepseek-ai/deepseek-harness/blob/master/.agents/notes/implemented/feature/2026-10-02-plugin-market-index-format.zh.md) 索引，供 DeepSeek Harness 的「插件 → 发现」读取。

索引地址：

```
https://cdn.jsdelivr.net/gh/Lean-liu1/dsh-plugins@main/index.json
```

它已作为第三个索引源配置在本机 DSH 的 `~/.dsh/profiles/web/cordis.patch.yml` 中，
在「插件 → 发现 → 索引源」里选择「我的 DSH 插件」即可查看（当前插件列表为空）。

（GitHub raw 地址是 `https://raw.githubusercontent.com/Lean-liu1/dsh-plugins/main/index.json`，网络不通时用上面的 jsDelivr 镜像。）

## 添加一个插件

编辑 `index.json`，在 `plugins` 数组里加一项，然后提交：

```json
{
  "name": "your-plugin-package",
  "title": "插件显示名",
  "description": "一句话介绍",
  "versions": [
    {
      "version": "0.1.0",
      "publishTimestamp": 1793770000,
      "source": { "type": "npm" }
    }
  ]
}
```

规则：

- `name` 必须是合法的 npm 包名；`source.type: "npm"` 时，`name + version` 就是安装目标。
- `version` 必须是精确 SemVer；`publishTimestamp` 是 Unix 秒（整数）。
- `versions` 不能为空，同一插件内版本不能重复。
- Git 源用：

  ```json
  { "type": "git", "url": "https://github.com/Lean-liu1/your-plugin", "commit": "<40位小写SHA>" }
  ```

- 可选字段：`icon`、`author`、`homepage`、`repository`、`metadata.category`。

## 校验

提交前可以用 DSH 自带校验器检查：

```powershell
node -e "import('file:///C:/Users/21465/AppData/Roaming/npm/node_modules/@deepseek-ai/dsh/node_modules/@deepseek-ai/dsh-plugin-market/lib/types/parse.js').then(async ({parseIndexBody})=>{const b=new Uint8Array(require('fs').readFileSync('index.json'));console.log(parseIndexBody(b,'https://cdn.jsdelivr.net/gh/Lean-liu1/dsh-plugins@main/index.json'))})"
```

推送：

```powershell
git add index.json
git commit -m "update plugin index"
git push
```

jsDelivr 对 `@main` 有缓存（约 12 小时）。想立即生效，把索引地址临时换成带提交 SHA 的 `@<sha>`，或在 jsDelivr 控制台 purge。
