# CLAUDE.md — UE5 LLDB Data Formatters

## Project Overview

This repository provides **LLDB data formatters** for Unreal Engine 5 types, enabling human-readable display of UE5 C++ objects in the LLDB debugger on Linux (and macOS). It is a single Python plugin file imported directly into LLDB at debugger startup.

**Copyright:** Epic Games, Inc. All Rights Reserved.

**Primary file:** `UEDataFormatters_2ByteChars.py` (776 lines)

---

## Repository Structure

```
UE5DataFormattersForLinux/
└── UEDataFormatters_2ByteChars.py   # The entire plugin — all formatters live here
```

There is no build system, no test framework, no CI/CD, and no external dependencies beyond the `lldb` Python module (provided by LLDB itself).

---

## Installation

To use the formatters:

1. Create `~/.lldbinit` if it doesn't exist:
   ```
   touch ~/.lldbinit
   ```

2. Add these lines to `~/.lldbinit` (adjust the path):
   ```
   settings set target.inline-breakpoint-strategy always
   command script import "/Path/To/UEDataFormatters_2ByteChars.py"
   ```

3. Restart your debugger (LLDB / Xcode / VS Code with LLDB).

---

## Architecture

The plugin registers two categories of formatters with LLDB:

### Summary Providers (functions)

Return a concise string representation shown inline in the debugger.

| Function | UE5 Type | Output Example |
|---|---|---|
| `UETCharSummaryProvider` | `TCHAR`, `TCHAR*`, `TCHAR[]` | `u"Hello"` |
| `UESignedCharSummaryProvider` | `signed char *` | `"foo"` |
| `UEFStringSummaryProvider` | `FString` | `string="Hello World"` |
| `UEFNameEntrySummaryProvider` | `FNameEntry` | `name=MyObject` |
| `UEFNameSummaryProvider` | `FName`, `FMinimalName` | `'name=Cube'` |
| `UEUObjectBaseSummaryProvider` | `UObject*`, `UObjectBase`, `U[A-Z].*` | `name=BP_MyActor` |
| `UEFFieldClassSummaryProvider` | `FFieldClass` | (field class name) |
| `UEFFieldSummaryProvider` | `FField` | (field name) |
| `UEFWeakObjectPtrSummaryProvider` | `FWeakObjectPtr` | `object=nullptr` / `object=STALE` / `object=0x...` |
| `UEChunkedArraySummaryProvider` | `TChunkedArray<T>` | `size=N` |
| `UESparseArraySummaryProvider` | `TSparseArray<T>` | `size=N` |
| `UEBitArraySummaryProvider` | `TBitArray<T>` | `size=N` |
| `UEArraySummaryProvider` | `TArray<T>` | `size=N` |
| `UESetSummaryProvider` | `TSet<T>` | `size=N` |
| `UEMapSummaryProvider` | `TMap<K,V>` | `size=N` |
| `UEVectorSummaryProvider` | `FVector` | `(X, Y, Z)` |
| `UERotatorSummaryProvider` | `FRotator` | `(Pitch: P, Yaw: Y, Roll: R)` |

### Synthetic Providers (classes)

Expose child elements (array items, object references) for expansion in the debugger variable view.

| Class | UE5 Type |
|---|---|
| `UETWeakObjectPtrSynthProvider` | `TWeakObjectPtr<T>`, `TAutoWeakObjectPtr<T>` |
| `UEChunkedArraySynthProvider` | `TChunkedArray<T>` |
| `UESparseArraySynthProvider` | `TSparseArray<T>` |
| `UEBitArraySynthProvider` | `TBitArray<T>` |
| `UEArraySynthProvider` | `TArray<T, Allocator>` |
| `UESetSynthProvider` | `TSet<T>` |
| `UEMapSynthProvider` | `TMap<K,V>`, `TMapBase<K,V>` |

### Helper Functions

| Function | Purpose |
|---|---|
| `UEFNameIndexToEntry(EntryId)` | Resolves an FName index to its `FNameEntry*` via `GNameBlocksDebug` |
| `find_first_fname(sbval, depth, max_depth)` | Recursively searches an `SBValue` tree for the first child with an `FName` type |
| `read_nameprivate(sbval)` | Reads `NamePrivate` from a UObject at hardcoded offset `0x18` (UE5.6, 64-bit) |

### Initialization

`__lldb_init_module(debugger, dict)` — Called automatically by LLDB when the script is imported. Registers all type summaries and synthetic providers under the `UEDataFormatters` category using `debugger.HandleCommand()`.

---

## Code Conventions

### Naming
- **All functions and classes use `UE` prefix**: `UETCharSummaryProvider`, `UEArraySynthProvider`
- **Summary providers**: `UE<TypeName>SummaryProvider` (plain functions)
- **Synthetic providers**: `UE<TypeName>SynthProvider` (classes)
- **Local variables**: `CamelCase` with descriptive names (`ArrayNumVal`, `ElementTypeSize`)

