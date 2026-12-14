# Local patches

This fork extends upstream renderbag/plume (base e48a55be0cff0f1e82b25cd0ab68be37357ee0f9)
with checked queue and presentation operations, draw state controls and resource
queries. Existing entry points remain available. See [LICENSE](LICENSE).

## Result types (`plume_render_interface_types.h`)

Each result pairs a status with `nativeCode`, the backend's raw code (HRESULT on D3D12,
VkResult on Vulkan, an `NS::Error` code on Metal, otherwise 0).

- `RenderWaitResult` / `RenderWaitStatus`: `SIGNALED`, `TIMEOUT`, `DEVICE_LOST`, `FAILED`.
- `RenderSubmitResult` / `RenderSubmitStatus`: `SUBMITTED`, `DEVICE_LOST`, `FAILED`.
- `RenderPresentResult` / `RenderPresentStatus`: `PRESENTED`, `OCCLUDED`,
  `OUT_OF_DATE_OR_SUBOPTIMAL`, `DEVICE_LOST`, `FAILED`.

Timeouts are in nanoseconds. `UINT64_MAX` waits indefinitely.

## `RenderCommandQueue`

- `waitForCommandFence(fence, timeoutNs)` returns a `RenderWaitResult`.
  - Vulkan passes the timeout to `vkWaitForFences` and resets the fence only after
    a successful wait, so a `TIMEOUT` can be retried. A reset failure is recorded
    on the fence and later timed waits report `FAILED` or `DEVICE_LOST` with its
    raw code.
  - D3D12 waits on the fence event with the timeout rounded up to whole milliseconds.
    A fence value of `UINT64_MAX` on wake or a failed `GetDeviceRemovedReason`
    after a timeout indicates `DEVICE_LOST`. Other timeouts return `TIMEOUT`
    and leave the event armed for a retry.
  - Metal passes the timeout to `dispatch_semaphore_wait`. A command buffer error is
    reported as `FAILED` (`DEVICE_LOST` for `MTLCommandBufferErrorDeviceRemoved`). The
    error code lives on the fence and is shared by all in-flight submissions that signal
    it, and each new submission resets it.
  - After `TIMEOUT` the submission is still in flight. Wait again, and do not signal the
    fence from another submission until a wait returns something other than `TIMEOUT`
    (Vulkan requires the fence to be unsignaled and not pending at submit). On D3D12 the
    auto-reset event can also be woken by an earlier submission, so the wait only reports
    `SIGNALED` once the fence reached the last signaled value and otherwise keeps waiting
    for the remaining time.
  - The untimed Vulkan wait checks the submission result before waiting and after
    each 100 ms wait slice, returning when the submission that should signal the
    fence has failed. The untimed D3D12 wait remains an infinite event wait.
- `executeCommandListsChecked(...)` takes the same arguments as `executeCommandLists`
  and returns a `RenderSubmitResult`. `executeCommandLists` forwards to it.
  - D3D12 checks the HRESULT of `Wait`, `Signal` and `SetEventOnCompletion`. A
    semaphore value only advances once its `Signal` succeeded.
  - Vulkan reports a recording failure before submission or the result of `vkQueueSubmit`.
  - Metal commits without a result and always returns `SUBMITTED`.
  - If a submission fails, its signal fence records the failure.
    The timed wait returns `FAILED` or `DEVICE_LOST` with the raw code instead of
    waiting for a fence that cannot signal. A later successful submission with the
    same fence clears the recorded failure.
  - D3D12 stops before `ExecuteCommandLists` when a queue `Wait` fails, and stops
    processing semaphore or fence signals at the first failed signal operation.
  - `RenderSubmitResult::nothingQueued` is true only when failure is known to have
    queued no work and the batch can be recorded again. It is false on success and
    when queue state is unknown. GPU work may still be in flight after `FAILED`
    or `DEVICE_LOST`.

## `RenderSwapChain`

