<table>
<thead><tr>
<th>Model</th>
<th>Type</th>
<th>Size</th>
<th>Arch</th>
<th width="110">Info</th>
<th width="100">Score</th>
</tr></thead>
<tbody>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen4-35B-A3B">Qwen/Qwen4-35B-A3B</a></td>
<td>Generative</td>
<td>35B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; coding, tool use</p><p>Architecture: MoE; 3B active parameters per token (publisher-reported); Multimodal; Stored tensors: 56.823B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 7,712</li><li><strong>Downloads (30d):</strong> 214,555</li></ul></details></td>
<td><details>
<summary><strong>96.7</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 6,273.000; normalized 1.000000. 35.0 maximum points × 1.000000 = <strong>35.0000 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 4,005,274.348; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 13,002.542; normalized 0.905516. 10.0 maximum points × 0.905516 = <strong>9.0552 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.843; normalized 0.843150. 15.0 maximum points × 0.843150 = <strong>12.6473 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 301.565; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 96.7024. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 24,510,515.850. <strong>Age-adjusted family download proxy:</strong> 4,005,274.348.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 7.38 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/thinkingmachines/Inkling-2-Mini">thinkingmachines/Inkling-2-Mini</a></td>
<td>Generative</td>
<td>26B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 3.4B active parameters per token (publisher-reported); Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 4,130</li><li><strong>Downloads (30d):</strong> 416,616</li></ul></details></td>
<td><details>
<summary><strong>77.1</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 303.000; normalized 0.653810. 35.0 maximum points × 0.653810 = <strong>22.8834 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 578,319.830; normalized 0.872708. 20.0 maximum points × 0.872708 = <strong>17.4542 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 6,799.250; normalized 0.843549. 10.0 maximum points × 0.843549 = <strong>8.4355 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.581; normalized 0.581284. 15.0 maximum points × 0.581284 = <strong>8.7193 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 266.643; normalized 0.978530. 20.0 maximum points × 0.978530 = <strong>19.5706 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 77.0629. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 10,133,214.400. <strong>Age-adjusted family download proxy:</strong> 578,319.830.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 23.48 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.8-27B">Qwen/Qwen3.8-27B</a></td>
<td>Generative</td>
<td>27B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 21,299</li><li><strong>Downloads (30d):</strong> 4,217,370</li></ul></details></td>
<td><details>
<summary><strong>67.0</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 134.100; normalized 0.561061. 35.0 maximum points × 0.561061 = <strong>19.6371 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 1,032,142.037; normalized 0.910809. 20.0 maximum points × 0.910809 = <strong>18.2162 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 34,939.775; normalized 1.000000. 10.0 maximum points × 1.000000 = <strong>10.0000 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.053; normalized 0.052983. 15.0 maximum points × 0.052983 = <strong>0.7947 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 187.855; normalized 0.917491. 20.0 maximum points × 0.917491 = <strong>18.3498 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 66.9979. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 28,030,538.600. <strong>Age-adjusted family download proxy:</strong> 1,032,142.037.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 127.15 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B">openbmb/MiniCPM5-15B-A2.5B</a></td>
<td>Generative</td>
<td>15B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding, tool use</p><p>Architecture: MoE; 2.5B active parameters per token (publisher-reported); Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 1,198</li><li><strong>Downloads (30d):</strong> 33,718</li></ul></details></td>
<td><details>
<summary><strong>66.9</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 572.000; normalized 0.726299. 35.0 maximum points × 0.726299 = <strong>25.4205 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 11,273.590; normalized 0.613710. 20.0 maximum points × 0.613710 = <strong>12.2742 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 1,223.750; normalized 0.679688. 10.0 maximum points × 0.679688 = <strong>6.7969 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.602; normalized 0.602005. 15.0 maximum points × 0.602005 = <strong>9.0301 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 44.735; normalized 0.669233. 20.0 maximum points × 0.669233 = <strong>13.3847 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 66.9063. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 89,484.200. <strong>Age-adjusted family download proxy:</strong> 11,273.590.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 21.96 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017">deepseek-ai/DeepSeek-V4.1-Flash-1017</a></td>
<td>Generative</td>
<td>763B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 5,659</li><li><strong>Downloads (30d):</strong> 527,811</li></ul></details></td>
<td><details>
<summary><strong>62.2</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 112.000; normalized 0.540633. 35.0 maximum points × 0.540633 = <strong>18.9222 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 109,298.167; normalized 0.763122. 20.0 maximum points × 0.763122 = <strong>15.2624 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 7,082.525; normalized 0.847451. 10.0 maximum points × 0.847451 = <strong>8.4745 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.285; normalized 0.284614. 15.0 maximum points × 0.284614 = <strong>4.2692 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 76.948; normalized 0.762572. 20.0 maximum points × 0.762572 = <strong>15.2514 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 62.1798. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 3,212,359.100. <strong>Age-adjusted family download proxy:</strong> 109,298.167.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 54.39 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.8-Flash-Next">Qwen/Qwen3.8-Flash-Next</a></td>
<td>Generative</td>
<td>125B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; tool use</p><p>Architecture: MoE; 6B active parameters per token (publisher-reported); Multimodal; Stored tensors: 180.000B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 7,247</li><li><strong>Downloads (30d):</strong> 578,180</li></ul></details></td>
<td><details>
<summary><strong>61.8</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 84.000; normalized 0.508070. 35.0 maximum points × 0.508070 = <strong>17.7825 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 755,113.435; normalized 0.890253. 20.0 maximum points × 0.890253 = <strong>17.8051 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 10,976.525; normalized 0.889326. 10.0 maximum points × 0.889326 = <strong>8.8933 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.082; normalized 0.082187. 15.0 maximum points × 0.082187 = <strong>1.2328 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 98.881; normalized 0.805977. 20.0 maximum points × 0.805977 = <strong>16.1195 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 61.8331. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 22,308,448.150. <strong>Age-adjusted family download proxy:</strong> 755,113.435.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 108.15 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/RecursiveSI/flint-v1.1">RecursiveSI/flint-v1.1</a></td>
<td>Generative</td>
<td>40B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding, tool use</p><p>Architecture: MoE; 2.5B active parameters per token (publisher-reported); Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 439</li><li><strong>Downloads (30d):</strong> 5,165</li></ul></details></td>
<td><details>
<summary><strong>59.0</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 80.000; normalized 0.502558. 35.0 maximum points × 0.502558 = <strong>17.5895 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 16,061.949; normalized 0.636992. 20.0 maximum points × 0.636992 = <strong>12.7398 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 480.500; normalized 0.590447. 10.0 maximum points × 0.590447 = <strong>5.9045 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.825; normalized 0.825282. 15.0 maximum points × 0.825282 = <strong>12.3792 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 18.355; normalized 0.518700. 20.0 maximum points × 0.518700 = <strong>10.3740 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 58.9871. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 121,409.150. <strong>Age-adjusted family download proxy:</strong> 16,061.949.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 8.31 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/black-forest-labs/flung-8b">black-forest-labs/flung-8b</a></td>
<td>Generative</td>
<td>8B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation</p><p>Architecture: Dense; Single-modality inputs; Stored tensors: 9.032B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 518</li><li><strong>Downloads (30d):</strong> 4,336</li></ul></details></td>
<td><details>
<summary><strong>58.8</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 282.000; normalized 0.645624. 35.0 maximum points × 0.645624 = <strong>22.5968 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 1,653.101; normalized 0.487466. 20.0 maximum points × 0.487466 = <strong>9.7493 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 521.000; normalized 0.598167. 10.0 maximum points × 0.598167 = <strong>5.9817 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.868; normalized 0.868303. 15.0 maximum points × 0.868303 = <strong>13.0245 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 7.274; normalized 0.369928. 20.0 maximum points × 0.369928 = <strong>7.3986 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 58.7509. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 8,252.050. <strong>Age-adjusted family download proxy:</strong> 1,653.101.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 6.11 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-9B-Base">Qwen/Qwen3.5-9B-Base</a></td>
<td>Generative</td>
<td>9B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 163</li><li><strong>Downloads (30d):</strong> 212,154</li></ul></details></td>
<td><details>
<summary><strong>58.6</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 215.100; normalized 0.614780. 35.0 maximum points × 0.614780 = <strong>21.5173 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 270,462.147; normalized 0.822719. 20.0 maximum points × 0.822719 = <strong>16.4544 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 4,365.136; normalized 0.801195. 10.0 maximum points × 0.801195 = <strong>8.0120 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001324. 15.0 maximum points × 0.001324 = <strong>0.0199 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 35.489; normalized 0.629697. 20.0 maximum points × 0.629697 = <strong>12.5939 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 58.5974. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 8,027,580.892. <strong>Age-adjusted family download proxy:</strong> 270,462.147.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 286.82 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507">Qwen/Qwen3-4B-Instruct-2507</a></td>
<td>Generative</td>
<td>4B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding</p><p>Architecture: Dense; Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 1,075</li><li><strong>Downloads (30d):</strong> 17,057,274</li></ul></details></td>
<td><details>
<summary><strong>55.6</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 28.350; normalized 0.386462. 35.0 maximum points × 0.386462 = <strong>13.5262 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 635,193.379; normalized 0.878878. 20.0 maximum points × 0.878878 = <strong>17.5776 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 1,479.875; normalized 0.697840. 10.0 maximum points × 0.697840 = <strong>6.9784 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000012. 15.0 maximum points × 0.000012 = <strong>0.0002 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 147.388; normalized 0.875275. 20.0 maximum points × 0.875275 = <strong>17.5055 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 55.5878. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 18,898,542.625. <strong>Age-adjusted family download proxy:</strong> 635,193.379.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 492.04 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">moonshotai/Kimi-K3.1-Pro</a></td>
<td>Generative</td>
<td>2.8T</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 2800B active parameters per token (publisher-reported); Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 2,003</li><li><strong>Downloads (30d):</strong> 151,218</li></ul></details></td>
<td><details>
<summary><strong>54.8</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 88.000; normalized 0.513329. 35.0 maximum points × 0.513329 = <strong>17.9665 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 9,174.709; normalized 0.600161. 20.0 maximum points × 0.600161 = <strong>12.0032 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 2,193.250; normalized 0.735426. 10.0 maximum points × 0.735426 = <strong>7.3543 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.413; normalized 0.412529. 15.0 maximum points × 0.412529 = <strong>6.1879 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 23.911; normalized 0.562874. 20.0 maximum points × 0.562874 = <strong>11.2575 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 54.7694. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 221,361.350. <strong>Age-adjusted family download proxy:</strong> 9,174.709.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 38.32 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-4B-Base">Qwen/Qwen3.5-4B-Base</a></td>
<td>Generative</td>
<td>4B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: Dense; Multimodal; Stored tensors: 4.660B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 130</li><li><strong>Downloads (30d):</strong> 240,391</li></ul></details></td>
<td><details>
<summary><strong>53.2</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 66.150; normalized 0.481112. 35.0 maximum points × 0.481112 = <strong>16.8389 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 137,841.892; normalized 0.778384. 20.0 maximum points × 0.778384 = <strong>15.5677 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 809.792; normalized 0.640259. 10.0 maximum points × 0.640259 = <strong>6.4026 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001351. 15.0 maximum points × 0.001351 = <strong>0.0203 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 59.330; normalized 0.717721. 20.0 maximum points × 0.717721 = <strong>14.3544 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 53.1839. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,021,925.258. <strong>Age-adjusted family download proxy:</strong> 137,841.892.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 285.94 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/google/gemma-4-E4B">google/gemma-4-E4B</a></td>
<td>Generative</td>
<td>5B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> Multimodal generation; supported modalities need verification; reasoning, coding, tool use</p><p>Architecture: Dense; Multimodal; Stored tensors: 7.996B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 547</li><li><strong>Downloads (30d):</strong> 309,109</li></ul></details></td>
<td><details>
<summary><strong>53.2</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 171.900; normalized 0.589274. 35.0 maximum points × 0.589274 = <strong>20.6246 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 158,439.733; normalized 0.787545. 20.0 maximum points × 0.787545 = <strong>15.7509 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 1,949.500; normalized 0.724170. 10.0 maximum points × 0.724170 = <strong>7.2417 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001458. 15.0 maximum points × 0.001458 = <strong>0.0219 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 14.159; normalized 0.475920. 20.0 maximum points × 0.475920 = <strong>9.5184 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 53.1575. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,746,326.200. <strong>Age-adjusted family download proxy:</strong> 158,439.733.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 282.67 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/zai-org/GLM-5.3-Flash">zai-org/GLM-5.3-Flash</a></td>
<td>Generative</td>
<td>321B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 18B active parameters per token (publisher-reported); Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 3,252</li><li><strong>Downloads (30d):</strong> 5,248,443</li></ul></details></td>
<td><details>
<summary><strong>51.2</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 27.900; normalized 0.384695. 35.0 maximum points × 0.384695 = <strong>13.4643 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 225,701.408; normalized 0.810818. 20.0 maximum points × 0.810818 = <strong>16.2164 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 4,285.000; normalized 0.799425. 10.0 maximum points × 0.799425 = <strong>7.9942 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.084; normalized 0.083970. 15.0 maximum points × 0.083970 = <strong>1.2596 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 32.353; normalized 0.613964. 20.0 maximum points × 0.613964 = <strong>12.2793 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 51.2138. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 6,745,305.100. <strong>Age-adjusted family download proxy:</strong> 225,701.408.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 107.22 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3-0.6B-Base">Qwen/Qwen3-0.6B-Base</a></td>
<td>Generative</td>
<td>1B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding</p><p>Architecture: Dense; Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 224</li><li><strong>Downloads (30d):</strong> 469,132</li></ul></details></td>
<td><details>
<summary><strong>50.6</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 22.500; normalized 0.361041. 35.0 maximum points × 0.361041 = <strong>12.6364 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 813,756.148; normalized 0.895172. 20.0 maximum points × 0.895172 = <strong>17.9034 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 1,907.058; normalized 0.722067. 10.0 maximum points × 0.722067 = <strong>7.2207 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000001. 15.0 maximum points × 0.000001 = <strong>0.0000 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 38.558; normalized 0.643835. 20.0 maximum points × 0.643835 = <strong>12.8767 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 50.6373. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 23,903,481.634. <strong>Age-adjusted family download proxy:</strong> 813,756.148.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 592.35 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-0.8B-Base">Qwen/Qwen3.5-0.8B-Base</a></td>
<td>Generative</td>
<td>1B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 138</li><li><strong>Downloads (30d):</strong> 496,129</li></ul></details></td>
<td><details>
<summary><strong>50.3</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 48.600; normalized 0.446468. 35.0 maximum points × 0.446468 = <strong>15.6264 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 82,708.323; normalized 0.744787. 20.0 maximum points × 0.744787 = <strong>14.8957 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 573.750; normalized 0.607369. 10.0 maximum points × 0.607369 = <strong>6.0737 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001397. 15.0 maximum points × 0.001397 = <strong>0.0210 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 48.137; normalized 0.681793. 20.0 maximum points × 0.681793 = <strong>13.6359 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 50.2526. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 2,445,832.350. <strong>Age-adjusted family download proxy:</strong> 82,708.323.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 284.50 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF">openbmb/MiniCPM5-15B-A2.5B-GGUF</a></td>
<td>Generative</td>
<td>15B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding, tool use</p><p>Architecture: MoE; 2.5B active parameters per token (publisher-reported); Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 357</li><li><strong>Downloads (30d):</strong> 167,835</li></ul></details></td>
<td><details>
<summary><strong>49.0</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 126.000; normalized 0.553991. 35.0 maximum points × 0.553991 = <strong>19.3897 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 7,851.215; normalized 0.589915. 20.0 maximum points × 0.589915 = <strong>11.7983 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 357.250; normalized 0.562183. 10.0 maximum points × 0.562183 = <strong>5.6218 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.602; normalized 0.602104. 15.0 maximum points × 0.602104 = <strong>9.0316 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 1.474; normalized 0.158586. 20.0 maximum points × 0.158586 = <strong>3.1717 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 49.0131. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 169,212.850. <strong>Age-adjusted family download proxy:</strong> 7,851.215.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 21.96 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/LiquidAI/LFM3-1.7B-Base">LiquidAI/LFM3-1.7B-Base</a></td>
<td>Generative</td>
<td>2B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; tool use</p><p>Architecture: Dense; Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 175</li><li><strong>Downloads (30d):</strong> 14,156</li></ul></details></td>
<td><details>
<summary><strong>47.2</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 34.200; normalized 0.407248. 35.0 maximum points × 0.407248 = <strong>14.2537 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 7,846.378; normalized 0.589875. 20.0 maximum points × 0.589875 = <strong>11.7975 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 629.375; normalized 0.616199. 10.0 maximum points × 0.616199 = <strong>6.1620 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.303; normalized 0.303047. 15.0 maximum points × 0.303047 = <strong>4.5457 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 18.741; normalized 0.522156. 20.0 maximum points × 0.522156 = <strong>10.4431 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 47.2020. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 223,015.150. <strong>Age-adjusted family download proxy:</strong> 7,846.378.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 51.67 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/google/gemma-4-31B">google/gemma-4-31B</a></td>
<td>Generative</td>
<td>31B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 625</li><li><strong>Downloads (30d):</strong> 39,871</li></ul></details></td>
<td><details>
<summary><strong>46.9</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 34.650; normalized 0.408701. 35.0 maximum points × 0.408701 = <strong>14.3045 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 176,414.182; normalized 0.794613. 20.0 maximum points × 0.794613 = <strong>15.8923 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 2,079.000; normalized 0.730315. 10.0 maximum points × 0.730315 = <strong>7.3031 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.002; normalized 0.001792. 15.0 maximum points × 0.001792 = <strong>0.0269 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 13.457; normalized 0.467622. 20.0 maximum points × 0.467622 = <strong>9.3524 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 46.8793. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 5,281,162.567. <strong>Age-adjusted family download proxy:</strong> 176,414.182.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 273.73 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF">soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF</a></td>
<td>Generative</td>
<td>35B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; tool use</p><p>Architecture: MoE; 3B active parameters per token (publisher-reported); Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 117</li><li><strong>Downloads (30d):</strong> 126,869</li></ul></details></td>
<td><details>
<summary><strong>46.6</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 49.700; normalized 0.448976. 35.0 maximum points × 0.448976 = <strong>15.7142 points</strong>. Cohort maximum input: 6,273.000.</li>
<li><strong>Family download activity:</strong> input 22,362.273; normalized 0.658758. 20.0 maximum points × 0.658758 = <strong>13.1752 points</strong>. Cohort maximum input: 4,005,274.348.</li>
<li><strong>Family likes:</strong> input 117.000; normalized 0.456027. 10.0 maximum points × 0.456027 = <strong>4.5603 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.877; normalized 0.877146. 15.0 maximum points × 0.877146 = <strong>13.1572 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 0.000; normalized 0.000000. 20.0 maximum points × 0.000000 = <strong>0.0000 points</strong>. Cohort maximum input: 301.565.</li>
</ul>
<p><strong>Total:</strong> 46.6068. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 126,869.000. <strong>Age-adjusted family download proxy:</strong> 22,362.273.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 5.67 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
</tbody>
</table>

