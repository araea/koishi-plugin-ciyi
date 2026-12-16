# 配置项

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `atReply` | boolean | `false` | 回复时 @ 用户 |
| `quoteReply` | boolean | `false` | 回复时引用消息 |
| `enableDirectInput` | boolean | `true` | 对局中直接发送两字词即可续猜 |
| `renderImage` | boolean | `true` | 把猜测板渲染成图片，无 `canvas` 时回退文本 |
| `maxHistory` | number | `10` | 猜测板最多列出的历史条数，最新一次始终列出 |
| `maxRank` | number | `10` | 排行榜最多显示的人数 |
| `retractDelay` | number | `0` | 自动撤回延迟（秒），0 表示不撤回 |
