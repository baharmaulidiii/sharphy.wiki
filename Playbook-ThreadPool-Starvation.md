# SRE Playbook: ThreadPool Starvation Triage (Sync-over-Async)

**ThreadPool Starvation** is the single most common reliability and latency killer in modern cloud-native ASP.NET Core microservices. This playbook explains how to diagnose, identify, and eliminate sync-over-async blockages using Sharphy.

---

## 💥 The Anti-Pattern: Sync-over-Async

In .NET, worker threads in the managed ThreadPool are meant to be returned quickly to the pool when waiting on asynchronous I/O operations (database queries, HTTP calls, message broker reads).

When developers synchronously wait on an asynchronous task:
```csharp
// ⚠️ DANGEROUS ANTI-PATTERNS:
var result = myAsyncClient.GetDataAsync().Result;
myAsyncClient.SaveDataAsync().Wait();
var config = GetRemoteConfigAsync().GetAwaiter().GetResult();
```

The calling thread is blocked synchronously (`Monitor.Wait` or `WaitHandle.WaitOne`), occupying a ThreadPool worker. Under high load, this causes a catastrophic cascade:
1. All available worker threads become blocked waiting for I/O tasks.
2. The asynchronous completions themselves need a ThreadPool thread to resume execution.
3. Because all threads are occupied, completions cannot execute $\to$ deadlocking the system.
4. Response times skyrocket from milliseconds to 30+ seconds (HTTP 504 / Gateway Timeout).

---

## 🔍 How Sharphy Detects ThreadPool Starvation

When running `sharphy_analyze_dump` on a memory dump, Sharphy inspects the CLR internal ThreadPool metrics and active stack frames:

```text
--- ThreadPool Health & Sync-over-Async Triage ---
ThreadPool Active Workers: 12 (Idle: 0, Retired: 0)
Min / Max Worker Threads: 12 / 32767
CPU Utilization: 4%
[⚠️ THREADPOOL STARVATION DETECTED] Identified 8 thread(s) blocked in synchronous waits:
  - Thread #4: Blocked on 'System.Threading.Monitor.Enter'
    Frame: HelperMethodFrame_1OBJ
  - Thread #5: Blocked on 'System.Threading.ManualResetEventSlim.Wait'
    Frame: System.Threading.Tasks.Task.Wait()
  - Thread #6: Blocked on 'System.Threading.WaitHandle.WaitOne'
    Frame: System.Threading.Tasks.Task.GetResultCore()
```

### Key Diagnostic Indicators:
1. **Low CPU with High Queue Depth:** If CPU utilization is low (< 10%) but incoming requests are timing out, threads are blocked waiting on locks, not doing CPU work.
2. **`HelperMethodFrame_1OBJ`:** A signature transition frame indicating the runtime entered a blocking wait.
3. **`Task.Wait` / `GetResultCore` on Stack:** Concrete proof of sync-over-async blocking on the stack trace.

---

## 🛠️ Remediation Strategy: Eliminating the Starvation

Once Sharphy points out the offending method and thread stack trace:

### Step 1: Make the Call Chain Fully Asynchronous
Refactor the call chain all the way up to the controller or handler:
```csharp
// ❌ WRONG (Blocks thread):
public IActionResult GetProfile()
{
    var user = _userService.GetUserAsync().GetAwaiter().GetResult();
    return Ok(user);
}

// ✅ CORRECT (Non-blocking async):
public async Task<IActionResult> GetProfileAsync()
{
    var user = await _userService.GetUserAsync();
    return Ok(user);
}
```

### Step 2: Temporary Emergency Mitigation (MinThreads Bump)
If deploying code changes takes time and you need an immediate production hotfix, increase the baseline ThreadPool worker allocation to prevent throttling while new threads spin up:

```csharp
// In Program.cs at application startup:
ThreadPool.SetMinThreads(workerThreads: 200, completionPortThreads: 200);
```

> **Warning:** Bumping `SetMinThreads` is an emergency band-aid to absorb traffic spikes, not a permanent cure for sync-over-async!