[Model Ranking: formula and worked Qwen examples](https://github.com/torch-spyre/hf-adapters/wiki/Model-Ranking)

<details>
<summary>Ranking and interpretation</summary>

- Model names link to Hugging Face. Sizes are rounded total parameters in billions (B) or trillions (T); active counts and quantization/counting caveats are in Info. Use horizontal scrolling to view all columns.
- Click a Score to inspect its normalized inputs and weighted contributions. Info starts with the model's purpose, followed by notes and raw repository likes and 30-day downloads. These base counters do not directly determine the ranking. Info is also expandable and closed by default.
- Default priority: general-purpose generative models, then coding/agentic models, then other models (including embeddings), then medical, audio, video, graphics and specialized vision models. General assistants are not demoted merely for supporting multimodal inputs.
- Popularity score uses momentum (35%), download adoption (20%), likes (10%), recency (15%), and recent derivative adoption across external publishers (20%). Scores are relative to this candidate cohort, not an absolute quality measurement. Popularity rank preserves the ordering before purpose preferences.
- Downloads are Hugging Face's rolling 30-day request counters, not unique users. Likes are cumulative. Repo creation dates approximate availability, not verified release dates.
- Fine-tunes, adapters, quantizations and merges strengthen their explicitly declared base lineage. Derived-model counts are observed lower bounds; a `+` means a scan was capped or incomplete. External publishers are a diversity proxy, not verified independent people.
- Purpose, size, architecture and modality labels are inferred from publisher cards, config.json and Hub metadata. Unknown information stays unknown. Quantized tensor counts can differ from logical parameter counts.

</details>

<details>
<summary>Refresh</summary>

The Model Radar workflow is scheduled for Mondays at **06:00 UTC**. It must be merged into the default branch before scheduled or manual Actions runs are available.

[Script and usage](https://github.com/torch-spyre/hf-adapters/tree/main/utils/hot_models) · [Workflow](https://github.com/torch-spyre/hf-adapters/actions/workflows/model-radar.yml) · [Hugging Face download-counter semantics](https://huggingface.co/docs/hub/models-download-stats)

</details>

<details>
<summary>Coverage warnings (17)</summary>

- Incomplete lineage for LibraxisAI/Qwen3.5-VL-122B-A10B-mlx-crk-mxfp4: at least one base could not be fetched
- Incomplete lineage for LibraxisAI/Qwen3.5-VL-122B-A10B-mlx-crk-nvfp4: at least one base could not be fetched
- Incomplete lineage for eulogik/prajna: at least one base could not be fetched
- Incomplete lineage for foobarbif/Qwen4-35B-A3B-16GB-GGUF: at least one base could not be fetched
- Incomplete lineage for vxltxrllc/voxtral-mini-3b-text-llama: at least one base could not be fetched
- Model profile config for Lightricks/LTX-2.5 unavailable: HTTP 403
- Model profile config for google/magenta-realtime-3 unavailable: HTTP 404
- Model profile config for google/medgemma-2-26B-A4B-it unavailable: HTTP 403
- Model profile config for google/medgemma-2-E4B-it unavailable: HTTP 403
- Model profile config for ideogram-ai/Ideogram-4.6-dev unavailable: HTTP 403
- Model profile config for ideogram-ai/Ideogram-4.6-dev-Comfy unavailable: HTTP 403
- Model profile config for openbmb/MiniCPM5-15B-A2.5B-GGUF unavailable: HTTP 404
- Model profile config for soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF unavailable: HTTP 404
- Unresolved ancestor dealignai/Qwen3.5-VL-122B-A10B-8bit-MLX-CRACK: HTTP 404
- Unresolved ancestor google/gemma-4: HTTP 404
- Unresolved ancestor incoai/Qwen4-35B-A3B-DFlash-2: HTTP 404
- Unresolved ancestor mistralai/Voxtral-Mini-3B: HTTP 404

</details>
