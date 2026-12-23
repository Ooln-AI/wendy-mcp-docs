# Wendy MCP Public Integration Guide

Distribution classification: public.

- Document version: 2.0
- Analytics response schema version: 1.13
- Backtest response schema version: 1.7
- Last updated: 2026-12-23

## What Wendy can do in your name

Most Wendy tools only read market data and calculate results. Some tools act for you on your
Wendy account. Before you connect Wendy, know that it can:

- **Send you email.** Wendy can email alerts when one of your market watches triggers. It can
  also email a summary when a long backtest finishes. Email goes only to the verified address of
  your signed-in Wendy account. No tool lets the assistant choose another recipient.
  `set_watch_email` turns alert email on or off for a watch.
- **Delete your watches.** `delete_watch` permanently removes a watch and stops its alerts. A
  deleted watch cannot be restored. Wendy keeps its past activity for audit.
- **Create and change watches.** `create_watch` saves a watch on your account. `activate_watch`
  starts checking it on a schedule and sending its alerts. `pause_watch` and `resume_watch` stop
  and restart those checks.
- **Queue backtests.** `run_backtest` starts a historical simulation on Wendy's servers. It uses
  your plan's daily backtest allowance.
- **Save, replace and clear your preferences.** `set_preferences` stores your timezone, session
  and indicator settings on your account. It can also overwrite or remove settings you saved
  before.

