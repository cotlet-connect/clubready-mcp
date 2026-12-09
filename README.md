# ClubReady API integration and MCP server: connect ClubReady to ChatGPT, Claude and any AI agent

ClubReady API integration and MCP server, unofficial, by Cotlet. Your AI works in your own signed-in ClubReady account: prospects, members, class bookings, past dues and reports, on the same screens your login opens. No developer and no ClubReady API key needed. Cotlet is independent and is not affiliated with ClubReady.

**Does ClubReady have an API or an MCP server?** ClubReady has an Add Lead API that a club turns on to add prospects from its website or forms. Its wider APIs and data notifications are for partners that a club authorizes through the ClubReady Partner Portal. ClubReady has no MCP server, no ChatGPT or Claude app and no app of its own in the Zapier directory (checked 20 Nov 2026).

## What studio owners ask their AI to do in ClubReady

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Follow up new leads | "List yesterday's new prospects who have not booked a trial and draft a text for each. Send nothing yet." | Every morning, as a Cotlet automation |
| Past dues | "Build this week's past-due list with amount and days overdue, and draft a reminder for each member." | Every Monday |
| Class bookings | "Who is booked and who is on the waitlist for Saturday 9:00? How many spots are left?" | Before each class day |
| Members going quiet | "Which members have not checked in for 14 days? Sort them by membership type." | Weekly |
| Upcoming milestones | "Which members reach their 50th or 100th class in the next 7 days? Tell the front desk." | Every morning |
| Leads from ads and forms | "Add the leads in this spreadsheet as prospects, with their source and a note." | When a new file arrives |
| Exports | "Download this week's check-in export and the member list as spreadsheets." | Weekly |
| Instructor pay | "Count classes and attendees per instructor for this pay period and total the commission and payroll report." | Every pay period |
| Credits and packs | "Which members on a 10-class pack have one class left?" | Weekly |
| ClassPass and Wellhub bookings | "List this week's ClassPass and Wellhub bookings and check that each one is in ClubReady." | Daily |
| Leads from GoHighLevel or HubSpot | "Add this GoHighLevel lead to ClubReady as a prospect, with its source." | Each new lead, through your own endpoint |
| Freezes and cancellations | "List this month's freezes and cancellation requests with member and date." | Weekly |
| Late cancels | "Who late-cancelled this week? List member, class and time." | Weekly |
| Session credits from a spreadsheet | "Add the session credits in this spreadsheet to each member. Show me before you save." | When a file arrives |
| Birthdays | "Which members have a birthday this week? Draft a short note for each." | Weekly |
| Unlimited plans with no credits | "Find members on unlimited plans whose account shows no credits." | Weekly |
| Review requests | "List today's class attendees and draft a review request for each. Send nothing yet." | Every evening |

Your AI asks you before it sends, books or changes anything. Billing, agreements and payments stay in your hands: Cotlet refuses payments.

## Your own ClubReady API, built with Cotlet

