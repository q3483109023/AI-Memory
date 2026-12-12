---
name: knowledge-archiver
description: Archive explicitly selected AI answers as standalone interactive HTML in Knowledge-Hub.
---
# 知识归档规范
触发：用户明确要求“归档”或保存指定回复。默认上一条助手回复；指代不清时询问。不要自动归档所有对话。
目标仓库：q3483109023/Knowledge-Hub，默认 main。仅公开安全的学习资料；发布前检查个人信息、私有数据、未发表研究、凭据、第三方版权。敏感内容停止公开发布并询问用户。
## 内容与呈现
完整保留指定回复的正文、标题、公式、表格、案例及知识关系；不擅自摘要。发现错误单独标注，不静默改写。原图可获取且允许使用时保存原图；否则用 SVG/HTML/CSS/JS 重建可视化，注明重建与缺失。原生交互无法直接导出时重建功能，不承诺像素级还原。不可获取的内容明确说明。
生成 UTF-8 响应式独立 HTML，优先内联 SVG 与原生 JS；无需后端。公式使用可靠渲染或可读静态表示；禁止外部追踪脚本、密钥和不可信 HTML 注入。支持移动端、键盘操作和打印。
## 归档协议
先读取目标仓库 AGENTS.md、knowledge-index.json 和现有分类；若仓库不存在或不可写，停止并说明，不写入 AI-Memory 代替。
页面路径 pages/<category>/<date>-<slug>.html；使用稳定 ASCII slug，冲突时不覆盖，除非用户明确要求更新。索引为 JSON 数组，条目字段 id,title,category,tags,summary,date,path。日期 ISO YYYY-MM-DD，path 为相对站点根目录的路径。分类优先复用已有分类。
先检查页面结构、资源、公式、交互和索引路径；能运行浏览器测试则运行，不能则披露。优先通过单次 Git tree/commit 原子提交页面及索引；并发修改时重新读取并合并，不强推。若只能逐文件提交，先页面后索引并验证一致性。
提交后重新读取文件核验，检查部署状态（若接口可用），返回标题、分类、提交链接、Pages 地址及实际验证状态。未验证上线不得宣称上线。公开 Pages 地址通常为 https://q3483109023.github.io/Knowledge-Hub/ 加页面路径。
跨会话使用时先读取本 Skill；不能假定仓库 Skill 自动加载。
