# Fuck Particle

本mod用于禁用原版所有粒子的渲染，但与tweakeroo不同的是，本mod在面对`particle`命令时不会出现崩端卡死现象，如下指令
```mcfunction
particle block ~ ~ ~ 0 0 2147483647
```
当该命令被执行时，tweakeroo禁用所有粒子后仍然会产生卡顿，而该mod不会
