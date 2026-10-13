# Local patches

Changes on top of upstream renderbag/plume (base e48a55be0cff0f1e82b25cd0ab68be37357ee0f9)
for callers that need bounded waits and observable submit/present outcomes. Every
existing signature is unchanged and the APIs below are additions. The D3D12 safety
changes and failure behavior are listed below. LICENSE is untouched.

## Result types (`plume_render_interface_types.h`)

Each result pairs a status with `nativeCode`, the backend's raw code (HRESULT on D3D12,
VkResult on Vulkan, an `NS::Error` code on Metal, otherwise 0).

- `RenderWaitResult` / `RenderWaitStatus`: `SIGNALED`, `TIMEOUT`, `DEVICE_LOST`, `FAILED`.
- `RenderSubmitResult` / `RenderSubmitStatus`: `SUBMITTED`, `DEVICE_LOST`, `FAILED`.
- `RenderPresentResult` / `RenderPresentStatus`: `PRESENTED`, `OCCLUDED`,
  `OUT_OF_DATE_OR_SUBOPTIMAL`, `DEVICE_LOST`, `FAILED`.

Timeouts are in nanoseconds; `UINT64_MAX` waits indefinitely.

## `RenderCommandQueue`

- `waitForCommandFence(fence, timeoutNs)` returns a `RenderWaitResult`.
  - Vulkan: `vkWaitForFences` with the timeout; the fence is reset only after a
    `SIGNALED` result, so a `TIMEOUT` can be retried. `VK_ERROR_DEVICE_LOST` maps to
    `DEVICE_LOST`.
  - D3D12: waits on the fence event with the timeout rounded up to whole milliseconds.
    A signaled event whose fence completed value is `UINT64_MAX`, or a timeout while
    `GetDeviceRemovedReason` fails, is `DEVICE_LOST`; otherwise a timeout is `TIMEOUT`
    and the event stays armed for a retry.
  - Metal: `dispatch_semaphore_wait` with the timeout; an errored command buffer is
    reported as `FAILED` (`DEVICE_LOST` for `MTLCommandBufferErrorDeviceRemoved`). The
    error code lives on the fence and is shared by all in-flight submissions that signal
    it, and each new submission resets it.
  - After `TIMEOUT` the submission is still in flight. Wait again, and do not signal the
    fence from another submission until a wait returns something other than `TIMEOUT`
    (Vulkan requires the fence to be unsignaled and not pending at submit). On D3D12 the
    auto-reset event can also be woken by an earlier submission, so the wait only reports
    `SIGNALED` once the fence reached the last signaled value and otherwise keeps waiting
    for the remaining time.
  - Adds a bounded alternative to the unbounded, result-less legacy waits, which are
    unchanged (`WaitForSingleObjectEx(INFINITE)` on D3D12, `vkWaitForFences(UINT64_MAX)`
    with only a printed failure on Vulkan).
- `executeCommandListsChecked(...)` takes the same arguments as `executeCommandLists`
  and returns a `RenderSubmitResult`. `executeCommandLists` forwards to it.
  - D3D12 now checks the HRESULT of `Wait`, `Signal` and `SetEventOnCompletion`. A
    semaphore value only advances once its `Signal` succeeded.
  - Vulkan returns the `vkQueueSubmit` result.
  - Metal commits without a result and always returns `SUBMITTED`.
  - When a submission that was meant to signal a fence fails, the fence remembers the
    failure (cleared by the next successful submission with that fence) and the timed
    `waitForCommandFence` returns `FAILED` or `DEVICE_LOST` with the raw code instead of
    timing out or reporting success. The untimed `waitForCommandFence` is unchanged.
  - `FAILED` or `DEVICE_LOST` from a submission does not mean that no GPU work is in
    flight: earlier steps of the same call (for example `ExecuteCommandLists`) may have
    been issued.
  - Legacy D3D12 `executeCommandLists` forwards to the checked variant, so its failure
    paths changed: it returns early when the queue `Wait` fails (before
    `ExecuteCommandLists`), and returns early when a semaphore `Signal` fails, skipping
    the remaining semaphore signals and the fence signal. Previously the failures were
    ignored and execution continued.
  - Fixes: D3D12 `executeCommandLists` ignoring `Wait`, `Signal` and
    `SetEventOnCompletion` failures.

## `RenderSwapChain`

- `presentChecked(textureIndex, waitSemaphores, waitSemaphoreCount)` returns a
  `RenderPresentResult`. `present()` forwards to it and returns the same bool as before.
  - D3D12: `S_OK` and other success codes are `PRESENTED`, `DXGI_STATUS_OCCLUDED` is
    `OCCLUDED`, `DXGI_ERROR_DEVICE_REMOVED` / `DEVICE_RESET` / `DEVICE_HUNG` /
    `DRIVER_INTERNAL_ERROR` are `DEVICE_LOST` (with `GetDeviceRemovedReason` as the raw
    code when it reports one), anything else is `FAILED`. Success codes such as
    `DXGI_STATUS_MODE_CHANGE_IN_PROGRESS` map to `PRESENTED`.
  - Vulkan: `VK_SUCCESS` is `PRESENTED`, `VK_SUBOPTIMAL_KHR` and
    `VK_ERROR_OUT_OF_DATE_KHR` are `OUT_OF_DATE_OR_SUBOPTIMAL`, `VK_ERROR_DEVICE_LOST`
    is `DEVICE_LOST`, anything else is `FAILED` (including `VK_ERROR_SURFACE_LOST_KHR`,
    which loses the surface rather than the device). The bool `present()` keeps treating
    `VK_SUBOPTIMAL_KHR` as success except on Apple.
  - Metal: always `PRESENTED`.
  - Fixes: `SUCCEEDED(hr)` collapsing occlusion, device removal and other errors into
    one bool.
