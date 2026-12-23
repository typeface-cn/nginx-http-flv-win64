# nginx-http-flv-win64

用 GitHub Actions 编译 **Windows x64 原生版 nginx**，内置 [`winshining/nginx-http-flv-module`](https://github.com/winshining/nginx-http-flv-module)（RTMP + HTTP-FLV 直播），并把 OpenSSL、PCRE2、zlib 全部静态编进 `nginx.exe`。

- 编译器：MSVC `cl`（VS 2022，x64），不是 MSYS2/MinGW，产物不依赖任何第三方 DLL
- 依赖：每次构建自动取上游最新版，也可逐项指定版本
- 验证：构建末尾会跑 `nginx.exe -V` 与带 `rtmp` / `flv_live` / `rtmp_stat` 的 `nginx.exe -t`
- 发布：成功后自动打包成 zip + sha256 并发布到 [Releases](https://github.com/typeface-cn/nginx-http-flv-win64/releases)

![workflow](https://github.com/typeface-cn/nginx-http-flv-win64/actions/workflows/windows.yaml/badge.svg)

本仓库只存放构建脚本，不分发上游源码。

## 解压后是什么样

```
nginx-<nginx版本>-http-flv-win64/
├── nginx.exe
├── BUILD-INFO.txt        # 本次构建的组件版本、模块 commit、nginx -V 输出
├── conf/                 # nginx 官方默认配置（9 个文件，含 nginx.conf）
├── html/                 # 50x.html、index.html
├── logs/                 # 空目录，运行时写日志与 pid
└── temp/                 # 5 个空临时目录，运行时放请求体/代理缓存
```

`--prefix=` 是空的，所以**一切路径都相对 `nginx.exe` 所在目录**——绿色包，解压即用，随便挪位置。

## 快速开始

1. 从 [Releases](https://github.com/typeface-cn/nginx-http-flv-win64/releases) 下载 `nginx-<版本>-http-flv-win64.zip` 并解压。
2. 编辑 `conf/nginx.conf`，加一段 RTMP 与 HTTP-FLV（默认配置里没有，需要自己加）。
3. 在该目录下打开 cmd，`nginx.exe -t` 检查语法，`nginx.exe` 启动。

一份最小可用的 `conf/nginx.conf`：

```nginx
worker_processes  1;

events {
    worker_connections  1024;
}

# RTMP 推流入口
rtmp {
    server {
        listen 1935;

        application live {
            live on;
        }
    }
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    server {
        listen 8080;

        # HTTP-FLV 拉流：/live?app=live&stream=<流名>
        location /live {
            flv_live on;
            # 有些播放器不支持 chunked 传输，出现拉流失败时打开这行
            # chunked_transfer_encoding off;
        }

        # RTMP 状态页（XML）
        location /stat {
            rtmp_stat all;
        }
    }
}
```

推拉流地址：

| 用途 | 地址 |
| --- | --- |
| 推流（OBS 等） | `rtmp://<主机>:1935/live/<流名>` |
| HTTP-FLV 拉流 | `http://<主机>:8080/live?app=live&stream=<流名>` |
| 状态页 | `http://<主机>:8080/stat`（浏览器直接看 XML；想要网页版可从模块仓库取 `stat.xsl` 放到 `html/` 并加 `rtmp_stat_stylesheet`；要 JSON 则在 `/stat` 里加 `rtmp_stat_format json;`） |

拉流 URL 里的 `port` 参数缺省是 **1935**，并且必须与 `rtmp` 块的 `listen` 端口一致；如果 RTMP 换成了别的端口，要显式带上，例如 `?port=1985&app=live&stream=<流名>`。

常用命令（都要在 `nginx.exe` 所在目录执行）：

| 操作 | 命令 |
| --- | --- |
| 检查配置 | `nginx.exe -t` |
| 启动 | `nginx.exe` |
| 重载配置 | `nginx.exe -s reload` |
| 停止 | `nginx.exe -s stop`（或 `quit` 优雅退出） |
| 看版本与编译参数 | `nginx.exe -V` |

注意 Windows 上没有守护进程：启动后是两个进程（master + worker），关掉启动它的窗口不会退出 nginx，需要 `-s stop`。

## 触发一次构建

### 手动触发

Actions → 左侧 `windows-x64` → `Run workflow`，可选参数：

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `nginx_version` | `latest` | nginx 版本号；填具体版本如 `1.30.9` 可固定 |
| `nginx_channel` | `mainline` | 仅当 `nginx_version=latest` 时生效：取 nginx.org 下载页第一条（mainline）或第二条（stable） |
| `openssl_version` | `latest` | OpenSSL 版本号，只取 3.x |
| `pcre2_version` | `latest` | PCRE2 版本号，只取 10.x |
| `zlib_version` | `latest` | zlib 版本号 |
| `flv_module_ref` | `latest` | 模块的 tag/分支；`latest` = 最新 release，没有 release 就退回 `master` |
| `publish_release` | `true` | 关闭则只上传 Actions Artifact，不建 Release |

### 推送 tag 触发

```bash
git tag v1.0.0
git push origin v1.0.0
```

此时 Release 直接用这个 tag 名，不受版本组合规则影响；推送 tag 的场景一律发布（不看 `publish_release`）。

### `latest` 是怎么解析的

- nginx：抓 `https://nginx.org/en/download.html`，按页面顺序取——第 1 条是 mainline，第 2 条是 stable
- OpenSSL / PCRE2 / zlib / 模块：先查 GitHub `releases/latest`，拿到的 tag 不符合预期格式或没有 release 时，退回拉 tag 列表按 `sort -V` 取最大
- 任一组件解析失败会直接报错退出，不会带着半成品往下编

版本组合会打印在 job 的 Summary 里，同时写进 `BUILD-INFO.txt`。

已知可用组合（2026-12 实测跑通）：nginx `1.30.9` + OpenSSL `3.6.5` + PCRE2 `10.50` + zlib `1.4` + 模块 `v1.2.15`，全程约 10 分钟（OpenSSL 的纯 C 编译占大头）。

## 产物与 Release

| 项目 | 规则 |
| --- | --- |
| zip 名 | `nginx-<nginx版本>-http-flv-win64.zip` |
| 校验文件 | 同名 `.zip.sha256`，内容为 `<sha256>  <文件名>` |
| Release tag | 推 tag 时用该 tag；否则由版本拼成 `nginx-<nginx版本>-http-flv-<模块 ref>`（ref 里的 `/` 换成 `-`），例如 `nginx-1.30.9-http-flv-v1.2.15` |
| Release 资产 | 上述 zip 与 `.sha256`，`make_latest: true` |
| Actions Artifact | `nginx-http-flv-win64-<nginx版本>`，保留天数按仓库设置 |

校验下载的文件（PowerShell）：

```powershell
Get-FileHash .\nginx-1.30.9-http-flv-win64.zip -Algorithm SHA256
Get-Content .\nginx-1.30.9-http-flv-win64.zip.sha256
```

## 工作流做了什么

`.github/workflows/windows.yaml`，`runs-on: windows-2022`，超时 120 分钟，共 11 个 step（首步检出仓库，末三步是打包/上传/发布）。按职责归成八段：

1. **解析各组件版本** —— 见上；同时拼出 Release tag
2. **准备 MSVC x64 工具链** —— `ilammy/msvc-dev-cmd` 跑 `vcvarsall x64`，注入 `INCLUDE` / `LIB` / `nmake`
3. **选择 OpenSSL 编译选项** —— 有 NASM 用 `no-tests`（保留汇编优化），没有就用 `no-asm`；GitHub 的 runner 上没有 NASM，实际是 `no-asm`
4. **下载并解包源码** —— 三方库落到 `src/nginx/objs/lib/`（nginx 的 win32 makefile 片段要求的位置），模块 clone 到 `src/nginx/modules/`；并预校验 pcre2 的 `*.generic`、`zlib/deflate.c`、`openssl/Configure` 等构建脚本必需文件
5. **configure** —— 参数对齐官方 `howto_build_on_win32`，另加 `-wd5294`（见下）
6. **nmake 编译** —— `nmake -f objs\Makefile binary`，用 cmd + Strawberry Perl
7. **冒烟验证并整理发布目录** —— `nginx -V` 写进 `BUILD-INFO.txt`；用一份含 `rtmp` / `flv_live` / `rtmp_stat` 的临时配置跑 `nginx -t`；按官方 zip 的样子铺好目录
8. **打包、上传、发布** —— 7-Zip `-mx=9`（没有则 `Compress-Archive`），生成 sha256，上传 Artifact，`softprops/action-gh-release` 发布

## 已知限制与取舍

这些不是配置疏漏，是 Windows 平台或上游本身的边界：

- **不能开 `--with-threads` / `--with-file-aio`**。nginx 的 `auto/threads` 在 win32 下会直接打印 `--with-threads is not supported on Windows` 并退出；Windows 版没有 pthread 与文件 AIO。
- **不支持动态模块**。Windows 版 nginx 不能 `load_module`，所有模块必须静态编进 `nginx.exe`，所以这里用 `--add-module` 而不是 `--add-dynamic-module`。
- **加不了 njs**。njs 引擎（1.0.3）的 52 个源文件都经 `njs_main.h` → `njs_unix.h` 引入 `<unistd.h>` / `<sys/time.h>` / `<sys/param.h>` 并调用 `getpagesize()`，nginx 侧胶水 `ngx_js.c` 还无条件 `#include <dlfcn.h>`；njs 自己的 `auto/os` 只认 Linux/BSD/SunOS/Darwin，官方文档列的受支持平台也只有 FreeBSD / Linux / Solaris / macOS。
- **OpenSSL 用 `no-asm`**。runner 上没有 NASM，退回纯 C 实现，TLS 加解密比官方 Windows 包慢一些；想恢复汇编优化，在"选择 OpenSSL 编译选项"之前装个 NASM 即可，脚本会自动切到 `no-tests`。
- **`-WX` 告警即错误 + 只豁免 C5294**。nginx 的 `auto/cc/msvc` 给 CFLAGS 硬编码 `-W4 -WX`。模块 `ngx_rtmp.h` 里 `typedef __int8 int8_t;` 与 `stdint.h` 的 `signed char` 撞车，MSVC 14.44（VS 2022 17.14）新增的 C5294 会把它升级成 error，因此 configure 里加了 `-wd5294` 单位豁免，其它告警仍按 error 处理。上游再冒新的告警编号，按同样方式单独关掉即可。
- **编译步骤用 `shell: cmd` + Strawberry Perl**。nginx 的 win32 makefile 片段调用裸 `perl Configure` 编 OpenSSL；如果在 Git Bash 里起 nmake，`perl` 会解析到 Git 自带的 MSYS perl（缺 `Locale::Maketext::Simple`，`IPC::Cmd` 依赖它），OpenSSL 的 Configure 会在第一行崩掉。所以该步骤用 cmd，并把 `C:\Strawberry\perl\bin` 置顶，还带一行 Perl 模块预检。

## 排障

| 现象 | 处理 |
| --- | --- |
| 版本解析失败（`无法确定 xxx 版本`） | 上游改了 release 命名或 nginx.org 页面结构；先手动填具体版本号跑一次 |
| 模块编译报新的 `warning Cxxxx` 变 error | 把编号加进 `--with-cc-opt` 的 `-wdxxxx`，不要整体摘 `-WX` |
| 上游新版本编不过 | 把 `nginx_version` / `openssl_version` / `flv_module_ref` 固定到上一个可用版本重跑 |
| `nginx.exe -t` 报端口占用 | 1935 / 8080 被别的程序或上一次没退干净的 nginx 占着，先 `nginx.exe -s stop` 或换端口 |

想每月自动跟进上游版本，把工作流末尾注释里的 `schedule` 段并入 `on:` 即可（默认关闭，避免无人值守时自动发 Release）。

## 上游与许可证

| 组件 | 版本来源 | 许可证 |
| --- | --- | --- |
| [nginx](https://nginx.org/) | nginx.org | BSD-2-Clause |
| [nginx-http-flv-module](https://github.com/winshining/nginx-http-flv-module) | GitHub Releases | BSD-2-Clause |
| [OpenSSL](https://github.com/openssl/openssl) | GitHub Releases（3.x） | Apache-2.0 |
| [PCRE2](https://github.com/PCRE2Project/pcre2) | GitHub Releases（10.x） | BSD-3-Clause WITH PCRE2-exception |
| [zlib](https://github.com/madler/zlib) | GitHub Releases | zlib license |

分发 `nginx.exe` 时请随包保留各组件许可证要求的版权声明。
