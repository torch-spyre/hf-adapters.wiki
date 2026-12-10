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
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; coding, tool use</p><p>Architecture: MoE; 3B active parameters per token (publisher-reported); Multimodal; Stored tensors: 56.823B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 7,679</li><li><strong>Downloads (30d):</strong> 185,717</li></ul></details></td>
<td><details>
<summary><strong>96.7</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 6,323.000; normalized 1.000000. 35.0 maximum points × 1.000000 = <strong>35.0000 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 3,340,004.279; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 12,962.917; normalized 0.905216. 10.0 maximum points × 0.905216 = <strong>9.0522 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.844; normalized 0.844293. 15.0 maximum points × 0.844293 = <strong>12.6644 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 278.155; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 96.7165. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 20,817,872.225. <strong>Age-adjusted family download proxy:</strong> 3,340,004.279.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 7.33 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/thinkingmachines/Inkling-2-Mini">thinkingmachines/Inkling-2-Mini</a></td>
<td>Generative</td>
<td>26B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 3.4B active parameters per token (publisher-reported); Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 4,209</li><li><strong>Downloads (30d):</strong> 399,778</li></ul></details></td>
<td><details>
<summary><strong>77.5</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 310.000; normalized 0.655818. 35.0 maximum points × 0.655818 = <strong>22.9536 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 542,666.179; normalized 0.879024. 20.0 maximum points × 0.879024 = <strong>17.5805 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 6,877.250; normalized 0.844631. 10.0 maximum points × 0.844631 = <strong>8.4463 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.582; normalized 0.582072. 15.0 maximum points × 0.582072 = <strong>8.7311 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 261.674; normalized 0.989194. 20.0 maximum points × 0.989194 = <strong>19.7839 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 77.4954. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 9,518,252.175. <strong>Age-adjusted family download proxy:</strong> 542,666.179.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 23.42 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.8-27B">Qwen/Qwen3.8-27B</a></td>
<td>Generative</td>
<td>27B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 21,299</li><li><strong>Downloads (30d):</strong> 4,257,099</li></ul></details></td>
<td><details>
<summary><strong>67.5</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 140.400; normalized 0.565760. 35.0 maximum points × 0.565760 = <strong>19.8016 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 980,185.616; normalized 0.918385. 20.0 maximum points × 0.918385 = <strong>18.3677 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 34,943.275; normalized 1.000000. 10.0 maximum points × 1.000000 = <strong>10.0000 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.053; normalized 0.053055. 15.0 maximum points × 0.053055 = <strong>0.7958 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 182.732; normalized 0.925727. 20.0 maximum points × 0.925727 = <strong>18.5145 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 67.4797. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 27,915,499.925. <strong>Age-adjusted family download proxy:</strong> 980,185.616.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 127.09 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B">openbmb/MiniCPM5-15B-A2.5B</a></td>
<td>Generative</td>
<td>15B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding, tool use</p><p>Architecture: MoE; 2.5B active parameters per token (publisher-reported); Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 1,193</li><li><strong>Downloads (30d):</strong> 28,078</li></ul></details></td>
<td><details>
<summary><strong>67.0</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 572.000; normalized 0.725641. 35.0 maximum points × 0.725641 = <strong>25.3974 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 9,952.771; normalized 0.612836. 20.0 maximum points × 0.612836 = <strong>12.2567 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 1,218.250; normalized 0.679251. 10.0 maximum points × 0.679251 = <strong>6.7925 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.603; normalized 0.602821. 15.0 maximum points × 0.602821 = <strong>9.0423 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 43.677; normalized 0.674649. 20.0 maximum points × 0.674649 = <strong>13.4930 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 66.9820. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 78,651.100. <strong>Age-adjusted family download proxy:</strong> 9,952.771.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 21.91 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017">deepseek-ai/DeepSeek-V4.1-Flash-1017</a></td>
<td>Generative</td>
<td>763B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 5,658</li><li><strong>Downloads (30d):</strong> 523,386</li></ul></details></td>
<td><details>
<summary><strong>62.6</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 113.000; normalized 0.541150. 35.0 maximum points × 0.541150 = <strong>18.9402 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 109,162.346; normalized 0.772267. 20.0 maximum points × 0.772267 = <strong>15.4453 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 7,082.025; normalized 0.847436. 10.0 maximum points × 0.847436 = <strong>8.4744 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.285; normalized 0.284999. 15.0 maximum points × 0.284999 = <strong>4.2750 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 77.235; normalized 0.774128. 20.0 maximum points × 0.774128 = <strong>15.4826 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 62.6175. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 3,229,057.150. <strong>Age-adjusted family download proxy:</strong> 109,162.346.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 54.33 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.8-Flash-Next">Qwen/Qwen3.8-Flash-Next</a></td>
<td>Generative</td>
<td>125B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; tool use</p><p>Architecture: MoE; 6B active parameters per token (publisher-reported); Multimodal; Stored tensors: 180.000B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 7,247</li><li><strong>Downloads (30d):</strong> 600,706</li></ul></details></td>
<td><details>
<summary><strong>62.4</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 88.000; normalized 0.512864. 35.0 maximum points × 0.512864 = <strong>17.9502 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 744,966.132; normalized 0.900117. 20.0 maximum points × 0.900117 = <strong>18.0023 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 10,977.650; normalized 0.889327. 10.0 maximum points × 0.889327 = <strong>8.8933 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.082; normalized 0.082298. 15.0 maximum points × 0.082298 = <strong>1.2345 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 98.222; normalized 0.816325. 20.0 maximum points × 0.816325 = <strong>16.3265 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 62.4068. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 22,027,385.825. <strong>Age-adjusted family download proxy:</strong> 744,966.132.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 108.09 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/RecursiveSI/flint-v1.1">RecursiveSI/flint-v1.1</a></td>
<td>Generative</td>
<td>40B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding, tool use</p><p>Architecture: MoE; 2.5B active parameters per token (publisher-reported); Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 439</li><li><strong>Downloads (30d):</strong> 4,380</li></ul></details></td>
<td><details>
<summary><strong>59.3</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 82.000; normalized 0.504889. 35.0 maximum points × 0.504889 = <strong>17.6711 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 15,278.444; normalized 0.641366. 20.0 maximum points × 0.641366 = <strong>12.8273 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 480.500; normalized 0.590441. 10.0 maximum points × 0.590441 = <strong>5.9044 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.826; normalized 0.826401. 15.0 maximum points × 0.826401 = <strong>12.3960 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 18.368; normalized 0.526231. 20.0 maximum points × 0.526231 = <strong>10.5246 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 59.3235. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 115,472.300. <strong>Age-adjusted family download proxy:</strong> 15,278.444.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 8.25 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-9B-Base">Qwen/Qwen3.5-9B-Base</a></td>
<td>Generative</td>
<td>9B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 163</li><li><strong>Downloads (30d):</strong> 212,154</li></ul></details></td>
<td><details>
<summary><strong>59.0</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 221.400; normalized 0.617506. 35.0 maximum points × 0.617506 = <strong>21.6127 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 269,290.395; normalized 0.832378. 20.0 maximum points × 0.832378 = <strong>16.6476 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 4,364.136; normalized 0.801166. 10.0 maximum points × 0.801166 = <strong>8.0117 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001326. 15.0 maximum points × 0.001326 = <strong>0.0199 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 34.838; normalized 0.635503. 20.0 maximum points × 0.635503 = <strong>12.7101 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 59.0019. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 7,998,616.875. <strong>Age-adjusted family download proxy:</strong> 269,290.395.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 286.76 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/black-forest-labs/flung-8b">black-forest-labs/flung-8b</a></td>
<td>Generative</td>
<td>8B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation</p><p>Architecture: Dense; Single-modality inputs; Stored tensors: 9.032B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 516</li><li><strong>Downloads (30d):</strong> 3,656</li></ul></details></td>
<td><details>
<summary><strong>57.9</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 282.000; normalized 0.645039. 35.0 maximum points × 0.645039 = <strong>22.5764 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 1,471.101; normalized 0.485601. 20.0 maximum points × 0.485601 = <strong>9.7120 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 517.750; normalized 0.597564. 10.0 maximum points × 0.597564 = <strong>5.9756 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.869; normalized 0.869480. 15.0 maximum points × 0.869480 = <strong>13.0422 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 5.344; normalized 0.328038. 20.0 maximum points × 0.328038 = <strong>6.5608 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 57.8670. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 7,343.550. <strong>Age-adjusted family download proxy:</strong> 1,471.101.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 6.05 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507">Qwen/Qwen3-4B-Instruct-2507</a></td>
<td>Generative</td>
<td>4B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding</p><p>Architecture: Dense; Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 1,073</li><li><strong>Downloads (30d):</strong> 17,057,274</li></ul></details></td>
<td><details>
<summary><strong>55.9</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 28.350; normalized 0.386112. 35.0 maximum points × 0.386112 = <strong>13.5139 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 634,051.024; normalized 0.889385. 20.0 maximum points × 0.889385 = <strong>17.7877 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 1,471.375; normalized 0.697283. 10.0 maximum points × 0.697283 = <strong>6.9728 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000012. 15.0 maximum points × 0.000012 = <strong>0.0002 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 142.952; normalized 0.882402. 20.0 maximum points × 0.882402 = <strong>17.6480 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 55.9227. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 18,895,997.233. <strong>Age-adjusted family download proxy:</strong> 634,051.024.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 491.98 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">moonshotai/Kimi-K3.1-Pro</a></td>
<td>Generative</td>
<td>2.8T</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 2800B active parameters per token (publisher-reported); Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 2,003</li><li><strong>Downloads (30d):</strong> 147,459</li></ul></details></td>
<td><details>
<summary><strong>55.1</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 90.000; normalized 0.515403. 35.0 maximum points × 0.515403 = <strong>18.0391 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 8,944.428; normalized 0.605726. 20.0 maximum points × 0.605726 = <strong>12.1145 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 2,193.000; normalized 0.735408. 10.0 maximum points × 0.735408 = <strong>7.3541 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.413; normalized 0.413088. 15.0 maximum points × 0.413088 = <strong>6.1963 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 23.927; normalized 0.571038. 20.0 maximum points × 0.571038 = <strong>11.4208 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 55.1248. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 217,033.450. <strong>Age-adjusted family download proxy:</strong> 8,944.428.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 38.26 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-4B-Base">Qwen/Qwen3.5-4B-Base</a></td>
<td>Generative</td>
<td>4B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: Dense; Multimodal; Stored tensors: 4.660B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 130</li><li><strong>Downloads (30d):</strong> 240,391</li></ul></details></td>
<td><details>
<summary><strong>53.7</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 66.780; normalized 0.481743. 35.0 maximum points × 0.481743 = <strong>16.8610 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 143,459.535; normalized 0.790456. 20.0 maximum points × 0.790456 = <strong>15.8091 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 843.292; normalized 0.644123. 10.0 maximum points × 0.644123 = <strong>6.4412 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001353. 15.0 maximum points × 0.001353 = <strong>0.0203 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 59.895; normalized 0.729638. 20.0 maximum points × 0.729638 = <strong>14.5928 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 53.7244. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,194,143.508. <strong>Age-adjusted family download proxy:</strong> 143,459.535.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 285.89 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<summary><strong>53.5</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 178.200; normalized 0.592829. 35.0 maximum points × 0.592829 = <strong>20.7490 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 158,374.861; normalized 0.797040. 20.0 maximum points × 0.797040 = <strong>15.9408 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 1,949.000; normalized 0.724139. 10.0 maximum points × 0.724139 = <strong>7.2414 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001460. 15.0 maximum points × 0.001460 = <strong>0.0219 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 13.852; normalized 0.479095. 20.0 maximum points × 0.479095 = <strong>9.5819 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 53.5350. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,744,383.600. <strong>Age-adjusted family download proxy:</strong> 158,374.861.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 282.61 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/thinkingmachines/Inkling-2-Small">thinkingmachines/Inkling-2-Small</a></td>
<td>Generative</td>
<td>594B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 17B active parameters per token (publisher-reported); Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 700</li><li><strong>Downloads (30d):</strong> 217,692</li></ul></details></td>
<td><details>
<summary><strong>52.4</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 46.000; normalized 0.439911. 35.0 maximum points × 0.439911 = <strong>15.3969 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 10,707.780; normalized 0.617703. 20.0 maximum points × 0.617703 = <strong>12.3541 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 763.000; normalized 0.634571. 10.0 maximum points × 0.634571 = <strong>6.3457 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.439; normalized 0.439179. 15.0 maximum points × 0.439179 = <strong>6.5877 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 25.807; normalized 0.583951. 20.0 maximum points × 0.583951 = <strong>11.6790 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 52.3634. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 277,868.550. <strong>Age-adjusted family download proxy:</strong> 10,707.780.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 35.61 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/zai-org/GLM-5.3-Flash">zai-org/GLM-5.3-Flash</a></td>
<td>Generative</td>
<td>321B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 18B active parameters per token (publisher-reported); Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 3,252</li><li><strong>Downloads (30d):</strong> 5,443,556</li></ul></details></td>
<td><details>
<summary><strong>51.6</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 27.900; normalized 0.384346. 35.0 maximum points × 0.384346 = <strong>13.4521 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 231,135.153; normalized 0.822207. 20.0 maximum points × 0.822207 = <strong>16.4441 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 4,285.000; normalized 0.799417. 10.0 maximum points × 0.799417 = <strong>7.9942 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.084; normalized 0.084084. 15.0 maximum points × 0.084084 = <strong>1.2613 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 31.972; normalized 0.620702. 20.0 maximum points × 0.620702 = <strong>12.4140 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 51.5657. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 6,910,430.750. <strong>Age-adjusted family download proxy:</strong> 231,135.153.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 107.16 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<summary><strong>51.0</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 22.500; normalized 0.360713. 35.0 maximum points × 0.360713 = <strong>12.6250 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 813,456.723; normalized 0.905972. 20.0 maximum points × 0.905972 = <strong>18.1194 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 1,910.308; normalized 0.722223. 10.0 maximum points × 0.722223 = <strong>7.2222 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000001. 15.0 maximum points × 0.000001 = <strong>0.0000 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 37.809; normalized 0.649647. 20.0 maximum points × 0.649647 = <strong>12.9929 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 50.9596. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 23,901,905.998. <strong>Age-adjusted family download proxy:</strong> 813,456.723.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 592.29 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<summary><strong>50.4</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 48.600; normalized 0.446063. 35.0 maximum points × 0.446063 = <strong>15.6122 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 81,488.490; normalized 0.752804. 20.0 maximum points × 0.752804 = <strong>15.0561 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 573.750; normalized 0.607363. 10.0 maximum points × 0.607363 = <strong>6.0736 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001399. 15.0 maximum points × 0.001399 = <strong>0.0210 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 45.059; normalized 0.680059. 20.0 maximum points × 0.680059 = <strong>13.6012 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 50.3641. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 2,426,648.550. <strong>Age-adjusted family download proxy:</strong> 81,488.490.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 284.44 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF">openbmb/MiniCPM5-15B-A2.5B-GGUF</a></td>
<td>Generative</td>
<td>15B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding, tool use</p><p>Architecture: MoE; 2.5B active parameters per token (publisher-reported); Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 357</li><li><strong>Downloads (30d):</strong> 152,700</li></ul></details></td>
<td><details>
<summary><strong>49.1</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 127.000; normalized 0.554384. 35.0 maximum points × 0.554384 = <strong>19.4034 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 7,180.375; normalized 0.591103. 20.0 maximum points × 0.591103 = <strong>11.8221 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 357.250; normalized 0.562178. 10.0 maximum points × 0.562178 = <strong>5.6218 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.603; normalized 0.602920. 15.0 maximum points × 0.602920 = <strong>9.0438 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 1.475; normalized 0.160925. 20.0 maximum points × 0.160925 = <strong>3.2185 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 49.1096. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 154,064.750. <strong>Age-adjusted family download proxy:</strong> 7,180.375.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 21.90 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3-8B-Base">Qwen/Qwen3-8B-Base</a></td>
<td>Generative</td>
<td>8B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding</p><p>Architecture: Dense; Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 148</li><li><strong>Downloads (30d):</strong> 1,096,712</li></ul></details></td>
<td><details>
<summary><strong>48.8</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 35.550; normalized 0.411179. 35.0 maximum points × 0.411179 = <strong>14.3913 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 280,543.345; normalized 0.835103. 20.0 maximum points × 0.835103 = <strong>16.7021 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 985.112; normalized 0.658965. 10.0 maximum points × 0.658965 = <strong>6.5897 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000001. 15.0 maximum points × 0.000001 = <strong>0.0000 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 21.978; normalized 0.556581. 20.0 maximum points × 0.556581 = <strong>11.1316 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 48.8146. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 8,403,846.675. <strong>Age-adjusted family download proxy:</strong> 280,543.345.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 592.29 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/google/gemma-4-31B">google/gemma-4-31B</a></td>
<td>Generative</td>
<td>31B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 625</li><li><strong>Downloads (30d):</strong> 39,871</li></ul></details></td>
<td><details>
<summary><strong>47.6</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 35.100; normalized 0.409763. 35.0 maximum points × 0.409763 = <strong>14.3417 points</strong>. Cohort maximum input: 6,323.000.</li>
<li><strong>Family download activity:</strong> input 177,088.859; normalized 0.804475. 20.0 maximum points × 0.804475 = <strong>16.0895 points</strong>. Cohort maximum input: 3,340,004.279.</li>
<li><strong>Family likes:</strong> input 2,209.750; normalized 0.736135. 10.0 maximum points × 0.736135 = <strong>7.3614 points</strong>. Cohort maximum input: 34,943.275.</li>
<li><strong>Recency:</strong> input 0.002; normalized 0.001794. 15.0 maximum points × 0.001794 = <strong>0.0269 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 14.572; normalized 0.487499. 20.0 maximum points × 0.487499 = <strong>9.7500 points</strong>. Cohort maximum input: 278.155.</li>
</ul>
<p><strong>Total:</strong> 47.5695. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 5,302,203.550. <strong>Age-adjusted family download proxy:</strong> 177,088.859.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 273.67 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
</tbody>
</table>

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
<summary>Coverage warnings (20)</summary>

