---
title: 生成模型：GAN、VAE 与扩散模型
tags: [技术, 深度学习, 生成模型, diffusion]
updated: "2026-12-23"
---

# 生成模型：GAN、VAE 与扩散模型

## 简介

判别模型学 $P(y|x)$，生成模型学 $P(x)$——目标不是"给输入打标签"，而是**造出符合真实数据分布的新样本**。

它是当前图像、视频、音频生成的技术底座，也是理解多模态模型的前提。KB 原先从深度学习直接跳到 LLM，缺了这一层；本笔记补上 GAN、VAE、Diffusion 三条主线和自回归路线，并说明各自的边界。

## 一、四条技术路线

| 路线 | 核心思想 | 代表模型 | 优势 | 局限 |
|---|---|---|---|---|
| **GAN** | 生成器与判别器对抗博弈 | DCGAN、StyleGAN、CycleGAN | 采样快、细节锐利 | 训练不稳定、模式崩溃、无似然 |
| **VAE** | 编码到潜空间再解码，最大化 ELBO | VAE、β-VAE | 训练稳定、潜空间连续 | 样本偏模糊、后验坍塌 |
| **Diffusion** | 前向加噪，反向学习去噪 | DDPM、Stable Diffusion、SDXL | 质量高、训练稳定、可控性强 | 采样慢、推理成本高 |
| **自回归** | 逐 token 建模 $p(x)=\prod p(x_i|x_{<i})$ | GPT、LLaMA、图像 token 模型 | 与 LLM 统一、扩展性好 | 序列生成慢、图像分辨率受限 |

**一句话选型**：要快 → GAN 或少步扩散；要质量和编辑 → 扩散；要潜空间表示 → VAE；要文本/代码 → 自回归。

## 二、GAN：对抗博弈

生成器 $G$ 把噪声 $z$ 映射成样本，判别器 $D$ 判断真假，二者做极小极大博弈：

$$
\min_G \max_D \; \mathbb{E}_{x\sim p_{data}}[\log D(x)] + \mathbb{E}_{z\sim p_z}[\log(1-D(G(z)))]
$$

理论上最优时 $G$ 复现数据分布、$D$ 输出 0.5。实践中很难达到，因为：

- **模式崩溃（mode collapse）**：$G$ 只生成少数能骗过 $D$ 的样本，多样性塌缩；
- **训练震荡**：$D$ 太强则 $G$ 梯度消失，$G$ 太强则 $D$ 学不动；
- **无似然**：无法直接算 $p(x)$，评估只能靠 FID/IS 等代理指标。

工程上的补救：WGAN-GP、谱归一化、TTUR（双时间尺度更新）、EMA 生成器。StyleGAN 用"风格调制 + 逐层噪声"把高分辨率人脸生成推到实用水平。

## 三、VAE：压缩到潜空间再重建

VAE 由编码器 $q_\phi(z|x)$、解码器 $p_\theta(x|z)$ 组成，优化证据下界（ELBO）：

$$
\mathcal{L} = \mathbb{E}_{q_\phi(z|x)}[\log p_\theta(x|z)] - D_{KL}(q_\phi(z|x)\,\|\,p(z))
$$

第一项是重建，第二项把潜变量拉向标准正态。训练时用**重参数化技巧** $z=\mu+\sigma\odot\epsilon$ 让梯度穿过采样。

| 特点 | 说明 |
|---|---|
| 潜空间连续 | 可插值、可做属性编辑 |
| 训练稳定 | 有明确似然下界，不像 GAN 博弈 |
| 样本偏模糊 | 像素级似然偏向均值，细节丢失 |
| 后验坍塌 | 解码器忽略 $z$，退化成普通自编码器（文本场景常见） |

VAE 更常作为**组件**而非最终生成器：Stable Diffusion 用 VAE 把图像压到 4 通道潜空间，扩散过程在潜空间进行，算力降一个数量级。

## 四、扩散模型：从噪声里"雕刻"图像

前向过程逐步加高斯噪声，直到样本变成纯噪声；反向过程学习每一步的去噪方向：