`presentChecked(textureIndex, waitSemaphores, waitSemaphoreCount)` returns a
`RenderPresentResult`. The boolean `present()` delegates to it.

- D3D12 reports `OCCLUDED` for `DXGI_STATUS_OCCLUDED`. Other success codes,
  including `S_OK` and `DXGI_STATUS_MODE_CHANGE_IN_PROGRESS`, yield `PRESENTED`.
  The boolean form uses `SUCCEEDED(hr)`, so it also accepts occlusion.
  `DXGI_ERROR_DEVICE_REMOVED`, `DXGI_ERROR_DEVICE_RESET`, `DXGI_ERROR_DEVICE_HUNG`
  and `DXGI_ERROR_DRIVER_INTERNAL_ERROR` yield `DEVICE_LOST` with the raw
  `GetDeviceRemovedReason` result when available. Other errors yield `FAILED`.
- Vulkan maps `VK_SUCCESS` to `PRESENTED`, `VK_SUBOPTIMAL_KHR` and
  `VK_ERROR_OUT_OF_DATE_KHR` to `OUT_OF_DATE_OR_SUBOPTIMAL`, and
  `VK_ERROR_DEVICE_LOST` to `DEVICE_LOST`. Other errors, including
  `VK_ERROR_SURFACE_LOST_KHR`, yield `FAILED`. The boolean form accepts
  `VK_SUBOPTIMAL_KHR` except on Apple platforms.
- Metal always reports `PRESENTED`.

`wait(timeoutNs)` returns a `RenderWaitResult`. The parameterless `wait()`
uses an infinite timeout on D3D12, 100 ms on Vulkan and 1 s on Metal.

Windows builds omit the Metal backend.

## D3D12 construction and copy safety

- `D3D12SwapChain`, `D3D12CommandList`, `D3D12CommandFence`, and `D3D12Pipeline`
  expose `isValid()` and `getCreationResult()` (HRESULT) in `plume_d3d12.h`.
  Factories return the shared interface types and retain their ownership rules.
  Cast to the D3D12 type to check construction. Check device loss separately.
  Swapchain validity also requires acquired buffers. Failed objects remain safe
  to destroy.
- Swapchain destruction iterates the actual texture vector, including partial
  construction, and closes the frame-latency handle. The temporary swapchain COM
  reference is released after querying `IDXGISwapChain3`, including failure paths.
  Window association, interface query, waitable-handle acquisition, and `GetBuffer`
  failures are observable through the construction result.
- `maxFrameLatency == 0` retains DXGI's default without calling
  `SetMaximumFrameLatency(0)`. A nonzero request that fails is printed and recorded
  in `getFrameLatencyResult()`. Construction continues with
  DXGI's current latency.
- Compute and graphics PSO creation HRESULTs are recorded and failures printed.
  Raytracing creation, extension, and properties-query results are recorded too.
  Command-list creation includes allocator creation and the initial `Close`.
  Fence creation includes the event handle, with Win32 errors converted to HRESULT.
- Texture-to-buffer `copyTextureRegion` skips destination sample-position setup
  when the destination has no texture and resets any previously active positions.
  Buffer-to-texture and texture-to-texture copies keep their existing setup.

## D3D12 checked resize

- `D3D12SwapChain::resizeChecked()` returns `RenderResizeResult`, containing
  `RenderResizeStatus` (`RESIZED`, `ZERO_AREA`, `DEVICE_LOST`, `FAILED`) and a native
  HRESULT. `VulkanSwapChain::resizeChecked()` returns the same statuses with a
  `VkResult`. The result types live in `plume_render_interface_types.h`. Legacy
  `resize()` returns true only for `RESIZED`.
- A zero client area returns `ZERO_AREA` without releasing buffers or changing
  their dimensions. The boolean `resize()` sets both dimensions to zero
  so `needsResize()` stays false while minimized. A client-area
  query failure returns `FAILED`.
