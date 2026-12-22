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
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; coding, tool use</p><p>Architecture: MoE; 3B active parameters per token (publisher-reported); Multimodal; Stored tensors: 56.823B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 11,214</li><li><strong>Downloads (30d):</strong> 475,674</li></ul></details></td>
<td><details>
<summary><strong>90.2</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 874.000; normalized 0.888809. 35.0 maximum points × 0.888809 = <strong>31.1083 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 3,465,578.746; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 21,206.583; normalized 0.951658. 10.0 maximum points × 0.951658 = <strong>9.5166 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.637; normalized 0.636641. 15.0 maximum points × 0.636641 = <strong>9.5496 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 300.882; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 90.1745. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 58,346,884.217. <strong>Age-adjusted family download proxy:</strong> 3,465,578.746.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 19.54 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214">deepseek-ai/DeepSeek-V4.1-Flash-1214</a></td>
<td>Generative</td>
<td>763B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: MoE; Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 4,637</li><li><strong>Downloads (30d):</strong> 152,991</li></ul></details></td>
<td><details>
<summary><strong>88.7</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 1,289.000; normalized 0.939739. 35.0 maximum points × 0.939739 = <strong>32.8909 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 358,413.681; normalized 0.849324. 20.0 maximum points × 0.849324 = <strong>16.9865 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 5,848.625; normalized 0.828620. 10.0 maximum points × 0.828620 = <strong>8.2862 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.794; normalized 0.793607. 15.0 maximum points × 0.793607 = <strong>11.9041 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 204.041; normalized 0.932255. 20.0 maximum points × 0.932255 = <strong>18.6451 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 88.7128. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 2,696,981.050. <strong>Age-adjusted family download proxy:</strong> 358,413.681.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 10.01 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B">meta-models/Muse-Glimmer-1.5-30B</a></td>
<td>Generative</td>
<td>30B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: Dense; Multimodal; Using Hub-reported model size from stored tensor elements</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 1,423</li><li><strong>Downloads (30d):</strong> 36,579</li></ul></details></td>
<td><details>
<summary><strong>88.1</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 1,239.000; normalized 0.934553. 35.0 maximum points × 0.934553 = <strong>32.7093 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 786,015.558; normalized 0.901473. 20.0 maximum points × 0.901473 = <strong>18.0295 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 2,381.500; normalized 0.742815. 10.0 maximum points × 0.742815 = <strong>7.4281 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.762; normalized 0.762051. 15.0 maximum points × 0.762051 = <strong>11.4308 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 195.179; normalized 0.924517. 20.0 maximum points × 0.924517 = <strong>18.4903 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 88.0880. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 3,012,047.200. <strong>Age-adjusted family download proxy:</strong> 786,015.558.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 11.76 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.8-27B">Qwen/Qwen3.8-27B</a></td>
<td>Generative</td>
<td>27B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 21,619</li><li><strong>Downloads (30d):</strong> 3,292,008</li></ul></details></td>
<td><details>
<summary><strong>75.8</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 504.000; normalized 0.816691. 35.0 maximum points × 0.816691 = <strong>28.5842 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 978,634.003; normalized 0.916028. 20.0 maximum points × 0.916028 = <strong>18.3206 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 35,176.483; normalized 1.000000. 10.0 maximum points × 1.000000 = <strong>10.0000 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.040; normalized 0.040006. 15.0 maximum points × 0.040006 = <strong>0.6001 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 183.598; normalized 0.913861. 20.0 maximum points × 0.913861 = <strong>18.2772 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 75.7820. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 27,403,684.575. <strong>Age-adjusted family download proxy:</strong> 978,634.003.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 139.31 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-9B-Base">Qwen/Qwen3.5-9B-Base</a></td>
<td>Generative</td>
<td>9B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 170</li><li><strong>Downloads (30d):</strong> 213,252</li></ul></details></td>
<td><details>
<summary><strong>63.5</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 248.400; normalized 0.724126. 35.0 maximum points × 0.724126 = <strong>25.3444 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 252,187.679; normalized 0.825980. 20.0 maximum points × 0.825980 = <strong>16.5196 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 4,707.004; normalized 0.807880. 10.0 maximum points × 0.807880 = <strong>8.0788 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001000. 15.0 maximum points × 0.001000 = <strong>0.0150 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 46.115; normalized 0.674705. 20.0 maximum points × 0.674705 = <strong>13.4941 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 63.4519. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 7,535,484.883. <strong>Age-adjusted family download proxy:</strong> 252,187.679.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 298.98 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat">GeneralReasoning/Relic-Y2K-20B-Chat</a></td>
<td>Generative</td>
<td>20B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning</p><p>Architecture: Dense; Single-modality inputs; Using Hub-reported model size from stored tensor elements</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 396</li><li><strong>Downloads (30d):</strong> 2,840</li></ul></details></td>
<td><details>
<summary><strong>63.0</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 248.000; normalized 0.723915. 35.0 maximum points × 0.723915 = <strong>25.3370 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 4,132.577; normalized 0.552974. 20.0 maximum points × 0.552974 = <strong>11.0595 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 399.000; normalized 0.572351. 10.0 maximum points × 0.572351 = <strong>5.7235 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.886; normalized 0.886426. 15.0 maximum points × 0.886426 = <strong>13.2964 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 7.656; normalized 0.377983. 20.0 maximum points × 0.377983 = <strong>7.5597 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 62.9761. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 10,762.900. <strong>Age-adjusted family download proxy:</strong> 4,132.577.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 5.22 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base">thinkingmachines/Inkling-2-Mini-Base</a></td>
<td>Generative</td>
<td>26B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning</p><p>Architecture: MoE; 5.4B active parameters per token (publisher-reported); Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 671</li><li><strong>Downloads (30d):</strong> 13,775</li></ul></details></td>
<td><details>
<summary><strong>62.9</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 95.400; normalized 0.599409. 35.0 maximum points × 0.599409 = <strong>20.9793 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 310,993.103; normalized 0.839899. 20.0 maximum points × 0.839899 = <strong>16.7980 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 2,794.000; normalized 0.758069. 10.0 maximum points × 0.758069 = <strong>7.5807 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.439; normalized 0.438913. 15.0 maximum points × 0.438913 = <strong>6.5837 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 21.990; normalized 0.549046. 20.0 maximum points × 0.549046 = <strong>10.9809 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 62.9226. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 9,241,541.650. <strong>Age-adjusted family download proxy:</strong> 310,993.103.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 35.64 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/zai-org/GLM-5.3-Flash">zai-org/GLM-5.3-Flash</a></td>
<td>Generative</td>
<td>320B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 18B active parameters per token (publisher-reported); Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 3,346</li><li><strong>Downloads (30d):</strong> 2,869,599</li></ul></details></td>
<td><details>
<summary><strong>59.9</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 135.000; normalized 0.644563. 35.0 maximum points × 0.644563 = <strong>22.5597 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 154,829.780; normalized 0.793583. 20.0 maximum points × 0.793583 = <strong>15.8717 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 4,494.250; normalized 0.803463. 10.0 maximum points × 0.803463 = <strong>8.0346 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.063; normalized 0.063404. 15.0 maximum points × 0.063404 = <strong>0.9511 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 34.445; normalized 0.624863. 20.0 maximum points × 0.624863 = <strong>12.4973 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 59.9143. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,570,230.450. <strong>Age-adjusted family download proxy:</strong> 154,829.780.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 119.38 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.8-Flash-Next">Qwen/Qwen3.8-Flash-Next</a></td>
<td>Generative</td>
<td>125B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; tool use</p><p>Architecture: MoE; 6B active parameters per token (publisher-reported); Multimodal; Stored tensors: 180.000B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 7,548</li><li><strong>Downloads (30d):</strong> 217,820</li></ul></details></td>
<td><details>
<summary><strong>59.9</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 40.000; normalized 0.487238. 35.0 maximum points × 0.487238 = <strong>17.0533 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 575,708.750; normalized 0.880795. 20.0 maximum points × 0.880795 = <strong>17.6159 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 11,308.275; normalized 0.891597. 10.0 maximum points × 0.891597 = <strong>8.9160 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.062; normalized 0.062057. 15.0 maximum points × 0.062057 = <strong>0.9309 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 79.343; normalized 0.768174. 20.0 maximum points × 0.768174 = <strong>15.3635 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 59.8795. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 17,065,916.850. <strong>Age-adjusted family download proxy:</strong> 575,708.750.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 120.31 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-2B-Base">Qwen/Qwen3.5-2B-Base</a></td>
<td>Generative</td>
<td>2B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: Dense; Multimodal; Stored tensors: 2.274B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 106</li><li><strong>Downloads (30d):</strong> 270,654</li></ul></details></td>
<td><details>
<summary><strong>59.8</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 288.900; normalized 0.743869. 35.0 maximum points × 0.743869 = <strong>26.0354 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 118,873.118; normalized 0.776034. 20.0 maximum points × 0.776034 = <strong>15.5207 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 757.333; normalized 0.633456. 10.0 maximum points × 0.633456 = <strong>6.3346 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001055. 15.0 maximum points × 0.001055 = <strong>0.0158 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 28.990; normalized 0.595595. 20.0 maximum points × 0.595595 = <strong>11.9119 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 59.8184. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 3,522,343.750. <strong>Age-adjusted family download proxy:</strong> 118,873.118.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 296.66 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">moonshotai/Kimi-K3.1-Pro</a></td>
<td>Generative</td>
<td>2.8T</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 2800B active parameters per token (publisher-reported); Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 2,527</li><li><strong>Downloads (30d):</strong> 191,884</li></ul></details></td>
<td><details>
<summary><strong>57.8</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 80.000; normalized 0.576572. 35.0 maximum points × 0.576572 = <strong>20.1800 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 19,856.330; normalized 0.657197. 20.0 maximum points × 0.657197 = <strong>13.1439 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 2,866.000; normalized 0.760499. 10.0 maximum points × 0.760499 = <strong>7.6050 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.311; normalized 0.311490. 15.0 maximum points × 0.311490 = <strong>4.6724 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 31.490; normalized 0.609615. 20.0 maximum points × 0.609615 = <strong>12.1923 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 57.7936. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 366,502.750. <strong>Age-adjusted family download proxy:</strong> 19,856.330.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 50.48 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Cloudflare/clef-2">Cloudflare/clef-2</a></td>
<td>Generative</td>
<td>57B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding</p><p>Architecture: MoE; Multimodal; Using Hub-reported model size from stored tensor elements</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 658</li><li><strong>Downloads (30d):</strong> 6,082</li></ul></details></td>
<td><details>
<summary><strong>57.7</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 72.000; normalized 0.562928. 35.0 maximum points × 0.562928 = <strong>19.7025 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 3,872.545; normalized 0.548659. 20.0 maximum points × 0.548659 = <strong>10.9732 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 663.500; normalized 0.620838. 10.0 maximum points × 0.620838 = <strong>6.2084 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.728; normalized 0.728042. 15.0 maximum points × 0.728042 = <strong>10.9206 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 15.668; normalized 0.492726. 20.0 maximum points × 0.492726 = <strong>9.8545 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 57.6592. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 34,704.125. <strong>Age-adjusted family download proxy:</strong> 3,872.545.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 13.74 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Maincode/Matilda-Quokka-1-40B">Maincode/Matilda-Quokka-1-40B</a></td>
<td>Generative</td>
<td>39B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 451</li><li><strong>Downloads (30d):</strong> 4,219</li></ul></details></td>
<td><details>
<summary><strong>57.5</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 127.000; normalized 0.636609. 35.0 maximum points × 0.636609 = <strong>22.2813 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 1,626.259; normalized 0.491065. 20.0 maximum points × 0.491065 = <strong>9.8213 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 455.000; normalized 0.584868. 10.0 maximum points × 0.584868 = <strong>5.8487 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.821; normalized 0.821111. 15.0 maximum points × 0.821111 = <strong>12.3167 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 6.820; normalized 0.360196. 20.0 maximum points × 0.360196 = <strong>7.2039 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 57.4719. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 11,906.100. <strong>Age-adjusted family download proxy:</strong> 1,626.259.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 8.53 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Amazon-FMR/Ergo-bf16">Amazon-FMR/Ergo-bf16</a></td>
<td>Generative</td>
<td>1.1T</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> Software engineering, coding and agentic workflows</p><p>Architecture: MoE; 55B active parameters per token (publisher-reported); Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 155</li><li><strong>Downloads (30d):</strong> 9,401</li></ul></details></td>
<td><details>
<summary><strong>56.4</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 54.000; normalized 0.525780. 35.0 maximum points × 0.525780 = <strong>18.4023 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 3,440.964; normalized 0.540815. 20.0 maximum points × 0.540815 = <strong>10.8163 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 1,048.750; normalized 0.664520. 10.0 maximum points × 0.664520 = <strong>6.6452 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.514; normalized 0.513753. 15.0 maximum points × 0.513753 = <strong>7.7063 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 38.013; normalized 0.641658. 20.0 maximum points × 0.641658 = <strong>12.8332 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 56.4033. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 77,951.050. <strong>Age-adjusted family download proxy:</strong> 3,440.964.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 28.83 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.6-35B-A3B">Qwen/Qwen3.6-35B-A3B</a></td>
<td>Generative</td>
<td>35B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 3B active parameters per token (publisher-reported); Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 3,268</li><li><strong>Downloads (30d):</strong> 3,217,147</li></ul></details></td>
<td><details>
<summary><strong>56.1</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 29.925; normalized 0.450237. 35.0 maximum points × 0.450237 = <strong>15.7583 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 329,423.555; normalized 0.843722. 20.0 maximum points × 0.843722 = <strong>16.8744 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 6,790.354; normalized 0.842880. 10.0 maximum points × 0.842880 = <strong>8.4288 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.003; normalized 0.003001. 15.0 maximum points × 0.003001 = <strong>0.0450 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 72.056; normalized 0.751522. 20.0 maximum points × 0.751522 = <strong>15.0304 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 56.1370. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 9,810,544.700. <strong>Age-adjusted family download proxy:</strong> 329,423.555.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 251.41 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-4B-Base">Qwen/Qwen3.5-4B-Base</a></td>
<td>Generative</td>
<td>4B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: Dense; Multimodal; Stored tensors: 4.660B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 135</li><li><strong>Downloads (30d):</strong> 171,939</li></ul></details></td>
<td><details>
<summary><strong>54.1</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 43.200; normalized 0.497098. 35.0 maximum points × 0.497098 = <strong>17.3984 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 174,122.178; normalized 0.801382. 20.0 maximum points × 0.801382 = <strong>16.0276 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 1,295.729; normalized 0.684705. 10.0 maximum points × 0.684705 = <strong>6.8470 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001020. 15.0 maximum points × 0.001020 = <strong>0.0153 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 51.064; normalized 0.692197. 20.0 maximum points × 0.692197 = <strong>13.8439 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 54.1324. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 5,179,655.692. <strong>Age-adjusted family download proxy:</strong> 174,122.178.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 298.10 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-Base-BF16">nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-Base-BF16</a></td>
<td>Generative</td>
<td>32B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation</p><p>Architecture: MoE; Single-modality inputs; Using Hub-reported model size from stored tensor elements</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 135</li><li><strong>Downloads (30d):</strong> 79,716</li></ul></details></td>
<td><details>
<summary><strong>53.1</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 583.200; normalized 0.835805. 35.0 maximum points × 0.835805 = <strong>29.2532 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 5,545.102; normalized 0.572495. 20.0 maximum points × 0.572495 = <strong>11.4499 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 357.750; normalized 0.561954. 10.0 maximum points × 0.561954 = <strong>5.6195 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000139. 15.0 maximum points × 0.000139 = <strong>0.0021 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 5.894; normalized 0.338126. 20.0 maximum points × 0.338126 = <strong>6.7625 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 53.0872. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 92,890.000. <strong>Age-adjusted family download proxy:</strong> 5,545.102.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 384.40 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct">meta-llama/Meta-Llama-3-8B-Instruct</a></td>
<td>Generative</td>
<td>8B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation</p><p>Architecture: Dense; Single-modality inputs; Using Hub-reported model size from stored tensor elements</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 7,864</li><li><strong>Downloads (30d):</strong> 532,008</li></ul></details></td>
<td><details>
<summary><strong>52.8</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 104.000; normalized 0.610621. 35.0 maximum points × 0.610621 = <strong>21.3717 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 22,970.447; normalized 0.666871. 20.0 maximum points × 0.666871 = <strong>13.3374 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 8,574.411; normalized 0.865162. 10.0 maximum points × 0.865162 = <strong>8.6516 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000000. 15.0 maximum points × 0.000000 = <strong>0.0000 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 14.000; normalized 0.474264. 20.0 maximum points × 0.474264 = <strong>9.4853 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 52.8461. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 680,865.043. <strong>Age-adjusted family download proxy:</strong> 22,970.447.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 979.26 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3-0.6B-Base">Qwen/Qwen3-0.6B-Base</a></td>
<td>Generative</td>
<td>600M</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding</p><p>Architecture: Dense; Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 230</li><li><strong>Downloads (30d):</strong> 528,180</li></ul></details></td>
<td><details>
<summary><strong>52.4</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 19.800; normalized 0.398200. 35.0 maximum points × 0.398200 = <strong>13.9370 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 692,891.519; normalized 0.893099. 20.0 maximum points × 0.893099 = <strong>17.8620 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 1,920.186; normalized 0.722257. 10.0 maximum points × 0.722257 = <strong>7.2226 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000001. 15.0 maximum points × 0.000001 = <strong>0.0000 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 45.224; normalized 0.671363. 20.0 maximum points × 0.671363 = <strong>13.4273 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 52.4488. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 20,758,326.041. <strong>Age-adjusted family download proxy:</strong> 692,891.519.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 604.51 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/thinkingmachines/Inkling-2-Small">thinkingmachines/Inkling-2-Small</a></td>
<td>Generative</td>
<td>594B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 17B active parameters per token (publisher-reported); Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 762</li><li><strong>Downloads (30d):</strong> 226,493</li></ul></details></td>
<td><details>
<summary><strong>52.3</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 48.600; normalized 0.512221. 35.0 maximum points × 0.512221 = <strong>17.9278 points</strong>. Cohort maximum input: 2,041.000.</li>
<li><strong>Family download activity:</strong> input 9,845.071; normalized 0.610612. 20.0 maximum points × 0.610612 = <strong>12.2122 points</strong>. Cohort maximum input: 3,465,578.746.</li>
<li><strong>Family likes:</strong> input 845.000; normalized 0.643907. 10.0 maximum points × 0.643907 = <strong>6.4391 points</strong>. Cohort maximum input: 35,176.483.</li>
<li><strong>Recency:</strong> input 0.331; normalized 0.331165. 15.0 maximum points × 0.331165 = <strong>4.9675 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 20.546; normalized 0.537685. 20.0 maximum points × 0.537685 = <strong>10.7537 points</strong>. Cohort maximum input: 300.882.</li>
</ul>
<p><strong>Total:</strong> 52.3002. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 287,941.850. <strong>Age-adjusted family download proxy:</strong> 9,845.071.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 47.83 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<summary>Coverage warnings (34)</summary>

