# Unity Perfomance advice.
Unity性能优化经验

for CPU performance are:

* Too many objects being rendered (try to keep this under 100 unique Renderers or UI elements)
* Expensive updates or too many object updates
* Hitches due to garbage collection
* Expensive graphics settings and shaders (shadows, reflection probes, etc.)

···
cpu性能瓶颈通常出现在：
1. 太多的对象需要被渲染（保持该项低于100个特有渲染器或者UI元素）
···