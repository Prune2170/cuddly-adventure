# 余烬防线 · 四相战役
非官方、非商业同人塔防小游戏。独立网页，无需后端、账号、密码或安装依赖。PC 鼠标和手机触摸操作均支持；六章关卡、四位角色、角色解锁、升级、图鉴、动画和本机战役存档。
  
## 怎样在 GitHub Pages 发布（免密码）
1. 登录 [GitHub](https://github.com)，打开 [新建仓库](https://github.com/new)。
2. Repository name 输入 `ember-watch`（也可以换一个名称）。选择 Public。请确认你接受：免费 GitHub Pages 的网页和仓库均可被公众访问。
3. 创建仓库 → Add file → Upload files。在电脑解压此 ZIP。将 **index.html 与 README.md** 直接拖到上传页面，注意不要上传整个外层文件夹或 ZIP。点击 Commit changes。不要传入任何凭证、账号密码、私人图片或其他项目文件。
4. 打开仓库 Settings → Pages。在 Build and deployment 的 Source 选择 Deploy from a branch，Branch 选择 main，目录为 / (root)，点击 Save。
5. 等待部署完成，回到 Settings → Pages 查找 Visit site。一般网址类似 `https://你的用户名.github.io/ember-watch/`（使用自己实际仓库名）。首次发布可能要等几分钟。
6. 电脑与手机可以直接打开网址，无需密码或登录。首次打开需要网络；公开 GitHub Pages 不保证所有国内网络都能正常访问。若网络打不开，请使用原来的离线文件。

## 发布之后怎样更新
- 保留本地源码。改完游戏后，用新的完整 index.html 覆盖仓库根目录的同名文件，并 Commit changes。GitHub Pages 会自动重新部署，同一个链接通常不变。
- 每次更新前最好先在电脑浏览器直接打开 index.html 测试。保留当前版本的文件作为备份，也可以用 GitHub 的提交历史恢复。
- 通关星级存档保存在每位玩家浏览器本地，换设备/浏览器后可用游戏内“存档码”迁移。在同一个域名和仓库下更新时，一般不会清除存档。
- 如果以后增加账号、联机、云存档或后端密码验证，需要额外的后端服务；本项目只使用静态网页。

## 同人作品声明与风险
本作是独立创作的非官方同人塔防游戏，不是《崩坏：星穹铁道》客户端、插件、私服或官方合作项目。仅作非商业交流；不得据此宣称拥有原作角色、名称、形象或官方素材的权利。游戏内“角色来源”可查看原作资料。  
© 米哈游版权所有。  
《崩坏：星穹铁道》素材的权利归米哈游所有，其他内容的相关权利、利益均归各自所有者享有。  
[《崩坏：星穹铁道》同人衍生作品创作指引 V3.0](https://www.bilibili.com/opus/1089707102255972370)。非商业用途及免责声明不等同于素材授权；如需要公开广泛发行，请先确认使用权限，或使用原创角色与有许可的素材。不得以开放源码许可的方式对原作素材作再授权。  
[GitHub Pages 官方发布指南](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