$$
x_t = \sqrt{1-\beta_t}\,x_{t-1} + \sqrt{\beta_t}\,\epsilon,\qquad
\epsilon \sim \mathcal{N}(0, I)
$$

模型 $\epsilon_\theta(x_t,t)$ 预测噪声，训练目标就是预测误差的 MSE。关键节点：

| 工作 | 贡献 |
|---|---|
| DDPM（Ho et al., 2020） | 证明扩散可生成高质量图像，但需上千步采样 |
| DDIM / 少步采样 | 把采样步数降到几十步 |
| Latent Diffusion（Rombach et al., 2022） | 在 VAE 潜空间扩散，Stable Diffusion 的基础 |
| SDXL / DiT | 更大分辨率、Transformer 骨干 |
| ControlNet（Zhang et al., 2023） | 用额外条件分支注入边缘、深度、姿态等空间约束 |

**条件化的三种方式**：

- 文本 → CLIP 文本编码器 + 交叉注意力；
- 空间结构 → ControlNet（Canny、Depth、OpenPose、Seg）；
- 参考图 → IP-Adapter / 参考图注意力。

**无分类器引导（CFG）** 用"有条件预测 − 无条件预测"放大条件信号，guidance scale 越高越贴提示词，但过高会过饱和、多样性下降。

## 五、选型对照

| 需求 | 首选 | 理由 |
|---|---|---|
| 实时风格迁移、超分、人脸 | GAN 或少步蒸馏扩散 | 单步/少步推理 |
| 高质量文生图、局部编辑 | Diffusion + Inpainting/ControlNet | 质量与可控性最好 |
| 潜空间压缩、重建 | VAE | 连续潜空间、可插值 |
| 文本、代码、对话 | 自回归 LLM | 与语言模型统一 |
| 工业合成数据 | Diffusion + 物理约束 + 人工审校 | 需控制分布偏差，不能直接信 |

## 六、评估与边界

| 指标 | 衡量什么 | 盲区 |
|---|---|---|
| FID | 生成分布与真实分布的特征距离 | 依赖特征提取器，低 FID ≠ 视觉更好 |
| IS | 清晰度与多样性 | 对模式崩溃不敏感 |
| CLIPScore | 图文一致性 | 只衡量语义对齐，不管细节 |
| 人工评测 | 真实偏好 | 成本高、主观 |

**失败模式**：

- **模式崩溃**（GAN）：生成多样性远低于真实数据；
- **模糊**（VAE）：像素级似然的均值化；
- **采样慢**（Diffusion）：UNet/DiT 多步前向，实时场景需蒸馏；
- **记忆与版权**：模型可能复现训练样本，训练数据来源与许可证必须审；
- **合成数据偏差**：生成器缺什么，下游模型就学不到什么，合成数据不能替代分布审计。

## 实践建议

1. **先分清"生成"还是"编辑"**：编辑优先 Inpainting/ControlNet，不要重新生成整图。
2. **实时性优先**：用 LCM/SDXL Turbo 等少步蒸馏，或直接 GAN；不要拿 50 步扩散做在线服务。
3. **领域适配**：数据少时用 LoRA/DreamBooth 微调，不要从头训练。
4. **合成数据要审计**：对比真实数据的分布、长尾、缺陷类型，避免"生成器偏差"被下游放大。
5. **合规前置**：训练数据授权、输出水印/溯源（C2PA）、肖像与版权风险，选型时就要确认。

## 参考资料

- Goodfellow et al., *Generative Adversarial Nets*, NeurIPS 2014
- Kingma & Welling, *Auto-Encoding Variational Bayes*, ICLR 2014
- Ho, Jain & Abbeel, *Denoising Diffusion Probabilistic Models*, NeurIPS 2020
- Rombach et al., *High-Resolution Image Synthesis with Latent Diffusion Models*, CVPR 2022
- Zhang, Rao & Agrawala, *Adding Conditional Control to Text-to-Image Diffusion Models*（ControlNet）, 2023
- 本仓库：[自编码器](Autoencoder.md) · [Transformer 架构](Transformer_Architecture.md) · [多模态学习](../09-multimodal/Multimodal_Learning.md)

*Last updated: 2026-12-23*
