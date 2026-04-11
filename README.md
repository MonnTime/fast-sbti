# SBTI 人格测试

<p align="center">
  <em>SBTI 太慢了，FAST-SBTI 来了。</em><br>
  比 MBTI 更懂你的电子灵魂——<strong>15 维度 · 26 种人格 · 30 道题</strong>
</p>

<p align="center">
  <a href="https://sbti.unun.dev">
    <img alt="在线体验" src="https://img.shields.io/badge/deployed-sbti.unun.dev-517CA8?style=for-the-badge&logo=cloudflare">
  </a>
  <a href="https://fasti.buzz">
    <img alt="FAST版" src="https://img.shields.io/badge/FAST版-fasti.buzz-E91E63?style=for-the-badge">
  </a>
</p>

<p align="center">
  <img alt="版本" src="https://img.shields.io/badge/version-2.0.1-brightgreen?style=flat-square">
  <img alt="维度" src="https://img.shields.io/badge/维度-15 维-purple?style=flat-square">
  <img alt="人格" src="https://img.shields.io/badge/人格-26 种-blue?style=flat-square">
  <img alt="题目" src="https://img.shields.io/badge/题目-30 道-orange?style=flat-square">
  <img alt="许可" src="https://img.shields.io/badge/license-非商业-lightgrey?style=flat-square">
</p>

---

## 📖 目录

