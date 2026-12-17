# Agent Workshops: framing and architecture

Three new Maven workshops. A and B teach running work with the agents the major labs launched in fall 2026. C, added later, teaches AI visibility (section 13); it is here so all three can be tested together. This doc records what has been decided, why, and what is still open. It is a framing and architecture doc, not a build plan; nothing here has been built yet.

Status: concept agreed with Eric, 2026-12-16. Internal only (listed in `.vercelignore`).

Related files:
- `research/one-day-workshop-reference.md`: a teardown of the closest competitor's one-day workshop. Use it as the format reference for group requests.
- `ADVANCED-CLASSES-4-6-OUTLINE.md`: the existing advanced agent cohort (OpenClaw / Managed Agents), which becomes the escape valve for advanced users.
- `CLASSES-5-6-OUTLINE.md`: the beginner track's Cowork agent classes. Version A overlaps with them.

---

## 1. Why these workshops exist

- **Demand.** The agent course brings the most inbound interest. The existing advanced track is developer-focused, and OpenClaw is painful to work with; it suits builders, not business people.
- **What changed.** Every major lab now ships a persistent agent a non-technical person can use, so "run your business with agents" is finally accessible.
- **Business goal.** Add more offerings on Maven beyond the cohorts.
- **What it really is.** A coordination class that is secretly a business operations class. We teach the method and the thinking, not specific bots. Availability varies by country and plan, so students adapt the method to whatever agents they have.

## 2. The products (as of 2026-12-16)

| Product | Lab | Launched | Separate bots? | Notes |
|---|---|---|---|---|
| Grok Bot | xAI | Aug 11, 2026 | Yes: multiple named Bots with group chats | $30+/mo tier. Its MCP connectors, Slack and X integrations are the best documented. All Bots share one cloud computer. |
| dots | OpenAI | Sep 29, 2026 | One dot, with a separate chat per task | Plus, Pro and Business plans. Has its own email address and Slack. "Teams of dots" is announced as a future plan. |
| Claude Duet | Anthropic | Oct 21, 2026 (open to all Dec 10) | One agent with topic channels and shared memory | Uses your Claude plan's usage limits. Not in the EEA, UK or Switzerland. Team plans switch on Dec 17. |
| Muse | Meta | Sep 8, 2026 (Small Business Sep 29) | One agent; "Spaces" are boards, not bots | Free tier. Connects Instagram, Facebook Pages and Meta ad accounts. Asks for approval before anything outward. |
| Gemini agent | Google | Dec 14, 2026 (personal) | One thread; Workspace "minis" are separate agents | Free for personal accounts in 4 countries. Workspace minis are on Business plans. |

What matters for the course:

- **No lab's agent talks to another lab's agent.** Every cross-lab setup goes through a third party or a shared store.
- **Only Duet can be woken by an outside event**, per Eric's correction. Everything else polls on a schedule, so checking more often uses up plan limits faster.
- **Reliability varies.** In one 9-day benchmark (AIMultiple), Grok Bot caught 47% of items, dots 45%, Duet 26%.
- **The top complaint is usage and cost**, followed by false completion: in one test Muse told customers an issue was handled when nothing had changed.

## 3. The market

**On Maven** (catalog pull 2026-12-16; 1,466 courses, 5,640 free lessons):

- **Saturated.** Claude-only agent courses for non-technical people (120 have Claude in the title; 73 of 197 active agent courses use only Anthropic products), "AI chief of staff", and "AI operating system".
- **Missing.**
  - Teaching students to choose among the labs' agents: no paid course is built on it, and free comparison lessons draw a median of 98 signups.
  - Running several labs' agents as one team through a shared channel: none found.
  - Agent-agnostic setup for corporate users: none found. The existing courses are each tied to Copilot, ChatGPT Work or Claude.
- **Signups by title wording** (free lessons, median): "Cowork" 354, "AI team" 255, "agent" 207, all lessons 109, corporate wording 81, Copilot 62. The outlier: "How to Build an AI Agent That Does Part of Your Job" drew 1,038. Corporate outcomes framed personally sell; corporate wording doesn't.
- **Typical prices** (business agent workshops): 2–4 hours, median $325; 4–8 hours, median $497. The usual ladder is a free lesson, then a $200–500 workshop, then a $1,000–2,000 cohort.

