# Fuck Particle

本mod用于禁用原版所有粒子的渲染，且无开关。

# 用途
在面对粒子数量极其庞大的恶意`particle`命令时不会出现崩端卡死现象，如下指令
```mcfunction
particle minecraft:end_rod ~ ~ ~ ~ ~ ~ 0 2147483647
```
当该命令被执行时，将生成大量粒子，导致客户端卡死，而装上此mod后将不会受到影响
