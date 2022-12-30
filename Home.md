很高兴你能看到这里, 前面都是我瞎编的.

使用人数和稳定性是不可兼容的需求.

低调使用的话, 可能就得写点奇奇怪怪的东西吧...

## 配置

* 配置文件在 `config/config.js` 下
* 默认只需要修改 cookies 即可
* 默认支持多个 cookies, 支持多人答题.
* 加入随机等待, 避免检测
* 加入答题 flag, 每天可以重复执行, 但是只会答题一次
> 想重新答题, 可以删除 `config/checked.txt` 文件  

## cookies

1. 登陆 pico 论坛
2. 点击个人主页
3. 打开 f12 network
4. 找 xhr 请求
5. 找到 Request Headers 中的 cookie 字段
6. 将其复制到 config.js 中的 cookies 字段


