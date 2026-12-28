# PPT美化助手（ppt-beautify）

豆包「PPT美化助手」插件源码：一句话让PPT变好看。通读原稿 → 梳理逻辑与页序 → 统一配色、字体与版式 → 规范图片 → 精炼内容并补写讲稿备注，交付可直接使用的美化版PPT。

## 工程结构

| 路径 | 说明 |
| --- | --- |
| `plugin.json` | 根清单：名称、简介、展示字段与图标 |
| `skills/ppt-beautify/SKILL.md` | 业务技能：六步美化流程、质量自检清单与执行边界 |
| `com.doubao/assets/icon.png` | 插件主图标（512×512） |

## 使用方式

在豆包客户端安装并启用「PPT美化助手」后，发送 PPT 文件或在线 Slides 链接，说“美化这个PPT”“PPT太乱了帮我改”即可触发。

## 开发与发布

```sh
dbx upload --source personal   # 保存本人试用版
dbx status                     # 查看绑定与版本
dbx pull                       # 拉回线上最新版本
```

上传不会自动提审；商店/企业发布需另行确认并提审。
