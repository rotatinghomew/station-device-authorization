# 芯片检测站的设备授权与安装接妥

设备短码、手机工程师身份、资产台和校准台的合成联调数据。短码均为演练标号。

## 联调资料

`inputs/` 中每份 JSON 以该来源自己的记录编号为键。记录编号作用于对应来源，检测时可同时查询原始编号与业务引用。相关内容均为合成，回环只读来源用于本机开发。

- `assets.json`。asset 为客户资产号，installation 为已核验接入的安装实例，hardware 标明资产台上的硬件。change_from 记录有计划替代的旧安装，reported_lost 指用户发起报失。test_lane 标记与正常换装记录独立的报失演练。
- `staff.json`。一个人员可切换机构上下文。identity_verified 由本机认证端确认。工单和安装预约分开，预约带可领取期限，动作从系统登记取值。withdraw 带有 test_lane，属于单独的撤回演练。
- `device.json`。设备授权的演练显示短码和设备端私有引用分别标识。private_ref 是本地测试引用。轮询请求、网关所见的响应状态和设备本地的接收观测分别登记。delivery_ref 是两边报告共有的发放引用，不能用来访问服务。at 和轮询间隔均以演练秒数计。
- `intake.json`。校准台按实际连接的安装确认身份。seen 表示观察到连接，ready 表示已核实可以受理该安装的报送，其 delivery_ref 指这次核实的发放引用。每批记录有本地批次号、开始时刻、安装和资产。

## 运行

使用 CPython 3.11。查看来源或读取一项观测。

```bash
python3 source_reader.py show
python3 source_reader.py show assets previous
python3 source_reader.py serve --port 8172
```

读取端只监听回环地址。使用 `GET /observations` 列出来源，`GET /observations/{source}` 读一份原始资料，`GET /observations/{source}/{record}` 取一项记录。未登记的来源或记录返回 404。通过 `--inputs` 可以连接另一组相同格式的本地资料。

执行资料与联调入口检查。

```bash
python3 -m unittest discover -s tests -v
```
