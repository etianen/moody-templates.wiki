Benchmarks are really difficult to get right, so take everything on this page with a pinch of salt. Nevertheless, for the performance-crazy coders out there, here's a simple benchmark that compares moody-templates to Django templates.


## The benchmark

The benchmark consisted of rendering a template with a 24-item loop and three levels of inheritance. Both Django and moody-templates were configured using caching template loaders for performance. Both engines had a single dry-run before the benchmark to prime their cache.

The benchmark was repeated 10000 times and the best of three runs was reported.

**Django templates:** 10.71 seconds

**moody-templates:** 2.42 seconds

Moody looks to be very fast indeed.


## Why so fast?

The comparison is made trickier by Django running on the Python 2.6 interpreter, while moody-templates runs on Python 3. However, there are some key features of moody-templates that make it particularly high performance:

*   An efficient, zero-copy template buffer.
*   Extensive use of compiled native Python expressions.

**Disclaimer:** I love Django, and use it daily. moody-templates is an attempt to bring the best of Django templates to Python 3.