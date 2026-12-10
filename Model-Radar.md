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
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; coding, tool use</p><p>Architecture: MoE; 3B active parameters per token (publisher-reported); Multimodal; Stored tensors: 56.823B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 7,714</li><li><strong>Downloads (30d):</strong> 214,555</li></ul></details></td>
<td><details>
<summary><strong>96.7</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 6,274.000; normalized 1.000000. 35.0 maximum points × 1.000000 = <strong>35.0000 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 4,001,174.461; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 13,006.542; normalized 0.905546. 10.0 maximum points × 0.905546 = <strong>9.0555 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.843; normalized 0.843034. 15.0 maximum points × 0.843034 = <strong>12.6455 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 299.659; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 96.7010. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 24,510,302.000. <strong>Age-adjusted family download proxy:</strong> 4,001,174.461.</p>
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
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 302.000; normalized 0.653422. 35.0 maximum points × 0.653422 = <strong>22.8698 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 578,107.479; normalized 0.872742. 20.0 maximum points × 0.872742 = <strong>17.4548 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 6,799.250; normalized 0.843549. 10.0 maximum points × 0.843549 = <strong>8.4355 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.581; normalized 0.581204. 15.0 maximum points × 0.581204 = <strong>8.7181 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 266.625; normalized 0.979602. 20.0 maximum points × 0.979602 = <strong>19.5920 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 77.0702. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 10,133,214.400. <strong>Age-adjusted family download proxy:</strong> 578,107.479.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 23.49 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 134.100; normalized 0.561051. 35.0 maximum points × 0.561051 = <strong>19.6368 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 1,032,073.589; normalized 0.910866. 20.0 maximum points × 0.910866 = <strong>18.2173 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 34,939.775; normalized 1.000000. 10.0 maximum points × 1.000000 = <strong>10.0000 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.053; normalized 0.052976. 15.0 maximum points × 0.052976 = <strong>0.7946 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 187.887; normalized 0.918537. 20.0 maximum points × 0.918537 = <strong>18.3707 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 67.0195. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 28,030,538.600. <strong>Age-adjusted family download proxy:</strong> 1,032,073.589.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 127.16 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 572.000; normalized 0.726286. 35.0 maximum points × 0.726286 = <strong>25.4200 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 11,262.696; normalized 0.613688. 20.0 maximum points × 0.613688 = <strong>12.2738 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 1,223.750; normalized 0.679688. 10.0 maximum points × 0.679688 = <strong>6.7969 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.602; normalized 0.601922. 15.0 maximum points × 0.601922 = <strong>9.0288 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 44.732; normalized 0.669962. 20.0 maximum points × 0.669962 = <strong>13.3992 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 66.9187. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 89,484.200. <strong>Age-adjusted family download proxy:</strong> 11,262.696.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 21.97 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Amazon-FMR/Ergo-bf16">Amazon-FMR/Ergo-bf16</a></td>
<td>Generative</td>
<td>1.1T</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> Software engineering, coding and agentic workflows</p><p>Architecture: MoE; 55B active parameters per token (publisher-reported); Single-modality inputs</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 148</li><li><strong>Downloads (30d):</strong> 5,477</li></ul></details></td>
<td><details>
<summary><strong>66.2</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 543.600; normalized 0.720473. 35.0 maximum points × 0.720473 = <strong>25.2166 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 6,948.426; normalized 0.581921. 20.0 maximum points × 0.581921 = <strong>11.6384 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 1,048.750; normalized 0.664949. 10.0 maximum points × 0.664949 = <strong>6.6495 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.680; normalized 0.680307. 15.0 maximum points × 0.680307 = <strong>10.2046 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 34.676; normalized 0.626443. 20.0 maximum points × 0.626443 = <strong>12.5289 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 66.2379. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 61,927.450. <strong>Age-adjusted family download proxy:</strong> 6,948.426.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 16.67 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 112.000; normalized 0.540623. 35.0 maximum points × 0.540623 = <strong>18.9218 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 109,294.082; normalized 0.763171. 20.0 maximum points × 0.763171 = <strong>15.2634 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 7,082.525; normalized 0.847451. 10.0 maximum points × 0.847451 = <strong>8.4745 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.285; normalized 0.284574. 15.0 maximum points × 0.284574 = <strong>4.2686 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 76.942; normalized 0.763405. 20.0 maximum points × 0.763405 = <strong>15.2681 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 62.1965. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 3,212,359.100. <strong>Age-adjusted family download proxy:</strong> 109,294.082.</p>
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
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 84.000; normalized 0.508061. 35.0 maximum points × 0.508061 = <strong>17.7821 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 755,100.016; normalized 0.890312. 20.0 maximum points × 0.890312 = <strong>17.8062 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 10,977.525; normalized 0.889335. 10.0 maximum points × 0.889335 = <strong>8.8933 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.082; normalized 0.082175. 15.0 maximum points × 0.082175 = <strong>1.2326 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 98.874; normalized 0.806857. 20.0 maximum points × 0.806857 = <strong>16.1371 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 61.8515. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 22,308,448.150. <strong>Age-adjusted family download proxy:</strong> 755,100.016.</p>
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
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 80.000; normalized 0.502548. 35.0 maximum points × 0.502548 = <strong>17.5892 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 16,048.990; normalized 0.636982. 20.0 maximum points × 0.636982 = <strong>12.7396 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 480.500; normalized 0.590447. 10.0 maximum points × 0.590447 = <strong>5.9045 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.825; normalized 0.825169. 15.0 maximum points × 0.825169 = <strong>12.3775 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 18.354; normalized 0.519264. 20.0 maximum points × 0.519264 = <strong>10.3853 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 58.9961. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 121,409.150. <strong>Age-adjusted family download proxy:</strong> 16,048.990.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 8.32 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 282.000; normalized 0.645612. 35.0 maximum points × 0.645612 = <strong>22.5964 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 1,651.166; normalized 0.487422. 20.0 maximum points × 0.487422 = <strong>9.7484 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 521.000; normalized 0.598167. 10.0 maximum points × 0.598167 = <strong>5.9817 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.868; normalized 0.868184. 15.0 maximum points × 0.868184 = <strong>13.0228 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 7.274; normalized 0.370327. 20.0 maximum points × 0.370327 = <strong>7.4065 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 58.7558. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 8,252.050. <strong>Age-adjusted family download proxy:</strong> 1,651.166.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 6.12 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-9B-Base">Qwen/Qwen3.5-9B-Base</a></td>
<td>Generative</td>
<td>9B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: Dense; Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 163</li><li><strong>Downloads (30d):</strong> 212,154</li></ul></details></td>
<td><details>
<summary><strong>58.7</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 215.100; normalized 0.614769. 35.0 maximum points × 0.614769 = <strong>21.5169 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 270,458.515; normalized 0.822773. 20.0 maximum points × 0.822773 = <strong>16.4555 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 4,365.136; normalized 0.801195. 10.0 maximum points × 0.801195 = <strong>8.0120 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001324. 15.0 maximum points × 0.001324 = <strong>0.0199 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 36.771; normalized 0.636447. 20.0 maximum points × 0.636447 = <strong>12.7289 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 58.7331. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 8,027,593.892. <strong>Age-adjusted family download proxy:</strong> 270,458.515.</p>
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
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 28.800; normalized 0.388195. 35.0 maximum points × 0.388195 = <strong>13.5868 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 635,183.967; normalized 0.878936. 20.0 maximum points × 0.878936 = <strong>17.5787 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 1,480.000; normalized 0.697848. 10.0 maximum points × 0.697848 = <strong>6.9785 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000012. 15.0 maximum points × 0.000012 = <strong>0.0002 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 147.377; normalized 0.876232. 20.0 maximum points × 0.876232 = <strong>17.5246 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 55.6689. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 18,898,542.625. <strong>Age-adjusted family download proxy:</strong> 635,183.967.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 492.05 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 88.000; normalized 0.513320. 35.0 maximum points × 0.513320 = <strong>17.9662 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 9,172.131; normalized 0.600183. 20.0 maximum points × 0.600183 = <strong>12.0037 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 2,193.250; normalized 0.735426. 10.0 maximum points × 0.735426 = <strong>7.3543 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.412; normalized 0.412472. 15.0 maximum points × 0.412472 = <strong>6.1871 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 23.909; normalized 0.563486. 20.0 maximum points × 0.563486 = <strong>11.2697 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 54.7809. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 221,361.350. <strong>Age-adjusted family download proxy:</strong> 9,172.131.</p>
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
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 66.150; normalized 0.481104. 35.0 maximum points × 0.481104 = <strong>16.8386 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 137,836.977; normalized 0.778434. 20.0 maximum points × 0.778434 = <strong>15.5687 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 810.042; normalized 0.640288. 10.0 maximum points × 0.640288 = <strong>6.4029 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001351. 15.0 maximum points × 0.001351 = <strong>0.0203 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 59.326; normalized 0.718504. 20.0 maximum points × 0.718504 = <strong>14.3701 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 53.2005. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,021,925.258. <strong>Age-adjusted family download proxy:</strong> 137,836.977.</p>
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
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 171.900; normalized 0.589263. 35.0 maximum points × 0.589263 = <strong>20.6242 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 158,439.411; normalized 0.787597. 20.0 maximum points × 0.787597 = <strong>15.7519 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 1,949.750; normalized 0.724182. 10.0 maximum points × 0.724182 = <strong>7.2418 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001457. 15.0 maximum points × 0.001457 = <strong>0.0219 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 14.158; normalized 0.476436. 20.0 maximum points × 0.476436 = <strong>9.5287 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 53.1686. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,746,326.200. <strong>Age-adjusted family download proxy:</strong> 158,439.411.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 282.67 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/thinkingmachines/Inkling-2-Small">thinkingmachines/Inkling-2-Small</a></td>
<td>Generative</td>
<td>594B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 17B active parameters per token (publisher-reported); Multimodal</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 700</li><li><strong>Downloads (30d):</strong> 223,010</li></ul></details></td>
<td><details>
<summary><strong>52.0</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 45.000; normalized 0.437843. 35.0 maximum points × 0.437843 = <strong>15.3245 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 11,016.188; normalized 0.612232. 20.0 maximum points × 0.612232 = <strong>12.2446 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 763.000; normalized 0.634577. 10.0 maximum points × 0.634577 = <strong>6.3458 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.439; normalized 0.438525. 15.0 maximum points × 0.438525 = <strong>6.5779 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 25.788; normalized 0.576231. 20.0 maximum points × 0.576231 = <strong>11.5246 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 52.0174. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 285,298.250. <strong>Age-adjusted family download proxy:</strong> 11,016.188.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 35.68 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 27.900; normalized 0.384688. 35.0 maximum points × 0.384688 = <strong>13.4641 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 225,700.201; normalized 0.810873. 20.0 maximum points × 0.810873 = <strong>16.2175 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 4,285.000; normalized 0.799425. 10.0 maximum points × 0.799425 = <strong>7.9942 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.084; normalized 0.083959. 15.0 maximum points × 0.083959 = <strong>1.2594 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 32.351; normalized 0.614633. 20.0 maximum points × 0.614633 = <strong>12.2927 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 51.2278. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 6,745,305.100. <strong>Age-adjusted family download proxy:</strong> 225,700.201.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 107.23 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct">meta-llama/Meta-Llama-3-8B-Instruct</a></td>
<td>Generative</td>
<td>70B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation</p><p>Architecture: Dense; Single-modality inputs; Stored tensors: 8.030B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 7,014</li><li><strong>Downloads (30d):</strong> 558,575</li></ul></details></td>
<td><details>
<summary><strong>49.8</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 94.000; normalized 0.520781. 35.0 maximum points × 0.520781 = <strong>18.2273 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 24,585.037; normalized 0.665035. 20.0 maximum points × 0.665035 = <strong>13.3007 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 7,764.077; normalized 0.856232. 10.0 maximum points × 0.856232 = <strong>8.5623 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000000. 15.0 maximum points × 0.000000 = <strong>0.0000 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 14.858; normalized 0.484342. 20.0 maximum points × 0.484342 = <strong>9.6868 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 49.7772. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 722,225.670. <strong>Age-adjusted family download proxy:</strong> 24,585.037.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 967.11 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 126.000; normalized 0.553980. 35.0 maximum points × 0.553980 = <strong>19.3893 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 7,848.960; normalized 0.589936. 20.0 maximum points × 0.589936 = <strong>11.7987 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 357.250; normalized 0.562183. 10.0 maximum points × 0.562183 = <strong>5.6218 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.602; normalized 0.602021. 15.0 maximum points × 0.602021 = <strong>9.0303 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 1.474; normalized 0.158754. 20.0 maximum points × 0.158754 = <strong>3.1751 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 49.0153. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 169,212.850. <strong>Age-adjusted family download proxy:</strong> 7,848.960.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 21.96 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/meta-llama/Llama-3.1-8B">meta-llama/Llama-3.1-8B</a></td>
<td>Generative</td>
<td>8B</td>
<td>Dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation</p><p>Architecture: Dense; Single-modality inputs; Using Hub-reported model size from stored tensor elements</p><p><strong>Raw stats:</strong></p><ul><li><strong>Likes:</strong> 2,959</li><li><strong>Downloads (30d):</strong> 386,047</li></ul></details></td>
<td><details>
<summary><strong>48.2</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 44.100; normalized 0.435583. 35.0 maximum points × 0.435583 = <strong>15.2454 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 156,548.554; normalized 0.786808. 20.0 maximum points × 0.786808 = <strong>15.7362 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 6,349.333; normalized 0.837006. 10.0 maximum points × 0.837006 = <strong>8.3701 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000000. 15.0 maximum points × 0.000000 = <strong>0.0000 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 11.375; normalized 0.440884. 20.0 maximum points × 0.440884 = <strong>8.8177 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 48.1693. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,686,562.825. <strong>Age-adjusted family download proxy:</strong> 156,548.554.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 878.57 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<summary><strong>46.9</strong></summary>
<p><strong>Ordering:</strong> Priority tier first, then descending score within each tier. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Info are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 34.650; normalized 0.408693. 35.0 maximum points × 0.408693 = <strong>14.3043 points</strong>. Cohort maximum input: 6,274.000.</li>
<li><strong>Family download activity:</strong> input 176,413.626; normalized 0.794666. 20.0 maximum points × 0.794666 = <strong>15.8933 points</strong>. Cohort maximum input: 4,001,174.461.</li>
<li><strong>Family likes:</strong> input 2,079.000; normalized 0.730315. 10.0 maximum points × 0.730315 = <strong>7.3031 points</strong>. Cohort maximum input: 34,939.775.</li>
<li><strong>Recency:</strong> input 0.002; normalized 0.001791. 15.0 maximum points × 0.001791 = <strong>0.0269 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 13.456; normalized 0.468129. 20.0 maximum points × 0.468129 = <strong>9.3626 points</strong>. Cohort maximum input: 299.659.</li>
</ul>
<p><strong>Total:</strong> 46.8902. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 5,281,162.567. <strong>Age-adjusted family download proxy:</strong> 176,413.626.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 273.74 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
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
<summary>Coverage warnings (33)</summary>

