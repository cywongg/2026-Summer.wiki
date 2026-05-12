<p><strong>Background knowledge you need:</strong></p>
<p>Python's memory model and garbage collection (reference counting + cyclic GC). The GIL — what it is, why it exists, when it matters, when it doesn't. The difference between multiprocessing, multithreading, and asyncio — when to use each. Python's data model (dunder methods, descriptors, metaclasses at a conceptual level). Generators and iterators (lazy evaluation, memory efficiency). Context managers and resource management. Decorators (including functools.wraps, decorator factories). Type hints and their role in large codebases. Python packaging and dependency management. Profiling and optimization (cProfile, line_profiler, memory_profiler).</p>
<h1>Python Deep Dive — Full Conceptual Breakdown</h1>
<h2>1. Memory Model &amp; Garbage Collection</h2>
<h3>How Python Manages Memory</h3>
<p>In Python, everything is an object — integers, strings, functions, classes, even <code>None</code>.</p>
<p>Every object lives on the heap (there's no stack allocation of objects like value types in C#). When you write <code>x = 42</code>, you're not putting 42 in a box called <code>x</code>. You're creating an integer object <code>42</code> on the heap and making <code>x</code> a reference (pointer) to it.</p>
<p>Every Python object has (at minimum): a reference count, a type pointer, and its value. You can verify this — <code>sys.getsizeof(42)</code> returns 28 bytes on a 64-bit system. A simple integer consumes 28 bytes because of this overhead.</p>
<p><strong>Reference Counting</strong> is Python's primary memory management mechanism. Every object has a counter tracking how many references point to it. When you do:</p>
<pre><code class="language-python">a = [1, 2, 3]    # list object created, refcount = 1
b = a             # refcount = 2
del a             # refcount = 1
del b             # refcount = 0 → immediately freed
</code></pre>
<p>The moment refcount hits zero, CPython deallocates the object immediately. This is deterministic — you know exactly when memory is freed. This is different from Java and C# where you have no guarantee when the GC will collect.</p>
<p><strong>The problem: reference cycles.</strong></p>
<pre><code class="language-python">class Node:
    def __init__(self):
        self.next = None

a = Node()
b = Node()
a.next = b    # a references b
b.next = a    # b references a
del a
del b
# Both objects now have refcount=1 (from each other), but are unreachable!
</code></pre>
<p>This is where Python's <strong>cyclic garbage collector</strong> comes in. It runs periodically and detects groups of objects that reference each other but are unreachable from the program root. It uses a generational scheme:</p>
<ul>
<li><strong>Generation 0</strong>: newly created objects. Collected most frequently.</li>
<li><strong>Generation 1</strong>: objects that survived one collection cycle.</li>
<li><strong>Generation 2</strong>: objects that survived multiple cycles. Collected least frequently.</li>
</ul>
<p>The rationale: most objects die young (temporary variables, intermediate calculations). By collecting gen0 frequently, you catch most garbage cheaply without scanning long-lived objects.</p>
<p>You can interact with this directly:</p>
<pre><code class="language-python">import gc
gc.get_count()          # (gen0_count, gen1_count, gen2_count)
gc.collect()            # force full collection
gc.disable()            # disable cyclic GC (reference counting still works)
gc.get_threshold()      # (700, 10, 10) — default thresholds
</code></pre>
<p>The thresholds mean: collect gen0 when 700 new allocations minus deallocations have occurred. Collect gen1 every 10 gen0 collections. Collect gen2 every 10 gen1 collections.</p>
<p><strong>Why this matters for trading systems:</strong> In a hot loop processing market data, you don't want GC pauses. If you create and discard many objects rapidly, gen0 collections fire frequently. Strategies: reuse objects (object pools), use <code>__slots__</code> to reduce per-object memory, use arrays/numpy instead of lists of objects, or temporarily disable GC during critical windows and manually trigger it during quiet periods.</p>
<h3>Java Parallel</h3>
<p>Java has no reference counting. It relies entirely on tracing garbage collection. The JVM offers multiple GC algorithms (G1, ZGC, Shenandoah). Java's GC is more sophisticated — concurrent, parallel, with pause-time targets — but less predictable. Java GC tuning is a complex discipline (heap sizing, young/old generation ratios, GC algorithm selection).</p>
<p>In Java, objects are also heap-allocated (except with escape analysis optimization in JIT). But Java has primitive types (<code>int</code>, <code>double</code>) that live on the stack and have no object overhead — this is why Java is more memory-efficient for numerical workloads.</p>
<pre><code class="language-java">// Java: primitive int on stack, no GC overhead
int x = 42;  // 4 bytes on stack

// Java: boxed Integer on heap, GC-managed
Integer y = 42;  // ~16 bytes on heap, GC involved
</code></pre>
<p>In Python, there's no equivalent of Java primitives. <code>x = 42</code> always creates a heap object (though CPython pre-allocates small integers -5 to 256 and reuses them — &quot;interning&quot;).</p>
<h3>C# Parallel</h3>
<p>C# has the most interesting comparison because it has <strong>both value types and reference types</strong>:</p>
<pre><code class="language-csharp">// C#: value type — lives on stack (or inline in containing object), no GC
int x = 42;
struct Point { public int X; public int Y; }  // value type

// C#: reference type — lives on heap, GC-managed
string s = &quot;hello&quot;;
class Node { public Node Next; }  // reference type
</code></pre>
<p>C#'s GC is also generational (Gen0, Gen1, Gen2) like Python's cyclic GC, and for similar reasons. But C#'s GC is a tracing collector (not reference counting). C# also has <code>Span&lt;T&gt;</code>, <code>stackalloc</code>, and <code>ref struct</code> for performance-critical code that avoids heap allocation entirely — Python has no equivalent.</p>
<h3>Key takeaway for interviews</h3>
<p>When asked &quot;how does Python manage memory,&quot; explain: &quot;Primary mechanism is reference counting — immediate deallocation when refcount hits zero, which is deterministic and low-latency. Secondary mechanism is the cyclic garbage collector for handling reference cycles, using generational collection. Unlike Java/C#, where you rely entirely on tracing GC and can have unpredictable pause times, Python's reference counting means most memory is freed immediately. The trade-off is that reference counting adds overhead to every assignment operation and can't handle cycles alone.&quot;</p>
<hr>
<h2>2. The Global Interpreter Lock (GIL)</h2>
<h3>What it is</h3>
<p>The GIL is a mutex (mutual exclusion lock) in CPython that protects access to Python objects. Only one thread at a time can execute Python bytecode. This means that even if you have 16 CPU cores and 16 threads, only one thread executes Python code at any instant.</p>
<p>Why does it exist? CPython's memory management (reference counting) is not thread-safe. If two threads simultaneously increment and decrement a reference count, you get race conditions — objects freed too early or never freed. The GIL is the simple solution: serialize all Python execution.</p>
<h3>When it matters</h3>
<p><strong>CPU-bound work:</strong></p>
<pre><code class="language-python">import threading

def count():
    x = 0
    for i in range(10_000_000):
        x += 1

# Single-threaded: ~0.7 seconds
count()

# Two threads: ~1.4 seconds (SLOWER than single-threaded!)
t1 = threading.Thread(target=count)
t2 = threading.Thread(target=count)
t1.start(); t2.start()
t1.join(); t2.join()
</code></pre>
<p>Two threads doing CPU work take longer because of GIL contention (threads fight over the lock, and there's context-switching overhead).</p>
<h3>When it doesn't matter</h3>
<p><strong>I/O-bound work:</strong> When a thread performs I/O (network request, file read, database query), it releases the GIL while waiting. Other threads can execute during this time.</p>
<pre><code class="language-python">import threading
import requests

def fetch(url):
    return requests.get(url)  # GIL released during network wait

# 10 threads making HTTP requests: truly concurrent I/O
threads = [threading.Thread(target=fetch, args=(url,)) for url in urls]
# This IS faster than sequential because threads release GIL during I/O
</code></pre>
<p><strong>C extensions:</strong> NumPy, pandas, and other C extensions release the GIL when doing computation in C. This is why NumPy matrix multiplication fully utilizes all cores despite the GIL.</p>
<pre><code class="language-python">import numpy as np
# This uses all cores — NumPy releases the GIL during C computation
result = np.dot(large_matrix_a, large_matrix_b)
</code></pre>
<h3>How to achieve true parallelism</h3>
<p><strong>Option 1: multiprocessing</strong> — separate processes, each with its own Python interpreter and GIL:</p>
<pre><code class="language-python">from multiprocessing import Pool

def cpu_intensive(n):
    return sum(i*i for i in range(n))

with Pool(4) as pool:  # 4 worker processes
    results = pool.map(cpu_intensive, [10_000_000] * 4)
# Each process has its own GIL — true parallelism
</code></pre>
<p>Cost: inter-process communication overhead (data must be serialized/pickled to pass between processes), higher memory usage (each process has its own memory space).</p>
<p><strong>Option 2: asyncio</strong> — for I/O-bound concurrency without threads:</p>
<pre><code class="language-python">import asyncio
import aiohttp

async def fetch(session, url):
    async with session.get(url) as response:
        return await response.text()

async def main():
    async with aiohttp.ClientSession() as session:
        tasks = [fetch(session, url) for url in urls]
        results = await asyncio.gather(*tasks)
# Single thread, cooperative multitasking — no GIL issues because there's only one thread
</code></pre>
<p><strong>Option 3: C extensions that release the GIL</strong> — for numerical work, use NumPy/Cython/C libraries.</p>
<p><strong>Option 4: subinterpreters</strong> (Python 3.12+) — experimental feature allowing multiple interpreters in one process, each with its own GIL.</p>
<h3>Java/C# Parallel</h3>
<p>Neither Java nor C# have a GIL. Their garbage collectors are designed to be thread-safe without requiring a global lock. This means:</p>
<pre><code class="language-java">// Java: true multithreading, both threads run simultaneously on different cores
ExecutorService executor = Executors.newFixedThreadPool(4);
executor.submit(() -&gt; cpuIntensiveWork());  // runs on core 1
executor.submit(() -&gt; cpuIntensiveWork());  // runs on core 2 simultaneously
</code></pre>
<pre><code class="language-csharp">// C#: true multithreading
Parallel.For(0, 1000000, i =&gt; {
    // Truly parallel across all cores
    ComputeIntensive(i);
});
</code></pre>
<p>In Java/C#, you handle thread safety yourself (synchronized blocks, locks, concurrent collections, volatile fields). The trade-off: more power but more responsibility — data races, deadlocks, and memory visibility issues are your problem.</p>
<p>In Python, the GIL makes single-threaded code simpler (no need to worry about data races on Python objects) but limits CPU parallelism to multiprocessing (which is heavier-weight).</p>
<h3>Key takeaway for interviews</h3>
<p>&quot;The GIL means Python threading doesn't help for CPU-bound parallelism, but it's fine for I/O-bound concurrency. For CPU parallelism, I use multiprocessing or offload to C extensions. Coming from Java/C# where I had true multithreading, the main difference is that Python forces you to think about process-level parallelism for CPU work. In a trading system context, this means I'd use asyncio for handling many concurrent network connections (market data feeds, API calls) and multiprocessing or NumPy for computational work.&quot;</p>
<hr>
<h2>3. Threading vs. Multiprocessing vs. Asyncio</h2>
<h3>Threading</h3>
<pre><code class="language-python">import threading
import time

def worker(name, duration):
    print(f&quot;{name} starting&quot;)
    time.sleep(duration)  # simulates I/O — GIL released
    print(f&quot;{name} done&quot;)

threads = [
    threading.Thread(target=worker, args=(f&quot;Thread-{i}&quot;, 2))
    for i in range(5)
]
for t in threads:
    t.start()
for t in threads:
    t.join()
# All 5 complete in ~2 seconds (concurrent I/O)
</code></pre>
<p><strong>When to use:</strong> I/O-bound tasks with moderate concurrency (tens to hundreds of concurrent operations). Reading from databases, calling APIs, processing messages from a queue where each message requires some network call.</p>
<p><strong>Thread safety in Python:</strong> Even with the GIL, you still need locks for compound operations:</p>
<pre><code class="language-python">import threading

counter = 0
lock = threading.Lock()

def increment():
    global counter
    for _ in range(1_000_000):
        with lock:
            counter += 1  # counter += 1 is NOT atomic (it's LOAD, ADD, STORE)
</code></pre>
<p>The GIL can release between any two bytecode instructions. <code>counter += 1</code> compiles to multiple bytecodes (LOAD_GLOBAL, LOAD_CONST, BINARY_ADD, STORE_GLOBAL), so another thread can interleave.</p>
<p><strong>Java parallel:</strong> <code>java.util.concurrent.ExecutorService</code>, <code>CompletableFuture</code>, thread pools. Java threads are true OS threads with true parallelism. Java's <code>synchronized</code> keyword and <code>java.util.concurrent</code> package provide rich threading primitives.</p>
<p><strong>C# parallel:</strong> <code>Task</code>, <code>ThreadPool</code>, <code>Parallel.For</code>. C#'s <code>async/await</code> looks like Python's but runs on actual thread pool threads (truly parallel). <code>lock</code> keyword equivalent to Python's <code>threading.Lock()</code>.</p>
<h3>Multiprocessing</h3>
<pre><code class="language-python">from multiprocessing import Pool, Queue, Process
import os

def compute(n):
    &quot;&quot;&quot;CPU-intensive work — each process gets its own GIL&quot;&quot;&quot;
    print(f&quot;Process {os.getpid()} computing&quot;)
    return sum(x ** 2 for x in range(n))

# Pool-based (simplest for map-style parallelism)
with Pool(processes=4) as pool:
    results = pool.map(compute, [5_000_000, 5_000_000, 5_000_000, 5_000_000])

# Process-based (for more complex scenarios with shared state)
queue = Queue()
def worker(q, data):
    result = compute(data)
    q.put(result)

processes = [Process(target=worker, args=(queue, 5_000_000)) for _ in range(4)]
for p in processes:
    p.start()
results = [queue.get() for _ in range(4)]
for p in processes:
    p.join()
</code></pre>
<p><strong>Key considerations:</strong></p>
<ul>
<li>Data must be <strong>serialized</strong> (pickled) to pass between processes. Large objects are expensive to transfer. This is unlike Java/C# where threads share heap memory directly.</li>
<li>Each process has its own memory space — changes in one process don't affect another (no shared state by default).</li>
<li>For shared state: use <code>multiprocessing.Value</code>, <code>multiprocessing.Array</code>, or <code>multiprocessing.Manager</code> — these use shared memory or socket-based proxies.</li>
<li>Higher overhead than threading (process creation is expensive). Use process pools to amortize creation cost.</li>
</ul>
<p><strong>When to use:</strong> CPU-bound parallelism. Data processing, mathematical computation, backtesting multiple trading strategies simultaneously.</p>
<p><strong>Java parallel:</strong> There's no direct equivalent because Java doesn't need it — Java threads already provide CPU parallelism. The closest Java concept is using separate JVM processes (unusual) or <code>ProcessBuilder</code> for launching subprocesses.</p>
<p><strong>C# parallel:</strong> Same — <code>Parallel.For</code>, <code>Task.Run</code>, and PLINQ provide true CPU parallelism without needing separate processes.</p>
<h3>Asyncio</h3>
<p>This is the most conceptually different paradigm if you're coming from Java/C#.</p>
<pre><code class="language-python">import asyncio

async def fetch_market_data(symbol: str) -&gt; dict:
    &quot;&quot;&quot;Simulates fetching market data — non-blocking I/O&quot;&quot;&quot;
    print(f&quot;Fetching {symbol}...&quot;)
    await asyncio.sleep(0.1)  # simulates network I/O
    return {&quot;symbol&quot;: symbol, &quot;price&quot;: 100.0}

async def process_symbols(symbols: list[str]):
    &quot;&quot;&quot;Fetch all symbols concurrently&quot;&quot;&quot;
    tasks = [fetch_market_data(s) for s in symbols]
    results = await asyncio.gather(*tasks)  # all run concurrently
    return results

# Entry point
async def main():
    symbols = [&quot;AAPL&quot;, &quot;GOOGL&quot;, &quot;MSFT&quot;, &quot;AMZN&quot;, &quot;TSLA&quot;]
    results = await process_symbols(symbols)
    # 5 fetches complete in ~0.1s total (not 0.5s)

asyncio.run(main())
</code></pre>
<p><strong>How asyncio works under the hood:</strong></p>
<p>There's a single thread running an <strong>event loop</strong>. The event loop maintains a queue of coroutines (tasks). When a coroutine hits an <code>await</code>, it suspends itself and returns control to the event loop. The event loop then runs another ready coroutine. When the awaited I/O completes, the event loop resumes the original coroutine.</p>
<p>This is <strong>cooperative multitasking</strong> — coroutines voluntarily yield control at <code>await</code> points. If a coroutine does CPU-intensive work without awaiting, it blocks the entire event loop:</p>
<pre><code class="language-python">async def bad_coroutine():
    # This blocks the ENTIRE event loop — no other coroutine can run
    result = sum(x**2 for x in range(10_000_000))  # CPU-bound, no await
    return result

async def good_coroutine():
    # Offload CPU work to a thread pool to avoid blocking the loop
    loop = asyncio.get_event_loop()
    result = await loop.run_in_executor(None, cpu_intensive_function)
    return result
</code></pre>
<p><strong>Key asyncio concepts:</strong></p>
<pre><code class="language-python"># Coroutine: defined with async def, must be awaited
async def my_coroutine():
    await something()

# Task: a scheduled coroutine (wraps coroutine for concurrent execution)
task = asyncio.create_task(my_coroutine())

# gather: run multiple coroutines concurrently, collect all results
results = await asyncio.gather(coro1(), coro2(), coro3())

# wait: more control — wait for first completion, timeout, etc.
done, pending = await asyncio.wait(tasks, timeout=5.0)

# Queue: async-safe queue for producer/consumer patterns
queue = asyncio.Queue(maxsize=100)
await queue.put(item)
item = await queue.get()

# Semaphore: limit concurrency
sem = asyncio.Semaphore(10)  # max 10 concurrent
async def limited_fetch(url):
    async with sem:
        return await fetch(url)
</code></pre>
<p><strong>When to use:</strong> High-concurrency I/O-bound systems — managing thousands of connections, WebSocket servers, event-driven architectures, handling market data feeds from multiple sources simultaneously.</p>
<p><strong>Java parallel:</strong> Java's <code>CompletableFuture</code> is somewhat similar conceptually but runs on a thread pool (true parallelism). Java's Project Loom (virtual threads, introduced in Java 21) is the closest equivalent to asyncio — lightweight threads that suspend on I/O without blocking OS threads. Java's older <code>NIO</code> with <code>Selector</code> is the lower-level equivalent of asyncio's event loop.</p>
<pre><code class="language-java">// Java CompletableFuture (somewhat similar)
CompletableFuture&lt;String&gt; future1 = CompletableFuture.supplyAsync(() -&gt; fetchData(&quot;AAPL&quot;));
CompletableFuture&lt;String&gt; future2 = CompletableFuture.supplyAsync(() -&gt; fetchData(&quot;GOOGL&quot;));
CompletableFuture.allOf(future1, future2).join();  // like asyncio.gather

// Java 21 Virtual Threads (closest to asyncio philosophy)
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -&gt; fetchData(&quot;AAPL&quot;));  // lightweight, suspends on I/O
}
</code></pre>
<p><strong>C# parallel:</strong> C#'s <code>async/await</code> is the most similar syntactically, but with a crucial difference — C#'s <code>await</code> can resume on any thread pool thread (true parallelism), while Python's <code>await</code> always resumes on the same event loop thread. C#'s <code>Task.WhenAll</code> is equivalent to <code>asyncio.gather</code>.</p>
<pre><code class="language-csharp">// C# — almost identical syntax but runs on thread pool
async Task&lt;MarketData&gt; FetchMarketDataAsync(string symbol) {
    var response = await httpClient.GetAsync($&quot;/api/{symbol}&quot;);
    return await response.Content.ReadAsAsync&lt;MarketData&gt;();
}

