# WSL 技术手册

## windows安装WSL

**前提条件**

请确保你的 Windows 系统版本符合以下要求（建议保持系统更新）：
- Windows 11（所有版本）
- Windows 10（版本 2004 及更高版本，内部版本 19041 及更高版本）

启用windows WSL功能（管理员身份）：
1. 在开始菜单中搜索并打开“控制面板”，选择“程序”。
2. 点击“程序和功能”下的“启用或关闭Windows功能”。
3. 在弹出的窗口中勾选“适用于Linux的Windows子系统”和“虚拟机平台”选项，然后点击“确定”。
4. 重启计算机以完成这些更改。

安装WSL 2
1. 打开PowerShell，以管理员身份运行以下命令，设置WSL2为默认版本：

    ```
    wsl --set-default-version 2
    ```

**安装步骤**
1. 右键点击 Windows 开始菜单（或按 Win + X 快捷键），选择 终端（管理员） 或 PowerShell（管理员）。

2. 查看可安装的OS版本：
    ```
    wsl --list --online
    ```
2. 在打开的终端窗口/PowerShell窗口中，直接输入以下命令并回车：
    ```
    # 默认版本安装
    wsl --install

    # 指定版本安装（例如：指定安装 Ubuntu 24.04）
    wsl --install -d Ubuntu-24.04
    ```

## windows安装多个WSL
**方案一、安装不同的Linux 发行版**

1. 打开 PowerShell，查看有哪些版本可以安装：
    ```
    wsl --list --online
    ```
2. 分别运行安装命令。例如：

    安装第一个：`wsl --install -d Ubuntu-24.04`

    安装第二个：`wsl --install -d Debian`

**方案二、安装相同的Linux 发行版**

1. 安装第一个干净的 Ubuntu

   首先确保你已经通过常规方式安装好了一个 Ubuntu（假设名字就叫 Ubuntu），并且设置好了初始的用户名和密码。

2. 将其导出为一个“镜像模板”

    打开 Windows PowerShell（管理员），找一个磁盘空间大的地方，把这个干净的 Ubuntu 导出为一个 .tar 文件：
    ```
    # 创建一个专门存放 WSL 镜像的文件夹（可自定义）
    mkdir C:\WSL_Base

    # 导出当前的 Ubuntu 系统
    wsl --export Ubuntu C:\WSL_Base\ubuntu_template.tar
    ```

3. 导入并创建第二个（甚至第三个）独立的 Ubuntu

    现在，你可以利用刚才导出的模板，像“克隆”一样导入一个全新的、独立运作的实例。
    我们需要指定两件事：新系统的名称 和 它在 C/D 盘的实际存放路径。
    ```
    # 创建第二个系统的存放目录（建议分文件夹管理）
    mkdir C:\WSL_Systems\Ubuntu_Work

    # 导入为新系统（例如：命名为 Ubuntu-Work）
    wsl --import Ubuntu-Work C:\WSL_Systems\Ubuntu_Work C:\WSL_Base\ubuntu_template.tar
    ```
4. （可选）修复第二个系统的默认登录用户

    通过 --import 导入的新系统，默认会以 root（超级管理员）身份登录。如果你希望它默认使用你之前的普通账户，可以在 PowerShell 中运行：
    ```
    wsl -d Ubuntu-Work underground-config --default-user <你的用户名>
    ```
5. 更新Ubuntu：确保你的 Ubuntu 是最新的
   ```
    sudo apt update
    sudo apt upgrade -y
   ```
## 多个 WSL 管理和启动
- 查看当前电脑里所有的 WSL 系统

    ```
    wsl --list --verbose (或者简写 wsl -l -v)
    ```
- 启动特定的某一个系统：
    ```
    wsl -d Ubuntu          # 启动第一个
    wsl -d Ubuntu-Work     # 启动第二个
    ```
## 注销WSL
1. 查看精准的系统名称

    很多时候你以为系统叫 Ubuntu，但它在底层的名字其实是 Ubuntu-24.04。先运行以下命令查看你电脑里装了什么：
    ```
    wsl --list --verbose
    ```
