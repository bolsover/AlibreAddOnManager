---
sessionId: session-261115-144353-15wi
---

# Technical Design

### Current Implementation
- `src/AlibreAddOnManager/AlibreAddOn.cs`: `AddOnLoad(IntPtr, IAutomationHook, IntPtr)` does `_root = (IADRoot) pAutomationHook.Root; _addOn = new AddOnManagerAddOn(_root, hwnd);`. `AddOnInvoke(IntPtr hwnd, IntPtr pAutomationHook, ...)` currently only returns if `_addOn == null`, otherwise forwards `isLicensed` and calls `_addOn.InvokeCommand(_addOn.RootMenuItem, sessionName)`. It never uses `pAutomationHook`, so it does nothing when `AddOnLoad` was not run (for example when launched from Home).
- `src/AlibreAddOnManager/AddOnManagerAddOn.cs`: constructor `AddOnManagerAddOn(IADRoot root, IntPtr parentWindow)`; `InvokeCommand` opens `ManagerForm` modally and handles its own exceptions.

### Proposed Changes
In `AddOnInvoke`, obtain `IAutomationHook` from the raw `IntPtr` and build `_root` / `_addOn` the same way `AddOnLoad` does, then invoke the root command:

```csharp
public static void AddOnInvoke(IntPtr hwnd, IntPtr pAutomationHook, string sessionName, bool isLicensed, int reserved1, int reserved2)
{
    try
    {
        if (pAutomationHook != IntPtr.Zero)
        {
            var hook = (IAutomationHook) Marshal.GetObjectForIUnknown(pAutomationHook);
            _root = (IADRoot) hook.Root;
            _addOn = new AddOnManagerAddOn(_root, hwnd);
        }

        if (_addOn == null) return; // no hook supplied and AddOnLoad did not succeed

        _addOn.setIsAddOnLicensed(isLicensed);
        _addOn.InvokeCommand(_addOn.RootMenuItem, sessionName);
    }
    catch (Exception e)
    {
        MessageBox.Show("Alibre Add-On Manager failed to start:\n\n" + e.Message,
            AddOnManagerAddOn.Title, MessageBoxButtons.OK, MessageBoxIcon.Error);
    }
}
```

- `Marshal.GetObjectForIUnknown` converts the native interface pointer to a COM object (it takes its own reference); the result is cast to the `IAutomationHook` interop type already used in `AddOnLoad`. `System.Runtime.InteropServices` is already imported in the file, so no new `using` is needed.
- Instantiation is the same two lines as in `AddOnLoad`; `_root` and `_addOn` are overwritten with the fresh instances so `GetRoot()` / `GetAddOnInterface()` stay consistent.
- If `pAutomationHook` is `IntPtr.Zero`, the existing `_addOn` from `AddOnLoad` is reused (fallback).
- A try/catch is needed now because the hook conversion can throw (`InvalidCastException`, `COMException`); `InvokeCommand` still catches its own errors.
- `AddOnManagerAddOn.cs` is not changed.

### Risks
- If Alibre passes a pointer that is not an `IUnknown`-compatible `IAutomationHook`, the cast fails; the catch reports the error instead of crashing Alibre.
- Replacing `_addOn` on every invoke discards the instance previously returned by `GetAddOnInterface()`. `AddOnManagerAddOn` holds only `_root` and `_parentWindow`, so this is harmless.

# Testing

### Validation Approach
- Build `AlibreAddOnManager.slnx` and check that `AlibreAddOn.cs` compiles with no errors or warnings.

### Key Scenarios
- Non-zero `pAutomationHook`: `_root` and `_addOn` are created from the hook, then `InvokeCommand(7301, sessionName)` opens the manager dialog.
- `IntPtr.Zero` hook with a loaded `_addOn`: the existing instance is used.
- `IntPtr.Zero` hook and `_addOn == null`: returns silently.
- Invalid pointer: error MessageBox, no exception escapes.

# Delivery Steps

### Step 1: Instantiate AddOnManagerAddOn from the hook in AddOnInvoke
`AlibreAddOn.AddOnInvoke` converts `pAutomationHook` to `IAutomationHook`, builds `_root` and `_addOn`, and launches the manager.

- In `src/AlibreAddOnManager/AlibreAddOn.cs`, when `pAutomationHook != IntPtr.Zero`, call `Marshal.GetObjectForIUnknown` and cast to `IAutomationHook`.
- Set `_root = (IADRoot) hook.Root` and `_addOn = new AddOnManagerAddOn(_root, hwnd)`.
- Keep the `_addOn == null` guard, the `setIsAddOnLicensed(isLicensed)` call and `InvokeCommand(_addOn.RootMenuItem, sessionName)`.
- Wrap the body in try/catch that shows a MessageBox on failure.

### Step 2: Build and verify
The solution compiles cleanly with the updated `AddOnInvoke`.

- Run `dotnet build AlibreAddOnManager.slnx --nologo -v minimal --no-incremental` and fix any errors or warnings in `AlibreAddOn.cs`.
- Confirm `AddOnManagerAddOn.cs` needs no changes.