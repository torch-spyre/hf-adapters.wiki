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
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; coding, tool use</p><p>Architecture: MoE; 3B active parameters per token (publisher-reported); Multimodal; Stored tensors: 56.823B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 7,713</li><li><strong>Downloads (30d):</strong> 214,555</li></ul></details></td>
<td><details>
<summary><strong>96.7</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 6,274.000; normalized 1.000000. 35.0 maximum points × 1.000000 = <strong>35.0000 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 4,003,530.972; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 13,003.792; normalized 0.905525. 10.0 maximum points × 0.905525 = <strong>9.0553 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.843; normalized 0.843102. 15.0 maximum points × 0.843102 = <strong>12.6465 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 299.671; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 96.7018. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 24,510,302.000. <strong>Age-adjusted family download proxy:</strong> 4,003,530.972.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 7.39 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 303.000; normalized 0.653798. 35.0 maximum points × 0.653798 = <strong>22.8829 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 578,231.419; normalized 0.872723. 20.0 maximum points × 0.872723 = <strong>17.4545 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 6,799.250; normalized 0.843549. 10.0 maximum points × 0.843549 = <strong>8.4355 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.581; normalized 0.581251. 15.0 maximum points × 0.581251 = <strong>8.7188 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 266.635; normalized 0.979602. 20.0 maximum points × 0.979602 = <strong>19.5920 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 77.0837. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 10,133,214.400. <strong>Age-adjusted family download proxy:</strong> 578,231.419.</p>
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
<li><strong>Trending momentum:</strong> input 134.100; normalized 0.561051. 35.0 maximum points × 0.561051 = <strong>19.6368 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 1,032,113.521; normalized 0.910834. 20.0 maximum points × 0.910834 = <strong>18.2167 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 34,939.775; normalized 1.000000. 10.0 maximum points × 1.000000 = <strong>10.0000 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.053; normalized 0.052980. 15.0 maximum points × 0.052980 = <strong>0.7947 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 187.849; normalized 0.918496. 20.0 maximum points × 0.918496 = <strong>18.3699 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 67.0181. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 28,030,538.600. <strong>Age-adjusted family download proxy:</strong> 1,032,113.521.</p>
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
<li><strong>Trending momentum:</strong> input 572.000; normalized 0.726286. 35.0 maximum points × 0.726286 = <strong>25.4200 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 11,269.053; normalized 0.613701. 20.0 maximum points × 0.613701 = <strong>12.2740 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 1,223.750; normalized 0.679688. 10.0 maximum points × 0.679688 = <strong>6.7969 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.602; normalized 0.601971. 15.0 maximum points × 0.601971 = <strong>9.0296 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 44.733; normalized 0.669964. 20.0 maximum points × 0.669964 = <strong>13.3993 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 66.9198. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 89,484.200. <strong>Age-adjusted family download proxy:</strong> 11,269.053.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 21.97 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 112.000; normalized 0.540623. 35.0 maximum points × 0.540623 = <strong>18.9218 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 109,296.464; normalized 0.763143. 20.0 maximum points × 0.763143 = <strong>15.2629 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 7,082.525; normalized 0.847451. 10.0 maximum points × 0.847451 = <strong>8.4745 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.285; normalized 0.284597. 15.0 maximum points × 0.284597 = <strong>4.2690 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 76.945; normalized 0.763406. 20.0 maximum points × 0.763406 = <strong>15.2681 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 62.1963. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 3,212,359.100. <strong>Age-adjusted family download proxy:</strong> 109,296.464.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 54.39 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.8-Flash-Next">Qwen/Qwen3.8-Flash-Next</a></td>
<td>Generative</td>
<td>125B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; tool use</p><p>Architecture: MoE; 6B active parameters per token (publisher-reported); Multimodal; Stored tensors: 180.000B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 7,248</li><li><strong>Downloads (30d):</strong> 578,180</li></ul></details></td>
<td><details>
<summary><strong>61.9</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 84.000; normalized 0.508061. 35.0 maximum points × 0.508061 = <strong>17.7821 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 755,107.847; normalized 0.890278. 20.0 maximum points × 0.890278 = <strong>17.8056 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 10,977.525; normalized 0.889335. 10.0 maximum points × 0.889335 = <strong>8.8933 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.082; normalized 0.082182. 15.0 maximum points × 0.082182 = <strong>1.2327 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 98.878; normalized 0.806859. 20.0 maximum points × 0.806859 = <strong>16.1372 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 61.8509. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 22,308,448.150. <strong>Age-adjusted family download proxy:</strong> 755,107.847.</p>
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
<li><strong>Trending momentum:</strong> input 80.000; normalized 0.502548. 35.0 maximum points × 0.502548 = <strong>17.5892 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 16,056.552; normalized 0.636988. 20.0 maximum points × 0.636988 = <strong>12.7398 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 480.500; normalized 0.590447. 10.0 maximum points × 0.590447 = <strong>5.9045 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.825; normalized 0.825235. 15.0 maximum points × 0.825235 = <strong>12.3785 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 18.355; normalized 0.519267. 20.0 maximum points × 0.519267 = <strong>10.3853 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 58.9973. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 121,409.150. <strong>Age-adjusted family download proxy:</strong> 16,056.552.</p>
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
<li><strong>Trending momentum:</strong> input 282.000; normalized 0.645612. 35.0 maximum points × 0.645612 = <strong>22.5964 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 1,652.295; normalized 0.487448. 20.0 maximum points × 0.487448 = <strong>9.7490 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 521.000; normalized 0.598167. 10.0 maximum points × 0.598167 = <strong>5.9817 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.868; normalized 0.868253. 15.0 maximum points × 0.868253 = <strong>13.0238 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 7.274; normalized 0.370330. 20.0 maximum points × 0.370330 = <strong>7.4066 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 58.7575. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 8,252.050. <strong>Age-adjusted family download proxy:</strong> 1,652.295.</p>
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
<li><strong>Trending momentum:</strong> input 215.100; normalized 0.614769. 35.0 maximum points × 0.614769 = <strong>21.5169 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 270,459.779; normalized 0.822742. 20.0 maximum points × 0.822742 = <strong>16.4548 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 4,365.136; normalized 0.801195. 10.0 maximum points × 0.801195 = <strong>8.0120 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001324. 15.0 maximum points × 0.001324 = <strong>0.0199 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 35.488; normalized 0.630385. 20.0 maximum points × 0.630385 = <strong>12.6077 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 58.6113. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 8,027,580.892. <strong>Age-adjusted family download proxy:</strong> 270,459.779.</p>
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
<summary><strong>55.7</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 28.800; normalized 0.388195. 35.0 maximum points × 0.388195 = <strong>13.5868 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 635,189.658; normalized 0.878903. 20.0 maximum points × 0.878903 = <strong>17.5781 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 1,480.000; normalized 0.697848. 10.0 maximum points × 0.697848 = <strong>6.9785 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000012. 15.0 maximum points × 0.000012 = <strong>0.0002 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 147.383; normalized 0.876233. 20.0 maximum points × 0.876233 = <strong>17.5247 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 55.6682. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 18,898,542.625. <strong>Age-adjusted family download proxy:</strong> 635,189.658.</p>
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
<li><strong>Trending momentum:</strong> input 88.000; normalized 0.513320. 35.0 maximum points × 0.513320 = <strong>17.9662 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 9,173.635; normalized 0.600170. 20.0 maximum points × 0.600170 = <strong>12.0034 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 2,193.250; normalized 0.735426. 10.0 maximum points × 0.735426 = <strong>7.3543 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.413; normalized 0.412505. 15.0 maximum points × 0.412505 = <strong>6.1876 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 23.910; normalized 0.563489. 20.0 maximum points × 0.563489 = <strong>11.2698 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 54.7812. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 221,361.350. <strong>Age-adjusted family download proxy:</strong> 9,173.635.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 38.33 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 66.150; normalized 0.481104. 35.0 maximum points × 0.481104 = <strong>16.8386 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 137,839.845; normalized 0.778405. 20.0 maximum points × 0.778405 = <strong>15.5681 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 809.792; normalized 0.640259. 10.0 maximum points × 0.640259 = <strong>6.4026 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001351. 15.0 maximum points × 0.001351 = <strong>0.0203 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 59.329; normalized 0.718506. 20.0 maximum points × 0.718506 = <strong>14.3701 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 53.1997. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,021,925.258. <strong>Age-adjusted family download proxy:</strong> 137,839.845.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 285.95 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 171.900; normalized 0.589263. 35.0 maximum points × 0.589263 = <strong>20.6242 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 158,439.599; normalized 0.787567. 20.0 maximum points × 0.787567 = <strong>15.7513 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 1,949.500; normalized 0.724170. 10.0 maximum points × 0.724170 = <strong>7.2417 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001457. 15.0 maximum points × 0.001457 = <strong>0.0219 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 14.159; normalized 0.476440. 20.0 maximum points × 0.476440 = <strong>9.5288 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 53.1679. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,746,326.200. <strong>Age-adjusted family download proxy:</strong> 158,439.599.</p>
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
<li><strong>Trending momentum:</strong> input 27.900; normalized 0.384688. 35.0 maximum points × 0.384688 = <strong>13.4641 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 225,700.905; normalized 0.810842. 20.0 maximum points × 0.810842 = <strong>16.2168 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 4,285.000; normalized 0.799425. 10.0 maximum points × 0.799425 = <strong>7.9942 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.084; normalized 0.083966. 15.0 maximum points × 0.083966 = <strong>1.2595 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 32.352; normalized 0.614635. 20.0 maximum points × 0.614635 = <strong>12.2927 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 51.2274. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 6,745,305.100. <strong>Age-adjusted family download proxy:</strong> 225,700.905.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 107.22 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 48.600; normalized 0.446460. 35.0 maximum points × 0.446460 = <strong>15.6261 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 82,707.538; normalized 0.744808. 20.0 maximum points × 0.744808 = <strong>14.8962 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 573.750; normalized 0.607369. 10.0 maximum points × 0.607369 = <strong>6.0737 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001397. 15.0 maximum points × 0.001397 = <strong>0.0210 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 48.218; normalized 0.682834. 20.0 maximum points × 0.682834 = <strong>13.6567 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 50.2736. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 2,445,832.350. <strong>Age-adjusted family download proxy:</strong> 82,707.538.</p>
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
<li><strong>Trending momentum:</strong> input 126.000; normalized 0.553980. 35.0 maximum points × 0.553980 = <strong>19.3893 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 7,850.277; normalized 0.589924. 20.0 maximum points × 0.589924 = <strong>11.7985 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 357.250; normalized 0.562183. 10.0 maximum points × 0.562183 = <strong>5.6218 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.602; normalized 0.602070. 15.0 maximum points × 0.602070 = <strong>9.0310 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 1.474; normalized 0.158757. 20.0 maximum points × 0.158757 = <strong>3.1751 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 49.0158. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 169,212.850. <strong>Age-adjusted family download proxy:</strong> 7,850.277.</p>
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
<summary><strong>47.0</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 34.200; normalized 0.407241. 35.0 maximum points × 0.407241 = <strong>14.2534 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 7,821.468; normalized 0.589682. 20.0 maximum points × 0.589682 = <strong>11.7936 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 629.375; normalized 0.616199. 10.0 maximum points × 0.616199 = <strong>6.1620 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.303; normalized 0.303029. 15.0 maximum points × 0.303029 = <strong>4.5454 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 17.677; normalized 0.513021. 20.0 maximum points × 0.513021 = <strong>10.2604 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 47.0149. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 222,985.150. <strong>Age-adjusted family download proxy:</strong> 7,821.468.</p>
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
<li><strong>Trending momentum:</strong> input 34.650; normalized 0.408693. 35.0 maximum points × 0.408693 = <strong>14.3043 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 176,413.950; normalized 0.794635. 20.0 maximum points × 0.794635 = <strong>15.8927 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 2,079.000; normalized 0.730315. 10.0 maximum points × 0.730315 = <strong>7.3031 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.002; normalized 0.001792. 15.0 maximum points × 0.001792 = <strong>0.0269 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 13.457; normalized 0.468132. 20.0 maximum points × 0.468132 = <strong>9.3626 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 46.8896. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 5,281,162.567. <strong>Age-adjusted family download proxy:</strong> 176,413.950.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 273.74 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/unsloth/Qwen4-35B-A3B">unsloth/Qwen4-35B-A3B</a></td>
<td>Generative</td>
<td>35B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; coding, tool use</p><p>Architecture: MoE; 3B active parameters per token (publisher-reported); Multimodal; Stored tensors: 56.823B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 38</li><li><strong>Downloads (30d):</strong> 8,983</li></ul></details></td>
<td><details>
<summary><strong>46.9</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 36.000; normalized 0.412944. 35.0 maximum points × 0.412944 = <strong>14.4530 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 4,233.850; normalized 0.549318. 20.0 maximum points × 0.549318 = <strong>10.9864 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 39.000; normalized 0.352618. 10.0 maximum points × 0.352618 = <strong>3.5262 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.852; normalized 0.851551. 15.0 maximum points × 0.851551 = <strong>12.7733 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 3.343; normalized 0.257364. 20.0 maximum points × 0.257364 = <strong>5.1473 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 46.8861. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 19,582.300. <strong>Age-adjusted family download proxy:</strong> 4,233.850.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 6.96 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 49.700; normalized 0.448968. 35.0 maximum points × 0.448968 = <strong>15.7139 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 22,352.521; normalized 0.658748. 20.0 maximum points × 0.658748 = <strong>13.1750 points</strong>. Cohort maximum input: 4,003,530.972.</li>
<li><strong>Family likes:</strong> input 117.000; normalized 0.456027. 10.0 maximum points × 0.456027 = <strong>4.5603 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.877; normalized 0.877095. 15.0 maximum points × 0.877095 = <strong>13.1564 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 0.000; normalized 0.000000. 20.0 maximum points × 0.000000 = <strong>0.0000 points</strong>. Cohort maximum input: 299.671.</li>
</ul>
<p><strong>Total:</strong> 46.6055. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 126,869.000. <strong>Age-adjusted family download proxy:</strong> 22,352.521.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 5.68 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<summary>Coverage warnings (15)</summary>

- Incomplete lineage for LibraxisAI/Qwen3.5-VL-122B-A10B-mlx-crk-mxfp4: at least one base could not be fetched
- Incomplete lineage for LibraxisAI/Qwen3.5-VL-122B-A10B-mlx-crk-nvfp4: at least one base could not be fetched
- Incomplete lineage for eulogik/prajna: at least one base could not be fetched
- Incomplete lineage for foobarbif/Qwen4-35B-A3B-16GB-GGUF: at least one base could not be fetched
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

</details>
