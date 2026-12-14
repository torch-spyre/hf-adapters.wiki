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
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; coding, tool use</p><p>Architecture: MoE; 3B active parameters per token (publisher-reported); Multimodal; Stored tensors: 56.823B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 9,429</li><li><strong>Downloads (30d):</strong> 290,818</li></ul></details></td>
<td><details>
<summary><strong>95.8</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 2,017.000; normalized 1.000000. 35.0 maximum points × 1.000000 = <strong>35.0000 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 3,705,147.110; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 17,160.333; normalized 0.931606. 10.0 maximum points × 0.931606 = <strong>9.3161 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.767; normalized 0.766868. 15.0 maximum points × 0.766868 = <strong>11.5030 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 271.069; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 95.8191. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 36,381,689.200. <strong>Age-adjusted family download proxy:</strong> 3,705,147.110.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 11.49 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.8-27B">Qwen/Qwen3.8-27B</a></td>
<td>Generative</td>
<td>27B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 21,480</li><li><strong>Downloads (30d):</strong> 3,986,003</li></ul></details></td>
<td><details>
<summary><strong>67.3</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 76.500; normalized 0.571663. 35.0 maximum points × 0.571663 = <strong>20.0082 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 986,123.589; normalized 0.912484. 20.0 maximum points × 0.912484 = <strong>18.2497 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 35,109.025; normalized 1.000000. 10.0 maximum points × 1.000000 = <strong>10.0000 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.048; normalized 0.048189. 15.0 maximum points × 0.048189 = <strong>0.7228 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 171.188; normalized 0.918397. 20.0 maximum points × 0.918397 = <strong>18.3679 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 67.3487. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 28,339,190.300. <strong>Age-adjusted family download proxy:</strong> 986,123.589.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 131.25 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base">thinkingmachines/Inkling-2-Mini-Base</a></td>
<td>Generative</td>
<td>26B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning</p><p>Architecture: MoE; 5.4B active parameters per token (publisher-reported); Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 326</li><li><strong>Downloads (30d):</strong> 3,052</li></ul></details></td>
<td><details>
<summary><strong>66.8</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 282.000; normalized 0.741859. 35.0 maximum points × 0.741859 = <strong>25.9651 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 299,713.583; normalized 0.833745. 20.0 maximum points × 0.833745 = <strong>16.6749 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 2,749.250; normalized 0.756666. 10.0 maximum points × 0.756666 = <strong>7.5667 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.529; normalized 0.528694. 15.0 maximum points × 0.528694 = <strong>7.9304 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 10.489; normalized 0.435495. 20.0 maximum points × 0.435495 = <strong>8.7099 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 66.8469. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 7,080,028.050. <strong>Age-adjusted family download proxy:</strong> 299,713.583.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 27.58 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017">deepseek-ai/DeepSeek-V4.1-Flash-1017</a></td>
<td>Generative</td>
<td>763B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 5,925</li><li><strong>Downloads (30d):</strong> 508,849</li></ul></details></td>
<td><details>
<summary><strong>66.0</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 143.000; normalized 0.653075. 35.0 maximum points × 0.653075 = <strong>22.8576 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 117,100.269; normalized 0.771611. 20.0 maximum points × 0.771611 = <strong>15.4322 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 7,594.775; normalized 0.853730. 10.0 maximum points × 0.853730 = <strong>8.5373 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.259; normalized 0.258864. 15.0 maximum points × 0.258864 = <strong>3.8830 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 72.120; normalized 0.765619. 20.0 maximum points × 0.765619 = <strong>15.3124 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 66.0225. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 3,277,316.500. <strong>Age-adjusted family download proxy:</strong> 117,100.269.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 58.49 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Amazon-FMR/Ergo-bf16">Amazon-FMR/Ergo-bf16</a></td>
<td>Generative</td>
<td>1.1T</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> Software engineering, coding and agentic workflows</p><p>Architecture: MoE; 55B active parameters per token (publisher-reported); Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 154</li><li><strong>Downloads (30d):</strong> 6,894</li></ul></details></td>
<td><details>
<summary><strong>64.8</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 216.000; normalized 0.706964. 35.0 maximum points × 0.706964 = <strong>24.7437 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 4,345.085; normalized 0.553845. 20.0 maximum points × 0.553845 = <strong>11.0769 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 1,114.250; normalized 0.670425. 10.0 maximum points × 0.670425 = <strong>6.7043 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.619; normalized 0.618843. 15.0 maximum points × 0.618843 = <strong>9.2826 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 37.184; normalized 0.649730. 20.0 maximum points × 0.649730 = <strong>12.9946 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 64.8021. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 60,718.000. <strong>Age-adjusted family download proxy:</strong> 4,345.085.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 20.77 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.8-Flash-Next">Qwen/Qwen3.8-Flash-Next</a></td>
<td>Generative</td>
<td>125B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; tool use</p><p>Architecture: MoE; 6B active parameters per token (publisher-reported); Multimodal; Stored tensors: 180.000B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 7,388</li><li><strong>Downloads (30d):</strong> 411,232</li></ul></details></td>
<td><details>
<summary><strong>64.1</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 73.000; normalized 0.565590. 35.0 maximum points × 0.565590 = <strong>19.7957 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 745,929.182; normalized 0.894028. 20.0 maximum points × 0.894028 = <strong>17.8806 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 11,117.900; normalized 0.890138. 10.0 maximum points × 0.890138 = <strong>8.9014 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.075; normalized 0.074751. 15.0 maximum points × 0.074751 = <strong>1.1213 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 99.288; normalized 0.821976. 20.0 maximum points × 0.821976 = <strong>16.4395 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 64.1384. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 22,163,743.300. <strong>Age-adjusted family download proxy:</strong> 745,929.182.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 112.25 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B">openbmb/MiniCPM5-15B-A2.5B</a></td>
<td>Generative</td>
<td>15B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding, tool use</p><p>Architecture: MoE; 2.5B active parameters per token (publisher-reported); Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 1,331</li><li><strong>Downloads (30d):</strong> 48,561</li></ul></details></td>
<td><details>
<summary><strong>63.4</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 123.000; normalized 0.633426. 35.0 maximum points × 0.633426 = <strong>22.1699 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 9,252.259; normalized 0.603808. 20.0 maximum points × 0.603808 = <strong>12.0762 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 1,363.125; normalized 0.689671. 10.0 maximum points × 0.689671 = <strong>6.8967 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.548; normalized 0.547540. 15.0 maximum points × 0.547540 = <strong>8.2131 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 50.686; normalized 0.703738. 20.0 maximum points × 0.703738 = <strong>14.0748 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 63.4306. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 119,329.850. <strong>Age-adjusted family download proxy:</strong> 9,252.259.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 26.07 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-2B-Base">Qwen/Qwen3.5-2B-Base</a></td>
<td>Generative</td>
<td>2B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: Dense; Multimodal; Stored tensors: 2.274B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 104</li><li><strong>Downloads (30d):</strong> 288,283</li></ul></details></td>
<td><details>
<summary><strong>61.7</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 508.500; normalized 0.819125. 35.0 maximum points × 0.819125 = <strong>28.6694 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 144,706.603; normalized 0.785606. 20.0 maximum points × 0.785606 = <strong>15.7121 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 578.250; normalized 0.607834. 10.0 maximum points × 0.607834 = <strong>6.0783 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001271. 15.0 maximum points × 0.001271 = <strong>0.0191 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 22.542; normalized 0.563461. 20.0 maximum points × 0.563461 = <strong>11.2692 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 61.7481. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,195,503.950. <strong>Age-adjusted family download proxy:</strong> 144,706.603.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 288.61 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Cloudflare/clef-2">Cloudflare/clef-2</a></td>
<td>Generative</td>
<td>57B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding</p><p>Architecture: MoE; Multimodal; Using Hub-reported model size from stored tensor elements</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 275</li><li><strong>Downloads (30d):</strong> 853</li></ul></details></td>
<td><details>
<summary><strong>60.8</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 241.000; normalized 0.721293. 35.0 maximum points × 0.721293 = <strong>25.2452 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 1,666.433; normalized 0.490508. 20.0 maximum points × 0.490508 = <strong>9.8102 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 276.000; normalized 0.537348. 10.0 maximum points × 0.537348 = <strong>5.3735 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.877; normalized 0.876965. 15.0 maximum points × 0.876965 = <strong>13.1545 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 6.614; normalized 0.362109. 20.0 maximum points × 0.362109 = <strong>7.2422 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 60.8255. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,408.125. <strong>Age-adjusted family download proxy:</strong> 1,666.433.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 5.68 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-9B-Base">Qwen/Qwen3.5-9B-Base</a></td>
<td>Generative</td>
<td>9B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 167</li><li><strong>Downloads (30d):</strong> 204,523</li></ul></details></td>
<td><details>
<summary><strong>60.0</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 134.100; normalized 0.644692. 35.0 maximum points × 0.644692 = <strong>22.5642 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 266,049.821; normalized 0.825868. 20.0 maximum points × 0.825868 = <strong>16.5174 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 4,561.442; normalized 0.805028. 10.0 maximum points × 0.805028 = <strong>8.0503 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001204. 15.0 maximum points × 0.001204 = <strong>0.0181 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 36.127; normalized 0.644720. 20.0 maximum points × 0.644720 = <strong>12.8944 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 60.0443. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 7,943,233.850. <strong>Age-adjusted family download proxy:</strong> 266,049.821.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 290.92 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214">deepseek-ai/DeepSeek-V4.1-Flash-1214</a></td>
<td>Generative</td>
<td>763B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: MoE; Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 961</li><li><strong>Downloads (30d):</strong> 0</li></ul></details></td>
<td><details>
<summary><strong>59.6</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 904.000; normalized 0.894620. 35.0 maximum points × 0.894620 = <strong>31.3117 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 0.000; normalized 0.000000. 20.0 maximum points × 0.000000 = <strong>0.0000 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 977.750; normalized 0.657951. 10.0 maximum points × 0.657951 = <strong>6.5795 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.956; normalized 0.955942. 15.0 maximum points × 0.955942 = <strong>14.3391 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 6.972; normalized 0.370293. 20.0 maximum points × 0.370293 = <strong>7.4059 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 59.6362. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 0.000. <strong>Age-adjusted family download proxy:</strong> 0.000.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 1.95 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-4B-Base">Qwen/Qwen3.5-4B-Base</a></td>
<td>Generative</td>
<td>4B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: Dense; Multimodal; Stored tensors: 4.660B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 132</li><li><strong>Downloads (30d):</strong> 199,883</li></ul></details></td>
<td><details>
<summary><strong>59.2</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 134.190; normalized 0.644779. 35.0 maximum points × 0.644779 = <strong>22.5673 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 142,886.125; normalized 0.784769. 20.0 maximum points × 0.784769 = <strong>15.6954 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 908.958; normalized 0.650988. 10.0 maximum points × 0.650988 = <strong>6.5099 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001229. 15.0 maximum points × 0.001229 = <strong>0.0184 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 55.414; normalized 0.719349. 20.0 maximum points × 0.719349 = <strong>14.3870 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 59.1779. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,231,121.975. <strong>Age-adjusted family download proxy:</strong> 142,886.125.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 290.05 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.6-35B-A3B">Qwen/Qwen3.6-35B-A3B</a></td>
<td>Generative</td>
<td>35B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 3B active parameters per token (publisher-reported); Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 3,245</li><li><strong>Downloads (30d):</strong> 3,226,960</li></ul></details></td>
<td><details>
<summary><strong>59.2</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 47.700; normalized 0.510611. 35.0 maximum points × 0.510611 = <strong>17.8714 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 336,805.474; normalized 0.841459. 20.0 maximum points × 0.841459 = <strong>16.8292 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 6,890.542; normalized 0.844434. 10.0 maximum points × 0.844434 = <strong>8.4443 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.004; normalized 0.003615. 15.0 maximum points × 0.003615 = <strong>0.0542 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 86.656; normalized 0.797962. 20.0 maximum points × 0.797962 = <strong>15.9592 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 59.1584. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 9,948,626.258. <strong>Age-adjusted family download proxy:</strong> 336,805.474.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 243.35 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">moonshotai/Kimi-K3.1-Pro</a></td>
<td>Generative</td>
<td>2.8T</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 2800B active parameters per token (publisher-reported); Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 2,201</li><li><strong>Downloads (30d):</strong> 162,313</li></ul></details></td>
<td><details>
<summary><strong>58.6</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 116.000; normalized 0.625790. 35.0 maximum points × 0.625790 = <strong>21.9026 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 11,257.428; normalized 0.616775. 20.0 maximum points × 0.616775 = <strong>12.3355 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 2,427.000; normalized 0.744759. 10.0 maximum points × 0.744759 = <strong>7.4476 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.375; normalized 0.375206. 15.0 maximum points × 0.375206 = <strong>5.6281 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 22.806; normalized 0.565445. 20.0 maximum points × 0.565445 = <strong>11.3089 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 58.6227. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 276,605.350. <strong>Age-adjusted family download proxy:</strong> 11,257.428.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 42.43 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion">Zyphra/ZAYA1.5-8B-Diffusion</a></td>
<td>Generative</td>
<td>10B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding, tool use</p><p>Architecture: MoE; 1.3B active parameters per token (publisher-reported); Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 172</li><li><strong>Downloads (30d):</strong> 1,413</li></ul></details></td>
<td><details>
<summary><strong>56.7</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 123.000; normalized 0.633426. 35.0 maximum points × 0.633426 = <strong>22.1699 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 1,742.410; normalized 0.493453. 20.0 maximum points × 0.493453 = <strong>9.8691 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 177.750; normalized 0.495497. 10.0 maximum points × 0.495497 = <strong>4.9550 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.890; normalized 0.889648. 15.0 maximum points × 0.889648 = <strong>13.3447 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 4.912; normalized 0.316985. 20.0 maximum points × 0.316985 = <strong>6.3397 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 56.6784. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 7,280.650. <strong>Age-adjusted family download proxy:</strong> 1,742.410.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 5.06 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/black-forest-labs/flung-8b">black-forest-labs/flung-8b</a></td>
<td>Generative</td>
<td>8B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation</p><p>Architecture: Dense; Single-modality inputs; Stored tensors: 9.032B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 621</li><li><strong>Downloads (30d):</strong> 6,390</li></ul></details></td>
<td><details>
<summary><strong>56.5</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 91.000; normalized 0.594201. 35.0 maximum points × 0.594201 = <strong>20.7970 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 1,472.298; normalized 0.482324. 20.0 maximum points × 0.482324 = <strong>9.6465 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 624.250; normalized 0.615135. 10.0 maximum points × 0.615135 = <strong>6.1513 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.790; normalized 0.789746. 15.0 maximum points × 0.789746 = <strong>11.8462 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 8.471; normalized 0.401037. 20.0 maximum points × 0.401037 = <strong>8.0207 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 56.4618. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 12,133.700. <strong>Age-adjusted family download proxy:</strong> 1,472.298.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 10.22 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/zai-org/GLM-5.3-Flash">zai-org/GLM-5.3-Flash</a></td>
<td>Generative</td>
<td>320B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 18B active parameters per token (publisher-reported); Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 3,312</li><li><strong>Downloads (30d):</strong> 4,478,682</li></ul></details></td>
<td><details>
<summary><strong>55.3</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 42.000; normalized 0.494253. 35.0 maximum points × 0.494253 = <strong>17.2989 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 203,577.899; normalized 0.808173. 20.0 maximum points × 0.808173 = <strong>16.1635 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 4,367.000; normalized 0.800866. 10.0 maximum points × 0.800866 = <strong>8.0087 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.076; normalized 0.076373. 15.0 maximum points × 0.076373 = <strong>1.1456 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 34.149; normalized 0.634954. 20.0 maximum points × 0.634954 = <strong>12.6991 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 55.3157. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 6,073,545.250. <strong>Age-adjusted family download proxy:</strong> 203,577.899.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 111.32 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/google/gemma-4-31B">google/gemma-4-31B</a></td>
<td>Generative</td>
<td>31B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 629</li><li><strong>Downloads (30d):</strong> 37,204</li></ul></details></td>
<td><details>
<summary><strong>54.8</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 121.500; normalized 0.631826. 35.0 maximum points × 0.631826 = <strong>22.1139 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 199,756.340; normalized 0.806920. 20.0 maximum points × 0.806920 = <strong>16.1384 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 2,166.125; normalized 0.733898. 10.0 maximum points × 0.733898 = <strong>7.3390 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.002; normalized 0.001630. 15.0 maximum points × 0.001630 = <strong>0.0244 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 12.209; normalized 0.460378. 20.0 maximum points × 0.460378 = <strong>9.2076 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 54.8233. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 5,925,953.200. <strong>Age-adjusted family download proxy:</strong> 199,756.340.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 277.84 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct">meta-llama/Meta-Llama-3-8B-Instruct</a></td>
<td>Generative</td>
<td>8B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation</p><p>Architecture: Dense; Single-modality inputs; Using Hub-reported model size from stored tensor elements</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 7,312</li><li><strong>Downloads (30d):</strong> 557,438</li></ul></details></td>
<td><details>
<summary><strong>53.9</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 120.000; normalized 0.630207. 35.0 maximum points × 0.630207 = <strong>22.0573 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 24,348.895; normalized 0.667777. 20.0 maximum points × 0.667777 = <strong>13.3555 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 8,037.048; normalized 0.859138. 10.0 maximum points × 0.859138 = <strong>8.5914 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000000. 15.0 maximum points × 0.000000 = <strong>0.0000 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 14.940; normalized 0.493898. 20.0 maximum points × 0.493898 = <strong>9.8780 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 53.8821. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 722,012.356. <strong>Age-adjusted family download proxy:</strong> 24,348.895.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 971.20 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/thinkingmachines/Inkling-2-Small">thinkingmachines/Inkling-2-Small</a></td>
<td>Generative</td>
<td>594B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 17B active parameters per token (publisher-reported); Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 743</li><li><strong>Downloads (30d):</strong> 238,404</li></ul></details></td>
<td><details>
<summary><strong>53.8</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 48.000; normalized 0.511418. 35.0 maximum points × 0.511418 = <strong>17.8996 points</strong>. Cohort maximum input: 2,017.000.</li>
<li><strong>Family download activity:</strong> input 10,216.521; normalized 0.610361. 20.0 maximum points × 0.610361 = <strong>12.2072 points</strong>. Cohort maximum input: 3,705,147.110.</li>
<li><strong>Family likes:</strong> input 807.500; normalized 0.639693. 10.0 maximum points × 0.639693 = <strong>6.3969 points</strong>. Cohort maximum input: 35,109.025.</li>
<li><strong>Recency:</strong> input 0.399; normalized 0.398905. 15.0 maximum points × 0.398905 = <strong>5.9836 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 22.952; normalized 0.566537. 20.0 maximum points × 0.566537 = <strong>11.3307 points</strong>. Cohort maximum input: 271.069.</li>
</ul>
<p><strong>Total:</strong> 53.8181. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 295,074.850. <strong>Age-adjusted family download proxy:</strong> 10,216.521.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 39.78 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<summary>Coverage warnings (31)</summary>

