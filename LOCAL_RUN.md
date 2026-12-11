# A+ 本地输入与交付

提供产品 ID、站点、要做的 Basic A+／Premium A+／手机／视频范围、现有 Listing 或已经核实的本地产品事实，以及对应的原图和使用权。照 [制作工作流](WORKFLOW.md) 和 [简报](templates/product-project.md) 把这些资料整理到独立的产品目录。已有准确相对路径的本地资料可直接用作运行输入。

## 手机 A+ 运行

使用 Node 22 或以上，按仓库的 `package.json` 安装依赖，并提供可用的 regular/bold 字体。由 [手机任务模板](templates/mobile-aplus-job.json) 创建产品的实际 `mobile/design.json`，填完已核实事实、图片、来源哈希、图层和站点后运行。

```bash
npm install
node scripts/render-mobile-aplus.cjs "<product folder>/mobile/design.json"
node scripts/validate-mobile-aplus.cjs "<product folder>/mobile/design.json"
node scripts/write-mobile-delivery.cjs "<product folder>/mobile/design.json"
```

本地得到图片、原生文字、ALT 文本、图片清单和画廊。Basic、Premium 桌面图文和视频按 [制作工作流](WORKFLOW.md) 输出到各自目录。用 [交付规划](references/google-drive-delivery.md) 中的 `plan` 命令在产品目录之外生成待归档清单。正式交付按 Drive 产品角色路径保存，并根据已核对的 Drive 账本重新生成图片链接。

## 最终交付到公司 Drive

本地执行可以在没有 Drive 登录的环境中完成。需要正式交付时，由已有公司 Drive 连接的执行者上传本次成果，按项目的产品目录和角色保存，读回核对文件名、字节哈希和父目录，再返回 Drive 链接。上传核对成功后清理本次专用临时目录中的下载和生成副本。保留使用者提供的原始输入、原版模板和日常项目目录。上传失败时保留本次待交付文件以便重试。
