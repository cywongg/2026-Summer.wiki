~~~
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


<head></head><div style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; color: rgb(0, 0, 0);"><p><em>Thinking...</em></p><blockquote><p>The user wants me to expand on the Python deep dive section, explaining each concept in detail, and drawing parallels to Java and C# (since those are languages they already know well from their SocGen work). This will help them understand Python deeply by leveraging their existing knowledge.</p><p>Let me go through each Python concept systematically:</p><ol><li><p>Memory model and garbage collection</p></li><li><p>The GIL</p></li><li><p>Multiprocessing vs multithreading vs asyncio</p></li><li><p>Python's data model (dunder methods, descriptors, metaclasses)</p></li><li><p>Generators and iterators</p></li><li><p>Context managers</p></li><li><p>Decorators</p></li><li><p>Type hints</p></li><li><p>Python packaging and dependency management</p></li><li><p>Profiling and optimization</p></li></ol><p>I'll work through each one in depth, drawing those Java and C# comparisons throughout to anchor their understanding.</p></blockquote><h1>Python Deep Dive — Full Conceptual Breakdown</h1><h2>1. Memory Model &amp; Garbage Collection</h2><h3>How Python Manages Memory</h3><p>In Python, everything is an object — integers, strings, functions, classes, even<span class="Apple-converted-space"> </span><code>None</code>. Every object lives on the heap (there's no stack allocation of objects like value types in C#). When you write<span class="Apple-converted-space"> </span><code>x = 42</code>, you're not putting 42 in a box called<span class="Apple-converted-space"> </span><code>x</code>. You're creating an integer object<span class="Apple-converted-space"> </span><code>42</code><span class="Apple-converted-space"> </span>on the heap and making<span class="Apple-converted-space"> </span><code>x</code><span class="Apple-converted-space"> </span>a reference (pointer) to it.</p><p>Every Python object has (at minimum): a reference count, a type pointer, and its value. You can verify this —<span class="Apple-converted-space"> </span><code>sys.getsizeof(42)</code><span class="Apple-converted-space"> </span>returns 28 bytes on a 64-bit system. A simple integer consumes 28 bytes because of this overhead.</p><p><strong>Reference Counting</strong><span class="Apple-converted-space"> </span>is Python's primary memory management mechanism. Every object has a counter tracking how many references point to it. When you do:</p><pre><code class="language-python">a = [1, 2, 3]    # list object created, refcount = 1
b = a             # refcount = 2
del a             # refcount = 1
del b             # refcount = 0 → immediately freed
</code></pre><p>The moment refcount hits zero, CPython deallocates the object immediately. This is deterministic — you know exactly when memory is freed. This is different from Java and C# where you have no guarantee when the GC will collect.</p><p><strong>The problem: reference cycles.</strong></p><pre><code class="language-python">class Node:
    def __init__(self):
        self.next = None

a = Node()
b = Node()
a.next = b    # a references b
b.next = a    # b references a
del a
del b
# Both objects now have refcount=1 (from each other), but are unreachable!
</code></pre><p>This is where Python's<span class="Apple-converted-space"> </span><strong>cyclic garbage collector</strong><span class="Apple-converted-space"> </span>comes in. It runs periodically and detects groups of objects that reference each other but are unreachable from the program root. It uses a generational scheme:</p><ul><li><strong>Generation 0</strong>: newly created objects. Collected most frequently.</li><li><strong>Generation 1</strong>: objects that survived one collection cycle.</li><li><strong>Generation 2</strong>: objects that survived multiple cycles. Collected least frequently.</li></ul><p>The rationale: most objects die young (temporary variables, intermediate calculations). By collecting gen0 frequently, you catch most garbage cheaply without scanning long-lived objects.</p><p>You can interact with this directly:</p><pre><code class="language-python">import gc
gc.get_count()          # (gen0_count, gen1_count, gen2_count)
gc.collect()            # force full collection
gc.disable()            # disable cyclic GC (reference counting still works)
gc.get_threshold()      # (700, 10, 10) — default thresholds
</code></pre><p>The thresholds mean: collect gen0 when 700 new allocations minus deallocations have occurred. Collect gen1 every 10 gen0 collections. Collect gen2 every 10 gen1 collections.</p><p><strong>Why this matters for trading systems:</strong><span class="Apple-converted-space"> </span>In a hot loop processing market data, you don't want GC pauses. If you create and discard many objects rapidly, gen0 collections fire frequently. Strategies: reuse objects (object pools), use<span class="Apple-converted-space"> </span><code>__slots__</code>to reduce per-object memory, use arrays/numpy instead of lists of objects, or temporarily disable GC during critical windows and manually trigger it during quiet periods.</p><h3>Java Parallel</h3><p>Java has no reference counting. It relies entirely on tracing garbage collection. The JVM offers multiple GC algorithms (G1, ZGC, Shenandoah). Java's GC is more sophisticated — concurrent, parallel, with pause-time targets — but less predictable. Java GC tuning is a complex discipline (heap sizing, young/old generation ratios, GC algorithm selection).</p><p>In Java, objects are also heap-allocated (except with escape analysis optimization in JIT). But Java has primitive types (<code>int</code>,<span class="Apple-converted-space"> </span><code>double</code>) that live on the stack and have no object overhead — this is why Java is more memory-efficient for numerical workloads.</p><pre><code class="language-java">// Java: primitive int on stack, no GC overhead
int x = 42;  // 4 bytes on stack

// Java: boxed Integer on heap, GC-managed
Integer y = 42;  // ~16 bytes on heap, GC involved
</code></pre><p>In Python, there's no equivalent of Java primitives.<span class="Apple-converted-space"> </span><code>x = 42</code><span class="Apple-converted-space"> </span>always creates a heap object (though CPython pre-allocates small integers -5 to 256 and reuses them — "interning").</p><h3>C# Parallel</h3><p>C# has the most interesting comparison because it has<span class="Apple-converted-space"> </span><strong>both value types and reference types</strong>:</p><pre><code class="language-csharp">// C#: value type — lives on stack (or inline in containing object), no GC
int x = 42;
struct Point { public int X; public int Y; }  // value type

// C#: reference type — lives on heap, GC-managed
string s = "hello";
class Node { public Node Next; }  // reference type
</code></pre><p>C#'s GC is also generational (Gen0, Gen1, Gen2) like Python's cyclic GC, and for similar reasons. But C#'s GC is a tracing collector (not reference counting). C# also has<span class="Apple-converted-space"> </span><code>Span&lt;T&gt;</code>,<span class="Apple-converted-space"> </span><code>stackalloc</code>, and<span class="Apple-converted-space"> </span><code>ref struct</code><span class="Apple-converted-space"> </span>for performance-critical code that avoids heap allocation entirely — Python has no equivalent.</p><h3>Key takeaway for interviews</h3><p>When asked "how does Python manage memory," explain: "Primary mechanism is reference counting — immediate deallocation when refcount hits zero, which is deterministic and low-latency. Secondary mechanism is the cyclic garbage collector for handling reference cycles, using generational collection. Unlike Java/C#, where you rely entirely on tracing GC and can have unpredictable pause times, Python's reference counting means most memory is freed immediately. The trade-off is that reference counting adds overhead to every assignment operation and can't handle cycles alone."</p><hr><h2>2. The Global Interpreter Lock (GIL)</h2><h3>What it is</h3><p>The GIL is a mutex (mutual exclusion lock) in CPython that protects access to Python objects. Only one thread at a time can execute Python bytecode. This means that even if you have 16 CPU cores and 16 threads, only one thread executes Python code at any instant.</p><p>Why does it exist? CPython's memory management (reference counting) is not thread-safe. If two threads simultaneously increment and decrement a reference count, you get race conditions — objects freed too early or never freed. The GIL is the simple solution: serialize all Python execution.</p><h3>When it matters</h3><p><strong>CPU-bound work:</strong></p><pre><code class="language-python">import threading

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
</code></pre><p>Two threads doing CPU work take longer because of GIL contention (threads fight over the lock, and there's context-switching overhead).</p><h3>When it doesn't matter</h3><p><strong>I/O-bound work:</strong><span class="Apple-converted-space"> </span>When a thread performs I/O (network request, file read, database query), it releases the GIL while waiting. Other threads can execute during this time.</p><pre><code class="language-python">import threading
import requests

def fetch(url):
    return requests.get(url)  # GIL released during network wait

# 10 threads making HTTP requests: truly concurrent I/O
threads = [threading.Thread(target=fetch, args=(url,)) for url in urls]
# This IS faster than sequential because threads release GIL during I/O
</code></pre><p><strong>C extensions:</strong><span class="Apple-converted-space"> </span>NumPy, pandas, and other C extensions release the GIL when doing computation in C. This is why NumPy matrix multiplication fully utilizes all cores despite the GIL.</p><pre><code class="language-python">import numpy as np
# This uses all cores — NumPy releases the GIL during C computation
result = np.dot(large_matrix_a, large_matrix_b)
</code></pre><h3>How to achieve true parallelism</h3><p><strong>Option 1: multiprocessing</strong><span class="Apple-converted-space"> </span>— separate processes, each with its own Python interpreter and GIL:</p><pre><code class="language-python">from multiprocessing import Pool

def cpu_intensive(n):
    return sum(i*i for i in range(n))

with Pool(4) as pool:  # 4 worker processes
    results = pool.map(cpu_intensive, [10_000_000] * 4)
# Each process has its own GIL — true parallelism
</code></pre><p>Cost: inter-process communication overhead (data must be serialized/pickled to pass between processes), higher memory usage (each process has its own memory space).</p><p><strong>Option 2: asyncio</strong><span class="Apple-converted-space"> </span>— for I/O-bound concurrency without threads:</p><pre><code class="language-python">import asyncio
import aiohttp

async def fetch(session, url):
    async with session.get(url) as response:
        return await response.text()

async def main():
    async with aiohttp.ClientSession() as session:
        tasks = [fetch(session, url) for url in urls]
        results = await asyncio.gather(*tasks)
# Single thread, cooperative multitasking — no GIL issues because there's only one thread
</code></pre><p><strong>Option 3: C extensions that release the GIL</strong><span class="Apple-converted-space"> </span>— for numerical work, use NumPy/Cython/C libraries.</p><p><strong>Option 4: subinterpreters</strong><span class="Apple-converted-space"> </span>(Python 3.12+) — experimental feature allowing multiple interpreters in one process, each with its own GIL.</p><h3>Java/C# Parallel</h3><p>Neither Java nor C# have a GIL. Their garbage collectors are designed to be thread-safe without requiring a global lock. This means:</p><pre><code class="language-java">// Java: true multithreading, both threads run simultaneously on different cores
ExecutorService executor = Executors.newFixedThreadPool(4);
executor.submit(() -&gt; cpuIntensiveWork());  // runs on core 1
executor.submit(() -&gt; cpuIntensiveWork());  // runs on core 2 simultaneously
</code></pre><pre><code class="language-csharp">// C#: true multithreading
Parallel.For(0, 1000000, i =&gt; {
    // Truly parallel across all cores
    ComputeIntensive(i);
});
</code></pre><p>In Java/C#, you handle thread safety yourself (synchronized blocks, locks, concurrent collections, volatile fields). The trade-off: more power but more responsibility — data races, deadlocks, and memory visibility issues are your problem.</p><p>In Python, the GIL makes single-threaded code simpler (no need to worry about data races on Python objects) but limits CPU parallelism to multiprocessing (which is heavier-weight).</p><h3>Key takeaway for interviews</h3><p>"The GIL means Python threading doesn't help for CPU-bound parallelism, but it's fine for I/O-bound concurrency. For CPU parallelism, I use multiprocessing or offload to C extensions. Coming from Java/C# where I had true multithreading, the main difference is that Python forces you to think about process-level parallelism for CPU work. In a trading system context, this means I'd use asyncio for handling many concurrent network connections (market data feeds, API calls) and multiprocessing or NumPy for computational work."</p><hr><h2>3. Threading vs. Multiprocessing vs. Asyncio</h2><h3>Threading</h3><pre><code class="language-python">import threading
import time

def worker(name, duration):
    print(f"{name} starting")
    time.sleep(duration)  # simulates I/O — GIL released
    print(f"{name} done")

threads = [
    threading.Thread(target=worker, args=(f"Thread-{i}", 2))
    for i in range(5)
]
for t in threads:
    t.start()
for t in threads:
    t.join()
# All 5 complete in ~2 seconds (concurrent I/O)
</code></pre><p><strong>When to use:</strong><span class="Apple-converted-space"> </span>I/O-bound tasks with moderate concurrency (tens to hundreds of concurrent operations). Reading from databases, calling APIs, processing messages from a queue where each message requires some network call.</p><p><strong>Thread safety in Python:</strong><span class="Apple-converted-space"> </span>Even with the GIL, you still need locks for compound operations:</p><pre><code class="language-python">import threading

counter = 0
lock = threading.Lock()

def increment():
    global counter
    for _ in range(1_000_000):
        with lock:
            counter += 1  # counter += 1 is NOT atomic (it's LOAD, ADD, STORE)
</code></pre><p>The GIL can release between any two bytecode instructions.<span class="Apple-converted-space"> </span><code>counter += 1</code><span class="Apple-converted-space"> </span>compiles to multiple bytecodes (LOAD_GLOBAL, LOAD_CONST, BINARY_ADD, STORE_GLOBAL), so another thread can interleave.</p><p><strong>Java parallel:</strong><span class="Apple-converted-space"> </span><code>java.util.concurrent.ExecutorService</code>,<span class="Apple-converted-space"> </span><code>CompletableFuture</code>, thread pools. Java threads are true OS threads with true parallelism. Java's<span class="Apple-converted-space"> </span><code>synchronized</code><span class="Apple-converted-space"> </span>keyword and<span class="Apple-converted-space"> </span><code>java.util.concurrent</code><span class="Apple-converted-space"> </span>package provide rich threading primitives.</p><p><strong>C# parallel:</strong><span class="Apple-converted-space"> </span><code>Task</code>,<span class="Apple-converted-space"> </span><code>ThreadPool</code>,<span class="Apple-converted-space"> </span><code>Parallel.For</code>. C#'s<span class="Apple-converted-space"> </span><code>async/await</code><span class="Apple-converted-space"> </span>looks like Python's but runs on actual thread pool threads (truly parallel).<span class="Apple-converted-space"> </span><code>lock</code><span class="Apple-converted-space"> </span>keyword equivalent to Python's<span class="Apple-converted-space"> </span><code>threading.Lock()</code>.</p><h3>Multiprocessing</h3><pre><code class="language-python">from multiprocessing import Pool, Queue, Process
import os

def compute(n):
    """CPU-intensive work — each process gets its own GIL"""
    print(f"Process {os.getpid()} computing")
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
</code></pre><p><strong>Key considerations:</strong></p><ul><li>Data must be<span class="Apple-converted-space"> </span><strong>serialized</strong><span class="Apple-converted-space"> </span>(pickled) to pass between processes. Large objects are expensive to transfer. This is unlike Java/C# where threads share heap memory directly.</li><li>Each process has its own memory space — changes in one process don't affect another (no shared state by default).</li><li>For shared state: use<span class="Apple-converted-space"> </span><code>multiprocessing.Value</code>,<span class="Apple-converted-space"> </span><code>multiprocessing.Array</code>, or<span class="Apple-converted-space"> </span><code>multiprocessing.Manager</code><span class="Apple-converted-space"> </span>— these use shared memory or socket-based proxies.</li><li>Higher overhead than threading (process creation is expensive). Use process pools to amortize creation cost.</li></ul><p><strong>When to use:</strong><span class="Apple-converted-space"> </span>CPU-bound parallelism. Data processing, mathematical computation, backtesting multiple trading strategies simultaneously.</p><p><strong>Java parallel:</strong><span class="Apple-converted-space"> </span>There's no direct equivalent because Java doesn't need it — Java threads already provide CPU parallelism. The closest Java concept is using separate JVM processes (unusual) or<span class="Apple-converted-space"> </span><code>ProcessBuilder</code><span class="Apple-converted-space"> </span>for launching subprocesses.</p><p><strong>C# parallel:</strong><span class="Apple-converted-space"> </span>Same —<span class="Apple-converted-space"> </span><code>Parallel.For</code>,<span class="Apple-converted-space"> </span><code>Task.Run</code>, and PLINQ provide true CPU parallelism without needing separate processes.</p><h3>Asyncio</h3><p>This is the most conceptually different paradigm if you're coming from Java/C#.</p><pre><code class="language-python">import asyncio

async def fetch_market_data(symbol: str) -&gt; dict:
    """Simulates fetching market data — non-blocking I/O"""
    print(f"Fetching {symbol}...")
    await asyncio.sleep(0.1)  # simulates network I/O
    return {"symbol": symbol, "price": 100.0}

async def process_symbols(symbols: list[str]):
    """Fetch all symbols concurrently"""
    tasks = [fetch_market_data(s) for s in symbols]
    results = await asyncio.gather(*tasks)  # all run concurrently
    return results

# Entry point
async def main():
    symbols = ["AAPL", "GOOGL", "MSFT", "AMZN", "TSLA"]
    results = await process_symbols(symbols)
    # 5 fetches complete in ~0.1s total (not 0.5s)

asyncio.run(main())
</code></pre><p><strong>How asyncio works under the hood:</strong></p><p>There's a single thread running an<span class="Apple-converted-space"> </span><strong>event loop</strong>. The event loop maintains a queue of coroutines (tasks). When a coroutine hits an<span class="Apple-converted-space"> </span><code>await</code>, it suspends itself and returns control to the event loop. The event loop then runs another ready coroutine. When the awaited I/O completes, the event loop resumes the original coroutine.</p><p>This is<span class="Apple-converted-space"> </span><strong>cooperative multitasking</strong><span class="Apple-converted-space"> </span>— coroutines voluntarily yield control at<span class="Apple-converted-space"> </span><code>await</code><span class="Apple-converted-space"> </span>points. If a coroutine does CPU-intensive work without awaiting, it blocks the entire event loop:</p><pre><code class="language-python">async def bad_coroutine():
    # This blocks the ENTIRE event loop — no other coroutine can run
    result = sum(x**2 for x in range(10_000_000))  # CPU-bound, no await
    return result

async def good_coroutine():
    # Offload CPU work to a thread pool to avoid blocking the loop
    loop = asyncio.get_event_loop()
    result = await loop.run_in_executor(None, cpu_intensive_function)
    return result
</code></pre><p><strong>Key asyncio concepts:</strong></p><pre><code class="language-python"># Coroutine: defined with async def, must be awaited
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
</code></pre><p><strong>When to use:</strong><span class="Apple-converted-space"> </span>High-concurrency I/O-bound systems — managing thousands of connections, WebSocket servers, event-driven architectures, handling market data feeds from multiple sources simultaneously.</p><p><strong>Java parallel:</strong><span class="Apple-converted-space"> </span>Java's<span class="Apple-converted-space"> </span><code>CompletableFuture</code><span class="Apple-converted-space"> </span>is somewhat similar conceptually but runs on a thread pool (true parallelism). Java's Project Loom (virtual threads, introduced in Java 21) is the closest equivalent to asyncio — lightweight threads that suspend on I/O without blocking OS threads. Java's older<span class="Apple-converted-space"> </span><code>NIO</code><span class="Apple-converted-space"> </span>with<span class="Apple-converted-space"> </span><code>Selector</code><span class="Apple-converted-space"> </span>is the lower-level equivalent of asyncio's event loop.</p><pre><code class="language-java">// Java CompletableFuture (somewhat similar)
CompletableFuture&lt;String&gt; future1 = CompletableFuture.supplyAsync(() -&gt; fetchData("AAPL"));
CompletableFuture&lt;String&gt; future2 = CompletableFuture.supplyAsync(() -&gt; fetchData("GOOGL"));
CompletableFuture.allOf(future1, future2).join();  // like asyncio.gather

// Java 21 Virtual Threads (closest to asyncio philosophy)
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -&gt; fetchData("AAPL"));  // lightweight, suspends on I/O
}
</code></pre><p><strong>C# parallel:</strong><span class="Apple-converted-space"> </span>C#'s<span class="Apple-converted-space"> </span><code>async/await</code><span class="Apple-converted-space"> </span>is the most similar syntactically, but with a crucial difference — C#'s<span class="Apple-converted-space"> </span><code>await</code><span class="Apple-converted-space"> </span>can resume on any thread pool thread (true parallelism), while Python's<span class="Apple-converted-space"> </span><code>await</code><span class="Apple-converted-space"> </span>always resumes on the same event loop thread. C#'s<span class="Apple-converted-space"> </span><code>Task.WhenAll</code><span class="Apple-converted-space"> </span>is equivalent to<span class="Apple-converted-space"> </span><code>asyncio.gather</code>.</p><pre><code class="language-csharp">// C# — almost identical syntax but runs on thread pool
async Task&lt;MarketData&gt; FetchMarketDataAsync(string symbol) {
    var response = await httpClient.GetAsync($"/api/{symbol}");
    return await response.Content.ReadAsAsync&lt;MarketData&gt;();
}

// Concurrent execution
var tasks = symbols.Select(s =&gt; FetchMarketDataAsync(s));
var results = await Task.WhenAll(tasks);  // like asyncio.gather
</code></pre><h3>Decision Matrix</h3>
Scenario | Use | Why
-- | -- | --
10 concurrent HTTP calls | asyncio or threading | I/O-bound, moderate concurrency
10,000 concurrent WebSocket connections | asyncio | Threading can't scale to 10K threads
Processing 1M market data records | multiprocessing | CPU-bound, need true parallelism
Watching 5 files for changes | threading | Simple I/O, low concurrency, easiest to implement
Building a market data gateway | asyncio | Many concurrent connections, event-driven
Backtesting 100 strategies | multiprocessing | CPU-bound independent tasks