ClubReady gives a club owner no self-serve API beyond Add Lead. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, Looker Studio, Power BI, GoHighLevel, HubSpot, n8n, Make or your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `past-due-members` | name, phone, amount owed, days overdue |
| `new-prospects` | prospects since a date, with source and trial status |
| `class-roster` | booked and waitlisted members for a class and date |
| `checkins` | check-ins between two dates |
| `inactive-members` | members with no check-in for N days |
| `class-milestones` | members who reach a class count, for example 100, in the coming days |
| `packs-running-low` | members with one or two classes left |
| `late-cancels` | late cancellations between two dates, with member and class |
| `freezes-and-cancellations` | freezes and cancellation requests in a period |
| `birthdays` | members with a birthday in the coming days |
| `add-prospect` | adds a prospect with name, phone, email, source and note (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/past-due-members \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=clubready

## Connect in 2 minutes

Sign up at https://cotlet.dev, sign in to ClubReady once in your Cloud Browser, then add Cotlet to your AI.

### Claude

Settings → Connectors → Add custom connector, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev.

### ChatGPT

Open Plugins in ChatGPT, choose Create as a plugin, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev. No API key needed.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its ClubReady tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"clubready":{"command":"uvx","args":["clubready-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t clubready-mcp .
docker run -i --rm -e COTLET_API_KEY clubready-mcp
```

Tools: `clubready_guide`, `clubready_status`, `clubready_open`, `clubready_read`, `clubready_click`, `clubready_type`, `clubready_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install clubready-mcp        # or run it once: uvx clubready-mcp connect
clubready-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 clubready_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 clubready_agent.py status    # is ClubReady ready in your Cotlet.dev account
python3 clubready_agent.py guide     # ClubReady screens and sign-in link
python3 clubready_agent.py read      # open ClubReady, read the page, close the browser
python3 clubready_agent.py tools     # list Cotlet.dev tools
python3 clubready_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in ClubReady

These are real jobs ClubReady users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in ClubReady account.

### Leads and prospects

#### How do I send Facebook lead ads into ClubReady automatically, without copying leads by hand?

Yes. ClubReady's help centre describes Facebook lead ads through a connector, plus an Add Lead API. With Cotlet, an automation checks Facebook for new leads every 15 minutes and adds each as a prospect in ClubReady. Nothing is added until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Read this week's new Facebook lead ads and add each person to ClubReady as a prospect with their source and a note."

As an API endpoint: Yes. Save the prospect step as an endpoint in Cotlet and call it from n8n, Make or Zapier whenever a new Facebook lead arrives.

#### How do I connect ClubReady to GoHighLevel so new leads and member status (active, frozen, past due) sync both ways?

Yes. ClubReady's Add Lead API only adds or updates prospects. With Cotlet, an automation in the cloud checks ClubReady every 15 minutes, updates GoHighLevel with new prospects and member status, and adds new GoHighLevel leads back as prospects. Nothing is changed until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Add this week's new ClubReady prospects to GoHighLevel and update each contact's status to active, frozen or past due."

As an API endpoint: Yes. Save each direction as an endpoint in Cotlet and call it from n8n or Make: new prospects out of ClubReady, new GoHighLevel leads into ClubReady.

#### How do I connect ClubReady to HubSpot so new prospects and deals update on their own?

Yes. ClubReady has no HubSpot app that we found, and its Add Lead API only adds or updates prospects. With Cotlet, an automation checks ClubReady for new prospects every 15 minutes and creates or updates the contacts and deals in HubSpot. Nothing is created until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Take yesterday's new ClubReady prospects and create or update a HubSpot contact and deal for each, with their source."

As an API endpoint: Yes. Save the prospect read as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to update HubSpot.

#### Can ChatGPT write and send follow-up texts to ClubReady leads who did not book a trial?

Yes. With Cotlet, ChatGPT or Claude lists the prospects in your ClubReady account who have not booked a trial, drafts a short text for each and skips anyone who already booked. Cotlet does not send texts itself. Nothing is sent until you say yes.

Ask your agent: "List yesterday's new ClubReady prospects who have not booked a trial and draft a short text for each. Send nothing yet."

As an API endpoint: Yes. Save the prospect list as an endpoint in Cotlet and call it each morning from n8n, Make or Zapier to send the texts through your own phone line.

### Members and retention

#### Can ChatGPT or Claude read my ClubReady reports and tell me which members are about to cancel?

Yes. ClubReady has a Member Attrition report. With Cotlet, your agent reads it and the attendance of each member in your signed-in account and lists those who stopped coming or are on a freeze. An automation can refresh the list every week in the cloud. It shows who looks at risk, not who will cancel.

Ask your agent: "From the ClubReady attrition report and check-ins, list members who have not visited in 14 days and sort them by membership type."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to send it to your front desk.

#### Can AI tell me when a member reaches their 100th class in ClubReady?

Yes. With Cotlet, your agent reads attendance in your signed-in ClubReady account, finds members close to a class count such as 50 or 100 and lists them for the front desk, so nobody misses a milestone.

Ask your agent: "Which ClubReady members reach their 50th or 100th class in the next 7 days? Give me the list for the front desk."

As an API endpoint: Yes. Save the milestone list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to post it in Slack.

#### Can an AI agent build my weekly past-due list in ClubReady and text those members?

Partly. ClubReady's Manage Past Dues screen lists the members who owe. With Cotlet, an automation reads it every week, adds days overdue and drafts a reminder for each member. Cotlet does not send the texts itself and does not take payments. Nothing is saved until you say yes to the rule once.

Ask your agent: "Build this week's ClubReady past-due list with amount and days overdue, and draft a reminder text for each member."

As an API endpoint: Yes. Save the past-due list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to send the texts through your own phone line.

### Reports and exports

#### How do I export my full member list from ClubReady to Excel?

Yes. ClubReady reports such as Members by Package export to CSV, PDF or Excel for staff with report permission. With Cotlet, your agent opens the report in your signed-in account, downloads the file and tidies the columns for you.

Ask your agent: "Export my ClubReady Members by Package report to Excel and give me one sheet with name, email, phone and membership type."

As an API endpoint: Yes. Save the export as an endpoint in Cotlet and call it every month from n8n, Make or a script to get a fresh member file.

#### How do I run the ClubReady check-in export every week without opening the report each time?

Yes. ClubReady has a Check-In Export report. With Cotlet, your agent opens it in your signed-in account for the dates you name, downloads the file and returns the check-ins by member, time and location.

Ask your agent: "Run the ClubReady Check-In Export for last week and give me the file with member, time and location of each check-in."

As an API endpoint: Yes. Save the run as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier so the file arrives without opening the report.

#### How do I get ClubReady data into Google Sheets automatically every day?

Yes. ClubReady reports export to CSV, PDF or Excel, with no ready app that we found. With Cotlet, an automation reads a report in your signed-in account every day and fills your Google Sheet, which Looker Studio or Power BI can read. Nothing is added until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Read yesterday's ClubReady attendance report and add one row per class to my Google Sheet with date, class and number of members."

As an API endpoint: Yes. Save the report read as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to update the Google Sheet.

#### How do I export all my data from ClubReady before I cancel the site?

Partly. ClubReady has a Site Cancellation Data Exit File request, and Cotlet cannot produce or replace that file, because it comes only from ClubReady. With Cotlet, your agent downloads the reports your own login can export, such as members, agreements, check-ins and sales, and saves each as a file you keep.

Ask your agent: "Download every ClubReady report my login can export, members, agreements, check-ins and sales, and save each as a separate file."

### Payroll and money

#### How do I run the ClubReady commission and payroll report every pay period automatically?

Yes. ClubReady has a Commission and Payroll report and a Time Clock Payroll report. With Cotlet, your agent opens them in your signed-in account for the pay period, downloads the files and lists hours and commission per person.

Ask your agent: "Run the ClubReady Commission and Payroll report for the last pay period and list hours and commission for each staff member."

As an API endpoint: Yes. Save the report run as an endpoint in Cotlet and call it every pay period from n8n, Make or Zapier to get the figures as JSON.

#### How do I match the ClubReady remit report to my bank deposits without doing it by hand?

Yes. With Cotlet, your agent reads the ClubReady remit report in your signed-in account and your bank's deposit list, signed in in the same Cloud Browser, and lists which deposits match and which differ. An automation can run it every week in the cloud. It does not move money or book anything.

Ask your agent: "Compare last month's ClubReady remit report with my bank deposits and list every deposit that does not match, with the amounts."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet and call it monthly from n8n, Make or a script to get the differences.

#### How do I connect ClubReady to QuickBooks Online? ClubReady says it does not integrate with QuickBooks.

Yes. ClubReady's help centre lists accounting best practices but no QuickBooks connection. With Cotlet, an automation reads the sales and remit reports in ClubReady every day and enters the totals in QuickBooks Online, signed in in the same Cloud Browser. Nothing is entered until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Take last week's ClubReady sales totals and enter them as a summary entry in QuickBooks Online. Show me the figures before you enter anything."

As an API endpoint: Yes. Save the sales read as an endpoint in Cotlet and call it weekly from n8n, Make or Zapier to prepare the QuickBooks entry.

### Imports and front desk

#### How do I bulk upload session credits or new members into ClubReady from a spreadsheet?

Partly. ClubReady's help centre describes bulk uploads of session credits and lead types. With Cotlet, your agent also adds credits or members one by one in ClubReady from your spreadsheet. Agreements and billing stay in your hands, Cotlet does not set them. Nothing is created until you say yes. Then it adds the whole list itself.

Ask your agent: "Take the members in this spreadsheet and add their session credits in ClubReady. Show me the first five before you start."

#### Can an AI agent answer my studio phone and book trial classes in ClubReady?

Not on its own. Cotlet does not answer phones. A voice or chat agent you set up can ask a Cotlet endpoint for free session times in ClubReady before it offers one. Booking in ClubReady waits until you say yes.

Ask your agent: "List the free trial class times in ClubReady for this week so a front desk agent can offer them."

As an API endpoint: Yes. Save the free-times check as an endpoint in Cotlet and let your voice or chat agent call it before it offers a time.

## Questions from ClubReady owners

**Is there a ChatGPT integration for ClubReady?**

Not from ClubReady. With Cotlet, ChatGPT and Claude work in your own ClubReady account through your Cloud Browser, in their phone apps too.

**Can Claude connect to ClubReady through MCP?**

Yes, through this unofficial MCP server. ClubReady publishes no MCP server of its own.

**How do I get a ClubReady API key?**

ClubReady gives API access to partners a club authorizes, and the Add Lead API only adds prospects. If you want your own API without a partner, build it with Cotlet Custom API (see above).

**Can I connect ClubReady to Zapier?**

ClubReady's help center sets up Zapier through an API authorization form, and ClubReady has no app of its own in the Zapier directory. With Cotlet you can call your own ClubReady endpoint from Zapier, Make or n8n instead.

**How do I get ClubReady data into Google Sheets every day?**

Build a `checkins` or `past-due-members` endpoint once, then call it from Google Sheets or n8n on a schedule. Or ask your AI to download the report as a spreadsheet each week.

**How do I connect ClubReady to GoHighLevel or HubSpot?**

ClubReady has no built-in GoHighLevel integration, and GoHighLevel users ask for one on its idea board. With Cotlet you build two endpoints: `new-prospects` sends ClubReady prospects to GoHighLevel or HubSpot, and `add-prospect` adds their leads to ClubReady. Call them from GoHighLevel workflows, HubSpot, Zapier, Make or n8n.

**Can I build custom ClubReady reports or dashboards in Looker Studio or Power BI?**

Yes. ClubReady's built-in reports are fixed, so build your own report endpoints, such as `checkins`, `new-prospects` and `past-due-members`, then load them into Google Sheets, Looker Studio or Power BI on a schedule.

**How do I export all my data before I leave ClubReady?**

ClubReady's help center describes a data exit file you request when you cancel your site. Your AI can also download every report your login can export, such as the member list, agreements, check-ins and sales.

**Can AI follow up leads who did not book a trial?**

Yes. Your AI lists the new prospects without a trial, drafts a text for each, and sends nothing until you say yes.

**Can an AI agent build my past-due list and text those members?**

Yes. It builds the list from Manage Past Dues and drafts the messages. Sending waits for your OK, and payments stay with you.

**Does ClubReady work with QuickBooks?**

ClubReady's help center says it does not integrate with QuickBooks. Your AI can download the remit and sales reports you reconcile by hand.

**Is Cotlet affiliated with ClubReady?**

No. Cotlet is independent and not affiliated with ClubReady.

## Find it on

- [ClubReady MCP server on Cotlet.dev](https://cotlet.dev/integrations/clubready-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=clubready&utm_content=find)
- [ClubReady API with Cotlet](https://cotlet.dev/integrations/api/clubready?utm_source=github&utm_medium=readme&utm_campaign=clubready&utm_content=find)
- [Does ClubReady have an API or MCP server?](https://cotlet.dev/api-status/clubready?utm_source=github&utm_medium=readme&utm_campaign=clubready&utm_content=find)
- [PyPI package clubready-mcp](https://pypi.org/project/clubready-mcp/)
- [Odel](https://odel.app/modules/cotlet/clubready)

## More gym and studio apps on Cotlet

- [Pike13 MCP](https://github.com/cotlet-connect/pike13-mcp)
- [Club OS MCP](https://github.com/cotlet-connect/club-os-mcp)
- [Gymdesk MCP](https://github.com/cotlet-connect/gymdesk-mcp)
- [Exercise.com MCP](https://github.com/cotlet-connect/exercise-com-mcp)
- [Eversports Studio Manager MCP](https://github.com/cotlet-connect/eversports-studio-manager-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Zenoti MCP](https://github.com/cotlet-connect/zenoti-mcp)
- [PushPress MCP](https://github.com/cotlet-connect/pushpress-mcp)
- [Trainerize MCP](https://github.com/cotlet-connect/trainerize-mcp)
- [TrueCoach MCP](https://github.com/cotlet-connect/truecoach-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
