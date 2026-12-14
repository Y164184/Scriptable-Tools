# BOM Desk

[打开工具 · Open app](https://y164184.github.io/Scriptable-Tools/) | [MIT License](LICENSE) | [Issues](https://github.com/Y164184/Scriptable-Tools/issues)

## 中文使用指南

BOM Desk 用于整理电子元器件物料清单，核算人民币采购金额。适合把供应商报价或工程清单整理为可复核的 CSV。无需注册或安装依赖。下载 `index.html` 也可离线打开。

### 快速试算

1. 输入型号、品牌或封装、数量和单价，点击“添加物料”。默认分行保留。点“合并同料”可合并型号（忽略大小写）、品牌或封装、成本均相同的记录。
2. 在 Excel 中按下表顺序复制四列数据，跳过表头，点“批量粘贴”，粘贴后选择“追加到清单”。品牌可以空白，但要保留该列。也支持原三列格式，例如 `DEMO-A,10,0.105`。出错时整批不会写入。
3. 搜索型号或品牌，点“编辑”再保存。删除或修改后可撤销最近一步，刷新后撤销记录失效。
4. “导出成本”包含内部采购价，仅供内部使用。“导出报价”仅含型号、品牌或封装、数量、报价及金额。清空需确认，可立即撤销。搜索只影响列表显示。用电子表格导入时把型号列设为文本，防止前导零丢失。

| 示例型号 | 品牌 / 封装 | 数量 | 单价（元） |
| --- | --- | ---: | ---: |
| DEMO-A | SOIC-8 | 10 | 0.105 |
| DEMO-B | 0603 | 20 | 0.04 |

以上为测试数据。空清单追加后应显示 2 行、30 件、1.85 元。数量为正整数，最多 7 位。单价支持 0 至 999999 元，最多 6 位小数。默认按成本加价 20%，示例报价为 2.22 元。加价率可设为 0 至 9999%，最多两位小数，刷新后恢复 20%。单颗报价按成本乘以（1 + 加价率）四舍五入至六位小数，再乘数量，不含运费及税费。

### 数据与反馈

工具只将清单写入当前浏览器的本地存储。清除站点数据、切换浏览器或更换网址可能无法找回清单。共享电脑请注意保密，及时导出。请勿在公开 Issue 中上传真实客户清单、联系方式或采购价格。

## English guide

BOM Desk is a single-file bill of materials editor for electronic components. The interface is in Simplified Chinese. Open the hosted app or download `index.html` and open it in a modern browser with BigInt support. No build step, account or backend is required.

* Enter a part number, optional brand or package, quantity and CNY unit cost. Choose 添加物料 to add a line. Choose 合并同料 to combine rows with matching part (case insensitive), brand and cost.
* For a batch, copy four spreadsheet columns in that order without headers. Select 批量粘贴, paste tab-separated rows and choose 追加到清单. Three columns such as `DEMO-A,10,0.105` also work. An invalid row blocks the entire batch.
* Search by part or brand. Use 编辑 to edit, 删除 to delete and 撤销 to undo one change before refreshing. 清空 clears the list after confirmation. 导出成本 includes internal costs. 导出报价 exports customer prices only. Both include filtered-out rows.
* Quantities range from 1 to 9,999,999. Prices range from 0 to 999999 with up to six decimal places. Totals exclude tax and freight. The two sample rows above should produce 30 pieces and CNY 1.85 in cost or CNY 2.22 quoted at the default 20% markup. Unit quotes are rounded to six decimals before multiplication. Reload resets the markup to 20%.

Browser storage is local to this origin and profile. Export backups before clearing site data. Import part numbers as text in spreadsheet software. Formula-like fields are prefixed with an apostrophe for safer export.

## Contributing / 参与维护

Use synthetic data in bug reports. Include browser version, steps, expected and actual totals. To test a change, try the example above, edit and undo a line, reload, then check the exported CSV. Verify that an invalid quantity leaves the list unchanged.

提交问题请附浏览器版本、复现步骤和脱敏示例。修改代码后请复测上面的示例、撤销、刷新和导出。

## License / 许可证

[MIT](LICENSE). Keep the copyright and permission notice when distributing copies or substantial portions of this software. 分发副本或主要部分时请保留版权及许可声明。
