# 禅道工具与目标环境

已有有效配置时只查相关项。下列子命令使用 `python -m zentao_tool.cli`。

## 工具与用户

- 工具不可用时查 `--help` 及 `ZENTAO_TOOL_HOME`。有可信检出且允许安装时用 `python -m pip install -e <path>`，否则说明缺少配套工具，不遍历业务仓库。
- 缺少配置时根据 `show-config` 和用户提供的工作区、本人 Git 作者及账号信息，用 `init-config --workspace-root <path> --git-author <name-or-email>` 初始化。支持 `ZENTAO_ACCOUNT`、`ZENTAO_PASSWORD`，不得输出秘密。测试和正式凭据不同则分环境配置。不要复制他人的映射。
- 需确定执行归属时用 `ping`、`list-scopes --limit 1000` 查询，仍不明确才列出候选请用户选择。已确认映射用 `configure-execution <alias> <execution-id> <name> <product-id> --repository <pattern> [--project-id <id>]`。环境映射优先于全局映射。

## 选择环境

`--env` 放在子命令前。`formal_auto` 优先正式内网，不可达时在执行前选择正式外网，上传过程中不换端点。核对各步实际目标一致。只有明确获准使用测试系统时才选 `--env test`。

- Formal intranet: `http://10.70.33.19/`; formal internet: `https://itms.changhongnetwork.net:28443/`. Both Web pages and `/api.php/v1` now start at the site root. Do not append `/biz` to formal links or comment endpoints.

正式环境旧配置如含 `/biz`，仅在获准修正配置时将正式内外网的 `path_prefix` 改为空串并使用根路径 API，保留测试环境独立路由。旧登录页可能以 HTTP 200 返回 `illegal`，须验证实际登录，从已核实的 `base_web` 构造链接。
