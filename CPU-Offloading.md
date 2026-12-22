# CPU Offloading

Audited revision: `a083904b25d3c248d81b621f02d0f2eafab3a763`.

This source review lists model computation intentionally run on the host on supported Spyre paths. It is not a runtime trace. It excludes transfers, setup, mask and cache bookkeeping, CPU reference execution, backend fallbacks, and ordinary token selection.

- Total adapters: 58
- With confirmed offloads: 54, including 1 partial review
- Without declared model offloads: 4 (6.9%)
- Unknown: 0

[[Browse by operation|CPU-Offloading-by-Operation]]

| Adapter | Configuration | Declared CPU-offloaded operations |
| --- | --- | --- |
| [bert][bert] | `BertConfig` | [`bert.masked_lm_head`][mlm-bert], [`sentence_transformers.pooling`][st-pool] |
| [bharatgen][bharatgen] | Architecture: `ParamBharatGenForCausalLM` | [`rope.rotation_lookup`][rope] — **Partial**: The compiled GQA block still calls checkpoint-defined `mlp.forward`. The pinned `modeling_parambharatgen.py` returned HTTP 401, so its CPU/device behavior could not be verified. |
| [clip][clip] | `CLIPConfig` | [`clip.embeddings`][clip-placement], [`clip.final_layer_norm`][clip-placement], [`clip.pooling`][clip-placement], [`clip.projection`][clip-placement], [`clip.vision_pre_layer_norm`][clip-placement] |
| [diffusion_gemma][diffusion_gemma] | `DiffusionGemmaConfig` | [`diffusion_gemma.canvas_refinement`][diffusion-refinement], [`diffusion_gemma.moe_experts`][diffusion-experts], [`diffusion_gemma.moe_output_merge`][diffusion-moe-merge], [`diffusion_gemma.moe_routing`][diffusion-router], [`diffusion_gemma.self_conditioning_softmax`][diffusion-conditioning], [`rope.rotation_lookup`][rope] |
| [distilbert][distilbert] | `DistilBertConfig` | [`distilbert.masked_lm_head`][mlm-distilbert], [`sentence_transformers.pooling`][st-pool] |
| [dspark_gemma4][dspark_gemma4] | `Gemma4TextConfig` | [`dspark.context_rms_norm`][draft-norm], [`dspark.logit_softcapping`][draft-softcap], [`dspark.markov_logit_correction`][draft-markov], [`rope.rotation_lookup`][rope], [`torch.nn.functional.embedding`][draft-embedding], [`torch.nn.functional.linear`][draft-linear] |
| [dspark_granite][dspark_granite] | `GraniteConfig` | [`dspark.context_rms_norm`][draft-norm], [`dspark.logit_scaling`][draft-logit-scale], [`dspark.markov_logit_correction`][draft-markov], [`rope.rotation_lookup`][rope], [`torch.nn.functional.embedding`][draft-embedding], [`torch.nn.functional.linear`][draft-linear] |
| [dspark_qwen3][dspark_qwen3] | `Qwen3Config` | [`dspark.context_rms_norm`][draft-norm], [`dspark.markov_logit_correction`][draft-markov], [`rope.rotation_lookup`][rope], [`torch.nn.functional.embedding`][draft-embedding], [`torch.nn.functional.linear`][draft-linear] |
| [embeddinggemma2][embeddinggemma2] | `EmbeddingGemma2Config`, `EmbeddingGemma2TextConfig` | [`embeddinggemma2.audio_encoder`][embedding-audio], [`embeddinggemma2.audio_projection`][embedding-audio], [`embeddinggemma2.multimodal_assembly`][embedding-assembly], [`embeddinggemma2.text_token_embedding`][embedding-token], [`gemma4.vision_patch_embedding`][gemma-patch], [`gemma4.vision_pooling`][gemma-pool], [`gemma4.vision_projection`][embedding-vision-projection], [`rope.rotation_lookup`][rope], [`rope.vision_rotation_matrices`][gemma-vision-rope], [`sentence_transformers.normalize`][st-pool], [`sentence_transformers.pooling`][st-pool] |
| [gemma2][gemma2] | `Gemma2Config` | [`rope.rotation_lookup`][rope] |
| [gemma3][gemma3] | `Gemma3Config`, `Gemma3TextConfig` | [`rope.rotation_lookup`][rope], [`sentence_transformers.pooling`][st-pool] |
| [gemma4][gemma4] | `Gemma4Config`, `Gemma4TextConfig`, `Gemma4UnifiedConfig`, `Gemma4UnifiedTextConfig` | [`rope.rotation_lookup`][rope] |
| [gemma4_mm][gemma4_mm] | `Gemma4Config`, `Gemma4UnifiedConfig` | [`gemma4.vision_padding_filter`][gemma-filter], [`gemma4.vision_patch_embedding`][gemma-patch], [`gemma4.vision_pooling`][gemma-pool], [`gemma4.vision_position_embedding`][gemma-position], [`gemma4.vision_projection`][gemma-projection], [`gemma4.vision_standardization`][gemma-standardize], [`rope.rotation_lookup`][rope], [`rope.vision_rotation_matrices`][gemma-vision-rope] |
| [gemma4_moe][gemma4_moe] | `Gemma4Config`, `Gemma4TextConfig` | [`rope.rotation_lookup`][rope] |
| [gemma4_vision][gemma4_vision] | `Gemma4VisionConfig` | [`gemma4.vision_patch_embedding`][gemma-patch], [`gemma4.vision_pooling`][gemma-pool], [`gemma4.vision_standardization`][gemma-standardize], [`rope.vision_rotation_matrices`][gemma-vision-rope] |
| [gpt2][gpt2] | `GPT2Config` | **No declared model offloads** |
| [gpt_neo][gpt_neo] | `GPTNeoConfig` | **No declared model offloads** |
| [gpt_neox][gpt_neox] | `GPTNeoXConfig` | [`rope.rotation_lookup`][rope] |
| [gpt_oss][gpt_oss] | `GptOssConfig` | [`rope.rotation_lookup`][rope] |
| [granite][granite] | `GraniteConfig` | [`rope.rotation_lookup`][rope] |
| [granite_swa][granite_swa] | `GraniteSWAConfig` | [`rope.rotation_lookup`][rope] |
| [granite_vision][granite_vision] | `Granite4VisionConfig` | [`rope.rotation_lookup`][rope] |
| [granite_vision_mm][granite_vision_mm] | `Granite4VisionConfig` | [`granite_vision.deepstack_feature_scatter`][granite-deepstack-scatter], [`granite_vision.image_feature_packing`][granite-pack], [`granite_vision.image_projection`][granite-project], [`rope.rotation_lookup`][rope] |
| [granitemoehybrid][granitemoehybrid] | `GraniteMoeHybridConfig` | [`rope.rotation_lookup`][rope] |
| [laya_backend][laya_backend] | Architecture: `LayaTypedDecisions` | [`laya.action_scoring`][laya-action], [`laya.confidence_scoring`][laya-confidence], [`laya.option_scoring`][laya-score], [`laya.type_embedding`][laya-type], [`rope.rotation_lookup`][rope] |
| [lfm2][lfm2] | `Lfm2Config` | [`rope.rotation_lookup`][rope] |
| [llama][llama] | `LlamaConfig` | [`rope.rotation_lookup`][rope] |
| [ministral][ministral] | `MinistralConfig` | [`rope.rotation_lookup`][rope] |
| [mistral][mistral] | `MistralConfig` | [`rope.rotation_lookup`][rope], [`sentence_transformers.pooling`][st-pool] |
| [mistral3][mistral3] | `Mistral3Config` | [`rope.rotation_lookup`][rope] |
| [mistral3_embed][mistral3_embed] | `Mistral3Config` | [`mistral3.image_feature_scatter`][mistral-embed-scatter], [`mistral3.multimodal_projection`][mistral-embed-project], [`mistral3.text_token_embedding`][mistral3-token], [`pixtral.patch_embedding`][mistral3-patch], [`pixtral.vision_pre_layer_norm`][mistral3-pre-norm], [`rope.rotation_lookup`][rope], [`rope.vision_rotation_matrices`][pixtral-rope], [`sentence_transformers.normalize`][mistral3-st], [`sentence_transformers.pooling`][mistral3-st] |
| [mistral3_vision_mm][mistral3_vision_mm] | `Mistral3Config` | [`mistral3.multimodal_projection`][mistral-project], [`rope.rotation_lookup`][rope], [`rope.vision_rotation_matrices`][pixtral-rope] |
| [modernbert][modernbert] | `ModernBertConfig` | [`modernbert.masked_lm_head`][mlm-modernbert], [`modernbert.question_answering_head`][qa-modernbert], [`rope.rotation_lookup`][rope], [`sentence_transformers.pooling`][st-pool] |
| [mpnet][mpnet] | `MPNetConfig` | [`mpnet.masked_lm_head`][mlm-head], [`mpnet.relative_position_bias`][mpnet-bias], [`sentence_transformers.pooling`][st-pool] |
| [muse_glimmer][muse_glimmer] | `MuseGlimmerConfig` | [`rope.rotation_lookup`][rope] |
| [muse_glimmer_mm][muse_glimmer_mm] | `MuseGlimmerConfig` | [`muse_glimmer.image_feature_scatter`][muse-image-scatter], [`muse_glimmer.vision_feature_rearrangement`][muse-vision-reorder], [`muse_glimmer.vision_patch_embedding`][muse-vision-patch], [`muse_glimmer.vision_position_embedding`][muse-vision-position], [`muse_glimmer.vision_pre_layer_norm`][muse-vision-norm], [`rope.rotation_lookup`][rope], [`rope.vision_rotation_matrices`][muse-vision-rope] |
| [olmo][olmo] | `OlmoConfig` | [`rope.rotation_lookup`][rope] |
| [olmo2][olmo2] | `Olmo2Config` | [`rope.rotation_lookup`][rope] |
| [olmoe][olmoe] | `OlmoeConfig` | [`rope.rotation_lookup`][rope] |
| [opt][opt] | `OPTConfig` | **No declared model offloads** |
| [parakeet][parakeet] | `ParakeetCTCConfig`, `ParakeetRNNTConfig`, `ParakeetTDTConfig` | [`parakeet.ctc_head`][parakeet-head-placement], [`parakeet.depthwise_convolution`][parakeet-conv], [`parakeet.relative_position_encoding`][parakeet-pos], [`parakeet.subsampling`][parakeet-sub], [`parakeet.transducer_encoder_projection`][parakeet-head-placement], [`parakeet.transducer_joint_network`][parakeet-head-placement], [`parakeet.transducer_prediction_network`][parakeet-head-placement] |
| [phi3][phi3] | `Phi3Config` | [`rope.rotation_lookup`][rope] |
| [pixtral_vision][pixtral_vision] | `PixtralVisionConfig` | [`rope.vision_rotation_matrices`][pixtral-rope] |
| [qwen2][qwen2] | `Qwen2Config` | [`rope.rotation_lookup`][rope], [`sentence_transformers.pooling`][st-pool] |
| [qwen3][qwen3] | `Qwen3Config` | [`rope.rotation_lookup`][rope], [`sentence_transformers.pooling`][st-pool] |
| [qwen3_5][qwen3_5] | `Qwen3_5Config`, `Qwen3_5TextConfig` | [`rope.rotation_lookup`][rope] |
| [qwen3_5_decision][qwen3_5_decision] | `Qwen3_5Config` | [`jev.decision_readout_gather`][jev-host-hidden], [`rope.rotation_lookup`][rope] |
| [qwen3_5_moe][qwen3_5_moe] | `Qwen3_5MoeConfig`, `Qwen3_5MoeTextConfig` | [`qwen.moe_router_projection`][qwen-router], [`qwen.moe_router_weight_normalization`][qwen-router-normalize], [`rope.rotation_lookup`][rope], [`torch.softmax`][qwen-router-softmax], [`torch.topk`][qwen-router-topk] |
| [qwen3_5_vision_mm][qwen3_5_vision_mm] | `Qwen3_5Config` | [`qwen.image_feature_scatter`][qwen-scatter], [`qwen.multimodal_position_index`][qwen-rope-index], [`qwen.multimodal_rotation_lookup`][qwen-mm-rope], [`qwen.vision_encoder`][qwen-vision], [`rope.rotation_lookup`][rope] |
| [qwen3_vl_embedding][qwen3_vl_embedding] | `Qwen3VLConfig` | [`qwen3_vl.deepstack_feature_assembly`][qwen-vl-deepstack], [`qwen3_vl.media_feature_scatter`][qwen-vl-scatter], [`qwen3_vl.text_rotation_matrices`][qwen-vl-text-rope], [`qwen3_vl.text_token_embedding`][qwen-vl-token], [`qwen3_vl.vision_deepstack_merger`][qwen-vl-deepstack-merge], [`qwen3_vl.vision_merger`][qwen-vl-merge], [`qwen3_vl.vision_patch_embedding`][qwen-vl-patch], [`qwen3_vl.vision_position_embedding`][qwen-vl-position], [`rope.vision_rotation_matrices`][qwen-vl-vision-rope] |
| [qwen4_moe][qwen4_moe] | `Qwen4MoeConfig`, `Qwen4MoeTextConfig` | [`qwen.moe_router_projection`][qwen-router], [`qwen.moe_router_weight_normalization`][qwen-router-normalize], [`qwen4.indexer_rotary_embedding`][qwen4-rope], [`qwen4.per_layer_lexical_embedding`][qwen4-ple], [`qwen4.sparse_attention_indexer`][qwen4-indexer], [`rope.rotation_lookup`][rope], [`torch.softmax`][qwen-router-softmax], [`torch.topk`][qwen-router-topk] |
| [qwen4_vision_mm][qwen4_vision_mm] | `Qwen4MoeConfig` | [`qwen.image_feature_scatter`][qwen-scatter], [`qwen.moe_router_projection`][qwen-router], [`qwen.moe_router_weight_normalization`][qwen-router-normalize], [`qwen.multimodal_position_index`][qwen-rope-index], [`qwen.multimodal_rotation_lookup`][qwen-mm-rope], [`qwen.vision_encoder`][qwen-vision], [`qwen4.indexer_rotary_embedding`][qwen4-rope], [`qwen4.per_layer_lexical_embedding`][qwen4-ple], [`qwen4.sparse_attention_indexer`][qwen4-indexer], [`rope.rotation_lookup`][rope], [`torch.softmax`][qwen-router-softmax], [`torch.topk`][qwen-router-topk] |
| [siglip][siglip] | `SiglipConfig` | [`siglip.attention_pooling`][siglip-placement], [`siglip.embedding_normalization`][siglip-placement], [`siglip.embeddings`][siglip-placement], [`siglip.final_layer_norm`][siglip-placement], [`siglip.image_text_similarity`][siglip-placement], [`siglip.text_projection`][siglip-placement] |
| [siglip_vision][siglip_vision] | `SiglipVisionConfig` | **No declared model offloads** |
| [smollm3][smollm3] | `SmolLM3Config` | [`rope.rotation_lookup`][rope] |
| [ultralytics_yolo][ultralytics_yolo] | Architectures: `YOLOv5`, `YOLO11`, `YOLO26` | [`torch.nn.functional.max_pool2d`][yolo-pool], [`ultralytics.box_decode`][yolo-head-decode], [`ultralytics.class_probability_activation`][yolo-head-decode], [`ultralytics.detection_head_assembly`][yolo-head-assembly], [`ultralytics.distribution_focal_layer`][yolo-dfl], [`ultralytics.end_to_end_detection_selection`][yolo-head-decode], [`ultralytics.psa_attention`][yolo-psa], [`ultralytics.segmentation_coefficient_assembly`][yolo-head-assembly] |
| [xlm_roberta][xlm_roberta] | `CamembertConfig`, `RobertaConfig`, `XLMRobertaConfig` | [`roberta.masked_lm_head`][mlm-head], [`sentence_transformers.pooling`][st-pool] |
| [xpress_qwen3][xpress_qwen3] | `Qwen3Config` | [`dspark.context_rms_norm`][draft-norm], [`rope.rotation_lookup`][rope], [`torch.einsum`][xpress-einsum], [`torch.nn.functional.embedding`][xpress-embedding], [`torch.nn.functional.linear`][draft-linear], [`torch.topk`][xpress-topk], [`xpress.draft_score_refinement`][xpress-einsum] |