- Incomplete lineage for ChaoticNeutrals/Poppy\_Porpoise-1.4-L3-8B: at least one base could not be fetched
- Incomplete lineage for LibraxisAI/Qwen3.5-VL-122B-A10B-mlx-crk-mxfp4: at least one base could not be fetched
- Incomplete lineage for LibraxisAI/Qwen3.5-VL-122B-A10B-mlx-crk-nvfp4: at least one base could not be fetched
- Incomplete lineage for Ransss/LLama-3-8b-Lexi-Iranian-Stories-PersianTherapist-Lumimaid-DARE\_TIES-Q8\_0-GGUF: at least one base could not be fetched
- Incomplete lineage for ResplendentAI/Aura\_Llama3: at least one base could not be fetched
- Incomplete lineage for ResplendentAI/Luna\_Llama3: at least one base could not be fetched
- Incomplete lineage for eulogik/prajna: at least one base could not be fetched
- Incomplete lineage for foobarbif/Qwen4-35B-A3B-16GB-GGUF: at least one base could not be fetched
- Incomplete lineage for jaspionjader/test-18: at least one base could not be fetched
- Incomplete lineage for jaspionjader/test-19: at least one base could not be fetched
- Incomplete lineage for unsloth/llama-3-8b-Instruct-bnb-4bit: at least one base could not be fetched
- Model profile config for Lightricks/LTX-2.5 unavailable: HTTP 403
- Model profile config for google/magenta-realtime-3 unavailable: HTTP 404
- Model profile config for google/medgemma-2-26B-A4B-it unavailable: HTTP 403
- Model profile config for google/medgemma-2-E4B-it unavailable: HTTP 403
- Model profile config for ideogram-ai/Ideogram-4.6-dev unavailable: HTTP 403
- Model profile config for ideogram-ai/Ideogram-4.6-dev-Comfy unavailable: HTTP 403
- Model profile config for meta-llama/Llama-3.1-8B unavailable: HTTP 403
- Model profile config for meta-llama/Meta-Llama-3-8B-Instruct unavailable: HTTP 403
- Model profile config for openbmb/MiniCPM5-15B-A2.5B-GGUF unavailable: HTTP 404
- Model profile config for soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF unavailable: HTTP 404
- Unresolved ancestor Nitral-AI/Poppy-1.35-Phase1: HTTP 404
- Unresolved ancestor Nitral-AI/Pp-72xra1: HTTP 404
- Unresolved ancestor dealignai/Qwen3.5-VL-122B-A10B-8bit-MLX-CRACK: HTTP 404
- Unresolved ancestor google/gemma-4: HTTP 404
- Unresolved ancestor incoai/Qwen4-35B-A3B-DFlash-2: HTTP 404
- Unresolved ancestor jaspionjader/test-15: HTTP 404
- Unresolved ancestor jaspionjader/test-16: HTTP 404
- Unresolved ancestor jaspionjader/test-17: HTTP 404
- Unresolved ancestor meta-llama/Llama-3-8B-Instruct: HTTP 404
- Unresolved ancestor models/Undi95\_Meta-Llama-3-8B-hf: HTTP 404
- Unresolved ancestor themex1380/LLama-3-8b-Lexi-Iranian-Stories-v0.3: HTTP 404
- Unresolved ancestor themex1380/Persian-Therapist-Llama-3-8B: HTTP 404

</details>
