# Hari compatibility research: downloaded artifacts and source audit
Research started 2026-10-15. Static inspection only; no game, downloaded mod, or third-party build script executed. No user-computer access or changes. No FPS gains claimed.

## Highest-value findings so far

1. **Exact Essential callers recovered independently.** The official Modrinth Forge 1.20.1 download Essential 1.5.0.1 contains a nested payload. Its UGpuDeviceImpl and color/depth write-framebuffer helper class SHA-256 hashes exactly match all three published Hari CALLER-PINS entries. This gives a concrete reproduction corpus, unlike inspecting an unrelated latest source version. The outer bootstrap JAR alone would misleadingly show zero direct GL references; the payload has 64 classes matching the initial GL/framebuffer surface scan. That count is a search result, not an exhaustive API inventory or compatibility result.
2. **Published Hari detach defect is observable.** In the downloaded integration overlay GlFramebuffer, clearAttachment removes only attachment metadata; the cached color/depth/render-pass fields are not updated in that method. This matches the earlier worker diagnosis, so do not duplicate its unpublished local fix. Additional regression targets: deleting a currently bound framebuffer must restore the effective native target as well as Java IDs; attachment replacement while commands are in flight; distinct read/draw binding restoration; incomplete scratch targets must never accidentally clear the previous target. Audit cleanup/lifetime before declaring any further bug confirmed.
3. **Do not blame Blueprint's 725 FPS on an imagined direct OpenGL renderer.** Downloaded Blueprint 7.1.5 exposes vanilla ShaderInstance registrations, render types, animation hooks and ordinary render-system use. Its SimpleEvent invoker is constructed at registration, not allocated anew on every animation tick. Its ClientLevel redirect preserves cancellation semantics; removing it would lose dependent mod behavior. Profile exact transformed methods and shader translation before changing code. Prior GPU background load makes the single reported FPS comparison inconclusive.
4. **CorgiLib version matters materially.** The downloaded 4.0.3.6 changelog says ImGui was removed in 4.0.3.0. An older ImGui crash report is not evidence against this current artifact. 4.0.3.6 also claims a scheduled-tick memory-leak fix. Validate the installed version and dependents before proposing an update; no automatic pack changes made.
5. **FDLib has concrete postprocessing and per-render audio boundaries to test.** Its GameRenderer mixin posts level/screen postshader events; effects are conditionally active. Window-sized PostChains are recreated on resource reload and resized on dimension changes. Its audio source cache checks OpenAL source state at render-end for each tracked source. At very high FPS, profile this independently from Vulkan command recording. Empty maps/effects are important controls. Do not remove audio synchronization or visual effects to improve the number.
6. **Data Anchor is not yet a graphics culprit.** The downloaded JAR's initial constant-pool scan found no matching render/GL/event surfaces, unlike FDLib. This is negative evidence only, not proof of zero CPU cost or compatibility. Test separately, including attached data, network and save lifecycle.

## Artifact provenance
Official Modrinth API responses and full version metadata are saved alongside the JARs. SHA-512 was checked against the API for each download. `class-surface-report.json` includes SHA-256. Downloaded releases may differ from the installed modpack; only the three Essential caller classes have an independently confirmed match so far.
- Blueprint 1.20.1-7.1.5
- CorgiLib Forge 1.20.1-4.0.3.6
- Data Anchor Forge 1.20.1-1.0.0.23
- FDLib 1.0.9-1.20.1
- Essential 1.5.0.1 Forge 1.20.1 (inspect nested payload)

Source snapshots have commit-pinned `*-source-provenance.json` records. They are inspection materials, not source redistribution deliverables. Essential source has restrictive terms; implement compatibility from behavior/API contracts rather than copying its implementation. The analysis scripts are original utilities.

