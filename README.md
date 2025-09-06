# GitHub-File-Uploader
yijunzhe1024
一个简洁高效的网页工具，让你无需复杂操作即可直接将文件上传到GitHub仓库。

## 🌟 项目介绍

GitHub-File-Uploader 是一个纯前端实现的文件上传工具，通过GitHub API直接与GitHub仓库交互，支持拖放上传、自定义存储路径和实时状态反馈。所有操作均在本地完成，无需服务器中转，确保你的数据安全。

- 无需安装任何软件，通过浏览器即可使用
- 支持多文件上传和自定义存储路径
- 直观的上传进度反馈和结果展示
- 完全依赖，单个HTML文件即可运行

## 🚀 快速开始

### 前置条件

你需要一个具有`repo`权限的GitHub个人访问令牌(PAT)：

1. 登录GitHub，进入**Settings → Developer settings → Personal access tokens**
2. 点击**Generate new token**（若使用fine-grained tokens，需选择相应仓库权限）
3. 勾选`repo`权限组（全选）
4. 生成令牌并妥善保存（关闭页面后无法再次查看）

### 使用步骤

1. 下载或克隆本项目
   ```bash
   git clone https://github.com/你的用户名/GitHub-File-Uploader.git
   cd GitHub-File-Uploader
   ```

2. 直接在浏览器中打开`github-upload.html`文件

3. 填写配置信息：
   - 粘贴你的GitHub访问令牌
   - 输入仓库所有者（用户名或组织名）
   - 输入仓库名称
   - 指定分支（默认为`main`）
   - 可选：指定文件路径（如`docs/`或`images/`）

4. 上传文件：
   - 拖放文件到上传区域，或点击"浏览文件"选择
   - 确认文件列表无误后，点击"上传到GitHub"按钮
   - 等待上传完成，查看结果反馈



## 🛠️ 技术栈

- HTML5 + JavaScript (原生)
- Tailwind CSS v3 (样式框架)
- Font Awesome (图标库)
- GitHub REST API (文件上传接口)

## 📜 许可证

本项目采用[MIT许可证](LICENSE)开源。



## 💡 注意事项

- 请妥善保管你的GitHub访问令牌，不要分享给他人
- 大文件上传可能受限于浏览器和网络环境
- 若上传失败，请检查令牌权限和仓库信息是否正确

---
Yijunzhe1024