<hr><h2>4. Python's Data Model (Dunder Methods)</h2><h3>The concept</h3><p>Python's "data model" is the set of special methods (double-underscore or "dunder" methods) that let you hook into the language's behavior. When you write<span class="Apple-converted-space"> </span><code>len(obj)</code>, Python calls<span class="Apple-converted-space"> </span><code>obj.__len__()</code>. When you write<span class="Apple-converted-space"> </span><code>obj[key]</code>, Python calls<span class="Apple-converted-space"> </span><code>obj.__getitem__(key)</code>. This is how Python achieves "everything is an object" while still having clean syntax.</p><p>This is Python's equivalent of Java interfaces and C# operator overloading, but far more pervasive.</p><h3>Key dunder methods by category</h3><p><strong>Object lifecycle:</strong></p><pre><code class="language-python">class Trade:
    def __init__(self, symbol: str, quantity: int, price: float):
        """Called after object creation to initialize it"""
        self.symbol = symbol
        self.quantity = quantity
        self.price = price
    
    def __new__(cls, *args, **kwargs):
        """Called to CREATE the object (before __init__). Rarely overridden.
        Use case: singletons, caching, immutable objects."""
        instance = super().__new__(cls)
        return instance
    
    def __del__(self):
        """Called when object is about to be garbage collected.
        NOT a reliable destructor — use context managers instead."""
        pass
    
    def __repr__(self):
        """Unambiguous string representation (for developers/debugging).
        Should ideally be valid Python that recreates the object."""
        return f"Trade('{self.symbol}', {self.quantity}, {self.price})"
    
    def __str__(self):
        """Human-readable string representation (for users/display)."""
        return f"{self.quantity} {self.symbol} @ {self.price}"
</code></pre><p><strong>Java/C# parallel:</strong><span class="Apple-converted-space"> </span><code>__init__</code><span class="Apple-converted-space"> </span>is like a Java/C# constructor.<span class="Apple-converted-space"> </span><code>__repr__</code><span class="Apple-converted-space"> </span>is like Java's<span class="Apple-converted-space"> </span><code>toString()</code><span class="Apple-converted-space"> </span>or C#'s<span class="Apple-converted-space"> </span><code>ToString()</code>. Java has no equivalent of<span class="Apple-converted-space"> </span><code>__new__</code><span class="Apple-converted-space"> </span>— object creation and initialization are a single step (constructor). C# has static factory methods as a pattern but no language-level equivalent.</p><p><strong>Comparison and hashing:</strong></p><pre><code class="language-python">class Trade:
    def __eq__(self, other):
        """Equality comparison: trade1 == trade2"""
        if not isinstance(other, Trade):
            return NotImplemented
        return (self.symbol == other.symbol and 
                self.quantity == other.quantity and 
                self.price == other.price)
    
    def __hash__(self):
        """Must be consistent with __eq__. 
        Objects that compare equal must have the same hash.
        If you define __eq__, you MUST define __hash__ (or set it to None)."""
        return hash((self.symbol, self.quantity, self.price))
    
    def __lt__(self, other):
        """Less than: trade1 &lt; trade2. Enables sorting."""
        return self.price &lt; other.price
    
    # __le__, __gt__, __ge__ can be auto-generated with @functools.total_ordering
</code></pre><p><strong>Java parallel:</strong><span class="Apple-converted-space"> </span><code>equals()</code><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><code>hashCode()</code><span class="Apple-converted-space"> </span>— same contract (equal objects must have same hashCode).<span class="Apple-converted-space"> </span><code>Comparable&lt;T&gt;.compareTo()</code><span class="Apple-converted-space"> </span>for ordering. Java enforces the equals/hashCode contract at the language convention level.</p><p><strong>C# parallel:</strong><span class="Apple-converted-space"> </span><code>Equals()</code>,<span class="Apple-converted-space"> </span><code>GetHashCode()</code>,<span class="Apple-converted-space"> </span><code>IComparable&lt;T&gt;</code>, and operator overloading (<code>operator ==</code>,<span class="Apple-converted-space"> </span><code>operator &lt;</code>). C# lets you overload operators directly with explicit syntax.</p><p><strong>Container emulation (making your object behave like a list/dict):</strong></p><pre><code class="language-python">class OrderBook:
    def __init__(self):
        self._orders = {}
    
    def __getitem__(self, key):
        """Enables: book['AAPL'] or book[0]"""
        return self._orders[key]
    
    def __setitem__(self, key, value):
        """Enables: book['AAPL'] = order"""
        self._orders[key] = value
    
    def __delitem__(self, key):
        """Enables: del book['AAPL']"""
        del self._orders[key]
    
    def __contains__(self, key):
        """Enables: 'AAPL' in book"""
        return key in self._orders
    
    def __len__(self):
        """Enables: len(book)"""
        return len(self._orders)
    
    def __iter__(self):
        """Enables: for order in book:"""
        return iter(self._orders)
</code></pre><p><strong>Java parallel:</strong><span class="Apple-converted-space"> </span>Implement interfaces like<span class="Apple-converted-space"> </span><code>List&lt;E&gt;</code>,<span class="Apple-converted-space"> </span><code>Map&lt;K,V&gt;</code>,<span class="Apple-converted-space"> </span><code>Iterable&lt;T&gt;</code>. In Java, you implement<span class="Apple-converted-space"> </span><code>get()</code>,<span class="Apple-converted-space"> </span><code>put()</code>,<span class="Apple-converted-space"> </span><code>size()</code>,<span class="Apple-converted-space"> </span><code>iterator()</code><span class="Apple-converted-space"> </span>methods. The key difference: Java uses named interfaces (explicit contract), Python uses duck typing (if it has<span class="Apple-converted-space"> </span><code>__getitem__</code>, it's subscriptable).</p><p><strong>C# parallel:</strong><span class="Apple-converted-space"> </span>Implement<span class="Apple-converted-space"> </span><code>IEnumerable&lt;T&gt;</code>,<span class="Apple-converted-space"> </span><code>ICollection&lt;T&gt;</code>, or use indexers (<code>this[int index]</code>). C# indexers are the direct equivalent of<span class="Apple-converted-space"> </span><code>__getitem__</code>/<code>__setitem__</code>.</p><p><strong>Callable objects:</strong></p><pre><code class="language-python">class RetryPolicy:
    def __init__(self, max_retries: int, backoff: float):
        self.max_retries = max_retries
        self.backoff = backoff
    
    def __call__(self, func):
        """Makes the instance callable: policy(some_function)
        This is how class-based decorators work."""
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
</code></pre><p><strong>Java parallel:</strong><span class="Apple-converted-space"> </span>No direct equivalent. Java uses functional interfaces (<code>Callable&lt;T&gt;</code>,<span class="Apple-converted-space"> </span><code>Runnable</code>,<span class="Apple-converted-space"> </span><code>Function&lt;T,R&gt;</code>) and lambdas, but objects aren't "callable" in the same sense. The closest is a class implementing<span class="Apple-converted-space"> </span><code>Function&lt;T,R&gt;</code><span class="Apple-converted-space"> </span>with an<span class="Apple-converted-space"> </span><code>apply()</code><span class="Apple-converted-space"> </span>method.</p><p><strong>C# parallel:</strong><span class="Apple-converted-space"> </span>Delegates and the<span class="Apple-converted-space"> </span><code>Func&lt;&gt;</code><span class="Apple-converted-space"> </span>type. Also, overloading the<span class="Apple-converted-space"> </span><code>()</code><span class="Apple-converted-space"> </span>operator isn't possible in C#, but you can use<span class="Apple-converted-space"> </span><code>Invoke()</code><span class="Apple-converted-space"> </span>or delegate syntax.</p><p><strong>Attribute access control:</strong></p><pre><code class="language-python">class LazyConfig:
    def __getattr__(self, name):
        """Called when normal attribute lookup fails.
        NOT called if attribute exists in __dict__ or class."""
        # Could load from config file, database, etc.
        raise AttributeError(f"No config value: {name}")
    
    def __setattr__(self, name, value):
        """Called on EVERY attribute assignment."""
        # Could validate, log, or intercept
        super().__setattr__(name, value)
    
    def __getattribute__(self, name):
        """Called on EVERY attribute access (even successful ones).
        Be careful — infinite recursion is easy here."""
        # Logging, access control, etc.
        return super().__getattribute__(name)
</code></pre><p><strong>Java parallel:</strong><span class="Apple-converted-space"> </span>No direct equivalent for intercepting attribute access. Java uses getter/setter methods by convention. For dynamic behavior, use<span class="Apple-converted-space"> </span><code>java.lang.reflect.Proxy</code><span class="Apple-converted-space"> </span>or bytecode manipulation (Lombok, AOP).</p><p><strong>C# parallel:</strong><span class="Apple-converted-space"> </span>Properties with<span class="Apple-converted-space"> </span><code>get</code>/<code>set</code><span class="Apple-converted-space"> </span>accessors. For dynamic behavior,<span class="Apple-converted-space"> </span><code>DynamicObject</code><span class="Apple-converted-space"> </span>with<span class="Apple-converted-space"> </span><code>TryGetMember</code>/<code>TrySetMember</code><span class="Apple-converted-space"> </span>is the closest equivalent to<span class="Apple-converted-space"> </span><code>__getattr__</code>/<code>__setattr__</code>.</p><hr><h2>5. Generators and Iterators</h2><h3>The Iterator Protocol</h3><p>In Python, iteration is based on two methods:<span class="Apple-converted-space"> </span><code>__iter__()</code><span class="Apple-converted-space"> </span>(returns the iterator object) and<span class="Apple-converted-space"> </span><code>__next__()</code><span class="Apple-converted-space"> </span>(returns the next value, raises<span class="Apple-converted-space"> </span><code>StopIteration</code><span class="Apple-converted-space"> </span>when exhausted).</p><pre><code class="language-python">class MarketDataStream:
    """Manual iterator — the verbose way"""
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
for symbol in MarketDataStream(["AAPL", "GOOGL", "MSFT"]):
    print(symbol)
</code></pre><p><strong>Java parallel:</strong><span class="Apple-converted-space"> </span><code>Iterator&lt;E&gt;</code><span class="Apple-converted-space"> </span>interface with<span class="Apple-converted-space"> </span><code>hasNext()</code><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><code>next()</code><span class="Apple-converted-space"> </span>methods.<span class="Apple-converted-space"> </span><code>Iterable&lt;E&gt;</code><span class="Apple-converted-space"> </span>interface with<span class="Apple-converted-space"> </span><code>iterator()</code>method (enables for-each loop). Very similar concept but Java requires explicit<span class="Apple-converted-space"> </span><code>hasNext()</code><span class="Apple-converted-space"> </span>check rather than exception-based termination.</p><p><strong>C# parallel:</strong><span class="Apple-converted-space"> </span><code>IEnumerator&lt;T&gt;</code><span class="Apple-converted-space"> </span>with<span class="Apple-converted-space"> </span><code>MoveNext()</code><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><code>Current</code>.<span class="Apple-converted-space"> </span><code>IEnumerable&lt;T&gt;</code><span class="Apple-converted-space"> </span>with<span class="Apple-converted-space"> </span><code>GetEnumerator()</code>. The<span class="Apple-converted-space"> </span><code>foreach</code>loop uses these under the hood. C#'s<span class="Apple-converted-space"> </span><code>yield return</code><span class="Apple-converted-space"> </span>(discussed below) is directly inspired by the same concept as Python generators.</p><h3>Generators — the elegant way</h3><p>A generator function uses<span class="Apple-converted-space"> </span><code>yield</code><span class="Apple-converted-space"> </span>instead of<span class="Apple-converted-space"> </span><code>return</code>. When called, it returns a generator object (an iterator) without executing the body. The body executes lazily — one<span class="Apple-converted-space"> </span><code>yield</code><span class="Apple-converted-space"> </span>at a time.</p><pre><code class="language-python">def market_data_stream(symbols: list[str]):
    """Generator function — much simpler than manual iterator"""
    for symbol in symbols:
        yield symbol

# Same usage:
for symbol in market_data_stream(["AAPL", "GOOGL", "MSFT"]):
    print(symbol)
</code></pre><p><strong>Why generators matter for large data:</strong></p><pre><code class="language-python"># BAD: loads entire file into memory
def read_all_trades(filename):
    with open(filename) as f:
        return [parse_trade(line) for line in f]  # 10GB file → 10GB+ in memory

# GOOD: processes one line at a time
def read_trades(filename):
    with open(filename) as f:
        for line in f:
            yield parse_trade(line)  # only one trade in memory at a time

# Process 10 million trades in constant memory:
for trade in read_trades("trades.csv"):
    process(trade)
</code></pre><p><strong>Pipeline composition — the real power:</strong></p><pre><code class="language-python">def read_lines(filename):
    """Stage 1: read raw lines"""
    with open(filename) as f:
        for line in f:
            yield line.strip()

def parse_trades(lines):
    """Stage 2: parse into Trade objects"""
    for line in lines:
        yield Trade.from_csv(line)

def filter_large(trades, threshold=10000):
    """Stage 3: filter"""
    for trade in trades:
        if trade.quantity &gt; threshold:
            yield trade

def calculate_notional(trades):
    """Stage 4: transform"""
    for trade in trades:
        yield trade.quantity * trade.price

# Compose pipeline — nothing executes until we iterate!
pipeline = calculate_notional(
    filter_large(
        parse_trades(
            read_lines("trades.csv")
        )
    )
)

# Only now does execution begin, one item at a time through the entire pipeline:
total = sum(pipeline)  # constant memory regardless of file size
</code></pre><p><strong>Generator expressions (inline generators):</strong></p><pre><code class="language-python"># List comprehension: creates full list in memory
squares = [x**2 for x in range(10_000_000)]  # ~80MB

# Generator expression: lazy, constant memory
squares = (x**2 for x in range(10_000_000))  # ~100 bytes!
total = sum(squares)  # items generated one at a time
</code></pre><p><strong><code>yield from</code><span class="Apple-converted-space"> </span>— delegating to sub-generators:</strong></p><pre><code class="language-python">def read_multiple_files(filenames):
    for filename in filenames:
        yield from read_trades(filename)  # delegates to each sub-generator

# Equivalent to:
def read_multiple_files(filenames):
    for filename in filenames:
        for trade in read_trades(filename):
            yield trade
</code></pre><p><strong>Generators as coroutines (advanced —<span class="Apple-converted-space"> </span><code>send()</code><span class="Apple-converted-space"> </span>and bidirectional communication):</strong></p><pre><code class="language-python">def running_average():
    """Generator that maintains state and accepts input"""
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
</code></pre><p>This bidirectional communication is the foundation of Python's asyncio (coroutines are generators under the hood).</p><p><strong>Java parallel:</strong><span class="Apple-converted-space"> </span>Java's<span class="Apple-converted-space"> </span><code>Stream&lt;T&gt;</code><span class="Apple-converted-space"> </span>API is conceptually similar (lazy, pipeline-based, operates on one element at a time):</p><pre><code class="language-java">// Java Streams — similar lazy pipeline concept
Files.lines(Path.of("trades.csv"))  // lazy line reading
    .map(Trade::fromCsv)            // lazy parsing
    .filter(t -&gt; t.getQuantity() &gt; 10000)  // lazy filtering
    .mapToDouble(t -&gt; t.getQuantity() * t.getPrice())
    .sum();
</code></pre><p>But Java Streams are single-use (can't iterate twice) and don't support bidirectional communication. Java has no<span class="Apple-converted-space"> </span><code>yield</code>keyword.</p><p><strong>C# parallel:</strong><span class="Apple-converted-space"> </span>C#'s<span class="Apple-converted-space"> </span><code>yield return</code><span class="Apple-converted-space"> </span>is the direct equivalent:</p><pre><code class="language-csharp">// C# — almost identical concept
IEnumerable&lt;Trade&gt; ReadTrades(string filename) {
    foreach (var line in File.ReadLines(filename)) {
        yield return Trade.FromCsv(line);  // lazy, one at a time
    }
}

// LINQ provides the pipeline composition:
var total = ReadTrades("trades.csv")
    .Where(t =&gt; t.Quantity &gt; 10000)
    .Sum(t =&gt; t.Quantity * t.Price);
</code></pre><p>C#'s<span class="Apple-converted-space"> </span><code>yield return</code><span class="Apple-converted-space"> </span>+ LINQ is the most equivalent system to Python generators + pipeline composition.</p><hr><h2>6. Context Managers</h2><h3>The concept</h3><p>Context managers manage resource lifecycle — setup and teardown — guaranteeing cleanup even if exceptions occur. The<span class="Apple-converted-space"> </span><code>with</code><span class="Apple-converted-space"> </span>statement calls<span class="Apple-converted-space"> </span><code>__enter__()</code><span class="Apple-converted-space"> </span>on entry and<span class="Apple-converted-space"> </span><code>__exit__()</code><span class="Apple-converted-space"> </span>on exit (including exception exit).</p><pre><code class="language-python"># Basic usage — file handling
with open("trades.csv") as f:
    data = f.read()
# f.close() is GUARANTEED to be called, even if exception occurs in the block
</code></pre><h3>Implementing context managers</h3><p><strong>Class-based (full control):</strong></p><pre><code class="language-python">class DatabaseConnection:
    def __init__(self, connection_string: str):
        self.connection_string = connection_string
        self.conn = None
    
    def __enter__(self):
        """Setup: acquire resource"""
        self.conn = db.connect(self.connection_string)
        return self.conn  # this is what 'as' binds to
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        """Teardown: release resource
        
        Args:
            exc_type: exception class (None if no exception)
            exc_val: exception instance
            exc_tb: traceback
        
        Returns:
            True to suppress the exception, False/None to propagate it
        """
        if self.conn:
            if exc_type is not None:
                self.conn.rollback()  # rollback on error
            else:
                self.conn.commit()    # commit on success
            self.conn.close()
        return False  # don't suppress exceptions

# Usage:
with DatabaseConnection("postgresql://...") as conn:
    conn.execute("INSERT INTO trades ...")
    # If exception: rollback + close
    # If success: commit + close
</code></pre><p><strong>Generator-based (simpler for most cases):</strong></p><pre><code class="language-python">from contextlib import contextmanager

@contextmanager
def timer(operation_name: str):
    """Measure execution time"""
    start = time.perf_counter()
    yield  # code inside 'with' block executes here
    elapsed = time.perf_counter() - start
    print(f"{operation_name}: {elapsed:.3f}s")

# Usage:
with timer("market data processing"):
    process_market_data()

@contextmanager
def temporary_directory():
    """Create temp dir, ensure cleanup"""
    dirpath = tempfile.mkdtemp()
    try:
        yield dirpath  # provide the path to the with block
    finally:
        shutil.rmtree(dirpath)  # cleanup even if exception

with temporary_directory() as tmpdir:
    # work with tmpdir...
    pass  # tmpdir is deleted after this block
</code></pre><p><strong>Real-world patterns in trading systems:</strong></p><pre><code class="language-python">@contextmanager
def market_data_subscription(symbols: list[str]):
    """Subscribe to market data, ensure unsubscription"""
    subscription = market_data_client.subscribe(symbols)
    try:
        yield subscription
    finally:
        subscription.unsubscribe()
        subscription.close()

@contextmanager
def trading_session():
    """Manage trading session lifecycle"""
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
    """Disable GC during critical section (market data processing hot path)"""
    gc.disable()
    try:
        yield
    finally:
        gc.enable()
        gc.collect()
</code></pre><p><strong>Nested and combined context managers:</strong></p><pre><code class="language-python"># Multiple contexts:
with open("input.csv") as infile, open("output.csv", "w") as outfile:
    for line in infile:
        outfile.write(process(line))

# contextlib.ExitStack for dynamic number of context managers:
from contextlib import ExitStack

with ExitStack() as stack:
    files = [stack.enter_context(open(f)) for f in filenames]
    # all files guaranteed to close when block exits
</code></pre><p><strong>Java parallel:</strong><span class="Apple-converted-space"> </span>Java's try-with-resources is the equivalent:</p><pre><code class="language-java">// Java — AutoCloseable interface + try-with-resources
try (Connection conn = dataSource.getConnection();
     PreparedStatement stmt = conn.prepareStatement(sql)) {
    stmt.executeUpdate();
}
// conn and stmt are closed automatically
</code></pre><p>Java's<span class="Apple-converted-space"> </span><code>AutoCloseable</code><span class="Apple-converted-space"> </span>interface has a single<span class="Apple-converted-space"> </span><code>close()</code><span class="Apple-converted-space"> </span>method — simpler than Python's<span class="Apple-converted-space"> </span><code>__enter__</code>/<code>__exit__</code><span class="Apple-converted-space"> </span>but less flexible (no exception information, no ability to suppress exceptions, no separate enter/exit logic).</p><p><strong>C# parallel:</strong><span class="Apple-converted-space"> </span>C#'s<span class="Apple-converted-space"> </span><code>IDisposable</code><span class="Apple-converted-space"> </span>+<span class="Apple-converted-space"> </span><code>using</code><span class="Apple-converted-space"> </span>statement:</p><pre><code class="language-csharp">// C# — IDisposable + using
using (var conn = new SqlConnection(connectionString)) {
    conn.Open();
    // use connection
}
// conn.Dispose() called automatically

// C# 8.0 using declaration (scoped to containing block):
using var conn = new SqlConnection(connectionString);
// disposed at end of enclosing scope
</code></pre><p>Like Java, C#'s<span class="Apple-converted-space"> </span><code>IDisposable.Dispose()</code><span class="Apple-converted-space"> </span>is simpler — just cleanup, no enter logic, no exception handling control. Python's context managers are more powerful: you get setup + teardown + exception information + ability to suppress exceptions.</p><hr><h2>7. Decorators</h2><h3>The concept</h3><p>A decorator is a function that takes a function and returns a modified function. It's Python's way of implementing cross-cutting concerns (logging, timing, retry logic, authentication, caching) without modifying the original function.</p><pre><code class="language-python"># The @ syntax is just syntactic sugar:
@decorator
def function():
    pass

# Is exactly equivalent to:
def function():
    pass
function = decorator(function)
</code></pre><h3>Building decorators from scratch</h3><p><strong>Simple decorator (no arguments):</strong></p><pre><code class="language-python">import functools
import time

def timing(func):
    """Measure and log execution time"""
    @functools.wraps(func)  # preserves original function's name, docstring, etc.
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

@timing
def process_trades(trades):
    """Process a list of trades"""
    # ... processing logic ...
    return results

# process_trades is now actually the 'wrapper' function
# but functools.wraps makes it look like the original (name, docstring)
</code></pre><p><strong>Why<span class="Apple-converted-space"> </span><code>functools.wraps</code><span class="Apple-converted-space"> </span>matters:</strong><span class="Apple-converted-space"> </span>Without it,<span class="Apple-converted-space"> </span><code>process_trades.__name__</code><span class="Apple-converted-space"> </span>would be<span class="Apple-converted-space"> </span><code>"wrapper"</code><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><code>process_trades.__doc__</code><span class="Apple-converted-space"> </span>would be<span class="Apple-converted-space"> </span><code>None</code>. This breaks introspection, logging, and debugging.<span class="Apple-converted-space"> </span><code>@functools.wraps(func)</code>copies the original function's metadata to the wrapper.</p><p><strong>Decorator with arguments (decorator factory):</strong></p><pre><code class="language-python">def retry(max_attempts: int = 3, backoff_base: float = 0.1, 
          exceptions: tuple = (Exception,)):
    """Decorator factory — returns a decorator configured with these parameters"""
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
                    print(f"{func.__name__} attempt {attempt+1} failed: {e}. "
                          f"Retrying in {wait:.2f}s...")
                    time.sleep(wait)
        return wrapper
    return decorator

# Usage — note the parentheses: @retry() calls the factory, which returns the decorator
@retry(max_attempts=5, backoff_base=0.5, exceptions=(ConnectionError, TimeoutError))
def fetch_market_data(symbol: str):
    response = requests.get(f"https://api.example.com/data/{symbol}")
    response.raise_for_status()
    return response.json()
</code></pre><p>The three levels:<span class="Apple-converted-space"> </span><code>retry(...)</code><span class="Apple-converted-space"> </span>is a factory that returns<span class="Apple-converted-space"> </span><code>decorator</code>.<span class="Apple-converted-space"> </span><code>decorator(func)</code><span class="Apple-converted-space"> </span>is the actual decorator that returns<span class="Apple-converted-space"> </span><code>wrapper</code>.<span class="Apple-converted-space"> </span><code>wrapper(*args, **kwargs)</code><span class="Apple-converted-space"> </span>is what gets called instead of the original function.</p><p><strong>Class-based decorators:</strong></p><pre><code class="language-python">class RateLimiter:
    """Decorator as a class — useful when you need to maintain state"""
    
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
    """Rate-limited to 10 calls/second"""
    return requests.get(endpoint)
</code></pre><p><strong>Stacking decorators:</strong></p><pre><code class="language-python">@timing           # applied second (outermost)
@retry(max_attempts=3)  # applied first (innermost)
def fetch_data():
    pass

# Equivalent to:
# fetch_data = timing(retry(max_attempts=3)(fetch_data))
# Execution order: timing wrapper runs first, calls retry wrapper, which calls fetch_data
</code></pre><p><strong>Common real-world decorators:</strong></p><pre><code class="language-python"># Caching (memoization)
@functools.lru_cache(maxsize=1024)
def get_instrument_details(symbol: str) -&gt; dict:
    """Cached — expensive lookup only happens once per symbol"""
    return database.query(f"SELECT * FROM instruments WHERE symbol = '{symbol}'")

# Validation
def validate_types(**expected_types):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for name, expected in expected_types.items():
                if name in kwargs and not isinstance(kwargs[name], expected):
                    raise TypeError(f"{name} must be {expected.__name__}")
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
            logger.info(f"Calling {func.__name__} with args={args}, kwargs={kwargs}")
            try:
                result = func(*args, **kwargs)
                logger.info(f"{func.__name__} returned {result}")
                return result
            except Exception as e:
                logger.error(f"{func.__name__} raised {e}")
                raise
        return wrapper
    return decorator
</code></pre><p><strong>Java parallel:</strong><span class="Apple-converted-space"> </span>Java has no direct decorator equivalent. The closest patterns are:</p><ul><li><strong>Annotations + AOP (Aspect-Oriented Programming):</strong><span class="Apple-converted-space"> </span>Spring's<span class="Apple-converted-space"> </span><code>@Cacheable</code>,<span class="Apple-converted-space"> </span><code>@Retry</code>,<span class="Apple-converted-space"> </span><code>@Transactional</code>annotations use proxies/bytecode manipulation to wrap methods. The behavior is similar but the mechanism is completely different (runtime proxying vs. Python's function wrapping at definition time).</li><li><strong>Design patterns:</strong><span class="Apple-converted-space"> </span>Decorator pattern (GoF), proxy pattern. But these require interfaces and are verbose.</li></ul><pre><code class="language-java">// Java — no native decorator, use annotations + frameworks
@Cacheable("instruments")
@Retryable(maxAttempts = 3, backoff = @Backoff(delay = 100))
public InstrumentDetails getInstrumentDetails(String symbol) {
    return database.query(symbol);
}
</code></pre><p><strong>C# parallel:</strong><span class="Apple-converted-space"> </span>C# also lacks native decorators. Similar approaches to Java:</p><ul><li><strong>Attributes + middleware/AOP:</strong><span class="Apple-converted-space"> </span><code>[OutputCache]</code>, custom attributes with interceptors.</li><li>C# source generators (compile-time) can do some decorator-like things.</li><li>Delegate wrapping is the closest manual equivalent:</li></ul><pre><code class="language-csharp">// C# — manual decorator-like pattern
Func&lt;string, Task&lt;Data&gt;&gt; withRetry = Decorate.WithRetry(
    FetchData, maxRetries: 3, backoff: TimeSpan.FromMilliseconds(100)
);
</code></pre><p>Python decorators are far more elegant and idiomatic than Java/C# equivalents. This is a area where Python's functional nature and dynamic typing really shine.</p><hr><h2>8. Type Hints</h2><h3>The concept</h3><p>Python is dynamically typed — types are checked at runtime, not compile time. Type hints (introduced in Python 3.5, expanded since) add optional type annotations that are NOT enforced by the Python runtime but can be checked by external tools (mypy, pyright).</p><pre><code class="language-python"># Without type hints — what types are expected?
def calculate_pnl(trades, market_data):
    pass