Wendy cannot place trades, move money, make payments, publish or post content, or change who can
access your account or data. It sends no messages except email to your own verified address. You
can view, pause and delete your watches at any time in the
[My Wendy Alerts workspace](https://mcp.wendy.trade/account/start).

## Purpose and scope

Wendy exposes deterministic market analytics, structured user preferences, historical strategy
backtesting, and automated market watches with email alerts through the Model Context Protocol
(MCP). This guide describes the public production integration contract: how to connect, discover
tools, make calls, interpret results, and handle errors.

Wendy provides market analysis, simulation, and condition monitoring only. It does not place
trades, execute brokerage orders, select investments, or provide personalized investment advice.
Calculation internals, source code, internal prompts, model weights, market-data sourcing,
infrastructure, caching, operational thresholds, and security controls are proprietary and are not
part of the public contract.

The live production MCP `tools/list` response is authoritative for tool names, descriptions,
annotations, input JSON Schemas, enums, defaults, and bounds. The public production surface
exposes **46 tools** across five capability groups:

- **9 market analytics tools** (`support_resistance`, `gamma_exposure`, `market_regime`,
  `market_participation`, `market_volatility`, `expected_range`, `price_action`,
  `strike_comparison`, `economic_calendar`)
- **25 individual technical indicator tools** (`calculate_ema` through
  `calculate_fibonacci_retracement`, plus `find_historical_gaps`)
- **1 preference tool** (`set_preferences`)
- **2 strategy backtesting tools** (`run_backtest`, `get_backtest`)
- **9 market watch & alert tools** (`plan_watch_request`, `create_watch`, `activate_watch`,
  `list_watches`, `get_watch_activity`, `pause_watch`, `resume_watch`, `set_watch_email`,
  `delete_watch`)

## Connection

Wendy uses MCP over Streamable HTTP.

| Item | Value |
|---|---|
| Endpoint | `https://mcp.wendy.trade/mcp` |
| Transport | MCP Streamable HTTP |
| Authentication | OAuth 2.1 authorization code flow with PKCE through WorkOS AuthKit |
| Session model | Stateless; the client retains conversation state |
| Account & alerts portal | `https://mcp.wendy.trade/account/start` |
| Assistant launch links | `https://mcp.wendy.trade/go/connect?assistant=chatgpt\|claude\|muse` |
| Request format | MCP JSON-RPC, normally handled by an MCP SDK |

MCP clients discover authorization through Wendy's RFC 9728 protected-resource metadata and the
authorization server's OAuth metadata. The authorization flow uses PKCE and obtains a bearer token
for the Wendy resource. New users connecting through a supported assistant automatically receive a
**Free** Wendy account with no credit card required; Wendy verifies the bearer token and live plan
entitlements on every request.

Never embed access or refresh tokens in source code, commit them to source control, or include
them in support tickets and logs. Clients connect only through the public endpoint and are not
given access to Wendy's internal infrastructure.

Protected-resource discovery is public:

```http
GET https://mcp.wendy.trade/.well-known/oauth-protected-resource/mcp
```

Missing or invalid authorization on `/mcp` returns HTTP `401` with a standards-based
`WWW-Authenticate` discovery challenge. Supported MCP clients (ChatGPT, Claude, Muse, and custom
MCP clients) complete OAuth in the user's browser and attach the resulting bearer token
automatically. See the [Wendy connection guide](https://wendy.trade/connect) for client-specific
setup.

## Plans and allowances

Entitlements are enforced dynamically from the account's active plan:

| Plan | Daily tool calls | Daily backtests | Active watches | Unlocked capabilities |
|---|---|---|---|---|
| **Free** | 10 | 0 | 0 | 25 technical indicators, `market_regime`, `market_participation`, `expected_range`, `price_action`, `economic_calendar`, `set_preferences` |
| **Core** | 100 | 0 | 0 | Everything in Free, plus `support_resistance`, `gamma_exposure`, `strike_comparison`, `market_volatility` |
| **Pro** | 500 | 10 | 15 | Everything in Core, plus strategy backtesting (`run_backtest`, `get_backtest`) and automated market watches & email alerts |
| **Desk** | 2,000 | 50 | 50 | Everything in Pro, with higher daily tool, backtest, and active-watch allowances |

When a call requires a higher tier or reaches the account's daily allowance, Wendy returns a
structured refusal including machine-readable metadata (`_meta["wendy/reasonCode"]` and
`_meta["wendy/upgradeUrl"]`) pointing to a contextual upgrade page. See
[wendy.trade/pricing](https://wendy.trade/pricing) for current pricing.

## Quick start with Python

For diagnostic or custom-client development, install the official MCP Python SDK and supply an
OAuth access token obtained through an approved authorization-code flow:

```bash
pip install mcp
export WENDY_MCP_URL="https://mcp.wendy.trade/mcp"
export WENDY_MCP_ACCESS_TOKEN="replace-with-short-lived-oauth-access-token"
```

This example initializes a session, discovers the current 46-tool schema, and makes one tool call:

```python
import asyncio
import os
from datetime import timedelta

from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client


async def main() -> None:
    headers = {"Authorization": f"Bearer {os.environ['WENDY_MCP_ACCESS_TOKEN']}"}

    async with (
        streamablehttp_client(
            os.environ["WENDY_MCP_URL"],
            headers=headers,
            timeout=timedelta(seconds=30),
            sse_read_timeout=timedelta(seconds=180),
        ) as (read, write, _),
        ClientSession(
            read,
            write,
            read_timeout_seconds=timedelta(seconds=180),
        ) as session,
    ):
        await session.initialize()

        catalog = await session.list_tools()
        for tool in catalog.tools:
            print(tool.name, tool.inputSchema)

        result = await session.call_tool(
            "calculate_ema",
            {
                "ticker": "SPY",
                "period": 20,
                "timeframe": "1d",
            },
        )
        print(result.structuredContent)


asyncio.run(main())
```

This example does not implement browser authorization, refresh, or revocation. Production clients
must implement the published OAuth discovery contract or use an MCP client that does so.

## Recommended client flow

1. Open an MCP Streamable HTTP connection and call `initialize`.
2. Call `tools/list` and use the returned schemas and tool annotations for routing and validation.
3. Call `tools/call` with one public tool name and arguments that validate against its schema.
4. Read `structuredContent` from the MCP result and inspect its top-level `status`.
5. Store `request_id` with your trace so Wendy support can correlate a specific call.

Do not hard-code a private copy of the input schemas. Cache discovery briefly if needed, but
refresh it on startup or deployment so additive contract changes do not require a client release.
Ignore unrecognized response fields and branch on documented status and reason-code values.

## Tool catalog

### Market analytics (9 tools)

#### `support_resistance` *(Core+)*

Locates structural support and resistance and reports the evidence and current state of requested
levels across 17 timeframes.

- Required: `ticker`
- Optional: `mode` (`intraday` or `swing`; default `intraday`), `components`
- Components: `structural_levels`, `nearest_support`, `nearest_resistance`, `level_ladder`,
  `confluence`, `broken_levels`
- Use for: price structure, nearby levels, confluence, breaks, retests, and reclaims
- Do not use for: gamma walls, forward ranges, or named technical indicators

```json
{
  "ticker": "SPX",
  "mode": "intraday",
  "components": ["nearest_support", "nearest_resistance", "confluence"]
}
```

#### `gamma_exposure` *(Core+)*

Returns modeled option-chain gamma context. Results are estimates based on observable market data
and do not represent known dealer inventory.

- Required: `ticker`
- Optional: exact `expiration` in `YYYY-MM-DD`, `components`
- Components: `put_wall`, `call_wall`, `gamma_flip`, `dealer_gamma_state`, `net_gex`,
  `strike_concentrations`, `spot_context`
- Supported instruments: options-supported equities, ETFs, and supported cash indices
- Do not use for: structural price levels or statistical ranges

```json
{
  "ticker": "SPX",
  "expiration": "2027-01-15",
  "components": ["put_wall", "call_wall", "gamma_flip", "spot_context"]
}
```

#### `market_regime` *(Free+)*

Describes current market conditions and compares them with previous or similar historical
sessions, distinguishing the latest tape state from the shape of the full session.

- Required: `ticker`
- Optional: `components`, `comparison_alignment`, `as_of`, `similarity_lookback_sessions`
- Comparison alignment: `same_elapsed_session_time` (default) or `completed_previous_session`
- Components: `current_regime`, `previous_regime`, `comparison`, `session_evidence`,
  `previous_session_evidence`, `trend`, `strength`, `volatility`, `momentum`, `participation`,
  `timeframe_alignment`, `similar_sessions`, `realized_move_context`

```json
{
  "ticker": "NVDA",
  "components": ["current_regime", "session_evidence", "timeframe_alignment"],
  "comparison_alignment": "same_elapsed_session_time"
}
```

#### `market_participation` *(Free+)*

Reports intraday US equity market breadth and participation structure across the eligible equity
universe—showing whether an index move is broad-based or concentrated, along with advance/decline,
equal-weight vs. cap-weight dispersion, and sector participation context.

- Use for: market breadth, sector participation, concentration vs. broad participation
- Read exact optional parameters and component filters from live `tools/list`

#### `market_volatility` *(Core+)*

Analyzes index and term-structure volatility context (VIX complex, intraday realized path, and
historical cutoff-matched percentile references across a rolling 252-session reference window).

- Use for: volatility regime, term-structure shifts, and historical volatility percentile context
- Read exact optional parameters from live `tools/list`

#### `expected_range` *(Free+)*

Returns symmetric one- and two-standard-deviation statistical bounds for the remaining session or
a multi-session horizon. It expresses magnitude, not direction, a price target, or the probability
that a bound will be reached.

- Required: `ticker`
- Optional: `mode` (`intraday` or `swing`), `swing_horizon`, `include_path`,
  `supplied_volatility`, `components`
- Components: `remaining_session_range` for intraday, `multi_session_range` for swing, and
  optional `range_path` for either mode
- `supplied_volatility`, when used, is annualized decimal volatility (`0.25` means 25%)

```json
{
  "ticker": "NVDA",
  "mode": "swing",
  "swing_horizon": 10,
  "include_path": false,
  "components": ["multi_session_range"]
}
```

#### `price_action` *(Free+)*

Reports confirmed price-structure events and associated origin zones, fair-value gaps, and
liquidity references. Events are confirmed on completed bars.

- Required: `ticker`
- Optional: `timeframe` (`15m`, `30m`, `1h` default, `4h`, `1d`), `as_of`, `components`
- Components: `structure_events`, `origin_zones`, `fair_value_gaps`, `liquidity_references`

```json
{
  "ticker": "BTC/USD",
  "timeframe": "4h",
  "components": ["structure_events", "fair_value_gaps"]
}
```

#### `strike_comparison` *(Core+)*

Places one or two customer-selected option contracts in market context. It describes only the
contracts supplied by the caller and never searches, ranks, scores, or recommends contracts.

- Required: `ticker`, `contracts` (one or two exact contracts: `expiration`, `option_type`,
  `strike`)
- Two-contract results express numeric differences in the order supplied, without a preference

```json
{
  "ticker": "NVDA",
  "contracts": [
    {"expiration": "2027-01-15", "option_type": "call", "strike": 650}
  ]
}
```

#### `economic_calendar` *(Free+)*

Returns scheduled US macroeconomic releases and policy events (such as CPI, FOMC, NFP, GDP, PCE)
with release timestamps, status, and event context.

- Use for: upcoming or recent scheduled US macroeconomic events and event-risk awareness
- Read exact date/filter parameters from live `tools/list`

---

### Individual technical indicators (25 tools, Free+)

Each technical indicator is exposed as its own dedicated read-only MCP tool so clients and agents
can inspect per-indicator schemas and call only the calculations requested:

| Public tool name | Calculation |
|---|---|
| `calculate_ema` | Exponential Moving Average (EMA) |
| `calculate_sma` | Simple Moving Average (SMA) |
| `calculate_atr` | Average True Range (ATR) |
| `calculate_rsi` | Relative Strength Index (RSI) |
| `calculate_realized_volatility` | Realized Volatility |
| `calculate_adx` | Average Directional Index (ADX) |
| `calculate_stochastic` | Stochastic Oscillator |
| `calculate_stoch_rsi` | Stochastic RSI |
| `calculate_obv` | On-Balance Volume (OBV) |
| `calculate_mfi` | Money Flow Index (MFI) |
| `calculate_cci` | Commodity Channel Index (CCI) |
| `calculate_williams_r` | Williams %R |
| `calculate_parabolic_sar` | Parabolic SAR |
| `calculate_atr_state` | Composite ATR Volatility State |
| `calculate_bollinger_bands` | Bollinger Bands |
| `calculate_squeeze_momentum` | Squeeze Momentum |
| `calculate_macd` | MACD |
| `calculate_anchored_vwap` | Anchored / Session VWAP |
| `calculate_volume_profile` | Volume Profile & Value Area |
| `calculate_relative_strength` | Relative Strength vs. Benchmark |
| `calculate_moving_average_crossover` | Moving-Average Crossover |
| `calculate_reference_levels` | Reference Price Levels (PDH/PDL, session/week/month opens & highs/lows) |
| `find_historical_gaps` | Historical Price Gaps & Fill State |
| `calculate_ichimoku` | Ichimoku Cloud |
| `calculate_fibonacci_retracement` | Fibonacci Retracement Levels |

Supported indicator timeframes are `1m`, `2m`, `3m`, `5m`, `10m`, `15m`, `30m`, `45m`, `1h`,
`2h`, `3h`, `4h`, `1d`, `1w`, `2w`, and `1M`. Timeframes are case-sensitive: `1m` is one minute;
`1M` is one calendar month. Callers supply customer-selected parameters; Wendy does not infer
missing choices.

Example arguments (`calculate_ema`):

```json
{
  "ticker": "NVDA",
  "period": 20,
  "timeframe": "1d",
  "include_partial": true,
  "session": "regular",
  "adjusted": true
}
```

---

### Structured preferences (1 tool, Free+)

#### `set_preferences`

Stores structured customer preferences that Wendy applies to later analytics calls. Call this tool
only when the customer explicitly asks to remember, change, or clear a preference. Explicit
arguments in a later analytics request always override a saved preset.

- Required: `preferences`, containing at least one change
- Supported settings: IANA display timezone, intraday equity session (`regular` or `extended`),
  and up to 24 complete indicator presets
- Clearing: `clear_timezone`, `clear_intraday_equity_session`, `remove_indicator_presets`
- Safety boundary: accepts structured settings only—never place passwords, tokens, prompts, free
  text, account numbers, or trading positions in preferences

---

### Strategy backtesting (2 tools, Pro+)

Wendy provides asynchronous historical strategy backtesting for spot equities/ETFs, crypto, FX,
and multi-leg equity/index options strategies with deterministic fill accounting and no-lookahead
enforcement.

#### `run_backtest`

Compiles and queues a historical backtest job from a structured request and returns
`status: "queued"` with `job.job_id` (or `clarification_required`, `unsupported`, or
`unavailable`).

#### `get_backtest`

Retrieves status and completed performance, trade/fill ledger, risk metrics, drawdown, and
economic reconciliation evidence for a submitted `job_id`. Backtest responses follow schema
version `1.7`. For long-running jobs, Wendy can also deliver a completion summary email to the
account's verified email address.

#### Asynchronous backtest polling contract

Clients poll `get_backtest` with capped backoff until a terminal state is reached:

- **Continue polling:** `queued`, `running` (and retry transiently on `unavailable`)
- **Stop polling (terminal):** `succeeded` (`result` populated), `failed`, `cancelled`, `expired`

Illustrative `run_backtest` queued response (`structuredContent`):

```json
{
  "schema_version": "1.7",
  "status": "queued",
  "job": {
    "job_id": "bt_example_id",
    "status": "queued"
  }
}
```

Illustrative `get_backtest` in-progress vs. finished responses (`structuredContent`):

```json
{
  "schema_version": "1.7",
  "status": "running",
  "job": {
    "job_id": "bt_example_id",
    "status": "running"
  },
  "result": null
}
```

```json
{
  "schema_version": "1.7",
  "status": "succeeded",
  "job": {
    "job_id": "bt_example_id",
    "status": "succeeded"
  },
  "result": {
    "summary": {"...": "performance, risk metrics, fills, and reconciliation"}
  }
}
```

---

### Market watches & automated alerts (9 tools, Pro+)

Wendy supports durable, server-evaluated market watches with email notifications and web
management via the [My Wendy Alerts workspace](https://mcp.wendy.trade/account/start).

#### Creation & activation workflow

1. **`plan_watch_request`** *(read-only)* — Statelessly validates candidate symbols and compiles a
   verbatim customer watch request into a typed `WatchSpec` draft preview and short-lived signed
   compilation token (or returns `clarification_required` / terminal `unsupported`). Does not store
   or modify account state.
2. **`create_watch`** — Persists the validated draft watch in a non-active state for user review.
3. **`activate_watch`** — Arms a created watch for live scheduled evaluation and alert delivery.

#### Management & history tools

- **`list_watches`** *(read-only)* — Lists the authenticated user's watches and current states.
- **`get_watch_activity`** *(read-only)* — Returns recent evaluation and trigger history for a
  watch.
- **`pause_watch`** — Pauses live evaluation for an active watch without deleting it.
- **`resume_watch`** — Resumes evaluation for a paused watch.
- **`set_watch_email`** — Enables or disables email delivery for a watch or account.
- **`delete_watch`** — Permanently deletes a watch and stops future notifications.

## Instruments and input conventions

The general market tools accept US equities, ETFs, the SPX cash index, crypto pairs, and FX pairs.
SPX is currently the only cash index in the public production contract; NDX and RUT requests are
rejected by the public gateway. Option-dependent tools require a supported listed option chain.
Futures are not part of the public contract. An otherwise valid component may be unavailable or
inapplicable for a particular asset—for example, a cash index does not have trade volume.

Follow these conventions:

- Treat all enums and symbol formats as case-sensitive unless the live schema says otherwise.
- Use ISO `YYYY-MM-DD` for option expirations and calendar dates.
- Use an ISO date/time with an explicit UTC offset, or epoch time, for historical `as_of` calls.
- Do not send undeclared properties; nested input objects use strict schemas.
- Do not send internal `customer_id` or `tenant_id` arguments. The public gateway derives identity
  strictly from the authenticated OAuth bearer token and strips internal fields from public schemas.
- For `plan_watch_request` and `run_backtest`, follow the live schema's verbatim-request and
  clarification rules; for all structured analytics tools, send structured arguments rather than
  natural-language questions.

## Response contract

A successful analytics MCP call returns a structured Wendy response in `structuredContent`.
Clients should parse the envelope before interpreting component-specific values:

```json
{
  "schema_version": "1.13",
  "disclosure": "Snapshot data only, not investment advice or a recommendation. You decide.",
  "request_id": "correlation-id",
  "received_at": "2026-12-19T14:30:00Z",
  "completed_at": "2026-12-19T14:30:01Z",
  "duration_ms": 1000,
  "status": "complete",
  "symbol": "NVDA",
  "skills": ["technical_indicators"],
  "completed": [
    {
      "skill": "technical_indicators",
      "component": "ema",
      "value": {"...": "component-specific structured data"},
      "observed_at": {"bars": "source observation timestamp"},
      "parameters": {"period": 20, "timeframe": "1d"},
      "bar_status": "completed",
      "window_status": null
    }
  ],
  "unavailable": [],
  "skipped": [],
  "unsupported": [],
  "clarification": null
}
```

The example above illustrates the envelope, not a quoted market result. Fields inside `value` vary
by component. Preserve `observed_at`, `bar_status`, and `window_status` when presenting a result so
users can understand freshness and whether a forming bar contributed.

Top-level statuses:

| Status | Meaning | Client action |
|---|---|---|
| `complete` | All requested, applicable components completed | Present the result |
| `partial` | Some components completed and others did not | Present completed data and disclose gaps |
| `clarification_required` | A customer-selected input is missing or invalid | Ask the exact clarification question, then make a new call |
| `unsupported` | The request or all requested components are outside the contract | Do not retry unchanged |
| `unavailable` | No requested component could complete at this time | Inspect gap metadata and retry only when allowed |

Every item in `unavailable`, `skipped`, or `unsupported` includes a machine-readable
`reason_code`, an `error_class`, and a `retryable` flag. Use those fields instead of matching human
text:

| `error_class` | Meaning | Client action |
|---|---|---|
| `needs_input` | The caller must supply or correct an argument | Correct the request; do not auto-fill a customer choice |
| `permanent` | The same request is not expected to work | Change the request or explain the limitation |
| `transient` | A temporary dependency, capacity, or timing condition occurred | Retry only when `retryable` is `true` |

When `clarification_required` is returned, `clarification.example_args` is a syntax example only.
Do not execute it automatically or treat its values as user intent.

## HTTP and MCP errors

Application-level statuses above can arrive in a successful MCP call and are separate from
transport or protocol failures.

| Signal | Meaning | Client action |
|---|---|---|
| HTTP `401` | Missing, expired, or invalid credential | Refresh or correct credentials; do not retry in a tight loop |
| HTTP `403` | Authenticated user has no linked/active Wendy account entitlement | Direct the user to complete connection/account setup; do not retry unchanged |
| HTTP `429` | Short-window burst rate limit exceeded | Honor `Retry-After` and retry with exponential backoff |
| HTTP `5xx` or connection timeout | Temporary service or network failure | Retry read-only calls idempotently with capped exponential backoff |
| MCP `isError: true` with `_meta["wendy/reasonCode"]` | Plan tier required (`plan_upgrade_required`) or daily plan allowance exhausted (`daily_tool_calls_allowance_exceeded`, `daily_backtests_allowance_exceeded`) | Inspect `result._meta["wendy/reasonCode"]` and present `result._meta["wendy/upgradeUrl"]`; for allowance limits, do not retry before the `Retry-After` reset |
| MCP `isError: true` (other) | Protocol, tool name, or schema validation failure | Log the sanitized error and correct the call |
| Wendy `status: unavailable` or `partial` | Tool executed but data or a component was unavailable | Follow per-gap `retryable` metadata |

Illustrative tool-level plan-gate / daily-allowance refusal (returned as an MCP JSON-RPC tool
result with `X-Wendy-Error-Code`, plus `Retry-After` and `RateLimit-*` headers for allowance
limits):

```json
{
  "jsonrpc": "2.0",
  "id": "call-1",
  "result": {
    "content": [
      {
        "type": "text",
        "text": "This Wendy account has used its Free plan allowance of 10 tool calls per day. This is a plan limit, not a temporary error: do not retry before 2026-12-20T00:00:00Z. Tell the user they can upgrade or change their plan for a higher allowance at https://mcp.wendy.trade/upgrade?feature=allowance&plan=core"
      }
    ],
    "isError": true,
    "_meta": {
      "wendy/reasonCode": "daily_tool_calls_allowance_exceeded",
      "wendy/upgradeUrl": "https://mcp.wendy.trade/upgrade?feature=allowance&plan=core"
    }
  }
}
```

Use `result._meta["wendy/reasonCode"]` (and the matching `X-Wendy-Error-Code` response header) to
distinguish a plan-tier gate (`plan_upgrade_required`) or daily allowance exhaustion
(`daily_tool_calls_allowance_exceeded` / `daily_backtests_allowance_exceeded`) from a temporary
HTTP `429` burst rate limit.

Recommended retry behavior is exponential backoff with jitter and a fixed attempt cap. Never retry
`needs_input` or `permanent` results unchanged, and do not blindly retry mutating watch or backtest
submissions without verifying state (`list_watches` / `get_backtest`).

## Client integration requirements

- Use OAuth discovery, authorization code with PKCE, refresh, and revocation as published by the
  authorization server.
- Keep access and refresh tokens out of prompts, source code, support tickets, and logs.
- Validate tool arguments against the live `tools/list` schema before calling.
- Preserve Wendy's disclosure when showing data to an end user.
- Do not describe modeled gamma as observed dealer inventory.
- Do not turn expected-range bounds into directional targets or guaranteed probabilities.
- Do not use `strike_comparison` to imply ranking, screening, or a recommendation.
- Present backtest results strictly as historical simulations, not guarantees of future performance.
- Retain `request_id`, tool name, top-level status, and timestamps in sanitized diagnostics.
- Do not log credentials or introduce unnecessary personal information into tool arguments.
- Treat the production endpoint and its live `tools/list` response as authoritative; staging
  capabilities are not part of this public contract.

## Support information to provide

For an integration issue, provide:

- environment name, without the credential or private endpoint query parameters;
- UTC timestamp;
- `request_id`, if one was returned;
- MCP method or tool name;
- HTTP status, MCP `isError`, Wendy top-level `status`, and `reason_code` values;
- a redacted argument shape and the client SDK name/version.

Never send access tokens, API keys, raw authorization headers, or customer personal information.

Public account, support, and policy pages:

- Account & Alerts: <https://mcp.wendy.trade/account/start>
- Connect Guide: <https://wendy.trade/connect>
- Pricing: <https://wendy.trade/pricing>
- Support: <https://wendy.trade/support>
- Privacy: <https://wendy.trade/privacy>
- Terms: <https://wendy.trade/terms>
