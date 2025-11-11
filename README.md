# -my-first-project-
个人学习用
制作安装包可根据软件类型、开发环境和目标系统选择合适的工具与方法，以下是几种常用方案及详细步骤：

一、使用 Inno Setup 制作安装包（适合 Windows 系统，免费且功能全面）

1. 准备工具与文件
- 下载并安装 Inno Setup（官网：https://jrsoftware.org/isinfo.php）。
- 整理软件文件：确保主程序可正常运行，将除主程序外的依赖文件（如库文件、配置文件）统一放入一个英文命名的文件夹（如“other”）。
2. 创建安装包项目
- 打开 Inno Setup，点击“文件”→“新建”，按向导填写软件名称、版本、作者等信息。
- 在“应用程序文件夹”中，选择主程序文件，并通过“Add folder…”添加“other”文件夹，勾选“包含子文件夹”以确保文件完整。
3. 配置安装选项
- 设置安装路径（默认或自定义）、桌面快捷方式、开始菜单条目等。
- 如需自定义安装界面（如欢迎页、许可协议），可在向导中选择对应选项并上传图片或文本。
4. 编译生成安装包
- 完成配置后，点击“编译”，生成的  .exe  安装包将保存在指定输出目录。测试安装包是否能正常安装、运行及卸载。

二、通过 Visual Studio Installer Projects 制作（适合 .NET(https://open.toutiao.com/article/url/?param=UY8vg8rg8Uwb93zX1mar8DK1NMK6S16bQ1wzHCF5jR7sqzAN9KL8sd9v3ediHiPskaZj1nqxNXziTWHRP4tJf5P1HscoDQ2m2DcWmzoGHKcXj8cvevehta97N3qBNhzZHEoDRE8EocPnibAxd28NLtME4NjWkL6ZiYMjxWbSUoUD52GicWTs4V3wtwRRSF2XdXag7uDgms9wtDW9cqXjo1qhVeRkBgHWpemWJuoVrLo1ygGpZHo4VsFZeaNVmV1&partner=agent_bot_7520145467502544393_default_content&version=3) 开发者）

1. 安装扩展工具
- 若使用 VS2010 及以上版本，需先安装“Installer Projects”扩展（可从微软官网下载，安装时关闭 VS）。
2. 新建安装项目
- 打开 VS，创建“安装项目”，在“文件系统编辑器”中，将软件所有文件（可执行文件、库、资源等）拖入“应用程序文件夹”。
3. 配置快捷方式与属性
- 右键主程序文件，创建“桌面快捷方式”和“程序菜单快捷方式”，并设置图标。
- 在项目属性中，修改“目标平台”（如 x86/x64），确保与软件兼容。
4. 生成与测试
- 编译项目，安装包将生成在  Debug  或  Release  文件夹中。如需支持自动卸载旧版本，可添加  Uninstaller.exe  并配置相关参数。

三、使用压缩软件制作自解压安装包（简单快速，适合绿色软件）

1. 整理文件与压缩
- 将软件所有文件放入同一文件夹，右键选择“添加到压缩文件”（需使用 WinRAR 或 7-Zip）。
- 在压缩设置中，选择“ZIP 格式”并勾选“创建自解压格式压缩文件”。
2. 自定义安装行为
- 点击“高级”→“自解压选项”，设置默认解压路径（如  C:\Program Files\软件名 ）。
- 如需创建桌面快捷方式，在“高级选项”中勾选“创建快捷方式”，选择目标文件和位置。
3. 生成安装包
- 确认设置后点击“确定”，生成  .exe  自解压文件，双击即可自动解压并完成“安装”（本质为解压过程，适合无需复杂配置的软件）。

四、通用注意事项

1. 兼容性与依赖
- 确保安装包适配目标系统版本（如 Windows 10(https://open.toutiao.com/article/url/?param=UY8vg8rg8Uwb93zX1mar8DK1NMK6S16bQ1wzHCF5jR7tDGgj6cUKvCAHAv9TYjD1pMvEPvvaFuqfqJnaeM9rAmLLgDbfDchVbtvcT8SWmsb1ptyqgQCwjpApuY8GHLfb2QiX86bYxKakefwE4dTsVqUVbnVGeo3onqEaLFipFLJLPjExABG3mhwDFn6ioF1FcApSsZxkoPJC6sH92Hw8svdTsExD8RRDodF6mdnCUi9vm9u9CUTvhyovMUYur8o&partner=agent_bot_7520145467502544393_default_content&version=3)/11、32/64 位），并包含必要的运行库（如 .NET Framework、VC++  redistributable）。
2. 测试与优化
- 在不同环境中测试安装包：检查文件是否缺失、快捷方式是否生效、卸载是否彻底。
- 减小安装包体积：删除冗余文件，使用压缩算法（如 UPX）压缩可执行文件。
3. 高级功能（可选）
- 如需支持自动更新，可集成更新检测脚本；如需加密或数字签名，可使用工具（如 SignTool）添加证书，提升安全性。

其他工具推荐

- NSIS（Nullsoft Scriptable Install System）：轻量开源，支持通过脚本自定义复杂安装逻辑，适合高级用户。
- InstallShield：功能强大的商业工具，支持多平台（Windows、Linux、macOS）和企业级需求（如批量部署、权限管理）。
- Qt Installer Framework：适合 Qt 开发的跨平台安装包制作工具，支持模块化安装和自动依赖处理。

根据软件类型和技术需求选择工具，新手推荐从 Inno Setup 或压缩软件自解压方式入手，操作简单且能满足大部分场景。
