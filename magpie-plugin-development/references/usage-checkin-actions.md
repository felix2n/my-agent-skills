# 用量、签到与卡片操作

来源：https://usemagpie.ai/docs/zh/plugins（"用量"、"签到"、"卡片操作"）

三者都是 magpie 专属钩子（OpenCode 忽略），都在**账号作用域**内运行，所以它们刷新/保存的 token 会写到该账号。`auth.usage` 的结果显示在供应商账号、`magpie quota` 与网关 `GET /v1/magpie/quotas`。

## `auth.usage(getAuth, provider)`

所有字段可选：

```js
{
  plan: "Pro",
  user: "ada@example.com",         // 厂商那边的账号名
  until: "2026-11-01T00:00:00Z",   // 套餐到期时间
  renew: "auto",                   // 或 "off"
  balance: "$12.40",
  error: "",                       // 显示在额度窗口的位置
  windows: [{
    name: "5 hours",
    used: 37,                      // 百分比；超用时 >100
    resetsAt: "2026-10-03T18:00:00Z", // 或 resetSecs: 3600
    span: 18000,                   // 窗口长度（秒）
    startsAt: "2026-10-03T13:00:00Z", // 厂商给了就写，额度条用它标出时间已过比例
    display: "370 / 1000 credits",
    amount: 370, limit: 1000, unit: "credits", // 按数量计时
    model: "opus",                 // 只统计该模型
    marker: 28.2,                  // 0–100 的已用比例，在额度条上画细线
  }],
  resets: { count: 2, until: "…", byWindow: false, fiveHour: 1, weekly: 1 }, // 可用重置次数
  signIn: "kept",                  // 同 X-Magpie-Sign-In
  actions: [{ id: "use-reset", label: "…", confirm: "…" }], // 卡片按钮，见卡片操作
}
```

- **时间**：ISO 字符串或以秒/毫秒为单位的时间戳。
- **`used` 未知时不要传**，不要用 0 表示「不知道」。未传 `used` 但给了 `amount` 和 `limit` 时，用量按它们算（1000 用了 370 → 37）。两者都没传的窗口只显示 `display`：路由不读它；所有窗口都没用量的账号按"从未读到用量"权衡，不当作剩得最多。
- **`aside: true`**：窗口连同用量和计数显示在账号卡片上，也出现在 `GET /v1/magpie/quotas`，但路由从不读它：用完不会让账号停用或靠后。会真正卡住账号的窗口不要设 `aside`。
- **预付钱包**（带 `balance` 的窗口）：显示「剩余 6,291 积分」，路由按 `balance` 走（剩得多先上，0 算用完）。窗口名已说明是剩余（如“积分”）时同时传 `balanceText`（如 `"6,291"`）代替 magpie 的说法，路由仍按 `balance`。不要只把数字放 `display`：没有 `used`、计数或 `balance` 的窗口只是文字，路由不读。
- **`marker`**：0–100 的已用比例，绘制在额度条上（与时间刻度分开）；只用于显示，路由不读；只有 `display` 的窗口带它会显示空的额度条加上线。
- **`signIn` 与 `error`**：没有 `signIn` 时，提示要重新登录的 `error` 会标记账号，一次正常读取会清除标记。

## `auth.checkin(getAuth, provider)`

用户为供应商开着签到时，magpie 每个北京日为每个已登录账号调用一次，结果显示在账号用量卡片与设置里。

```js
auth: {
  provider: "acme",
  async checkin(getAuth, provider) {
    const auth = await getAuth()
    const r = await claim(auth.access)
    if (r.already) return { outcome: "done" }
    return { outcome: "claimed", credit: r.points, streak: r.days, message: r.text }
  },
}
```

返回 `{ outcome, credit?, streak?, message? }`：

