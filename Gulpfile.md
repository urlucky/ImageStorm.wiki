### 注意事项

1. css 和 js 文件会默认按照文件名来拼接，所以如果有自己封装的一些类或者函数，请务必在 gulpfile.js 中按照顺序写好 cssPath 以及 jsPath，否则出错（在同一个文件中定义和调用的请无视 >.>）；
2. 有关 image 的 task 之后会加上；
3. development 和 production 之后也会进行环境的区分；
4. 供参考：https://github.com/Jeff2Ma/JGulp
