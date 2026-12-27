# op-build-jdcloud-re-ss-01

京东云 RE-SS-01（亚瑟，`qualcommax/ipq60xx`）的固件构建工具。使用 LibWrt 的 `25.12-nss` 分支和 NSS 12.5，在 x86_64 Linux 的 Docker 容器中编译。[LibWrt 源码](https://github.com/LiBwrt/LibWrt/tree/25.12-nss)

## 快速开始

```sh
mkdir -p profiles/home
cp examples/profile/profile.toml profiles/home/profile.toml
./op image
./op build home
```

模板默认使用主机名 `OpenWrt` 和 LAN 地址 `192.168.1.1`，无线关闭。可在构建前修改 `profiles/home/profile.toml`。产物位于 `output/home/latest/`。

## 命令

| 命令 | 用途 |
| --- | --- |
| `op list` | 列出可用配置和功能 |
| `op info <profile>` | 显示构建配置，敏感参数打码 |
| `op setup <profile>` | 准备源码、feeds、Kconfig 和固件文件 |
| `op compile <profile> [-j N]` | 编译并收集产物 |
| `op build <profile> [-j N]` | 依次执行 setup 和 compile |
| `op shell` | 进入容器中的 `workspace/src` |
| `op clean` | 删除编译中间产物，保留下载和 ccache |
| `op distclean` | 执行 `make distclean`，之后重新 setup |
| `op push -n [user@host:/path]` | 预览同步到编译机 |
| `op push [user@host:/path]` | 同步项目和构建配置到编译机 |

远程构建可从 `.push.conf.example` 创建 `.push.conf`，填入编译机地址和目标目录后执行 `./op push`。目标使用绝对路径，已有文件时目录须是 RE-SS-01 构建项目。同步保留远端的 `workspace/`、`output/`、`.git/`、`.push.conf` 和 `docker/certs/*.crt`。容器参数见 `./op --help`。

源码在 `workspace/src`，各 profile 共用。改配置或切换 profile 后重新执行 `setup`，或直接执行 `build`。固件、实际 Kconfig 和来源记录位于 `output/<profile>/latest/`，每个 profile 保留最近两次构建。

## 配置

将 [配置模板](examples/profile/profile.toml) 复制到 `profiles/<name>/profile.toml` 后按需修改。`profiles/<name>/` 由 Git 忽略。

- `base/base.toml` 定义固定目标、上游和构建默认值。profile 可用 `[source].commit` 锁定上游提交。
- `base/config.seed` 配置共用 Kconfig。选包通过 `profile.toml` 的 `features` 启用。额外 Kconfig 放在 profile 的 `config.seed`。
- feature 和 profile 可通过 `files/` 和 `hooks/{pre-feeds,post-feeds,post-config}.sh` 定制。profile 的 `files/` 最后覆盖，`banner` 可替换默认横幅。固件首次启动脚本放在 `files/etc/uci-defaults/`。
- 可选 `wifi` 使用板载双频无线，`radio0` 为 5 GHz，`radio1` 为 2.4 GHz。选填 SSID、信道和网段的示例见配置模板。启用该功能后，首次启动按 profile 配置 AP 和可选的访客隔离。
- `pppoe`、`watchcat`、`zerotier` 和 `ssh-lan` 可配置拨号、待检查主机（默认 `8.8.8.8`）、组网或 LAN SSH。自动配置 ZeroTier 需填写网络 ID。

## 检查

```sh
uv run --python 3.12 python -m unittest discover -s tests -v
shellcheck op features/*/hooks/*.sh tests/firmware/run.sh
shellcheck -x -s sh base/files/etc/uci-defaults/* features/*/files/etc/uci-defaults/* \
    features/*/files/etc/hotplug.d/*/* tests/firmware/cases.sh
bash tests/firmware/run.sh
```

修改固件测试 profile 或渲染逻辑后，用 `uv run --python 3.12 python tests/firmware/render.py` 更新测试数据。
