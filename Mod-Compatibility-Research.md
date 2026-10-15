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


---

# High-priority candidate: PBO remap ownership and deferred readback

2026-10-15. Source-audited against the published integration overlay; not reproduced on a Vulkan device and not compared with unpublished local changes.

## Concrete evidence

- Downloaded Xaero World Map 1.46.0 and Minimap 26.5.0 `PixelBuffers` classes exactly match the raw SHA-256 values in Hari's published NativePixelBufferSmoke fixtures. `xaero-caller-hash-match.json` records this.
- `XaeroPixelCallers` directs these pinned methods to `NativePixelBufferApi`, including both legacy map overloads.
- `NativePixelBufferApi.Store.retain` protects allocations from destruction while recorded GPU readers remain. However, `glMapBuffer` exposes that store's same host pointer without checking recorded readers, waiting for completion, or replacing storage for a writable map.
- The neighboring `NativeBufferObjectApi` already has a copy-on-write `writable` helper for host writes when recordedUses is nonzero. The pixel mapping path does not call it in the inspected snapshot.
- The existing pixel smoke test performs synchronous readback before remapping/reusing the earlier upload buffer. That wait can hide a remap-before-consumption hazard.

## Why this deserves a targeted test

A retained allocation can still be overwritten. Record an upload using red bytes; remap the same buffer writable before its recorded copy executes; write blue bytes; unmap and submit. Without copy-on-write or synchronization the earlier upload can see blue. Ordinary glMapBuffer promises completion of pending operations before returning its pointer. Deferring actual GPU consumption does not remove that contract.

Static evidence identifies an implementation gap to investigate; it does not prove the user's observed FPS regression or crash was caused by this path.

## Minimal actual-GPU regression to add

1. Allocate one UNPACK PBO and two distinct destination textures A/B.
2. Map/write red, unmap, record upload to A without readback, glFinish, mipmap submission, frame retirement or any implicit host wait.
3. Map the same PBO WRITE_ONLY again; write blue, unmap, record upload to B.
4. Submit once, then read back both images. Expect A red and B blue.
5. Repeat with partial modifications, preserved prefix/suffix, old ByteBuffer reuse argument, both pinned original Xaero wrappers, two frames in flight, name deletion and numeric-ID reuse.
6. Assert no premature frees; the old mapped view may legitimately be replaced when backing storage changes. Do not require Java object identity across a storage replacement.

The accompanying `pbo_reference_model.py` passes four host-only specification tests demonstrating the aliasing hazard and copy-on-write behavior. This is not a GPU test or a Hari build qualification.

## Proposed smallest repair direction

Share the existing pending-reader-safe writable-storage policy across generic and pixel buffer facades, after validating target flags and preserving required VkBuffer usages. Preserve untouched bytes for legacy mapping; do not assume WRITE_ONLY means whole-buffer invalidation. Keep recorded commands on their old Store; publish the new Store for subsequent commands. Continue deferred destruction. Read-only maps must honor outstanding GPU writers. Any write invalidation, persistent mapping, unsynchronized flags or cross-thread access needs its own explicit contract.

Prefer scoped waiting only where a correct storage replacement cannot be established. Avoid inserting device-wide idle into every map. Measure allocation/copy counts and frame-time cost before selecting a pooled/versioned implementation.

## Follow-on acceleration: asynchronous PBO readback

The current published download path flushes recorded work, submits a copy, immediately waits for its fence and performs CPU swizzling. That is conservative and easy to verify, but it gives up PBO overlap even when the caller maps later.

A candidate improvement is per-Store pending completion plus deferred host visibility: queue the readback; retain image/buffer ownership; resolve only when mapping or another conflicting operation requires the data. Complete requested format conversion before host access, or use a proven GPU conversion path. Preserve command ordering when the same storage is rebound for a later GPU read. Support delete-before-completion, storage reallocation, device teardown and error recovery without dangling pointers. Ordinary client-memory readback remains synchronous.

Do this only after the remap correctness test passes. Measure total wait time, submission count, bytes copied, pending depth and end-to-end frame-time distributions; do not report a faster API return alone as a faster game.

## Sources

- https://github.com/Herbertofury/Minecraft-Vulkan-Hybrid/blob/migration/projectdump-20261004/integration/dimensions/overlay/forge/src/main/java/net/vulkanmod/gl/NativePixelBufferApi.java
- https://github.com/Herbertofury/Minecraft-Vulkan-Hybrid/blob/migration/projectdump-20261004/integration/dimensions/overlay/forge/src/main/java/net/vulkanmod/gl/NativeBufferObjectApi.java
- https://github.com/Herbertofury/Minecraft-Vulkan-Hybrid/blob/migration/projectdump-20261004/integration/dimensions/overlay/forge/src/main/java/net/vulkanmod/gl/XaeroPixelCallers.java
- https://github.com/Herbertofury/Minecraft-Vulkan-Hybrid/blob/migration/projectdump-20261004/integration/dimensions/tests/NativePixelBufferSmoke.java
- https://github.com/KhronosGroup/OpenGL-Refpages/blob/main/gl4/glMapBuffer.xml

