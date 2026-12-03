# 租赁雪鞋周转中的干燥槽见证与成对发放

## 现场口径

shoes 的 foot、size、match 给合成兼容。driers 的 active 只证明设备，air 记录实物接管的格位，weight 只说明有物。desk 的 returned、taken 是柜台实物。holds 有固定配对或可替代需求。

mounts 表示实际入槽出槽。等级阈值由 dryRule 给定，只对同物件与同实际接风区相交的分钟计入。

## 本地终端

使用 Node.js 24 及 npm，现场资料为合成数据。启动时输出本地端口 port。每个终端可使用单独的 JSON 资料文件。第二个参数可指定本机端口。

    node tools/local-site.mjs inputs.json
    npm test

GET /observations 按 stream 指定资料中顶层数组，cursor 为已读取条数，size 为页长（1 至 100）。响应包含原 records、下一游标 next 与 complete。游标仅反映传输位置，同一游标重复读取不会推进任何设备动作。

POST /receipt 接收含 id、payload 的 JSON，先把收到的对象输出到终端，再以 HTTP 202 回同 id 的 received。该回执仅证明字节已收到，真实现场与业务进度分别由各端资料给出。
