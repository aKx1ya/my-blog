---
title: Option Alpha期权因子学习笔记：从波动率偏度到PASS
categories:
  - 笔记
tags:
  - Alpha
  - WorldQuant
  - 期权
  - 回测
description: 记录基于期权隐含波动率偏度构建Alpha因子的学习过程，涵盖期权核心概念、IV/HV差异、Put-Call Skew、分桶中性化与最终PASS的迭代路径。
top: false
permalink: option-alpha/
published: true
series: Alpha因子挖掘学习笔记
abbrlink: 10457
date: 2026-06-01 02:00:00
---
<p>这篇笔记记录一次围绕 <strong>Option Alpha 期权因子</strong> 的完整学习过程：先理解为什么期权数据可能包含更早、更浓缩的市场预期，再把 Put-Call 隐含波动率差异落到 WorldQuant BRAIN 的 Alpha 表达式中，最后记录从失败到 PASS 的调参路径。</p>

<hr>

<h2>一、为什么期权是 Alpha 的宝库？</h2>

<h3>1. 期权是情绪放大器</h3>

<p>期权自带高杠杆属性。当知情交易者（informed traders）认为大盘或个股即将发生较大波动时，他们往往会优先选择期权市场表达观点。因此，期权成交量、期权价格以及隐含波动率的变化，有时会领先于正股价格。</p>

<h3>2. 期权多了“波动率”维度</h3>

<p>股票交易主要表达方向判断：看涨或看跌。期权除了方向，还能表达对未来<strong>波动程度</strong>的判断。方向性（directionality）、波动率（volatility）和时间价值（time value）共同构成了期权定价信息。</p>

<blockquote>
  <p>当 Call 和 Put 的需求出现明显失衡时，可能说明市场正在用期权提前表达某种方向性预期。</p>
</blockquote>

<hr>

<h2>二、期权核心术语</h2>

<table>
<tr><th>中文术语</th><th>英文术语</th><th>量化中的意义</th></tr>
<tr><td>行权价</td><td>Strike Price</td><td>合同约定的未来买卖价格，是多空博弈的锚点。</td></tr>
<tr><td>到期日</td><td>Expiration / Maturity</td><td>期权权利的终点。120 天和 180 天到期期权的定价逻辑、流动性可能完全不同。</td></tr>
<tr><td>期权费 / 权利金</td><td>Premium</td><td>期权在市场上的现价，也是评估期权“贵”或“便宜”的对象。</td></tr>
<tr><td>盈亏平衡点</td><td>Breakeven Price</td><td>考虑权利金成本后，正股必须达到的价格点。</td></tr>
<tr><td>历史波动率</td><td>Historical Volatility (HV)</td><td>向后看，通过过去一段时间的正股收益率标准差计算，是滞后指标。</td></tr>
<tr><td>隐含波动率</td><td>Implied Volatility (IV)</td><td>向前看，由市场期权价格反推出未来波动率，是市场预期的体现。</td></tr>
</table>

<hr>

<h2>三、波动率：期权因子的核心</h2>

<p>股价波动率升高时，期权需求通常也会上升，因为交易者会用期权对冲风险或押注价格波动。这会推高期权价格，并进一步反映到隐含波动率中。</p>

<table>
<tr><th>对比</th><th>含义</th><th>可能解释</th></tr>
<tr><td><strong>IV &gt; HV</strong></td><td>市场愿意用更高价格购买期权</td><td>市场焦虑或投机需求较强，期权可能被高估。</td></tr>
<tr><td><strong>IV &lt; HV</strong></td><td>市场对未来波动预期偏低</td><td>市场相对平静，期权可能被低估。</td></tr>
</table>

<p>这里的关键不是简单判断“贵”或“便宜”，而是把 IV 看作一种<strong>领先的市场预期变量</strong>，再和股票池内部其他标的进行横截面对比。</p>

<hr>

<h2>四、Put-Call Implied Volatility Difference</h2>

<p>看涨期权需求上升时，Call 价格上涨，<code>implied_volatility_call</code> 往往上升；看跌期权需求上升时，Put 价格上涨，<code>implied_volatility_put</code> 往往上升。</p>