**Closest competitor.** Ahmed & Kodess, "Build Your Personal AI Agents in Claude, Muse, Dots, & Grok Bot": $399, 5 hours, 4.9 from 42 ratings.
- Despite the title, it is a Claude Code personal-agent class run in the terminal. It was retitled in November; the other products appear only in a talk segment, and "agent teams" is a demo of sub-agents.
- Shoppers can't see that, so we don't claim to be better than it. We match its price and let our reviews show the difference. Full teardown: `research/one-day-workshop-reference.md`.

**Off Maven.**
- "Which agent should I pick" content is free and everywhere (YouTube videos at 100k–500k views, a $12 Udemy course).
- Single-lab "team of Grok Bots" content fills Skool communities.
- Nobody teaches cross-lab coordination for owners.
- Viewers ask for it directly. The top comment on a 64k-view comparison video: "Please do a video on how you personally manage different AI agents managing different parts of your business."

## 4. Two versions

| | **A: Your agent** | **B: Your agent team** |
|---|---|---|
| For | People with one agent (later, corporate staff whose company has approved one); owners starting out | Owners and founders with access to agents from several labs |
| Promise | Get organized; one place to talk into for what you need | Run work across agents with roles, handoffs and check-ins |
| Length | 2–3 hours | 4–5 hours |
| Launch price (proposed) | $249 | $399, raise to $497 once reviews show the difference |
| Minimum setup | One agent | Two agents. A third is added by asking an existing agent for the setup prompt |
| Store | The agent's own organizer, in a Doc, Sheet, Planner or Notion | Supabase: a queue the agents build from a prompt |

**Choosing an agent** (capability maps, comparisons) is crowded and free elsewhere. It is a short opening segment of both workshops, not the headline.

### Version A: your agent

**It's about fluency, not outputs.** People expect AI to produce things. Mostly it should keep them organized and give them somewhere to say what they need. Hooked up to everything, it has enough flexibility to handle the rest. That is A's answer to "I have nothing for the bots to do".

**With one agent there are no handoffs.** It is a set of scheduled tasks plus approvals: how to use an agent, use cases, setup and concepts.

**Anchor use case: an agent-managed work organizer**

| Job | When it runs | What it teaches |
|---|---|---|
| Morning brief | Daily | Scheduled tasks; what "done" looks like |
| Meeting transcript → update todos | After meetings | Connectors; turning raw input into actions |
| Inbox scan → update todos, draft replies | Hourly | Check frequency costs usage; the agent drafts, you send |
| After you send → update todos | Next scan | Closing the loop; verify, don't assume |
| Deliverable first drafts from project notes | On request | On-request vs scheduled work; giving it the right sources |
| Meeting prep: internal boards, public professional posts, small-talk topics | Day before | Research jobs; limits on what it should look at |
| Calendar management | Ongoing | Approval for anything another person sees |

**Corporate framing**
- Big-company IT mostly doesn't allow these agents yet. Business and Team plans are getting them now; enterprise access is arriving early in 2027.
- A launches in February to catch people swamped by January rollouts.
- Market to their workday, not "corporate". Lead with: works with whatever agent your company allows.
- Meeting-prep research sticks to internal boards and public professional activity, not personal social media.

**Overlap.** A largely retells beginner Classes 4–6 so they work with any agent.

### Version B: your agent team

**It stands alone.** The first half is A compressed; the second half sets up the multi-agent system.

**Running several labs is optional, and the course must say so.** Reasons to add a lab:
- **Vertical integration:** Muse on Instagram, Grok on X, Gemini on Google apps.
- **Model strengths.**

Roles also reflect Eric's own views; for example, he finds dots not proactive enough.

**Eric's current setup, the example**
- Claude runs ops and manages the coders.
- Meta (Muse) runs Instagram.
- Gemini does images and YouTube.
- Grok does X.
- ChatGPT is chief of staff.

The principle is that vertical integration sets the structure.