Public source may lag the interrupted engineer's local work. Reconcile before changing code, and extend the existing smoke suite instead of creating a competing compatibility layer.


---

# Physics transfer acceleration candidate

Static inspection, 2026-10-15. Pristine Physics Mod 3.0.20 is not the pack's patched ProviderDetection-v1 artifact; compare exact class hashes before assuming equivalence.

The inspected ArenaBuffer uploads through a staging buffer and calls glCopyBufferSubData; defragmentation can issue multiple copy operations for discontiguous ranges, then deletes the old buffer name. Hari's published NativeBufferObjectApi submits a Vulkan command and waits on its fence for each copy. If this exact path is hot in an active effect, many small transfers could serialize CPU/GPU work. The presence of these calls is not evidence of their runtime frequency.

## Candidate implementation

Instrument transfer count, bytes, per-call fence wait and defragmentation bursts. Where profiling confirms material overhead, batch ordered copies in the current frame or an explicitly ordered transfer submission, using range-level pending-writer tracking. Retain source/destination Store generations until completion; deletion of the old name must not free pending reads. Preserve visibility to subsequent vertex/index/shader/host consumers.

Do not simply remove the wait: the present copy-on-write helper copies host pointers and assumes GPU writes are already complete. An asynchronous path requires either resolving pending GPU writes before host copies/maps or keeping preservation copies on the GPU with correct barriers. Track write-after-write and read-after-write dependencies. Respect same-buffer non-overlap rules and zero-byte operations. Keep immediate CPU-read semantics when the caller requests them.

## Regression matrix

- Small upload → same-frame draw → second upload → second draw: old and new consumers see their correct data.
- Multiple discontiguous defrag ranges preserve byte order and untouched spans.
- Delete source and destination names after recording; all pending work remains valid.
- Read-only and partial writable map after copy return correct values.
- ByteBuffer position/limit/remaining and typed element sizes are preserved; never use capacity as the universal transfer byte count.
- Buffer reallocation and binding to another target maintain identity/version semantics.
- Device teardown with queued work has zero leaks/use-after-free.

Profile before/after at equal active effects and rendered output. Compare p95/p99 frame time, CPU wait, GPU duration, bytes copied and peak retained storage. Do not use a higher FPS from skipped debris/water/cloth as acceptance.

Sources:
- Official binary metadata: https://modrinth.com/mod/physicsmod
- https://github.com/Herbertofury/Minecraft-Vulkan-Hybrid/blob/migration/projectdump-20261004/integration/dimensions/overlay/forge/src/main/java/net/vulkanmod/gl/NativeBufferObjectApi.java
- https://github.com/Herbertofury/Minecraft-Vulkan-Hybrid/blob/migration/projectdump-20261004/integration/dimensions/overlay/forge/src/main/java/net/vulkanmod/gl/NativePixelBufferApi.java
# Create native backend: targeted CPU-cost audit

2026-10-15. Existing published NativeEngine/NativeWorldRenderer inspected; no local changes, runtime profile or gain claimed. Preserve the already working native backend and its light-cache gains. Previously rejected descriptor-batch13 work is not automatically reintroduced.

## Evidence-backed candidates

1. **Per-frame ordering and repeated sparse counts.** NativeEngine.render allocates an entry list, sorts by bias, builds a second list, and calls count repeatedly. NativeWorldRenderer.prepare/render count again; each count walks the sparse handle array. A topology-revision-qualified stable order and one immutable active snapshot per render phase may avoid redundant scans and allocations. Preserve insertion order for equal bias. Invalidate on instancer creation, retirement, embedding teardown and reload.
2. **Unconditional instance serialization.** packOriginalInstances calls the original writer for every live handle each preparation. Handle already has a generation counter, but the inspected packing code does not use it. Evaluate a CPU-side packed-byte cache keyed by owner, slot identity and generation; copy into frame-owned snapshots or update explicitly safe dirty ranges. A constantly changing contraption may not benefit; benchmark static and animated scenes separately.
3. **Sparse slot lifetime.** Deleted slots are retained/reused via free indices. Never use only slot index as the cache identity; deletion/stealing/reuse must invalidate data. Never densify away original target indices unless all consumers are updated together.
4. **Global mutation monitor.** The static MUTATIONS lock spans preparation and rendering. Measure contention across world/Ponder/embedded contexts before changing it. Handle visibility/deletion/generation setters are not all guarded by that monitor, so moving to cached counts or parallel recording without a verified publication boundary risks stale visibility and snapshot inconsistency.

