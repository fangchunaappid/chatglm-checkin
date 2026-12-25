# 智谱清言每日签到

自动领取智谱清言（chatglm.cn）的每日登录积分、会员/季节活动、每日任务与新手任务，支持余额回读、refresh_token 自动续期与飞书推送。

基于 [adgykun/chatglm-daily](https://github.com/adgykun/chatglm-daily)（MIT）改造，其底层为 [L0NE-6/ChatGLM-Daily](https://github.com/L0NE-6/ChatGLM-Daily)（MIT），按其「单文件脚本 + GitHub Actions」模式整理。

## 它做了什么

1. 每日登录积分（幂等，已领取则跳过）
2. 会员积分活动与季节活动领取
3. 每日任务中心、新手任务
4. 领取前后回读余额与任务进度，核对到账
5. refresh_token 到期前自动续期，续期后的新凭据加密缓存在 Actions cache，跨运行保持有效（约半年免维护）

**时间**：GitHub Actions 自带 6 档 cron（北京时间 08:10/12:10/16:10/20:10/00:10/04:10），利用调度延迟的随机性覆盖全天；重复运行只返回「已领取」，不会重复推送。

## 第一次使用

### 1. 导出凭据

1. 浏览器登录 https://chatglm.cn，按 `F12`
2. 「网络」面板刷新页面，点任意请求 → 请求标头 → 复制整行 `Cookie`
3. 从中取出：
   - `chatglm_token`（JWT，约 24 小时有效）
   - `chatglm_refresh_token`（约半年有效，续期用）
4. `device_id`：控制台执行下面代码解出（token 不出本机）：

```js
const t=prompt("粘贴 chatglm_token");
const p=JSON.parse(decodeURIComponent(escape(atob(t.split(".")[1].replace(/-/g,"+").replace(/_/g,"/")))));
copy(p.device_id); console.log(p.device_id);
```

### 2. 配置仓库 Secrets

| Secret | 说明 |
| --- | --- |
| `CHATGLM_TOKEN` | access token（JWT，约 24h） |
| `CHATGLM_REFRESH_TOKEN` | refresh token（约半年，续期用） |
| `CHATGLM_DEVICE_ID` | 设备 UUID |
| `CHATGLM_CACHE_KEY` | 任意随机串，用于加密 Actions cache 里的续期凭据 |
| `FEISHU_WEBHOOK` | 飞书机器人地址（可选；默认全部成功时不推送，失败才推） |

本地可用仓库自带的 `save_secret.py` 直接写入（读 Git 凭据管理器，不落明文）：

```powershell
python save_secret.py CHATGLM_TOKEN
```

### 3. 首次验证

Actions → ChatGLM Daily Checkin → Run workflow（勾选 force_push 可强制推飞书看结果）。

## 本地运行

```powershell
pip install -r requirements.txt
$env:CHATGLM_TOKEN="..."
$env:CHATGLM_REFRESH_TOKEN="..."
$env:CHATGLM_DEVICE_ID="..."
python chatglm_daily.py --query   # 只读查询余额/任务
python chatglm_daily.py           # 签到
```

## 说明

- 自动签到属于非官方自动化，账号风险自负；仅限自用。
- 本仓库仅做工程整理（Actions 加密缓存续期、keepalive、飞书通知策略），核心签到逻辑来自上游。
- 上游 MIT 许可，保留原版权声明，见 [LICENSE](LICENSE)。
