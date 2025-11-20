# NAO 机器人 Ubuntu 系统配置指南

本指南详细介绍了如何为 NAO 机器人制作 Ubuntu 系统镜像并配置开发环境。

## 目录

- [第一步：制作带 NAOqi 底层驱动的 Ubuntu 盘](#第一步制作带-naoqi-底层驱动的-ubuntu-盘)
- [第二步：基本环境配置](#第二步基本环境配置)
  - [SSH 连接](#ssh-连接)
  - [无线网络配置](#无线网络配置)
  - [Miniconda 安装](#miniconda-安装)
  - [ROS2 环境配置](#ros2-环境配置)
  - [APT 换源](#apt-换源)
  - [Clash 代理配置](#clash-代理配置)
- [第三步：在电脑上构建 OAN](#第三步在电脑上构建-oan)

---

## 第一步：制作带 NAOqi 底层驱动的 Ubuntu 盘

### 方法一：自己制作镜像

1. **克隆 NaoImage 仓库**
   ```bash
   git clone https://github.com/NaoDevils/NaoImage.git
   cd NaoImage
   ```

2. **生成 ext3 镜像**
   ```bash
   ./generate_image.sh nao-2.8.5.10.opn image.ext3
   ```
   > 注：`nao-2.8.5.10.opn` 使用之前刷第一步盘的即可

3. **生成 opn 镜像**
   ```bash
   ./generate_opn.sh image.ext3 image.opn
   ```

4. **写入 U 盘**
   ```bash
   dd if=image.opn of=/dev/sdX bs=4096
   ```
   > 注：将 `/dev/sdX` 替换为实际的 U 盘设备路径

### 方法二：直接下载镜像

如果不想自己制作，可以直接下载现成的 opn 镜像：

```bash
wget http://212.64.83.115:5244/d/ye/image.opn
dd if=image.opn of=/dev/sdX bs=4096
```

### 💡 扩展说明

根据上面制作 Ubuntu 盘的步骤，如果 apt、wget、git 等命令的依赖库存在，NAOqi OS 也可以使用 apt 和 wget 下载资源和软件。感兴趣的话，可以下载 Ubuntu 16 的镜像，将 apt、wget 的库移植到 NAOqi OS 系统试试（NAO 的系统是 x86 64 位的）。

---

## 第二步：基本环境配置

### SSH 连接

**连接到 NAO 机器人：**
```bash
ssh nao@<NAO的IP地址>
```

**挂载 NAO 文件系统到本地（可选）：**
```bash
sshfs nao@<NAO的IP地址>:/home/nao <本地挂载目录>
```

### 无线网络配置

1. **安装网络管理器**
   ```bash
   sudo apt install network-manager
   ```

2. **列出可用 WiFi**
   ```bash
   nmcli device wifi list
   ```

3. **连接 WiFi**
   ```bash
   nmcli device wifi connect "WiFi名称" password "你的密码"
   ```

4. **设置开机自动连接（可选）**
   ```bash
   nmcli connection modify "MyWiFi" connection.autoconnect yes
   ```

### Miniconda 安装

1. **下载并安装 Miniconda**
   ```bash
   mkdir -p ~/miniconda3
   wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
   bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
   rm ~/miniconda3/miniconda.sh
   ```

2. **Conda 换源（可选）**
   ```bash
   cat > ~/.condarc << 'EOF'
   channels:
     - https://mirrors.ustc.edu.cn/anaconda/pkgs/main/
     - https://mirrors.ustc.edu.cn/anaconda/pkgs/r/
     - https://mirrors.ustc.edu.cn/anaconda/cloud/conda-forge/
     - https://mirrors.ustc.edu.cn/anaconda/cloud/bioconda/
     - defaults
   show_channel_urls: true
   EOF
   
   conda clean -i
   echo "已切换到中科大源！"
   ```

### ROS2 环境配置

使用 Fish ROS 一键安装脚本：

```bash
wget http://fishros.com/install -O fishros && . fishros
```

### APT 换源

> 注：上一步 ROS2 安装过程中可能已经自动换源

```bash
# 备份原有源列表
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak

# 获取 Ubuntu 版本
UBUNTU_VERSION=$(lsb_release -cs)

# 切换到中科大源
sudo bash -c "cat > /etc/apt/sources.list << EOF
deb https://mirrors.ustc.edu.cn/ubuntu/ $UBUNTU_VERSION main restricted universe multiverse
deb https://mirrors.ustc.edu.cn/ubuntu/ $UBUNTU_VERSION-updates main restricted universe multiverse
deb https://mirrors.ustc.edu.cn/ubuntu/ $UBUNTU_VERSION-backports main restricted universe multiverse
deb https://mirrors.ustc.edu.cn/ubuntu/ $UBUNTU_VERSION-security main restricted universe multiverse
EOF"

# 更新软件包列表
sudo apt update
echo 'APT源已切换到中科大！'
```

### Clash 代理配置

安装 Clash for Linux：

```bash
wget http://212.64.83.115:5244/ye/clash-for-linux-install-master
cd clash-for-linux-install && sudo bash install.sh
```

**🎉 至此，基本环境配置完成！**

---

## 第三步：在电脑上构建 OAN

1. **按照官方教程构建 OAN**
   
   跟随 [OAN 官方教程](https://github.com/antbono/OAN?tab=readme-ov-file) 完成 `oan_ws` 工作空间的构建。

2. **将工作空间传输到 NAO 机器人**
   
   使用 `scp` 命令将构建好的工作空间发送到机器人：
   
   ```bash
   # 传输文件示例
   scp file.txt user@192.168.1.10:/home/user/
   
   # 传输文件夹示例（使用 -r 参数）
   scp -r oan_ws nao@<NAO的IP地址>:/home/nao/
   ```

---

## 📝 注意事项

- 确保 NAO 机器人和开发电脑在同一网络下
- 操作前请做好数据备份
- 系统镜像制作需要一定时间，请耐心等待

## 🔗 相关链接

- [NaoImage GitHub](https://github.com/NaoDevils/NaoImage.git)
- [OAN GitHub](https://github.com/antbono/OAN)
- [Fish ROS 安装工具](http://fishros.com/install)