## Scope notes

- `rope.rotation_lookup` is the host lookup on the non-frozen path. Three-axis Qwen vision lookup has a separate entry. Dense Qwen3.5 DeltaNet runs on Spyre: the eager host convolution and recurrence in the reference branch are not counted.
- Qwen4 sparse indexer work is conditional: dense attention bypasses it. The listed Qwen MoE routing operations are the single-token decode path, not expert execution on the CPU.
- SentenceTransformers entries describe supported embedding paths only. Saved pooling, normalization, and other optional modules vary by checkpoint. Custom checkpoint module inventories and unverified downstream operations were not inferred.
- For EmbeddingGemma 2, image and video frames use the same vision frontend and projection. The audio tower and projection run on CPU when audio is provided. The [audited checkpoint configuration][embedding-config] disables optional vision standardization. Its [saved modules][embedding-st-modules] apply [mean pooling][embedding-st-pooling] and normalization.
- Gemma 4 multimodal generation accepts text and images; placing its optional audio modules on CPU does not mean the adapter calls them. The Qwen3.5 decision path also rejects visual inputs: it runs the linear projection on Spyre and returns scores to the host.
- The Parakeet entries after the encoder distinguish CTC from RNN-T/TDT. YOLO covers the supported Detect, Segment, and Segment26 inference heads from locked Ultralytics 8.4.201, not other task heads or external postprocessing. The CPU PSA entry is an explicit adapter-selected host module, not a Spyre backend fallback.
- The one remaining partial row is BharatGen. The adapter replaces the decoder layer forward with its shared GQA block, but calls the original MLP from that block ([call site][bharatgen-gqa-mlp]). The [checkpoint source file][bharatgen-checkpoint-code] could not be read at the identified snapshot revision. The confirmed RoPE operation still appears in both pages.

