# Ubooquity for TOS

Install the package matching your NAS architecture on TOS 7 with Docker Engine. On a trusted network, visit `http://<NAS IP>:19206/admin` first and set the administrator password. Open the library from the TOS desktop or visit `http://<NAS IP>:19205/`. Use the admin page to restrict library access as needed.

Copy ebooks and comics to the TOS application data directories mounted at `/books` and `/comics`. The matching NAS paths are in the container's bind mounts in Docker Manager. Optional raw files can be placed in the directory mounted at `/files`. The application scans directories at startup. Use the administration page to request a rescan after adding files.

Ubooquity stores its catalogue, covers and preferences under `/config`. Stop it before backing up your library and settings. Use an authenticated HTTPS reverse proxy for remote consumption and keep the administration port on a trusted network.

Ubooquity is available from its upstream for non-commercial use. [Upstream download terms](https://vaemendis.net/ubooquity/static2/download) · [LinuxServer image](https://docs.linuxserver.io/images/docker-ubooquity/) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

请选择对应 NAS 架构的 TOS 7 安装包。请先在可信网络访问 `http://<NAS IP>:19206/admin` 设置管理员密码。可从 TOS 桌面打开书库，或访问 `http://<NAS IP>:19205/`。如需限制可访问的用户，请在管理页面配置书库权限。

将电子书和漫画复制到挂载至 `/books` 和 `/comics` 的 TOS 应用目录。可在 Docker 管理器的容器挂载中查看 NAS 路径。添加文件后，可在管理页面触发重新扫描。备份时请先停止应用。

Ubooquity 上游仅提供非商业使用。 [上游下载条款](https://vaemendis.net/ubooquity/static2/download)

[隐私政策](PRIVACY.md)
