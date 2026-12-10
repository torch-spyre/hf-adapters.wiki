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
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; coding, tool use</p><p>Architecture: MoE; 3B active parameters per token (publisher-reported); Multimodal; Stored tensors: 56.823B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 7,706</li><li><strong>Downloads (30d):</strong> 214,555</li></ul></details></td>
<td><details>
<summary><strong>96.7</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 6,269.000; normalized 1.000000. 35.0 maximum points × 1.000000 = <strong>35.0000 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 4,012,855.452; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 12,990.292; normalized 0.905428. 10.0 maximum points × 0.905428 = <strong>9.0543 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.843; normalized 0.843368. 15.0 maximum points × 0.843368 = <strong>12.6505 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 301.303; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 96.7048. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 24,510,346.450. <strong>Age-adjusted family download proxy:</strong> 4,012,855.452.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 7.37 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/thinkingmachines/Inkling-2-Mini">thinkingmachines/Inkling-2-Mini</a></td>
<td>Generative</td>
<td>26B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 3.4B active parameters per token (publisher-reported); Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 4,129</li><li><strong>Downloads (30d):</strong> 416,616</li></ul></details></td>
<td><details>
<summary><strong>77.1</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 302.000; normalized 0.653481. 35.0 maximum points × 0.653481 = <strong>22.8718 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 578,728.848; normalized 0.872646. 20.0 maximum points × 0.872646 = <strong>17.4529 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 6,798.000; normalized 0.843533. 10.0 maximum points × 0.843533 = <strong>8.4353 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.581; normalized 0.581434. 15.0 maximum points × 0.581434 = <strong>8.7215 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 267.661; normalized 0.979343. 20.0 maximum points × 0.979343 = <strong>19.5869 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 77.0685. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 10,133,310.150. <strong>Age-adjusted family download proxy:</strong> 578,728.848.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 23.47 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 135.000; normalized 0.561862. 35.0 maximum points × 0.561862 = <strong>19.6652 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 1,032,271.092; normalized 0.910704. 20.0 maximum points × 0.910704 = <strong>18.2141 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 34,939.025; normalized 1.000000. 10.0 maximum points × 1.000000 = <strong>10.0000 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.053; normalized 0.052996. 15.0 maximum points × 0.052996 = <strong>0.7949 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 187.879; normalized 0.917652. 20.0 maximum points × 0.917652 = <strong>18.3530 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 67.0272. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 28,030,538.600. <strong>Age-adjusted family download proxy:</strong> 1,032,271.092.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 127.14 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 572.000; normalized 0.726352. 35.0 maximum points × 0.726352 = <strong>25.4223 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 11,294.109; normalized 0.613753. 20.0 maximum points × 0.613753 = <strong>12.2751 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 1,223.750; normalized 0.679689. 10.0 maximum points × 0.679689 = <strong>6.7969 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.602; normalized 0.602160. 15.0 maximum points × 0.602160 = <strong>9.0324 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 44.740; normalized 0.669356. 20.0 maximum points × 0.669356 = <strong>13.3871 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 66.9138. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 89,484.200. <strong>Age-adjusted family download proxy:</strong> 11,294.109.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 21.95 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017">deepseek-ai/DeepSeek-V4.1-Flash-1017</a></td>
<td>Generative</td>
<td>763B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 5,658</li><li><strong>Downloads (30d):</strong> 527,811</li></ul></details></td>
<td><details>
<summary><strong>62.1</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 111.000; normalized 0.539656. 35.0 maximum points × 0.539656 = <strong>18.8880 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 109,305.900; normalized 0.763032. 20.0 maximum points × 0.763032 = <strong>15.2606 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 7,081.525; normalized 0.847439. 10.0 maximum points × 0.847439 = <strong>8.4744 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.285; normalized 0.284687. 15.0 maximum points × 0.284687 = <strong>4.2703 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 76.958; normalized 0.762710. 20.0 maximum points × 0.762710 = <strong>15.2542 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 62.1475. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 3,212,359.100. <strong>Age-adjusted family download proxy:</strong> 109,305.900.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 54.38 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 84.000; normalized 0.508107. 35.0 maximum points × 0.508107 = <strong>17.7838 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 755,138.672; normalized 0.890144. 20.0 maximum points × 0.890144 = <strong>17.8029 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 10,976.525; normalized 0.889328. 10.0 maximum points × 0.889328 = <strong>8.8933 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.082; normalized 0.082208. 15.0 maximum points × 0.082208 = <strong>1.2331 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 98.893; normalized 0.806121. 20.0 maximum points × 0.806121 = <strong>16.1224 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 61.8355. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 22,308,448.150. <strong>Age-adjusted family download proxy:</strong> 755,138.672.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 108.14 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 81.000; normalized 0.503998. 35.0 maximum points × 0.503998 = <strong>17.6399 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 16,086.333; normalized 0.637013. 20.0 maximum points × 0.637013 = <strong>12.7403 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 480.500; normalized 0.590448. 10.0 maximum points × 0.590448 = <strong>5.9045 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.825; normalized 0.825495. 15.0 maximum points × 0.825495 = <strong>12.3824 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 18.358; normalized 0.518801. 20.0 maximum points × 0.518801 = <strong>10.3760 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 59.0431. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 121,409.150. <strong>Age-adjusted family download proxy:</strong> 16,086.333.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 8.30 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 282.000; normalized 0.645671. 35.0 maximum points × 0.645671 = <strong>22.5985 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 1,656.745; normalized 0.487551. 20.0 maximum points × 0.487551 = <strong>9.7510 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 521.000; normalized 0.598168. 10.0 maximum points × 0.598168 = <strong>5.9817 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.869; normalized 0.868527. 15.0 maximum points × 0.868527 = <strong>13.0279 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 7.275; normalized 0.370004. 20.0 maximum points × 0.370004 = <strong>7.4001 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 58.7592. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 8,252.050. <strong>Age-adjusted family download proxy:</strong> 1,656.745.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 6.10 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 215.100; normalized 0.614825. 35.0 maximum points × 0.614825 = <strong>21.5189 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 270,472.840; normalized 0.822619. 20.0 maximum points × 0.822619 = <strong>16.4524 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 4,364.886; normalized 0.801192. 10.0 maximum points × 0.801192 = <strong>8.0119 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001325. 15.0 maximum points × 0.001325 = <strong>0.0199 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 35.494; normalized 0.629815. 20.0 maximum points × 0.629815 = <strong>12.5963 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 58.5993. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 8,027,580.892. <strong>Age-adjusted family download proxy:</strong> 270,472.840.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 286.81 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507">Qwen/Qwen3-4B-Instruct-2507</a></td>
<td>Generative</td>
<td>4B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding</p><p>Architecture: Dense; Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 1,074</li><li><strong>Downloads (30d):</strong> 17,057,274</li></ul></details></td>
<td><details>
<summary><strong>55.6</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 28.350; normalized 0.386491. 35.0 maximum points × 0.386491 = <strong>13.5272 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 635,209.285; normalized 0.878770. 20.0 maximum points × 0.878770 = <strong>17.5754 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 1,478.875; normalized 0.697777. 10.0 maximum points × 0.697777 = <strong>6.9778 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000012. 15.0 maximum points × 0.000012 = <strong>0.0002 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 147.387; normalized 0.875407. 20.0 maximum points × 0.875407 = <strong>17.5081 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 55.5886. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 18,898,542.625. <strong>Age-adjusted family download proxy:</strong> 635,209.285.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 492.03 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 88.000; normalized 0.513367. 35.0 maximum points × 0.513367 = <strong>17.9678 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 9,179.562; normalized 0.600121. 20.0 maximum points × 0.600121 = <strong>12.0024 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 2,193.250; normalized 0.735428. 10.0 maximum points × 0.735428 = <strong>7.3543 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.413; normalized 0.412635. 15.0 maximum points × 0.412635 = <strong>6.1895 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 23.914; normalized 0.562981. 20.0 maximum points × 0.562981 = <strong>11.2596 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 54.7737. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 221,361.350. <strong>Age-adjusted family download proxy:</strong> 9,179.562.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 38.31 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 66.150; normalized 0.481148. 35.0 maximum points × 0.481148 = <strong>16.8402 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 137,851.142; normalized 0.778292. 20.0 maximum points × 0.778292 = <strong>15.5658 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 809.792; normalized 0.640260. 10.0 maximum points × 0.640260 = <strong>6.4026 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001352. 15.0 maximum points × 0.001352 = <strong>0.0203 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 60.386; normalized 0.720868. 20.0 maximum points × 0.720868 = <strong>14.4174 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 53.2462. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,021,925.258. <strong>Age-adjusted family download proxy:</strong> 137,851.142.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 285.93 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 172.800; normalized 0.589911. 35.0 maximum points × 0.589911 = <strong>20.6469 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 158,440.339; normalized 0.787447. 20.0 maximum points × 0.787447 = <strong>15.7489 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 1,949.250; normalized 0.724159. 10.0 maximum points × 0.724159 = <strong>7.2416 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001458. 15.0 maximum points × 0.001458 = <strong>0.0219 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 14.161; normalized 0.476014. 20.0 maximum points × 0.476014 = <strong>9.5203 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 53.1796. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,746,326.200. <strong>Age-adjusted family download proxy:</strong> 158,440.339.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 282.66 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 27.900; normalized 0.384723. 35.0 maximum points × 0.384723 = <strong>13.4653 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 225,703.685; normalized 0.810718. 20.0 maximum points × 0.810718 = <strong>16.2144 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 4,285.000; normalized 0.799426. 10.0 maximum points × 0.799426 = <strong>7.9943 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.084; normalized 0.083992. 15.0 maximum points × 0.083992 = <strong>1.2599 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 32.357; normalized 0.614079. 20.0 maximum points × 0.614079 = <strong>12.2816 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 51.2154. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 6,745,305.100. <strong>Age-adjusted family download proxy:</strong> 225,703.685.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 107.21 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 22.500; normalized 0.361067. 35.0 maximum points × 0.361067 = <strong>12.6373 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 813,782.550; normalized 0.895063. 20.0 maximum points × 0.895063 = <strong>17.9013 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 1,907.058; normalized 0.722069. 10.0 maximum points × 0.722069 = <strong>7.2207 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000001. 15.0 maximum points × 0.000001 = <strong>0.0000 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 38.563; normalized 0.643954. 20.0 maximum points × 0.643954 = <strong>12.8791 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 50.6384. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 23,903,481.634. <strong>Age-adjusted family download proxy:</strong> 813,782.550.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 592.34 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 48.600; normalized 0.446500. 35.0 maximum points × 0.446500 = <strong>15.6275 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 82,711.892; normalized 0.744697. 20.0 maximum points × 0.744697 = <strong>14.8939 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 573.750; normalized 0.607370. 10.0 maximum points × 0.607370 = <strong>6.0737 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001397. 15.0 maximum points × 0.001397 = <strong>0.0210 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 48.143; normalized 0.681919. 20.0 maximum points × 0.681919 = <strong>13.6384 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 50.2545. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 2,445,832.350. <strong>Age-adjusted family download proxy:</strong> 82,711.892.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 284.49 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 126.000; normalized 0.554031. 35.0 maximum points × 0.554031 = <strong>19.3911 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 7,855.452; normalized 0.589877. 20.0 maximum points × 0.589877 = <strong>11.7975 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 357.250; normalized 0.562185. 10.0 maximum points × 0.562185 = <strong>5.6218 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.602; normalized 0.602259. 15.0 maximum points × 0.602259 = <strong>9.0339 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 1.474; normalized 0.158623. 20.0 maximum points × 0.158623 = <strong>3.1725 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 49.0168. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 169,212.850. <strong>Age-adjusted family download proxy:</strong> 7,855.452.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 21.95 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/google/gemma-4-31B">google/gemma-4-31B</a></td>
<td>Generative</td>
<td>31B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 625</li><li><strong>Downloads (30d):</strong> 39,871</li></ul></details></td>
<td><details>
<summary><strong>47.4</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 34.650; normalized 0.408731. 35.0 maximum points × 0.408731 = <strong>14.3056 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 177,133.792; normalized 0.794782. 20.0 maximum points × 0.794782 = <strong>15.8956 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 2,209.750; normalized 0.736144. 10.0 maximum points × 0.736144 = <strong>7.3614 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.002; normalized 0.001792. 15.0 maximum points × 0.001792 = <strong>0.0269 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 15.563; normalized 0.491497. 20.0 maximum points × 0.491497 = <strong>9.8299 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 47.4195. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 5,302,199.817. <strong>Age-adjusted family download proxy:</strong> 177,133.792.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 273.72 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 34.200; normalized 0.407278. 35.0 maximum points × 0.407278 = <strong>14.2547 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 7,847.681; normalized 0.589812. 20.0 maximum points × 0.589812 = <strong>11.7962 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 629.375; normalized 0.616201. 10.0 maximum points × 0.616201 = <strong>6.1620 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.303; normalized 0.303125. 15.0 maximum points × 0.303125 = <strong>4.5469 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 18.744; normalized 0.522257. 20.0 maximum points × 0.522257 = <strong>10.4451 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 47.2050. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 223,015.150. <strong>Age-adjusted family download proxy:</strong> 7,847.681.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 51.66 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<li><strong>Trending momentum:</strong> input 49.700; normalized 0.449009. 35.0 maximum points × 0.449009 = <strong>15.7153 points</strong>. Cohort maximum input: 6,269.000.</li>
<li><strong>Family download activity:</strong> input 22,406.349; normalized 0.658805. 20.0 maximum points × 0.658805 = <strong>13.1761 points</strong>. Cohort maximum input: 4,012,855.452.</li>
<li><strong>Family likes:</strong> input 117.000; normalized 0.456028. 10.0 maximum points × 0.456028 = <strong>4.5603 points</strong>. Cohort maximum input: 34,939.025.</li>
<li><strong>Recency:</strong> input 0.877; normalized 0.877372. 15.0 maximum points × 0.877372 = <strong>13.1606 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 0.000; normalized 0.000000. 20.0 maximum points × 0.000000 = <strong>0.0000 points</strong>. Cohort maximum input: 301.303.</li>
</ul>
<p><strong>Total:</strong> 46.6123. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 126,869.000. <strong>Age-adjusted family download proxy:</strong> 22,406.349.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 5.66 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<summary>Coverage warnings (25)</summary>