[bert]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_bert.py
[bharatgen]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_bharatgen.py
[clip]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_clip.py
[diffusion_gemma]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_diffusion_gemma.py
[distilbert]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_distilbert.py
[dspark_gemma4]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_dspark_gemma4.py
[dspark_granite]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_dspark_granite.py
[dspark_qwen3]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_dspark_qwen3.py
[embeddinggemma2]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_embeddinggemma2.py
[gemma2]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_gemma2.py
[gemma3]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_gemma3.py
[gemma4]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_gemma4.py
[gemma4_mm]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_gemma4_mm.py
[gemma4_moe]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_gemma4_moe.py
[gemma4_vision]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_gemma4_vision.py
[gpt2]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_gpt2.py
[gpt_neo]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_gpt_neo.py
[gpt_neox]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_gpt_neox.py
[gpt_oss]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_gpt_oss.py
[granite]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_granite.py
[granite_swa]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_granite_swa.py
[granite_vision]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_granite_vision.py
[granite_vision_mm]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_granite_vision_mm.py
[granitemoehybrid]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_granitemoehybrid.py
[laya_backend]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/laya_backend.py
[lfm2]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_lfm2.py
[llama]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_llama.py
[ministral]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_ministral.py
[mistral]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_mistral.py
[mistral3]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_mistral3.py
[mistral3_embed]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_mistral3_embed.py
[mistral3_vision_mm]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_mistral3_vision_mm.py
[modernbert]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_modernbert.py
[mpnet]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_mpnet.py
[muse_glimmer]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_muse_glimmer.py
[muse_glimmer_mm]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_muse_glimmer_mm.py
[olmo]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_olmo.py
[olmo2]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_olmo2.py
[olmoe]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_olmoe.py
[opt]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_opt.py
[parakeet]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_parakeet.py
[phi3]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_phi3.py
[pixtral_vision]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_pixtral_vision.py
[qwen2]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen2.py
[qwen3]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen3.py
[qwen3_5]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen3_5.py
[qwen3_5_decision]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen3_5_decision.py
[qwen3_5_moe]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen3_5_moe.py
[qwen3_5_vision_mm]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen3_5_vision_mm.py
[qwen3_vl_embedding]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen3_vl_embedding.py
[qwen4_moe]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen4_moe.py
[qwen4_vision_mm]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen4_vision_mm.py
[siglip]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_siglip.py
[siglip_vision]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_siglip_vision.py
[smollm3]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_smollm3.py
[ultralytics_yolo]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/ultralytics_yolo.py
[xlm_roberta]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_xlm_roberta.py
[xpress_qwen3]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_xpress_qwen3.py

