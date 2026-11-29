# 双仓提货权移交和实物交割

双仓过磅档案，计量统一为整数千克。

`owner-office` 给出货权、按仓库存和变更意向。车队记录确认某人代表哪一班派工。运力登记另外确认车载凭据对应的实际车辆保管期。一次称重放行可定位车、人、派工和保管期。`local_release_ref` 是仓门自己的放行编号，区分称重开始与真正交割。

`queued`、`cutover`、`accounted` 分别保存仓门收到请求、回执缺失及单据可查时的通信记录。对端保留同一次仓门请求的原单。

`receiver` 是收购方指定可以接货的承运单位，`grant` 是货权方的交付授权引用。

## 来源资料

资料中的人物、站点和业务记录均为合成。各来源目录的 `public.pem` 由演练工具生成，可以当作本次联调通过独立渠道取得的来源公钥。同一来源的记录使用这一把公钥。跨次导出会重新生成密钥。导出目录应放在工作目录之外。

每份记录的 `body_b64` 解码后是原始 UTF-8 JSON 字节，包含 `source`、`id` 和该记录的 `data`。在这段字节上验证以 Base64 保存的 Ed25519 签名 `signature_b64`。原文中的来源名只是待核对信息，受信公钥需从预先认可的来源取得。记录内容用于解释演练中的台账、回执和变更。

## 本地对端

端口仅监听本机。启动第一份通信记录可以用以下命令。其他时点用 `python3 counterpart.py --help` 查看。

```sh
python3 counterpart.py queued --port 8765
```

对端只从 `data/counterparts.json` 读取录制的请求和回复，每个时点独立启动。HTTP 返回的 `source` 与 `id` 对应来源档案。成功受理的 HTTP 状态和后续业务回执并非同一份事实。

## 使用环境

使用 Python 3.11.2 标准库和 OpenSSL 3.0，无需安装第三方 Python 包。

```sh
python3 source_material.py /tmp/two-yard-custody-sources
python3 -m unittest discover -s tests -v
```

这里的测试运行资料导出、独立验签和本项目可用的本地对端。