| `outcome` | 含义 |
| --- | --- |
| `claimed` | 刚签到成功；`credit` 为这次给的额度 |
| `done` | 今天已签过；供应商返回 2xx 但没有可领的是 `done`，不是 `failed` |
| `ineligible` | 账号不能参加 |
| `inactive` | 当前没有签到活动 |
| `captcha` | 供应商要求验证码。**不要去解**：由用户完成；`message` 写明去哪里完成（应用/网页、截止时间），magpie 用它代替「请在它自己的 App 里签到」 |
| `action_required` | 有可领取的东西但只能用户在供应商网页完成（如选结算账号并同意条款）。不要替用户做；`message` 写明做什么、去哪里；magpie 显示「需用户操作」和这段话，不算已签到也不算失败，用户点*立即签到*时再问一次。**只在 `magpie?.checkinActionRequired` 为 `true` 时返回**；更早的 magpie 会当 `failed`，那时返回 `inactive` 附同样 `message` |
| `failed` | 没成功；magpie 当天稍后会再试 |

- `streak`：连续天数。
- `message`：纯文本原样显示，≤300 字符。
- 抛出异常或 outcome 不在表中都算 `failed`。

## 卡片操作（`auth.usage` 的 `actions` + `auth.action`）

账号用量卡片可带插件自己的按钮（如用掉储备重置、打开充值页）。magpie 显示在用量页、菜单栏面板、终端用量页（<kbd>a</kbd>）以及 `magpie quota action <provider>[/<account>] [<id>]`。**操作只在用户点击时运行**，不会因定时、读用量或请求而运行。

```js
export const AcmePlugin = async ({ magpie }) => ({
  auth: {
    provider: "acme",
    async usage(getAuth) {
      const r = await readPlan((await getAuth()).access)
      return {
        windows: r.windows,
        resets: { count: r.banked },
        // 会显示它们的 magpie 会说明；旧版本忽略这个字段
        actions: magpie?.cardActions ? [
          ...(r.banked ? [{ id: "use-reset", label: "用一次储备的重置", confirm: "现在用掉一次储备的重置。" }] : []),
          { id: "top-up", label: "充值" },
        ] : undefined,
      }
    },
    async action(getAuth, provider, { id, signal }) {
      if (id === "top-up") return { url: "https://acme.example/billing" }
      await spendReset((await getAuth()).access, signal) // 失败时抛出供应商给的原因
      return { message: "已用掉一次重置" }
    },
  },
})
```

`actions` 每一项：

| 字段 | 含义 |
| --- | --- |
| `id` | 传给 `auth.action` 的值：小写字母、数字、`_`、`-`，≤40 字符 |
| `label` | 按钮文字，原样显示，≤40 字符；`labels` 没写到的语言显示它 |
| `labels` | 可选：其他语言（`zh`、`zh-TW`、`ja`、`de`）文字，各 ≤40 字符；`zh-TW` 缺时用 `zh` |
| `confirm` | 操作前在 magpie 面板里问的问题（消耗性操作用），≤300 字符；不写则点击即运行 |
| `confirms` | 可选：`confirm` 的其他语言文字，同 `labels` |

- `auth.action(getAuth, provider, { id, signal })` 返回 `{ message?, messages?, url? }`：`messages` 有窗口语言时显示它（选法同 `labels`），否则 `message`（≤300 字符），都没有显示「完成」；`https://` 的 `url` 用用户浏览器打开，其他丢掉；抛异常即失败并显示其消息。之后卡片重新读取，由 `usage` 说明变化。
- magpie 保留前 4 个 `id` 合法且有 `label` 的操作；重复 `id` 丢弃；只有插件有 `auth.action` 才保留；只运行**账号上一次读取**列出的 `id`。
- 从另一台电脑的 magpie 读来的卡片，或上一次读取失败沿用旧读数的卡片，不显示操作。
- magpie 不处理付款：充值用 `https://` `url` 打开供应商页面。
- 兼容性：早于 v0.1.5169 的 magpie 不显示操作也不调用 `auth.action`，列出前先检查 `magpie?.cardActions`；不为 `true` 时不写 `actions`（卡片照常显示 `resets`，无 `magpie` 输入的 OpenCode 仍运行插件）。