- Both successful and failed `ResizeBuffers` calls reacquire available buffers.
  A failed resize still reports its original failure even when recovery succeeds.
  `isValid()` reports whether usable buffers remain. If reacquisition fails, all
  partially acquired references are released. Dimensions come from acquired
  buffers and are retained until a complete acquisition succeeds.
  Recovery of old buffers preserves their tracked resource states and layouts.
  Drain the queues and leave buffers in PRESENT before resizing.
  Only one thread may manage the swapchain. Avoid concurrent calls to `isValid()` and resize.
- `setTexturesChecked(bool resetState = true)` returns the buffer-acquisition
  HRESULT. Passing false preserves tracked states when recovering old buffers.
  The existing `setTextures()` signature remains and discards that result.
- Neither backend's resize entry point waits internally. Before resizing or destroying a
  swapchain, callers must stop new submissions and presents and drain all GPU work
  referencing its buffers, including queued present work. D3D12 callers must signal
  a marker fence on the presentation queue after the last `Present`, then wait for it
  to complete. A rendering fence signaled before `Present` is insufficient. Drain
  other queues that reference the buffers and release external buffer references
  before resize. Vulkan callers must also prove presentation completion as described
  below.
  The frame-latency waitable object is not a GPU/present drain fence.

## Packed color format and debug layer

- Appends `RenderFormat::R10G10B10A2_UNORM` without renumbering existing formats
  (`MAX` increases). Its size is four bytes and its block width is one texel.
  Mappings are `DXGI_FORMAT_R10G10B10A2_UNORM`,
  `VK_FORMAT_A2B10G10R10_UNORM_PACK32`, and `MTL::PixelFormatRGB10A2Unorm`.
  Metal also maps back to the shared format and uses
  `MTL::VertexFormatUInt1010102Normalized` for vertex input.
- Debug builds enable the D3D12 debug layer, but error and corruption breaks
  default to disabled. Compile Plume with `D3D12_DEBUG_LAYER_BREAK_ON_ERROR=1` to
  opt in to both. Diagnostic messages remain enabled without a debugger.

## Draw state and format capabilities

Optional fields default to disabled, and unspecified state keeps the backend default.

- `RenderFormat::D24_UNORM_S8_UINT` is appended before `MAX`. It is a four-byte,
  one-texel format that counts as depth and stencil. D3D12 uses
  `DXGI_FORMAT_R24G8_TYPELESS` with typed depth-stencil views and
  `R24_UNORM_X8_TYPELESS` sampling views. Vulkan uses
  `VK_FORMAT_D24_UNORM_S8_UINT` when the device supports attachment, sampling,
  transfer source and transfer destination usage, and otherwise uses
  `VK_FORMAT_D32_SFLOAT_S8_UINT`. Metal maps it to
  `Depth32Float_Stencil8`. `RenderDeviceCapabilities::depth24Stencil8` is true
  only when a true 24-bit depth format is available. D3D12 optimized clear values
  use the typed depth-stencil format, and its default texture view explicitly
  samples typeless D24 and D32 depth-stencil resources for 2D, array and
  multisampled 2D textures. A zero mip count covers the full mip chain.
- D3D12 enables independent blend when the first `renderTargetCount` entries of
  `renderTargetBlend` differ. Equal entries keep independent blend disabled.
  A D3D12 pipeline with `logicOpEnabled` uses the first target's blend state for
  every target because logic operations cannot be combined with independent blend.
  Vulkan uses per-attachment blend states only when its `independentBlend`
  feature is available. Differing states are invalid when that optional Vulkan
  feature is unavailable, and Plume does not reject them.
- `RenderGraphicsPipelineDesc::dynamicStencilReferenceEnabled` enables
  `RenderCommandList::setStencilReference(reference)`. The command list value
  applies from the next draw and survives pipeline changes in that list. If it was
  never set, the pipeline's `stencilReference` is used. Pipelines without the
  flag ignore the command. `dynamicStencilReference` is reported on all three
  backends.
