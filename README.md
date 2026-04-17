# 多Agent投研辩论框架（OpenClaw版）

基于OpenClaw的多Agent投资深度分析框架，参考"一起发财"社区实战版设计。

## 框架设计理念

通过**多专家角色独立分析 + 互相反驳辩论**，减少单一AI偏见和幻觉，强制数据核实，最终输出更贴近现实的投资结论。

核心优势：
- ✅ 打破单一Agent"模板化乐观"，通过对抗注入风险变量
- ✅ 所有数据实时联网核实，拒绝研报幻觉
- ✅ 财报专家双估值输出：盈利内在价值 + 可变现资产清算价值
- ✅ 有序辩论，最终必然收敛到清晰结论
- ✅ 自带仓位参考和情绪纪律提示

## 包含内容

### 5个专家Agent配置
- `macro-expert` - 宏观经济专家：政策/流动性/外部冲击分析
- `tech-expert` - 技术分析专家：量价/趋势/关键点位分析
- `finance-expert` - 财报分析专家：财报穿透 + 双格式化估值
- `legal-expert` - 法务监管专家：政策风险/合规分析
- `history-expert` - 历史复盘专家：对标历史场景，总结经验教训

### 完整辩论协议
- `multi-agent-debate-protocol.md` - 四步辩论流程规范

## 部署步骤

1. 在目标OpenClaw实例创建Agent：
```bash
openclaw agents add macro-expert
openclaw agents add tech-expert
openclaw agents add finance-expert
openclaw agents add legal-expert
openclaw agents add history-expert
```

2. 复制对应`SOUL.md`到`~/.openclaw/agents/{agent-name}/`目录

3. 复制`multi-agent-debate-protocol.md`到工作目录

4. 启动辩论模板：
```
# 启动多Agent投研辩论

标的/议题：【替换为你要分析的标的，比如"中国海洋石油 00883.HK"】

最新券商研报核心观点（如有）：
【粘贴研报核心看多逻辑，没有就写"暂无"】

按照 multi-agent-debate-protocol.md 四步协议执行辩论：
1. 分发议题给 宏观/技术/财报/法务/历史 五位专家
2. 第一轮独立输出
3. 第二轮互相反驳交锋
4. 汇总输出最终结论
```

## 使用示例

参见对话中对以下标的分析：
- 航天发展 (000547) - 坚决看空，基本面爆雷
- 西部矿业 (601168) - 一致看多，业绩扎实估值合理
- 神马电力 (603530) - 分歧显著，估值透支
- 中瓷电子 (003031) - 中性看多，轻仓参与
- 交建股份 (603815) - 坚决看空，问题股严重高估
- 中国海洋石油 (00883.HK) - 一致看多，低估高股息

## 规则要点

1. 每个专家必须坚持自己的专业视角，主动寻找其他视角的漏洞
2. 所有关键数据必须联网核实，拒绝未经验证的研报结论
3. 优先提示风险，不做无脑多头
4. 最终结论必须给出清晰的仓位参考和情绪纪律提示

## 作者 X @bitfunx
基于OpenClaw框架，参考@yiqifacai 实战设计整理

## License
MIT
