# scoop-mnemo

[mnemo](https://github.com/nekoleamo/mnemo) 的 Scoop bucket —— Windows 上的本地优先 agent 记忆层
（单文件 SQLite，运行期零模型）。

```powershell
scoop bucket add mnemo https://github.com/nekoleamo/scoop-mnemo
scoop install mnemo
mnemo version        # v0.5.4
mnemo setup          # 探测 harness → 登记源 → 首索引 → 写 MCP 配置 → 体检
```

升级 / 卸载：

```powershell
scoop update mnemo
scoop uninstall mnemo
```

## 这个仓库里有什么

`bucket/mnemo.json` 由 mnemo 仓库的 `scripts/gen-packaging.sh` 渲染（版本号与 zip 的 sha256
取自当次 release 的真实产物），**别在这里手改** —— 改了就与产物对不上，`hash check failed`
会把安装挡住。清单里的 `checkver` / `autoupdate` 指向 mnemo 的 GitHub release，所以
`scoop update mnemo` 能自己发现新版本。

## 其它装法

- 一行脚本：`iwr -useb https://raw.githubusercontent.com/nekoleamo/mnemo/main/scripts/install.ps1 | iex`
- macOS / Linux：`brew install nekoleamo/mnemo/mnemo`
- 手动：到 [Releases](https://github.com/nekoleamo/mnemo/releases) 下 zip 与 `SHA256SUMS` 自验
