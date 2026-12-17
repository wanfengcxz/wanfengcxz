## 你好，我是王清（Qing Wang）👋

我在做**大模型推理引擎优化**，主要为 [LMDeploy](https://github.com/InternLM/lmdeploy) 和 [dlinfer](https://github.com/DeepLink-org/dlinfer) 开发昇腾（Ascend）NPU 后端。最近关注如何在多轮对话中复用 KV Cache，以及如何用投机解码加快生成。

### 只拷贝几个缓存块，为什么会多占 10.9 GiB 显存？

调试 Qwen3.5 时，我发现昇腾上的 `index_copy_` 即使只更新少量缓存块，也会申请与整个缓存池一样大的临时空间。

我把写入方式改成了逐块拷贝。在相同的测试条件下，这一步的临时显存从 **10.9 GiB 降到约 2 MiB**，耗时从 **约 650 ms 降到 1.9 ms**。详见 [LMDeploy #4999](https://github.com/InternLM/lmdeploy/pull/4999)。

### 其他已合并的 PR

- **KV Cache 卸载**　为 Mooncake Store 接入昇腾显存直传，省去主机内存中转。[LMDeploy #5030](https://github.com/InternLM/lmdeploy/pull/5030)
- **投机解码**　在昇腾 A3 上为 Qwen3.5 接入多 token 预测（MTP）。[LMDeploy #4721](https://github.com/InternLM/lmdeploy/pull/4721) · [dlinfer #337](https://github.com/DeepLink-org/dlinfer/pull/337)
- **量化推理**　为 GLM-5.2 接入 W8A8 量化、MoE 算子和稀疏注意力。[LMDeploy #4928](https://github.com/InternLM/lmdeploy/pull/4928) · [dlinfer #353](https://github.com/DeepLink-org/dlinfer/pull/353)
- **图执行**　将 Dense 和 MLA 注意力迁移到 FIA，统一图回放时的参数更新逻辑。[dlinfer #350](https://github.com/DeepLink-org/dlinfer/pull/350)
- **工具调用**　修复分块 Prefill 提前更新约束解码状态、导致工具调用丢失起始标记的问题。[LMDeploy #5167](https://github.com/InternLM/lmdeploy/pull/5167)
