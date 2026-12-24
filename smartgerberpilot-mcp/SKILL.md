---
name: smartgerberpilot-mcp
description: Connect AI agents to the running SmartGerberPilot (SGP V1.0.0) PCB Gerber/Excellon viewer via its local MCP server (HTTP / SSE / Stdio bridge) to inspect opened layers, run DFM manufacturability analysis, resolve component designators (X2 / CPL / silkscreen PNG), publish strictly Gerber-locatable issues into the UI list, and focus/highlight issues on the canvas. Use when the user asks to connect to SmartGerberPilot/SGP, analyze opened Gerber/PCB files, run DFM checks, or push review findings into the Gerber viewer. (当用户要求通过 MCP 连接 SGP / SmartGerberPilot、分析打开的 Gerber/PCB 文件、做 DFM 可制造性分析、匹配器件位号或把问题推送到软件画布定位时使用。)
---

# SmartGerberPilot (SGP V1.0.0) MCP Integration Skill

SmartGerberPilot exposes a local **MCP (Model Context Protocol, JSON-RPC 2.0, `protocolVersion: "2024-11-05"`)** server bound to `127.0.0.1` (default port **`18765`**). If port `18765` is busy, the app automatically tries up to 10 consecutive ports (`18765`–`18774`). Check the green **`MCP :xxxxx`** button on the left side of the SGP toolbar for the active port.

---

## 1. Quick Setup（如何连接）

### Precondition
Start **`SGP_V1.0.0.exe`** and open a PCB Gerber/Excellon/ZIP/folder workspace. Confirm the toolbar button shows **`MCP :18765`** (green).

Quick health check:
```powershell
Invoke-RestMethod http://127.0.0.1:18765/health
# Expected: { "status": "ok", "app": "SmartGerberPilot", "port": 18765 }
```

### Option A — Streamable HTTP（推荐，支持 Antigravity / Cursor / Windsurf / Cline 等）
```json
{
  "mcpServers": {
    "smartgerberpilot": {
      "url": "http://127.0.0.1:18765/mcp"
    }
  }
}
```
> Legacy SSE clients can use `"url": "http://127.0.0.1:18765/sse"` (messages are posted to `/messages`).

### Option B — Stdio Bridge（仅支持命令行 Stdio 的客户端，如部分 Claude Desktop 版本）
Click the **`MCP :18765`** button on the SGP toolbar and click **「复制 Stdio 配置」** to automatically copy the exact path to `sgp_mcp_bridge.exe` inside the extracted runtime directory. Format:
```json
{
  "mcpServers": {
    "smartgerberpilot": {
      "command": "<SGP_RUNTIME_DIR>\\sgp_mcp_bridge.exe",
      "args": ["--port", "18765"]
    }
  }
}
```
The bridge also honors the `SGP_MCP_PORT` environment variable.

