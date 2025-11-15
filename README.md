# LeQi-OFD-PDF-PNG-API
乐企数电发票pdf生成（与我联系 mail：bacmpa@gmail.com）   
基础版本   
## 数电发票测试接口（带水印）

给你一个可以直接体验版式的接口，返回带“测试票据”大号水印的 OFD/PDF，仅供测试。

---

### 1. 调用地址

- 方法：`POST`  
- URL：`http://47.239.64.137:8999/api/invoices/test`  
- 头部：`Content-Type: application/json`

---

### 2. 一键测试示例

把下面 JSON 保存为 `invoice_payload.json`，然后在命令行执行：

```bash
curl -X POST "http://47.239.64.137:8999/api/invoices/test" \
  -H "Content-Type: application/json" \
  -d @invoice_payload.json
```

示例请求体：

```json
{
  "fphm": "23442000000012345678",
  "kprq": "2025-11-10",
  "fppzDm": "01",
  "gmfmc": "深圳市测试科技有限公司",
  "gmfnsrsbh": "914403001234567890",
  "xsfmc": "北京测试贸易有限公司",
  "xsfnsrsbh": "911101080987654321",
  "hjje": 128500.00,
  "hjse": 16705.00,
  "jshj": 145205.00,
  "jshjdx": "壹拾肆万伍仟贰佰零伍元整",
  "bz": "本票据仅供测试使用",
  "hwxx": [
    {
      "xh": 1,
      "spfwjc": "*电子设备*笔记本电脑",
      "ggxh": "ThinkPad X1 Carbon Gen 9",
      "dw": "台",
      "fpjysl": "10",
      "fpjydj": "8850.00",
      "je": 88500.00,
      "slv": 0.13,
      "se": 11505.00
    },
    {
      "xh": 2,
      "spfwjc": "*办公设备*多功能打印机",
      "ggxh": "HP LaserJet Pro MFP M428fdw",
      "dw": "台",
      "fpjysl": "5",
      "fpjydj": "3200.00",
      "je": 16000.00,
      "slv": 0.13,
      "se": 2080.00
    }
  ]
}
```

---

### 3. 返回结果

返回示例（部分）：

```json
{
  "invoiceNumber": "23442000000012345678",
  "buyerName": "深圳市测试科技有限公司",
  "sellerName": "北京测试贸易有限公司",
  "ofdUrl": "http://47.239.64.137:8999/...",
  "pdfUrl": "http://47.239.64.137:8999/..."
}
```

直接打开 `pdfUrl` 或 `ofdUrl` 即可查看测试版式（整张票有明显“测试票据”大字水印）。

---

### 4. 注意事项

- 只用于测试体验与联调用，不具备任何法律/报销效力；  
- 票面永远带“测试票据”大号水印，无法关闭；  
- 请不要将该接口返回的票据用于正式业务场景。  
