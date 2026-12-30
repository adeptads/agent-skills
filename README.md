<p align="center">
  <img src="assets/banner.svg" alt="Your AI team for Google Ads. Build a campaign or expand one you already run." width="100%">
</p>

<h1 align="center">AdeptAds · Your AI team for Google Ads</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-plugin-ed311f" alt="Claude Code plugin">
  <img src="https://img.shields.io/badge/Codex-plugin-ed311f" alt="Codex plugin">
  <img src="https://img.shields.io/badge/Any_agent-skill-ed311f" alt="Skill for any agent">
  <img src="https://img.shields.io/badge/MCP-hosted-ed311f" alt="Hosted MCP server">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2f7d4f" alt="MIT license"></a>
</p>

<p align="center">
  <strong>Create and expand Google Ads campaigns from Claude, Codex or Cursor.</strong>
</p>

<p align="center">
  Share your website, goal and budget, or describe a new service. The plugin runs AdeptAds’ proprietary multi-agent workflows. Specialists research your offer, group keywords by intent, write ads and build the campaign or expansion in your chosen Google Ads account.
</p>

In a [recorded Search test](https://www.adeptads.ai/guides/google-ads-campaign-walkthrough?utm_source=github&utm_medium=referral&utm_campaign=agent_skills), one brief became **5 ad groups and 15 ads in about 8 minutes**. We estimate 3–5 hours by hand, before final review.

<p align="center">
  <img src="assets/how-it-works.svg" alt="One test brief, 5 ad groups, 15 Search ads in about 8 minutes." width="100%">
</p>

For a campaign with 5–7 ad groups, that means 15–21 Search ads. The team chooses keywords for each group, writes 3 ads per group and aims for 15 headlines and 4 descriptions per ad. It prepares relevant sitelinks and callouts too.

## Two ways to put the team to work

| What you ask for | What the specialists do | Try the example |
| --- | --- | --- |
| Create a Search campaign for a florist | Separate wedding inquiries from same-day bouquet orders. Write an ad for each intent and direct each customer to the right page. | [Edit the florist plan](https://www.adeptads.ai/google-ads-campaign-generator?utm_source=github&utm_medium=referral&utm_campaign=agent_skills#florist) |
| Expand a bike shop campaign to sell brake pads | Keep repair ads focused on appointments. Add a group for parts purchases with its own keywords, ads and shop page. | [Compare both ad groups](https://www.adeptads.ai/google-ads-campaign-generator?utm_source=github&utm_medium=referral&utm_campaign=agent_skills#bike-shop) |

Both examples are editable without account access. In a [recorded Claude test](https://www.adeptads.ai/guides/claude-google-ads?utm_source=github&utm_medium=referral&utm_campaign=agent_skills), AdeptAds built 5 ad groups, 19 keywords and 15 ads from a software company's brief.

**Expanding an existing campaign?** In two [keyword updates](https://www.adeptads.ai/guides/expand-google-ads-campaign?utm_source=github&utm_medium=referral&utm_campaign=agent_skills), adding 3 keywords took 48 seconds and adding 1 took 62 seconds. We estimate 15–30 minutes per update by hand. These timings exclude approvals and final review and cover keywords only.

**After launch**, set up [Autopilot](https://www.adeptads.ai/docs/ai-autopilot?utm_source=github&utm_medium=referral&utm_campaign=agent_skills) in the AdeptAds dashboard on a paid plan. It monitors results and recommends improvements. Budget changes and expansion still need your approval.

> [!IMPORTANT]
> New campaigns arrive paused. You decide when they go live. Adding ads or keywords to a running campaign can affect delivery immediately.

## Install

### Claude Code

```sh
claude plugin marketplace add adeptads/agent-skills
claude plugin install adeptads-google-ads@adeptads
```

Start a new session and use `/mcp` to complete AdeptAds OAuth sign-in.

### Codex

```sh
codex plugin marketplace add adeptads/agent-skills
codex plugin add adeptads-google-ads@adeptads
```

Start a new session and complete AdeptAds OAuth sign-in when prompted.

### Cursor

The Cursor plugin is in [plugins/cursor/adeptads-google-ads](plugins/cursor/adeptads-google-ads). You can use Cursor’s **Import from Disk** with this folder.

Install the plugin in Cursor. Sign in to AdeptAds when prompted, connect Google Ads, and choose the account you want to use.

### Any other agent

```sh
npx skills add adeptads/agent-skills --skill adeptads-google-ads
```

This installs instructions only. Add the AdeptAds remote MCP connection under the server name `adeptads`, for example in Claude Code:

```sh
claude mcp add --transport http adeptads https://api.adeptads.ai/mcp
```

Not sure where to start? Try: “Use AdeptAds to list my Google Ads accounts.”

[Build a Search campaign with Claude](https://www.adeptads.ai/guides/claude-google-ads?utm_source=github&utm_medium=referral&utm_campaign=claude_guide_en_readme). Copy the account check and sample brief, then see what to review before you turn on the ads.

## What your agent can do

| Build | Grow | Control |
| --- | --- | --- |
| A complete Search, Demand Gen or Performance Max campaign from your website and a short brief. | New ad groups and keywords for Search, asset groups and search themes for Performance Max, and locations for both. | Start, pause, change budget or bidding, and read results in conversation. |

## Good to know

<details open>
<summary><b>Can the agent spend money without asking?</b></summary>

It can't start a campaign, raise a budget or change bidding without your OK. New ad groups and keywords on a running campaign go live at once; the agent asks first when the idea was its own. New locations wait for your approval in the AdeptAds dashboard.
</details>

<details>
<summary><b>Will I know what it did?</b></summary>

Yes. The agent ends with a list of every change. AdeptAds also emails the account owner about agent-triggered starts, bidding strategy changes, removed limits, large spend-related increases, and changes it could not verify. Alerts do not replace your approval.
</details>

<details>
<summary><b>What does it cost?</b></summary>

Installation is free. Running workflows needs an AdeptAds account, connected Google Ads access, and credits from your trial or paid plan. Expansion uses optimization credits. Google bills ad spend separately.
</details>

<details>
<summary><b>What can't it do?</b></summary>

Autopilot setup, keyword-level bids, negatives, new images for existing ads, and network or location settings. Use the AdeptAds dashboard or Google Ads for those.
</details>

<details>
<summary><b>Does it keep me posted while a campaign builds?</b></summary>

While the conversation is open, yes: the agent checks progress and reports each step. It does not send updates into a closed conversation. A queued task is not a finished campaign, so ask the agent to check again.
</details>

## Maintaining this repo

| Package | Location | Contents |
| --- | --- | --- |
| Standalone skill | `skills/adeptads-google-ads/` | Instructions and tool reference; connect MCP separately |
| Codex plugin | `plugins/codex/adeptads-google-ads/` | The skill and a hosted MCP connection |
| Claude plugin | `plugins/claude/adeptads-google-ads/` | The skill and a hosted MCP connection |
| Cursor plugin | `plugins/cursor/adeptads-google-ads/` | The skill and a hosted MCP connection |

The MCP server and campaign workflows run in the AdeptAds backend. This repository contains client packages, not the server implementation or credentials.

Maintain the skill in `skills/`, metadata in `package.json`, and plugin READMEs in `templates/`. Verify PPC advice against its sources when changing it. Generate the plugin bundles and ZIP archives with:

```sh
python3 scripts/build.py
python3 scripts/validate.py
```

Generated skill copies must not be edited independently. The builder writes ZIPs and their SHA-256 inventory to `dist/` without uploading, submitting, or deploying anything.

For the [OpenAI plugin directory](https://developers.openai.com/plugins/deploy/submission), upload `adeptads-google-ads-openai-<version>.zip`. It includes the OAuth configuration, the eight test cases and release notes from `templates/openai-review.json`. Keep reviewer credentials in the OpenAI dashboard. The portable Codex ZIP keeps standard MCP discovery and omits the review metadata.

Bump the version for every published change so installed clients receive the update. The builder removes its own older versioned ZIPs before rebuilding.

## License

[MIT](LICENSE) covers the skills, plugin configuration, scripts and documentation in this repository. The hosted AdeptAds service and backend workflows are outside this repository and remain subject to their own terms and billing.

[Privacy](https://www.adeptads.ai/privacy-policy)