### Option C — Direct HTTP JSON-RPC 2.0（无内置 MCP 客户端时的通用调用方式）
PowerShell:
```powershell
$body = '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_workspace_status","arguments":{}}}'
Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:18765/mcp" -ContentType "application/json" -Body $body
```
curl:
```bash
curl -sS -X POST http://127.0.0.1:18765/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

See [`mcp_config.example.json`](./mcp_config.example.json) for ready-to-copy client config templates.

---

## 2. MCP Tools Reference（共 10 个工具）

| Tool | Required Args | Optional Args | Purpose |
| :--- | :--- | :--- | :--- |
| `get_workspace_status` | *(none)* | *(none)* | 返回全部已打开图层列表（索引/名称/角色/图元数/包围盒/负片标志）、`placement_count`、`has_x2_components`、`.gbrjob` 摘要、当前生效 `dfm_rules` 及 DFM 问题统计 |
| `get_layer_summary` | *(none)* | `layer_index` (int), `layer_name` (str) | 读取指定图层的光圈/刀具表、最小/最大线宽与孔径、图元分类计数、包围盒及 X2 网络/元件清单 |
| `query_layer_items` | *(none)* | `layer_index`, `layer_name`, `type` (`flash`/`line`/`arc`/`region`), `dcode` (int), `region_mm` (`{x1,y1,x2,y2}`), `offset` (int), `limit` (1–200, default 50) | 分页查询图层内具体图元（坐标、包围盒、D 码、极性、源码行号、X2 网络/位号） |
| `get_layer_source` | *(none)* | `layer_index`, `layer_name`, `start_line` (1-based), `end_line` (1-based, 最多 300 行/次) | 读取指定图层的原始 Gerber / Excellon 源码片段 |
| `run_dfm_analysis` | *(none)* | 见下方规则阈值表（未传参数时自动沿用软件当前生效规则/用户导入的自定义规则） + `max_issues` (default 400, 1–2000), `push_to_ui` (bool, default `true`) | 运行内置空间网格 DFM 分析，默认将所有可定位问题直接推送至软件左侧 `DFM检查` 列表 |
| `publish_dfm_issues` | `issues` (array) | `replace` (bool, default `false`), `source_label` (str, default `"AI"`) | 将 AI 审查发现的可定位问题发布到软件 DFM 列表，**无法定位的问题自动忽略** |
| `focus_issue` | *(none)* | `issue_id` (str, 如 `DFM-0001`/`AI-0001`), `index` (int) | 控制软件画布立即跳转、放大并高亮标注指定问题 |
| `clear_dfm_issues` | *(none)* | *(none)* | 清空软件 DFM 问题列表和画布标注 |
| `load_placement_file` | `file_path` (str) | *(none)* | 导入 Pick-and-Place / CPL / `.pos` / `.csv` 器件坐标文件的绝对路径，自动关联位号 |
| `render_region_image` | `x_mm` (num), `y_mm` (num) | `width_mm` (default `12.0`), `height_mm` (default `12.0`), `layers` (str[]), `size_px` (128–1600, default `640`) | 截取指定坐标附近的高清 PNG 图像（返回 `image/png` base64 + 坐标 metadata），用于多模态 AI 视觉辨认丝印位号和缺陷形态 |

> Users can also edit DFM rules directly inside the app's **DFM规则** dialog (click **确认应用** to save and apply), or edit the friendly `dist/dfm_rules_demo.txt` file (also supports `.json`) and import it; `get_workspace_status` returns the active `dfm_rules` and `run_dfm_analysis` uses them as its base.

### `run_dfm_analysis` Default Rules & Common Fab Reference

| Parameter | Rule Code | Default (`mm`) | Typical Standard Fab Reference |
| :--- | :--- | :--- | :--- |
| `min_trace_width_mm` | `MIN_TRACE_WIDTH` | `0.127` (5 mil) | 常规 1oz 铜厚：4–6 mil (`0.10–0.15 mm`) |
| `min_clearance_mm` | `MIN_COPPER_CLEARANCE` | `0.127` (5 mil) | 常规 1oz 铜厚：4–6 mil (`0.10–0.15 mm`) |
| `min_drill_mm` | `MIN_DRILL_SIZE` | `0.30` | 常规机械钻孔：≥ `0.20–0.30 mm` |
| `min_annular_ring_mm` | `MIN_ANNULAR_RING` | `0.125` (~5 mil) | 常规过孔焊环：≥ `0.10–0.15 mm` |
| `min_hole_to_hole_mm` | `HOLE_TO_HOLE` | `0.25` | 孔边到孔边：≥ `0.25–0.30 mm` |
| `min_silk_width_mm` | `MIN_SILK_WIDTH` | `0.15` (~6 mil) | 常规丝印线宽：≥ `0.15 mm` |
| `check_silk_on_pad` | `SILK_ON_PAD` | `true` | 检查丝印是否压在裸露焊盘上 |
| `min_mask_bridge_mm` | `MIN_SOLDERMASK_BRIDGE` | `0.10` | 绿油阻焊桥：≥ `0.10 mm` |
| `min_edge_clearance_mm` | `MIN_EDGE_CLEARANCE` | `0.30` | 铜箔/钻孔到板边：≥ `0.30–0.50 mm` |

---

## 3. `publish_dfm_issues` Item Schema & Strict Locatability Rule

Every item in `issues` **MUST** contain at least one valid Gerber location:
- `position_mm`: `{ "x": <number>, "y": <number> }`, OR
- `region_mm`: `{ "x1": <num>, "y1": <num>, "x2": <num>, "y2": <num> }`, OR
- `segment_mm`: `{ "x1": <num>, "y1": <num>, "x2": <num>, "y2": <num> }`, OR
- Valid `(layer_name | layer_index)` + `item_index` referencing an existing graphic primitive.

> **Important**: Issues without a valid Gerber location (or without `title`/`description`) are **silently dropped** by SGP and counted in `ignored_non_locatable`. Never publish generic, unlocatable manufacturing advice.

Example payload:
```json
{
  "replace": false,
  "source_label": "AI",
  "issues": [
    {
      "id": "AI-0001",
      "rule_code": "MIN_CLEARANCE_REVIEW",
      "severity": "error",
      "title": "QFN 相邻引脚铜间距偏小",
      "description": "U3 第 4、5 引脚焊盘边缘间距仅 0.092 mm，低于 0.127 mm 目标工艺。",
      "suggestion": "建议缩小对应阻焊开窗或微调焊盘宽度至 0.22 mm。",
      "measured_mm": 0.092,
      "threshold_mm": 0.127,
      "layer_name": "TOP.pho",
      "component_ref": "U3",
      "pin_info": "4,5",
      "net_name": "SDA",
      "component_source": "AI",
      "position_mm": { "x": 45.20, "y": 32.15 },
      "region_mm": { "x1": 44.60, "y1": 31.65, "x2": 45.80, "y2": 32.65 },
      "segment_mm": { "x1": 45.15, "y1": 32.15, "x2": 45.242, "y2": 32.15 }
    }
  ]
}
```
Supported `severity` values: `"error"` (`错误`), `"warning"` (`警告`), `"info"` (`提示`).

---

## 4. MCP Resources（共 2 个资源）

- `gerber://workspace/summary` (`application/json`) — 与 `get_workspace_status` 相同的工作区概览。
- `gerber://dfm/issues` (`application/json`) — 软件当前 DFM 问题列表完整 JSON。

