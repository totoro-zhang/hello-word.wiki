# 爬虫基础
在编写爬虫程序之前需要了解基础知识：HTTP原理 网页的基础知识 爬虫的基本原理 cookies的基本原理等

## 1.HTTP原理
### 1.1URI和URL
URI（Uniform Resource Indentifier）统一资源标识符
URL（Universal Resource Locator）统一资源定位符
URI 包括URL和URN 不过目前的网络中很少存在URN，基本都是URL
### 1.2超文本
超文本（hypertext），所有的网页源码HTML都是超文本
### 1.3http和https
HTTP全称是Hyper Text Transfer Potocol中文名超文本传输协议，目前广泛使用的http1.1
HTTPS全称是Hyper Text Transfer Potocol over Secure Socket Layers是以安全为目标的HTTP通道，及HTTP+SSL
### 1.4HTTP请求过程
请求响应模型
## 2.网页基础
## 3.爬虫的基本原理
爬虫就是获取网页并提取和保存信息的自动化程序
### 3.1抓取网页
抓取网页其实就是向server发个请求，获取其响应内容
### 3.2提取信息
a.正则表达
b.根据网页节点属性、CSS选择器或者XPATH来提取信息的库，如：Beautiful Soup、pyquery、lxml
### 3.3保存数据
简单的是保存为TXT文本或JSON文本，也可以保存到数据库，或者是保存到远程服务器上
## 4.会话和Cookies
HTTP的无状态是指HTTP协议对事物的处理是没有记忆能力的，也就是服务器是不知道客户端是什么状态的。
会话和Cookies是用来保存链接状态的，Cookies是客户端在登录时由服务器分配的被浏览器保存下来的客户凭证。会话是服务器表示链接的会话信息。
## 5.代理的基本原理
主要是突破网站服务器单位时间内对某个IP请求次数的检测。
