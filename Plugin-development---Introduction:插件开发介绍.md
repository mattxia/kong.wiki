
---插件开发 介绍

What are plugins and how do they integrate with Kong?
---什么是插件，它们如何与Kong集成在一起?

Before going further, it is necessary to briefly explain how Kong is built, especially how it integrates with Nginx and what Lua has to do with it.
---在开始之前，有必要简单介绍下Kong是怎么构建的，特别是他是如何继承NginX以及Lua与它的关系

lua-nginx-module enables Lua scripting capabilities in Nginx. Instead of compiling Nginx with this module, Kong is distributed along with OpenResty, which already includes lua-nginx-module. OpenResty is not a fork of Nginx, but a bundle of modules extending its capabilities.
----lua-nginx-module是NginX当中支撑Lua脚本的模块.Kong是基于OpenResty分发的，因此不需要在NginX基础上编译lua-nginx-module,因为OpenResty已经包含了lua-nginx-module这个模块了.OpenResty不是NginX的一个分支，而是一个NginX的扩展模块集合。

Hence, Kong is a Lua application designed to load and execute Lua modules (which we more commonly refer to as "plugins") and provides an entire development environment for them, including database abstraction, migrations, helpers and more...

Your plugin will consist of Lua modules which will be loaded and executed by Kong, and it will benefit from two APIs:

lua-nginx-module API: allows interaction with Nginx itself, such as, for example, retrieving the request/response, or accessing Nginx's shared memory zone.
Kong's plugin environment: allows interaction with the datastore holding your configurations (APIs, Consumers, Plugins...) and various helpers allowing the interaction of plugins between each other. This is the environment that will be described by this guide.
Note: This guide assumes that you are familiar with Lua and the lua-nginx-module API and will only describe Kong's plugin environment.