<p>因此，可以用 Call IV 和 Put IV 的差值观察市场情绪偏向：</p>

<pre>raw_skew = implied_volatility_call_120 - implied_volatility_put_120;</pre>

<p>这个差值可视为一种简化的 <strong>Volatility Skew</strong>。如果 Call IV 相对更高，说明看涨期权需求更强；如果 Put IV 相对更高，说明看跌保护或恐慌需求更强。</p>

<blockquote>
  <p>直觉：期权市场里愿意付更高价格的一边，可能代表更强的信息需求或对冲需求。</p>
</blockquote>

<hr>

<h2>五、BRAIN 中的分桶与中性化工具</h2>

<h3>1. bucket：把连续变量离散化</h3>

<p><code>bucket(X, range="start, end, step")</code> 的作用是把连续数值切成离散分组。例如：</p>

<pre>bucket(rank(cap), range="0, 1, 0.1")</pre>

<p><code>rank(cap)</code> 先把全市场股票按市值排序并归一化到 0 到 1；<code>range="0, 1, 0.1"</code> 再把股票池切成 10 个市值组。这样可以避免大盘股和小盘股直接混在一起比较。</p>

<h3>2. densify：压缩稀疏分组编号</h3>

<p><code>densify(x)</code> 会把稀疏、不连续的分组编号重新映射为连续整数。例如把 <code>[105, 2002, 3054]</code> 映射为 <code>[0, 1, 2]</code>。这能降低回测引擎处理稀疏矩阵时的压力，减少计算超时或内存溢出。</p>

<h3>3. group_neutralize：组内中性化</h3>

<p>把 IV 差值按市值分组后再中性化，可以让 Alpha 尽量保留“期权市场供需失衡”本身，而不是混入市值暴露。</p>

<pre>iv_difference = implied_volatility_call_120 - implied_volatility_put_120;
cap_group = bucket(rank(cap), range="0.1, 1, 0.1");
group_neutralize(iv_difference, cap_group);</pre>

<hr>

<h2>六、第一次思路：Call-Put IV Skew</h2>

<p>最初的想法很直接：提取 120 天到期期权的 Call IV 与 Put IV 差值，做横截面排序，再按市值桶进行中性化。</p>

{% hideToggle 初始 Alpha 表达式（点击展开） %}
<pre># 1. 提取知情交易者非对称情绪
raw_skew = implied_volatility_call_120 - implied_volatility_put_120;

# 2. 横截面排名，消除绝对量纲影响
ranked_skew = rank(raw_skew);

# 3. 动态市值分桶与稠密化
custom_market_cap_group = densify(bucket(rank(cap), range="0, 1, 0.25"));

# 4. 同市值组内中性化
final_alpha = group_neutralize(ranked_skew, custom_market_cap_group);</pre>
{% endhideToggle %}

<p><strong>暴露问题：</strong></p>

<ul>
  <li><code>Weight is too strongly concentrated or too few instruments are assigned weight.</code></li>
  <li><code>Sub-universe Sharpe of 0.43 is below cutoff of 0.81.</code></li>
</ul>

<p>第一次失败说明：信号虽然有直觉，但持仓太集中，且在子宇宙里不够稳健。</p>

<hr>

<h2>七、迭代记录：Sub-universe Sharpe 是主线</h2>

<p>接下来主要围绕两个问题调参：</p>

<ol>
  <li><strong>权重集中</strong>：有效持仓数量太少，少数股票吃掉太多权重。</li>
  <li><strong>Sub-universe Sharpe 不足</strong>：换到更小股票池后，因子表现明显变弱。</li>
</ol>