- Incomplete lineage for Cyclone-Labs/Glittering-Inferno-31B: at least one base could not be fetched
- Incomplete lineage for LibraxisAI/Qwen3.5-VL-122B-A10B-mlx-crk-mxfp4: at least one base could not be fetched
- Incomplete lineage for LibraxisAI/Qwen3.5-VL-122B-A10B-mlx-crk-nvfp4: at least one base could not be fetched
- Incomplete lineage for eulogik/prajna: at least one base could not be fetched
- Incomplete lineage for foobarbif/Qwen4-35B-A3B-16GB-GGUF: at least one base could not be fetched
- Incomplete lineage for justacoderwhocodes/Falcon-Perception-0.6B-GGUF: at least one base could not be fetched
- Model profile card for yl4579/StyleTTS2-LJSpeech unavailable: HTTP 404
- Model profile config for Lightricks/LTX-2.5 unavailable: HTTP 403
- Model profile config for google/magenta-realtime-3 unavailable: HTTP 404
- Model profile config for google/medgemma-2-26B-A4B-it unavailable: HTTP 403
- Model profile config for google/medgemma-2-E4B-it unavailable: HTTP 403
- Model profile config for ideogram-ai/Ideogram-4.6-dev unavailable: HTTP 403
- Model profile config for openbmb/MiniCPM5-15B-A2.5B-GGUF unavailable: HTTP 404
- Model profile config for soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF unavailable: HTTP 404
- Model profile config for yl4579/StyleTTS2-LJSpeech unavailable: HTTP 404
- Unresolved ancestor Cyclone-Labs/Ashen-Arcanum-31B: HTTP 404
- Unresolved ancestor dealignai/Qwen3.5-VL-122B-A10B-8bit-MLX-CRACK: HTTP 404
- Unresolved ancestor google/gemma-4: HTTP 404
- Unresolved ancestor incoai/Qwen4-35B-A3B-DFlash-2: HTTP 404
- Unresolved ancestor tiiuae/Falcon-Perception-0.6B: HTTP 404

</details>
