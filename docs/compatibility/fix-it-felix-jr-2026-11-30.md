# Fix It Felix Jr. launch crash — November 30, 2026

## Reported failure

Fix It Felix Jr. 1.3 (`com.disney.FixItFelixJr`, original SDK 6.0, minimum
OS 4.3, unencrypted ARMv7) shows its Disney splash screen and then the whole
process is killed. The game is a Unity/Mono/FMOD title, not a plain Cocoa
app, and runs with `LC32_GUEST_ENV_NATIVE_GUEST_THREADS`-style native guest
pthreads enabled.

Every device crash report showed the identical signature: `EXC_GUARD` /
`GUARD_TYPE_MACH_PORT` / `INVALID_NAME`, `SIGKILL`, on the main thread inside
`DynarmicCallbacks32::CallSVC` → `syscallRetCarry`, triggered by SVC `-18`
(`_kernelrpc_mach_port_deallocate_trap`). This is fatal on current iOS because
mach port misuse is a hard kernel-enforced guard, not a recoverable error
return, for any process built against a modern SDK.

## Root cause

A synchronous file-based trace of every `-18`/`-27` mach-port call on device
(bypassing log rate-limiting, which drops bursty `os_log`/stderr output and
otherwise hides the fatal call) showed the main thread deallocating a port
name that the kernel already reported as entirely gone — not merely
refcount-exhausted, but absent from the IPC namespace (`KERN_INVALID_NAME`
on both a send-right and a dead-name query).

`GuestBsdthreadTerminate` (`dynarmic_native_jit.cpp`) released an exiting
guest thread's Mach port with `mach_port_destroy`, which removes the whole
IPC entry — including any send rights other code still legitimately holds
to that exact name (acquired, for example, through `thread_self_trap`/SVC
`-27`, or cached by the guest runtime's own thread-handle bookkeeping, which
the trace also showed the main thread doing for other threads' ports). A
real Darwin thread exit instead only clears the receive right, and the
kernel automatically converts any remaining send rights to dead names —
which an ordinary `mach_port_deallocate` can still release harmlessly.
Destroying the whole entry instead turned that later, otherwise-normal
deallocate into a fatal `INVALID_NAME` guard violation.

This is not specific to Felix or Unity/Mono/FMOD: any guest app running with
native guest threads that holds a send right to another thread's port
past that thread's exit can hit the same kill.

## Fix

`GuestBsdthreadTerminate` now releases only the terminating thread's receive
right (`mach_port_mod_refs(..., MACH_PORT_RIGHT_RECEIVE, -1)`) instead of
calling `mach_port_destroy`. Outstanding send rights degrade to dead names
as the kernel normally allows, instead of being yanked out from under their
holders.

## Verification

Reproduced on a physical iPhone 15 Pro, iOS 17.0.3, Dopamine jailbreak,
LiveExec32 installed as the jailbreak tweak package, game sideloaded via
TrollStore. The crash was 100% reproducible before the fix (6 crash reports
across repeated launches, all the identical signature) and did not recur
after rebuilding and reinstalling the patched `LiveExec32Shared` framework;
the game now launches past the splash screen into gameplay.

No source-level regression tests were added for this native-thread-exit
path; it needs real concurrent native guest threads (Mono's GC thread, an
FMOD audio thread, and the main thread racing on a shared/cached port) to
reproduce, which the existing simulator-based test harness does not
currently model.

## Remaining issue (separate from this fix)

With the crash fixed, the game's score HUD is now partially obscured by the
device's Dynamic Island/notch, since the original game predates non-rectangular
display cutouts and was not built with safe-area insets in mind. This looks
like it belongs with LiveExec32's existing legacy-canvas/safe-area handling
(see `docs/configuration.md`'s low-SDK layout section) rather than a
game-specific patch, but has not been investigated here.