[clip-placement]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_clip.py#L89
[diffusion-conditioning]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_diffusion_gemma.py#L561
[diffusion-experts]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_diffusion_gemma.py#L460
[diffusion-moe-merge]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_diffusion_gemma.py#L462
[diffusion-router]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_diffusion_gemma.py#L459
[draft-embedding]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_dspark_common.py#L291
[draft-linear]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_dspark_common.py#L358
[draft-norm]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_dspark_common.py#L359
[embedding-assembly]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_embeddinggemma2.py#L211
[embedding-audio]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_embeddinggemma2.py#L323
[embedding-config]: https://huggingface.co/google/embeddinggemma-2/blob/f9972ac22e696a105c482202646979e33e4b5a1e/config.json
[embedding-st-modules]: https://huggingface.co/google/embeddinggemma-2/blob/f9972ac22e696a105c482202646979e33e4b5a1e/modules.json
[embedding-st-pooling]: https://huggingface.co/google/embeddinggemma-2/blob/f9972ac22e696a105c482202646979e33e4b5a1e/1_Pooling/config.json
[embedding-token]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_embeddinggemma2.py#L308
[embedding-vision-projection]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_embeddinggemma2.py#L310
[gemma-filter]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_gemma4_mm.py#L261
[gemma-patch]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_gemma_commons.py#L492
[gemma-pool]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_gemma_commons.py#L531
[gemma-position]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_gemma4_mm.py#L233
[gemma-projection]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_gemma4_mm.py#L248
[gemma-standardize]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_gemma_commons.py#L539
[gemma-vision-rope]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_gemma_commons.py#L731
[granite-pack]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_granite_vision_mm.py#L162
[granite-project]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_granite_vision_mm.py#L160
[laya-action]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/laya_backend.py#L511
[laya-confidence]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/laya_backend.py#L490
[laya-score]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/laya_backend.py#L485
[laya-type]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/laya_backend.py#L555
[mistral-project]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_mistral3_vision_mm.py#L160
[mistral3-patch]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_pixtral_vision.py#L149
[mistral3-pre-norm]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_pixtral_vision.py#L158
[mistral3-st]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_mistral3_embed.py#L169
[mistral3-token]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_mistral3_embed.py#L120
[mlm-bert]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_common.py#L5062
[mlm-distilbert]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_common.py#L5076
[mlm-head]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_common.py#L5070
[mlm-modernbert]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_common.py#L5065
[mpnet-bias]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_mpnet.py#L137
[parakeet-conv]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_parakeet.py#L290
[parakeet-pos]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_parakeet.py#L276
[parakeet-sub]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_parakeet.py#L273
[pixtral-rope]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_pixtral_vision.py#L128
[qa-modernbert]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_common.py#L5108
[qwen-mm-rope]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_qwen_vision.py#L54
[qwen-rope-index]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_qwen_vision.py#L124
[qwen-router]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_qwen_commons.py#L255
[qwen-router-normalize]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_qwen_commons.py#L258
[qwen-router-softmax]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_qwen_commons.py#L256
[qwen-router-topk]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_qwen_commons.py#L257
[qwen-scatter]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_qwen_vision.py#L138
[qwen-vision]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_qwen_vision.py#L130
[qwen-vl-deepstack]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen3_vl_embedding.py#L190
[qwen-vl-deepstack-merge]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen3_vl_embedding.py#L344
[qwen-vl-merge]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen3_vl_embedding.py#L347
[qwen-vl-patch]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen3_vl_embedding.py#L315
[qwen-vl-position]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen3_vl_embedding.py#L316
[qwen-vl-scatter]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen3_vl_embedding.py#L407
[qwen-vl-text-rope]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen3_vl_embedding.py#L180
[qwen-vl-token]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen3_vl_embedding.py#L127
[qwen-vl-vision-rope]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen3_vl_embedding.py#L321
[qwen4-indexer]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen4_moe.py#L679
[qwen4-ple]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen4_moe.py#L639
[qwen4-rope]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_qwen4_moe.py#L633
[rope]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_common.py#L1115
[siglip-placement]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_siglip.py#L123
[st-pool]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/st_backend.py#L167
[xpress-einsum]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_xpress_qwen3.py#L683
[xpress-embedding]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_xpress_qwen3.py#L672
[xpress-topk]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_xpress_qwen3.py#L671
[yolo-dfl]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/ultralytics_yolo.py#L680
[yolo-pool]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/ultralytics_yolo.py#L300
[bharatgen-checkpoint-code]: https://huggingface.co/bharatgenai/Param-1-5B/blob/d18442936c6b2f48dab3ff5d61d607d008fc4919/modeling_parambharatgen.py
[bharatgen-gqa-mlp]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_common.py#L4192
[diffusion-refinement]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_diffusion_gemma.py#L841
[draft-logit-scale]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_dspark_common.py#L390
[draft-markov]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_dspark_common.py#L425
[draft-softcap]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/_dspark_common.py#L388
[granite-deepstack-scatter]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_granite_vision_mm.py#L219
[jev-host-hidden]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/auto_spyre_model.py#L988
[mistral-embed-project]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_mistral3_embed.py#L264
[mistral-embed-scatter]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_mistral3_embed.py#L275
[muse-image-scatter]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_muse_glimmer_mm.py#L419
[muse-vision-norm]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_muse_glimmer_mm.py#L365
[muse-vision-patch]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_muse_glimmer_mm.py#L364
[muse-vision-position]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_muse_glimmer_mm.py#L352
[muse-vision-reorder]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_muse_glimmer_mm.py#L391
[muse-vision-rope]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_muse_glimmer_mm.py#L138
[parakeet-head-placement]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_parakeet.py#L237
[yolo-head-assembly]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/ultralytics_yolo.py#L282
[yolo-head-decode]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/ultralytics_yolo.py#L233
[yolo-psa]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/ultralytics_yolo.py#L519