# With type hints — clear contract
def calculate_pnl(trades: list[Trade], market_data: dict[str, float]) -&gt; float:
    pass
</code></pre><h3>Why they matter in production</h3><p>In a large trading platform codebase, type hints serve as machine-checkable documentation. When you have 50 services written by different people, type hints prevent entire categories of bugs (passing wrong argument types, accessing attributes that don't exist, returning unexpected types).</p><h3>Key typing constructs</h3><pre><code class="language-python">from typing import (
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
    """Any object with a 'price' attribute and 'get_market_value()' method"""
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
    print(data["symbol"])  # type checker knows this is str

# Literal (specific values)
def place_order(side: Literal["BUY", "SELL"], quantity: int) -&gt; None:
    pass
</code></pre><p><strong>Java parallel:</strong><span class="Apple-converted-space"> </span>Java has had generics since Java 5, but they're erased at runtime (type erasure). Java's type system is mandatory and compile-time enforced — you cannot compile Java code with type errors. Java interfaces are the equivalent of Python's<span class="Apple-converted-space"> </span><code>Protocol</code>, but require explicit implementation declaration (<code>implements Interface</code>).</p><pre><code class="language-java">// Java — types are mandatory and enforced at compile time
public float calculatePnl(List&lt;Trade&gt; trades, Map&lt;String, Float&gt; marketData) {
    return 0.0f;
}
</code></pre><p><strong>C# parallel:</strong><span class="Apple-converted-space"> </span>C# generics are reified (preserved at runtime, unlike Java). C#'s type system is also mandatory and enforced at compile time. C# interfaces require explicit implementation. C#'s<span class="Apple-converted-space"> </span><code>dynamic</code><span class="Apple-converted-space"> </span>type is the escape hatch (like Python's untyped variables).</p><pre><code class="language-csharp">// C# — types mandatory, generics reified (available at runtime)
public float CalculatePnl(List&lt;Trade&gt; trades, Dictionary&lt;string, float&gt; marketData) {
    return 0.0f;
}
</code></pre><p><strong>Key difference:</strong><span class="Apple-converted-space"> </span>In Python, type hints are OPTIONAL and NOT enforced at runtime. You can write<span class="Apple-converted-space"> </span><code>x: int = "hello"</code>and Python won't complain at runtime. You need to run a separate tool (mypy/pyright) to catch these. This is both a strength (flexibility, gradual adoption in legacy codebases) and a weakness (discipline required, incomplete coverage is common).</p><h3>Running type checking</h3><pre><code class="language-bash"># Install mypy
pip install mypy

# Check a file
mypy trading_system.py

# Check with strict mode (catches more issues)
mypy --strict trading_system.py

# Configuration in pyproject.toml
[tool.mypy]
python_version = "3.11"
strict = true
warn_return_any = true
</code></pre><hr><h2>9. Python Packaging and Dependency Management</h2><h3>The landscape</h3><p>Python's packaging ecosystem is notoriously complex compared to Java (Maven/Gradle) or C# (NuGet). Understanding it is important for production Python services.</p><p><strong>pip + requirements.txt (traditional):</strong></p><pre><code class="language-bash"># Install packages
pip install requests==2.31.0 numpy&gt;=1.24.0

# Freeze current environment
pip freeze &gt; requirements.txt

# Install from requirements
pip install -r requirements.txt
</code></pre><p>Problems: no lock file by default (non-deterministic builds), no distinction between direct and transitive dependencies, no virtual environment management built in.</p><p><strong>Virtual environments (isolation):</strong></p><pre><code class="language-bash"># Create isolated Python environment
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# Now pip install goes to .venv, not system Python
</code></pre><p>Every project should have its own venv. Without it, dependency conflicts between projects are inevitable.</p><p><strong>Poetry (modern — recommended for production):</strong></p><pre><code class="language-bash"># pyproject.toml defines project metadata and dependencies
[tool.poetry.dependencies]
python = "^3.11"
requests = "^2.31.0"
numpy = "^1.24.0"
pydantic = "^2.0"

[tool.poetry.group.dev.dependencies]
pytest = "^7.4"
mypy = "^1.5"
ruff = "^0.1"

# poetry.lock provides deterministic builds (like package-lock.json)
</code></pre><pre><code class="language-bash">poetry install          # install from lock file
poetry add requests     # add dependency
poetry run python app.py  # run within virtual env
poetry build            # create distributable package
</code></pre><p><strong>Docker for deployment (most common in trading firms):</strong></p><pre><code class="language-dockerfile">FROM python:3.11-slim
WORKDIR /app
COPY pyproject.toml poetry.lock ./
RUN pip install poetry &amp;&amp; poetry install --no-dev --no-root
COPY . .
CMD ["python", "-m", "trading_service"]
</code></pre><p><strong>Java parallel:</strong><span class="Apple-converted-space"> </span>Maven (<code>pom.xml</code>) or Gradle (<code>build.gradle</code>) — well-established, mature, deterministic. Central repository (Maven Central). Java's packaging is more standardized and less fragmented than Python's.</p><p><strong>C# parallel:</strong><span class="Apple-converted-space"> </span>NuGet (<code>*.csproj</code><span class="Apple-converted-space"> </span>file) — clean, integrated into the toolchain.<span class="Apple-converted-space"> </span><code>dotnet restore</code><span class="Apple-converted-space"> </span>is deterministic. C#'s packaging is the most streamlined of the three.</p><p>Python's packaging is the weakest of the three ecosystems, but Poetry + Docker largely solves the practical problems.</p><hr><h2>10. Profiling and Optimization</h2><h3>The approach</h3><p>Never optimize without measuring first. "Premature optimization is the root of all evil." Profile, identify the bottleneck, optimize that specific bottleneck, measure again.</p><p><strong>cProfile — function-level profiling:</strong></p><pre><code class="language-python">import cProfile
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
</code></pre><p><strong>line_profiler — line-by-line profiling:</strong></p><pre><code class="language-python"># Install: pip install line_profiler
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
</code></pre><p><strong>memory_profiler — memory usage per line:</strong></p><pre><code class="language-python"># Install: pip install memory_profiler
from memory_profiler import profile

@profile
def load_market_data():
    raw = read_file("data.csv")       # +500 MB
    parsed = parse_csv(raw)           # +200 MB (now 700 MB total)
    filtered = filter_active(parsed)  # +100 MB
    del raw, parsed                   # -700 MB (back to 100 MB)
    return filtered

# Run: python -m memory_profiler script.py
</code></pre><p><strong>py-spy — sampling profiler for production (no code modification):</strong></p><pre><code class="language-bash"># Attach to running process — zero overhead
py-spy top --pid 12345
py-spy record --pid 12345 -o profile.svg  # flame graph
</code></pre><p>This is invaluable for diagnosing issues in production without restarting or modifying the service.</p><h3>Common Python performance pitfalls and optimizations</h3><p><strong>String concatenation in loops:</strong></p><pre><code class="language-python"># BAD: O(n²) — creates new string each iteration
result = ""
for item in items:
    result += str(item)  # copies entire string each time

# GOOD: O(n)
result = "".join(str(item) for item in items)
</code></pre><p><strong>Using the right data structure:</strong></p><pre><code class="language-python"># BAD: O(n) membership test
if item in large_list:  # scans entire list
    pass

# GOOD: O(1) membership test
if item in large_set:  # hash lookup
    pass

# For frequent lookups, convert list to set:
valid_symbols = set(load_symbols())  # O(1) lookup
</code></pre><p><strong>Avoiding repeated attribute lookups in loops:</strong></p><pre><code class="language-python"># BAD: looks up 'append' on list object each iteration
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
</code></pre><p><strong>Using built-in functions (implemented in C):</strong></p><pre><code class="language-python"># BAD: Python loop
total = 0
for x in numbers:
    total += x

# GOOD: C implementation
total = sum(numbers)

# Similarly: min(), max(), sorted(), map(), filter() are all C-speed
</code></pre><p><strong>NumPy for numerical work:</strong></p><pre><code class="language-python">import numpy as np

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
</code></pre><p><strong><code>__slots__</code><span class="Apple-converted-space"> </span>for memory-intensive classes:</strong></p><pre><code class="language-python"># Normal class: each instance has a __dict__ (hash table) for attributes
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
</code></pre><p>Trade-off: can't add arbitrary attributes at runtime, complications with inheritance and pickling.</p><p><strong>dataclasses and NamedTuple for lightweight objects:</strong></p><pre><code class="language-python">from dataclasses import dataclass

@dataclass(slots=True, frozen=True)  # slots=True in Python 3.10+
class Trade:
    symbol: str
    quantity: int
    price: float
    timestamp: float

# frozen=True makes it immutable and hashable (can use in sets/dict keys)
# slots=True adds __slots__ automatically
</code></pre><p><strong>Java parallel:</strong><span class="Apple-converted-space"> </span>Java's profiling ecosystem includes JProfiler, async-profiler, JFR (Java Flight Recorder — built into the JVM). Java's JIT compiler automatically optimizes hot paths, inlines small methods, and eliminates dead code. Java's performance optimization is often about helping the JIT (small methods, avoiding polymorphic dispatch, using arrays over collections for hot paths).</p><p><strong>C# parallel:</strong><span class="Apple-converted-space"> </span>C#'s profiling includes dotnet-trace, PerfView, BenchmarkDotNet. C#'s optimization strategies include<span class="Apple-converted-space"> </span><code>Span&lt;T&gt;</code><span class="Apple-converted-space"> </span>(zero-allocation slicing),<span class="Apple-converted-space"> </span><code>stackalloc</code><span class="Apple-converted-space"> </span>(stack allocation),<span class="Apple-converted-space"> </span><code>ref struct</code><span class="Apple-converted-space"> </span>(stack-only types), struct vs class for small value objects. C#'s JIT (RyuJIT) performs similar optimizations to Java's HotSpot.</p><hr><h2>11. Advanced Topic: Metaclasses (Conceptual Understanding)</h2><p>You probably won't be asked to implement metaclasses in an interview, but understanding what they are demonstrates deep Python knowledge.</p><h3>The concept</h3><p>In Python, classes are objects too. Just as objects are instances of classes, classes are instances of metaclasses. The default metaclass is<span class="Apple-converted-space"> </span><code>type</code>.</p><pre><code class="language-python"># These are equivalent:
class MyClass:
    x = 1

MyClass = type('MyClass', (), {'x': 1})  # type is the metaclass, creating a class object
</code></pre><p>A metaclass controls class creation — it can modify the class before it's created, add methods, validate attributes, register classes, etc.</p><pre><code class="language-python">class SingletonMeta(type):
    """Metaclass that makes any class a singleton"""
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
</code></pre><p>Real-world uses: ORMs (Django's Model metaclass, SQLAlchemy), serialization frameworks, plugin systems, abstract base classes (ABCMeta).</p><p><strong>Java parallel:</strong><span class="Apple-converted-space"> </span>No direct equivalent. Java's class loading and reflection can do some of what metaclasses do, but not at definition time. Java annotations + annotation processors (compile-time) are the closest mechanism for modifying class behavior at creation.</p><p><strong>C# parallel:</strong><span class="Apple-converted-space"> </span>No direct equivalent. C# source generators (compile-time code generation) and reflection-based frameworks achieve similar goals but through completely different mechanisms.</p><hr><h2>12. Advanced Topic: Descriptors</h2><h3>The concept</h3><p>Descriptors are objects that define how attribute access works on other objects. They implement<span class="Apple-converted-space"> </span><code>__get__</code>,<span class="Apple-converted-space"> </span><code>__set__</code>, and/or<span class="Apple-converted-space"> </span><code>__delete__</code>. This is the mechanism underlying<span class="Apple-converted-space"> </span><code>property</code>,<span class="Apple-converted-space"> </span><code>staticmethod</code>,<span class="Apple-converted-space"> </span><code>classmethod</code>, and ORMs.</p><pre><code class="language-python">class ValidatedField:
    """Descriptor that validates values on assignment"""
    
    def __init__(self, min_value=None, max_value=None):
        self.min_value = min_value
        self.max_value = max_value
        self.name = None  # set by __set_name__
    
    def __set_name__(self, owner, name):
        """Called when the descriptor is assigned to a class attribute"""
        self.name = name
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self  # accessed on class, return descriptor itself
        return obj.__dict__.get(self.name)
    
    def __set__(self, obj, value):
        if self.min_value is not None and value &lt; self.min_value:
            raise ValueError(f"{self.name} must be &gt;= {self.min_value}, got {value}")
        if self.max_value is not None and value &gt; self.max_value:
            raise ValueError(f"{self.name} must be &lt;= {self.max_value}, got {value}")
        obj.__dict__[self.name] = value

class Order:
    quantity = ValidatedField(min_value=1, max_value=1_000_000)
    price = ValidatedField(min_value=0.0001)
    
    def __init__(self, symbol: str, quantity: int, price: float):
        self.symbol = symbol
        self.quantity = quantity  # goes through ValidatedField.__set__
        self.price = price        # goes through ValidatedField.__set__

order = Order("AAPL", 100, 150.0)   # works
order = Order("AAPL", -5, 150.0)    # raises ValueError
</code></pre><p><strong>How<span class="Apple-converted-space"> </span><code>property</code><span class="Apple-converted-space"> </span>works under the hood:</strong></p><pre><code class="language-python"># property is just a descriptor:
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
            raise AttributeError("can't set")
        self.fset(obj, value)
</code></pre><p><strong>Java parallel:</strong><span class="Apple-converted-space"> </span>Java doesn't have descriptors. Java uses getter/setter conventions (manually written or Lombok-generated). Validation is done in setter methods or with Bean Validation annotations (<code>@Min</code>,<span class="Apple-converted-space"> </span><code>@Max</code>,<span class="Apple-converted-space"> </span><code>@NotNull</code>). The mechanism is fundamentally different: Java validates imperatively in methods, Python validates declaratively through the descriptor protocol.</p><p><strong>C# parallel:</strong><span class="Apple-converted-space"> </span>C# properties with custom logic in getters/setters are the most direct equivalent:</p><pre><code class="language-csharp">private int _quantity;
public int Quantity {
    get =&gt; _quantity;
    set {
        if (value &lt; 1) throw new ArgumentException("Must be &gt;= 1");
        _quantity = value;
    }
}
</code></pre><p>But C# can't create reusable, composable "descriptor" objects that apply to any class like Python can. Each property's validation is defined inline.</p><hr><h2>13. Asyncio In-Depth (Critical for the Role)</h2><p>Since the QRT role involves monitoring, event-driven systems, and handling multiple data streams, asyncio knowledge is crucial.</p><h3>Event loop internals</h3><pre><code class="language-python">import asyncio

async def main():
    # The event loop is running here
    loop = asyncio.get_running_loop()
    print(f"Loop: {loop}")

asyncio.run(main())
# asyncio.run() creates a new event loop, runs main(), closes the loop
</code></pre><p>The event loop is essentially:</p><pre><code class="language-python"># Pseudocode of what the event loop does:
while tasks_exist:
    ready_tasks = poll_for_io_completions()  # select/epoll/kqueue
    for task in ready_tasks:
        task.resume()  # execute until next await
    run_scheduled_callbacks()
    check_timers()
</code></pre><h3>Practical patterns for production systems</h3><p><strong>Producer-consumer with asyncio.Queue:</strong></p><pre><code class="language-python">async def market_data_producer(queue: asyncio.Queue, symbols: list[str]):
    """Receives market data and puts it on the queue"""
    async with websockets.connect("wss://feed.example.com") as ws:
        await ws.send(json.dumps({"subscribe": symbols}))
        async for message in ws:
            data = json.loads(message)
            await queue.put(data)  # blocks if queue is full (backpressure!)

async def trade_signal_consumer(queue: asyncio.Queue):
    """Processes market data and generates signals"""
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
        tg.create_task(market_data_producer(queue, ["AAPL", "GOOGL"]))
        tg.create_task(trade_signal_consumer(queue))
        tg.create_task(trade_signal_consumer(queue))  # multiple consumers
</code></pre><p><strong>Timeout handling:</strong></p><pre><code class="language-python">async def fetch_with_timeout(url: str, timeout: float = 5.0):
    try:
        async with asyncio.timeout(timeout):  # Python 3.11+
            async with aiohttp.ClientSession() as session:
                async with session.get(url) as response:
                    return await response.json()
    except asyncio.TimeoutError:
        logger.warning(f"Timeout fetching {url}")
        return None
</code></pre><p><strong>Graceful shutdown:</strong></p><pre><code class="language-python">async def main():
    tasks = []
    tasks.append(asyncio.create_task(market_data_consumer()))
    tasks.append(asyncio.create_task(health_check_server()))
    tasks.append(asyncio.create_task(metrics_reporter()))
    
    # Handle shutdown signal
    loop = asyncio.get_running_loop()
    stop_event = asyncio.Event()
    
    def shutdown():
        logger.info("Shutdown signal received")
        stop_event.set()
    
    loop.add_signal_handler(signal.SIGTERM, shutdown)
    loop.add_signal_handler(signal.SIGINT, shutdown)
    
    # Wait for shutdown signal
    await stop_event.wait()
    
    # Graceful shutdown: cancel tasks, wait for them to finish
    for task in tasks:
        task.cancel()
    
    await asyncio.gather(*tasks, return_exceptions=True)
    logger.info("Clean shutdown complete")
</code></pre><p><strong>Mixing async and sync code:</strong></p><pre><code class="language-python">import asyncio
from concurrent.futures import ThreadPoolExecutor

# Running sync code from async context (offload to thread pool)
async def async_wrapper():
    loop = asyncio.get_running_loop()
    
    # Run blocking I/O in thread pool
    result = await loop.run_in_executor(
        None,  # default ThreadPoolExecutor
        blocking_database_call,
        "SELECT * FROM trades"
    )
    
    # Run CPU-intensive work in process pool
    with ProcessPoolExecutor() as pool:
        result = await loop.run_in_executor(pool, cpu_intensive_function, data)

# Running async code from sync context (less common, needed at boundaries)
def sync_entry_point():
    result = asyncio.run(async_main())  # creates new event loop
</code></pre><p><strong>Java parallel:</strong><span class="Apple-converted-space"> </span>Java's<span class="Apple-converted-space"> </span><code>CompletableFuture</code><span class="Apple-converted-space"> </span>chains and Project Loom (virtual threads) are the closest. Java's NIO Selector-based programming is the low-level equivalent. Java frameworks like Vert.x and Netty provide event-loop-based concurrency similar to asyncio.</p><p><strong>C# parallel:</strong><span class="Apple-converted-space"> </span>C#'s<span class="Apple-converted-space"> </span><code>async/await</code><span class="Apple-converted-space"> </span>+<span class="Apple-converted-space"> </span><code>Task</code><span class="Apple-converted-space"> </span>is syntactically the most similar but architecturally different — C# tasks run on the thread pool (multiple threads), while Python asyncio is single-threaded. C#'s<span class="Apple-converted-space"> </span><code>SynchronizationContext</code><span class="Apple-converted-space"> </span>controls where continuations run (similar to asyncio's event loop for UI frameworks).</p><hr><h2>Summary: What to Prioritize for Interview Prep</h2><p>Given your Java/C# background, here's where to focus your Python study time, ranked by likely interview importance for the QRT role:</p><p><strong>Must be able to discuss fluently:</strong><span class="Apple-converted-space"> </span>GIL and concurrency model, asyncio (event-driven systems), generators (efficient data processing), decorators (tooling and automation patterns), profiling (performance optimization), context managers (resource management).</p><p><strong>Must be able to write code demonstrating:</strong><span class="Apple-converted-space"> </span>Retry logic with decorators, async producer-consumer patterns, efficient data processing with generators, thread-safe code with proper locking, class design with<span class="Apple-converted-space"> </span><code>__slots__</code><span class="Apple-converted-space"> </span>and validation.</p><p><strong>Should understand conceptually:</strong><span class="Apple-converted-space"> </span>Memory model and GC behavior, type hints and mypy, packaging/dependency management, descriptors (how property works), metaclasses (what they are, when used).</p><p>The interview will likely combine conceptual questions ("explain the GIL") with practical coding ("write an async service that monitors these endpoints and alerts if latency exceeds a threshold"). Your Java/C# background means you understand the concepts — you just need to express them fluently in Python idioms.</p></div>

*Thinking...*

> The user is asking me to elaborate on three sections that were apparently part of a previous conversation:
> 1. Trading Domain Knowledge - Q&A format, need more detail
> 2. Distributed Systems Concepts - need more detail and practical use cases
> 3. Coding Questions (Practical) - need detailed answers with intuitive explanations
> 
> Since I don't have the previous conversation context showing what specific Q&A, distributed systems concepts, or coding questions were covered, I'll need to provide comprehensive coverage of what would typically be discussed in these areas for a QRT (quantitative trading firm) interview preparation context. Let me create detailed content for each section based on what's commonly covered in such preparation materials.
> 
> Let me build this out comprehensively.

# Trading Domain Knowledge — Deep Dive

## 1. What is an Order Book?

An order book is the central data structure of any exchange. It represents all outstanding buy and sell interest for a particular instrument at a given moment.

**Structure:** The order book has two sides — the **bid side** (buy orders) and the **ask side** (sell orders). Each side is organized by price level, and at each price level there are one or more orders queued in time priority (first-in, first-out).

```
Ask Side (sellers — ascending price):
  $101.50  |  200 shares  (Order A: 100, Order B: 100)
  $101.25  |  500 shares  (Order C: 300, Order D: 200)
  $101.00  |  150 shares  (Order E: 150)              ← Best Ask (lowest sell price)
  ─────────────────────────────────────────────────────
  $100.75  |  300 shares  (Order F: 200, Order G: 100) ← Best Bid (highest buy price)
  $100.50  |  400 shares  (Order H: 400)
  $100.25  |  1000 shares (Order I: 600, Order J: 400)
Bid Side (buyers — descending price):
```

**The spread** is the difference between best ask and best bid: $101.00 - $100.75 = $0.25. This is the cost of immediacy — if you want to buy right now, you pay $101.00. If you want to sell right now, you get $100.75. The spread is the market maker's compensation for providing liquidity.

**Depth** refers to how much volume is available at each price level. A "deep" book means lots of volume on both sides — large orders can execute without moving the price much. A "thin" book means limited volume — a large order will "sweep" through multiple price levels, causing price impact.

**How orders interact with the book:**

A **limit order** is placed at a specific price. "Buy 100 shares at $100.50" — this rests on the bid side at $100.50 until someone is willing to sell at that price. Limit orders ADD liquidity to the book.

A **market order** says "buy 100 shares at whatever the current best price is." This immediately matches against the best ask. Market orders REMOVE liquidity from the book.

When a new buy order arrives at $101.00 (matching the best ask), it "crosses the spread" and executes immediately against Order E's 150 shares. If the buy was for 200 shares, it fills 150 at $101.00 (consuming the entire level), then fills the remaining 50 at $101.25 (partial fill from Order C). The new best ask is now $101.25 with 250 shares remaining.

**Why this matters for systems:** At a quant firm, you're processing order book updates (additions, modifications, cancellations, trades) at rates of millions per second across thousands of instruments. Your system must maintain an accurate in-memory representation of the book, detect anomalies, and compute derived signals (imbalance, spread widening, large orders appearing) in microseconds.

**Book imbalance** — a key signal: if the bid side has far more volume than the ask side near the top of book, there's buying pressure. The imbalance ratio might be calculated as:

```
imbalance = (bid_volume_top_N - ask_volume_top_N) / (bid_volume_top_N + ask_volume_top_N)
```

Values near +1 suggest upward pressure; values near -1 suggest downward pressure.

---

## 2. What are Market Makers and Why Do They Exist?

A market maker is a firm that continuously places both buy and sell limit orders in the order book, providing liquidity to other participants. They profit from the bid-ask spread.

**The basic model:** A market maker quotes a bid of $100.00 and an ask of $100.10 for some stock. When a buyer arrives and hits the ask, the market maker sells at $100.10. When a seller arrives and hits the bid, the market maker buys at $100.00. If these happen in equal proportions, the market maker earns $0.10 per share.

**Why do they exist?** Without market makers, you might place a buy order and wait hours for a natural seller to appear. Market makers bridge the timing gap between natural buyers and sellers, providing immediacy. In exchange, they earn the spread.

**Risks market makers face:**

**Adverse selection** is the primary risk. If a market maker is quoting $100.00/$100.10 and someone who knows the stock is about to drop to $95 (inside information, or faster analysis) sells to the market maker at $100.00, the market maker loses $5/share. Market makers are constantly trading against people who may know more than them.

**Inventory risk:** If the market maker buys 10,000 shares and the price drops before they can sell, they lose money. They want to maintain a neutral inventory (balanced position).

**How market makers manage risk:**

They skew their quotes based on inventory. If they've accumulated too much inventory (long), they lower both bid and ask to encourage selling to them less and buying from them more. They use statistical models to estimate the "fair" price and set their quotes around it. They hedge across correlated instruments (if long one stock, short a correlated ETF).

**Why this matters for your role:** QRT operates market-making strategies. The monitoring system you'd build needs to track: Are our quotes competitive? What's our inventory across instruments? Are we being adversely selected (losing on a disproportionate number of trades)? Are there execution anomalies (fills at unexpected prices)?

---

## 3. What is Latency and Why Does it Matter in Trading?

Latency is the time delay between an event occurring and the system responding to it. In trading, common latency measurements include:

**Market data latency:** Time from when an exchange publishes a market data message to when your system processes it. This might be 5-50 microseconds in a colocated setup.

**Decision latency:** Time from receiving market data to generating a trading signal. Could be microseconds for simple strategies or milliseconds for complex models.

**Order submission latency:** Time from deciding to trade to the order reaching the exchange's matching engine. Network + serialization + transmission.

**Round-trip latency:** Total time from market event to order acknowledged by exchange.

**Why it matters:** In competitive markets, multiple firms are trying to react to the same signals. If you see a price discrepancy between two related instruments, the first firm to send a correcting order captures the profit. Slower firms get adverse selection — they trade at stale prices.

**Example:** Stock X and ETF Y (which contains Stock X) should have correlated prices. If Stock X jumps but ETF Y hasn't moved yet, you can buy ETF Y cheaply. But this opportunity exists for milliseconds or less. If your system has 10ms latency and a competitor has 1ms latency, they capture the opportunity 100% of the time and you never do.

**Monitoring latency in production:** Your monitoring system would track: message processing latency (p50, p99, p99.9), end-to-end round trip, time spent in each component (deserialization, strategy logic, risk checks, serialization, network). Latency spikes (p99.9) often indicate GC pauses, network congestion, or system overload.

---

## 4. What is a Trading Strategy at a High Level?

A trading strategy is a systematic rule set that determines when to buy, when to sell, how much, and at what price.

**Alpha signals:** These are predictions about future price movement. An alpha signal might be "when order book imbalance exceeds 0.7, price tends to move up in the next 100ms." The signal is the input to the trading decision.

Signals can come from: order book microstructure (imbalance, spread changes, large orders), statistical relationships (pairs trading — if two correlated stocks diverge, bet on convergence), fundamental data (earnings, economic releases), or machine learning models combining many features.

**Position management:** Even with a good signal, you must manage position size. Questions include: How much capital to allocate? What's the maximum position allowed? How does this trade correlate with existing positions?

**Risk management:** Before every order, risk checks verify: Does this order exceed position limits? Does it violate notional limits? Would it create excessive concentration in one instrument/sector? Is the price reasonable (fat-finger check)?

**Execution:** Once a signal fires and risk approves, execution determines exactly how to place the order. Market order (immediate but pays spread)? Limit order at a specific price (cheaper but may not fill)? Split into smaller pieces to avoid market impact?

**PnL (Profit and Loss):** The ultimate scorecard. **Realized PnL** comes from closed positions (bought at $100, sold at $102, PnL = $2). **Unrealized PnL** is the mark-to-market of open positions (bought at $100, current price is $98, unrealized PnL = -$2). **Total PnL** = realized + unrealized.

```python
# Simplified PnL calculation
realized_pnl = sum(
    (sell_price - buy_price) * quantity 
    for buy_price, sell_price, quantity in closed_trades
)

unrealized_pnl = sum(
    (current_market_price[symbol] - avg_entry_price[symbol]) * position[symbol]
    for symbol in open_positions
)
```

**Sharpe ratio:** Risk-adjusted return. Sharpe = (average return - risk-free rate) / standard deviation of returns. A Sharpe ratio of 2+ is excellent. A ratio below 1 suggests the strategy isn't worth the risk.

---

## 5. What are Fills and Executions?

When your order matches with a counterparty's order on the exchange, you get a **fill** (also called an execution). A fill confirms that a trade occurred.

A fill message from the exchange typically contains: order ID, instrument, side (buy/sell), fill price, fill quantity, fill timestamp, counterparty (anonymized), and remaining order quantity.

**Partial fills:** If you send a limit order to buy 1000 shares at $100.00, and only 300 shares are available at that price, you get a partial fill of 300. Your order remains in the book for the remaining 700 shares.

**Fill tracking matters because:** You need to know your exact position at all times. If your system thinks you own 500 shares but you actually own 1500 (because fills were missed or double-counted), your risk calculations are wrong. Fill reconciliation — matching your internal state against exchange confirmations — is critical.

**Slippage:** The difference between expected fill price and actual fill price. If you expected to buy at $100.00 but filled at $100.05 (because the book moved), that's $0.05 slippage. In a monitoring system, you'd track average slippage per strategy and alert when it exceeds thresholds.

---

## 6. What is FIX Protocol?

FIX (Financial Information eXchange) is the standard messaging protocol for communicating with exchanges and brokers. It's a text-based (or binary, for FAST/SBE variants) protocol with key-value pairs.

```
8=FIX.4.4|9=176|35=D|49=SENDER|56=TARGET|34=2|52=20240115-10:30:00.000|
11=ORDER001|21=1|55=AAPL|54=1|38=100|40=2|44=150.25|59=0|10=128|
```

Key fields: Tag 35 = message type (D = new order, 8 = execution report, G = order modify, F = order cancel). Tag 55 = symbol. Tag 54 = side (1=buy, 2=sell). Tag 38 = quantity. Tag 44 = price. Tag 39 = order status.

In practice, many firms use proprietary binary protocols for lowest latency, but FIX remains the standard for cross-firm communication and for connecting to most exchanges.

---

## 7. What is Risk Management in Practice?

Risk management in a trading firm operates at multiple levels:

**Pre-trade risk (real-time):** Before every order is sent, it passes through risk checks. These must be sub-millisecond to not add latency. Checks include: position limits (are you within max allowed position?), notional limits (total dollar exposure), rate limits (are you sending too many orders per second — possible runaway algorithm?), price reasonableness (is the order price within X% of last traded price?).

**Real-time portfolio risk:** Continuously calculated metrics including: net exposure (sum of all positions), gross exposure (sum of absolute positions), sector concentration, Greeks (for options — delta, gamma, vega, theta), Value at Risk (VaR — how much could you lose in a 1-day move at 99th percentile?).

**Kill switch:** An emergency mechanism that cancels all open orders and potentially flattens all positions. Used when something goes catastrophically wrong (strategy malfunctioning, market data feed corrupted, connectivity issues). Your monitoring system would trigger or recommend kill switch activation based on anomaly detection.

**Why monitoring is critical:** Knight Capital (2012) lost $440 million in 45 minutes due to a deployment error that activated old code. Their system was sending erroneous orders at massive scale. Better monitoring and kill-switch mechanisms could have caught this in seconds rather than minutes.

---

## 8. What is Market Data?

Market data is the stream of information about what's happening on exchanges. It comes in several forms:

**Level 1 (top of book):** Just the best bid price/size and best ask price/size for each instrument. Cheapest and lowest latency. Sufficient for strategies that only care about the current best price.

**Level 2 (depth of book):** Multiple price levels on each side (top 5 or top 10). Shows the full visible supply/demand curve. Needed for strategies that analyze order book shape and depth.

**Level 3 (full order-by-order):** Every individual order in the book, with add/modify/delete messages. Highest bandwidth but provides the most information. You can reconstruct the entire book and track individual orders.

**Trade data (time & sales):** A feed of every executed trade — price, volume, timestamp, aggressor side. Used for VWAP calculations, volume analysis, and detecting large trades.

**Data rates in practice:** A single busy exchange might produce 5-10 million messages per second across all instruments. Your system must parse, normalize, and distribute this data in microseconds. During market opens or after major news events, rates can spike 10-50x.

**Normalized vs raw:** Each exchange has its own proprietary data format. A market data system typically normalizes these into a common internal format so that downstream strategies don't need to know which exchange they're trading on.

---

## 9. What is Backtesting?

Backtesting is running a trading strategy on historical data to evaluate how it would have performed in the past.

**The process:** Take historical market data (order book snapshots, trades, signals). Simulate the strategy's logic as if it were running live. Track what orders it would have placed, what fills it would have received, what positions it would have held. Calculate PnL, Sharpe ratio, maximum drawdown, and other performance metrics.

**Challenges and pitfalls:**

**Look-ahead bias:** Accidentally using future data in current decisions. "Buy before the earnings announcement" — your strategy might succeed in backtest because it implicitly uses the knowledge that the announcement was positive.

**Survivorship bias:** Testing only on stocks that exist today. You miss companies that went bankrupt (which you might have traded and lost money on).

**Market impact:** In a backtest, your orders fill at the historical price. In reality, your order moves the price. A strategy that trades large volumes may perform well in backtest but poorly live because of market impact.

**Regime changes:** Historical patterns may not persist. A strategy that worked 2015-2020 might fail in 2021 because market structure, participants, or regulations changed.

**Overfitting:** If you tune 100 parameters to maximize backtest performance, you're fitting noise, not signal. The strategy will likely fail on new data.

---

## 10. What are Greeks (for Options)?

If the role involves any options trading or risk:

**Delta:** How much the option price changes for a $1 move in the underlying stock. A call with delta 0.5 gains $0.50 when the stock goes up $1. Delta also approximates the probability of ending in-the-money.

**Gamma:** The rate of change of delta. How much delta changes for a $1 move in the underlying. High gamma means delta is unstable — your hedge needs constant adjustment.

**Theta:** Time decay — how much value the option loses per day, all else equal. Options are wasting assets; theta is the cost of holding them.

**Vega:** Sensitivity to implied volatility. If vega is 0.10, and implied volatility rises 1%, the option gains $0.10.

**Why Greeks matter for monitoring:** A portfolio's net delta tells you directional exposure. Net gamma tells you how quickly that exposure changes. A risk monitoring system would compute portfolio Greeks in real-time and alert when they exceed limits.

---

# Distributed Systems Concepts — Deep Dive

## 1. CAP Theorem

### Concept

The CAP theorem (Brewer's theorem) states that a distributed system can provide at most two of three guarantees simultaneously:

**Consistency (C):** Every read receives the most recent write or an error. All nodes see the same data at the same time. If you write "price = 100" and then read, you always get 100, regardless of which node you read from.

**Availability (A):** Every request receives a non-error response (though it may not contain the most recent write). The system always responds, never times out or returns an error (from the system's perspective — individual node failures are acceptable if other nodes can respond).

**Partition Tolerance (P):** The system continues to operate despite network partitions (messages between nodes being dropped or delayed). In any real network, partitions WILL happen (hardware failures, network congestion, cable cuts), so P is not optional.

### The real choice: CP vs AP

Since partitions are inevitable in any distributed system, the real choice is between CP and AP:

**CP systems** (Consistency + Partition tolerance): During a network partition, the system refuses to serve requests from the minority partition (returns errors) to avoid stale/inconsistent data. Examples: ZooKeeper, etcd, traditional relational databases with synchronous replication.

**AP systems** (Availability + Partition tolerance): During a network partition, all nodes continue serving requests, but some may return stale data. The system sacrifices consistency for availability. Examples: Cassandra (with low consistency level), DynamoDB (eventually consistent reads), DNS.

### Practical Trading Use Case

**Position tracking system:** Your system tracks positions across multiple trading servers. Should it be CP or AP?

**CP approach (correct for position tracking):** If a network partition occurs between the position server and a trading server, the trading server should STOP TRADING rather than continue with potentially stale position information. Trading with wrong position data could violate risk limits, leading to massive unintended exposure. You accept downtime (unavailability) to prevent incorrect behavior.

```
Scenario: Network partition between NYC and London nodes
CP behavior: London node stops accepting new trades until partition heals
             (because it can't confirm current positions with NYC)
Result: Lost trading opportunity, but no risk of exceeding position limits

AP behavior: London node continues trading with last-known positions
             (but positions may have changed from NYC trades)
Result: Continued trading, but possible position limit violations
```

**Market data distribution:** Should market data be CP or AP?

**AP approach (correct for market data):** It's better to show slightly stale prices than to show nothing. A dashboard showing 100ms-old prices is far more useful than a blank screen. Downstream consumers can handle stale data (they see timestamps). You accept brief inconsistency for continuous availability.

**Real-world nuance — PACELC:** An extension of CAP. When there's a Partition, choose between Availability and Consistency. Else (when operating normally), choose between Latency and Consistency. Many systems choose: during partition → AP, during normal operation → low latency with eventual consistency (PA/EL).

---

## 2. Consistency Models

### Strong Consistency (Linearizability)

Every operation appears to take effect instantaneously at some point between its invocation and response. All observers see operations in the same order. This is the "it behaves like a single machine" guarantee.

**Cost:** High latency (must coordinate with all replicas before responding), lower throughput, unavailability during partitions.

**Trading use case:** Order management system (OMS). When a trading algorithm places an order and the OMS confirms it, EVERY part of the system must immediately see that order. Otherwise, another algorithm might exceed position limits because it doesn't see the first order.

### Eventual Consistency

If no new updates are made, eventually all replicas converge to the same value. There's no guarantee about when — could be milliseconds, could be seconds.

**Cost:** Low latency (write to one replica, respond immediately, propagate in background). High availability. But readers may see stale data.

**Trading use case:** Trade blotter (the log of historical trades shown to traders on their screens). It's acceptable if a trade takes 1-2 seconds to appear on the blotter. The data becomes consistent soon enough for human consumption. Strong consistency would add latency for no meaningful benefit.

### Causal Consistency

If event A causally precedes event B (A happened before B, and B depends on A), then everyone sees A before B. Events that are not causally related can be seen in any order.

**Trading use case:** Trade logging. If a risk check approval (event A) causes an order to be sent (event B), everyone must see the approval before the order. But two independent trades on different instruments have no causal relationship — their ordering doesn't matter.

---

## 3. Message Queues and Event Streaming

### Concept

In a distributed trading system, components communicate through messages. There are two primary patterns:

**Message Queue (point-to-point):** A message is consumed by exactly one consumer. Think of a work queue — tasks are distributed to workers. If you have 3 consumers and 30 messages, each consumer gets ~10 messages. Examples: RabbitMQ, AWS SQS.

**Event Streaming (pub/sub with persistence):** Messages are published to a topic and ALL subscribers receive ALL messages. Messages are persisted and can be replayed. Think of a log — everyone can read the full history. Examples: Apache Kafka, Redpanda.

### Kafka Deep Dive (most relevant for trading)

**Why Kafka for trading systems:** Kafka provides: durable message storage (replay after failures), ordering guarantees (within a partition), high throughput (millions of messages/second), decoupling (producers and consumers are independent).

**Key concepts:**

**Topics:** Named streams of messages. You might have topics like `market-data.equities`, `orders.submitted`, `fills.received`, `risk.alerts`.

**Partitions:** Each topic is split into partitions. Partitions provide parallelism — multiple consumers can read from different partitions simultaneously. Messages within a partition are strictly ordered; across partitions there's no ordering guarantee.

**Consumer groups:** A group of consumers that cooperatively consume a topic. Each partition is assigned to exactly one consumer in the group. If you have 10 partitions and 5 consumers, each consumer handles 2 partitions. If a consumer dies, its partitions are reassigned to surviving consumers (rebalancing).

**Offsets:** Each message in a partition has a sequential offset (0, 1, 2, ...). A consumer tracks its current offset — "I've processed through offset 4572." If the consumer crashes and restarts, it resumes from its last committed offset.

**Practical trading architecture:**

```
[Exchange Feed] → [Market Data Normalizer] → Kafka topic: market-data.normalized
                                                    ↓              ↓              ↓
                                            [Strategy A]    [Strategy B]    [Risk Monitor]
                                                    ↓              ↓
                                            Kafka topic: orders.pending
                                                    ↓
                                            [Risk Checker]
                                                    ↓
                                            Kafka topic: orders.approved
                                                    ↓
                                            [Order Router] → [Exchange]
```

**Why not just direct connections?** If Strategy A connects directly to the Market Data Normalizer, and Strategy A crashes, it misses messages. With Kafka, Strategy A restarts and reads from its last offset — no data loss. If you add Strategy C later, you just subscribe to the topic — no changes to the producer.

**Guaranteed delivery semantics:**

**At-most-once:** Send and don't retry. Fast but may lose messages. (Consumer reads message, commits offset, then crashes during processing — message is lost because offset already advanced.)

**At-least-once:** Retry until acknowledged. May duplicate messages. (Consumer processes message, crashes before committing offset — on restart, reprocesses the same message.)

**Exactly-once:** Each message is processed exactly once. Hardest to achieve. Requires idempotent consumers or transactional messaging. (Consumer processes message AND commits offset in a single atomic transaction.)

**For trading systems:** Risk checks and order submission typically need at-least-once with idempotent processing. Each order has a unique client order ID — if the same order is submitted twice, the exchange rejects the duplicate.

---

## 4. Service Discovery and Health Checking

### Concept

In a system with 50 microservices running across 100 servers, how does Service A know where Service B is running? How does it know if Service B is healthy?

**Service discovery** maintains a registry of available services and their network locations (IP + port). When Service A needs to talk to Service B, it queries the registry for B's current location.

**Health checking** continuously verifies that registered services are actually functioning. A service might be running (process alive) but not healthy (stuck in a deadlock, out of memory, can't reach its database).

### Practical implementation patterns

**Client-side discovery:** Each service has a library that queries the registry and load-balances across healthy instances. (Tools: Consul, etcd, ZooKeeper client libraries.)

**Server-side discovery:** A load balancer sits between services. Clients send requests to the load balancer, which routes to healthy instances. (Tools: Kubernetes Service, AWS ALB, nginx with health checks.)

**Health check types:**

```python
# Liveness: "Is the process alive and not deadlocked?"
@app.route('/health/live')
def liveness():
    return {"status": "alive"}, 200

# Readiness: "Can this service handle traffic right now?"
@app.route('/health/ready')
def readiness():
    if not database_connection.is_connected():
        return {"status": "not ready", "reason": "database disconnected"}, 503
    if not market_data_feed.is_active():
        return {"status": "not ready", "reason": "no market data"}, 503
    return {"status": "ready"}, 200

# Deep health: "Are all dependencies working?"
@app.route('/health/deep')
def deep_health():
    checks = {
        "database": check_database(),
        "kafka": check_kafka(),
        "market_data": check_market_data_feed(),
        "disk_space": check_disk_space(),
        "memory": check_memory_usage()
    }
    all_healthy = all(c["healthy"] for c in checks.values())
    status_code = 200 if all_healthy else 503
    return {"checks": checks, "overall": "healthy" if all_healthy else "degraded"}, status_code
```

**Trading use case:** Your monitoring system watches the health of all trading system components. If the risk service becomes unhealthy, you might need to halt trading (can't check risk = can't trade safely). If a market data normalizer is unhealthy, strategies depending on it should be paused. The monitoring service continuously polls health endpoints and triggers alerts/actions based on responses.

---

## 5. Leader Election

### Concept

In a distributed system, sometimes exactly one node needs to perform a specific task (run a particular job, coordinate writes, make a decision). Leader election is the process of choosing that single node, and re-electing if the leader fails.

### How it works

Typically uses a consensus protocol (Raft, Paxos) or a coordination service (ZooKeeper, etcd):

**ZooKeeper-based:** Each candidate creates an ephemeral sequential node under a path. The node with the lowest sequence number becomes leader. If the leader dies, its ephemeral node disappears, and the next-lowest becomes leader.

**etcd-based lease:** A node acquires a lease (time-limited lock) on a key. While holding the lease, it's the leader. It must renew the lease periodically. If it fails to renew (crashed), the lease expires and another node can acquire it.

### Trading use case

**Single strategy instance:** You want exactly one instance of Strategy X running at a time (to avoid duplicating orders). You deploy it on three servers for redundancy. One is elected leader and runs the strategy. The others are standby. If the leader crashes, a standby is elected and starts running the strategy within seconds.

```python
import asyncio
from etcd3 import Client as EtcdClient

class LeaderElection:
    def __init__(self, service_name: str, node_id: str):
        self.client = EtcdClient()
        self.service_name = service_name
        self.node_id = node_id
        self.lease = None
        self.is_leader = False
    
    async def run(self):
        while True:
            try:
                # Try to acquire leadership
                self.lease = self.client.lease(ttl=10)  # 10 second lease
                success = self.client.put_if_not_exists(
                    f"/leaders/{self.service_name}",
                    self.node_id,
                    lease=self.lease
                )
                if success:
                    self.is_leader = True
                    await self._maintain_leadership()
                else:
                    self.is_leader = False
                    await self._watch_leader()
            except Exception:
                self.is_leader = False
                await asyncio.sleep(1)
    
    async def _maintain_leadership(self):
        """Keep renewing lease while healthy"""
        while self.is_leader:
            self.lease.refresh()  # renew lease
            await asyncio.sleep(3)  # renew every 3s (TTL is 10s)
```

**Why not just run one instance without election?** Because if that single instance crashes, you have zero instances. With leader election and standby nodes, failover is automatic and fast.

---

## 6. Circuit Breaker Pattern

### Concept

A circuit breaker prevents a system from repeatedly calling a failing service, which would waste resources and potentially cascade the failure. It's named after electrical circuit breakers that cut power to prevent fire.

**States:**

**Closed (normal):** Requests pass through normally. Failures are counted. If failures exceed a threshold within a time window, the circuit "opens."

**Open (broken):** All requests immediately fail without calling the downstream service. After a timeout period, the circuit moves to half-open.

**Half-open (testing):** A limited number of test requests are allowed through. If they succeed, the circuit closes (recovered). If they fail, the circuit opens again.

### Implementation

```python
import time
import asyncio
from enum import Enum
from dataclasses import dataclass, field

class CircuitState(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"

@dataclass
class CircuitBreaker:
    failure_threshold: int = 5          # failures before opening
    recovery_timeout: float = 30.0      # seconds before trying half-open
    half_open_max_calls: int = 3        # test calls in half-open state
    
    state: CircuitState = field(default=CircuitState.CLOSED, init=False)
    failure_count: int = field(default=0, init=False)
    last_failure_time: float = field(default=0.0, init=False)
    half_open_calls: int = field(default=0, init=False)
    
    async def call(self, func, *args, **kwargs):
        if self.state == CircuitState.OPEN:
            if time.time() - self.last_failure_time >= self.recovery_timeout:
                self.state = CircuitState.HALF_OPEN
                self.half_open_calls = 0
            else:
                raise CircuitBreakerOpenError(
                    f"Circuit is open. Retry after {self.recovery_timeout}s"
                )
        
        if self.state == CircuitState.HALF_OPEN:
            if self.half_open_calls >= self.half_open_max_calls:
                raise CircuitBreakerOpenError("Half-open call limit reached")
            self.half_open_calls += 1
        
        try:
            result = await func(*args, **kwargs)
            self._on_success()
            return result
        except Exception as e:
            self._on_failure()
            raise
    
    def _on_success(self):
        if self.state == CircuitState.HALF_OPEN:
            self.state = CircuitState.CLOSED  # recovered!
        self.failure_count = 0
    
    def _on_failure(self):
        self.failure_count += 1
        self.last_failure_time = time.time()
        if self.failure_count >= self.failure_threshold:
            self.state = CircuitState.OPEN
```

### Trading use case

**Exchange gateway:** Your order router sends orders to an exchange. If the exchange becomes unresponsive (network issue, exchange system problem):

Without circuit breaker: Your system keeps sending orders, they timeout after 30 seconds each, threads/connections are exhausted, your entire system becomes unresponsive (cascading failure).

With circuit breaker: After 5 consecutive failures, the circuit opens. New orders are immediately rejected with a clear error ("exchange unavailable") rather than hanging. After 30 seconds, a test order is sent. If it succeeds, normal operation resumes.

**Risk service dependency:** If the risk checking service is down, orders can't be validated. The circuit breaker on the risk service connection causes the order submission path to fail fast with a clear message, rather than timing out and leaving traders waiting.

---

## 7. Idempotency

### Concept

An operation is idempotent if performing it multiple times has the same effect as performing it once. This is crucial in distributed systems because network failures can cause uncertainty: "Did the server receive my request or not?" If you're unsure, you retry. If the operation isn't idempotent, retrying might cause double-execution.

### Examples

**Idempotent:** "Set price to $100" — doing this 5 times still results in price = $100.

**NOT idempotent:** "Add $100 to balance" — doing this 5 times results in +$500.

**Making operations idempotent:**

```python
# NOT idempotent: submitting an order
async def submit_order_bad(symbol, quantity, price):
    order_id = generate_new_id()  # different ID each call!
    await exchange.submit(order_id, symbol, quantity, price)
    # If this times out and you retry, you get TWO orders!

# Idempotent: submitting an order with client-assigned ID
async def submit_order_good(client_order_id, symbol, quantity, price):
    # client_order_id is assigned by caller and remains the same on retry
    await exchange.submit(client_order_id, symbol, quantity, price)
    # If this times out and you retry with same client_order_id,
    # exchange recognizes it's a duplicate and rejects or returns original response
```

**Implementation pattern — idempotency key store:**

```python
class IdempotentProcessor:
    def __init__(self):
        self.processed_keys: dict[str, Any] = {}  # key → result
    
    async def process(self, idempotency_key: str, operation):
        # Already processed? Return cached result
        if idempotency_key in self.processed_keys:
            return self.processed_keys[idempotency_key]
        
        # Process and store result
        result = await operation()
        self.processed_keys[idempotency_key] = result
        return result
```

### Trading use case

Order submission MUST be idempotent. Consider: your system sends an order to the exchange. The network connection drops before receiving the acknowledgment. Did the order reach the exchange? You don't know. If you retry and the operation isn't idempotent, you might end up with duplicate orders — buying 2000 shares instead of 1000.

Solution: every order gets a unique client_order_id before submission. If you retry, you use the SAME client_order_id. The exchange (or your gateway) tracks seen IDs and rejects/deduplicates.

---

## 8. Backpressure

### Concept

When a producer generates data faster than a consumer can process it, what happens? Without backpressure, one of three bad things occurs: the queue grows unboundedly (memory exhaustion), messages are silently dropped, or the consumer crashes.

Backpressure is the mechanism by which a slow consumer signals the producer to slow down.

### Approaches

**Bounded queues (blocking):** Queue has a maximum size. When full, the producer blocks until space is available. The producer is forced to slow down.

```python
import asyncio

async def producer(queue: asyncio.Queue):
    while True:
        data = await get_market_data()
        await queue.put(data)  # BLOCKS if queue is full (maxsize reached)
        # This naturally slows the producer when consumer can't keep up

async def consumer(queue: asyncio.Queue):
    while True:
        data = await queue.get()
        await process(data)  # slow processing

queue = asyncio.Queue(maxsize=1000)  # bounded!
```

**Rate limiting:** Producer is limited to N messages per second regardless of consumer speed.

**Load shedding:** When overloaded, deliberately drop lower-priority messages. In a trading context: during a market data spike, you might drop depth-of-book updates (less critical) but keep trade messages (more critical).

**TCP-style flow control:** Consumer advertises a "window" — how many messages it can accept. Producer sends up to that window and waits for acknowledgment before sending more. Kafka uses this (consumer pulls at its own rate rather than being pushed to).

### Trading use case

Market data bursts: During a volatile market event (flash crash, earnings announcement affecting many stocks), market data rates spike 10-50x. Your strategy's processing pipeline can't keep up.

Without backpressure: Queue grows from 1,000 to 1,000,000 messages. Memory usage spikes to 10GB. System goes out of memory and crashes. All strategies stop. Positions become unmanaged.

With backpressure: Queue fills to max (1,000). Market data normalizer can't write to the full queue. It implements a priority scheme: drop less critical updates (deeper book levels), keep most critical (best bid/ask changes, trade messages). Strategies continue operating on slightly less data rather than crashing entirely.

Monitoring aspect: your monitoring system should track queue depths. Queue depth growing means a consumer is falling behind — alert before it becomes critical.

---

## 9. Consensus Protocols (Raft)

### Concept

How do multiple servers agree on a value when any of them might fail at any time and network messages can be lost? This is the consensus problem. Raft is the most understandable consensus algorithm (designed as a more comprehensible alternative to Paxos).

### How Raft works (simplified)

**Leader election:** One node is the leader. It sends periodic heartbeats to followers. If followers don't hear from the leader within a timeout, they start an election. A candidate requests votes from other nodes. If it gets a majority, it becomes the new leader.

**Log replication:** All changes (commands) go through the leader. The leader appends the command to its log, then replicates it to followers. Once a majority of nodes have the entry, it's "committed" and applied to the state machine. The leader notifies the client of success.

**Safety:** If a node was down and comes back, it catches up by replaying the log from the leader.

### Trading use case

**Distributed configuration service:** Trading strategies have configuration (parameters, thresholds, instrument lists). This configuration must be consistent across all strategy instances. If one instance sees "max position = 1000" and another sees "max position = 500", behavior is inconsistent.

Using Raft (via etcd or ZooKeeper): configuration changes are proposed to the leader, replicated to a majority, then committed. All nodes see the same configuration in the same order. Even if a minority of nodes fail, the system continues functioning.

**Sequencer/order numbering:** Some trading systems need globally ordered event numbering (event 1, event 2, event 3...) that survives node failures. A Raft-based sequencer can provide this — the leader assigns sequence numbers, and even if it dies, the new leader continues from the correct number.

---

## 10. Observability (Metrics, Logging, Tracing)

### The three pillars

**Metrics:** Numerical measurements aggregated over time. "Request latency p99 = 12ms", "Orders per second = 500", "Queue depth = 234". Good for dashboards, alerting, trend analysis. Tools: Prometheus + Grafana, Datadog, InfluxDB.

**Logging:** Discrete events with context. "Order ABC123 rejected by risk check: position limit exceeded. Current position: 5000, limit: 5000, requested additional: 100." Good for debugging specific incidents. Tools: ELK stack (Elasticsearch + Logstash + Kibana), Splunk, Loki.

**Tracing:** Following a single request through multiple services. "This order started at the API gateway, went to the strategy service, then risk service, then order router, then exchange — total latency was 4.2ms, of which 3.1ms was in risk service." Good for understanding distributed system behavior. Tools: Jaeger, Zipkin, OpenTelemetry.

### Trading-specific metrics to monitor

```python
# Latency metrics
market_data_latency = Histogram(
    'market_data_processing_seconds',
    'Time to process market data update',
    buckets=[0.000001, 0.00001, 0.0001, 0.001, 0.01]  # 1μs to 10ms
)

# Business metrics
orders_submitted = Counter('orders_submitted_total', 'Total orders submitted', ['strategy', 'side'])
fill_rate = Gauge('fill_rate_percent', 'Percentage of orders that filled', ['strategy'])
pnl = Gauge('strategy_pnl_dollars', 'Current PnL in dollars', ['strategy'])
position_utilization = Gauge('position_utilization_ratio', 'Position as fraction of limit', ['symbol'])

# System health metrics
queue_depth = Gauge('message_queue_depth', 'Current queue depth', ['queue_name'])
gc_pause_duration = Histogram('gc_pause_seconds', 'GC pause duration')
connection_pool_available = Gauge('db_connections_available', 'Available DB connections')
```

### Alerting rules (what your monitoring system would trigger on)

```yaml
# Alert if market data latency exceeds threshold
- alert: HighMarketDataLatency
  expr: histogram_quantile(0.99, market_data_processing_seconds) > 0.001
  for: 30s
  annotations:
    summary: "Market data p99 latency > 1ms for 30 seconds"

# Alert if strategy PnL drops rapidly (possible malfunction)
- alert: RapidPnLDrop
  expr: delta(strategy_pnl_dollars[5m]) < -100000
  annotations:
    summary: "Strategy lost >$100K in 5 minutes — possible malfunction"

# Alert if queue is backing up
- alert: QueueBacklog
  expr: message_queue_depth > 10000
  for: 10s
  annotations:
    summary: "Queue depth > 10K for 10 seconds — consumer falling behind"
```

---

# Coding Questions (Practical) — Detailed Solutions

## Problem 1: Implement a Rate Limiter

**Problem:** Implement a rate limiter that allows at most N requests per T-second window. It should work for multiple clients (identified by client_id).

### Intuition

Think of it like a nightclub bouncer counting how many people entered in the last hour. If 100 people have entered in the last 60 minutes, and the limit is 100/hour, the next person is rejected. As time passes, earlier entries "expire" and new entries become possible.

**Sliding window approach:** Rather than fixed windows (which have edge effects — you could do 100 requests at 11:59 and 100 more at 12:01, getting 200 in 2 minutes despite a 100/hour limit), we track exact timestamps and count events within a sliding window.

### Solution

```python
import time
from collections import defaultdict, deque
import threading

class SlidingWindowRateLimiter:
    """
    Rate limiter using a sliding window of exact timestamps.
    
    For each client, we maintain a deque of timestamps of recent requests.
    A request is allowed if the number of timestamps within the last T seconds
    is less than the limit N.
    
    Time complexity: O(K) where K is the number of expired entries to remove
    (amortized O(1) per request since each entry is added once and removed once)
    Space complexity: O(N * C) where N is the limit and C is the number of clients
    """
    
    def __init__(self, max_requests: int, window_seconds: float):
        self.max_requests = max_requests
        self.window_seconds = window_seconds
        self.client_timestamps: dict[str, deque[float]] = defaultdict(deque)
        self.lock = threading.Lock()
    
    def allow_request(self, client_id: str) -> bool:
        """
        Check if a request from client_id should be allowed.
        If allowed, records the request and returns True.
        If rate limit exceeded, returns False.
        """
        now = time.time()
        
        with self.lock:
            timestamps = self.client_timestamps[client_id]
            
            # Remove timestamps outside the window (expired entries)
            # Since timestamps are in order, we pop from the left until
            # we find one within the window
            window_start = now - self.window_seconds
            while timestamps and timestamps[0] <= window_start:
                timestamps.popleft()
            
            # Check if under limit
            if len(timestamps) < self.max_requests:
                timestamps.append(now)
                return True
            else:
                return False
    
    def get_remaining(self, client_id: str) -> int:
        """How many more requests can this client make right now?"""
        now = time.time()
        with self.lock:
            timestamps = self.client_timestamps[client_id]
            window_start = now - self.window_seconds
            while timestamps and timestamps[0] <= window_start:
                timestamps.popleft()
            return max(0, self.max_requests - len(timestamps))
    
    def time_until_next_allowed(self, client_id: str) -> float:
        """How many seconds until the next request would be allowed?"""
        now = time.time()
        with self.lock:
            timestamps = self.client_timestamps[client_id]
            if len(timestamps) < self.max_requests:
                return 0.0
            # The oldest timestamp will expire at oldest + window_seconds
            oldest = timestamps[0]
            return max(0.0, (oldest + self.window_seconds) - now)


# Async version for asyncio-based systems
class AsyncSlidingWindowRateLimiter:
    def __init__(self, max_requests: int, window_seconds: float):
        self.max_requests = max_requests
        self.window_seconds = window_seconds
        self.client_timestamps: dict[str, deque[float]] = defaultdict(deque)
        self.lock = asyncio.Lock()
    
    async def allow_request(self, client_id: str) -> bool:
        now = time.time()
        async with self.lock:
            timestamps = self.client_timestamps[client_id]
            window_start = now - self.window_seconds
            while timestamps and timestamps[0] <= window_start:
                timestamps.popleft()
            if len(timestamps) < self.max_requests:
                timestamps.append(now)
                return True
            return False


# Usage example
limiter = SlidingWindowRateLimiter(max_requests=100, window_seconds=60.0)

# In your API handler:
def handle_request(client_id: str, request):
    if not limiter.allow_request(client_id):
        return Response(status=429, body="Rate limit exceeded. Try again later.")
    return process_request(request)
```

### Why this design?

**Deque (double-ended queue)** is perfect because we always add to the right (new timestamps) and remove from the left (expired timestamps). Both operations are O(1).

**Sliding window vs fixed window:** A fixed window (count resets every minute on the minute) has a burst problem. With a 100/minute limit: a client sends 100 requests at 00:59 (all within window 00:00-01:00) and 100 more at 01:01 (all within window 01:00-02:00). That's 200 requests in 2 seconds! The sliding window prevents this because it always looks at the last 60 seconds from *now*.

**Alternative: Token Bucket** — another common approach. Imagine a bucket that holds N tokens. Tokens are added at a rate of N/T per second. Each request consumes one token. If the bucket is empty, the request is rejected. Allows bursts (up to N) but limits sustained rate. More appropriate when you want to allow short bursts.

```python
class TokenBucket:
    def __init__(self, capacity: int, refill_rate: float):
        """
        capacity: maximum number of tokens (burst size)
        refill_rate: tokens added per second
        """
        self.capacity = capacity
        self.refill_rate = refill_rate
        self.tokens = float(capacity)
        self.last_refill = time.time()
        self.lock = threading.Lock()
    
    def allow_request(self) -> bool:
        with self.lock:
            now = time.time()
            # Add tokens based on elapsed time
            elapsed = now - self.last_refill
            self.tokens = min(self.capacity, self.tokens + elapsed * self.refill_rate)
            self.last_refill = now
            
            if self.tokens >= 1.0:
                self.tokens -= 1.0
                return True
            return False
```

---

## Problem 2: Implement an LRU Cache

**Problem:** Design a Least Recently Used (LRU) cache with O(1) get and put operations.

### Intuition

An LRU cache evicts the item that hasn't been accessed for the longest time when the cache is full. Think of a desk with limited space. When you reference a paper, you put it on top of the pile. When you need space for a new paper, you remove the one at the bottom (least recently touched).

We need two things: fast key-value lookup (hash map → O(1)) and fast ordering by recency (doubly linked list → O(1) move-to-front and remove-from-end).

**The trick:** Combine a hash map (key → node pointer) with a doubly linked list (maintains access order). The hash map gives O(1) lookup. The linked list gives O(1) reordering (move accessed item to front) and O(1) eviction (remove from back).

### Solution

```python
class Node:
    """Doubly linked list node"""
    __slots__ = ('key', 'value', 'prev', 'next')
    
    def __init__(self, key: str = "", value: any = None):
        self.key = key
        self.value = value
        self.prev: Node | None = None
        self.next: Node | None = None


class LRUCache:
    """
    LRU Cache with O(1) get and put.
    
    Internal structure:
    - dict mapping key → Node (for O(1) lookup)
    - Doubly linked list with dummy head and tail (for O(1) reordering)
    
    List order: head.next = most recently used, tail.prev = least recently used
    
    On get(key):
        1. Look up node in dict → O(1)
        2. Move node to front of list → O(1)
        3. Return value
    
    On put(key, value):
        1. If key exists: update value, move to front → O(1)
        2. If key doesn't exist:
            a. Create new node, add to dict, add to front of list → O(1)
            b. If over capacity: remove tail.prev (LRU item), remove from dict → O(1)
    """
    
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache: dict[str, Node] = {}
        
        # Dummy head and tail simplify edge cases
        # (never need to check for None when removing/adding)
        self.head = Node()  # dummy head (most recent side)
        self.tail = Node()  # dummy tail (least recent side)
        self.head.next = self.tail
        self.tail.prev = self.head
    
    def get(self, key: str) -> any:
        """Get value by key. Returns None if not found. Marks as recently used."""
        if key not in self.cache:
            return None
        
        node = self.cache[key]
        self._move_to_front(node)  # mark as most recently used
        return node.value
    
    def put(self, key: str, value: any) -> None:
        """Insert or update a key-value pair. Evicts LRU item if at capacity."""
        if key in self.cache:
            # Update existing
            node = self.cache[key]
            node.value = value
            self._move_to_front(node)
        else:
            # Insert new
            if len(self.cache) >= self.capacity:
                self._evict_lru()
            
            node = Node(key, value)
            self.cache[key] = node
            self._add_to_front(node)
    
    def _add_to_front(self, node: Node) -> None:
        """Add node right after head (most recent position)"""
        node.prev = self.head
        node.next = self.head.next
        self.head.next.prev = node
        self.head.next = node
    
    def _remove_node(self, node: Node) -> None:
        """Remove node from its current position in the list"""
        node.prev.next = node.next
        node.next.prev = node.prev
    
    def _move_to_front(self, node: Node) -> None:
        """Move existing node to front (mark as most recently used)"""
        self._remove_node(node)
        self._add_to_front(node)
    
    def _evict_lru(self) -> None:
        """Remove the least recently used item (node before tail)"""
        lru_node = self.tail.prev
        self._remove_node(lru_node)
        del self.cache[lru_node.key]
    
    def __len__(self) -> int:
        return len(self.cache)
    
    def __contains__(self, key: str) -> bool:
        return key in self.cache


# Usage:
cache = LRUCache(capacity=3)
cache.put("AAPL", 150.0)
cache.put("GOOGL", 2800.0)
cache.put("MSFT", 300.0)    # cache: [MSFT, GOOGL, AAPL]

cache.get("AAPL")           # returns 150.0, cache: [AAPL, MSFT, GOOGL]
cache.put("TSLA", 700.0)    # evicts GOOGL (LRU), cache: [TSLA, AAPL, MSFT]
cache.get("GOOGL")          # returns None (evicted)
```

### Why dummy head/tail?

Without them, every operation needs to check: "Is this the first/last node? Is the list empty?" With dummy nodes, the list is never truly empty (it always has head and tail), and we never need to update head/tail pointers. This eliminates edge cases and simplifies the code significantly.

### Thread-safe version

```python
import threading

class ThreadSafeLRUCache:
    def __init__(self, capacity: int):
        self._cache = LRUCache(capacity)
        self._lock = threading.RLock()  # reentrant lock
    
    def get(self, key: str) -> any:
        with self._lock:
            return self._cache.get(key)
    
    def put(self, key: str, value: any) -> None:
        with self._lock:
            self._cache.put(key, value)
```

### Python shortcut (for interviews where you're allowed stdlib)

```python
from collections import OrderedDict

class LRUCacheSimple:
    """Using OrderedDict — maintains insertion order, supports move_to_end"""
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = OrderedDict()
    
    def get(self, key: str) -> any:
        if key not in self.cache:
            return None
        self.cache.move_to_end(key)  # mark as recently used
        return self.cache[key]
    
    def put(self, key: str, value: any) -> None:
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)  # remove oldest (front)
```

In an interview, mention you know about `OrderedDict` and `functools.lru_cache`, but demonstrate you can implement the data structure from scratch.

---

## Problem 3: Implement a Producer-Consumer System with Monitoring

**Problem:** Build an async system where multiple producers generate market data events, multiple consumers process them, and a monitor tracks throughput, latency, and queue health.

### Intuition

This is the fundamental architecture of any trading system. Market data arrives from multiple exchanges (producers), is processed by multiple strategy instances (consumers), and a monitoring layer watches everything for anomalies.

The key challenges: handling backpressure (what if producers are faster than consumers?), graceful shutdown (don't lose messages), and observability (know when things are going wrong).

### Solution

```python
import asyncio
import time
import random
from dataclasses import dataclass, field
from collections import deque
from typing import Callable, Any

@dataclass
class MarketDataEvent:
    """Represents a market data update from an exchange"""
    symbol: str
    price: float
    volume: int
    timestamp: float  # when the event was created
    source: str       # which producer generated it

@dataclass
class MonitoringMetrics:
    """Tracks system health metrics"""
    events_produced: int = 0
    events_consumed: int = 0
    events_dropped: int = 0
    total_latency: float = 0.0
    max_latency: float = 0.0
    latency_samples: deque = field(default_factory=lambda: deque(maxlen=1000))
    throughput_window: deque = field(default_factory=lambda: deque(maxlen=100))
    
    @property
    def average_latency(self) -> float:
        if not self.latency_samples:
            return 0.0
        return sum(self.latency_samples) / len(self.latency_samples)
    
    @property
    def p99_latency(self) -> float:
        if not self.latency_samples:
            return 0.0
        sorted_samples = sorted(self.latency_samples)
        idx = int(len(sorted_samples) * 0.99)
        return sorted_samples[min(idx, len(sorted_samples) - 1)]
    
    @property
    def throughput_per_second(self) -> float:
        if len(self.throughput_window) < 2:
            return 0.0
        time_span = self.throughput_window[-1] - self.throughput_window[0]
        if time_span == 0:
            return 0.0
        return len(self.throughput_window) / time_span


class MarketDataSystem:
    """
    Complete producer-consumer system with monitoring.
    
    Architecture:
    - Multiple producers push events onto an asyncio.Queue
    - Multiple consumers pull events from the queue and process them
    - A monitor periodically reports metrics and checks for anomalies
    - Bounded queue provides backpressure
    - Graceful shutdown on cancellation
    """
    
    def __init__(self, queue_size: int = 10000):
        self.queue: asyncio.Queue[MarketDataEvent | None] = asyncio.Queue(maxsize=queue_size)
        self.metrics = MonitoringMetrics()
        self.running = False
        self.alert_callbacks: list[Callable[[str, dict], Any]] = []
    
    def register_alert(self, callback: Callable[[str, dict], Any]):
        """Register a callback for when alerts fire"""
        self.alert_callbacks.append(callback)
    
    async def _fire_alert(self, alert_name: str, details: dict):
        """Notify all registered alert handlers"""
        for callback in self.alert_callbacks:
            try:
                if asyncio.iscoroutinefunction(callback):
                    await callback(alert_name, details)
                else:
                    callback(alert_name, details)
            except Exception as e:
                print(f"Alert callback error: {e}")
    
    async def producer(self, producer_id: str, symbols: list[str], 
                       events_per_second: float = 100.0):
        """
        Simulates a market data feed producing events at a given rate.
        
        In reality, this would be reading from a WebSocket connection
        to an exchange, parsing binary market data messages.
        """
        interval = 1.0 / events_per_second
        print(f"Producer {producer_id} started: {len(symbols)} symbols @ "
              f"{events_per_second} events/sec")
        
        try:
            while self.running:
                symbol = random.choice(symbols)
                event = MarketDataEvent(
                    symbol=symbol,
                    price=100.0 + random.gauss(0, 0.5),
                    volume=random.randint(100, 10000),
                    timestamp=time.time(),
                    source=producer_id
                )
                
                try:
                    # put_nowait raises QueueFull if queue is at capacity
                    # This implements "drop newest" backpressure strategy
                    self.queue.put_nowait(event)
                    self.metrics.events_produced += 1
                except asyncio.QueueFull:
                    # Queue full — backpressure! Drop this event and alert
                    self.metrics.events_dropped += 1
                    if self.metrics.events_dropped % 100 == 1:
                        await self._fire_alert("queue_full", {
                            "producer": producer_id,
                            "queue_size": self.queue.qsize(),
                            "total_dropped": self.metrics.events_dropped
                        })
                
                # Simulate realistic arrival rate with jitter
                await asyncio.sleep(interval * random.uniform(0.5, 1.5))
        
        except asyncio.CancelledError:
            print(f"Producer {producer_id} shutting down")
    
    async def consumer(self, consumer_id: str, 
                       process_time_ms: float = 1.0):
        """
        Consumes and processes market data events.
        
        In reality, this would feed data to a strategy model,
        update internal state, potentially generate orders.
        """
        print(f"Consumer {consumer_id} started")
        
        try:
            while self.running:
                try:
                    # Wait for an event with timeout (allows checking self.running)
                    event = await asyncio.wait_for(
                        self.queue.get(), timeout=1.0
                    )
                except asyncio.TimeoutError:
                    continue  # check if still running
                
                if event is None:  # poison pill for shutdown
                    break
                
                # Calculate processing latency (time in queue)
                queue_latency = time.time() - event.timestamp
                
                # Simulate processing time
                await asyncio.sleep(process_time_ms / 1000.0)
                
                # Record metrics
                total_latency = time.time() - event.timestamp
                self.metrics.events_consumed += 1
                self.metrics.latency_samples.append(total_latency)
                self.metrics.max_latency = max(self.metrics.max_latency, total_latency)
                self.metrics.throughput_window.append(time.time())
                
                # Alert on high latency
                if total_latency > 0.1:  # 100ms threshold
                    await self._fire_alert("high_latency", {
                        "consumer": consumer_id,
                        "latency_ms": total_latency * 1000,
                        "event": event.symbol,
                        "source": event.source
                    })
        
        except asyncio.CancelledError:
            print(f"Consumer {consumer_id} shutting down")
    
    async def monitor(self, report_interval: float = 5.0):
        """
        Periodically reports system metrics and checks for anomalies.
        
        This is the core of what you'd build at QRT — watching the system
        and alerting when things go wrong.
        """
        print("Monitor started")
        last_produced = 0
        last_consumed = 0
        
        try:
            while self.running:
                await asyncio.sleep(report_interval)
                
                # Calculate rates since last report
                produced_delta = self.metrics.events_produced - last_produced
                consumed_delta = self.metrics.events_consumed - last_consumed
                produced_rate = produced_delta / report_interval
                consumed_rate = consumed_delta / report_interval
                
                last_produced = self.metrics.events_produced
                last_consumed = self.metrics.events_consumed
                
                # Report
                report = {
                    "queue_depth": self.queue.qsize(),
                    "produced_rate": f"{produced_rate:.1f}/s",
                    "consumed_rate": f"{consumed_rate:.1f}/s",
                    "avg_latency_ms": f"{self.metrics.average_latency * 1000:.2f}",
                    "p99_latency_ms": f"{self.metrics.p99_latency * 1000:.2f}",
                    "max_latency_ms": f"{self.metrics.max_latency * 1000:.2f}",
                    "total_produced": self.metrics.events_produced,
                    "total_consumed": self.metrics.events_consumed,
                    "total_dropped": self.metrics.events_dropped,
                    "drop_rate": f"{self.metrics.events_dropped / max(1, self.metrics.events_produced) * 100:.1f}%"
                }
                print(f"\n{'='*60}")
                print("SYSTEM METRICS REPORT")
                for key, value in report.items():
                    print(f"  {key:20s}: {value}")
                print(f"{'='*60}\n")
                
                # Anomaly detection
                queue_utilization = self.queue.qsize() / self.queue.maxsize
                if queue_utilization > 0.8:
                    await self._fire_alert("queue_near_capacity", {
                        "utilization": f"{queue_utilization*100:.1f}%",
                        "depth": self.queue.qsize()
                    })
                
                if produced_rate > 0 and consumed_rate < produced_rate * 0.5:
                    await self._fire_alert("consumer_falling_behind", {
                        "produced_rate": produced_rate,
                        "consumed_rate": consumed_rate,
                        "ratio": consumed_rate / max(1, produced_rate)
                    })
        
        except asyncio.CancelledError:
            print("Monitor shutting down")
    
    async def run(self, num_producers: int = 3, num_consumers: int = 2,
                  duration: float = 30.0):
        """
        Run the complete system for a specified duration.
        Demonstrates graceful startup and shutdown.
        """
        self.running = True
        
        # Define producer configurations
        symbols_per_exchange = [
            ["AAPL", "GOOGL", "MSFT", "AMZN"],  # Exchange A
            ["TSLA", "META", "NVDA", "AMD"],      # Exchange B
            ["JPM", "GS", "MS", "BAC"],           # Exchange C
        ]
        
        # Create tasks
        tasks = []
        
        # Start monitor
        tasks.append(asyncio.create_task(self.monitor(report_interval=5.0)))
        
        # Start consumers first (so they're ready when data arrives)
        for i in range(num_consumers):
            tasks.append(asyncio.create_task(
                self.consumer(f"consumer-{i}", process_time_ms=2.0)
            ))
        
        # Start producers
        for i in range(num_producers):
            symbols = symbols_per_exchange[i % len(symbols_per_exchange)]
            tasks.append(asyncio.create_task(
                self.producer(f"exchange-{i}", symbols, events_per_second=200.0)
            ))
        
        # Run for specified duration
        await asyncio.sleep(duration)
        
        # Graceful shutdown
        print("\nInitiating graceful shutdown...")
        self.running = False
        
        # Send poison pills to consumers
        for _ in range(num_consumers):
            await self.queue.put(None)
        
        # Wait for all tasks to complete (with timeout)
        try:
            await asyncio.wait_for(
                asyncio.gather(*tasks, return_exceptions=True),
                timeout=5.0
            )
        except asyncio.TimeoutError:
            # Force cancel any remaining tasks
            for task in tasks:
                task.cancel()
            await asyncio.gather(*tasks, return_exceptions=True)
        
        print(f"\nFinal stats: produced={self.metrics.events_produced}, "
              f"consumed={self.metrics.events_consumed}, "
              f"dropped={self.metrics.events_dropped}")


# Alert handler example
async def alert_handler(alert_name: str, details: dict):
    """In production, this would send to PagerDuty, Slack, etc."""
    print(f"🚨 ALERT [{alert_name}]: {details}")


# Run the system
async def main():
    system = MarketDataSystem(queue_size=5000)
    system.register_alert(alert_handler)
    await system.run(num_producers=3, num_consumers=2, duration=30.0)

# asyncio.run(main())
```

### Key design decisions explained

**Bounded queue with `put_nowait`:** We chose "drop newest" backpressure — if the queue is full, the newest event is dropped rather than blocking the producer. Alternative approaches include blocking (`await queue.put()` which would pause the producer) or dropping oldest (dequeue one item to make room). In market data, dropping newest is common because the most recent data will arrive soon anyway.

**Poison pill shutdown:** We send `None` to the queue as a shutdown signal to consumers. This ensures consumers finish processing their current event before shutting down (no message loss). Alternative: `task.cancel()` would interrupt mid-processing.

**Separate monitor task:** The monitor runs independently and observes the system without interfering. It accesses shared state (metrics) but since asyncio is single-threaded, there are no race conditions — metrics are only modified during await points.

---

## Problem 4: Implement a Real-Time Moving Average (Streaming Algorithm)

**Problem:** Implement a class that efficiently computes the moving average over the last N values, supporting real-time streaming updates.

### Intuition

A naive approach would store all N values and recompute the average each time. That's O(N) per update. We can do O(1) per update by maintaining a running sum — when a new value arrives, add it to the sum. When the window is full, subtract the oldest value (which is leaving the window) from the sum.

This is the same technique used in real-time trading signal computation: maintaining rolling statistics (mean, variance, min, max) over sliding windows of market data.

### Solution

```python
from collections import deque
import math

class MovingAverage:
    """
    O(1) moving average over a sliding window of N values.
    
    Maintains:
    - A deque of the last N values (for knowing what to subtract)
    - A running sum (for O(1) average computation)
    
    When a new value arrives:
    1. If window is full, subtract oldest from sum, remove from deque
    2. Add new value to sum and deque
    3. Average = sum / count
    """
    
    def __init__(self, window_size: int):
        self.window_size = window_size
        self.window: deque[float] = deque()
        self.sum: float = 0.0
    
    def add(self, value: float) -> float:
        """Add a value and return the current moving average."""
        if len(self.window) >= self.window_size:
            # Window full — remove oldest
            oldest = self.window.popleft()
            self.sum -= oldest
        
        self.window.append(value)
        self.sum += value
        
        return self.sum / len(self.window)
    
    @property
    def average(self) -> float:
        if not self.window:
            return 0.0
        return self.sum / len(self.window)
    
    @property
    def count(self) -> int:
        return len(self.window)
    
    @property
    def is_full(self) -> bool:
        return len(self.window) >= self.window_size


class ExponentialMovingAverage:
    """
    EMA gives more weight to recent values. No fixed window size.
    
    EMA_new = alpha * value + (1 - alpha) * EMA_old
    
    alpha (smoothing factor) = 2 / (span + 1)
    where span is the "equivalent window size"
    
    Advantage over simple MA: O(1) with O(1) space (no need to store window).
    Used extensively in trading for signal smoothing.
    """
    
    def __init__(self, span: int):
        self.alpha = 2.0 / (span + 1)
        self.value: float | None = None
    
    def add(self, value: float) -> float:
        if self.value is None:
            self.value = value
        else:
            self.value = self.alpha * value + (1 - self.alpha) * self.value
        return self.value
    
    @property
    def average(self) -> float:
        return self.value if self.value is not None else 0.0


class StreamingStatistics:
    """
    Maintains rolling mean, variance, min, max over a sliding window.
    All operations O(1) amortized.
    
    This is what you'd use in a trading system to compute real-time
    statistics on price movements, spreads, volumes, etc.
    """
    
    def __init__(self, window_size: int):
        self.window_size = window_size
        self.window: deque[float] = deque()
        self.sum: float = 0.0
        self.sum_sq: float = 0.0  # sum of squares for variance
        
        # For O(1) min/max, we use monotonic deques
        # (stores indices of potential min/max values)
        self.min_deque: deque[int] = deque()  # indices of increasing values
        self.max_deque: deque[int] = deque()  # indices of decreasing values
        self.index: int = 0
        self.values_by_index: dict[int, float] = {}
    
    def add(self, value: float) -> dict:
        """Add a value and return current statistics."""
        current_index = self.index
        self.index += 1
        self.values_by_index[current_index] = value
        
        # Remove oldest if window full
        if len(self.window) >= self.window_size:
            oldest = self.window.popleft()
            self.sum -= oldest
            self.sum_sq -= oldest * oldest
            oldest_index = current_index - self.window_size
            self.values_by_index.pop(oldest_index, None)
            
            # Remove expired indices from min/max deques
            while self.min_deque and self.min_deque[0] <= oldest_index:
                self.min_deque.popleft()
            while self.max_deque and self.max_deque[0] <= oldest_index:
                self.max_deque.popleft()
        
        # Add new value
        self.window.append(value)
        self.sum += value
        self.sum_sq += value * value
        
        # Maintain min deque (increasing from front)
        # Remove from back any values >= new value (they can never be the minimum)
        while (self.min_deque and 
               self.values_by_index.get(self.min_deque[-1], float('inf')) >= value):
            self.min_deque.pop()
        self.min_deque.append(current_index)
        
        # Maintain max deque (decreasing from front)
        while (self.max_deque and 
               self.values_by_index.get(self.max_deque[-1], float('-inf')) <= value):
            self.max_deque.pop()
        self.max_deque.append(current_index)
        
        n = len(self.window)
        mean = self.sum / n
        
        # Variance using sum of squares formula: var = E[X²] - E[X]²
        variance = (self.sum_sq / n) - (mean * mean) if n > 1 else 0.0
        # Correct for potential floating point negativity
        variance = max(0.0, variance)
        
        return {
            "mean": mean,
            "std": math.sqrt(variance),
            "min": self.values_by_index[self.min_deque[0]],
            "max": self.values_by_index[self.max_deque[0]],
            "count": n
        }


# Trading use case: computing real-time Bollinger Bands
class BollingerBands:
    """
    Bollinger Bands = Moving Average ± (k * Standard Deviation)
    
    Used to identify when a stock's price is abnormally high or low
    relative to its recent history.
    """
    
    def __init__(self, window: int = 20, num_std: float = 2.0):
        self.stats = StreamingStatistics(window)
        self.num_std = num_std
    
    def update(self, price: float) -> dict:
        s = self.stats.add(price)
        return {
            "middle": s["mean"],
            "upper": s["mean"] + self.num_std * s["std"],
            "lower": s["mean"] - self.num_std * s["std"],
            "price": price,
            "position": (price - s["mean"]) / (s["std"] if s["std"] > 0 else 1)
            # position > 2 means price is above upper band (overbought)
            # position < -2 means price is below lower band (oversold)
        }


# Usage
ma = MovingAverage(window_size=20)
for price in [100.0, 101.5, 99.8, 102.3, 101.1]:
    avg = ma.add(price)
    print(f"Price: {price}, MA(20): {avg:.2f}")

bb = BollingerBands(window=20, num_std=2.0)
# After feeding 20+ prices, bb.update(price) gives meaningful bands
```

### Why the monotonic deque for min/max?

Without it, finding the minimum in a sliding window would require scanning all N values (O(N) per update). The monotonic deque maintains a list of "potential minimums" — values that could become the minimum as older values leave the window.

The key insight: if value[i] < value[j] and i > j (value i is newer AND smaller), then value[j] can NEVER be the minimum because value[i] will outlast it in the window. So we can discard value[j]. This gives us O(1) amortized min/max queries.

---

## Problem 5: Implement a Simple Order Book

**Problem:** Implement a limit order book that supports: adding orders, canceling orders, matching market orders, and querying the top of book.

### Intuition

An order book needs to efficiently support: finding the best price (max bid, min ask), adding/removing orders at any price, and matching incoming aggressive orders against resting orders in price-time priority.

Data structure choice: a sorted structure for price levels (so we can find best bid/ask quickly) + a queue at each price level (for time priority among orders at the same price).

### Solution

```python
from collections import defaultdict, deque
from dataclasses import dataclass, field
from enum import Enum
import heapq
from typing import Optional
import time


class Side(Enum):
    BUY = "BUY"
    SELL = "SELL"


@dataclass
class Order:
    order_id: str
    symbol: str
    side: Side
    price: float
    quantity: int
    timestamp: float = field(default_factory=time.time)
    remaining_quantity: int = field(init=False)
    
    def __post_init__(self):
        self.remaining_quantity = self.quantity


@dataclass
class Fill:
    """Represents a trade execution"""
    aggressor_order_id: str
    passive_order_id: str
    price: float
    quantity: int
    timestamp: float = field(default_factory=time.time)


class PriceLevel:
    """
    All orders at a specific price, in time order (FIFO).
    
    Orders are matched in the order they arrived (time priority).
    """
    
    def __init__(self, price: float):
        self.price = price
        self.orders: deque[Order] = deque()
        self.total_quantity: int = 0
    
    def add_order(self, order: Order):
        self.orders.append(order)
        self.total_quantity += order.remaining_quantity
    
    def remove_order(self, order: Order):
        self.orders.remove(order)
        self.total_quantity -= order.remaining_quantity
    
    def match(self, quantity: int) -> list[tuple[Order, int]]:
        """
        Match against orders at this level up to `quantity`.
        Returns list of (order, fill_quantity) tuples.
        """
        fills = []
        remaining = quantity
        
        while remaining > 0 and self.orders:
            front_order = self.orders[0]
            fill_qty = min(remaining, front_order.remaining_quantity)
            
            front_order.remaining_quantity -= fill_qty
            self.total_quantity -= fill_qty
            remaining -= fill_qty
            
            fills.append((front_order, fill_qty))
            
            if front_order.remaining_quantity == 0:
                self.orders.popleft()  # fully filled, remove from book
        
        return fills
    
    @property
    def is_empty(self) -> bool:
        return len(self.orders) == 0


class OrderBook:
    """
    Limit Order Book implementation.
    
    Structure:
    - Bid side: sorted by price DESCENDING (best bid = highest price)
    - Ask side: sorted by price ASCENDING (best ask = lowest price)
    - Within each price level: FIFO queue (time priority)
    
    We use sorted dictionaries (via maintaining sorted price lists)
    and a heap for efficient best-price lookup.
    
    Operations:
    - add_limit_order: O(log P) where P = number of price levels
    - cancel_order: O(1) lookup + O(K) removal from deque
    - match_market_order: O(F) where F = fills generated
    - get_best_bid/ask: O(1) amortized with heap
    """
    
    def __init__(self, symbol: str):
        self.symbol = symbol
        
        # Price level storage
        self.bid_levels: dict[float, PriceLevel] = {}   # price → PriceLevel
        self.ask_levels: dict[float, PriceLevel] = {}   # price → PriceLevel
        
        # Heaps for efficient best-price access
        # Max-heap for bids (negate prices since heapq is min-heap)
        self.bid_prices: list[float] = []   # negated prices for max-heap behavior
        self.ask_prices: list[float] = []   # min-heap
        
        # Order lookup for O(1) cancel
        self.orders: dict[str, Order] = {}  # order_id → Order
        
        # Trade history
        self.fills: list[Fill] = []
    
    def add_limit_order(self, order: Order) -> list[Fill]:
        """
        Add a limit order to the book.
        
        First, check if it crosses the spread (can immediately match).
        If so, match as much as possible. Any remaining quantity rests in the book.
        
        Returns list of fills generated.
        """
        fills = []
        
        # Check for immediate matching (order crosses the spread)
        if order.side == Side.BUY:
            # Buy order can match against ask side if buy_price >= best_ask
            fills = self._match_against_side(order, self.ask_levels, self.ask_prices, 
                                             is_ask_side=True)
        else:
            # Sell order can match against bid side if sell_price <= best_bid
            fills = self._match_against_side(order, self.bid_levels, self.bid_prices,
                                             is_ask_side=False)
        
        # If order has remaining quantity, rest it in the book
        if order.remaining_quantity > 0:
            self._add_to_book(order)
        
        return fills
    
    def _match_against_side(self, aggressor: Order, levels: dict, 
                           price_heap: list, is_ask_side: bool) -> list[Fill]:
        """Match an aggressive order against the opposite side."""
        fills = []
        
        while aggressor.remaining_quantity > 0 and price_heap:
            # Get best price on opposite side
            if is_ask_side:
                best_price = price_heap[0]  # min-heap: best ask is lowest
                # Buy order matches if buy_price >= ask_price
                if aggressor.price < best_price:
                    break  # can't match, order price doesn't reach best ask
            else:
                best_price = -price_heap[0]  # max-heap (negated): best bid is highest
                # Sell order matches if sell_price <= bid_price
                if aggressor.price > best_price:
                    break  # can't match
            
            # Match against orders at this price level
            level = levels[best_price]
            level_fills = level.match(aggressor.remaining_quantity)
            
            for passive_order, fill_qty in level_fills:
                fill = Fill(
                    aggressor_order_id=aggressor.order_id,
                    passive_order_id=passive_order.order_id,
                    price=best_price,  # fills at passive order's price
                    quantity=fill_qty
                )
                fills.append(fill)
                self.fills.append(fill)
                aggressor.remaining_quantity -= fill_qty
                
                # Remove fully filled passive order from our lookup
                if passive_order.remaining_quantity == 0:
                    del self.orders[passive_order.order_id]
            
            # Remove empty price level
            if level.is_empty:
                del levels[best_price]
                heapq.heappop(price_heap)
        
        return fills
    
    def _add_to_book(self, order: Order):
        """Add an order to rest in the book (no immediate match)."""
        self.orders[order.order_id] = order
        
        if order.side == Side.BUY:
            if order.price not in self.bid_levels:
                self.bid_levels[order.price] = PriceLevel(order.price)
                heapq.heappush(self.bid_prices, -order.price)  # negate for max-heap
            self.bid_levels[order.price].add_order(order)
        else:
            if order.price not in self.ask_levels:
                self.ask_levels[order.price] = PriceLevel(order.price)
                heapq.heappush(self.ask_prices, order.price)
            self.ask_levels[order.price].add_order(order)
    
    def cancel_order(self, order_id: str) -> bool:
        """Cancel an order by ID. Returns True if found and cancelled."""
        if order_id not in self.orders:
            return False
        
        order = self.orders[order_id]
        del self.orders[order_id]
        
        if order.side == Side.BUY:
            if order.price in self.bid_levels:
                self.bid_levels[order.price].remove_order(order)
                if self.bid_levels[order.price].is_empty:
                    del self.bid_levels[order.price]
                    # Note: lazy deletion from heap (we'll skip empty levels during matching)
        else:
            if order.price in self.ask_levels:
                self.ask_levels[order.price].remove_order(order)
                if self.ask_levels[order.price].is_empty:
                    del self.ask_levels[order.price]
        
        return True
    
    def submit_market_order(self, side: Side, quantity: int) -> list[Fill]:
        """
        Submit a market order (matches at best available prices).
        Uses a very aggressive limit price to match against everything.
        """
        # Market order = limit order at extremely aggressive price
        price = float('inf') if side == Side.BUY else 0.0
        order = Order(
            order_id=f"MKT-{time.time_ns()}",
            symbol=self.symbol,
            side=side,
            price=price,
            quantity=quantity
        )
        return self.add_limit_order(order)
    
    @property
    def best_bid(self) -> Optional[tuple[float, int]]:
        """Returns (price, total_quantity) of best bid, or None if empty."""
        # Clean up stale heap entries
        while self.bid_prices:
            price = -self.bid_prices[0]
            if price in self.bid_levels and not self.bid_levels[price].is_empty:
                return (price, self.bid_levels[price].total_quantity)
            heapq.heappop(self.bid_prices)
        return None
    
    @property
    def best_ask(self) -> Optional[tuple[float, int]]:
        """Returns (price, total_quantity) of best ask, or None if empty."""
        while self.ask_prices:
            price = self.ask_prices[0]
            if price in self.ask_levels and not self.ask_levels[price].is_empty:
                return (price, self.ask_levels[price].total_quantity)
            heapq.heappop(self.ask_prices)
        return None
    
    @property
    def spread(self) -> Optional[float]:
        """Current bid-ask spread."""
        bid = self.best_bid
        ask = self.best_ask
        if bid and ask:
            return ask[0] - bid[0]
        return None
    
    @property
    def midpoint(self) -> Optional[float]:
        """Midpoint price between best bid and best ask."""
        bid = self.best_bid
        ask = self.best_ask
        if bid and ask:
            return (bid[0] + ask[0]) / 2.0
        return None
    
    def get_depth(self, levels: int = 5) -> dict:
        """Get top N levels on each side."""
        bids = []
        ask_list = []
        
        # Get top bid levels (sorted descending)
        bid_prices_sorted = sorted(
            [p for p in self.bid_levels if not self.bid_levels[p].is_empty],
            reverse=True
        )[:levels]
        for price in bid_prices_sorted:
            bids.append({"price": price, "quantity": self.bid_levels[price].total_quantity})
        
        # Get top ask levels (sorted ascending)
        ask_prices_sorted = sorted(
            [p for p in self.ask_levels if not self.ask_levels[p].is_empty]
        )[:levels]
        for price in ask_prices_sorted:
            ask_list.append({"price": price, "quantity": self.ask_levels[price].total_quantity})
        
        return {"bids": bids, "asks": ask_list}


# Usage demonstration
book = OrderBook("AAPL")

# Add some sell orders (ask side)
book.add_limit_order(Order("S1", "AAPL", Side.SELL, 101.00, 100))
book.add_limit_order(Order("S2", "AAPL", Side.SELL, 101.00, 200))
book.add_limit_order(Order("S3", "AAPL", Side.SELL, 101.50, 300))

# Add some buy orders (bid side)
book.add_limit_order(Order("B1", "AAPL", Side.BUY, 100.50, 150))
book.add_limit_order(Order("B2", "AAPL", Side.BUY, 100.50, 250))
book.add_limit_order(Order("B3", "AAPL", Side.BUY, 100.00, 500))

print(f"Best bid: {book.best_bid}")   # (100.50, 400)
print(f"Best ask: {book.best_ask}")   # (101.00, 300)
print(f"Spread: {book.spread}")       # 0.50
print(f"Midpoint: {book.midpoint}")   # 100.75

# Submit a buy market order for 250 shares
fills = book.submit_market_order(Side.BUY, 250)
for fill in fills:
    print(f"Filled {fill.quantity} @ {fill.price} against {fill.passive_order_id}")
# Fills: 100 @ 101.00 (from S1), 150 @ 101.00 (partial from S2)

print(f"New best ask: {book.best_ask}")  # (101.00, 50) — S2 has 50 remaining

# Cancel an order
book.cancel_order("B3")
print(f"Depth: {book.get_depth(3)}")
```

### Key design decisions

**Heap + dictionary:** We use a heap (priority queue) for efficient access to the best price, and a dictionary for O(1) access to any price level. The heap might contain stale entries (prices where all orders have been cancelled), so we do "lazy cleanup" — when we look at the top of the heap, we verify the price level still exists and has orders.

**Price-time priority:** Within a price level, orders are in a FIFO queue. The first order to arrive at a price gets filled first. This is how most exchanges work (some use pro-rata for certain products).

**Fills at passive price:** When an aggressive buy order crosses the spread, it fills at the ASK price (the passive order's price), not the aggressive order's price. This is the standard exchange convention — the resting order's price is honored.

---

## Problem 6: Implement a Retry with Exponential Backoff and Jitter

**Problem:** Implement a robust retry mechanism with exponential backoff, jitter, and configurable retry conditions. This is essential for any system communicating with external services.

### Intuition

When a network request fails, you shouldn't retry immediately — the server might be overloaded, and immediate retries would make it worse. Exponential backoff means waiting 1s, then 2s, then 4s, then 8s... This gives the server time to recover.

But if 100 clients all use the same backoff schedule, they'll all retry at the same times (the "thundering herd" problem). **Jitter** adds randomness to the wait time so retries are spread out.

### Solution

```python
import asyncio
import random
import time
import functools
from typing import Callable, Type, Tuple, Optional, Any
from dataclasses import dataclass
from enum import Enum


class BackoffStrategy(Enum):
    EXPONENTIAL = "exponential"      # wait = base * 2^attempt
    LINEAR = "linear"                # wait = base * attempt
    CONSTANT = "constant"            # wait = base (always the same)


class JitterStrategy(Enum):
    NONE = "none"                    # no jitter
    FULL = "full"                    # uniform random [0, calculated_wait]
    EQUAL = "equal"                  # calculated_wait/2 + uniform [0, calculated_wait/2]
    DECORRELATED = "decorrelated"    # random between base and previous_wait * 3


@dataclass
class RetryConfig:
    """Configuration for retry behavior"""
    max_attempts: int = 3
    base_delay: float = 1.0          # base wait time in seconds
    max_delay: float = 60.0          # cap on wait time
    backoff_strategy: BackoffStrategy = BackoffStrategy.EXPONENTIAL
    jitter_strategy: JitterStrategy = JitterStrategy.FULL
    retryable_exceptions: Tuple[Type[Exception], ...] = (Exception,)
    on_retry: Optional[Callable] = None  # callback before each retry


class RetryExhausted(Exception):
    """All retry attempts failed"""
    def __init__(self, last_exception: Exception, attempts: int):
        self.last_exception = last_exception
        self.attempts = attempts
        super().__init__(f"All {attempts} retry attempts failed. Last error: {last_exception}")


class RetryExecutor:
    """
    Executes a function with configurable retry logic.
    
    Features:
    - Exponential/linear/constant backoff
    - Jitter to prevent thundering herd
    - Configurable retryable exceptions
    - Maximum delay cap
    - Retry callbacks (for logging/metrics)
    - Both sync and async support
    """
    
    def __init__(self, config: RetryConfig):
        self.config = config
        self._previous_delay = config.base_delay  # for decorrelated jitter
    
    def _calculate_delay(self, attempt: int) -> float:
        """Calculate the base delay for this attempt number."""
        cfg = self.config
        
        if cfg.backoff_strategy == BackoffStrategy.EXPONENTIAL:
            delay = cfg.base_delay * (2 ** attempt)
        elif cfg.backoff_strategy == BackoffStrategy.LINEAR:
            delay = cfg.base_delay * (attempt + 1)
        else:  # CONSTANT
            delay = cfg.base_delay
        
        # Apply jitter
        delay = self._apply_jitter(delay)
        
        # Cap at max delay
        delay = min(delay, cfg.max_delay)
        
        self._previous_delay = delay
        return delay
    
    def _apply_jitter(self, delay: float) -> float:
        """Apply jitter strategy to prevent thundering herd."""
        jitter = self.config.jitter_strategy
        
        if jitter == JitterStrategy.NONE:
            return delay
        elif jitter == JitterStrategy.FULL:
            # Random between 0 and delay
            return random.uniform(0, delay)
        elif jitter == JitterStrategy.EQUAL:
            # Half fixed + half random (less aggressive jitter)
            half = delay / 2
            return half + random.uniform(0, half)
        elif jitter == JitterStrategy.DECORRELATED:
            # Based on previous delay (AWS recommendation)
            return random.uniform(self.config.base_delay, self._previous_delay * 3)
        
        return delay
    
    async def execute_async(self, func: Callable, *args, **kwargs) -> Any:
        """Execute an async function with retries."""
        last_exception = None
        
        for attempt in range(self.config.max_attempts):
            try:
                return await func(*args, **kwargs)
            except self.config.retryable_exceptions as e:
                last_exception = e
                
                if attempt == self.config.max_attempts - 1:
                    break  # last attempt, don't sleep
                
                delay = self._calculate_delay(attempt)
                
                # Call retry callback if configured
                if self.config.on_retry:
                    retry_info = {
                        "attempt": attempt + 1,
                        "max_attempts": self.config.max_attempts,
                        "exception": e,
                        "next_delay": delay
                    }
                    if asyncio.iscoroutinefunction(self.config.on_retry):
                        await self.config.on_retry(retry_info)
                    else:
                        self.config.on_retry(retry_info)
                
                await asyncio.sleep(delay)
            except Exception as e:
                # Non-retryable exception — fail immediately
                raise
        
        raise RetryExhausted(last_exception, self.config.max_attempts)
    
    def execute_sync(self, func: Callable, *args, **kwargs) -> Any:
        """Execute a sync function with retries."""
        last_exception = None
        
        for attempt in range(self.config.max_attempts):
            try:
                return func(*args, **kwargs)
            except self.config.retryable_exceptions as e:
                last_exception = e
                
                if attempt == self.config.max_attempts - 1:
                    break
                
                delay = self._calculate_delay(attempt)
                
                if self.config.on_retry:
                    self.config.on_retry({
                        "attempt": attempt + 1,
                        "max_attempts": self.config.max_attempts,
                        "exception": e,
                        "next_delay": delay
                    })
                
                time.sleep(delay)
            except Exception:
                raise
        
        raise RetryExhausted(last_exception, self.config.max_attempts)


# Decorator versions for convenience
def retry_async(max_attempts=3, base_delay=1.0, max_delay=60.0,
                backoff=BackoffStrategy.EXPONENTIAL,
                jitter=JitterStrategy.FULL,
                exceptions=(Exception,)):
    """Decorator for async functions with retry logic."""
    
    def decorator(func):
        @functools.wraps(func)
        async def wrapper(*args, **kwargs):
            config = RetryConfig(
                max_attempts=max_attempts,
                base_delay=base_delay,
                max_delay=max_delay,
                backoff_strategy=backoff,
                jitter_strategy=jitter,
                retryable_exceptions=exceptions,
                on_retry=lambda info: print(
                    f"Retry {info['attempt']}/{info['max_attempts']} "
                    f"for {func.__name__}: {info['exception']}. "
                    f"Waiting {info['next_delay']:.2f}s"
                )
            )
            executor = RetryExecutor(config)
            return await executor.execute_async(func, *args, **kwargs)
        return wrapper
    return decorator


# Usage examples

@retry_async(
    max_attempts=5,
    base_delay=0.5,
    max_delay=30.0,
    exceptions=(ConnectionError, TimeoutError, IOError)
)
async def fetch_market_data(symbol: str) -> dict:
    """Fetch market data from exchange API — retries on network errors"""
    async with aiohttp.ClientSession() as session:
        async with session.get(f"https://api.exchange.com/data/{symbol}") as resp:
            if resp.status == 429:  # rate limited
                raise ConnectionError("Rate limited")
            if resp.status >= 500:  # server error
                raise ConnectionError(f"Server error: {resp.status}")
            return await resp.json()


@retry_async(
    max_attempts=3,
    base_delay=0.1,
    exceptions=(ConnectionError,)
)
async def submit_order(order: dict) -> dict:
    """Submit order to exchange — retry on connection failure only.
    
    Note: We must ensure idempotency! The order has a client_order_id
    that the exchange uses to deduplicate.
    """
    # client_order_id ensures that retrying doesn't create duplicate orders
    return await exchange_client.submit(order)


# More sophisticated: circuit breaker + retry combined
class ResilientClient:
    """Combines retry, circuit breaker, and timeout for robust external calls."""
    
    def __init__(self):
        self.circuit_breaker = CircuitBreaker(
            failure_threshold=5, recovery_timeout=30.0
        )
        self.retry_config = RetryConfig(
            max_attempts=3,
            base_delay=0.2,
            max_delay=5.0,
            backoff_strategy=BackoffStrategy.EXPONENTIAL,
            jitter_strategy=JitterStrategy.FULL,
            retryable_exceptions=(ConnectionError, TimeoutError)
        )
    
    async def call(self, func, *args, **kwargs):
        """Execute with circuit breaker wrapping retry logic."""
        async def retryable():
            executor = RetryExecutor(self.retry_config)
            return await executor.execute_async(func, *args, **kwargs)
        
        # Circuit breaker wraps the retry — if retries are exhausted,
        # that counts as a circuit breaker failure
        return await self.circuit_breaker.call(retryable)
```

### Why different jitter strategies?

**Full jitter** (uniform [0, delay]): Maximum spread of retry times. Best at preventing thundering herd. But on average you wait half as long as the calculated delay, so you retry more aggressively.

**Equal jitter** (delay/2 + uniform [0, delay/2]): Guaranteed minimum wait of delay/2. Less aggressive spread but ensures you don't retry too quickly.

**Decorrelated jitter** (AWS recommended): Each wait is independent of the calculated backoff — it's random between base and 3x the previous actual wait. This creates a random walk of wait times that naturally spreads out retries over time.

---

## Problem 7: Implement a Simple Pub/Sub Event System

**Problem:** Implement an in-process publish/subscribe system that decouples components. This is the foundation of event-driven architectures within a single service.

### Intuition

In a trading system, you have many components that need to react to events: a fill arrives → position manager updates position, risk checker updates exposure, PnL calculator updates PnL, blotter updates display. You don't want the fill handler to call each of these directly (tight coupling). Instead, it publishes a "fill received" event, and each interested component subscribes to that event type.

### Solution

```python
import asyncio
from collections import defaultdict
from typing import Callable, Any, TypeVar, Generic, Type
from dataclasses import dataclass, field
import time
import weakref
import functools


# Type-safe event definitions
@dataclass(frozen=True)
class Event:
    """Base class for all events"""
    timestamp: float = field(default_factory=time.time)

@dataclass(frozen=True)
class MarketDataEvent(Event):
    symbol: str = ""
    price: float = 0.0
    volume: int = 0

@dataclass(frozen=True)
class OrderFilledEvent(Event):
    order_id: str = ""
    symbol: str = ""
    side: str = ""
    price: float = 0.0
    quantity: int = 0

@dataclass(frozen=True)
class RiskBreachEvent(Event):
    breach_type: str = ""
    current_value: float = 0.0
    limit: float = 0.0
    symbol: str = ""

@dataclass(frozen=True)
class SystemAlertEvent(Event):
    severity: str = ""  # "INFO", "WARNING", "CRITICAL"
    component: str = ""
    message: str = ""


class EventBus:
    """
    Async publish/subscribe event bus.
    
    Features:
    - Type-safe event subscription (subscribe to specific event types)
    - Async and sync handler support
    - Handler priority (higher priority handlers run first)
    - Dead letter handling (what happens when a handler fails)
    - Metrics (event counts, handler latencies)
    - Weak references to handlers (auto-cleanup when subscriber is GC'd)
    - Event filtering (subscriber can specify a predicate)
    
    Design decisions:
    - Handlers run concurrently (asyncio.gather) for speed
    - A failing handler doesn't prevent other handlers from running
    - Events are immutable (frozen dataclass) to prevent mutation after publish
    """
    
    def __init__(self):
        # event_type → list of (priority, handler, filter)
        self._subscribers: dict[Type[Event], list[tuple[int, Callable, Callable | None]]] = defaultdict(list)
        self._dead_letter_handlers: list[Callable] = []
        self._metrics = {
            "events_published": defaultdict(int),
            "events_handled": defaultdict(int),
            "handler_errors": defaultdict(int),
            "handler_latencies": defaultdict(list)
        }
    
    def subscribe(self, event_type: Type[Event], handler: Callable, 
                  priority: int = 0, filter_fn: Callable[[Event], bool] | None = None):
        """
        Subscribe a handler to an event type.
        
        Args:
            event_type: The event class to subscribe to
            handler: Async or sync callable that receives the event
            priority: Higher priority handlers run first (default 0)
            filter_fn: Optional predicate — handler only called if filter returns True
        """
        self._subscribers[event_type].append((priority, handler, filter_fn))
        # Sort by priority descending (highest first)
        self._subscribers[event_type].sort(key=lambda x: -x[0])
    
    def unsubscribe(self, event_type: Type[Event], handler: Callable):
        """Remove a handler from an event type."""
        self._subscribers[event_type] = [
            (p, h, f) for p, h, f in self._subscribers[event_type]
            if h != handler
        ]
    
    def on_dead_letter(self, handler: Callable):
        """Register a handler for events that no subscriber processes."""
        self._dead_letter_handlers.append(handler)
    
    async def publish(self, event: Event):
        """
        Publish an event to all subscribers of its type.
        
        Also publishes to subscribers of parent event types
        (e.g., if you subscribe to Event, you get ALL events).
        """
        event_type = type(event)
        self._metrics["events_published"][event_type.__name__] += 1
        
        # Collect all applicable handlers (including parent type subscribers)
        handlers_to_run = []
        for cls in type(event).__mro__:
            if cls in self._subscribers:
                for priority, handler, filter_fn in self._subscribers[cls]:
                    # Apply filter if present
                    if filter_fn is None or filter_fn(event):
                        handlers_to_run.append((priority, handler))
        
        if not handlers_to_run:
            # No handlers — dead letter
            for dl_handler in self._dead_letter_handlers:
                await self._invoke(dl_handler, event)
            return
        
        # Sort by priority and run concurrently
        handlers_to_run.sort(key=lambda x: -x[0])
        
        # Group by priority level — same priority runs concurrently,
        # different priorities run sequentially (higher first)
        from itertools import groupby
        for priority, group in groupby(handlers_to_run, key=lambda x: x[0]):
            tasks = []
            for _, handler in group:
                tasks.append(self._invoke_with_metrics(handler, event))
            await asyncio.gather(*tasks)
    
    async def _invoke(self, handler: Callable, event: Event):
        """Invoke a handler (async or sync)."""
        if asyncio.iscoroutinefunction(handler):
            await handler(event)
        else:
            handler(event)
    
    async def _invoke_with_metrics(self, handler: Callable, event: Event):
        """Invoke handler with error handling and metrics."""
        handler_name = getattr(handler, '__name__', str(handler))
        start = time.perf_counter()
        
        try:
            await self._invoke(handler, event)
            elapsed = time.perf_counter() - start
            self._metrics["events_handled"][handler_name] += 1
            self._metrics["handler_latencies"][handler_name].append(elapsed)
            # Keep only last 100 latency samples
            if len(self._metrics["handler_latencies"][handler_name]) > 100:
                self._metrics["handler_latencies"][handler_name] = \
                    self._metrics["handler_latencies"][handler_name][-100:]
        except Exception as e:
            self._metrics["handler_errors"][handler_name] += 1
            print(f"Handler {handler_name} failed for {type(event).__name__}: {e}")
            # Don't re-raise — other handlers should still run
    
    def get_metrics(self) -> dict:
        """Get current metrics snapshot."""
        result = {
            "events_published": dict(self._metrics["events_published"]),
            "events_handled": dict(self._metrics["events_handled"]),
            "handler_errors": dict(self._metrics["handler_errors"]),
            "handler_avg_latency_ms": {}
        }
        for handler, latencies in self._metrics["handler_latencies"].items():
            if latencies:
                result["handler_avg_latency_ms"][handler] = \
                    sum(latencies) / len(latencies) * 1000
        return result


# Usage: Building a trading system with event-driven architecture

class PositionManager:
    """Updates positions based on fill events"""
    
    def __init__(self, event_bus: EventBus):
        self.positions: dict[str, int] = defaultdict(int)  # symbol → quantity
        event_bus.subscribe(OrderFilledEvent, self.on_fill, priority=10)
    
    async def on_fill(self, event: OrderFilledEvent):
        if event.side == "BUY":
            self.positions[event.symbol] += event.quantity
        else:
            self.positions[event.symbol] -= event.quantity
        print(f"[PositionMgr] {event.symbol} position: {self.positions[event.symbol]}")


class RiskManager:
    """Monitors positions and publishes risk breach events"""
    
    def __init__(self, event_bus: EventBus, position_limits: dict[str, int]):
        self.event_bus = event_bus
        self.position_limits = position_limits
        self.positions: dict[str, int] = defaultdict(int)
        event_bus.subscribe(OrderFilledEvent, self.on_fill, priority=5)
    
    async def on_fill(self, event: OrderFilledEvent):
        # Update our position tracking
        delta = event.quantity if event.side == "BUY" else -event.quantity
        self.positions[event.symbol] += delta
        
        # Check limits
        limit = self.position_limits.get(event.symbol, 10000)
        if abs(self.positions[event.symbol]) > limit:
            await self.event_bus.publish(RiskBreachEvent(
                breach_type="POSITION_LIMIT",
                current_value=float(abs(self.positions[event.symbol])),
                limit=float(limit),
                symbol=event.symbol
            ))


class PnLCalculator:
    """Calculates realized PnL from fills"""
    
    def __init__(self, event_bus: EventBus):
        self.realized_pnl: float = 0.0
        self.avg_prices: dict[str, float] = {}
        self.positions: dict[str, int] = defaultdict(int)
        event_bus.subscribe(OrderFilledEvent, self.on_fill, priority=3)
    
    async def on_fill(self, event: OrderFilledEvent):
        symbol = event.symbol
        
        if event.side == "BUY":
            # Update average price
            current_pos = self.positions[symbol]
            current_avg = self.avg_prices.get(symbol, 0.0)
            new_pos = current_pos + event.quantity
            if new_pos > 0:
                self.avg_prices[symbol] = (
                    (current_avg * current_pos + event.price * event.quantity) / new_pos
                )
            self.positions[symbol] = new_pos
        else:
            # Selling: realize PnL
            avg_entry = self.avg_prices.get(symbol, event.price)
            pnl = (event.price - avg_entry) * event.quantity
            self.realized_pnl += pnl
            self.positions[symbol] -= event.quantity
            print(f"[PnL] Trade PnL: ${pnl:.2f}, Total realized: ${self.realized_pnl:.2f}")


class AlertService:
    """Sends alerts on risk breaches and system issues"""
    
    def __init__(self, event_bus: EventBus):
        event_bus.subscribe(RiskBreachEvent, self.on_risk_breach, priority=100)
        event_bus.subscribe(SystemAlertEvent, self.on_system_alert, priority=100)
    
    async def on_risk_breach(self, event: RiskBreachEvent):
        print(f"🚨 RISK BREACH: {event.breach_type} on {event.symbol}! "
              f"Current: {event.current_value}, Limit: {event.limit}")
    
    async def on_system_alert(self, event: SystemAlertEvent):
        print(f"⚠️  SYSTEM [{event.severity}] {event.component}: {event.message}")


# Wire it all together
async def demo():
    bus = EventBus()
    
    # Create components (they self-register with the bus)
    positions = PositionManager(bus)
    risk = RiskManager(bus, position_limits={"AAPL": 500, "GOOGL": 300})
    pnl = PnLCalculator(bus)
    alerts = AlertService(bus)
    
    # Simulate trading activity
    await bus.publish(OrderFilledEvent(
        order_id="O1", symbol="AAPL", side="BUY", price=150.0, quantity=200
    ))
    await bus.publish(OrderFilledEvent(
        order_id="O2", symbol="AAPL", side="BUY", price=151.0, quantity=200
    ))
    await bus.publish(OrderFilledEvent(
        order_id="O3", symbol="AAPL", side="BUY", price=152.0, quantity=200
    ))
    # This should trigger a risk breach (600 > 500 limit)
    
    await bus.publish(OrderFilledEvent(
        order_id="O4", symbol="AAPL", side="SELL", price=155.0, quantity=300
    ))
    # This realizes profit: sold 300 at 155, avg entry ~150.67, PnL ≈ $1300
    
    print(f"\nMetrics: {bus.get_metrics()}")

# asyncio.run(demo())
```

### Why event-driven architecture for trading?

**Decoupling:** The fill processing logic doesn't need to know about position management, risk, PnL, or alerting. It just publishes a fill event. New components can be added (audit logger, compliance recorder, display updater) without modifying existing code.

**Testability:** Each component can be tested in isolation by publishing synthetic events. No need to mock complex dependencies.

**Resilience:** If the PnL calculator crashes, fills are still processed for positions and risk. One broken component doesn't break everything (assuming errors are caught, as in our implementation).

**Ordering/Priority:** Risk checks need to happen before positions are updated to some systems (or vice versa). Priority-based dispatch ensures critical handlers run first.

---

## Problem 8: Implement a Connection Pool

**Problem:** Implement a generic async connection pool that manages reusable connections to an external resource (database, exchange API, etc.).

### Intuition

Creating a new connection is expensive (TCP handshake, TLS negotiation, authentication). You don't want to create a new connection for every request. Instead, maintain a pool of pre-created connections. When you need one, borrow from the pool. When done, return it to the pool.

Key challenges: maximum pool size (don't create unlimited connections), health checking (don't give out dead connections), timeout (don't wait forever for a connection), and cleanup (close connections that have been idle too long).

### Solution

```python
import asyncio
import time
from dataclasses import dataclass, field
from typing import Generic, TypeVar, Callable, Optional, Any
from contextlib import asynccontextmanager

T = TypeVar('T')  # Connection type


@dataclass
class PooledConnection(Generic[T]):
    """Wrapper around a connection with metadata"""
    connection: T
    created_at: float = field(default_factory=time.time)
    last_used_at: float = field(default_factory=time.time)
    times_used: int = 0
    
    @property
    def age(self) -> float:
        return time.time() - self.created_at
    
    @property
    def idle_time(self) -> float:
        return time.time() - self.last_used_at


class ConnectionPoolExhausted(Exception):
    pass


class ConnectionPool(Generic[T]):
    """
    Async connection pool with health checking and automatic cleanup.
    
    Features:
    - Configurable min/max pool size
    - Connection health validation before dispensing
    - Idle connection cleanup
    - Maximum connection age (forced rotation)
    - Acquire timeout (don't wait forever)
    - Metrics (active, idle, total created, total failed)
    
    Usage:
        pool = ConnectionPool(
            create_fn=create_db_connection,
            destroy_fn=close_db_connection,
            validate_fn=ping_db_connection,
            max_size=10
        )
        await pool.initialize()
        
        async with pool.acquire() as conn:
            result = await conn.execute("SELECT ...")
    """
    
    def __init__(
        self,
        create_fn: Callable[[], Any],           # async fn that creates a connection
        destroy_fn: Callable[[T], Any],         # async fn that closes a connection
        validate_fn: Callable[[T], Any] = None, # async fn that checks if conn is alive
        min_size: int = 2,
        max_size: int = 10,
        max_idle_time: float = 300.0,           # close connections idle > 5 minutes
        max_lifetime: float = 3600.0,           # close connections older than 1 hour
        acquire_timeout: float = 10.0,          # max wait time to get a connection
        validation_timeout: float = 2.0         # max time for health check
    ):
        self.create_fn = create_fn
        self.destroy_fn = destroy_fn
        self.validate_fn = validate_fn
        self.min_size = min_size
        self.max_size = max_size
        self.max_idle_time = max_idle_time
        self.max_lifetime = max_lifetime
        self.acquire_timeout = acquire_timeout
        self.validation_timeout = validation_timeout
        
        # Pool state
        self._idle: asyncio.Queue[PooledConnection[T]] = asyncio.Queue()
        self._active: set[PooledConnection[T]] = set()
        self._total_created: int = 0
        self._total_size: int = 0  # idle + active
        
        # Synchronization
        self._semaphore: asyncio.Semaphore = asyncio.Semaphore(max_size)
        self._lock: asyncio.Lock = asyncio.Lock()
        
        # Metrics
        self._metrics = {
            "total_acquires": 0,
            "total_releases": 0,
            "total_creates": 0,
            "total_destroys": 0,
            "total_failed_validations": 0,
            "total_timeouts": 0,
        }
        
        # Background tasks
        self._cleanup_task: Optional[asyncio.Task] = None
        self._running = False
    
    async def initialize(self):
        """Pre-create minimum number of connections."""
        self._running = True
        for _ in range(self.min_size):
            try:
                conn = await self._create_connection()
                await self._idle.put(conn)
            except Exception as e:
                print(f"Failed to create initial connection: {e}")
        
        # Start background cleanup task
        self._cleanup_task = asyncio.create_task(self._cleanup_loop())
    
    async def _create_connection(self) -> PooledConnection[T]:
        """Create a new pooled connection."""
        raw_conn = await self.create_fn()
        self._total_created += 1
        self._total_size += 1
        self._metrics["total_creates"] += 1
        return PooledConnection(connection=raw_conn)
    
    async def _destroy_connection(self, pooled: PooledConnection[T]):
        """Destroy a pooled connection."""
        try:
            await self.destroy_fn(pooled.connection)
        except Exception as e:
            print(f"Error destroying connection: {e}")
        finally:
            self._total_size -= 1
            self._metrics["total_destroys"] += 1
    
    async def _validate_connection(self, pooled: PooledConnection[T]) -> bool:
        """Check if a connection is still healthy."""
        if self.validate_fn is None:
            return True
        
        try:
            await asyncio.wait_for(
                self.validate_fn(pooled.connection),
                timeout=self.validation_timeout
            )
            return True
        except (asyncio.TimeoutError, Exception):
            self._metrics["total_failed_validations"] += 1
            return False
    
    def _is_connection_expired(self, pooled: PooledConnection[T]) -> bool:
        """Check if connection should be retired (too old or too idle)."""
        return (pooled.age > self.max_lifetime or 
                pooled.idle_time > self.max_idle_time)
    
    @asynccontextmanager
    async def acquire(self):
        """
        Acquire a connection from the pool.
        
        Usage:
            async with pool.acquire() as conn:
                await conn.execute(...)
        
        The connection is automatically returned to the pool when the
        context manager exits (even on exception).
        """
        pooled = await self._acquire()
        try:
            yield pooled.connection
        finally:
            await self._release(pooled)
    
    async def _acquire(self) -> PooledConnection[T]:
        """Internal: get a valid connection from the pool."""
        self._metrics["total_acquires"] += 1
        
        deadline = time.time() + self.acquire_timeout
        
        while True:
            remaining_time = deadline - time.time()
            if remaining_time <= 0:
                self._metrics["total_timeouts"] += 1
                raise ConnectionPoolExhausted(
                    f"Could not acquire connection within {self.acquire_timeout}s. "
                    f"Pool: {self._total_size}/{self.max_size} total, "
                    f"{len(self._active)} active, {self._idle.qsize()} idle"
                )
            
            # Try to get an idle connection
            try:
                pooled = self._idle.get_nowait()
                
                # Check if expired
                if self._is_connection_expired(pooled):
                    await self._destroy_connection(pooled)
                    continue
                
                # Validate
                if not await self._validate_connection(pooled):
                    await self._destroy_connection(pooled)
                    continue
                
                # Good connection!
                pooled.last_used_at = time.time()
                pooled.times_used += 1
                self._active.add(pooled)
                return pooled
                
            except asyncio.QueueEmpty:
                pass
            
            # No idle connections — try to create a new one
            if self._total_size < self.max_size:
                try:
                    pooled = await self._create_connection()
                    pooled.times_used = 1
                    self._active.add(pooled)
                    return pooled
                except Exception as e:
                    print(f"Failed to create connection: {e}")
            
            # Pool at max capacity, all connections in use — wait for one to be returned
            try:
                pooled = await asyncio.wait_for(
                    self._idle.get(), timeout=min(1.0, remaining_time)
                )
                # Validate it
                if self._is_connection_expired(pooled) or not await self._validate_connection(pooled):
                    await self._destroy_connection(pooled)
                    continue
                
                pooled.last_used_at = time.time()
                pooled.times_used += 1
                self._active.add(pooled)
                return pooled
            except asyncio.TimeoutError:
                continue  # loop back, check deadline
    
    async def _release(self, pooled: PooledConnection[T]):
        """Return a connection to the pool."""
        self._metrics["total_releases"] += 1
        self._active.discard(pooled)
        pooled.last_used_at = time.time()
        
        # If expired or pool has more than min connections and this one is old, destroy it
        if self._is_connection_expired(pooled):
            await self._destroy_connection(pooled)
            # Replenish if below minimum
            if self._total_size < self.min_size:
                try:
                    new_conn = await self._create_connection()
                    await self._idle.put(new_conn)
                except Exception:
                    pass
        else:
            await self._idle.put(pooled)
    
    async def _cleanup_loop(self):
        """Background task that removes idle/expired connections."""
        while self._running:
            await asyncio.sleep(30.0)  # run every 30 seconds
            
            # Check idle connections
            temp = []
            while not self._idle.empty():
                try:
                    pooled = self._idle.get_nowait()
                    if self._is_connection_expired(pooled):
                        await self._destroy_connection(pooled)
                    else:
                        temp.append(pooled)
                except asyncio.QueueEmpty:
                    break
            
            # Put non-expired back
            for pooled in temp:
                await self._idle.put(pooled)
            
            # Ensure minimum connections exist
            while self._total_size < self.min_size:
                try:
                    new_conn = await self._create_connection()
                    await self._idle.put(new_conn)
                except Exception:
                    break
    
    async def close(self):
        """Close all connections and shut down the pool."""
        self._running = False
        if self._cleanup_task:
            self._cleanup_task.cancel()
        
        # Destroy all idle connections
        while not self._idle.empty():
            try:
                pooled = self._idle.get_nowait()
                await self._destroy_connection(pooled)
            except asyncio.QueueEmpty:
                break
        
        # Destroy active connections (they shouldn't be in use at shutdown)
        for pooled in list(self._active):
            await self._destroy_connection(pooled)
        self._active.clear()
    
    @property
    def stats(self) -> dict:
        return {
            "total_size": self._total_size,
            "active": len(self._active),
            "idle": self._idle.qsize(),
            "max_size": self.max_size,
            "min_size": self.min_size,
            **self._metrics
        }


# Example usage with a database-like connection
class FakeDBConnection:
    """Simulates a database connection for demonstration"""
    _counter = 0
    
    def __init__(self):
        FakeDBConnection._counter += 1
        self.id = FakeDBConnection._counter
        self.closed = False
    
    async def execute(self, query: str):
        if self.closed:
            raise RuntimeError("Connection closed")
        await asyncio.sleep(0.01)  # simulate query time
        return f"Result from conn-{self.id}: {query}"
    
    async def ping(self):
        if self.closed:
            raise RuntimeError("Connection closed")
    
    async def close(self):
        self.closed = True


async def demo_pool():
    # Create pool
    pool = ConnectionPool(
        create_fn=lambda: asyncio.coroutine(lambda: FakeDBConnection())(),
        destroy_fn=lambda conn: conn.close(),
        validate_fn=lambda conn: conn.ping(),
        min_size=2,
        max_size=5,
        acquire_timeout=5.0
    )
    await pool.initialize()
    
    # Use connections
    async with pool.acquire() as conn:
        result = await conn.execute("SELECT * FROM trades")
        print(result)
    
    # Concurrent usage
    async def worker(worker_id: int):
        async with pool.acquire() as conn:
            result = await conn.execute(f"SELECT * FROM positions WHERE id={worker_id}")
            print(f"Worker {worker_id}: {result}")
    
    await asyncio.gather(*[worker(i) for i in range(10)])
    
    print(f"Pool stats: {pool.stats}")
    await pool.close()
```

### Why connection pooling matters for trading

In a trading system, you're making thousands of database queries per second (position lookups, trade logging, risk calculations). Creating a new database connection for each query would add ~50-100ms overhead per query (TCP handshake + auth). With a pool of pre-created connections, you just borrow one (sub-millisecond) and return it when done.

The health check is critical — a stale TCP connection (server closed it, network blip) would cause a query failure. By validating with a "ping" before dispensing, you catch dead connections before they cause user-visible errors.

---

These solutions demonstrate the patterns and thinking that would be relevant for a QRT interview — combining systems programming concepts (resource management, concurrency, resilience) with trading domain awareness (what needs to be fast, what needs to be reliable, what the failure modes are).
~~~