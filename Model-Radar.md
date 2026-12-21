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
<td><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214">deepseek-ai/DeepSeek-V4.1-Flash-1214</a></td>
<td>Generative</td>
<td>763B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: MoE; Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 4,367</li><li><strong>Downloads (30d):</strong> 121,760</li></ul></details></td>
<td><details>
<summary><strong>90.7</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 3,461.000; normalized 1.000000. 35.0 maximum points × 1.000000 = <strong>35.0000 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 341,885.885; normalized 0.845134. 20.0 maximum points × 0.845134 = <strong>16.9027 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 5,488.375; normalized 0.822025. 10.0 maximum points × 0.822025 = <strong>8.2203 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.820; normalized 0.819640. 15.0 maximum points × 0.819640 = <strong>12.2946 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 185.306; normalized 0.915664. 20.0 maximum points × 0.915664 = <strong>18.3133 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 90.7308. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 2,135,286.500. <strong>Age-adjusted family download proxy:</strong> 341,885.885.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 8.61 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen4-35B-A3B">Qwen/Qwen4-35B-A3B</a></td>
<td>Generative</td>
<td>35B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; coding, tool use</p><p>Architecture: MoE; 3B active parameters per token (publisher-reported); Multimodal; Stored tensors: 56.823B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 10,957</li><li><strong>Downloads (30d):</strong> 439,362</li></ul></details></td>
<td><details>
<summary><strong>89.0</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 1,004.000; normalized 0.848231. 35.0 maximum points × 0.848231 = <strong>29.6881 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 3,531,320.782; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 20,676.208; normalized 0.948635. 10.0 maximum points × 0.948635 = <strong>9.4864 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.658; normalized 0.657525. 15.0 maximum points × 0.657525 = <strong>9.8629 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 300.525; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 89.0373. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 54,982,628.825. <strong>Age-adjusted family download proxy:</strong> 3,531,320.782.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 18.15 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B">meta-models/Muse-Glimmer-1.5-30B</a></td>
<td>Generative</td>
<td>30B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: Dense; Multimodal; Using Hub-reported model size from stored tensor elements</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 1,141</li><li><strong>Downloads (30d):</strong> 14,907</li></ul></details></td>
<td><details>
<summary><strong>83.2</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 1,016.000; normalized 0.849687. 35.0 maximum points × 0.849687 = <strong>29.7391 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 412,443.165; normalized 0.857578. 20.0 maximum points × 0.857578 = <strong>17.1516 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 1,779.500; normalized 0.714537. 10.0 maximum points × 0.714537 = <strong>7.1454 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.787; normalized 0.787048. 15.0 maximum points × 0.787048 = <strong>11.8057 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 140.651; normalized 0.867664. 20.0 maximum points × 0.867664 = <strong>17.3533 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 83.1950. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 1,114,218.450. <strong>Age-adjusted family download proxy:</strong> 412,443.165.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 10.36 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.8-27B">Qwen/Qwen3.8-27B</a></td>
<td>Generative</td>
<td>27B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 21,610</li><li><strong>Downloads (30d):</strong> 3,465,451</li></ul></details></td>
<td><details>
<summary><strong>73.1</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 420.300; normalized 0.741551. 35.0 maximum points × 0.741551 = <strong>25.9543 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 1,033,438.438; normalized 0.918501. 20.0 maximum points × 0.918501 = <strong>18.3700 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 35,411.608; normalized 1.000000. 10.0 maximum points × 1.000000 = <strong>10.0000 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.041; normalized 0.041318. 15.0 maximum points × 0.041318 = <strong>0.6198 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 176.773; normalized 0.907451. 20.0 maximum points × 0.907451 = <strong>18.1490 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 73.0931. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 28,659,125.108. <strong>Age-adjusted family download proxy:</strong> 1,033,438.438.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 137.91 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base">thinkingmachines/Inkling-2-Mini-Base</a></td>
<td>Generative</td>
<td>26B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning</p><p>Architecture: MoE; 5.4B active parameters per token (publisher-reported); Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 638</li><li><strong>Downloads (30d):</strong> 12,336</li></ul></details></td>
<td><details>
<summary><strong>62.0</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 111.000; normalized 0.578985. 35.0 maximum points × 0.578985 = <strong>20.2645 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 321,232.954; normalized 0.841001. 20.0 maximum points × 0.841001 = <strong>16.8200 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 2,757.250; normalized 0.756323. 10.0 maximum points × 0.756323 = <strong>7.5632 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.453; normalized 0.453311. 15.0 maximum points × 0.453311 = <strong>6.7997 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 19.103; normalized 0.525654. 20.0 maximum points × 0.525654 = <strong>10.5131 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 61.9605. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 9,570,040.100. <strong>Age-adjusted family download proxy:</strong> 321,232.954.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 34.24 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-9B-Base">Qwen/Qwen3.5-9B-Base</a></td>
<td>Generative</td>
<td>9B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 170</li><li><strong>Downloads (30d):</strong> 215,819</li></ul></details></td>
<td><details>
<summary><strong>61.8</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 241.200; normalized 0.673624. 35.0 maximum points × 0.673624 = <strong>23.5768 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 265,656.520; normalized 0.828402. 20.0 maximum points × 0.828402 = <strong>16.5680 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 4,917.796; normalized 0.811548. 10.0 maximum points × 0.811548 = <strong>8.1155 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001033. 15.0 maximum points × 0.001033 = <strong>0.0155 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 46.460; normalized 0.676123. 20.0 maximum points × 0.676123 = <strong>13.5225 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 61.7983. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 7,936,031.550. <strong>Age-adjusted family download proxy:</strong> 265,656.520.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 297.58 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.8-Flash-Next">Qwen/Qwen3.8-Flash-Next</a></td>
<td>Generative</td>
<td>125B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; tool use</p><p>Architecture: MoE; 6B active parameters per token (publisher-reported); Multimodal; Stored tensors: 180.000B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 7,537</li><li><strong>Downloads (30d):</strong> 240,448</li></ul></details></td>
<td><details>
<summary><strong>59.7</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 49.000; normalized 0.480026. 35.0 maximum points × 0.480026 = <strong>16.8009 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 578,058.458; normalized 0.879968. 20.0 maximum points × 0.879968 = <strong>17.5994 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 11,290.775; normalized 0.890882. 10.0 maximum points × 0.890882 = <strong>8.9088 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.064; normalized 0.064093. 15.0 maximum points × 0.064093 = <strong>0.9614 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 81.574; normalized 0.773133. 20.0 maximum points × 0.773133 = <strong>15.4627 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 59.7331. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 17,119,031.775. <strong>Age-adjusted family download proxy:</strong> 578,058.458.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 118.91 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-2B-Base">Qwen/Qwen3.5-2B-Base</a></td>
<td>Generative</td>
<td>2B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: Dense; Multimodal; Stored tensors: 2.274B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 106</li><li><strong>Downloads (30d):</strong> 274,700</li></ul></details></td>
<td><details>
<summary><strong>59.1</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 369.000; normalized 0.725619. 35.0 maximum points × 0.725619 = <strong>25.3967 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 115,396.306; normalized 0.773098. 20.0 maximum points × 0.773098 = <strong>15.4620 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 737.083; normalized 0.630470. 10.0 maximum points × 0.630470 = <strong>6.3047 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001089. 15.0 maximum points × 0.001089 = <strong>0.0163 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 28.949; normalized 0.595479. 20.0 maximum points × 0.595479 = <strong>11.9096 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 59.0892. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 3,430,077.600. <strong>Age-adjusted family download proxy:</strong> 115,396.306.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 295.26 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Cloudflare/clef-2">Cloudflare/clef-2</a></td>
<td>Generative</td>
<td>57B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding</p><p>Architecture: MoE; Multimodal; Using Hub-reported model size from stored tensor elements</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 614</li><li><strong>Downloads (30d):</strong> 4,979</li></ul></details></td>
<td><details>
<summary><strong>59.0</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 128.000; normalized 0.596325. 35.0 maximum points × 0.596325 = <strong>20.8714 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 4,186.689; normalized 0.553147. 20.0 maximum points × 0.553147 = <strong>11.0629 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 618.750; normalized 0.613788. 10.0 maximum points × 0.613788 = <strong>6.1379 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.752; normalized 0.751924. 15.0 maximum points × 0.751924 = <strong>11.2789 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 14.520; normalized 0.480328. 20.0 maximum points × 0.480328 = <strong>9.6066 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 58.9576. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 31,210.625. <strong>Age-adjusted family download proxy:</strong> 4,186.689.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 12.34 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017">deepseek-ai/DeepSeek-V4.1-Flash-1017</a></td>
<td>Generative</td>
<td>763B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 6,109</li><li><strong>Downloads (30d):</strong> 461,305</li></ul></details></td>
<td><details>
<summary><strong>58.8</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 54.000; normalized 0.491721. 35.0 maximum points × 0.491721 = <strong>17.2102 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 95,002.204; normalized 0.760199. 20.0 maximum points × 0.760199 = <strong>15.2040 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 7,581.900; normalized 0.852869. 10.0 maximum points × 0.852869 = <strong>8.5287 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.222; normalized 0.221954. 15.0 maximum points × 0.221954 = <strong>3.3293 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 62.079; normalized 0.725959. 20.0 maximum points × 0.725959 = <strong>14.5192 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 58.7914. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 2,709,248.200. <strong>Age-adjusted family download proxy:</strong> 95,002.204.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 65.15 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat">GeneralReasoning/Relic-Y2K-20B-Chat</a></td>
<td>Generative</td>
<td>20B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning</p><p>Architecture: Dense; Single-modality inputs; Using Hub-reported model size from stored tensor elements</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 333</li><li><strong>Downloads (30d):</strong> 1,697</li></ul></details></td>
<td><details>
<summary><strong>58.8</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 214.000; normalized 0.659006. 35.0 maximum points × 0.659006 = <strong>23.0652 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 1,798.065; normalized 0.497110. 20.0 maximum points × 0.497110 = <strong>9.9422 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 335.750; normalized 0.555555. 10.0 maximum points × 0.555555 = <strong>5.5556 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.916; normalized 0.915503. 15.0 maximum points × 0.915503 = <strong>13.7326 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 5.338; normalized 0.323446. 20.0 maximum points × 0.323446 = <strong>6.4689 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 58.7644. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,802.550. <strong>Age-adjusted family download proxy:</strong> 1,798.065.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 3.82 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/zai-org/GLM-5.3-Flash">zai-org/GLM-5.3-Flash</a></td>
<td>Generative</td>
<td>320B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 18B active parameters per token (publisher-reported); Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 3,340</li><li><strong>Downloads (30d):</strong> 3,243,767</li></ul></details></td>
<td><details>
<summary><strong>58.1</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 121.500; normalized 0.589981. 35.0 maximum points × 0.589981 = <strong>20.6493 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 163,725.899; normalized 0.796300. 20.0 maximum points × 0.796300 = <strong>15.9260 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 4,471.250; normalized 0.802462. 10.0 maximum points × 0.802462 = <strong>8.0246 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.065; normalized 0.065484. 15.0 maximum points × 0.065484 = <strong>0.9823 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 34.935; normalized 0.627394. 20.0 maximum points × 0.627394 = <strong>12.5479 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 58.1301. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,882,573.400. <strong>Age-adjusted family download proxy:</strong> 163,725.899.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 117.98 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.6-35B-A3B">Qwen/Qwen3.6-35B-A3B</a></td>
<td>Generative</td>
<td>35B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 3B active parameters per token (publisher-reported); Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 3,264</li><li><strong>Downloads (30d):</strong> 3,214,229</li></ul></details></td>
<td><details>
<summary><strong>57.5</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 51.075; normalized 0.485016. 35.0 maximum points × 0.485016 = <strong>16.9756 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 330,972.332; normalized 0.842982. 20.0 maximum points × 0.842982 = <strong>16.8596 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 6,809.479; normalized 0.842613. 10.0 maximum points × 0.842613 = <strong>8.4261 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.003; normalized 0.003100. 15.0 maximum points × 0.003100 = <strong>0.0465 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 74.789; normalized 0.758112. 20.0 maximum points × 0.758112 = <strong>15.1622 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 57.4701. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 9,841,521.400. <strong>Age-adjusted family download proxy:</strong> 330,972.332.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 250.01 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">moonshotai/Kimi-K3.1-Pro</a></td>
<td>Generative</td>
<td>2.8T</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 2800B active parameters per token (publisher-reported); Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 2,477</li><li><strong>Downloads (30d):</strong> 184,479</li></ul></details></td>
<td><details>
<summary><strong>57.0</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 92.610; normalized 0.556977. 35.0 maximum points × 0.556977 = <strong>19.4942 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 19,815.837; normalized 0.656242. 20.0 maximum points × 0.656242 = <strong>13.1248 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 2,807.500; normalized 0.758047. 10.0 maximum points × 0.758047 = <strong>7.5805 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.322; normalized 0.321708. 15.0 maximum points × 0.321708 = <strong>4.8256 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 29.502; normalized 0.598682. 20.0 maximum points × 0.598682 = <strong>11.9736 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 56.9988. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 344,973.750. <strong>Age-adjusted family download proxy:</strong> 19,815.837.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 49.09 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Amazon-FMR/Ergo-bf16">Amazon-FMR/Ergo-bf16</a></td>
<td>Generative</td>
<td>1.1T</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> Software engineering, coding and agentic workflows</p><p>Architecture: MoE; 55B active parameters per token (publisher-reported); Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 155</li><li><strong>Downloads (30d):</strong> 9,035</li></ul></details></td>
<td><details>
<summary><strong>56.3</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 64.800; normalized 0.513721. 35.0 maximum points × 0.513721 = <strong>17.9802 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 3,573.593; normalized 0.542648. 20.0 maximum points × 0.542648 = <strong>10.8530 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 1,038.250; normalized 0.663138. 10.0 maximum points × 0.663138 = <strong>6.6314 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.531; normalized 0.530606. 15.0 maximum points × 0.530606 = <strong>7.9591 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 38.631; normalized 0.644547. 20.0 maximum points × 0.644547 = <strong>12.8909 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 56.3146. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 75,431.350. <strong>Age-adjusted family download proxy:</strong> 3,573.593.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 27.43 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-4B-Base">Qwen/Qwen3.5-4B-Base</a></td>
<td>Generative</td>
<td>4B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: Dense; Multimodal; Stored tensors: 4.660B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 135</li><li><strong>Downloads (30d):</strong> 172,033</li></ul></details></td>
<td><details>
<summary><strong>56.1</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 101.700; normalized 0.568348. 35.0 maximum points × 0.568348 = <strong>19.8922 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 145,851.435; normalized 0.788632. 20.0 maximum points × 0.788632 = <strong>15.7726 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 1,096.854; normalized 0.668375. 10.0 maximum points × 0.668375 = <strong>6.6838 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001054. 15.0 maximum points × 0.001054 = <strong>0.0158 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 50.088; normalized 0.689028. 20.0 maximum points × 0.689028 = <strong>13.7806 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 56.1450. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,343,137.208. <strong>Age-adjusted family download proxy:</strong> 145,851.435.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 296.71 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Maincode/Matilda-Quokka-1-40B">Maincode/Matilda-Quokka-1-40B</a></td>
<td>Generative</td>
<td>39B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 409</li><li><strong>Downloads (30d):</strong> 2,694</li></ul></details></td>
<td><details>
<summary><strong>54.8</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 118.000; normalized 0.586424. 35.0 maximum points × 0.586424 = <strong>20.5248 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 1,273.067; normalized 0.474224. 20.0 maximum points × 0.474224 = <strong>9.4845 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 412.500; normalized 0.575156. 10.0 maximum points × 0.575156 = <strong>5.7516 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.848; normalized 0.848046. 15.0 maximum points × 0.848046 = <strong>12.7207 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 5.106; normalized 0.316930. 20.0 maximum points × 0.316930 = <strong>6.3386 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 54.8202. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 7,966.400. <strong>Age-adjusted family download proxy:</strong> 1,273.067.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 7.13 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct">meta-llama/Meta-Llama-3-8B-Instruct</a></td>
<td>Generative</td>
<td>8B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation</p><p>Architecture: Dense; Single-modality inputs; Using Hub-reported model size from stored tensor elements</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 7,757</li><li><strong>Downloads (30d):</strong> 538,479</li></ul></details></td>
<td><details>
<summary><strong>51.8</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 107.000; normalized 0.574523. 35.0 maximum points × 0.574523 = <strong>20.1083 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 23,286.040; normalized 0.666945. 20.0 maximum points × 0.666945 = <strong>13.3389 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 8,447.327; normalized 0.863186. 10.0 maximum points × 0.863186 = <strong>8.6319 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000000. 15.0 maximum points × 0.000000 = <strong>0.0000 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 14.951; normalized 0.485129. 20.0 maximum points × 0.485129 = <strong>9.7026 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 51.7816. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 687,770.989. <strong>Age-adjusted family download proxy:</strong> 23,286.040.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 977.86 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/thinkingmachines/Inkling-2-Small">thinkingmachines/Inkling-2-Small</a></td>
<td>Generative</td>
<td>594B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 17B active parameters per token (publisher-reported); Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 759</li><li><strong>Downloads (30d):</strong> 227,936</li></ul></details></td>
<td><details>
<summary><strong>51.4</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 48.600; normalized 0.479041. 35.0 maximum points × 0.479041 = <strong>16.7664 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 9,973.365; normalized 0.610709. 20.0 maximum points × 0.610709 = <strong>12.2142 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 841.000; normalized 0.643045. 10.0 maximum points × 0.643045 = <strong>6.4304 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.342; normalized 0.342028. 15.0 maximum points × 0.342028 = <strong>5.1304 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 20.899; normalized 0.540642. 20.0 maximum points × 0.540642 = <strong>10.8128 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 51.3543. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 290,368.300. <strong>Age-adjusted family download proxy:</strong> 9,973.365.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 46.43 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-0.8B-Base">Qwen/Qwen3.5-0.8B-Base</a></td>
<td>Generative</td>
<td>800M</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 144</li><li><strong>Downloads (30d):</strong> 389,920</li></ul></details></td>
<td><details>
<summary><strong>51.0</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 51.075; normalized 0.485016. 35.0 maximum points × 0.485016 = <strong>16.9756 points</strong>. Cohort maximum input: 3,461.000.</li>
<li><strong>Family download activity:</strong> input 74,913.692; normalized 0.744443. 20.0 maximum points × 0.744443 = <strong>14.8889 points</strong>. Cohort maximum input: 3,531,320.782.</li>
<li><strong>Family likes:</strong> input 584.938; normalized 0.608432. 10.0 maximum points × 0.608432 = <strong>6.0843 points</strong>. Cohort maximum input: 35,411.608.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001089. 15.0 maximum points × 0.001089 = <strong>0.0163 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 40.170; normalized 0.651216. 20.0 maximum points × 0.651216 = <strong>13.0243 points</strong>. Cohort maximum input: 300.525.</li>
</ul>
<p><strong>Total:</strong> 50.9894. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 2,232,530.800. <strong>Age-adjusted family download proxy:</strong> 74,913.692.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 295.26 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
</tbody>
</table>