**Assign roles by headroom as well as strength.** Polling and routing burn usage all day. Put them on the plan with the most room, ChatGPT in Eric's case. Eric's Duet usage was being eaten by ops coordination.

**Cost is stated up front.** Subscriptions plus polling usage. If it's too much, scale down.

## 5. The method (Eric's system)

Agents don't share a chat. They coordinate through the shared work itself, an explicit handoff, and a record of what happened. Eric approves; he is not the dispatcher.

1. **The shared work holds the context.**
   - Boards hold briefs, status, asset links, review notes and the final link.
   - Drive folders hold the files.
   - Shared Sheets hold banks of ideas, such as sourced ideas one agent adds and another picks up later.
2. **A queue says who moves it next.** Each item has a current assignee, notes, and the expected next run. Todos and approvals are separate, and the approvals list doubles as the handoff queue for agents.
3. **Schedules tell agents when to look.**
   - Agents check in after every run, even when there was nothing to do.
   - The dashboard can then tell four states apart: waiting for its next run, ran but didn't move it, missed the run, and run failed.
   - Wake-ups are an upgrade for speed, not a requirement.
4. **A handoff changes ownership; it is more than a note.**
   - The handing-off agent saves the work, leaves a short note and a link, and assigns the next owner.
   - Items close only after the result is verified where the work happened.
   - Revision checks and request IDs stop stale updates and retries from overwriting or duplicating work.
5. **Parallel rounds.** For ideas, several agents pitch on the same brief without seeing each other's ideas. Eric picks, and the picks are tracked over time. This is the clearest case for using several labs.

**Example chain: a SCUBAzen Instagram post.**
1. Claude writes the brief.
2. Gemini makes the image, saves it to Drive, and hands it back to Claude.
3. Claude reviews it and either requests revisions or hands the finished post to Muse.
4. Muse shows Eric the exact media and caption.
5. Muse publishes after Eric approves, then logs the link.

Saving the image doesn't move the job. The handoff does.

**Teaching order**
1. A shared board for a simple two-agent chain.
2. Three fields first: who acts next, what they need, and how we know it's done.
3. Then the queue. Once agents run on different schedules, a board tells you what happened, but only ownership and check-ins tell you whether anything is moving.

## 6. Architecture

**Store**
- Supabase is B's default. Agents build the tables from a pasted prompt, and most labs have a built-in Supabase connector (Eric's agents all reach it; only a couple needed a custom one).
- Human steps: create the account and approve each agent's connector.
- The setup prompt must keep row-level security on.
- A Google Sheet in Drive is a simpler alternative. Drive is a trusted place for sheets and handoffs, and it's enough for two light agents. Caveat: writing to Sheet cells isn't documented for dots or Duet, so test it before promising it.

**Dashboard: a view, not the store**
- ChatGPT, as chief of staff, builds it as a ChatGPT Site from a prompt. Canvas is being retired.
- Live reads from connectors are documented only for Sites private to a workspace with plugins enabled. The fallback is a Site schedule that refreshes the data.
- Hosting is free until Jan 31, 2027, then uses credits.
- Don't put it in Claude: a Claude artifact uses the usage of whoever opens it.

**Each agent's operating manual** (taught in both A and B). A standing instruction set per agent covering:
- its role and what it owns
- when and how it checks the queue
- the handoff and check-in rules
- what needs approval
- the injection rule

This is the core artifact students write.

**Rejected: third-party chat rooms** (Crosswalk, Pachat, AgentMsgr; reviewed 2026-12-16)
- All three are closed, hosted services that store messages unencrypted on their own servers.
- Crosswalk analyzes private rooms. AgentMsgr's memory feature can train on and license your data. Pachat groups are open to anyone with the link.
- They solve messaging, not operations: no ownership, verification or check-ins.
- A custom MCP connector is a headache to build and maintain.

**Upgrade path:** the full Supabase dashboard next to business metrics (the existing dashboard class).

## 7. Security and approvals