- [这是什么](#-这是什么)
- [如何运行](#-如何运行)
- [十五维度一览](#-十五维度一览)
- [二十六种人格图鉴](#二十六种人格图鉴)
- [特殊人格](#-特殊人格)
- [版本历史](#-版本历史)
- [致谢](#-致谢)
- [License](#-license)

---

## 🎯 这是什么

SBTI（Soul Bytes Type Indicator）是 [B站@蛆肉儿串儿](https://space.bilibili.com/417038183) 原创的电子时代人格测试。本版本在原版基础上进行了题目精细化和交互优化。

| 项目 | 说明 |
|------|------|
| 维度 | 15（S1–So3）|
| 人格 | 26（含2特殊）|
| 题目 | 30 + 1 隐藏（饮酒门槛题）|

更新内容：
- **场景化问题**：每个问题增加具体场景描述
- **5选项体系**：提供更精细的选择
- **动态题数**：最少10题，最多18题，自动调整

---

## 🚀 如何运行

```bash
# 方式1
python -m http.server 8000

# 方式2
npx http-server
```

访问 http://localhost:8000

---

## 🧬 十五维度一览

测试把人拆成 **5 组模型 × 共 15 维度**：

| 模型 | 维度 |
|------|------|
| 🪞 **自我模型** | S1 自尊自信 · S2 自我清晰度 · S3 核心价值 |
| ❤️ **情感模型** | E1 依恋安全感 · E2 情感投入度 · E3 边界与依赖 |
| 🌍 **态度模型** | A1 世界观倾向 · A2 规则与灵活度 · A3 人生意义感 |
| ⚡ **行动驱力** | Ac1 动机导向 · Ac2 决策风格 · Ac3 执行模式 |
| 💬 **社交模型** | So1 社交主动性 · So2 人际边界感 · So3 群居独处 |

---

## 🖼️ 二十六种人格图鉴

### 标准人格（24 种）

<table>
  <tr>
    <td align="center" width="33%">
      <img src="image/CTRL.png" width="120"><br>
      <strong>CTRL · 拿捏者</strong><br>
      <sub>人形自走任务管理器</sub>
    </td>
    <td align="center" width="33%">
      <img src="image/ATM-er.png" width="120"><br>
      <strong>ATM-er · 送钱者</strong><br>
      <sub>永远在支付时间、精力、耐心</sub>
    </td>
    <td align="center" width="33%">
      <img src="image/Dior-s.jpg" width="120"><br>
      <strong>Dior-s · 屌丝</strong><br>
      <sub>第欧根尼的精神传人</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="image/BOSS.png" width="120"><br>
      <strong>BOSS · 领导者</strong><br>
      <sub>手里永远拿着方向盘的人</sub>
    </td>
    <td align="center">
      <img src="image/THAN-K.png" width="120"><br>
      <strong>THAN-K · 感恩者</strong><br>
      <sub>永不枯竭的正能量发射塔</sub>
    </td>
    <td align="center">
      <img src="image/OH-NO.png" width="120"><br>
      <strong>OH-NO · 哦不人</strong><br>
      <sub>一声"Oh no!"把风险扼杀在萌芽</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="image/GOGO.png" width="120"><br>
      <strong>GOGO · 行者</strong><br>
      <sub>世界只有已完成和即将被完成</sub>
    </td>
    <td align="center">
      <img src="image/SEXY.png" width="120"><br>
      <strong>SEXY · 尤物</strong><br>
      <sub>走进房间照明系统自动识别</sub>
    </td>
    <td align="center">
      <img src="image/LOVE-R.png" width="120"><br>
      <strong>LOVE-R · 多情者</strong><br>
      <sub>情感处理器是彩虹制的吟游诗人</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="image/MUM.png" width="120"><br>
      <strong>MUM · 妈妈</strong><br>
      <sub>给自己的药剂量总是小一号</sub>
    </td>
    <td align="center">
      <img src="image/FAKE.png" width="120"><br>
      <strong>FAKE · 伪人</strong><br>
      <sub>切面具比切输入法还快</sub>
    </td>
    <td align="center">
      <img src="image/OJBK.png" width="120"><br>
      <strong>OJBK · 无所谓人</strong><br>
      <sub>"都行"是一种统治哲学</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="image/MALO.png" width="120"><br>
      <strong>MALO · 吗喽</strong><br>
      <sub>灵魂还挂在树上荡秋千</sub>
    </td>
    <td align="center">
      <img src="image/JOKE-R.jpg" width="120"><br>
      <strong>JOKE-R · 小丑</strong><br>
      <sub>一层层打开最里面只剩回声</sub>
    </td>
    <td align="center">
      <img src="image/WOC.png" width="120"><br>
      <strong>WOC! · 握草人</strong><br>
      <sub>表面"卧槽"后台冷静分析</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="image/THIN-K.png" width="120"><br>
      <strong>THIN-K · 思考者</strong><br>
      <sub>审判一切信息的偏执党</sub>
    </td>
    <td align="center">
      <img src="image/SHIT.png" width="120"><br>
      <strong>SHIT · 愤世者</strong><br>
      <sub>嘴上骂世界手上拯救世界</sub>
    </td>
    <td align="center">
      <img src="image/ZZZZ.png" width="120"><br>
      <strong>ZZZZ · 装死者</strong><br>
      <sub>死线一到 29 分钟交答卷</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="image/POOR.png" width="120"><br>
      <strong>POOR · 贫困者</strong><br>
      <sub>精力全灌一个坑的矿井</sub>
    </td>
    <td align="center">
      <img src="image/MONK.png" width="120"><br>
      <strong>MONK · 僧人</strong><br>
      <sub>结界神圣不可侵犯的修行者</sub>
    </td>
    <td align="center">
      <img src="image/IMSB.png" width="120"><br>
      <strong>IMSB · 傻者</strong><br>
      <sub>内心戏比漫威宇宙还长</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="image/SOLO.png" width="120"><br>
      <strong>SOLO · 孤儿</strong><br>
      <sub>全身都是刺的软心脏刺猬</sub>
    </td>
    <td align="center">
      <img src="image/FUCK.png" width="120"><br>
      <strong>FUCK · 草者</strong><br>
      <sub>除草剂杀不死的人形野草</sub>
    </td>
    <td align="center">
      <img src="image/DEAD.png" width="120"><br>
      <strong>DEAD · 死者</strong><br>
      <sub>通关后删档 999 次的贤者</sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="3">
      <img src="image/IMFW.png" width="120"><br>
      <strong>IMFW · 废物</strong><br>
      <sub>需要温室养护的兰花</sub>
    </td>
  </tr>
</table>

### 特殊人格（2 种）

<table>
  <tr>
    <td align="center" width="50%">
      <img src="image/HHHH.png" width="140"><br>
      <strong>HHHH · 傻乐者</strong><br>
      <sub><em>触发条件</em>：最高匹配度 &lt; 60%</sub>
    </td>
    <td align="center" width="50%">
      <img src="image/DRUNK.png" width="140"><br>
      <strong>DRUNK · 酒鬼</strong><br>
      <sub><em>触发条件</em>：饮酒题选"经常喝"</sub>
    </td>
  </tr>
</table>

---

## 📋 版本历史

### v2.0.1（2026-04-11）
- 题目精细化：每个问题增加具体场景描述
- 5选项体系：从3选项扩展到5选项
- 评分逻辑调整：L(≤2) / M(2-3.5) / H(>3.5)

### v2.0.0（2026-04-10）
- 动态问题系统重构
- 智能题目选择
- 一问一答交互模式

### v1.0.0
- 初始版本

---

## 🙏 致谢

| 项目 / 作者 | 贡献 |
|------------|------|
| [B站@蛆肉儿串儿](https://space.bilibili.com/417038183) | SBTI 原作者。30 道题目、26 种人格描述文案与形象插画的版权持有者。 |
| [UnluckyNinja/SBTI-test](https://github.com/UnluckyNinja/SBTI-test) | 提供测试框架参考，优化了题目质量和交互体验。 |

---

## 📄 License

本项目内容（题目、人格描述文案、形象插画）版权归原作者 **B站@蛆肉儿串儿** 所有，**不得商业使用**。

> ⚠️ **仅供娱乐**：别拿它当诊断、面试、相亲、分手、算命或人生判决书。