---

## 5. Recommended AI DFM Review SOP（标准分析流程）

1. **探活与读取工作区**：调用 `get_workspace_status`。若 `layer_count == 0`，提示用户先在软件里打开 Gerber / ZIP / 文件夹。记录 `has_x2_components` 与 `placement_count`。
2. **补充位号坐标（按需）**：若 `has_x2_components == false` 且 `placement_count == 0`，且用户手头有 Pick-and-Place / CPL / `.pos` / `.csv` 文件，先调用 `load_placement_file` 导入以获得精准位号匹配。
3. **运行几何基线检查**：调用 `run_dfm_analysis`（如用户指定了板厂工艺规则，覆盖对应参数）。根据需要用 `get_layer_summary`、`query_layer_items`、`get_layer_source` 深入复核关键层。
4. **三级位号确认**：
   - 优先级 1：X2 原生 `.C` / `.P` / `.N` 属性（引擎已自动附带）。
   - 优先级 2：导入的 CPL 坐标文件匹配结果（`component_source: "CPL"`）。
   - 优先级 3：对仍缺少位号的高风险 `error` / 关键 `warning`，调用 `render_region_image`（传入问题坐标 `x_mm`/`y_mm` 及 `width_mm: 10–14`、`layers` 指定丝印层 + 对应铜层 + 钻孔层）直接视觉读取丝印位号。
5. **回写可定位问题**：用 `publish_dfm_issues` 仅提交在 Gerber 上可精准定位的补充发现或带 AI 辨认位号的结果（检查返回的 `accepted` 与 `ignored_non_locatable`）。
6. **画布联动与结构化汇报**：对最严重的 1 条问题可调用 `focus_issue` 帮用户直接定位到软件画面。最终用简洁中文输出报告，每条包含：问题 ID、级别、位号（及来源）、图层、坐标 `(x, y) mm`、实测值 vs 阈值、修复建议。

---

## 6. Troubleshooting（常见问题）

- **连接被拒绝 / `/health` 不通**：确认 `SGP_V1.0.0.exe` 正在运行，且工具栏左侧 `MCP` 按钮为翠绿色而非灰蓝色。
- **端口不是 `18765`**：可能被其他进程占用，SGP 会自动递增至 `18766`–`18774`，请以软件工具栏 `MCP :xxxxx` 显示的端口为准并更新配置。
- **`publish_dfm_issues` 返回 `ignored_non_locatable > 0`**：部分条目缺少合法的 `position_mm` / `region_mm` / `segment_mm` 或有效的 `(layer_name|layer_index + item_index)`，或者缺少 `title`/`description`。补齐坐标后再发布。
- **找不到 `sgp_mcp_bridge.exe`**：单文件版首次启动会自动解压到 `%LOCALAPPDATA%\SmartGerberPilot\SGP_V1.0.0_<CRC32>\`，点击工具栏 `MCP :xxxxx` 按钮即可直接复制正确的完整路径。
- **`render_region_image` 看不清丝印位号**：适当缩小 `width_mm`/`height_mm`（如 `6–10 mm`）、增大 `size_px`（如 `800–1024`），并显式传入 `layers` 只保留目标面的丝印层与焊盘层。