- `RenderGraphicsPipelineDesc::sampleMask` defaults to `UINT32_MAX` and masks
  rasterizer coverage one bit per sample. D3D12 and Vulkan report
  `sampleMaskSupported`. Metal ignores the field and reports false. Vulkan
  repeats the 32-bit word for samples 32 through 63.
- `RenderGraphicsPipelineDesc::dynamicBlendConstantsEnabled` makes
  `RenderCommandList::setBlendConstants(const float *rgba)` supply the four
  blend constants at draw time. D3D12 and Vulkan report
  `dynamicBlendConstants`. A flagged pipeline starts with `(1, 1, 1, 1)`
  and a command list forgets the value at `begin()`. D3D12 restores those
  constants for an unflagged pipeline. Vulkan uses zero constants for an
  unflagged pipeline. Backends without the capability ignore the setter.

Depth-stencil copies and clears use the same paths selected by
`RenderFormatIsStencil`. Vulkan buffer-to-image copies pass both aspects in one
`VkBufferImageCopy`, which Vulkan requires to be a single aspect. Vulkan
texture-to-buffer copies select depth or stencil from the footprint size and
require a matching footprint size. Metal buffer copies do not select a depth or
stencil blit option, and a partial stencil clear uses the encoder's current
stencil reference.

## Vulkan descriptors and command recording

- Vulkan puts all root descriptors in one descriptor set and all of them share
  one `registerSpace`. That index must be at least `descriptorSetDescsCount` and below
  `maxBoundDescriptorSets`. Sets between the regular descriptor sets and that
  index are empty. `shaderRegister` names the binding in that set.
  `CONSTANT_BUFFER` uses a dynamic uniform-buffer binding.
  `SHADER_RESOURCE` and `UNORDERED_ACCESS` use dynamic storage-buffer bindings.
  The dynamic offsets follow binding order. Root descriptors can be bound only
  by graphics pipelines. Metal asserts if `setGraphicsRootDescriptor` is called.
- A root descriptor covers a fixed range from the start of its buffer. The range
  is `min(65536, maxUniformBufferRange)` for a constant buffer and
  `min(128 MiB, maxStorageBufferRange)` for a storage buffer, clamped to the
  buffer size. Every bound offset must leave that range in the buffer and be a
  multiple of `minUniformBufferOffsetAlignment` or
  `minStorageBufferOffsetAlignment`, which Vulkan limits to at most 256 bytes.
  Offsets must fit in 32 bits and use a buffer with the required `CONSTANT` or
  `STORAGE` usage flag and a native handle.
- Layout creation also rejects repeated shader registers and device limit
  violations for dynamic buffers, descriptors per set, per-stage buffers and
  `maxPerStageResources`. A boundless update-after-bind last range has its
  own limit accounting.
- Invalid root descriptor indices, missing root bindings at draw time, compute
  layouts that declare roots, invalid pipeline layouts and descriptor allocation
  failures fail the command list instead of recording an invalid command.
  In `setGraphicsRootDescriptor`, changing the buffer marks both the set and
  its dynamic offsets dirty. Changing only the offset marks just the offsets
  dirty. An identical binding leaves both flags unchanged. `acquireRootSet`
  uses the pipeline layout and buffer handles as the descriptor set cache key.
  A different pipeline layout drops the bound roots.
  `begin()` recycles its root pools and clears the recording state.
- Vulkan texture-to-buffer `copyTextureRegion` uses the destination placed
  footprint for the buffer layout and the source box or full mip for the extent.
  It refuses multisampled sources, typeless `BC5`, `BC6H` and `BC7` formats,
  D24 textures backed by D32, mismatched footprint and aspect sizes, regions
  outside the footprint, block-misaligned destinations and depth or stencil
  offsets that are not multiples of four. A refused copy fails the command list.
- `setViewports` and `setScissors` retain the supplied entries. When a bound
  graphics pipeline declares more dynamic entries, the last supplied entry is
  repeated. A pipeline with no color or depth target declares no entries and
  receives no padding. The lists clear at `begin()`.

