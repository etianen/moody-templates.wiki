Benchmarks are really difficult to get right, so take everything on this page with a pinch of salt. Nevertheless, for the performance-crazy coders out there, here's a simple benchmark that compares moody-templates to Django and Mako templates.


## The benchmark

The benchmark consisted of rendering a template with a hundred item loop and two levels of inheritance. All template engines were configured using caching template loaders for performance. All engines had a single dry-run before the benchmark to prime their cache.

The benchmark was repeated 1000 times and the best of three runs was reported.

**Django templates:** 5.41 seconds

**moody-templates:** 0.55 seconds

**Mako templates:** 0.41 seconds

Moody looks to be very fast indeed. It's only just behind Mako, which has a long-standing reputation for performance.


## Why so fast?

The comparison is made tricky by Django running on the Python 2 interpreter, while moody-templates and Mako run on Python 3. However, there are some key features of moody-templates that make it particularly high performance:

*   An efficient, zero-copy template buffer.
*   Extensive use of compiled native Python expressions.


## Why is Mako faster?

Mako manages to acheive it's blistering performance by compiling its templates to raw python modules. moody-templates, by comparison, works by interpreting an in-memory syntax tree of template nodes.

There's no doubt that Mako's approach is intrinsically faster than moody's. The downside of this performance is a much larger codebase that's harder for a newcomer to understand and debug. moody's source code is a tenth the size of Mako's, and the performance is comparable. Understanding and maintaining the moody codebase should be easier in the long run.


## The big disclaimer

In a typical web application, the performance of the templating language is rarely a bottleneck. A more efficient templating language will save you hosting costs if you ever need to scale out to multiple machines, but that's rarely a deciding facter in the long run.

I wrote moody-templates because nothing else provided the syntax and tight python integration I was after. The fact that it's also fast is a bonus!