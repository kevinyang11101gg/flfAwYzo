# 前言

欢迎来到基于SSM（Spring、SpringMVC、MyBatis）的旅游攻略定制系统项目，本项目旨在为广大旅游爱好者提供一套便捷、高效的旅游攻略定制解决方案。在这里，你可以根据自己的需求，轻松制定出专属的旅游行程。以下是对本项目的详细介绍。

# 内容介绍

本项目主要由以下几个模块组成：用户模块、景点模块、攻略模块、评论模块等。用户可以通过注册、登录来获取系统提供的各项功能。在景点模块，用户可以查看各种旅游景点的详细信息，包括景点介绍、图片展示、门票价格等。攻略模块则提供了丰富的旅游攻略，用户可以根据自己的兴趣和时间进行筛选和定制。此外，评论模块为用户提供了互动交流的平台，让用户可以分享自己的旅行心得。

# 技术介绍

## 语言：Java
## 使用框架：Spring、SpringMVC、MyBatis
## 前端技术：JS、Vue、CSS3
## 开发工具：IDEA/Eclipse
## 数据库：MySQL 5.7/8.0
## 数据库管理工具：phpstudy/Navicat
## JDK版本：jdk1.8
## Maven：apache-maven 3.8.1-bin
## 前端环境：Node.Js 12\14\16

# 核心代码

以下是一段关于查询景点信息的核心代码：

```java
// 景点Service层代码
public List<Sight> querySightsByCity(String city) {
    SightExample example = new SightExample();
    Criteria criteria = example.createCriteria();
    criteria.andCityEqualTo(city);
    return sightMapper.selectByExample(example);
}
```

# 免费源码获取

```
5000套系统成品在线演示视频，复制到流浪器： 
```
```
https://www.yuque.com/yuqueyonghux32e1j/kxdc9g/ad8oz3bamkxmay0e#Cxun
```
![下载](https://img12.360buyimg.com/ddimg/jfs/t1/339687/11/1349/28408/68ad865fF412d7877/adaa650483a100f2.jpg)

# 项目截图

![封面图片](https://img14.360buyimg.com/ddimg/jfs/t1/346039/20/298/170319/68bbd21cF135a830e/435f7dc3593df79e.jpg)

![介绍图片](https://img13.360buyimg.com/ddimg/jfs/t1/325577/28/16968/121270/68bbd1faFa75cd0c5/ed3e876286f0bdd6.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/342510/20/321/82889/68bbd1fbF2323aa80/9f0bf48172ec7740.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/327697/38/16762/77385/68bbd1ffF41a910de/35089746d140dac6.jpg)

![介绍图片](https://img10.360buyimg.com/ddimg/jfs/t1/341814/11/284/66725/68bbd1ffF7added64/0ffec1e84b522882.jpg)

![介绍图片](https://img12.360buyimg.com/ddimg/jfs/t1/326768/37/17055/23783/68bbd1ffFd19c6a2d/e99bc011c44755f6.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/328898/24/16882/79302/68bbd200F9ddb4a37/f59db580e9f04d02.jpg)

![介绍图片](https://img10.360buyimg.com/ddimg/jfs/t1/332574/5/10161/39771/68bbd200F0d2652a8/149e726716294d02.jpg)

![介绍图片](https://img12.360buyimg.com/ddimg/jfs/t1/344468/20/265/23631/68bbd201Fbe70050d/89fa0a894c234fa4.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/345873/22/247/34724/68bbd201Fda96c476/0c40dc75f37b75b2.jpg)