// Concurrent execution
var tasks = symbols.Select(s =&gt; FetchMarketDataAsync(s));
var results = await Task.WhenAll(tasks);  // like asyncio.gather
</code></pre>
<h3>Decision Matrix</h3>

Scenario | Use | Why
-- | -- | --
10 concurrent HTTP calls | asyncio or threading | I/O-bound, moderate concurrency
10,000 concurrent WebSocket connections | asyncio | Threading can't scale to 10K threads
Processing 1M market data records | multiprocessing | CPU-bound, need true parallelism
Watching 5 files for changes | threading | Simple I/O, low concurrency, easiest to implement
Building a market data gateway | asyncio | Many concurrent connections, event-driven
Backtesting 100 strategies | multiprocessing | CPU-bound independent tasks


<hr>
<h2>4. Python's Data Model (Dunder Methods)</h2>
<h3>The concept</h3>
<p>Python's &quot;data model&quot; is the set of special methods (double-underscore or &quot;dunder&quot; methods) that let you hook into the language's behavior. When you write <code>len(obj)</code>, Python calls <code>obj.__len__()</code>. When you write <code>obj[key]</code>, Python calls <code>obj.__getitem__(key)</code>. This is how Python achieves &quot;everything is an object&quot; while still having clean syntax.</p>
<p>This is Python's equivalent of Java interfaces and C# operator overloading, but far more pervasive.</p>
<h3>Key dunder methods by category</h3>
<p><strong>Object lifecycle:</strong></p>
<pre><code class="language-python">class Trade:
    def __init__(self, symbol: str, quantity: int, price: float):
        &quot;&quot;&quot;Called after object creation to initialize it&quot;&quot;&quot;
        self.symbol = symbol
        self.quantity = quantity
        self.price = price

    def __new__(cls, *args, **kwargs):
        &quot;&quot;&quot;Called to CREATE the object (before __init__). Rarely overridden.
        Use case: singletons, caching, immutable objects.&quot;&quot;&quot;
        instance = super().__new__(cls)
        return instance

    def __del__(self):
        &quot;&quot;&quot;Called when object is about to be garbage collected.
        NOT a reliable destructor — use context managers instead.&quot;&quot;&quot;
        pass

    def __repr__(self):
        &quot;&quot;&quot;Unambiguous string representation (for developers/debugging).
        Should ideally be valid Python that recreates the object.&quot;&quot;&quot;
        return f&quot;Trade('{self.symbol}', {self.quantity}, {self.price})&quot;

    def __str__(self):
        &quot;&quot;&quot;Human-readable string representation (for users/display).&quot;&quot;&quot;
        return f&quot;{self.quantity} {self.symbol} @ {self.price}&quot;