[Model Ranking: formula and worked Qwen examples](https://github.com/torch-spyre/hf-adapters/wiki/Model-Ranking)

<details>
<summary>Ranking and interpretation</summary>

- Model names link to Hugging Face. Sizes are rounded total parameters in billions (B) or trillions (T); active counts and quantization/counting caveats are in Info. Use horizontal scrolling to view all columns.
- Click a Score to inspect its normalized inputs and weighted contributions. Info starts with the model's purpose, followed by notes and raw repository likes and 30-day downloads. These base counters do not directly determine the ranking. Info is also expandable and closed by default.
- Default priority: general-purpose and coding/agentic generative models together, then other models (including embeddings), then Image, Audio, Video and Medical classes at equal priority. Popularity sorts within each priority tier. Image includes graphics/SVG and specialized vision; Video includes generation with synchronized audio. General assistants are not demoted merely for supporting multimodal inputs.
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
<summary>Coverage warnings (32)</summary>

- Incomplete lineage for AtomicChat/Qwen4-35B-A3B-Uncensored-GSQ-RCO-GGUF: at least one base could not be fetched
- Incomplete lineage for ChaoticNeutrals/Poppy\_Porpoise-1.4-L3-8B: at least one base could not be fetched
- Incomplete lineage for ResplendentAI/Aura\_Llama3: at least one base could not be fetched
- Incomplete lineage for ResplendentAI/Luna\_Llama3: at least one base could not be fetched
- Incomplete lineage for WANAB3/Muse-Glimmer-1.5-30B-Hybrid-Supreme-QSA: at least one base could not be fetched
- Incomplete lineage for drbaph/Qwen-Image-Edit-2509-Caricature-LoRA: at least one base could not be fetched
- Incomplete lineage for fastforks/marigold-v2-depth-nf4: at least one base could not be fetched
- Incomplete lineage for koldfrontier/qwen38-flash-next-swift15-abliterated-q5km-basalt: at least one base could not be fetched
- Incomplete lineage for koldfrontier/qwen38-flash-next-swift15-abliterated-q5km-gguf: at least one base could not be fetched
- Incomplete lineage for nirusanan/llama-gguf: at least one base could not be fetched
- Incomplete lineage for unsloth/llama-3-8b-Instruct-bnb-4bit: at least one base could not be fetched
- Model profile config for DataifyResearch/Minimax-h3\_Singularity\_V3 unavailable: HTTP 404
- Model profile config for Lightricks/LTX-2.5 unavailable: HTTP 403
- Model profile config for google/gmr-v4 unavailable: HTTP 404
- Model profile config for google/medgemma-2-26B-A4B-it unavailable: HTTP 403
- Model profile config for google/medgemma-2-E4B-it unavailable: HTTP 403
- Model profile config for ideogram-ai/Ideogram-4.6-dev unavailable: HTTP 403
- Model profile config for ideogram-ai/Ideogram-4.6-dev-Comfy unavailable: HTTP 403
- Model profile config for meta-llama/Llama-3.1-8B unavailable: HTTP 403
- Model profile config for meta-llama/Meta-Llama-3-8B-Instruct unavailable: HTTP 403
- Model profile config for mistralai/NemoChonk-Flash-422B-A24B-Preview unavailable: HTTP 404
- Model profile config for mistralai/NemoChonk-Nano-95B-A7B-Preview unavailable: HTTP 404
- Unresolved ancestor AtomicChat/Qwen4-35B-A3B-Uncensored-BF16: HTTP 404
- Unresolved ancestor Nitral-AI/Poppy-1.35-Phase1: HTTP 404
- Unresolved ancestor Nitral-AI/Pp-72xra1: HTTP 404
- Unresolved ancestor Qwen/Qwen2.5-VL-7B: HTTP 404
- Unresolved ancestor huawei-bayerlab/marigold-v2: HTTP 404
- Unresolved ancestor meta-llama/Llama-3-8B-Instruct: HTTP 404
- Unresolved ancestor meta-models/Muse-Glimmer-1.5-30B-DFlash-2: HTTP 404
- Unresolved ancestor models/Undi95\_Meta-Llama-3-8B-hf: HTTP 404
- Unresolved ancestor nazeshinjite/Qwen3.8-Flash-Next-Abliterated-LoRA: HTTP 404
- Unresolved ancestor nirusanan/Mistral\_7B\_DPO\_Finetune\_Pandas\_Code\_Gen\_Final: HTTP 404

</details>
