# Ayse Altinsoy

Infrastructure engineer at CoreWeave. I work on LLM inference systems: KV cache hierarchies, prefill/decode disaggregation and the platforms that serve them.

## Current open source work

- **SGLang, HiCache NIXL storage backend**: design analysis of the async backend question on the [roadmap](https://github.com/sgl-project/sglang/issues/26693#issuecomment-5110159045) (notification availability, the `checkXfer` submission pump, in-flight depth), correctness fix [#32705](https://github.com/sgl-project/sglang/pull/32705) and bug reports [#32693](https://github.com/sgl-project/sglang/issues/32693), [#32702](https://github.com/sgl-project/sglang/issues/32702)
- **[nixl-posix-bench](https://github.com/aaltinsoy/nixl-posix-bench)**: measurements of the NIXL POSIX plugin's polling/submission behavior (submission staircase, poll floor, depth-1 bandwidth ceiling)
- **vLLM**: prefill/decode disaggregation `cached_tokens` fix in the NixlConnector, [#46666](https://github.com/vllm-project/vllm/pull/46666)

Background: production disaggregated prefill and KV-cache-aware routing (prefix-aware consistent hashing).
