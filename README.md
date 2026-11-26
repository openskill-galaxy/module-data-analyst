# 数据分析师训练 · OpenSkill Galaxy

学习 Excel、SQL、Python 和可视化，从指标定义与报表分析推进到能向业务方解释的项目作品。

[开始学习](https://openskill-galaxy.github.io/module-data-analyst/) · [学习路线](https://openskill-galaxy.github.io/module-data-analyst/?page=%2Froutes) · [题库练习](https://openskill-galaxy.github.io/module-data-analyst/?page=%2Fquestions) · [案例训练](https://openskill-galaxy.github.io/module-data-analyst/?page=%2Fcases) · [返回主站](https://openskill-galaxy.github.io/)

本模块当前公开 **3 门课、6 节讲义、24 道练习题、3 套试卷和 3 个案例**。打开课程页可进入本章练习。题库记录最近作答结果，并在到期时给出复习入口。案例可保留草稿、导出作品和收回他人评语。

## 数据分析项目

三阶段项目依次完成转化率核算、订单事件核对和业务决策建议。每阶段有交付要求和可核对的评审标准。学员可以导出送审版本并保存对方的反馈。

## 本地开发

使用 Node.js 22。课程、讲义和题库位于 [public/data](public/data/)，编辑后先校验再构建。

```bash
npm ci
npm run dev
node scripts/validate-data.mjs
npm run build
npm run preview
```

`main` 分支更新后由 GitHub Actions 发布到 GitHub Pages。[模块维护说明](https://github.com/openskill-galaxy/openskill-galaxy-tools/blob/main/MODULE_WORKFLOW.md) · [发布核验](https://github.com/openskill-galaxy/openskill-galaxy-tools/blob/main/GITHUB_PAGES_DEPLOY_GUIDE.md)

[MIT 许可](https://opensource.org/license/mit)
