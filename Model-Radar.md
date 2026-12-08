<table>
<thead><tr>
<th>Model</th>
<th>Type</th>
<th>Size</th>
<th>Arch</th>
<th>Additional info</th>
<th>Base Stats</th>
<th>Ranking score</th>
</tr></thead>
<tbody>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen4-35B-A3B">Qwen/Qwen4-35B-A3B</a></td>
<td>generative</td>
<td>35B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; coding, tool use</p><p>Architecture: MoE; 3B active parameters per token (publisher-reported); Multimodal; Stored tensors: 56.823B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 6,396</li><li><strong>Downloads (30d):</strong> 133,411</li></ul></details></td>
<td><details>
<summary><strong>97.2</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 5,486.000; normalized 1.000000. 35.0 maximum points × 1.000000 = <strong>35.0000 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 3,687,934.484; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 9,629.500; normalized 0.877588. 10.0 maximum points × 0.877588 = <strong>8.7759 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.895; normalized 0.895219. 15.0 maximum points × 0.895219 = <strong>13.4283 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 276.077; normalized 1.000000. 20.0 maximum points × 1.000000 = <strong>20.0000 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 97.2042. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 14,122,442.775. <strong>Age-adjusted family download proxy:</strong> 3,687,934.484.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 4.79 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/thinkingmachines/Inkling-2-Mini">thinkingmachines/Inkling-2-Mini</a></td>
<td>generative</td>
<td>26B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 3.4B active parameters per token (publisher-reported); Multimodal</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 4,573</li><li><strong>Downloads (30d):</strong> 368,402</li></ul></details></td>
<td><details>
<summary><strong>77.9</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 279.000; normalized 0.654437. 35.0 maximum points × 0.654437 = <strong>22.9053 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 576,854.638; normalized 0.877304. 20.0 maximum points × 0.877304 = <strong>17.5461 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 7,110.500; normalized 0.848577. 10.0 maximum points × 0.848577 = <strong>8.4858 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.617; normalized 0.617181. 15.0 maximum points × 0.617181 = <strong>9.2577 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 256.631; normalized 0.987063. 20.0 maximum points × 0.987063 = <strong>19.7413 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 77.9361. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 8,556,784.625. <strong>Age-adjusted family download proxy:</strong> 576,854.638.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 20.89 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.8-27B">Qwen/Qwen3.8-27B</a></td>
<td>generative</td>
<td>27B</td>
<td>dense</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: dense; Multimodal</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 21,134</li><li><strong>Downloads (30d):</strong> 4,291,920</li></ul></details></td>
<td><details>
<summary><strong>67.5</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 133.200; normalized 0.569019. 35.0 maximum points × 0.569019 = <strong>19.9157 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 1,011,577.498; normalized 0.914451. 20.0 maximum points × 0.914451 = <strong>18.2890 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 34,618.275; normalized 1.000000. 10.0 maximum points × 1.000000 = <strong>10.0000 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.056; normalized 0.056255. 15.0 maximum points × 0.056255 = <strong>0.8438 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 178.501; normalized 0.922815. 20.0 maximum points × 0.922815 = <strong>18.4563 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 67.5048. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 28,178,488.525. <strong>Age-adjusted family download proxy:</strong> 1,011,577.498.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 124.56 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B">openbmb/MiniCPM5-15B-A2.5B</a></td>
<td>generative</td>
<td>15B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding, tool use</p><p>Architecture: MoE; 2.5B active parameters per token (publisher-reported); Single-modality inputs</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 964</li><li><strong>Downloads (30d):</strong> 16,940</li></ul></details></td>
<td><details>
<summary><strong>64.0</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 251.500; normalized 0.642430. 35.0 maximum points × 0.642430 = <strong>22.4851 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 13,184.005; normalized 0.627412. 20.0 maximum points × 0.627412 = <strong>12.5482 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 985.000; normalized 0.659543. 10.0 maximum points × 0.659543 = <strong>6.5954 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.639; normalized 0.639182. 15.0 maximum points × 0.639182 = <strong>9.5877 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 35.277; normalized 0.638514. 20.0 maximum points × 0.638514 = <strong>12.7703 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 63.9867. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 57,927.150. <strong>Age-adjusted family download proxy:</strong> 13,184.005.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 19.37 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.8-Flash-Next">Qwen/Qwen3.8-Flash-Next</a></td>
<td>generative</td>
<td>125B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; tool use</p><p>Architecture: MoE; 6B active parameters per token (publisher-reported); Multimodal; Stored tensors: 180.000B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 7,141</li><li><strong>Downloads (30d):</strong> 634,048</li></ul></details></td>
<td><details>
<summary><strong>63.6</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 106.200; normalized 0.542929. 35.0 maximum points × 0.542929 = <strong>19.0025 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 738,173.494; normalized 0.893612. 20.0 maximum points × 0.893612 = <strong>17.8722 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 10,808.025; normalized 0.888633. 10.0 maximum points × 0.888633 = <strong>8.8863 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.087; normalized 0.087262. 15.0 maximum points × 0.087262 = <strong>1.3089 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 103.696; normalized 0.826960. 20.0 maximum points × 0.826960 = <strong>16.5392 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 63.6092. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 21,651,688.475. <strong>Age-adjusted family download proxy:</strong> 738,173.494.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 105.56 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017">deepseek-ai/DeepSeek-V4.1-Flash-1017</a></td>
<td>generative</td>
<td>763B</td>
<td>unknown</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: unknown; Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 5,473</li><li><strong>Downloads (30d):</strong> 525,780</li></ul></details></td>
<td><details>
<summary><strong>60.8</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 63.500; normalized 0.483926. 35.0 maximum points × 0.483926 = <strong>16.9374 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 114,879.973; normalized 0.770582. 20.0 maximum points × 0.770582 = <strong>15.4116 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 6,861.275; normalized 0.845164. 10.0 maximum points × 0.845164 = <strong>8.4516 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.302; normalized 0.302190. 15.0 maximum points × 0.302190 = <strong>4.5328 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 75.571; normalized 0.771336. 20.0 maximum points × 0.771336 = <strong>15.4267 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 60.7603. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 3,383,422.450. <strong>Age-adjusted family download proxy:</strong> 114,879.973.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 51.79 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/RecursiveSI/flint-v1.1">RecursiveSI/flint-v1.1</a></td>
<td>generative</td>
<td>40B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding, tool use</p><p>Architecture: MoE; 2.5B active parameters per token (publisher-reported); Single-modality inputs</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 271</li><li><strong>Downloads (30d):</strong> 3,290</li></ul></details></td>
<td><details>
<summary><strong>59.8</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 74.000; normalized 0.501442. 35.0 maximum points × 0.501442 = <strong>17.5505 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 21,412.080; normalized 0.659483. 20.0 maximum points × 0.659483 = <strong>13.1897 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 310.250; normalized 0.549226. 10.0 maximum points × 0.549226 = <strong>5.4923 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.876; normalized 0.876248. 15.0 maximum points × 0.876248 = <strong>13.1437 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 17.613; normalized 0.519864. 20.0 maximum points × 0.519864 = <strong>10.3973 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 59.7734. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 107,602.800. <strong>Age-adjusted family download proxy:</strong> 21,412.080.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 5.72 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/black-forest-labs/flung-8b">black-forest-labs/flung-8b</a></td>
<td>generative</td>
<td>8B</td>
<td>unknown</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation</p><p>Architecture: unknown; Single-modality inputs; Stored tensors: 9.032B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 332</li><li><strong>Downloads (30d):</strong> 2,217</li></ul></details></td>
<td><details>
<summary><strong>57.8</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 225.000; normalized 0.629553. 35.0 maximum points × 0.629553 = <strong>22.0343 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 2,575.765; normalized 0.519444. 20.0 maximum points × 0.519444 = <strong>10.3889 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 333.000; normalized 0.555975. 10.0 maximum points × 0.555975 = <strong>5.5597 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.922; normalized 0.921925. 15.0 maximum points × 0.921925 = <strong>13.8289 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 4.390; normalized 0.299520. 20.0 maximum points × 0.299520 = <strong>5.9904 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 57.8022. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 5,528.100. <strong>Age-adjusted family download proxy:</strong> 2,575.765.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 3.52 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-9B-Base">Qwen/Qwen3.5-9B-Base</a></td>
<td>generative</td>
<td>9B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: MoE; Multimodal</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 160</li><li><strong>Downloads (30d):</strong> 225,254</li></ul></details></td>
<td><details>
<summary><strong>57.7</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 153.900; normalized 0.585679. 35.0 maximum points × 0.585679 = <strong>20.4988 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 281,785.041; normalized 0.829922. 20.0 maximum points × 0.829922 = <strong>16.5984 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 4,335.858; normalized 0.801260. 10.0 maximum points × 0.801260 = <strong>8.0126 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001406. 15.0 maximum points × 0.001406 = <strong>0.0211 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 32.831; normalized 0.626100. 20.0 maximum points × 0.626100 = <strong>12.5220 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 57.6529. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 8,298,318.242. <strong>Age-adjusted family download proxy:</strong> 281,785.041.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 284.23 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/google/gemma-4-E4B">google/gemma-4-E4B</a></td>
<td>generative</td>
<td>5B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> Multimodal generation; supported modalities need verification; reasoning, coding, tool use</p><p>Architecture: MoE; 3.8B active parameters per token (publisher-reported); Multimodal; Stored tensors: 7.996B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 536</li><li><strong>Downloads (30d):</strong> 359,303</li></ul></details></td>
<td><details>
<summary><strong>57.2</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 402.300; normalized 0.696816. 35.0 maximum points × 0.696816 = <strong>24.3886 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 158,202.044; normalized 0.791745. 20.0 maximum points × 0.791745 = <strong>15.8349 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 1,676.750; normalized 0.710399. 10.0 maximum points × 0.710399 = <strong>7.1040 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.002; normalized 0.001548. 15.0 maximum points × 0.001548 = <strong>0.0232 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 15.086; normalized 0.493918. 20.0 maximum points × 0.493918 = <strong>9.8784 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 57.2290. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 4,732,102.850. <strong>Age-adjusted family download proxy:</strong> 158,202.044.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 280.07 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">moonshotai/Kimi-K3.1-Pro</a></td>
<td>generative</td>
<td>2.8T</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 2800B active parameters per token (publisher-reported); Multimodal</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 1,925</li><li><strong>Downloads (30d):</strong> 139,722</li></ul></details></td>
<td><details>
<summary><strong>52.6</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 38.500; normalized 0.426974. 35.0 maximum points × 0.426974 = <strong>14.9441 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 9,591.237; normalized 0.606373. 20.0 maximum points × 0.606373 = <strong>12.1275 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 2,103.250; normalized 0.732070. 10.0 maximum points × 0.732070 = <strong>7.3207 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.438; normalized 0.438005. 15.0 maximum points × 0.438005 = <strong>6.5701 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 25.350; normalized 0.581669. 20.0 maximum points × 0.581669 = <strong>11.6334 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 52.5957. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 207,103.350. <strong>Age-adjusted family download proxy:</strong> 9,591.237.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 35.73 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/zai-org/GLM-5.3-Flash">zai-org/GLM-5.3-Flash</a></td>
<td>generative</td>
<td>321B</td>
<td>unknown</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: unknown; 18B active parameters per token (publisher-reported); Multimodal; Using Hub-reported model size from stored tensor elements; Quantized checkpoint: Hub-displayed size may differ from the logical parameter count because of packing/scales</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 3,244</li><li><strong>Downloads (30d):</strong> 5,482,947</li></ul></details></td>
<td><details>
<summary><strong>51.6</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 26.000; normalized 0.382786. 35.0 maximum points × 0.382786 = <strong>13.3975 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 231,652.383; normalized 0.816966. 20.0 maximum points × 0.816966 = <strong>16.3393 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 4,265.000; normalized 0.799684. 10.0 maximum points × 0.799684 = <strong>7.9968 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.089; normalized 0.089156. 15.0 maximum points × 0.089156 = <strong>1.3373 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 33.167; normalized 0.627859. 20.0 maximum points × 0.627859 = <strong>12.5572 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 51.6282. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 6,912,477.000. <strong>Age-adjusted family download proxy:</strong> 231,652.383.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 104.63 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/thinkingmachines/Inkling-2-Small">thinkingmachines/Inkling-2-Small</a></td>
<td>generative</td>
<td>594B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding, tool use</p><p>Architecture: MoE; 17B active parameters per token (publisher-reported); Multimodal</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 685</li><li><strong>Downloads (30d):</strong> 209,788</li></ul></details></td>
<td><details>
<summary><strong>51.4</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 30.000; normalized 0.398831. 35.0 maximum points × 0.398831 = <strong>13.9591 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 11,031.814; normalized 0.615627. 20.0 maximum points × 0.615627 = <strong>12.3125 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 746.500; normalized 0.633049. 10.0 maximum points × 0.633049 = <strong>6.3305 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.466; normalized 0.465670. 15.0 maximum points × 0.465670 = <strong>6.9851 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 26.490; normalized 0.589201. 20.0 maximum points × 0.589201 = <strong>11.7840 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 51.3712. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 266,185.700. <strong>Age-adjusted family download proxy:</strong> 11,031.814.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 33.08 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-4B-Base">Qwen/Qwen3.5-4B-Base</a></td>
<td>generative</td>
<td>4B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: MoE; Multimodal; Stored tensors: 4.660B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 129</li><li><strong>Downloads (30d):</strong> 293,293</li></ul></details></td>
<td><details>
<summary><strong>51.0</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 36.900; normalized 0.422171. 35.0 maximum points × 0.422171 = <strong>14.7760 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 119,575.771; normalized 0.773232. 20.0 maximum points × 0.773232 = <strong>15.4646 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 693.375; normalized 0.625996. 10.0 maximum points × 0.625996 = <strong>6.2600 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001435. 15.0 maximum points × 0.001435 = <strong>0.0215 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 56.875; normalized 0.721565. 20.0 maximum points × 0.721565 = <strong>14.4313 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 50.9534. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 3,408,605.350. <strong>Age-adjusted family download proxy:</strong> 119,575.771.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 283.35 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3-0.6B-Base">Qwen/Qwen3-0.6B-Base</a></td>
<td>generative</td>
<td>1B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding</p><p>Architecture: MoE; Single-modality inputs</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 222</li><li><strong>Downloads (30d):</strong> 447,550</li></ul></details></td>
<td><details>
<summary><strong>50.8</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 22.500; normalized 0.366661. 35.0 maximum points × 0.366661 = <strong>12.8331 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 835,664.408; normalized 0.901816. 20.0 maximum points × 0.901816 = <strong>18.0363 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 1,873.483; normalized 0.721007. 10.0 maximum points × 0.721007 = <strong>7.2101 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000001. 15.0 maximum points × 0.000001 = <strong>0.0000 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 34.937; normalized 0.636840. 20.0 maximum points × 0.636840 = <strong>12.7368 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 50.8164. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 24,364,535.984. <strong>Age-adjusted family download proxy:</strong> 835,664.408.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 589.75 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3-4B-Base">Qwen/Qwen3-4B-Base</a></td>
<td>generative</td>
<td>4B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding</p><p>Architecture: MoE; Single-modality inputs</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 113</li><li><strong>Downloads (30d):</strong> 480,238</li></ul></details></td>
<td><details>
<summary><strong>50.3</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 41.400; normalized 0.435202. 35.0 maximum points × 0.435202 = <strong>15.2321 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 252,752.495; normalized 0.822731. 20.0 maximum points × 0.822731 = <strong>16.4546 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 566.312; normalized 0.606660. 10.0 maximum points × 0.606660 = <strong>6.0666 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.000; normalized 0.000001. 15.0 maximum points × 0.000001 = <strong>0.0000 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 32.673; normalized 0.625267. 20.0 maximum points × 0.625267 = <strong>12.5053 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 50.2586. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 7,558,922.850. <strong>Age-adjusted family download proxy:</strong> 252,752.495.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 589.75 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/Qwen/Qwen3.5-0.8B-Base">Qwen/Qwen3.5-0.8B-Base</a></td>
<td>generative</td>
<td>1B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; reasoning, coding</p><p>Architecture: MoE; Multimodal</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 137</li><li><strong>Downloads (30d):</strong> 593,523</li></ul></details></td>
<td><details>
<summary><strong>49.4</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 39.600; normalized 0.430164. 35.0 maximum points × 0.430164 = <strong>15.0557 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 84,664.944; normalized 0.750399. 20.0 maximum points × 0.750399 = <strong>15.0080 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 570.750; normalized 0.607405. 10.0 maximum points × 0.607405 = <strong>6.0741 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.001; normalized 0.001483. 15.0 maximum points × 0.001483 = <strong>0.0223 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 40.985; normalized 0.664495. 20.0 maximum points × 0.664495 = <strong>13.2899 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 49.4499. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 2,512,518.850. <strong>Age-adjusted family download proxy:</strong> 84,664.944.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 281.91 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
<p>Derivative scans were capped or incomplete; family counts are observed lower bounds.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF">soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF</a></td>
<td>generative</td>
<td>35B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; tool use</p><p>Architecture: MoE; 3B active parameters per token (publisher-reported); Multimodal</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 87</li><li><strong>Downloads (30d):</strong> 87,560</li></ul></details></td>
<td><details>
<summary><strong>47.7</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 49.000; normalized 0.454351. 35.0 maximum points × 0.454351 = <strong>15.9023 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 28,430.297; normalized 0.678231. 20.0 maximum points × 0.678231 = <strong>13.5646 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 87.000; normalized 0.428365. 10.0 maximum points × 0.428365 = <strong>4.2836 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.931; normalized 0.931314. 15.0 maximum points × 0.931314 = <strong>13.9697 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 0.000; normalized 0.000000. 20.0 maximum points × 0.000000 = <strong>0.0000 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 47.7203. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 87,560.000. <strong>Age-adjusted family download proxy:</strong> 28,430.297.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 3.08 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/openbmb/MiniCPM5-2B">openbmb/MiniCPM5-2B</a></td>
<td>generative</td>
<td>3B</td>
<td>unknown</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose text generation and conversation; reasoning, coding, tool use</p><p>Architecture: unknown; Single-modality inputs; Using Hub-reported model size from stored tensor elements</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 1,403</li><li><strong>Downloads (30d):</strong> 1,100,508</li></ul></details></td>
<td><details>
<summary><strong>47.0</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 26.550; normalized 0.385128. 35.0 maximum points × 0.385128 = <strong>13.4795 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 41,113.463; normalized 0.702626. 20.0 maximum points × 0.702626 = <strong>14.0525 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 1,571.500; normalized 0.704201. 10.0 maximum points × 0.704201 = <strong>7.0420 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.118; normalized 0.118151. 15.0 maximum points × 0.118151 = <strong>1.7723 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 18.838; normalized 0.531192. 20.0 maximum points × 0.531192 = <strong>10.6238 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 46.9701. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 1,191,738.475. <strong>Age-adjusted family download proxy:</strong> 41,113.463.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 92.44 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
<tr>
<td><a href="https://huggingface.co/unsloth/Qwen4-35B-A3B">unsloth/Qwen4-35B-A3B</a></td>
<td>generative</td>
<td>35B</td>
<td>MoE</td>
<td><details><summary>Details</summary><p><strong>Purpose:</strong> General-purpose multimodal text and image understanding; coding, tool use</p><p>Architecture: MoE; 3B active parameters per token (publisher-reported); Multimodal; Stored tensors: 56.823B elements; differs from publisher count (auxiliary modules/packing/counting conventions)</p></details></td>
<td><details><summary>Details</summary><ul><li><strong>Likes:</strong> 35</li><li><strong>Downloads (30d):</strong> 4,956</li></ul></details></td>
<td><details>
<summary><strong>46.7</strong></summary>
<p><strong>Ordering:</strong> Purpose group first, then descending score within each group. Group: general-purpose.</p>
<p>Likes and 30-day downloads in Base Stats are raw repository counters, not the ranking inputs below.</p>
<ul>
<li><strong>Trending momentum:</strong> input 34.000; normalized 0.412926. 35.0 maximum points × 0.412926 = <strong>14.4524 points</strong>. Cohort maximum input: 5,486.000.</li>
<li><strong>Family download activity:</strong> input 5,120.142; normalized 0.564868. 20.0 maximum points × 0.564868 = <strong>11.2974 points</strong>. Cohort maximum input: 3,687,934.484.</li>
<li><strong>Family likes:</strong> input 35.250; normalized 0.343512. 10.0 maximum points × 0.343512 = <strong>3.4351 points</strong>. Cohort maximum input: 34,618.275.</li>
<li><strong>Recency:</strong> input 0.904; normalized 0.904190. 15.0 maximum points × 0.904190 = <strong>13.5629 points</strong>. Age decay is used directly, without logarithmic normalization.</li>
<li><strong>Recent derivative ecosystem:</strong> input 2.045; normalized 0.197972. 20.0 maximum points × 0.197972 = <strong>3.9594 points</strong>. Cohort maximum input: 276.077.</li>
</ul>
<p><strong>Total:</strong> 46.7072. The total uses unrounded normalized signals; displayed values are rounded.</p>
<p>Except recency, normalization is ln(1 + input) / ln(1 + cohort maximum) across 40 ranked checkpoints. A zero cohort maximum produces a zero normalized signal.</p>
<p><strong>Download calculation:</strong> each repository contributes its 30-day downloads / max(1, min(repository age in days, 30)). Unknown ages use 30. The base contributes fully; derivatives are weighted by relation and split equally across their resolved base roots. Each derivative uses its own age. This is an estimated activity proxy, not measured daily downloads.</p>
<p>Derivative weights: quantized 0.35; adapter 0.80; fine-tune 1.00; merge 0.50; unknown 0.60.</p>
<p><strong>Weighted family downloads (30d):</strong> 13,032.800. <strong>Age-adjusted family download proxy:</strong> 5,120.142.</p>
<p><strong>Other inputs:</strong> family likes add 25% of derivative likes with lineage credit split across roots. Momentum is the maximum of base trending and 90% of derivative trending with the same lineage split. Recency is 2 raised to (-repository age / 30); this family's first official repository is approximately 4.36 days old. The ecosystem input measures recent adoption across external derivative publishers.</p>
</details></td>
</tr>
</tbody>
</table>

