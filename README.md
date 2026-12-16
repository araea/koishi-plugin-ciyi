# 词意

Koishi 插件：每天出一个两字词，玩家按语义远近竞猜并累计排行

[![GitHub](https://img.shields.io/badge/GitHub-araea%2Fkoishi--plugin--ciyi-181717?logo=github&logoColor=white)](https://github.com/araea/koishi-plugin-ciyi)
[![npm](https://img.shields.io/npm/v/koishi-plugin-ciyi?logo=npm&logoColor=white&color=CB3837)](https://www.npmjs.com/package/koishi-plugin-ciyi)

## 安装

```sh
npm i koishi-plugin-ciyi
```

启用插件，并安装 `database` 服务。图片输出可选，需要 `canvas` 服务。

## 使用

发送 `ciyi` 查看玩法，发送 `ciyi.猜 <词>` 开始今日对局或提交猜测。开局后可直接发送两字词继续猜，也可在 @ 或引用消息后输入词语。

| 指令 | 说明 |
| --- | --- |
| `ciyi` | 查看玩法 |
| `ciyi.猜 <词>` | 开始今日对局或提交猜测 |
| `ciyi.裸词 [开/关]` | 切换本频道无前缀续猜 |
| `ciyi.排行榜` | 查看累计猜中排行 |

裸词设置仅对当前频道有效，插件重载后恢复默认。

## 配置

见[配置项](docs/config.md)。

## 限制 / 风险

需要 `database` 服务存储对局与榜单。图片渲染依赖 `canvas`，不可用时自动回退文本。每日题目从远程词库拉取，网络不可用时当题无法开始。

## 链接

- [MIT](LICENSE-MIT) / [Apache-2.0](LICENSE-APACHE)