A Vulkan command list enters a failed state when command-buffer reset, root-pool
reset, begin or end fails, or when one of the validation and allocation checks
above fails. Pipeline layout, descriptor set layout and descriptor set handles
remain null when their creation or allocation fails.
Later commands are skipped and `end()` does not end the buffer. `begin()`
starts a new recording state. A batch containing a failed list is refused,
marks every list in the batch failed, and restores the barrier layout and stage
tracking changed by that recording. An out-of-host-memory or out-of-device-memory
queue submission is handled the same way. Other queue-submit failures, including
device loss, leave tracking as recorded and set `nothingQueued` false.

A failed signal fence records the failure so a timed wait reports it instead of
waiting for a fence that cannot signal. Vulkan supplies one color-attachment
output stage mask for each wait semaphore in a submit.

## Texture views and mapped ranges

- `RenderTextureDesc::castableFormats` and
  `RenderTextureDesc::castableFormatsCount` list additional view formats. Each
  format must have the texture's texel size. Vulkan accepts uncompressed formats
  in the same texel-size class, rejects other depth formats and block-compressed
  formats, and limits a differing view to the usages that its format supports.
  D3D12 creates these textures with `CreateResource3` and an initial
  `D3D12_BARRIER_LAYOUT_COMMON`. Legacy resource-state barriers remain valid.
  D3D12 reports the capability only when the required SDK interfaces and device
  features are available. Vulkan requires API version 1.2 and, on portability
  devices, image-view format reinterpretation. D3D12 and Vulkan refuse an
  unsupported request with a null native handle. Metal ignores the list and
  creates an ordinary texture, so callers must check `castableFormats`.
- `RenderTextureViewDesc::stencilPlane` creates an unsigned stencil-plane view
  in the texture's own format. D3D12 uses plane slice 1 and exposes stencil in
  `.g`. Vulkan uses a stencil-only aspect and exposes it in `.r`.
  `RenderDeviceCapabilities::stencilView` reports support. On D3D12,
  `depthAttachmentStencilReadOnly` adds the read-only stencil flag to a
  depth read-only attachment. Vulkan's read-only layout covers both planes.
  Metal ignores both fields and reports `castableFormats` and `stencilView`
  false.
- `RenderBuffer::flushMappedRange(offset, size)` and
  `invalidateMappedRange(offset, size)` cover
  `[offset, offset + size)`, with `UINT64_MAX` meaning the buffer end.
  Vulkan calls the VMA flush and invalidate operations. Coherent memory and
  backends without `mappedRangeFlush` return true without an operation.
  Invalidate requires a completed fence wait and, on Vulkan, a transfer-write to
  host-read barrier before the call.

Validity queries default to true for backends whose wrappers do not expose a
native validity check. Vulkan reports false for missing native images, views,
fences, semaphores, framebuffers or command buffers. Pipeline layout creation
leaves its `vk` handle null on failure, but `VulkanPipelineLayout` does not expose
an `isValid` query. D3D12 reports construction failures through its backend
validity methods. A failed wrapper remains safe to destroy, but callers must not
use it as a native object.

## Capabilities, validation and device loss

`RenderFeatureName`, `RenderFeatureSupported` and
`RenderFirstMissingFeature` map these named features to capability fields
`SAMPLE_MASK`, `DYNAMIC_BLEND_CONSTANTS`, `DYNAMIC_STENCIL_REFERENCE`,
`DEPTH24_STENCIL8`, `SAMPLER_BORDER_COLOR`, `CASTABLE_FORMATS`,
`STENCIL_VIEW`, `MAPPED_RANGE_FLUSH`, `CHECKED_SWAP_CHAIN_RESIZE`,
`DEVICE_LOST_REPORTING` and `VALIDATION_LAYER_SWITCH`.

`RenderSamplerDesc::borderColor` supports the fixed three float border colors
when `samplerBorderColor` is true. Custom colors are not offered. On Vulkan,
sampling integer or stencil texels through a sampler that clamps to the border
is undefined because the border is a float color.