- Ancestor traversal stopped at eight generations; lineage may be incomplete.
- Incomplete lineage for ChaoticNeutrals/Poppy\_Porpoise-1.4-L3-8B: at least one base could not be fetched
- Incomplete lineage for Lambent/Zora-9B-v0: at least one base could not be fetched
- Incomplete lineage for Ransss/LLama-3-8b-Lexi-Iranian-Stories-PersianTherapist-Lumimaid-DARE\_TIES-Q8\_0-GGUF: at least one base could not be fetched
- Incomplete lineage for ResplendentAI/Aura\_Llama3: at least one base could not be fetched
- Incomplete lineage for ResplendentAI/Luna\_Llama3: at least one base could not be fetched
- Incomplete lineage for eulogik/prajna: at least one base could not be fetched
- Incomplete lineage for mlabonne/Daredevil-8B: at least one base could not be fetched
- Incomplete lineage for nbeerbower/llama-3-stella-8B: at least one base could not be fetched
- Incomplete lineage for nbeerbower/llama-3-stinky-8B: at least one base could not be fetched
- Incomplete lineage for unsloth/llama-3-8b-Instruct-bnb-4bit: at least one base could not be fetched
- Model profile config for Lightricks/LTX-2.5 unavailable: HTTP 403
- Model profile config for google/magenta-realtime-3 unavailable: HTTP 404
- Model profile config for google/medgemma-2-26B-A4B-it unavailable: HTTP 403
- Model profile config for google/medgemma-2-E4B-it unavailable: HTTP 403
- Model profile config for ideogram-ai/Ideogram-4.6-dev unavailable: HTTP 403
- Model profile config for ideogram-ai/Ideogram-4.6-dev-Comfy unavailable: HTTP 403
- Model profile config for meta-llama/Meta-Llama-3-8B-Instruct unavailable: HTTP 403
- Model profile config for openbmb/MiniCPM5-15B-A2.5B-GGUF unavailable: HTTP 404
- Unresolved ancestor EganAI/qwen3.5-9b-terminal-merge: HTTP 404
- Unresolved ancestor Endevor/InfinityRP-v2-8B: HTTP 404
- Unresolved ancestor Hastagaras/llama-3-8b-okay: HTTP 404
- Unresolved ancestor KingNish/KingNish-Llama3-8b: HTTP 404
- Unresolved ancestor Nitral-AI/Poppy-1.35-Phase1: HTTP 404
- Unresolved ancestor Nitral-AI/Pp-72xra1: HTTP 404
- Unresolved ancestor bunnycore/Cognitron-8B: HTTP 404
- Unresolved ancestor google/gemma-4: HTTP 404
- Unresolved ancestor meta-llama/Llama-3-8B-Instruct: HTTP 404
- Unresolved ancestor models/Undi95\_Meta-Llama-3-8B-hf: HTTP 404
- Unresolved ancestor themex1380/LLama-3-8b-Lexi-Iranian-Stories-v0.3: HTTP 404
- Unresolved ancestor themex1380/Persian-Therapist-Llama-3-8B: HTTP 404

</details>
