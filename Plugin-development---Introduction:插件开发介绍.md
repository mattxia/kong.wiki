---插件开发 介绍

What are plugins and how do they integrate with Kong?
---什么是插件，它们如何与Kong集成在一起?

Before going further, it is necessary to briefly explain how Kong is built, especially how it integrates with Nginx and what Lua has to do with it.
---在开始之前，有必要简单介绍下Kong是怎么构建的，特别是他是如何继承NginX以及Lua与它的关系

lua-nginx-module enables Lua scripting capabilities in Nginx. Instead of compiling Nginx with this module, Kong is distributed along with OpenResty, which already includes lua-nginx-module. OpenResty is not a fork of Nginx, but a bundle of modules extending its capabilities.
----lua-nginx-module是NginX当中支撑Lua脚本的模块.Kong是基于OpenResty分发的，因此不需要在NginX基础上编译lua-nginx-module,因为OpenResty已经包含了lua-nginx-module这个模块了.OpenResty不是NginX的一个分支，而是一个NginX的扩展模块集合。

Hence, Kong is a Lua application designed to load and execute Lua modules (which we more commonly refer to as "plugins") and provides an entire development environment for them, including database abstraction, migrations, helpers and more...
---因此，Kong是一个Lua应用，它被设计用来加载和执行Lua模块(就是我们一般说的插件)，并为他们提供一整套的开发环境，包括数据库抽象，迁移，帮助工具等等。

Your plugin will consist of Lua modules which will be loaded and executed by Kong, and it will benefit from two APIs:
---你实现的插件将由Lua模块组成，他们将被Kong加载和执行，同时它们可以使用一下两位API
lua-nginx-module API: allows interaction with Nginx itself, such as, for example, retrieving the request/response, or accessing Nginx's shared memory zone.
---lua-nginx-module API:这个API支持插件与NginX交互，比如：获取请求/相应，或者访问NginX's共享内存区.
Kong's plugin environment: allows interaction with the datastore holding your configurations (APIs, Consumers, Plugins...) and various helpers allowing the interaction of plugins between each other. This is the environment that will be described by this guide.
---Kong's plugin environment:Kong的插件环境，它允许你的插件访问保存你的配置信息的datastore(这些配置信息包括APIs,API消费者,插件等），以及各种各样的Helper工具类，他们支持插件之间的相互调用，这些环境就是本引导将要介绍的。
Note: This guide assumes that you are familiar with Lua and the lua-nginx-module API and will only describe Kong's plugin environment.
---注意：这篇向导认为你已经熟悉Lua语言，以及Lua-nginx-module的API，所以将仅介绍Kong的插件环境部分。