2. 执行注销
    
    假设你查出来的名字是 Ubuntu-24.04，输入命令：

    ```
    wsl --unregister Ubuntu-24.04
    ```
    按回车后，系统会静默运行几秒钟。当光标重新跳出来时，说明该系统及其占用的磁盘空间（.vhdx 虚拟硬盘文件）已经被彻底物理抹去。
3. 检查结果

    再次运行 `wsl --list --verbose`，你会发现那个系统已经从列表中消失了。
    
## 其它命令行
一、 基础与运行命令

这类命令用于启动、关闭或进入特定的 Linux 系统。
|命令|功能说明|备注|
|:---|:---|:---|
|`wsl`|启动并进入默认的 Linux 发行版|如果没有安装多个，通常就是 Ubuntu|
|`wsl -d <分发版名称>`|启动并进入指定的 Linux 发行版|例如：wsl -d Ubuntu-24.04|
|`wsl --user <用户名>`|以指定的用户身份登录 Linux|例如想用管理员身份：wsl --user root|
|`exit`|在 Linux 终端内输入，退出当前 Linux 环境|快捷键 Ctrl + D 也有同样效果|


二、 系统管理与查看命令

这类命令用于查看你电脑里装了什么，或者强行关闭卡死/占内存的系统。
|命令|功能说明|示例/技巧|
|:---|:---|:---|
|`wsl --list --verbose`<br>(简写：`wsl -l -v`)|最常用！ 查看所有已安装的 Linux 系统、运行状态及 WSL 版本。|状态分为 Running（运行中）和 Stopped（已停止）|
|`wsl --list --online`<br>(简写：`wsl -l -o`)|查看微软官方支持、可在线直接安装的 Linux 列表。|可以看到 Ubuntu、Debian、Kali 等|
|`wsl --terminate <分发版名称>`<br>(简写：`wsl -t <名称>`)|立即终止/强行关闭某一个正在运行的 Linux 系统。|适合 Linux 卡死时使用|
|`wsl --shutdown`|一键关闭所有正在运行的 WSL 后台及虚拟机。|释放 Windows 内存的绝招|
|`wsl --unregister <分发版名称>`|彻底注销/删除该系统，系统内所有文件会被物理抹去！|不可逆！ 相当于格式化该子系统|

三、 备份、导出与导入命令（高级）

当你需要更换电脑、或者想把 WSL 从 C 盘挪到 D 盘时，这组命令是核心。
- 导出备份：

    ```
    wsl --export <分发版名称> <存放路径\文件名.tar>    
    ```
    示例：`wsl --export Ubuntu-24.04 D:\backup.tar`（把系统打包备份到 D 盘）

- 导入恢复（或克隆）：
    ```
    wsl --import <新系统自定义名称> <安装的目标路径> <备份文件名.tar>
    ```
    示例：`wsl --import MyUbuntu D:\WSL_Systems\MyUbuntu D:\backup.tar`（把备份恢复到 D 盘指定目录，并命名为 MyUbuntu）

四、 配置与设置命令

用于修改 WSL 的全局默认行为。

- 设置默认启动的 Linux 系统：
如果你装了 3 个系统，想让 wsl 命令默认打开其中某一个：
    ```
    wsl --set-default <分发版名称>  *(简写：wsl -s <分发版名称>)*
    ```
- 强制切换 WSL 的底层版本（WSL 1 与 WSL 2 对调）：
    ```
    wsl --set-version <分发版名称> <版本号1或2>
    ```
    示例：wsl --set-version Ubuntu-24.04 2（确保其运行在性能更强的 WSL 2 模式下）

- 设置以后安装的系统默认都采用 WSL 2：
    ```
    sl --set-default-version 2
    ```
- 更新 WSL 内核：
    ```
    wsl --update
    ```

五、 无需进入 Linux，直接在 Windows 执行 Linux 命令

WSL 允许你直接在 PowerShell 里借用 Linux 的工具，格式为 wsl <Linux命令>。

- 示例 1（在 Windows 查看磁盘占用）：

    ```
    wsl df -h
    ```
- 示例 2（在 Windows 用 Linux 的 grep 过滤文本）：
    ```
    cat .\demo.txt | wsl grep "error"
    ```

六、在windows “文件资源管理器” 中查看WSL
    
在资源管理器中输入命令，并回车进入：
    ```
    \\wsl$
    ```

