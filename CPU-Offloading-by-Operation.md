# CPU Offloading by Operation

Audited revision: `a083904b25d3c248d81b621f02d0f2eafab3a763`.

Counts are distinct adapters with a confirmed source finding, including findings from partial reviews—not runtime calls. Operation evidence and configuration details are on the adapter page.

[[Browse by adapter|CPU-Offloading]]

| Operation | Adapter count | Adapters |
| --- | ---: | --- |
| `rope.rotation_lookup` | 43 | [bharatgen][bharatgen], [diffusion_gemma][diffusion_gemma], [dspark_gemma4][dspark_gemma4], [dspark_granite][dspark_granite], [dspark_qwen3][dspark_qwen3], [embeddinggemma2][embeddinggemma2], [gemma2][gemma2], [gemma3][gemma3], [gemma4][gemma4], [gemma4_mm][gemma4_mm], [gemma4_moe][gemma4_moe], [gpt_neox][gpt_neox], [gpt_oss][gpt_oss], [granite][granite], [granite_swa][granite_swa], [granite_vision][granite_vision], [granite_vision_mm][granite_vision_mm], [granitemoehybrid][granitemoehybrid], [laya_backend][laya_backend], [lfm2][lfm2], [llama][llama], [ministral][ministral], [mistral][mistral], [mistral3][mistral3], [mistral3_embed][mistral3_embed], [mistral3_vision_mm][mistral3_vision_mm], [modernbert][modernbert], [muse_glimmer][muse_glimmer], [muse_glimmer_mm][muse_glimmer_mm], [olmo][olmo], [olmo2][olmo2], [olmoe][olmoe], [phi3][phi3], [qwen2][qwen2], [qwen3][qwen3], [qwen3_5][qwen3_5], [qwen3_5_decision][qwen3_5_decision], [qwen3_5_moe][qwen3_5_moe], [qwen3_5_vision_mm][qwen3_5_vision_mm], [qwen4_moe][qwen4_moe], [qwen4_vision_mm][qwen4_vision_mm], [smollm3][smollm3], [xpress_qwen3][xpress_qwen3] |
| `sentence_transformers.pooling` | 11 | [bert][bert], [distilbert][distilbert], [embeddinggemma2][embeddinggemma2], [gemma3][gemma3], [mistral][mistral], [mistral3_embed][mistral3_embed], [modernbert][modernbert], [mpnet][mpnet], [qwen2][qwen2], [qwen3][qwen3], [xlm_roberta][xlm_roberta] |
| `rope.vision_rotation_matrices` | 8 | [embeddinggemma2][embeddinggemma2], [gemma4_mm][gemma4_mm], [gemma4_vision][gemma4_vision], [mistral3_embed][mistral3_embed], [mistral3_vision_mm][mistral3_vision_mm], [muse_glimmer_mm][muse_glimmer_mm], [pixtral_vision][pixtral_vision], [qwen3_vl_embedding][qwen3_vl_embedding] |
| `dspark.context_rms_norm` | 4 | [dspark_gemma4][dspark_gemma4], [dspark_granite][dspark_granite], [dspark_qwen3][dspark_qwen3], [xpress_qwen3][xpress_qwen3] |
| `torch.nn.functional.embedding` | 4 | [dspark_gemma4][dspark_gemma4], [dspark_granite][dspark_granite], [dspark_qwen3][dspark_qwen3], [xpress_qwen3][xpress_qwen3] |
| `torch.nn.functional.linear` | 4 | [dspark_gemma4][dspark_gemma4], [dspark_granite][dspark_granite], [dspark_qwen3][dspark_qwen3], [xpress_qwen3][xpress_qwen3] |
| `torch.topk` | 4 | [qwen3_5_moe][qwen3_5_moe], [qwen4_moe][qwen4_moe], [qwen4_vision_mm][qwen4_vision_mm], [xpress_qwen3][xpress_qwen3] |
| `dspark.markov_logit_correction` | 3 | [dspark_gemma4][dspark_gemma4], [dspark_granite][dspark_granite], [dspark_qwen3][dspark_qwen3] |
| `gemma4.vision_patch_embedding` | 3 | [embeddinggemma2][embeddinggemma2], [gemma4_mm][gemma4_mm], [gemma4_vision][gemma4_vision] |
| `gemma4.vision_pooling` | 3 | [embeddinggemma2][embeddinggemma2], [gemma4_mm][gemma4_mm], [gemma4_vision][gemma4_vision] |
| `qwen.moe_router_projection` | 3 | [qwen3_5_moe][qwen3_5_moe], [qwen4_moe][qwen4_moe], [qwen4_vision_mm][qwen4_vision_mm] |
| `qwen.moe_router_weight_normalization` | 3 | [qwen3_5_moe][qwen3_5_moe], [qwen4_moe][qwen4_moe], [qwen4_vision_mm][qwen4_vision_mm] |
| `torch.softmax` | 3 | [qwen3_5_moe][qwen3_5_moe], [qwen4_moe][qwen4_moe], [qwen4_vision_mm][qwen4_vision_mm] |
| `gemma4.vision_projection` | 2 | [embeddinggemma2][embeddinggemma2], [gemma4_mm][gemma4_mm] |
| `gemma4.vision_standardization` | 2 | [gemma4_mm][gemma4_mm], [gemma4_vision][gemma4_vision] |
| `mistral3.multimodal_projection` | 2 | [mistral3_embed][mistral3_embed], [mistral3_vision_mm][mistral3_vision_mm] |
| `qwen.image_feature_scatter` | 2 | [qwen3_5_vision_mm][qwen3_5_vision_mm], [qwen4_vision_mm][qwen4_vision_mm] |
| `qwen.multimodal_position_index` | 2 | [qwen3_5_vision_mm][qwen3_5_vision_mm], [qwen4_vision_mm][qwen4_vision_mm] |
| `qwen.multimodal_rotation_lookup` | 2 | [qwen3_5_vision_mm][qwen3_5_vision_mm], [qwen4_vision_mm][qwen4_vision_mm] |
| `qwen.vision_encoder` | 2 | [qwen3_5_vision_mm][qwen3_5_vision_mm], [qwen4_vision_mm][qwen4_vision_mm] |
| `qwen4.indexer_rotary_embedding` | 2 | [qwen4_moe][qwen4_moe], [qwen4_vision_mm][qwen4_vision_mm] |
| `qwen4.per_layer_lexical_embedding` | 2 | [qwen4_moe][qwen4_moe], [qwen4_vision_mm][qwen4_vision_mm] |
| `qwen4.sparse_attention_indexer` | 2 | [qwen4_moe][qwen4_moe], [qwen4_vision_mm][qwen4_vision_mm] |
| `sentence_transformers.normalize` | 2 | [embeddinggemma2][embeddinggemma2], [mistral3_embed][mistral3_embed] |
| `bert.masked_lm_head` | 1 | [bert][bert] |
| `clip.embeddings` | 1 | [clip][clip] |
| `clip.final_layer_norm` | 1 | [clip][clip] |
| `clip.pooling` | 1 | [clip][clip] |
| `clip.projection` | 1 | [clip][clip] |
| `clip.vision_pre_layer_norm` | 1 | [clip][clip] |
| `diffusion_gemma.canvas_refinement` | 1 | [diffusion_gemma][diffusion_gemma] |
| `diffusion_gemma.moe_experts` | 1 | [diffusion_gemma][diffusion_gemma] |
| `diffusion_gemma.moe_output_merge` | 1 | [diffusion_gemma][diffusion_gemma] |
| `diffusion_gemma.moe_routing` | 1 | [diffusion_gemma][diffusion_gemma] |
| `diffusion_gemma.self_conditioning_softmax` | 1 | [diffusion_gemma][diffusion_gemma] |
| `distilbert.masked_lm_head` | 1 | [distilbert][distilbert] |
| `dspark.logit_scaling` | 1 | [dspark_granite][dspark_granite] |
| `dspark.logit_softcapping` | 1 | [dspark_gemma4][dspark_gemma4] |
| `embeddinggemma2.audio_encoder` | 1 | [embeddinggemma2][embeddinggemma2] |
| `embeddinggemma2.audio_projection` | 1 | [embeddinggemma2][embeddinggemma2] |
| `embeddinggemma2.multimodal_assembly` | 1 | [embeddinggemma2][embeddinggemma2] |
| `embeddinggemma2.text_token_embedding` | 1 | [embeddinggemma2][embeddinggemma2] |
| `gemma4.vision_padding_filter` | 1 | [gemma4_mm][gemma4_mm] |
| `gemma4.vision_position_embedding` | 1 | [gemma4_mm][gemma4_mm] |
| `granite_vision.deepstack_feature_scatter` | 1 | [granite_vision_mm][granite_vision_mm] |
| `granite_vision.image_feature_packing` | 1 | [granite_vision_mm][granite_vision_mm] |
| `granite_vision.image_projection` | 1 | [granite_vision_mm][granite_vision_mm] |
| `jev.decision_readout_gather` | 1 | [qwen3_5_decision][qwen3_5_decision] |
| `laya.action_scoring` | 1 | [laya_backend][laya_backend] |
| `laya.confidence_scoring` | 1 | [laya_backend][laya_backend] |
| `laya.option_scoring` | 1 | [laya_backend][laya_backend] |
| `laya.type_embedding` | 1 | [laya_backend][laya_backend] |
| `mistral3.image_feature_scatter` | 1 | [mistral3_embed][mistral3_embed] |
| `mistral3.text_token_embedding` | 1 | [mistral3_embed][mistral3_embed] |
| `modernbert.masked_lm_head` | 1 | [modernbert][modernbert] |
| `modernbert.question_answering_head` | 1 | [modernbert][modernbert] |
| `mpnet.masked_lm_head` | 1 | [mpnet][mpnet] |
| `mpnet.relative_position_bias` | 1 | [mpnet][mpnet] |
| `muse_glimmer.image_feature_scatter` | 1 | [muse_glimmer_mm][muse_glimmer_mm] |
| `muse_glimmer.vision_feature_rearrangement` | 1 | [muse_glimmer_mm][muse_glimmer_mm] |
| `muse_glimmer.vision_patch_embedding` | 1 | [muse_glimmer_mm][muse_glimmer_mm] |
| `muse_glimmer.vision_position_embedding` | 1 | [muse_glimmer_mm][muse_glimmer_mm] |
| `muse_glimmer.vision_pre_layer_norm` | 1 | [muse_glimmer_mm][muse_glimmer_mm] |
| `parakeet.ctc_head` | 1 | [parakeet][parakeet] |
| `parakeet.depthwise_convolution` | 1 | [parakeet][parakeet] |
| `parakeet.relative_position_encoding` | 1 | [parakeet][parakeet] |
| `parakeet.subsampling` | 1 | [parakeet][parakeet] |
| `parakeet.transducer_encoder_projection` | 1 | [parakeet][parakeet] |
| `parakeet.transducer_joint_network` | 1 | [parakeet][parakeet] |
| `parakeet.transducer_prediction_network` | 1 | [parakeet][parakeet] |
| `pixtral.patch_embedding` | 1 | [mistral3_embed][mistral3_embed] |
| `pixtral.vision_pre_layer_norm` | 1 | [mistral3_embed][mistral3_embed] |
| `qwen3_vl.deepstack_feature_assembly` | 1 | [qwen3_vl_embedding][qwen3_vl_embedding] |
| `qwen3_vl.media_feature_scatter` | 1 | [qwen3_vl_embedding][qwen3_vl_embedding] |
| `qwen3_vl.text_rotation_matrices` | 1 | [qwen3_vl_embedding][qwen3_vl_embedding] |
| `qwen3_vl.text_token_embedding` | 1 | [qwen3_vl_embedding][qwen3_vl_embedding] |
| `qwen3_vl.vision_deepstack_merger` | 1 | [qwen3_vl_embedding][qwen3_vl_embedding] |
| `qwen3_vl.vision_merger` | 1 | [qwen3_vl_embedding][qwen3_vl_embedding] |
| `qwen3_vl.vision_patch_embedding` | 1 | [qwen3_vl_embedding][qwen3_vl_embedding] |
| `qwen3_vl.vision_position_embedding` | 1 | [qwen3_vl_embedding][qwen3_vl_embedding] |
| `roberta.masked_lm_head` | 1 | [xlm_roberta][xlm_roberta] |
| `siglip.attention_pooling` | 1 | [siglip][siglip] |
| `siglip.embedding_normalization` | 1 | [siglip][siglip] |
| `siglip.embeddings` | 1 | [siglip][siglip] |
| `siglip.final_layer_norm` | 1 | [siglip][siglip] |
| `siglip.image_text_similarity` | 1 | [siglip][siglip] |
| `siglip.text_projection` | 1 | [siglip][siglip] |
| `torch.einsum` | 1 | [xpress_qwen3][xpress_qwen3] |
| `torch.nn.functional.max_pool2d` | 1 | [ultralytics_yolo][ultralytics_yolo] |
| `ultralytics.box_decode` | 1 | [ultralytics_yolo][ultralytics_yolo] |
| `ultralytics.class_probability_activation` | 1 | [ultralytics_yolo][ultralytics_yolo] |
| `ultralytics.detection_head_assembly` | 1 | [ultralytics_yolo][ultralytics_yolo] |
| `ultralytics.distribution_focal_layer` | 1 | [ultralytics_yolo][ultralytics_yolo] |
| `ultralytics.end_to_end_detection_selection` | 1 | [ultralytics_yolo][ultralytics_yolo] |
| `ultralytics.psa_attention` | 1 | [ultralytics_yolo][ultralytics_yolo] |
| `ultralytics.segmentation_coefficient_assembly` | 1 | [ultralytics_yolo][ultralytics_yolo] |
| `xpress.draft_score_refinement` | 1 | [xpress_qwen3][xpress_qwen3] |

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
[smollm3]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_smollm3.py
[ultralytics_yolo]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/ultralytics_yolo.py
[xlm_roberta]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_xlm_roberta.py
[xpress_qwen3]: https://github.com/torch-spyre/hf-adapters/blob/a083904b25d3c248d81b621f02d0f2eafab3a763/hf_adapters/hf_xpress_qwen3.py