- Incomplete lineage for Cyclone-Labs/Glittering-Inferno-31B: at least one base could not be fetched
- Incomplete lineage for GYyxjsj/Ternary-Bonsai-2-9B-NInfer-v3: at least one base could not be fetched
- Incomplete lineage for LibraxisAI/Qwen3.5-VL-122B-A10B-mlx-crk-mxfp4: at least one base could not be fetched
- Incomplete lineage for LibraxisAI/Qwen3.5-VL-122B-A10B-mlx-crk-nvfp4: at least one base could not be fetched
- Incomplete lineage for bharatgenai/Param-1-2.9B-Instruct: at least one base could not be fetched
- Incomplete lineage for eulogik/prajna: at least one base could not be fetched
- Incomplete lineage for foobarbif/Qwen4-35B-A3B-16GB-GGUF: at least one base could not be fetched
- Incomplete lineage for loetmacht/Qwen3.8-Flash-Next-abliterated-SC117-Basalt-UD-IQ2\_XS: at least one base could not be fetched
- Incomplete lineage for vxltxrllc/voxtral-mini-3b-text-llama: at least one base could not be fetched
- Model profile config for Lightricks/LTX-2.5 unavailable: HTTP 403
- Model profile config for google/magenta-realtime-3 unavailable: HTTP 404
- Model profile config for google/medgemma-2-26B-A4B-it unavailable: HTTP 403
- Model profile config for google/medgemma-2-E4B-it unavailable: HTTP 403
- Model profile config for ideogram-ai/Ideogram-4.6-dev unavailable: HTTP 403
- Model profile config for ideogram-ai/Ideogram-4.6-dev-Comfy unavailable: HTTP 403
- Model profile config for openbmb/MiniCPM5-15B-A2.5B-GGUF unavailable: HTTP 404
- Model profile config for soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF unavailable: HTTP 404
- Unresolved ancestor Cyclone-Labs/Ashen-Arcanum-31B: HTTP 404
- Unresolved ancestor SC117/Qwen3.8-Flash-Next-abliterated-GGUF: HTTP 404
- Unresolved ancestor bharatgenai/Param-1: HTTP 404
- Unresolved ancestor dealignai/Qwen3.5-VL-122B-A10B-8bit-MLX-CRACK: HTTP 404
- Unresolved ancestor google/gemma-4: HTTP 404
- Unresolved ancestor incoai/Qwen4-35B-A3B-DFlash-2: HTTP 404
- Unresolved ancestor mistralai/Voxtral-Mini-3B: HTTP 404
- Unresolved ancestor prism-ml/Ternary-Bonsai-2-9B: HTTP 404

</details>
