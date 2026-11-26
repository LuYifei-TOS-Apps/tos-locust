# Locust for TOS

Locust runs Python scenarios for HTTP load testing. Install the package for your NAS architecture on TOS 7 with Docker Engine.

1. Open Locust from the TOS desktop or visit `http://NAS_IP:19173/` on the restricted network used by your test operators.
2. For a first run, choose one user and one user per second, keep the default host `http://127.0.0.1:8089`, set a short run time, and start the test. The included scenario requests the Locust dashboard inside the same container. The Statistics tab should show successful requests named **Local dashboard**.
3. For your own scenario, put a trusted `locustfile.py` in the host folder mounted at `/scenarios`. Give the container's `locust` user read access and recreate the container in Docker Manager. Use an HTTP target you have permission to test.
4. Download a needed report from the dashboard before restarting. The package keeps the active run and its statistics in memory.

The dashboard can start requests from your NAS to hosts reachable by the container. Limit access to authorized test operators. The mount is read-only. Back up scenario scripts before uninstalling or changing the TOS data options.

## TOS 使用说明

在安装了 Docker Engine 的 TOS 7 上选择对应架构的安装包。从 TOS 桌面打开 Locust，或在受限网络访问 `http://NAS_IP:19173/`。初次测试可保留默认目标、选择一个用户及每秒一个用户并设置较短时长。内置示例只请求当前容器中的面板，统计页将显示 **Local dashboard** 的成功请求。

在 Docker 管理器中找到 `/scenarios` 对应的宿主目录。放入可被 `locust` 用户读取的可信 `locustfile.py`，重建容器后即可使用自定义场景。请只向获授权的目标发起测试，并在重启前下载需要的统计报告。

面板可发起 NAS 容器能够访问的 HTTP 请求，请只向获授权的测试人员开放。场景目录以只读方式挂载，卸载前请备份其中的文件并核对 TOS 数据选项。

[Upstream / 上游项目](https://github.com/locustio/locust) · [Documentation / 使用文档](https://docs.locust.io/en/2.47.0/) · [MIT](https://github.com/locustio/locust/blob/2.47.0/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