</code></pre>
<p><strong>Java/C# parallel:</strong> <code>__init__</code> is like a Java/C# constructor. <code>__repr__</code> is like Java's <code>toString()</code> or C#'s <code>ToString()</code>. Java has no equivalent of <code>__new__</code> — object creation and initialization are a single step (constructor). C# has static factory methods as a pattern but no language-level equivalent.</p>
<p><strong>Comparison and hashing:</strong></p>
<pre><code class="language-python">class Trade:
    def __eq__(self, other):
        &quot;&quot;&quot;Equality comparison: trade1 == trade2&quot;&quot;&quot;
        if not isinstance(other, Trade):
            return NotImplemented
        return (self.symbol == other.symbol and
                self.quantity == other.quantity and
                self.price == other.price)

    def __hash__(self):
        &quot;&quot;&quot;Must be consistent with __eq__.
        Objects that compare equal must have the same hash.
        If you define __eq__, you MUST define __hash__ (or set it to None).&quot;&quot;&quot;
        return hash((self.symbol, self.quantity, self.price))

    def __lt__(self, other):
        &quot;&quot;&quot;Less than: trade1 &lt; trade2. Enables sorting.&quot;&quot;&quot;
        return self.price &lt; other.price

    # __le__, __gt__, __ge__ can be auto-generated with @functools.total_ordering
</code></pre>
<p><strong>Java parallel:</strong> <code>equals()</code> and <code>hashCode()</code> — same contract (equal objects must have same hashCode). <code>Comparable&lt;T&gt;.compareTo()</code> for ordering. Java enforces the equals/hashCode contract at the language convention level.</p>
<p><strong>C# parallel:</strong> <code>Equals()</code>, <code>GetHashCode()</code>, <code>IComparable&lt;T&gt;</code>, and operator overloading (<code>operator ==</code>, <code>operator &lt;</code>). C# lets you overload operators directly with explicit syntax.</p>
<p><strong>Container emulation (making your object behave like a list/dict):</strong></p>
<pre><code class="language-python">class OrderBook:
    def __init__(self):
        self._orders = {}

    def __getitem__(self, key):
        &quot;&quot;&quot;Enables: book['AAPL'] or book[0]&quot;&quot;&quot;
        return self._orders[key]

    def __setitem__(self, key, value):
        &quot;&quot;&quot;Enables: book['AAPL'] = order&quot;&quot;&quot;
        self._orders[key] = value

    def __delitem__(self, key):
        &quot;&quot;&quot;Enables: del book['AAPL']&quot;&quot;&quot;
        del self._orders[key]

    def __contains__(self, key):
        &quot;&quot;&quot;Enables: 'AAPL' in book&quot;&quot;&quot;
        return key in self._orders

    def __len__(self):
        &quot;&quot;&quot;Enables: len(book)&quot;&quot;&quot;
        return len(self._orders)

    def __iter__(self):
        &quot;&quot;&quot;Enables: for order in book:&quot;&quot;&quot;
        return iter(self._orders)
