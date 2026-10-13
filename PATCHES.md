# Local patches

Changes on top of upstream renderbag/plume (base e48a55be0cff0f1e82b25cd0ab68be37357ee0f9)
for callers that need bounded waits and observable submit/present outcomes. Every
existing signature is unchanged and the APIs below are additions. Existing behavior is
unchanged on success paths; the only deviations are two D3D12 failure paths of the legacy
`executeCommandLists` (see below). LICENSE is untouched.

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