<table>
<tr><th>版本</th><th>核心修改</th><th>结果</th><th>复盘</th></tr>
<tr><td>v1</td><td><code>rank(raw_skew)</code> 后按 4 个市值桶中性化</td><td>Sub-universe Sharpe 0.43 &lt; 0.81</td><td>权重集中，子宇宙表现弱。</td></tr>
<tr><td>v2</td><td>用 <code>group_rank</code> 代替全局 <code>rank</code></td><td>Sub-universe Sharpe 0.42 &lt; 0.80</td><td>局部排序没有解决有效持仓不足。</td></tr>
<tr><td>v3</td><td>去掉空桶 NaN，并对中性化结果重新 <code>rank</code></td><td>Fitness 0.99 &lt; 1，Sub-universe Sharpe 0.47 &lt; 0.86</td><td>权重有所打散，但子池仍不稳。</td></tr>
<tr><td>v4</td><td>市值桶从 4 个改成 5 个，Decay 拉长到 6 天</td><td>Sharpe 1.79，但 Sub-universe Sharpe 0.40 &lt; 0.78</td><td>整体 Sharpe 变好，子宇宙仍过不了。</td></tr>
<tr><td>v5</td><td>引入流动性分数，大盘快衰减、小盘慢衰减</td><td>Sharpe 1.93，Sub-universe Sharpe 0.53 &lt; 0.84</td><td>双轨衰减有效，但不够。</td></tr>
<tr><td>v6</td><td>进一步改为 2 天 / 6 天衰减</td><td>Sharpe 0.78 &lt; 1.25</td><td>优化过头，整体收益质量塌了。</td></tr>
<tr><td>v7</td><td>改用相对 IV Skew、backfill、winsorize、行业补缺</td><td>Top3000 未过；Universe 改 Top2000 后 PASS</td><td>更稳健的信号处理 + 更适配的股票池是关键。</td></tr>
</table>

<hr>

<h2>八、关键尝试 1：组内排序</h2>

<p>我一开始怀疑 Sub-universe Sharpe 差，是因为先做全局 <code>rank</code>，再分桶中性化，导致桶内分布不均。于是尝试先按市值桶做 <code>group_rank</code>。</p>

{% hideToggle group_rank 版本（点击展开） %}
<pre>raw_skew = implied_volatility_call_120 - implied_volatility_put_120;
custom_market_cap_group = densify(bucket(rank(cap), range="0, 1, 0.25"));
ranked_skew = group_rank(raw_skew, custom_market_cap_group);
final_alpha = group_neutralize(ranked_skew, custom_market_cap_group);</pre>
{% endhideToggle %}

<p>结果并没有明显改善。原因可能是：在子宇宙测试中，平台会裁掉一部分股票；原本完整的市值桶被切碎后，有些桶里股票数量太少，<code>group_neutralize</code> 无法贡献稳定的多空权重。</p>

<hr>

<h2>九、关键尝试 2：处理 NaN 与权重集中</h2>

<p>为了避免空桶或无期权数据股票产生 NaN，我尝试用 <code>if_else(is_nan(...), 0, ...)</code> 做兜底，再用全局 <code>rank</code> 打散权重。</p>

{% hideToggle NaN 清洗版本（点击展开） %}
<pre>raw_skew = implied_volatility_call_120 - implied_volatility_put_120;
custom_market_cap_group = densify(bucket(rank(cap), range="0, 1, 0.25"));
ranked_skew = group_rank(raw_skew, custom_market_cap_group);
neutral_alpha = group_neutralize(ranked_skew, custom_market_cap_group);

valid_neutral = if_else(is_nan(neutral_alpha), 0, neutral_alpha);
final_alpha = ts_decay_linear(rank(valid_neutral), 4);</pre>
{% endhideToggle %}

<p>这个版本接近过关，但仍卡在 Fitness 和 Sub-universe Sharpe。这里的教训是：单纯把 NaN 填 0 不等于信号质量变好，它只能让组合构建更顺滑。</p>

<hr>

<h2>十、关键尝试 3：流动性双轨衰减</h2>

<p>阅读 BRAIN 相关文章后，一个重要启发是：不同流动性的股票，信号衰减速度可能不同。高流动性股票的信息反映更快，适合短衰减；低流动性股票的信息消化更慢，适合长衰减。</p>