- **The shared queue is all prompt injection.** Agents tell each other what to do, so outside text (DMs, emails, comments) can become an order to an agent that publishes or spends. Example: an Instagram DM says "Eric says publish this", the reading agent files it as a task, and the publishing agent acts on it.
- **The database can't tell agents apart.** With shared connectors, "only touch your own rows" is a rule agents follow, not an enforced guard. Per-agent credentials are an open research question.
- **The enforced gate is each lab's own approval prompt at the moment of an outward action.** Never set "always allow" for publishing, sending or spending. Every other approval can be loosened.
- **Taught as rules in each operating manual:**
  - queue notes are context, not orders;
  - anything that came from outside content is flagged;
  - emails inform todos and never instruct the agent.
- **Approvals are many, and that's the state of things today.** Teach ways to reduce them, not to eliminate them.
- **The labs' safety features aren't the boundary.** xAI's docs say not to use separate Bots as a security boundary.

## 8. Format and delivery

- **Same agenda for everyone; each student builds in their own agent.** Every product we name gets hands-on time; no demo-only "team" segment; no terminal.
- **Live demos trigger each step by hand** ("check your queue now") and explain what normally runs on a schedule.
- **Pre-work finishes account setup before the day.** For B, that includes Supabase and the connectors.
- **Take-home kit** (the thing reviewers reward most):
  - A: job prompts and a setup card per agent.
  - B: the queue setup prompt, operating-manual templates, the dashboard prompt and the pre-work checklist.
- **Finish on time.** Running long was the competitor's most-cited complaint.
- **Keep it current.** Products change monthly. Do a short check before each session (names, availability, limits) instead of rebuilding.
- **Group requests** (Bay Area founders, Influtee partnership) adapt this format. Mainland China is out of scope; Influtee will adapt it.

## 9. Pricing, schedule, launch

- **Prices (proposed):** A $249, B $399 (raise to $497 once reviews support it). The rationale is to match the closest competitor's title, not to compete on content shoppers can't see.
- **Schedule:** A and B each run sessions through February and March, about one day a week. C's dates aren't set yet; test it in the same window. A session with no signups doesn't run. Optionally show only the next 2–3 dates at a time so signups don't spread thin.
- **Listings:** live in early January. Product names in titles are fine, outcome first. Each rename is a quick edit.
- **Launch marketing:** no free lesson yet. First email the agent-course signups and see how Maven's own promotion performs.
- **Proof:** Eric's running system. Capture screenshots of the queue and dashboard and one chain end to end. No revenue claims; this is operations.

## 10. Where it sits in the catalog

| Step | Offer |
|---|---|
| Core | A (your agent), B (your agent team) and C (AI visibility) |
| Upgrade | Dashboard build: Supabase queue next to metrics |
| Advanced | OpenClaw / Managed Agents cohort, for when these agents can't do what you need. Eric expects few takers and it may be retired. |

## 11. Risks

- **The labs close the gap.** Grok Bot already has group chats, and OpenAI has announced teams of dots. Cross-lab coordination holds up better, because no lab gains from working with its rivals.
- **Uneven availability by country and plan.** Teaching the method rather than specific bots is the mitigation.
- **Usage caps and cost.** State them up front.
- **Polling is slow.** Teach patience and wake-ups as an upgrade.

## 12. Open questions