- `wait(timeoutNs)` returns a `RenderWaitResult` for present wait. `wait()` forwards to
  it with its previous bound (infinite on D3D12, 100 ms on Vulkan, 1 s on Metal).
  - Fixes: the unbounded `WaitForSingleObject(INFINITE)` in `D3D12SwapChain::wait`
    and the ignored `vkWaitForPresentKHR` result.

The Metal changes are not compiled on Windows.

## D3D12 construction and copy safety

- `D3D12SwapChain`, `D3D12CommandList`, `D3D12CommandFence`, and `D3D12Pipeline`
  add `isValid()` and `getCreationResult()` (HRESULT). These are backend-specific
  methods in `plume_d3d12.h`; factories still return the existing interface types
  and retain ownership behavior. Callers using D3D12 can cast to the corresponding
  backend type and check validity before using the object. These checks describe
  construction, not later device loss; swapchain validity also requires acquired
  buffers. Failed objects remain safe to destroy.
- Swapchain destruction iterates the actual texture vector, including partial
  construction, and closes the frame-latency handle. The temporary swapchain COM
  reference is released after querying `IDXGISwapChain3`, including failure paths.
  Window association, interface query, waitable-handle acquisition, and `GetBuffer`
  failures are observable through the construction result.
- `maxFrameLatency == 0` retains DXGI's default without calling
  `SetMaximumFrameLatency(0)`. A nonzero request that fails is printed and recorded
  in `getFrameLatencyResult()`; construction continues as upstream did, keeping
  DXGI's current latency.
- Compute and graphics PSO creation HRESULTs are recorded and failures printed.
  Raytracing creation, extension, and properties-query results are recorded too.
  Command-list creation includes allocator creation and the initial `Close`;
  fence creation includes the event handle, with Win32 errors converted to HRESULT.
- Texture-to-buffer `copyTextureRegion` skips destination sample-position setup
  when the destination has no texture and resets any previously active positions.
  Buffer-to-texture and texture-to-texture copies keep their existing setup.

## D3D12 checked resize

- `D3D12SwapChain::resizeChecked()` returns `RenderResizeResult`, containing
  `RenderResizeStatus` (`RESIZED`, `ZERO_AREA`, `DEVICE_LOST`, `FAILED`) and a native
  HRESULT. The result types live in `plume_render_interface_types.h`; the method
  is D3D12-specific. Legacy `resize()` returns true only for `RESIZED`.
- A zero client area returns `ZERO_AREA` without releasing buffers or changing
  their dimensions. Legacy `resize()` then sets the width and height to zero as
  upstream did, so `needsResize()` stays false while minimized. A client-area
  query failure returns `FAILED`.
- Both successful and failed `ResizeBuffers` calls reacquire available buffers.
  A failed resize still reports its original failure even when recovery succeeds.
  `isValid()` reports whether usable buffers remain; if reacquisition fails, all
  partially acquired references are released. Dimensions come from acquired
  buffers and are retained until a complete acquisition succeeds.
  Recovery of old buffers preserves their tracked resource states and layouts;
  this assumes callers resize only after draining, with the buffers in PRESENT.
  Swapchain state is single-owner: do not call `isValid()` concurrently with a
  resize.
- `setTexturesChecked(bool resetState = true)` returns the buffer-acquisition
  HRESULT; passing false preserves tracked states when recovering old buffers.
  The existing `setTextures()` signature remains and discards that result.
- Neither resize entry point waits internally. Before resizing or destroying a
  swapchain, callers must stop new submissions/presents and drain all GPU work
  referencing its buffers, including queued Present work. Signal a marker fence
  on the presentation queue after the last `Present`, then wait for it to complete;
  a rendering fence signaled before `Present` is insufficient. Drain other queues
  that reference the buffers and release external buffer references before resize.
  The frame-latency waitable object is not a GPU/present drain fence.

## Packed color format and debug layer

- Appends `RenderFormat::R10G10B10A2_UNORM` without renumbering existing formats
  (`MAX` increases). Its size is four bytes and its block width is one texel.
  Mappings are `DXGI_FORMAT_R10G10B10A2_UNORM`,
  `VK_FORMAT_A2B10G10R10_UNORM_PACK32`, and `MTL::PixelFormatRGB10A2Unorm`.
  Metal also maps back to the shared format and uses
  `MTL::VertexFormatUInt1010102Normalized` for vertex input.
- Debug builds still enable the D3D12 debug layer, but error and corruption breaks
  default to disabled. Compile Plume with `D3D12_DEBUG_LAYER_BREAK_ON_ERROR=1` to
  opt in to both; diagnostic messages remain enabled without a debugger.