## Safe experiment sequence

- Capture CPU samples/allocation profile plus per-phase counters for sorting, count scans, packing, compute dispatch and draws at the same scene/workload.
- First experiment: reuse scratch lists and cache stable ordering only. Clear retained references on reload/deletion; no cross-frame GPU slice reuse.
- Second: derive counts and visibility from one phase-qualified snapshot after all required Flywheel plan work completes. Preserve selection/crumbling behavior and don't freeze animation for speed.
- Third: generation-based serialized-byte reuse only after exact InstanceHandle writer contract and generation publication are verified. Byte compare original and optimized packing on each fixture during qualification.
- Compare unchanged scene, rotating contraption, Ponder, moving embedding, sparse deletion/reuse, stolen handles, origin shift, resource reload, breaking overlays and dense machinery.

## Acceptance

Same visible instance IDs, original packed bytes, lighting, animation phases, bounding behavior and material order. No leaked objects after reload. Equal-size workload; no culling/fidelity reduction. Show CPU and GPU timing separately, allocation counts, medians and p95/p99. Retain the prior implementation unless the matched improvement is real.

Sources:
- https://github.com/Herbertofury/Minecraft-Vulkan-Hybrid/blob/migration/projectdump-20261004/compat/native-flywheel-backend/src/main/java/mvhflywheelbackend/NativeEngine.java
- https://github.com/Herbertofury/Minecraft-Vulkan-Hybrid/blob/migration/projectdump-20261004/compat/native-flywheel-backend/src/main/java/mvhflywheelbackend/NativeWorldRenderer.java
- https://github.com/Engine-Room/Flywheel/tree/1.20.1/dev/common/src/api/java/dev/engine_room/flywheel/api/instance

These are improvements to investigate, not grounds to remove Create or replace it with non-instanced rendering.


---

# Shader compiler leads reconciled against Hari

2026-10-15. Supersedes the earlier upstream-only shaderc suggestions where they differ from Hari's published SPIRVUtils.

## Already improved in the inspected Hari overlay

- Include callback payloads use owned allocations with an explicit release callback; the earlier upstream MemoryStack-lifetime lead does not describe this implementation.
- Compilation failures release the shaderc result through a finally block unless ownership was transferred.
- DEBUG is false and OPTIMIZATIONS is true. Do not suggest enabling performance optimization as if it were absent.

Do not spend the next engineering session repeating these completed changes. Nested include failure, resource reload and cancellation tests remain useful quality gates.

## Target environment enum mismatch: real contract issue, no demonstrated gain

The inspected set_target_env call passes shaderc_env_version_vulkan_1_2 in the target-environment argument. The API defines shaderc_target_env_vulkan for that slot and the version constant separately. Correcting the enum is warranted for API clarity/portability, but is not a measured performance fix.

A real host-native shaderc probe compiled one minimal vertex shader with three settings. Default produced SPIR-V 1.0; the published argument pair and the corrected pair both succeeded and produced identical 752-byte SPIR-V 1.5 binaries in this installed library. The library hash and outputs are saved in shaderc-target-probe.json. This does not prove equivalence for all shaders or the Windows LWJGL-bundled shaderc version, but it rules out claiming that this call necessarily fails every compilation.

## Next useful compiler work

Measure duplicate source compilation and include expansion by resource-generation-qualified key before adding threads. A cache key must include final transformed source, include contents, stage/entrypoint, macros, target/options and compiler version. Preserve error identity and invalidate on reload. Coalesce identical in-flight jobs. Investigate actual compiler/options/include-state concurrency contracts before parallelizing shared static objects. Keep performance compilation off the latency-critical path only where the exact pipeline is ready before use; no missing draws or placeholder shader substitution.

Sources:
- https://github.com/Herbertofury/Minecraft-Vulkan-Hybrid/blob/migration/projectdump-20261004/integration/dimensions/overlay/forge/src/main/java/net/vulkanmod/vulkan/shader/SPIRVUtils.java
- https://github.com/google/shaderc/blob/main/libshaderc/include/shaderc/env.h
- https://github.com/google/shaderc/blob/main/libshaderc/include/shaderc/shaderc.h

This probe is compiler-only. It is neither a game test nor GPU validation.


---

# Lodestone and small caller compatibility plan