</code></pre>
<p><strong>Java parallel:</strong> Implement interfaces like <code>List&lt;E&gt;</code>, <code>Map&lt;K,V&gt;</code>, <code>Iterable&lt;T&gt;</code>. In Java, you implement <code>get()</code>, <code>put()</code>, <code>size()</code>, <code>iterator()</code> methods. The key difference: Java uses named interfaces (explicit contract), Python uses duck typing (if it has <code>__getitem__</code>, it's subscriptable).</p>
<p><strong>C# parallel:</strong> Implement <code>IEnumerable&lt;T&gt;</code>, <code>ICollection&lt;T&gt;</code>, or use indexers (<code>this[int index]</code>). C# indexers are the direct equivalent of <code>__getitem__</code>/<code>__setitem__</code>.</p>
<p><strong>Callable objects:</strong></p>
<pre><code class="language-python">class RetryPolicy:
    def __init__(self, max_retries: int, backoff: float):
        self.max_retries = max_retries
        self.backoff = backoff

    def __call__(self, func):
        &quot;&quot;&quot;Makes the instance callable: policy(some_function)
        This is how class-based decorators work.&quot;&quot;&quot;
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(self.max_retries):
                try:
                    return func(*args, **kwargs)
                except Exception:
                    time.sleep(self.backoff * 2**attempt)
            return func(*args, **kwargs)  # final attempt
        return wrapper

# Usage:
@RetryPolicy(max_retries=3, backoff=0.1)
def fetch_data():
    ...
</code></pre>
<p><strong>Java parallel:</strong> No direct equivalent. Java uses functional interfaces (<code>Callable&lt;T&gt;</code>, <code>Runnable</code>, <code>Function&lt;T,R&gt;</code>) and lambdas, but objects aren't &quot;callable&quot; in the same sense. The closest is a class implementing <code>Function&lt;T,R&gt;</code> with an <code>apply()</code> method.</p>
<p><strong>C# parallel:</strong> Delegates and the <code>Func&lt;&gt;</code> type. Also, overloading the <code>()</code> operator isn't possible in C#, but you can use <code>Invoke()</code> or delegate syntax.</p>
<p><strong>Attribute access control:</strong></p>
<pre><code class="language-python">class LazyConfig:
    def __getattr__(self, name):
        &quot;&quot;&quot;Called when normal attribute lookup fails.
        NOT called if attribute exists in __dict__ or class.&quot;&quot;&quot;
        # Could load from config file, database, etc.
        raise AttributeError(f&quot;No config value: {name}&quot;)

    def __setattr__(self, name, value):
        &quot;&quot;&quot;Called on EVERY attribute assignment.&quot;&quot;&quot;
        # Could validate, log, or intercept
        super().__setattr__(name, value)

    def __getattribute__(self, name):
        &quot;&quot;&quot;Called on EVERY attribute access (even successful ones).
        Be careful — infinite recursion is easy here.&quot;&quot;&quot;
        # Logging, access control, etc.
        return super().__getattribute__(name)
</code></pre>
<p><strong>Java parallel:</strong> No direct equivalent for intercepting attribute access. Java uses getter/setter methods by convention. For dynamic behavior, use <code>java.lang.reflect.Proxy</code> or bytecode manipulation (Lombok, AOP).</p>
<p><strong>C# parallel:</strong> Properties with <code>get</code>/<code>set</code> accessors. For dynamic behavior, <code>DynamicObject</code> with <code>TryGetMember</code>/<code>TrySetMember</code> is the closest equivalent to <code>__getattr__</code>/<code>__setattr__</code>.</p>
<hr>
<h2>5. Generators and Iterators</h2>
<h3>The Iterator Protocol</h3>
<p>In Python, iteration is based on two methods: <code>__iter__()</code> (returns the iterator object) and <code>__next__()</code> (returns the next value, raises <code>StopIteration</code> when exhausted).</p>
<pre><code class="language-python">class MarketDataStream:
    &quot;&quot;&quot;Manual iterator — the verbose way&quot;&quot;&quot;
    def __init__(self, symbols: list[str]):
        self.symbols = symbols
        self.index = 0

    def __iter__(self):
        return self

    def __next__(self):
        if self.index &gt;= len(self.symbols):
            raise StopIteration
        symbol = self.symbols[self.index]
        self.index += 1
        return symbol

# Usage
for symbol in MarketDataStream([&quot;AAPL&quot;, &quot;GOOGL&quot;, &quot;MSFT&quot;]):
    print(symbol)
</code></pre>
<p><strong>Java parallel:</strong> <code>Iterator&lt;E&gt;</code> interface with <code>hasNext()</code> and <code>next()</code> methods. <code>Iterable&lt;E&gt;</code> interface with <code>iterator()</code>method (enables for-each loop). Very similar concept but Java requires explicit <code>hasNext()</code> check rather than exception-based termination.</p>
<p><strong>C# parallel:</strong> <code>IEnumerator&lt;T&gt;</code> with <code>MoveNext()</code> and <code>Current</code>. <code>IEnumerable&lt;T&gt;</code> with <code>GetEnumerator()</code>. The <code>foreach</code>loop uses these under the hood. C#'s <code>yield return</code> (discussed below) is directly inspired by the same concept as Python generators.</p>
<h3>Generators — the elegant way</h3>
<p>A generator function uses <code>yield</code> instead of <code>return</code>. When called, it returns a generator object (an iterator) without executing the body. The body executes lazily — one <code>yield</code> at a time.</p>
<pre><code class="language-python">def market_data_stream(symbols: list[str]):
    &quot;&quot;&quot;Generator function — much simpler than manual iterator&quot;&quot;&quot;
    for symbol in symbols:
        yield symbol

# Same usage:
for symbol in market_data_stream([&quot;AAPL&quot;, &quot;GOOGL&quot;, &quot;MSFT&quot;]):
    print(symbol)
</code></pre>
<p><strong>Why generators matter for large data:</strong></p>
<pre><code class="language-python"># BAD: loads entire file into memory
def read_all_trades(filename):
    with open(filename) as f:
        return [parse_trade(line) for line in f]  # 10GB file → 10GB+ in memory

# GOOD: processes one line at a time
def read_trades(filename):
    with open(filename) as f:
        for line in f:
            yield parse_trade(line)  # only one trade in memory at a time

# Process 10 million trades in constant memory:
for trade in read_trades(&quot;trades.csv&quot;):
    process(trade)
</code></pre>
<p><strong>Pipeline composition — the real power:</strong></p>
<pre><code class="language-python">def read_lines(filename):
    &quot;&quot;&quot;Stage 1: read raw lines&quot;&quot;&quot;
    with open(filename) as f:
        for line in f:
            yield line.strip()

def parse_trades(lines):
    &quot;&quot;&quot;Stage 2: parse into Trade objects&quot;&quot;&quot;
    for line in lines:
        yield Trade.from_csv(line)

def filter_large(trades, threshold=10000):
    &quot;&quot;&quot;Stage 3: filter&quot;&quot;&quot;
    for trade in trades:
        if trade.quantity &gt; threshold:
            yield trade

def calculate_notional(trades):
    &quot;&quot;&quot;Stage 4: transform&quot;&quot;&quot;
    for trade in trades:
        yield trade.quantity * trade.price

# Compose pipeline — nothing executes until we iterate!
pipeline = calculate_notional(
    filter_large(
        parse_trades(
            read_lines(&quot;trades.csv&quot;)
        )
    )
)

# Only now does execution begin, one item at a time through the entire pipeline:
total = sum(pipeline)  # constant memory regardless of file size
</code></pre>
<p><strong>Generator expressions (inline generators):</strong></p>
<pre><code class="language-python"># List comprehension: creates full list in memory
squares = [x**2 for x in range(10_000_000)]  # ~80MB

# Generator expression: lazy, constant memory
squares = (x**2 for x in range(10_000_000))  # ~100 bytes!
total = sum(squares)  # items generated one at a time
</code></pre>
<p><strong><code>yield from</code> — delegating to sub-generators:</strong></p>
<pre><code class="language-python">def read_multiple_files(filenames):
    for filename in filenames:
        yield from read_trades(filename)  # delegates to each sub-generator

# Equivalent to:
def read_multiple_files(filenames):
    for filename in filenames:
        for trade in read_trades(filename):
            yield trade
</code></pre>
<p><strong>Generators as coroutines (advanced — <code>send()</code> and bidirectional communication):</strong></p>
<pre><code class="language-python">def running_average():
    &quot;&quot;&quot;Generator that maintains state and accepts input&quot;&quot;&quot;
    total = 0.0
    count = 0
    average = None
    while True:
        value = yield average  # yield current average, receive new value
        total += value
        count += 1
        average = total / count

# Usage:
avg = running_average()
next(avg)  # prime the generator (advance to first yield)
print(avg.send(10))   # 10.0
print(avg.send(20))   # 15.0
print(avg.send(30))   # 20.0
</code></pre>
<p>This bidirectional communication is the foundation of Python's asyncio (coroutines are generators under the hood).</p>
<p><strong>Java parallel:</strong> Java's <code>Stream&lt;T&gt;</code> API is conceptually similar (lazy, pipeline-based, operates on one element at a time):</p>
<pre><code class="language-java">// Java Streams — similar lazy pipeline concept
Files.lines(Path.of(&quot;trades.csv&quot;))  // lazy line reading
    .map(Trade::fromCsv)            // lazy parsing
    .filter(t -&gt; t.getQuantity() &gt; 10000)  // lazy filtering
    .mapToDouble(t -&gt; t.getQuantity() * t.getPrice())
    .sum();
</code></pre>
<p>But Java Streams are single-use (can't iterate twice) and don't support bidirectional communication. Java has no <code>yield</code>keyword.</p>
<p><strong>C# parallel:</strong> C#'s <code>yield return</code> is the direct equivalent:</p>
<pre><code class="language-csharp">// C# — almost identical concept
IEnumerable&lt;Trade&gt; ReadTrades(string filename) {
    foreach (var line in File.ReadLines(filename)) {
        yield return Trade.FromCsv(line);  // lazy, one at a time
    }
}

// LINQ provides the pipeline composition:
var total = ReadTrades(&quot;trades.csv&quot;)
    .Where(t =&gt; t.Quantity &gt; 10000)
    .Sum(t =&gt; t.Quantity * t.Price);
</code></pre>
<p>C#'s <code>yield return</code> + LINQ is the most equivalent system to Python generators + pipeline composition.</p>
<hr>
<h2>6. Context Managers</h2>
<h3>The concept</h3>
<p>Context managers manage resource lifecycle — setup and teardown — guaranteeing cleanup even if exceptions occur. The <code>with</code> statement calls <code>__enter__()</code> on entry and <code>__exit__()</code> on exit (including exception exit).</p>
<pre><code class="language-python"># Basic usage — file handling
with open(&quot;trades.csv&quot;) as f:
    data = f.read()
# f.close() is GUARANTEED to be called, even if exception occurs in the block
</code></pre>
<h3>Implementing context managers</h3>
<p><strong>Class-based (full control):</strong></p>
<pre><code class="language-python">class DatabaseConnection:
    def __init__(self, connection_string: str):
        self.connection_string = connection_string
        self.conn = None

    def __enter__(self):
        &quot;&quot;&quot;Setup: acquire resource&quot;&quot;&quot;
        self.conn = db.connect(self.connection_string)
        return self.conn  # this is what 'as' binds to

    def __exit__(self, exc_type, exc_val, exc_tb):
        &quot;&quot;&quot;Teardown: release resource

        Args:
            exc_type: exception class (None if no exception)
            exc_val: exception instance
            exc_tb: traceback

        Returns:
            True to suppress the exception, False/None to propagate it
        &quot;&quot;&quot;
        if self.conn:
            if exc_type is not None:
                self.conn.rollback()  # rollback on error
            else:
                self.conn.commit()    # commit on success
            self.conn.close()
        return False  # don't suppress exceptions

# Usage:
with DatabaseConnection(&quot;postgresql://...&quot;) as conn:
    conn.execute(&quot;INSERT INTO trades ...&quot;)
    # If exception: rollback + close
    # If success: commit + close
</code></pre>
<p><strong>Generator-based (simpler for most cases):</strong></p>
<pre><code class="language-python">from contextlib import contextmanager

@contextmanager
def timer(operation_name: str):
    &quot;&quot;&quot;Measure execution time&quot;&quot;&quot;
    start = time.perf_counter()
    yield  # code inside 'with' block executes here
    elapsed = time.perf_counter() - start
    print(f&quot;{operation_name}: {elapsed:.3f}s&quot;)

# Usage:
with timer(&quot;market data processing&quot;):
    process_market_data()

@contextmanager
def temporary_directory():
    &quot;&quot;&quot;Create temp dir, ensure cleanup&quot;&quot;&quot;
    dirpath = tempfile.mkdtemp()
    try:
        yield dirpath  # provide the path to the with block
    finally:
        shutil.rmtree(dirpath)  # cleanup even if exception

with temporary_directory() as tmpdir:
    # work with tmpdir...
    pass  # tmpdir is deleted after this block
</code></pre>
<p><strong>Real-world patterns in trading systems:</strong></p>
<pre><code class="language-python">@contextmanager
def market_data_subscription(symbols: list[str]):
    &quot;&quot;&quot;Subscribe to market data, ensure unsubscription&quot;&quot;&quot;
    subscription = market_data_client.subscribe(symbols)
    try:
        yield subscription
    finally:
        subscription.unsubscribe()
        subscription.close()

@contextmanager
def trading_session():
    &quot;&quot;&quot;Manage trading session lifecycle&quot;&quot;&quot;
    session = TradingSession()
    session.connect()
    session.login()
    try:
        yield session
    finally:
        session.cancel_all_open_orders()
        session.logout()
        session.disconnect()

@contextmanager
def suppress_gc():
    &quot;&quot;&quot;Disable GC during critical section (market data processing hot path)&quot;&quot;&quot;
    gc.disable()
    try:
        yield
    finally:
        gc.enable()
        gc.collect()
</code></pre>
<p><strong>Nested and combined context managers:</strong></p>
<pre><code class="language-python"># Multiple contexts:
with open(&quot;input.csv&quot;) as infile, open(&quot;output.csv&quot;, &quot;w&quot;) as outfile:
    for line in infile:
        outfile.write(process(line))

# contextlib.ExitStack for dynamic number of context managers:
from contextlib import ExitStack

with ExitStack() as stack:
    files = [stack.enter_context(open(f)) for f in filenames]
    # all files guaranteed to close when block exits
</code></pre>
<p><strong>Java parallel:</strong> Java's try-with-resources is the equivalent:</p>
<pre><code class="language-java">// Java — AutoCloseable interface + try-with-resources
try (Connection conn = dataSource.getConnection();
     PreparedStatement stmt = conn.prepareStatement(sql)) {
    stmt.executeUpdate();
}
// conn and stmt are closed automatically
</code></pre>
<p>Java's <code>AutoCloseable</code> interface has a single <code>close()</code> method — simpler than Python's <code>__enter__</code>/<code>__exit__</code> but less flexible (no exception information, no ability to suppress exceptions, no separate enter/exit logic).</p>
<p><strong>C# parallel:</strong> C#'s <code>IDisposable</code> + <code>using</code> statement:</p>
<pre><code class="language-csharp">// C# — IDisposable + using
using (var conn = new SqlConnection(connectionString)) {
    conn.Open();
    // use connection
}
// conn.Dispose() called automatically

// C# 8.0 using declaration (scoped to containing block):
using var conn = new SqlConnection(connectionString);
// disposed at end of enclosing scope
</code></pre>
<p>Like Java, C#'s <code>IDisposable.Dispose()</code> is simpler — just cleanup, no enter logic, no exception handling control. Python's context managers are more powerful: you get setup + teardown + exception information + ability to suppress exceptions.</p>
<hr>
<h2>7. Decorators</h2>
<h3>The concept</h3>
<p>A decorator is a function that takes a function and returns a modified function. It's Python's way of implementing cross-cutting concerns (logging, timing, retry logic, authentication, caching) without modifying the original function.</p>
<pre><code class="language-python"># The @ syntax is just syntactic sugar:
@decorator
def function():
    pass

# Is exactly equivalent to:
def function():
    pass
function = decorator(function)
</code></pre>
<h3>Building decorators from scratch</h3>
<p><strong>Simple decorator (no arguments):</strong></p>
<pre><code class="language-python">import functools
import time

def timing(func):
    &quot;&quot;&quot;Measure and log execution time&quot;&quot;&quot;
    @functools.wraps(func)  # preserves original function's name, docstring, etc.
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f&quot;{func.__name__} took {elapsed:.4f}s&quot;)
        return result
    return wrapper

@timing
def process_trades(trades):
    &quot;&quot;&quot;Process a list of trades&quot;&quot;&quot;
    # ... processing logic ...
    return results

# process_trades is now actually the 'wrapper' function
# but functools.wraps makes it look like the original (name, docstring)
</code></pre>
<p><strong>Why <code>functools.wraps</code> matters:</strong> Without it, <code>process_trades.__name__</code> would be <code>&quot;wrapper&quot;</code> and <code>process_trades.__doc__</code> would be <code>None</code>. This breaks introspection, logging, and debugging. <code>@functools.wraps(func)</code> copies the original function's metadata to the wrapper.</p>
<p><strong>Decorator with arguments (decorator factory):</strong></p>
<pre><code class="language-python">def retry(max_attempts: int = 3, backoff_base: float = 0.1,
          exceptions: tuple = (Exception,)):
    &quot;&quot;&quot;Decorator factory — returns a decorator configured with these parameters&quot;&quot;&quot;
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except exceptions as e:
                    if attempt == max_attempts - 1:
                        raise  # re-raise on final attempt
                    wait = backoff_base * (2 ** attempt)
                    print(f&quot;{func.__name__} attempt {attempt+1} failed: {e}. &quot;
                          f&quot;Retrying in {wait:.2f}s...&quot;)
                    time.sleep(wait)
        return wrapper
    return decorator

# Usage — note the parentheses: @retry() calls the factory, which returns the decorator
@retry(max_attempts=5, backoff_base=0.5, exceptions=(ConnectionError, TimeoutError))
def fetch_market_data(symbol: str):
    response = requests.get(f&quot;&lt;https://api.example.com/data/{symbol}&gt;&quot;)
    response.raise_for_status()
    return response.json()
</code></pre>
<p>The three levels: <code>retry(...)</code> is a factory that returns <code>decorator</code>. <code>decorator(func)</code> is the actual decorator that returns <code>wrapper</code>. <code>wrapper(*args, **kwargs)</code> is what gets called instead of the original function.</p>
<p><strong>Class-based decorators:</strong></p>
<pre><code class="language-python">class RateLimiter:
    &quot;&quot;&quot;Decorator as a class — useful when you need to maintain state&quot;&quot;&quot;

    def __init__(self, calls_per_second: float):
        self.min_interval = 1.0 / calls_per_second
        self.last_call_time = 0.0
        self.lock = threading.Lock()

    def __call__(self, func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            with self.lock:
                elapsed = time.time() - self.last_call_time
                if elapsed &lt; self.min_interval:
                    time.sleep(self.min_interval - elapsed)
                self.last_call_time = time.time()
            return func(*args, **kwargs)
        return wrapper

@RateLimiter(calls_per_second=10)
def call_exchange_api(endpoint: str):
    &quot;&quot;&quot;Rate-limited to 10 calls/second&quot;&quot;&quot;
    return requests.get(endpoint)
</code></pre>
<p><strong>Stacking decorators:</strong></p>
<pre><code class="language-python">@timing           # applied second (outermost)
@retry(max_attempts=3)  # applied first (innermost)
def fetch_data():
    pass

# Equivalent to:
# fetch_data = timing(retry(max_attempts=3)(fetch_data))
# Execution order: timing wrapper runs first, calls retry wrapper, which calls fetch_data
</code></pre>
<p><strong>Common real-world decorators:</strong></p>
<pre><code class="language-python"># Caching (memoization)
@functools.lru_cache(maxsize=1024)
def get_instrument_details(symbol: str) -&gt; dict:
    &quot;&quot;&quot;Cached — expensive lookup only happens once per symbol&quot;&quot;&quot;
    return database.query(f&quot;SELECT * FROM instruments WHERE symbol = '{symbol}'&quot;)

# Validation
def validate_types(**expected_types):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for name, expected in expected_types.items():
                if name in kwargs and not isinstance(kwargs[name], expected):
                    raise TypeError(f&quot;{name} must be {expected.__name__}&quot;)
            return func(*args, **kwargs)
        return wrapper
    return decorator

@validate_types(symbol=str, quantity=int, price=float)
def place_order(symbol, quantity, price):
    pass

# Logging
def log_calls(logger):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            logger.info(f&quot;Calling {func.__name__} with args={args}, kwargs={kwargs}&quot;)
            try:
                result = func(*args, **kwargs)
                logger.info(f&quot;{func.__name__} returned {result}&quot;)
                return result
            except Exception as e:
                logger.error(f&quot;{func.__name__} raised {e}&quot;)
                raise
        return wrapper
    return decorator
</code></pre>
<p><strong>Java parallel:</strong> Java has no direct decorator equivalent. The closest patterns are:</p>
<ul>
<li><strong>Annotations + AOP (Aspect-Oriented Programming):</strong> Spring's <code>@Cacheable</code>, <code>@Retry</code>, <code>@Transactional</code>annotations use proxies/bytecode manipulation to wrap methods. The behavior is similar but the mechanism is completely different (runtime proxying vs. Python's function wrapping at definition time).</li>
<li><strong>Design patterns:</strong> Decorator pattern (GoF), proxy pattern. But these require interfaces and are verbose.</li>
</ul>
<pre><code class="language-java">// Java — no native decorator, use annotations + frameworks
@Cacheable(&quot;instruments&quot;)
@Retryable(maxAttempts = 3, backoff = @Backoff(delay = 100))
public InstrumentDetails getInstrumentDetails(String symbol) {
    return database.query(symbol);
}
</code></pre>
<p><strong>C# parallel:</strong> C# also lacks native decorators. Similar approaches to Java:</p>
<ul>
<li><strong>Attributes + middleware/AOP:</strong> <code>[OutputCache]</code>, custom attributes with interceptors.</li>
<li>C# source generators (compile-time) can do some decorator-like things.</li>
<li>Delegate wrapping is the closest manual equivalent:</li>
</ul>
<pre><code class="language-csharp">// C# — manual decorator-like pattern
Func&lt;string, Task&lt;Data&gt;&gt; withRetry = Decorate.WithRetry(
    FetchData, maxRetries: 3, backoff: TimeSpan.FromMilliseconds(100)
);
</code></pre>
<p>Python decorators are far more elegant and idiomatic than Java/C# equivalents. This is a area where Python's functional nature and dynamic typing really shine.</p>
<hr>
<h2>8. Type Hints</h2>
<h3>The concept</h3>
<p>Python is dynamically typed — types are checked at runtime, not compile time. Type hints (introduced in Python 3.5, expanded since) add optional type annotations that are NOT enforced by the Python runtime but can be checked by external tools (mypy, pyright).</p>
<pre><code class="language-python"># Without type hints — what types are expected?
def calculate_pnl(trades, market_data):
    pass

# With type hints — clear contract
def calculate_pnl(trades: list[Trade], market_data: dict[str, float]) -&gt; float:
    pass
</code></pre>
<h3>Why they matter in production</h3>
<p>In a large trading platform codebase, type hints serve as machine-checkable documentation. When you have 50 services written by different people, type hints prevent entire categories of bugs (passing wrong argument types, accessing attributes that don't exist, returning unexpected types).</p>
<h3>Key typing constructs</h3>
<pre><code class="language-python">from typing import (
    Optional, Union, Any, TypeVar, Generic,
    Protocol, Callable, TypedDict, Literal,
    overload
)
from collections.abc import Iterator, Sequence

# Basic
def process(symbol: str, quantity: int, price: float) -&gt; bool:
    pass

# Optional (can be None)
def find_trade(trade_id: str) -&gt; Optional[Trade]:  # equivalent to Trade | None
    pass

# Union (multiple possible types) — Python 3.10+ can use | syntax
def parse_value(raw: str) -&gt; Union[int, float]:  # or int | float
    pass

# Collections
def get_prices(symbols: list[str]) -&gt; dict[str, float]:
    pass

# Callable (function types)
def apply_filter(trades: list[Trade],
                 predicate: Callable[[Trade], bool]) -&gt; list[Trade]:
    pass

# TypeVar (generics)
T = TypeVar('T')
def first(items: Sequence[T]) -&gt; T:
    return items[0]

# Generic classes
class Cache(Generic[T]):
    def __init__(self, max_size: int):
        self._store: dict[str, T] = {}

    def get(self, key: str) -&gt; Optional[T]:
        return self._store.get(key)

    def set(self, key: str, value: T) -&gt; None:
        self._store[key] = value

# Protocol (structural typing — like Go interfaces)
class Priceable(Protocol):
    &quot;&quot;&quot;Any object with a 'price' attribute and 'get_market_value()' method&quot;&quot;&quot;
    price: float
    def get_market_value(self) -&gt; float: ...

def total_value(items: list[Priceable]) -&gt; float:
    return sum(item.get_market_value() for item in items)
# Any class with 'price' and 'get_market_value()' works — no inheritance needed!

# TypedDict (typed dictionaries — common for API responses)
class MarketData(TypedDict):
    symbol: str
    bid: float
    ask: float
    volume: int

def process_market_data(data: MarketData) -&gt; None:
    print(data[&quot;symbol&quot;])  # type checker knows this is str

# Literal (specific values)
def place_order(side: Literal[&quot;BUY&quot;, &quot;SELL&quot;], quantity: int) -&gt; None:
    pass
</code></pre>
<p><strong>Java parallel:</strong> Java has had generics since Java 5, but they're erased at runtime (type erasure). Java's type system is mandatory and compile-time enforced — you cannot compile Java code with type errors. Java interfaces are the equivalent of Python's <code>Protocol</code>, but require explicit implementation declaration (<code>implements Interface</code>).</p>
<pre><code class="language-java">// Java — types are mandatory and enforced at compile time
public float calculatePnl(List&lt;Trade&gt; trades, Map&lt;String, Float&gt; marketData) {
    return 0.0f;
}
</code></pre>
<p><strong>C# parallel:</strong> C# generics are reified (preserved at runtime, unlike Java). C#'s type system is also mandatory and enforced at compile time. C# interfaces require explicit implementation. C#'s <code>dynamic</code> type is the escape hatch (like Python's untyped variables).</p>
<pre><code class="language-csharp">// C# — types mandatory, generics reified (available at runtime)
public float CalculatePnl(List&lt;Trade&gt; trades, Dictionary&lt;string, float&gt; marketData) {
    return 0.0f;
}
</code></pre>
<p><strong>Key difference:</strong> In Python, type hints are OPTIONAL and NOT enforced at runtime. You can write <code>x: int = &quot;hello&quot;</code>and Python won't complain at runtime. You need to run a separate tool (mypy/pyright) to catch these. This is both a strength (flexibility, gradual adoption in legacy codebases) and a weakness (discipline required, incomplete coverage is common).</p>
<h3>Running type checking</h3>
<pre><code class="language-bash"># Install mypy
pip install mypy

# Check a file
mypy trading_system.py

# Check with strict mode (catches more issues)
mypy --strict trading_system.py

# Configuration in pyproject.toml
[tool.mypy]
python_version = &quot;3.11&quot;
strict = true
warn_return_any = true
</code></pre>
<hr>
<h2>9. Python Packaging and Dependency Management</h2>
<h3>The landscape</h3>
<p>Python's packaging ecosystem is notoriously complex compared to Java (Maven/Gradle) or C# (NuGet). Understanding it is important for production Python services.</p>
<p><strong>pip + requirements.txt (traditional):</strong></p>
<pre><code class="language-bash"># Install packages
pip install requests==2.31.0 numpy&gt;=1.24.0

# Freeze current environment
pip freeze &gt; requirements.txt

# Install from requirements
pip install -r requirements.txt
</code></pre>
<p>Problems: no lock file by default (non-deterministic builds), no distinction between direct and transitive dependencies, no virtual environment management built in.</p>
<p><strong>Virtual environments (isolation):</strong></p>
<pre><code class="language-bash"># Create isolated Python environment
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# Now pip install goes to .venv, not system Python
</code></pre>
<p>Every project should have its own venv. Without it, dependency conflicts between projects are inevitable.</p>
<p><strong>Poetry (modern — recommended for production):</strong></p>
<pre><code class="language-bash"># pyproject.toml defines project metadata and dependencies
[tool.poetry.dependencies]
python = &quot;^3.11&quot;
requests = &quot;^2.31.0&quot;
numpy = &quot;^1.24.0&quot;
pydantic = &quot;^2.0&quot;

[tool.poetry.group.dev.dependencies]
pytest = &quot;^7.4&quot;
mypy = &quot;^1.5&quot;
ruff = &quot;^0.1&quot;

# poetry.lock provides deterministic builds (like package-lock.json)
</code></pre>
<pre><code class="language-bash">poetry install          # install from lock file
poetry add requests     # add dependency
poetry run python app.py  # run within virtual env
poetry build            # create distributable package
</code></pre>
<p><strong>Docker for deployment (most common in trading firms):</strong></p>
<pre><code class="language-docker">FROM python:3.11-slim
WORKDIR /app
COPY pyproject.toml poetry.lock ./
RUN pip install poetry &amp;&amp; poetry install --no-dev --no-root
COPY . .
CMD [&quot;python&quot;, &quot;-m&quot;, &quot;trading_service&quot;]
</code></pre>
<p><strong>Java parallel:</strong> Maven (<code>pom.xml</code>) or Gradle (<code>build.gradle</code>) — well-established, mature, deterministic. Central repository (Maven Central). Java's packaging is more standardized and less fragmented than Python's.</p>
<p><strong>C# parallel:</strong> NuGet (<code>*.csproj</code> file) — clean, integrated into the toolchain. <code>dotnet restore</code> is deterministic. C#'s packaging is the most streamlined of the three.</p>
<p>Python's packaging is the weakest of the three ecosystems, but Poetry + Docker largely solves the practical problems.</p>
<hr>
<h2>10. Profiling and Optimization</h2>
<h3>The approach</h3>
<p>Never optimize without measuring first. &quot;Premature optimization is the root of all evil.&quot; Profile, identify the bottleneck, optimize that specific bottleneck, measure again.</p>
<p><strong>cProfile — function-level profiling:</strong></p>
<pre><code class="language-python">import cProfile
import pstats

# Profile an entire script
cProfile.run('process_trades()', 'output.prof')

# Analyze results
stats = pstats.Stats('output.prof')
stats.sort_stats('cumulative')  # sort by total time in function + callees
stats.print_stats(20)  # top 20 functions

# Output looks like:
#    ncalls  tottime  percall  cumtime  percall filename:lineno(function)
#     10000    5.234    0.001   12.456    0.001 processing.py:42(calculate_greeks)
#   1000000    3.211    0.000    3.211    0.000 pricing.py:15(black_scholes)
</code></pre>
<p><strong>line_profiler — line-by-line profiling:</strong></p>
<pre><code class="language-python"># Install: pip install line_profiler
# Decorate function of interest:
@profile  # this decorator is added by line_profiler
def calculate_portfolio_risk(positions):
    total_risk = 0.0                          # 0.001s
    for pos in positions:                     # 0.002s
        greeks = compute_greeks(pos)          # 8.234s  ← bottleneck!
        risk = greeks.delta * pos.notional    # 0.012s
        total_risk += risk                    # 0.001s
    return total_risk

# Run: kernprof -l -v script.py
</code></pre>
<p><strong>memory_profiler — memory usage per line:</strong></p>
<pre><code class="language-python"># Install: pip install memory_profiler
from memory_profiler import profile

@profile
def load_market_data():
    raw = read_file(&quot;data.csv&quot;)       # +500 MB
    parsed = parse_csv(raw)           # +200 MB (now 700 MB total)
    filtered = filter_active(parsed)  # +100 MB
    del raw, parsed                   # -700 MB (back to 100 MB)
    return filtered

# Run: python -m memory_profiler script.py
</code></pre>
<p><strong>py-spy — sampling profiler for production (no code modification):</strong></p>
<pre><code class="language-bash"># Attach to running process — zero overhead
py-spy top --pid 12345
py-spy record --pid 12345 -o profile.svg  # flame graph
</code></pre>
<p>This is invaluable for diagnosing issues in production without restarting or modifying the service.</p>
<h3>Common Python performance pitfalls and optimizations</h3>
<p><strong>String concatenation in loops:</strong></p>
<pre><code class="language-python"># BAD: O(n²) — creates new string each iteration
result = &quot;&quot;
for item in items:
    result += str(item)  # copies entire string each time

# GOOD: O(n)
result = &quot;&quot;.join(str(item) for item in items)
</code></pre>
<p><strong>Using the right data structure:</strong></p>
<pre><code class="language-python"># BAD: O(n) membership test
if item in large_list:  # scans entire list
    pass

# GOOD: O(1) membership test
if item in large_set:  # hash lookup
    pass

# For frequent lookups, convert list to set:
valid_symbols = set(load_symbols())  # O(1) lookup
</code></pre>
<p><strong>Avoiding repeated attribute lookups in loops:</strong></p>
<pre><code class="language-python"># BAD: looks up 'append' on list object each iteration
results = []
for item in data:
    results.append(process(item))

# BETTER: local variable reference (minor but measurable in tight loops)
results = []
append = results.append
for item in data:
    append(process(item))

# BEST: list comprehension (implemented in C, avoids Python loop overhead)
results = [process(item) for item in data]
</code></pre>
<p><strong>Using built-in functions (implemented in C):</strong></p>
<pre><code class="language-python"># BAD: Python loop
total = 0
for x in numbers:
    total += x

# GOOD: C implementation
total = sum(numbers)

# Similarly: min(), max(), sorted(), map(), filter() are all C-speed
</code></pre>
<p><strong>NumPy for numerical work:</strong></p>
<pre><code class="language-python">import numpy as np

# BAD: Python loop over numbers
prices = [100.0, 101.5, 99.8, ...]  # 1 million prices
returns = []
for i in range(1, len(prices)):
    returns.append((prices[i] - prices[i-1]) / prices[i-1])
# Takes: ~0.5 seconds

# GOOD: NumPy vectorized operation
prices = np.array([100.0, 101.5, 99.8, ...])
returns = np.diff(prices) / prices[:-1]
# Takes: ~0.002 seconds (250x faster)
</code></pre>
<p><strong><code>__slots__</code> for memory-intensive classes:</strong></p>
<pre><code class="language-python"># Normal class: each instance has a __dict__ (hash table) for attributes
class Tick:
    def __init__(self, symbol, price, volume, timestamp):
        self.symbol = symbol
        self.price = price
        self.volume = volume
        self.timestamp = timestamp
# Each instance: ~300 bytes (due to __dict__ overhead)

# With __slots__: fixed attribute storage, no __dict__
class Tick:
    __slots__ = ('symbol', 'price', 'volume', 'timestamp')

    def __init__(self, symbol, price, volume, timestamp):
        self.symbol = symbol
        self.price = price
        self.volume = volume
        self.timestamp = timestamp
# Each instance: ~72 bytes (3-4x less memory)

# For 10 million ticks: 3GB vs 720MB
</code></pre>
<p>Trade-off: can't add arbitrary attributes at runtime, complications with inheritance and pickling.</p>
<p><strong>dataclasses and NamedTuple for lightweight objects:</strong></p>
<pre><code class="language-python">from dataclasses import dataclass

@dataclass(slots=True, frozen=True)  # slots=True in Python 3.10+
class Trade:
    symbol: str
    quantity: int
    price: float
    timestamp: float

# frozen=True makes it immutable and hashable (can use in sets/dict keys)
# slots=True adds __slots__ automatically
</code></pre>
<p><strong>Java parallel:</strong> Java's profiling ecosystem includes JProfiler, async-profiler, JFR (Java Flight Recorder — built into the JVM). Java's JIT compiler automatically optimizes hot paths, inlines small methods, and eliminates dead code. Java's performance optimization is often about helping the JIT (small methods, avoiding polymorphic dispatch, using arrays over collections for hot paths).</p>
<p><strong>C# parallel:</strong> C#'s profiling includes dotnet-trace, PerfView, BenchmarkDotNet. C#'s optimization strategies include <code>Span&lt;T&gt;</code> (zero-allocation slicing), <code>stackalloc</code> (stack allocation), <code>ref struct</code> (stack-only types), struct vs class for small value objects. C#'s JIT (RyuJIT) performs similar optimizations to Java's HotSpot.</p>
<hr>
<h2>11. Advanced Topic: Metaclasses (Conceptual Understanding)</h2>
<p>You probably won't be asked to implement metaclasses in an interview, but understanding what they are demonstrates deep Python knowledge.</p>
<h3>The concept</h3>
<p>In Python, classes are objects too. Just as objects are instances of classes, classes are instances of metaclasses. The default metaclass is <code>type</code>.</p>
<pre><code class="language-python"># These are equivalent:
class MyClass:
    x = 1

MyClass = type('MyClass', (), {'x': 1})  # type is the metaclass, creating a class object
</code></pre>
<p>A metaclass controls class creation — it can modify the class before it's created, add methods, validate attributes, register classes, etc.</p>
<pre><code class="language-python">class SingletonMeta(type):
    &quot;&quot;&quot;Metaclass that makes any class a singleton&quot;&quot;&quot;
    _instances = {}

    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class MarketDataService(metaclass=SingletonMeta):
    def __init__(self):
        self.connection = None

# Both variables reference the same instance:
a = MarketDataService()
b = MarketDataService()
assert a is b  # True
</code></pre>
<p>Real-world uses: ORMs (Django's Model metaclass, SQLAlchemy), serialization frameworks, plugin systems, abstract base classes (ABCMeta).</p>
<p><strong>Java parallel:</strong> No direct equivalent. Java's class loading and reflection can do some of what metaclasses do, but not at definition time. Java annotations + annotation processors (compile-time) are the closest mechanism for modifying class behavior at creation.</p>
<p><strong>C# parallel:</strong> No direct equivalent. C# source generators (compile-time code generation) and reflection-based frameworks achieve similar goals but through completely different mechanisms.</p>
<hr>
<h2>12. Advanced Topic: Descriptors</h2>
<h3>The concept</h3>
<p>Descriptors are objects that define how attribute access works on other objects. They implement <code>__get__</code>, <code>__set__</code>, and/or <code>__delete__</code>. This is the mechanism underlying <code>property</code>, <code>staticmethod</code>, <code>classmethod</code>, and ORMs.</p>
<pre><code class="language-python">class ValidatedField:
    &quot;&quot;&quot;Descriptor that validates values on assignment&quot;&quot;&quot;

    def __init__(self, min_value=None, max_value=None):
        self.min_value = min_value
        self.max_value = max_value
        self.name = None  # set by __set_name__

    def __set_name__(self, owner, name):
        &quot;&quot;&quot;Called when the descriptor is assigned to a class attribute&quot;&quot;&quot;
        self.name = name

    def __get__(self, obj, objtype=None):
        if obj is None:
            return self  # accessed on class, return descriptor itself
        return obj.__dict__.get(self.name)

    def __set__(self, obj, value):
        if self.min_value is not None and value &lt; self.min_value:
            raise ValueError(f&quot;{self.name} must be &gt;= {self.min_value}, got {value}&quot;)
        if self.max_value is not None and value &gt; self.max_value:
            raise ValueError(f&quot;{self.name} must be &lt;= {self.max_value}, got {value}&quot;)
        obj.__dict__[self.name] = value

class Order:
    quantity = ValidatedField(min_value=1, max_value=1_000_000)
    price = ValidatedField(min_value=0.0001)

    def __init__(self, symbol: str, quantity: int, price: float):
        self.symbol = symbol
        self.quantity = quantity  # goes through ValidatedField.__set__
        self.price = price        # goes through ValidatedField.__set__

order = Order(&quot;AAPL&quot;, 100, 150.0)   # works
order = Order(&quot;AAPL&quot;, -5, 150.0)    # raises ValueError
</code></pre>
<p><strong>How <code>property</code> works under the hood:</strong></p>
<pre><code class="language-python"># property is just a descriptor:
class property:
    def __init__(self, fget=None, fset=None, fdel=None):
        self.fget = fget
        self.fset = fset
        self.fdel = fdel

    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return self.fget(obj)

    def __set__(self, obj, value):
        if self.fset is None:
            raise AttributeError(&quot;can't set&quot;)
        self.fset(obj, value)
</code></pre>
<p><strong>Java parallel:</strong> Java doesn't have descriptors. Java uses getter/setter conventions (manually written or Lombok-generated). Validation is done in setter methods or with Bean Validation annotations (<code>@Min</code>, <code>@Max</code>, <code>@NotNull</code>). The mechanism is fundamentally different: Java validates imperatively in methods, Python validates declaratively through the descriptor protocol.</p>
<p><strong>C# parallel:</strong> C# properties with custom logic in getters/setters are the most direct equivalent:</p>
<pre><code class="language-csharp">private int _quantity;
public int Quantity {
    get =&gt; _quantity;
    set {
        if (value &lt; 1) throw new ArgumentException(&quot;Must be &gt;= 1&quot;);
        _quantity = value;
    }
}
</code></pre>
<p>But C# can't create reusable, composable &quot;descriptor&quot; objects that apply to any class like Python can. Each property's validation is defined inline.</p>
<hr>
<h2>13. Asyncio In-Depth (Critical for the Role)</h2>
<p>Since the QRT role involves monitoring, event-driven systems, and handling multiple data streams, asyncio knowledge is crucial.</p>
<h3>Event loop internals</h3>
<pre><code class="language-python">import asyncio

async def main():
    # The event loop is running here
    loop = asyncio.get_running_loop()
    print(f&quot;Loop: {loop}&quot;)

asyncio.run(main())
# asyncio.run() creates a new event loop, runs main(), closes the loop
</code></pre>
<p>The event loop is essentially:</p>
<pre><code class="language-python"># Pseudocode of what the event loop does:
while tasks_exist:
    ready_tasks = poll_for_io_completions()  # select/epoll/kqueue
    for task in ready_tasks:
        task.resume()  # execute until next await
    run_scheduled_callbacks()
    check_timers()
</code></pre>
<h3>Practical patterns for production systems</h3>
<p><strong>Producer-consumer with asyncio.Queue:</strong></p>
<pre><code class="language-python">async def market_data_producer(queue: asyncio.Queue, symbols: list[str]):
    &quot;&quot;&quot;Receives market data and puts it on the queue&quot;&quot;&quot;
    async with websockets.connect(&quot;wss://feed.example.com&quot;) as ws:
        await ws.send(json.dumps({&quot;subscribe&quot;: symbols}))
        async for message in ws:
            data = json.loads(message)
            await queue.put(data)  # blocks if queue is full (backpressure!)

async def trade_signal_consumer(queue: asyncio.Queue):
    &quot;&quot;&quot;Processes market data and generates signals&quot;&quot;&quot;
    while True:
        data = await queue.get()  # blocks until data available
        try:
            signal = compute_signal(data)
            if signal.is_actionable():
                await execute_trade(signal)
        finally:
            queue.task_done()

async def main():
    queue = asyncio.Queue(maxsize=1000)  # bounded queue for backpressure

    # Run producer and consumer concurrently
    async with asyncio.TaskGroup() as tg:  # Python 3.11+
        tg.create_task(market_data_producer(queue, [&quot;AAPL&quot;, &quot;GOOGL&quot;]))
        tg.create_task(trade_signal_consumer(queue))
        tg.create_task(trade_signal_consumer(queue))  # multiple consumers
</code></pre>
<p><strong>Timeout handling:</strong></p>
<pre><code class="language-python">async def fetch_with_timeout(url: str, timeout: float = 5.0):
    try:
        async with asyncio.timeout(timeout):  # Python 3.11+
            async with aiohttp.ClientSession() as session:
                async with session.get(url) as response:
                    return await response.json()
    except asyncio.TimeoutError:
        logger.warning(f&quot;Timeout fetching {url}&quot;)
        return None
</code></pre>
<p><strong>Graceful shutdown:</strong></p>
<pre><code class="language-python">async def main():
    tasks = []
    tasks.append(asyncio.create_task(market_data_consumer()))
    tasks.append(asyncio.create_task(health_check_server()))
    tasks.append(asyncio.create_task(metrics_reporter()))

    # Handle shutdown signal
    loop = asyncio.get_running_loop()
    stop_event = asyncio.Event()

    def shutdown():
        logger.info(&quot;Shutdown signal received&quot;)
        stop_event.set()

    loop.add_signal_handler(signal.SIGTERM, shutdown)
    loop.add_signal_handler(signal.SIGINT, shutdown)

    # Wait for shutdown signal
    await stop_event.wait()

    # Graceful shutdown: cancel tasks, wait for them to finish
    for task in tasks:
        task.cancel()

    await asyncio.gather(*tasks, return_exceptions=True)
    logger.info(&quot;Clean shutdown complete&quot;)
</code></pre>
<p><strong>Mixing async and sync code:</strong></p>
<pre><code class="language-python">import asyncio
from concurrent.futures import ThreadPoolExecutor

# Running sync code from async context (offload to thread pool)
async def async_wrapper():
    loop = asyncio.get_running_loop()

    # Run blocking I/O in thread pool
    result = await loop.run_in_executor(
        None,  # default ThreadPoolExecutor
        blocking_database_call,
        &quot;SELECT * FROM trades&quot;
    )

    # Run CPU-intensive work in process pool
    with ProcessPoolExecutor() as pool:
        result = await loop.run_in_executor(pool, cpu_intensive_function, data)

# Running async code from sync context (less common, needed at boundaries)
def sync_entry_point():
    result = asyncio.run(async_main())  # creates new event loop
</code></pre>
<p><strong>Java parallel:</strong> Java's <code>CompletableFuture</code> chains and Project Loom (virtual threads) are the closest. Java's NIO Selector-based programming is the low-level equivalent. Java frameworks like Vert.x and Netty provide event-loop-based concurrency similar to asyncio.</p>
<p><strong>C# parallel:</strong> C#'s <code>async/await</code> + <code>Task</code> is syntactically the most similar but architecturally different — C# tasks run on the thread pool (multiple threads), while Python asyncio is single-threaded. C#'s <code>SynchronizationContext</code> controls where continuations run (similar to asyncio's event loop for UI frameworks).</p>
<hr>
<h2>Summary: What to Prioritize for Interview Prep</h2>
<p>Given your Java/C# background, here's where to focus your Python study time, ranked by likely interview importance for the QRT role:</p>
<p><strong>Must be able to discuss fluently:</strong> GIL and concurrency model, asyncio (event-driven systems), generators (efficient data processing), decorators (tooling and automation patterns), profiling (performance optimization), context managers (resource management).</p>
<p><strong>Must be able to write code demonstrating:</strong> Retry logic with decorators, async producer-consumer patterns, efficient data processing with generators, thread-safe code with proper locking, class design with <code>__slots__</code> and validation.</p>
<p><strong>Should understand conceptually:</strong> Memory model and GC behavior, type hints and mypy, packaging/dependency management, descriptors (how property works), metaclasses (what they are, when used).</p>
<p>The interview will likely combine conceptual questions (&quot;explain the GIL&quot;) with practical coding (&quot;write an async service that monitors these endpoints and alerts if latency exceeds a threshold&quot;). Your Java/C# background means you understand the concepts — you just need to express them fluently in Python idioms.</p>
<h2>Overall Python</h2>
<ul>
<li>Explain the GIL. When does it matter? When doesn't it? How do you achieve true parallelism in Python?
<ul>
<li><em>The GIL (Global Interpreter Lock) is a mutex in CPython that allows only one thread to execute Python bytecode at a time. It matters for CPU-bound work (threads won't parallelize computation). It doesn't matter for I/O-bound work (threads release the GIL during I/O operations like network calls, file reads). For true parallelism: use multiprocessing (separate processes, separate GILs), or use C extensions that release the GIL, or use asyncio for I/O-bound concurrency.</em></li>
</ul>
</li>
<li>What's the difference between <code>threading</code>, <code>multiprocessing</code>, and <code>asyncio</code>? When would you use each?
<ul>
<li><em>Threading: I/O-bound tasks where you need concurrent waiting (e.g., multiple API calls). Limited by GIL for CPU work. Multiprocessing: CPU-bound tasks needing true parallelism (e.g., data processing). Higher memory overhead (separate memory spaces). Asyncio: High-concurrency I/O-bound tasks (e.g., thousands of network connections). Single-threaded, cooperative multitasking. Lower overhead than threading for massive concurrency.</em></li>
</ul>
</li>
<li>How does Python's garbage collector work?
<ul>
<li><em>Two mechanisms: (1) Reference counting — each object has a count of references to it; when it hits zero, memory is freed immediately. (2) Cyclic garbage collector — periodically detects and collects reference cycles (objects that reference each other but are unreachable). The cyclic GC uses generational collection (gen0, gen1, gen2) — newer objects are collected more frequently.</em></li>
</ul>
</li>
<li>Write a thread-safe singleton in Python.
<ul>
<li><em>Use threading.Lock in <strong>new</strong> or use a module-level instance (modules are singletons in Python). Discuss double-checked locking pattern and why Python's GIL makes some patterns simpler but you still need locks for correctness.</em></li>
</ul>
</li>
<li>Explain Python decorators. Write a decorator that retries a function N times with exponential backoff.
<ul>
<li><em>Decorators are functions that take a function and return a modified function. For retry with backoff: use functools.wraps, accept parameters via decorator factory pattern, implement sleep with 2^attempt * base_delay, catch specific exceptions.</em></li>
</ul>
</li>
<li>What are generators? Why are they useful for processing large datasets?
<ul>
<li><em>Generators are lazy iterators that yield values one at a time instead of materializing entire sequences in memory. Useful for processing large files/datasets that don't fit in memory — you process one chunk at a time. Also useful for infinite sequences and pipeline-style processing.</em></li>
</ul>
</li>
<li>Explain context managers. How would you implement one? When would you write a custom one?
<ul>
<li><em>Context managers handle setup/teardown via <strong>enter</strong>/<strong>exit</strong> (or @contextmanager decorator). Custom ones for: database connections, file locks, temporary state changes, timing blocks, resource pools. The key value is guaranteed cleanup even if exceptions occur.</em></li>
</ul>
</li>
<li>What's the difference between <code>deepcopy</code> and <code>copy</code>? When does this matter in production systems?
<ul>
<li><em>copy creates a new object but references the same nested objects (shallow). deepcopy recursively copies everything. Matters when you have mutable nested structures (lists of dicts, etc.) and need to modify a copy without affecting the original — common in trading systems where you might snapshot a state.</em></li>
</ul>
</li>
<li>How would you profile a slow Python application? Walk me through your approach.
<ul>
<li><em>Start with cProfile for function-level timing. Use line_profiler for line-by-line analysis of hot functions. Use memory_profiler if memory is the concern. For production: use sampling profilers (py-spy) that don't require code modification. Look at algorithm complexity first, then optimize hot paths. Consider whether the bottleneck is CPU, I/O, or memory.</em></li>
</ul>
</li>
<li>Explain Python's <code>__slots__</code>. When and why would you use them?
<ul>
<li><em><strong>slots</strong> replaces the per-instance <strong>dict</strong> with a fixed set of attributes. Reduces memory usage significantly when creating millions of instances (e.g., market data tick objects). Also slightly faster attribute access. Trade-off: no dynamic attribute addition, complications with inheritance.</em></li>
</ul>
</li>
<li>How would you design a Python application that needs to handle 10,000 concurrent WebSocket connections?
<ul>
<li><em>asyncio with an async WebSocket library (websockets or aiohttp). Single event loop handles all connections cooperatively. Key considerations: backpressure handling, connection lifecycle management, graceful degradation under load, monitoring connection health.</em></li>
</ul>
</li>
<li>What's the difference between <code>is</code> and <code>==</code>? When can this cause bugs?
<ul>
<li><code>*is</code> checks identity (same object in memory), <code>==</code> checks equality (same value). Bugs: Python interns small integers (-5 to 256) and short strings, so <code>is</code> works coincidentally for these but fails for larger values. Never use <code>is</code> for value comparison except with None/True/False/singletons.*</li>
</ul>
</li>
<li>Explain Python's descriptor protocol. How do properties work under the hood?
<ul>
<li><em>Descriptors implement <strong>get</strong>, <strong>set</strong>, and/or <strong>delete</strong>. They control attribute access on classes. property() is a descriptor — it defines getter/setter/deleter methods that are called when you access/assign the attribute. This is how ORMs, validation, and lazy loading work.</em></li>
</ul>
</li>
<li>How would you implement a connection pool in Python?
<ul>
<li><em>Use a thread-safe queue (queue.Queue) to hold connections. acquire() blocks until a connection is available (or times out). release() returns connection to pool. Handle stale connections (health check on acquire), maximum pool size, connection creation on demand vs. pre-created. Consider using contextmanager for automatic release.</em></li>
</ul>
</li>
<li>What are the performance implications of Python exception handling? Should you use exceptions for flow control?
<ul>
<li><em>Try blocks are cheap if no exception occurs (near-zero cost). Raising/catching exceptions is expensive (stack unwinding, traceback creation). In Python, EAFP (Easier to Ask Forgiveness than Permission) is idiomatic — using try/except for expected conditions (like KeyError on dict access) is acceptable and often faster than checking first. But don't use exceptions for high-frequency expected paths in hot loops.</em></li>
</ul>
</li>
</ul>
<!-- notionvc: f8552eda-b07d-4d6d-85d7-543083719ec6 -->