## Sources and navigation
- https://modrinth.com/mod/essential
- https://github.com/SparkUniverse/Essential-Mod
- https://github.com/Herbertofury/Minecraft-Vulkan-Hybrid/tree/migration/projectdump-20261004/integration/dimensions
- https://github.com/team-abnormals/blueprint/tree/1.20.x
- https://github.com/CorgiTaco/CorgiLib/tree/1.20.X
- https://github.com/CorgiTaco/Data-Anchor/tree/1.20.1
- https://github.com/FINDERFEED/FDLib/tree/1.20.1
- https://github.com/Engine-Room/Flywheel/tree/1.20.1/dev

## Measurement gate for the resumed engineer
User's interim target: full pack including Create at least 1000 FPS, then optimize upward. A single failed point with GPU load before launch does not identify a mod as causal. Repeat baseline/addition/baseline with fixed world, camera, window size, view distance, JVM, warm-up and background workload; preserve medians and p95/p99 frame times, CPU/GPU time and rendered correctness. Separate steady-state from compilation/reload/load spikes. Record inactive dependents as not tested rather than broken. No research here substitutes for these measurements.

## Exact-version binary follow-up

Downloaded the older filenames from the published 327-mod audit as well as current releases: Xaero World Map 1.46.0/1.47.0, Xaero Minimap 26.5.0/26.6.0, Moonlight 2.16.35/2.16.37, and TaCZ 1.1.8-hotfix/hotfix2. The old audit is Hari54 evidence, not the latest local status. Physics Mod's pristine 3.0.20 download does not equal the pack's patched ProviderDetection-v1 artifact. No override of those local modifications is proposed.

CFR 0.152 from Maven Central (checksum checked) was run on selected class files as a static decompiler. No mod class was loaded as game code. Decompiled third-party bodies remain private analysis material and are not published in this report.

### Xaero World Map upload stalls: a specific, bounded target

Static decompilation of 1.46.0 shows `TextureUploader.uploadTextures` uses glFinish when its per-upload-type benchmark is unfinished. `TextureUploadBenchmark.post` also waits before recording a sample, then marks a type finished after its configured sample count. Therefore this is a warm-up/calibration synchronization path, not evidence of an unconditional steady-state per-frame wait. Capture counters by upload type and benchmark-finished state before deciding it caused stutter. A Vulkan-native calibration adapter could use asynchronous timestamps/fences with conservative provisional budgets, but it must not silently turn glFinish into a no-op. Preserve PBO range ownership, map/unmap and same-frame readback correctness.

### TaCZ stencil branch: avoid unnecessary unsupported-path work

Static inspection of 1.1.8-hotfix RenderHelper places several raw attachment and texture-format queries behind its OptiFine-present branch. The ordinary branch requests the main target's stencil support, then enables stencil testing. Prioritize proof of correct native stencil behavior with the actual OptiFine presence result. Static references still matter for capability reporting, but do not infer that every listed query is executed in this pack. Test scopes, weapon attachments, first-person hands and transition back to world rendering. Never simply disable stencil to pass startup.

### Static scanner limits

`member_refs.py` recursively reads JVM constant pools and nested JARs without executing target code. It records owner/name/descriptor references, not dynamic call frequency or reachability. Exclude bundled LWJGL implementation classes from mod-call totals. The scanner also exposes inherited owner aliases (for example a GL11 API referenced through GL30); adapters need exact JVM resolution rather than name-only regex replacement. Reflection, native code and generated calls require additional runtime observation.


## Existing Create native work takes precedence

Hari already has a native Flywheel backend and published bounded machinery tests. Do not replace that with an OpenGL fallback or a new blanket disable patch. A newly found public Vulkan-Create Compat patch targets Fabric 26.1.2, not this Forge 1.20.1 pack, and explicitly disables GPU instancing. It is a failure-mode reference, not a drop-in performance fix. Investigate existing Hari native backend gaps first.

- https://github.com/Herbertofury/Minecraft-Vulkan-Hybrid/tree/migration/projectdump-20261004/compat/native-flywheel-backend
- https://www.curseforge.com/minecraft/mc-mods/vulkan-create-compat