<details>
<summary>Ranking and interpretation</summary>

- Model names link to Hugging Face. Sizes are rounded total parameters in billions (B) or trillions (T); active counts and quantization/counting caveats are in Additional info. Use horizontal scrolling to view all columns.
- Click a Ranking score to inspect its normalized inputs and weighted contributions. Base Stats contains raw repository likes and 30-day downloads; they do not directly determine the ranking. Additional info starts with the model's purpose. Additional info and Base Stats are also expandable and closed by default.
- Default priority: general-purpose generative models, then coding/agentic models, then other models (including embeddings), then medical, audio, video, graphics and specialized vision models. General assistants are not demoted merely for supporting multimodal inputs.
- Popularity score uses momentum (35%), download adoption (20%), likes (10%), recency (15%), and recent derivative adoption across external publishers (20%). Scores are relative to this candidate cohort, not an absolute quality measurement. Popularity rank preserves the ordering before purpose preferences.
- Downloads are Hugging Face's rolling 30-day request counters, not unique users. Likes are cumulative. Repo creation dates approximate availability, not verified release dates.
- Fine-tunes, adapters, quantizations and merges strengthen their explicitly declared base lineage. Derived-model counts are observed lower bounds; a `+` means a scan was capped or incomplete. External publishers are a diversity proxy, not verified independent people.
- Purpose, size, architecture and modality labels are inferred from publisher cards and Hub metadata. Unknown information stays unknown. Quantized tensor counts can differ from logical parameter counts.