`RenderDevice::isDeviceLost()` defaults to false. D3D12 queries
`ID3D12Device::GetDeviceRemovedReason`. Vulkan latches
`VK_ERROR_DEVICE_LOST` returned by operations passed to `noteResult` and
exposes the state through `VulkanDevice::getDeviceLostReason()`. A successful
query on an unused object cannot rule out device loss.

`VulkanInterfaceOptions::validationLayer` defaults to false for the options
overloads. `CreateVulkanInterface(options, &refusal)` or the SDL2 window
overload requests `VK_LAYER_KHRONOS_validation` at run time only when
`validationLayer` is true, regardless of build type. If the layer is requested
but unavailable, creation returns null and stores the reason in `refusal`. The
no-options overload keeps the build-time validation choice.

`VulkanInterfaceOptions::swapChainMaintenance` also defaults to false.
When true, Plume requests `VK_EXT_surface_maintenance1` and
`VK_KHR_get_surface_capabilities2` when available. Vulkan enables
`VK_EXT_swapchain_maintenance1` only when its device feature and instance
dependencies are available. `surfaceMaintenance1` records the enabled
instance dependencies and `RenderDeviceCapabilities::swapChainMaintenance`
records device support. The option is opt-in and does not change a default
interface creation.

## Vulkan acquire, resize and swapchain usage

`RenderSwapChain::acquireTextureChecked(semaphore, &index, timeoutNs)` returns
`ACQUIRED`, `SUBOPTIMAL`, `OUT_OF_DATE`, `TIMEOUT`, `DEVICE_LOST` or
`FAILED`. `ACQUIRED` and `SUBOPTIMAL` hand out an image and signal the
semaphore. `OUT_OF_DATE` and `TIMEOUT` hand out no image and leave the
semaphore unsignaled. A timeout of zero polls without waiting and `UINT64_MAX`
waits indefinitely. The default implementation calls the unbounded
`acquireTexture` and reports `ACQUIRED` or `FAILED`.

On Vulkan, a successful or suboptimal checked acquire marks the image as last
used at the graphics stages. The first image transition therefore waits for
the acquire semaphore at the color-attachment output stage. The unbounded
`acquireTexture` path keeps its existing tracking behavior.

`VulkanSwapChain::resizeChecked()` returns `RESIZED`, `ZERO_AREA`,
`DEVICE_LOST` or `FAILED` with the Vulkan result in `nativeCode`.
A zero window or zero extent after surface clamping returns `ZERO_AREA`
without touching the active swapchain. The legacy `resize()` may attempt a
clamped zero extent and reports the attempted size after a failed creation.
A Vulkan resize retires the current chain even when creation, image retrieval or
view creation fails. The active chain is then empty and can be rebuilt. A
successful chain starts present IDs at one.

Neither Vulkan resize entry point waits internally. Callers must stop new
submissions and presents, drain all queues and queued present work, and release
external buffer references before resize or destruction.

`RenderSwapChainDesc::transferSource` defaults to false and is a Vulkan-only
request for `VK_IMAGE_USAGE_TRANSFER_SRC_BIT`. The surface may deny it.
`VulkanSwapChain::transferSourceGranted` and `imageUsageGranted` report the
current result. Color attachment usage is always requested. Transfer destination
and sampled usage are requested only when the surface supports them.

## Vulkan present completion and deferred retirement

`VulkanSwapChain::waitPresentIdle()` waits without a timeout and returns
`SIGNALED`, `DEVICE_LOST` or `FAILED`. Queue idle alone cannot establish that
the presentation engine has released the swapchain or its semaphores
(Khronos, swapchain semaphore reuse guide).

With present fences, a successful `waitPresentsComplete(timeoutNs)` covers
the tracked presents. Without them, reacquire the same image and wait on its
acquire semaphore or fence before reusing its present semaphore. The
Khronos swapchain recreation sample keeps the old chain and its present
semaphores until the first present on the replacement chain completes.
It confirms completion by reacquiring that image and waiting for the acquire.