### Synthetic Provider Interface
Every synthetic provider class must implement:
```python
def __init__(self, valobj, dict): ...   # Store self.valobj; init state
def num_children(self): ...              # Return count of children
def get_child_index(self, name): ...     # Parse "[N]" → int N
def get_child_at_index(self, index): ... # Return SBValue for element at index
def update(self): ...                    # Called before access; fetch members into self.*
def has_children(self): ...              # Always return True
```

### Error Handling
- All `update()` methods wrap body in `try/except: pass` — fail silently to avoid crashing the debugger.
- Summary providers return descriptive fallback strings: `<invalid FVector>`, `object=nullptr`, `string=Empty`, `string=Invalid`.
- Bound checks (`if index < 0`, `if index >= self.num_children()`) guard every `get_child_at_index`.

### LLDB API Patterns
- **Type introspection**: `valobj.GetType().GetUnqualifiedType()`, `GetNumberOfTemplateArguments()`, `GetTemplateArgumentType(0)`
- **Child access**: `valobj.GetChildMemberWithName('Field')`, `valobj.GetChildAtIndex(n)`
- **Expression evaluation**: `valobj.CreateValueFromExpression('label', 'C-expr')`
- **Memory reads**: `valobj.process.ReadMemory(addr, num_bytes, lldb.SBError())`
- **Offset-based children**: `sbvalue.CreateChildAtOffset('[N]', offset, type)`

### UE5-Specific Memory Layout (UE5.6, 64-bit)
- `NamePrivate` (`FName`) sits at offset **`0x18`** inside `UObject`-derived types — hardcoded in `read_nameprivate()`.
- `FName` indices use `GNameBlocksDebug`: `block = Index >> 16`, `entry = alignof(FNameEntry) * (Index & 0xFFFF)`.
- `TArray` may store data in `AllocatorInstance.Data` (heap), `AllocatorInstance.InlineData` (SSO), or `AllocatorInstance.SecondaryData.Data` (large inline).
- `TSet` / `TMap` element stride = `ElementType.GetByteSize() + sizeof(FSetElementId) + sizeof(int32)`.
- `TCHAR` is 2 bytes (UTF-16) in UE5.6; use `sizeof(TCHAR)` to detect vs UTF-32.

---

## Development Workflow

### Making Changes

There is no build step. Edit the `.py` file and reload in LLDB:

```
(lldb) command script import /path/to/UEDataFormatters_2ByteChars.py
```

Or restart the debugger session entirely.

### Enabling Debug Logging

Uncomment line 11 of the file to enable verbose formatter logging:
```python
lldb.formatters.Logger._lldb_formatters_debug_level = 1
```

### Testing Changes

There is no automated test suite. Validate changes by:
1. Attaching LLDB to a running UE5 process (or opening a coredump).
2. Setting a breakpoint where the target type is in scope.
3. Inspecting the variable in the LLDB variable view or with `po`/`p`.

### Git Workflow

- Default development branch: `master` (upstream: `origin/main`)
- Feature/AI branches: `claude/<description>-<id>`
- Commits use simple descriptive messages (no ticket references in history to date)

```bash
git add UEDataFormatters_2ByteChars.py
git commit -m "Add formatter for FMyType"
git push -u origin <branch-name>
```

---

## Key Constraints and Gotchas

1. **UE version sensitivity**: The `0x18` offset for `NamePrivate` in `read_nameprivate()` is hardcoded for UE5.6 (64-bit). Different UE versions or 32-bit builds will require updating this offset.

2. **TCHAR encoding**: The formatter detects TCHAR size at runtime via `sizeof(TCHAR)` to choose UTF-16 vs UTF-32. Do not hardcode the encoding.

3. **TSet/TMap element sizing**: Element stride accounts for `FSetElementId` + `int32` overhead beyond the element type itself. Padding may cause issues — noted with `# This may fail due to C++ struct padding` in the code.

4. **Allocation flag checks are disabled**: In `UESetSynthProvider` and `UEMapSynthProvider`, the per-element `HasObject` allocation flag check is commented out and always set to `1`. This is a known limitation.

5. **Typo in UESparseArraySynthProvider**: Line 335 has `'[5s]'` instead of `'[%s]'` — a latent bug in the inline-data code path of sparse arrays.

6. **No external imports**: The only imports are `lldb` and `lldb.formatters.Logger`. Do not add third-party dependencies — they will not be available in the LLDB Python environment.

7. **Module name matters**: LLDB references formatters by module path (e.g., `UEDataFormatters_2ByteChars.UEArraySummaryProvider`). If the filename is renamed, all `__lldb_init_module` registration strings must be updated to match.

---

## LLDB Reference Documentation

- Python API: https://lldb.llvm.org/python_reference/index.html
- SBValue class: https://lldb.llvm.org/python_reference/lldb.SBValue-class.html