2026-10-15. Actual downloaded JARs inspected statically; live pack acceptance remains unverified. The older preflight is a prioritization source, not a current failure count.

## Lodestone 1.6.4.1: implement a real texture-buffer path

ShaderDataBuffer allocates a GL_TEXTURE_BUFFER sized as float-count × 4 bytes, associates it with GL_R32F (0x822E), uploads a float array, and selects a texture unit for the shader uniform. Its packaged helper shader fetches individual scalar values from a samplerBuffer. This is **R32F, not RGBA32F or a 2D sampled texture**.

The inspected Hari function registry lists glTexBuffer as a no-op entry; the native preflight correctly does not treat that as a finished provider. Simply allowing the symbol would not implement the data path. A native Vulkan implementation should use a format-qualified buffer view and uniform-texel-buffer descriptor with the required buffer usage. Preserve the scalar indexing convention, allocated extent and resource-generation identity. Device format/texel-buffer limits must be checked explicitly.

A synthetic samplerBuffer fragment shader compiled successfully with the installed host shaderc library to 704-byte SPIR-V 1.5; its image type uses buffer dimension and sampled access. This proves compiler syntax support in that library only. It does not prove Hari's shader parser, descriptor reflection or actual GPU binding works.

### Smallest vertical slice

- Pin the exact original ShaderDataBuffer class and packaged consumer shader before transformation.
- Implement buffer-name → storage-generation → VkBufferView identity and texture-unit association.
- Route the shader resource to a uniform texel buffer, not combined-image-sampler storage. Respect shader-stage usage and format support.
- Preserve view/descriptor lifetime when a buffer's storage is replaced; a view into the previous allocation cannot silently become the new allocation.
- Exercise upload → bind → texelFetch → reload → resized allocation → destroy, including two queued draws with distinct uploaded values.
- Validate float arrays with nonzero/negative/fractional values and non-power-of-two lengths; prove every fetched index and out-of-range policy follows the relevant GL contract.
- Restore prior active texture and other caller-visible state exactly as the actual caller expects. Keep safe failure for unsupported texture-buffer variants.

Native smoke fixture: values [0.25, -0.5, 0.75, 2.0], fetch index 2 to a float-capable reference output. Then change a different element and verify queued old reads and new reads independently. Do not clamp the storage itself to normalized color range.

## Smaller adapters worth validating first

| Artifact inspected | Observed caller purpose | Needed original-feature proof |
|---|---|---|
| Botania 456 | Progress pie uses stencil enable/disable around masked item drawing | Correct item-shaped progress mask, depth/color writes and restoration |
| Malum 1.6.7 | Codex content enables scissor, computes scaled screen rectangle, then disables it | Scroll/zoom/resize/GUI-scale clipping with correct coordinate origin |
| NTGL 3.1.2 | Workbench/model UI scissor-related entrypoints | Weapon model and UI clip boundaries, state restoration |
| Create Dragons Plus 1.11.9 | Ponder item texture captures framebuffer, viewport, blend/depth-write state before an offscreen render | Original Ponder preview at different GUI scales and correct return to main target |
| Create Big Cannons 5.11.4 | Gas-mask overlay queries prior blend state | Overlay visibility and alpha with/without other HUD layers |
| GuideME 20.1.15 | Document selection uses logic-op state; export has a separate texture-size query | Text selection/inversion plus export handled separately |
| Moonlight 2.16.35 | Direct texture readback queries inspected here are in saveTextureToFile | Accurate exported image; do not call this an unconditional per-frame stall |
| Loot Beams 1.2.2 | Particle setup redundantly enables blend alongside RenderSystem | Correct beam/particle color, alpha and depth; installed audit names 1.2.6, so this is a version-mismatched lead |

Small static call counts do not prove the whole mod is easy or safe. Reuse existing tested stencil/scissor/viewport/logic-op semantics, add exact original-caller transport, and test original UI/gameplay features. Avoid broad bytecode waivers or reporting synthetic primitives as whole-mod support.

## References
- https://modrinth.com/mod/lodestonelib
- https://github.com/LodestarMC/Lodestone
- https://docs.vulkan.org/spec/latest/chapters/descriptorsets.html
- https://docs.vulkan.org/refpages/latest/refpages/source/VkBufferViewCreateInfo.html
- https://github.com/Herbertofury/Minecraft-Vulkan-Hybrid/blob/migration/projectdump-20261004/integration/dimensions/overlay/forge/src/main/java/net/vulkanmod/compat/opengl/GlFunctionRegistry.java
- Official release metadata and hash-verified downloads are recorded in the research manifest; no third-party binary/source is redistributed with the handoff.