At teardown there may be no further acquire. Without the extension, waiting
for idle, destroying the swapchain and then destroying its present semaphores
leaves a gap in the evidence for presentation completion.

`RenderSwapChainDesc::enablePresentFences` defaults to false and is a Vulkan
opt-in that requires `swapChainMaintenance`. Each present that returns success,
suboptimal or out-of-date is tracked with its fence.
`waitPresentsComplete(timeoutNs)` waits for those fences and returns
`SIGNALED`, `TIMEOUT`, `DEVICE_LOST` or `FAILED`. `pollPresentFences()`
recycles signaled fences without waiting. A failed present fence creation refuses
the present and marks the chain unproven. A failed fence status query or reset
parks the fence, marks the chain unproven and returns false from that poll.

Any present result other than success, suboptimal or out-of-date leaves its
waits unresolved and marks the chain unproven even when present fences are
disabled. `hasUnprovenPresents()` reports this state.

`RenderSwapChainDesc::deferRetiredSwapChains` defaults to false. On Vulkan,
enable it to keep replaced chains for explicit collection. The count is
available through `retiredSwapChainCount()`.

`collectRetired(assumeIdle)` polls fences first. A failed query or reset can
mark a chain unproven. Collection proceeds oldest first and stops at any
unproven chain, even with `assumeIdle`. For other chains, pass true only when
the caller has independent evidence of completion. This bypasses the pending
fence check. With false, collection requires present fences and stops at the
first chain with an outstanding fence. The return value counts destroyed chains.

With deferred retirement, a resize failure after retirement can leave the
swapchain marked as leaked even if no replacement image exists. Plume retains
the old views and any partial replacement. In this case teardown skips the
fence wait and leaves all handles alive.

Otherwise teardown waits up to five seconds on outstanding and abandoned
fences. Device loss recorded before this wait permits destruction because
execution has stopped. If completion remains uncertain, Plume leaves the
fences, views, swapchains and surface alive. The device and instance also
stay alive, including the fallback buffer, allocator and pipeline cache.

`VulkanSwapChain::releaseImages(indices, count)` returns acquired but
unpresented images through `VK_EXT_swapchain_maintenance1`. It returns false
without that capability or an active swapchain. The acquire semaphore or fence
for each released image still needs to be waited on.

The ReRevved host requests `VulkanInterfaceOptions::swapChainMaintenance`
and deferred retirement. Before resize it waits for present fences when
available. Its fallback accepts `waitPresentIdle()` despite the limitation
above. After rebuilding the chain, release semaphores and framebuffers, it
calls `collectRetired(true)`.

The host can undo an abandoned acquire only with `swapChainMaintenance` and
only before recording or submission. It consumes the acquire semaphore with
an empty submission before calling `releaseImages`. Without that capability,
the host treats abandonment as a terminal failure and skips both steps.
Teardown consumes acquire semaphores without releasing images. The host
checks `transferSourceGranted` before copying from a swapchain image.

## Vulkan pipeline cache

Vulkan creates one `VkPipelineCache` per device and passes it to compute,
graphics and ray tracing pipeline creation. A cache creation failure leaves
pipelines uncached. `RenderDevice::getPipelineCacheData(data)` returns false
when no cache exists, the device is lost or the read fails. False does not
guarantee that `data` is empty. A size change reported as `VK_INCOMPLETE` gets
four total read attempts.

`RenderDevice::seedPipelineCache(data, size)` accepts a nonempty backend cache
before other threads create pipelines. Vulkan creates a temporary cache and
merges it into the device cache when one exists, or adopts it when the device
cache is null. A driver may ignore incompatible data.
Malformed or unusable data can return false. D3D12 and Metal keep the default
methods that return false and do not cache.

Pipeline cache bytes are not persisted by Plume. Callers validate the
`VkPipelineCacheHeaderVersionOne` header, store the bytes and decide when to seed
or save them. The ReRevved host seeds before the producer starts and saves only
after a proven teardown.