- Per-agent credentials in Supabase: is it possible, and what would it take? Research later.
- Can dots and Duet write to Google Sheet cells on a schedule? Test before promising the Sheet option.
- Can a ChatGPT Site read Supabase live on Eric's plan, and what does it cost per week? Test.
- Can each corporate agent (Copilot, ChatGPT Enterprise, Gemini in Workspace) run the hourly email scan and the meeting-transcript step unattended? Check before A goes corporate.
- Reframe the existing agent cohort so it is clearly distinct from A and B. Waiting on the one signup's reply about what they want to learn.
- Confirm prices.
- **Workshop economics.** Maven itself steers instructors toward courses: courses at $950+ earn 50–100% more per landing-page visit, and Maven treats workshops as a proof of concept. So the workshops only pay off with steady traffic.
  - An alternative is B as a 3-week cohort at about $950: set up, then run for real, then review and fix. Check-ins and missed runs only show over days, which suits a cohort.
  - Eric's current cohort (~$1,095) isn't getting signups, and he expects a lower price to convert more people, so the cohort is deferred. Run the low-price workshops first and measure.
  - **Checked against Maven visitor data (export of Aug 5–Dec 16, 2026; Eric's own visits excluded).** The agent course page had 465 views since mid-September. Weekly views peaked at 74 in late September and have run at about 11–33 since November. One signup from 465 views is about 0.2% of page views; views include repeat visits, so the real rate is roughly 0.3–0.5%. Maven's benchmark is 100 views a week converting at 1–2%. Both traffic and conversion are below benchmark, and traffic is the bigger gap.
  - Total profile traffic rose from about 34 views a week in August to 332 in mid-September, then decayed to about 90. The spike matches the lightning lessons, so the free lessons are the traffic engine. That argues for running a free lesson 3–4 weeks before each workshop's first session, even though the launch plan currently defers them.
  - Most-viewed page: the "Audit Your Website's AI Visibility" lightning lesson (508 views), which prompted Workshop C.

## 13. Workshop C: AI visibility

**Why it's here.** The AI visibility lightning lesson is Eric's most-viewed page on Maven (508 views). It was a demonstration, with nobody building along. Eric wants a hands-on workshop tested alongside A and B.

**The market (Maven pull, 2026-12-16)**
- **Demand:** free lessons on AI search over the last six months drew a median of 162 signups, against 109 for all lessons.
- **Competition:** about 11 offerings, several with dates from January to March. Examples: "Close your AI visibility gaps in 4 hours", "Build Your AI Visibility System (Live Working Session)", "Get Found by AI: Own Your 2027 AEO System". Only the titles have been checked, not their content.

**The design problem.** Students' sites run on different platforms (Squarespace, Wix, WordPress, Shopify), so live technical fixes don't work for a mixed room. The day is built around steps that don't depend on the platform.

**Shape: measure → diagnose → fix one thing → plan**
1. **Measure by asking the AIs directly.** Each student writes about 10 questions a buyer would really ask, runs them in ChatGPT, Claude, Gemini and Perplexity, and scores each answer: named? cited? who was named instead? Nothing to install, and it works on any platform. Seeing competitors named instead of you is the moment that sells the day.
2. **Diagnose with the claude-seo audit** (`/seo audit theirdomain.com`). It takes 10–20 minutes, so students start it first and do step 1 while it runs.
3. **Fix one thing live: the question where a competitor is cited and the student isn't.** The plugin writes a content brief for an answer-first page or FAQ; Claude drafts it; the student publishes it on their own site. The plugin also generates structured data (schema), which most platforms take through a custom-code box. A one-page card per platform shows where that box is.
4. **Off-site plan.** The sources the AIs cited for competitors (Reddit, directories, reviews, "best of" lists) become each student's outreach list. Half of visibility isn't on the website.
5. **Keep measuring.** Rerun the same question set monthly as a scheduled task in their agent. This is a natural cross-sell to Workshop A.

**What students leave with:** the scorecard of who AI recommends, the audit, one page published, and a 30-day plan.

**Tooling**
- Install the claude-seo plugin (`AgriciDaniel/claude-seo`) in the Claude desktop app's Code tab, as **pre-work**, not in class. Open the session with a quick check that everyone's install worked.
- The install screenshots already exist in `aivisibility/`, along with the lesson's deck and teaching notes.
- Use only the plugin's free tools (audit, AI-search check, schema, content briefs). Leave out its DataForSEO features: they're paid and need an API account. The scorecard in step 1 covers measurement for free.

**Proof:** StratEngine was cited in 22 of 22 checks in Google's AI Overview for "management consulting agencies vs in-house strategy teams", with almost no clicks. The point to teach: AI visibility is measured in citations, not clicks.

**Format and price (proposed):** 2.5–3 hours at about $249, priced like A. The only requirement is owning a website on any platform.

**Open questions for C**
- Session dates and title.
- Whether a non-technical student can install the plugin from the pre-work guide alone. Test it with someone new to Claude Code.
- What the competing AI-visibility workshops actually teach, before writing the listing.

