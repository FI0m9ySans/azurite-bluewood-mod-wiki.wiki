name: 评分统计
on:
  discussion:
    types: [created, edited, deleted]
  schedule:
    - cron: "0 */6 * * *"   # 每 6 小时兜底
  workflow_dispatch:

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: 抓取评分并更新
        uses: actions/github-script@v7
        id: stat
        with:
          script: |
            const { data: posts } = await github.rest.discussions.listForRepo({
              owner: context.repo.owner,
              repo: context.repo.repo
            });
            let total = 0, count = 0;
            posts.forEach(d => {
              const m = d.body.match(/评分[:：]\s*(⭐{1,5})/);
              if (m) {
                total += m[1].length;
                count++;
              }
            });
            const avg = count ? (total / count).toFixed(1) : "—";
            core.setOutput("avg", avg);
            core.setOutput("cnt", count);

      - name: 写回 Discussion 主贴
        run: |
          # 这里用 GitHub CLI 直接编辑主贴（需安装 gh）
          gh discussion edit 1 --body "$(gh discussion view 1 --json body -q '.body' | sed -E "s/⭐ [0-9.]+/⭐ ${{ steps.stat.outputs.avg }}/" | sed -E "s/[0-9]+ 条/${{ steps.stat.outputs.cnt }} 条/")"
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}