</details>

<details>
<summary>Refresh</summary>

The Model Radar workflow is scheduled for Mondays at **06:00 UTC**. It must be merged into the default branch before scheduled or manual Actions runs are available.

[Script and usage](https://github.com/torch-spyre/hf-adapters/tree/main/utils/hot_models) · [Workflow](https://github.com/torch-spyre/hf-adapters/actions/workflows/model-radar.yml) · [Hugging Face download-counter semantics](https://huggingface.co/docs/hub/models-download-stats)

</details>

<details>
<summary>Coverage warnings (10)</summary>

- Incomplete lineage for EganAI/qwen3.5-9b-terminal-merge: at least one base could not be fetched
- Incomplete lineage for eulogik/prajna: at least one base could not be fetched
- Model profile card for yl4579/StyleTTS2-LJSpeech unavailable: HTTP 404
- Unresolved ancestor darkc0de/Qwen3.5-9B-heretic: HTTP 404
- Unresolved ancestor google/gemma-4: HTTP 404
- Unresolved ancestor llmfan46/Qwen3.5-9B-ultimate-irrefusable-heretic: HTTP 404
- Unresolved ancestor llmfan46/Qwen3.5-9B-ultra-heretic: HTTP 404
- Unresolved ancestor lugman-madhiai/Qwen3.5-9B-MHS-Interleaved: HTTP 404
- Unresolved ancestor osirisbrain/OsirisCortex-v6: HTTP 404
- Unresolved ancestor zenlm/zen4: HTTP 404

</details>
