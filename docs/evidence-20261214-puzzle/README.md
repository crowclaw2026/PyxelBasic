# 2026-12-14 puzzle delayed update

Constrained Linux offscreen/dummy audio, CPUQuota75%; not Windows reproduction.
Run 20261214T074957.985008Z completed 1200.163s exit0. Max update2281.311ms, thread CPU163.443ms, process CPU170.902ms; non-CPU wall2117.869ms. Max frame2285.003ms. Quantiles cover last4096 values only.

Before-sample to end window ~2.293s: thread sched runtime+164964989ns, runqueue wait+2071743790ns, cgroup nr_throttled/throttled_usec both unchanged. Window starts ~11.6ms before update; counters also have read boundaries (retained in summary). This strongly supports scheduling delay contribution, not CPU execution for entire2.28s or direct quota throttling in that window. Does not exclude other contention/blocking or ancestor scheduling effects.

Python watchdog naturally dumped once; main stack in get_array/parse/assignment, then run completed, watchdog and VM threads stopped. Snapshot alone does not locate a pathological operation; watchdog requires GIL and can be delayed. One successful natural dump does not prove previous SIGSEGV fixed or its cause.

25 retained completed result files (including older anomalies; not all2455 trials) match JSONL samples, no surviving VM/watchdog threads. Late RSS median delta900–960 to1080–1140s ranges -65536..4096 bytes; mixed boot/kernel results, not evidence of a kernel improvement or a general absence of leaks.

Separate interrupted run20261214T103031.805135Z:621 samples, last10:41:38 UTC, elapsed666.140s/update5043; empty result. Journal shows monitor stopped19:41:38 JST and restarted20:13:40 same boot, not the morning poweroff. Actor/reason not established from these logs. Restart-event started value is persisted wall-clock state, not active CPU duration. Current monitor62172/cube child62194 advancing. No service changes made.

No active LOOP lease JSON in runtime/leases at inspection. Source read: get_array delegates array access, watchdog Python thread dumps on stale progress. No product/diagnostic code or configuration changes needed on these observations. Next new delay: correlate CPU/quota/schedstat with exact counter windows; next crash: preserve native stack. Continue no-LLM monitor; do not infer Windows cause or stop for Windows data.