<pre>ts_decay_linear(signal, 5) * rank(volume * close)
+ ts_decay_linear(signal, 10) * (1 - rank(volume * close))</pre>

<p>迁移到本次 Alpha 中，就是先用 <code>volume * close</code> 近似日成交额，再构造流动性分数。</p>

{% hideToggle 双轨衰减版本（点击展开） %}
<pre>raw_skew = implied_volatility_call_120 - implied_volatility_put_120;
custom_market_cap_group = densify(bucket(rank(cap), range="0, 1, 0.2"));
ranked_skew = group_rank(raw_skew, custom_market_cap_group);
neutral_alpha = group_neutralize(ranked_skew, custom_market_cap_group);

valid_neutral = if_else(is_nan(neutral_alpha), 0, neutral_alpha);
ranked_alpha = rank(valid_neutral);

liquid_score = rank(volume * close);

final_alpha = ts_decay_linear(ranked_alpha, 3) * liquid_score
            + ts_decay_linear(ranked_alpha, 7) * (1 - liquid_score);</pre>
{% endhideToggle %}

<p>这个方向让整体 Sharpe 一度升到 1.93，但 Sub-universe Sharpe 仍然不够。也就是说，它改善了全市场表现，却没有彻底解决子宇宙稳健性。</p>

<hr>

<h2>十一、最终版本：相对 IV Skew + 补缺 + 去极值</h2>

<p>最后换了更稳健的信号定义：不再直接使用 <code>ivc - ivp</code>，而是使用相对差值 <code>(ivc - ivp) / (ivc + ivp)</code>。这样可以降低不同股票 IV 绝对水平差异带来的干扰。</p>

{% hideToggle 最终 Alpha 表达式（点击展开） %}
<pre>ivc = ts_backfill(implied_volatility_call_120, 60);
ivp = ts_backfill(implied_volatility_put_120, 60);

raw_skew = (ivc - ivp) / (ivc + ivp);
ranked_raw = rank(raw_skew);

filled_rank = group_backfill(ranked_raw, subindustry, 60);
clean_skew = winsorize(filled_rank, std=3);

cap_group = densify(bucket(rank(cap), range="0, 1, 0.2"));
ranked_skew = group_rank(clean_skew, cap_group);
neutral_cap_alpha = group_neutralize(ranked_skew, cap_group);

alpha = ts_decay_linear(neutral_cap_alpha, 6);</pre>
{% endhideToggle %}

<p>在 Top3000 Universe 中，结果仍然是：</p>

<blockquote>
  <p>Sub-universe Sharpe of 0.75 is below cutoff of 0.93.</p>
</blockquote>

<p>最后把 Universe 从 <strong>Top3000</strong> 调整为 <strong>Top2000</strong>，成功 PASS。</p>

<hr>

<h2>十二、这次实战的经验总结</h2>

<ol>
  <li><strong>期权因子的有效性来自“预期差”</strong>：IV 不是历史事实，而是市场用真金白银反推出来的未来预期。</li>
  <li><strong>Call-Put IV 差值要注意尺度问题</strong>：直接相减容易受不同股票 IV 水平影响，相对差值更稳。</li>
  <li><strong>Sub-universe Sharpe 不是简单调 Decay 就能解决</strong>：它经常暴露的是股票池、分组、中性化和有效持仓数量的问题。</li>
  <li><strong>市值分桶是一把双刃剑</strong>：它能隔离市值暴露，但在子宇宙裁切后也可能制造空桶或稀疏桶。</li>
  <li><strong>缺失值处理很关键</strong>：期权数据覆盖率不如 OHLCV，<code>ts_backfill</code> 和 <code>group_backfill</code> 能显著提升可交易股票数量。</li>
  <li><strong>Universe 本身也是参数</strong>：Top3000 不过，不代表因子逻辑完全错；换到更适配的 Top2000 后，信号可能更稳定。</li>
</ol>

<blockquote>
  <p>这次从想法到 PASS 前后卡了一周。最大的收获是：Alpha 挖掘不是单纯堆算子，而是不断定位失败指标背后的结构性原因。</p>
</blockquote>