- Incomplete lineage for ChaoticNeutrals/Poppy\_Porpoise-1.4-L3-8B: at least one base could not be fetched
- Incomplete lineage for EldritchLabs/Aura-Prototype-26B-A4B: at least one base could not be fetched
- Incomplete lineage for Jackrong/Gemopus-4-26B-A4B-it: at least one base could not be fetched
- Incomplete lineage for Lambent/Zora-9B-v0: at least one base could not be fetched
- Incomplete lineage for Naphula/Erebus-RP-Engine-26B-A4B: at least one base could not be fetched
- Incomplete lineage for Naphula/Goetia-26B-A4B-v1.6: at least one base could not be fetched
- Incomplete lineage for WANAB3/Muse-Glimmer-1.5-30B-Hybrid-Supreme-QSA-R8: at least one base could not be fetched
- Incomplete lineage for koldfrontier/qwen38-flash-next-swift15-abliterated-q5km-basalt: at least one base could not be fetched
- Incomplete lineage for koldfrontier/qwen38-flash-next-swift15-abliterated-q5km-gguf: at least one base could not be fetched
- Incomplete lineage for mmalicki/MathBanana-EOS-990K-Plus: at least one base could not be fetched
- Incomplete lineage for unsloth/llama-3-8b-Instruct-bnb-4bit: at least one base could not be fetched
- Model profile config for DataifyResearch/Minimax-h3\_Singularity\_V3 unavailable: HTTP 404
- Model profile config for Lightricks/LTX-2.5 unavailable: HTTP 403
- Model profile config for apple/FLiTo unavailable: HTTP 404
- Model profile config for google/gmr-v4 unavailable: HTTP 404
- Model profile config for google/medgemma-2-E4B-it unavailable: HTTP 403
- Model profile config for ideogram-ai/Ideogram-4.6-dev unavailable: HTTP 403
- Model profile config for ideogram-ai/Ideogram-4.6-dev-Comfy unavailable: HTTP 403
- Model profile config for meta-llama/Meta-Llama-3-8B-Instruct unavailable: HTTP 403
- Model profile config for mistralai/NemoChonk-Flash-422B-A24B-Preview unavailable: HTTP 404
- Model profile config for mistralai/NemoChonk-Nano-95B-A7B-Preview unavailable: HTTP 404
- Unresolved ancestor EganAI/qwen3.5-9b-terminal-merge: HTTP 404
- Unresolved ancestor Gandalf69/Adversary-26B-A4B-v0: HTTP 404
- Unresolved ancestor Nitral-AI/Poppy-1.35-Phase1: HTTP 404
- Unresolved ancestor Nitral-AI/Pp-72xra1: HTTP 404
- Unresolved ancestor ReadyArt/Dark-Craving-26B-A4B-v0.1: HTTP 404
- Unresolved ancestor ayagaya/gem4\_26B\_adapter: HTTP 404
- Unresolved ancestor google/gemma4-26B-it: HTTP 404
- Unresolved ancestor hotdogs/gemma4-26b-claude-opus-reasoning: HTTP 404
- Unresolved ancestor khazic/gemma4-26b-a4b-sft-v5: HTTP 404
- Unresolved ancestor meta-llama/Llama-3-8B-Instruct: HTTP 404
- Unresolved ancestor meta-models/Muse-Glimmer-1.5-30B-DFlash-2: HTTP 404
- Unresolved ancestor mmalicki/MathBanana-EOS-499K: HTTP 404
- Unresolved ancestor nazeshinjite/Qwen3.8-Flash-Next-Abliterated-LoRA: HTTP 404

</details>
