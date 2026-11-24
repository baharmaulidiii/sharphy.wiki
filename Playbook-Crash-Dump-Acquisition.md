# SRE Playbook: Capturing .NET Memory Dumps in Production (Linux & Windows)

Capturing a memory dump at the moment of failure is essential for determining root causes without reproducing issues in production. This playbook explains how to acquire crash dumps in **Docker**, **Kubernetes**, and **Windows Server** environments, and feed them into Sharphy.

---

## 🐧 1. Linux & Kubernetes Environments (`createdump`)

Since .NET Core 3.0+, Microsoft provides a built-in unmanaged crash generation utility named `createdump`, located in the runtime directory next to `libcoreclr.so`.

### Automatic Crash Dump on Unhandled Exceptions
You can configure any .NET application in Docker/Kubernetes to automatically dump memory upon fatal crashes by setting three standard environment variables:

```dockerfile
# Add to your Dockerfile or Kubernetes Pod specification:
ENV DOTNET_DbgEnableMiniDump=1
ENV DOTNET_DbgMiniDumpType=4
ENV DOTNET_DbgMiniDumpName=/dumps/coredump_%p_%t.dmp
```

#### Meaning of Parameters:
- `DOTNET_DbgEnableMiniDump=1`: Enables automated dump generation on process crash.
- `DOTNET_DbgMiniDumpType`:
  - `1`: Normal MiniDump (Threads and call stacks only, smallest size).
  - `2`: MiniDumpWithDataSegs.
  - `3`: MiniDumpWithPrivateReadWriteMemory.
  - `4`: **MiniDumpWithFullMemory** (Recommended for Sharphy to inspect the full managed heap and GC segments).
- `DOTNET_DbgMiniDumpName`: Path pattern (`%p` is process ID, `%t` is timestamp).

### Kubernetes Volume Mount Note
Make sure `/dumps` is mounted to a persistent volume (`emptyDir: {}` or PVC) so the dump persists if the container restarts:
```yaml
spec:
  containers:
    - name: api-service
      env:
        - name: DOTNET_DbgEnableMiniDump
          value: "1"
        - name: DOTNET_DbgMiniDumpType
          value: "4"
        - name: DOTNET_DbgMiniDumpName
          value: "/dumps/crash_%p.dmp"
      volumeMounts:
        - name: dump-storage
          mountPath: /dumps
  volumes:
    - name: dump-storage
      emptyDir: {}
```

### Manual Dump on Running/Stuck Linux Process (`dotnet-dump`)
If a container is hung or deadlocked without crashing:
```bash
# Install dotnet-dump
dotnet tool install -g dotnet-dump

# List active .NET processes
dotnet-dump ps

# Collect full dump
dotnet-dump collect -p <PID> --type Full --output /dumps/hang.dmp
```

---

## 🪟 2. Windows & IIS Environments

### Option A: Sysinternals `procdump` (Recommended)
Microsoft Sysinternals ProcDump is the gold standard for conditional dump capture:

```powershell
# 1. Capture dump when CPU exceeds 90% for 10 seconds:
procdump.exe -ma -c 90 -s 10 -n 1 w3wp.exe C:\Dumps\high_cpu.dmp

# 2. Capture dump upon specific 1st-chance exception (e.g., OutOfMemoryException):
procdump.exe -ma -e 1 -f System.OutOfMemoryException w3wp.exe C:\Dumps\oom.dmp

# 3. Capture dump on unhandled crash:
procdump.exe -ma -e 1 w3wp.exe C:\Dumps\crash.dmp
```

### Option B: Windows Error Reporting (WER) Registry
Configure Windows to automatically write dumps on any application crash without third-party tools:
```powershell
New-Item -Path "HKLM:\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps\MyApp.exe" -Force
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps\MyApp.exe" -Name "DumpFolder" -Value "C:\Dumps"
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps\MyApp.exe" -Name "DumpType" -Value 2 # 2 = Full Dump
```

---

## 🔬 3. Analyzing the Dump with Sharphy

Once the dump is captured, simply hand the file path to your AI assistant.

### Prompt:
> *"Analyze this memory dump using Sharphy: `C:\Dumps\crash.dmp`. Find the crashing thread, unhandled exception details, and check for ThreadPool starvation."*

### What Sharphy Does:
1. `sharphy_analyze_dump` initialises Microsoft ClrMD in read-only mode.
2. Identifies the CLR version, target framework (.NET 8/9/10), and OS thread IDs.
3. Decodes the crashing exception object, HRESULT code, and managed call stack.
4. Traverses active ThreadPool workers to detect sync-over-async blockages.
5. Returns a structured, token-bounded report directly to your agent.
