# Ovatu API integration and MCP server: connect Ovatu to ChatGPT, Claude and any AI agent

**Ovatu API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Ovatu account.** Ovatu has no official MCP server and no ChatGPT or Claude app; its API is switched on by Ovatu support on request (checked 28 Nov 2026). Cotlet.dev connects your own signed-in Ovatu account to any AI agent, so you ask in plain words and the AI helps you follow up no-shows, find clients to block after repeated no-shows, fill slots from the waitlist, add up staff sales for payday, list open gift vouchers and win back lapsed clients.

## What you can ask

> List this week's no-shows and late cancellations with the client, the service and whether a deposit was paid, and draft a message for each. Send nothing yet.

> Which clients had two or more no-shows or late cancellations in the last 6 months? List them with dates so I can block them from online booking.

> Show open waitlist requests that match slots freed up this week and draft a message to each person. I approve before anything is sent.

> For last month, list each employee's service sales, retail sales and tips from the sales report so I can work out commission, rent for renters included.

> Put last month's sales into a sheet with date, client, item, payment type and tax, ready to send to my accountant.

## What owners of salons, barber shops, spas and clinics who run their appointments in Ovatu Manager ask their AI to do in Ovatu

From owners of salons, barber shops, spas and clinics who run their appointments in Ovatu Manager' posts on Reddit, forums, review sites and the Ovatu help center (checked 28 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| No-shows and late cancellations to follow up | "List this week's no-shows and late cancellations with the client, the service and whether a deposit was paid, and draft a message for each. Send nothing yet." | Weekly |
| Clients to block after repeated no-shows | "Which clients had two or more no-shows or late cancellations in the last 6 months? List them with dates so I can block them from online booking." | When you ask |
| Fill cancelled slots from the waitlist | "Show open waitlist requests that match slots freed up this week and draft a message to each person. I approve before anything is sent." | Daily |
| Staff sales and commission for payday | "For last month, list each employee's service sales, retail sales and tips from the sales report so I can work out commission, rent for renters included." | Monthly |
| Month-end sales sheet for my accountant | "Put last month's sales into a sheet with date, client, item, payment type and tax, ready to send to my accountant." | Your own endpoint, called from a sheet or n8n |
| Unredeemed gift vouchers and passes | "List gift vouchers and passes sold in the last 12 months that still have a balance, with the buyer and the remaining value." | When you ask |
| Lapsed clients win-back message | "Find clients who had a treatment 3 to 6 months ago and have nothing booked, group them by their usual service and draft a short SMS for each group. Send after my OK." | Monthly |
| Tomorrow's unconfirmed bookings and SMS credits | "List tomorrow's appointments with no confirmation and tell me how many SMS credits I have left so I know if reminders will go out." | Daily |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Ovatu API

Ovatu has an API that Ovatu support switches on when you ask, according to a third party guide, and we found no public documentation; sales export to CSV or JSON from the Sales page (checked 28 Nov 2026). With Cotlet.dev you build your own Ovatu API: show your AI agent a job once in your signed-in Ovatu account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/ovatu

Endpoints you can build in a few minutes (none of them exists until you build it):

- `noshow-clients`: Clients with repeated no-shows or late cancellations and the dates
- `staff-sales-month`: Service sales, retail sales and tips per employee
- `gift-voucher-balances`: Gift vouchers and passes with a balance left
- `sales-month-export`: Date, client, item, payment type and tax of each sale
- `client-messages`: Send a message to a client after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/noshow-clients`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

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

This repo is a real MCP server. It speaks MCP over stdio, lists its Ovatu tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"ovatu":{"command":"uvx","args":["ovatu-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t ovatu-mcp .
docker run -i --rm -e COTLET_API_KEY ovatu-mcp
```

Tools: `ovatu_guide`, `ovatu_status`, `ovatu_open`, `ovatu_read`, `ovatu_click`, `ovatu_type`, `ovatu_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install ovatu-mcp        # or run it once: uvx ovatu-mcp connect
ovatu-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 ovatu_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 ovatu_agent.py status    # is Ovatu ready in your Cotlet.dev account
python3 ovatu_agent.py guide     # Ovatu screens and sign-in link
python3 ovatu_agent.py read      # open Ovatu, read the page, close the browser
python3 ovatu_agent.py tools     # list Cotlet.dev tools
python3 ovatu_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Ovatu

These are real jobs Ovatu users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Ovatu account.

### No-shows and cancellations

#### Can ChatGPT or Claude find this week's no-shows and late cancellations in Ovatu and draft a follow-up for each client?

Yes. Ovatu keeps a cancellation reason on each appointment and can take deposits online. With Cotlet, ChatGPT or Claude reads your signed-in Ovatu Manager account, lists the no-shows and late cancellations with client, service and deposit status, and drafts a message for each. Nothing is sent until you say yes.

Ask your agent: "List this week's no-shows and late cancellations in Ovatu with the client, the service and whether a deposit was paid, and draft a message for each. Send nothing yet."

As an API endpoint: Yes. Do the check once with your agent in Cotlet and save it as an endpoint, then call it every Monday from n8n, Make or Zapier to get the week's list.

#### Which Ovatu clients had two or more no-shows or late cancellations in the last 6 months, so I can block them from online booking?

Yes. With Cotlet, ChatGPT or Claude goes through the appointments in your signed-in Ovatu Manager account and lists every client with two or more no-shows or late cancellations, with the dates. You then decide who to block from online booking in each customer file.

Ask your agent: "Which Ovatu clients had two or more no-shows or late cancellations in the last 6 months? List them with dates so I can block them from online booking."

As an API endpoint: Yes. Save the repeat no-show list as an endpoint in Cotlet and call it from n8n, Make, Zapier or a script before you confirm a new booking.

#### Can ChatGPT or Claude fill cancelled slots in Ovatu from the waitlist and message the clients?

Yes. Ovatu's own waitlist alerts waitlisted customers when a slot opens. With Cotlet, an automation reads the Waitlist under Appointments in your signed-in account every morning in the cloud, matches requests to freed slots and messages each person. Nothing is sent until you say yes to the rule once. After that it runs on its own, with your computer off.

Ask your agent: "Show open Ovatu waitlist requests that match slots freed up this week and draft a message to each person. I approve before anything is sent."

As an API endpoint: Yes. Save the waitlist match as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier.

### Reminders and win-back

#### Can ChatGPT or Claude list tomorrow's unconfirmed bookings in Ovatu and tell me how many SMS credits I have left?

Yes. Ovatu sends reminders and confirmations on its own, and SMS reminders need an SMS pack. With Cotlet, ChatGPT or Claude reads tomorrow's appointments in your signed-in Ovatu Manager account, lists the ones with no confirmation and checks your SMS credits, so you know the reminders will go out.

Ask your agent: "List tomorrow's Ovatu appointments with no confirmation and tell me how many SMS credits I have left so I know if reminders will go out."

As an API endpoint: Yes. Save the daily check as an endpoint in Cotlet and call it every afternoon from n8n, Make or Zapier.

#### Can ChatGPT or Claude find my lapsed clients in Ovatu and draft a win-back SMS for each group?

Yes. Ovatu's Marketing section can send a campaign to a customer filter. With Cotlet, ChatGPT or Claude finds clients who had a treatment 3 to 6 months ago and have nothing booked, groups them by their usual service and drafts a short SMS for each group. Nothing is sent until you say yes.

Ask your agent: "Find Ovatu clients who had a treatment 3 to 6 months ago and have nothing booked, group them by usual service and draft a short SMS for each group."

As an API endpoint: Yes. Save the lapsed client list as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier.

### Sales, payroll and vouchers

#### Can ChatGPT or Claude list each employee's service sales, retail sales and tips from Ovatu for payday?

Yes. With Cotlet, ChatGPT or Claude opens the Sales report in your signed-in Ovatu Manager account for last month and lists each employee's service sales, retail sales and tips, renters included. You work out the commission from that table. Cotlet does not pay anyone.

Ask your agent: "For last month, list each Ovatu employee's service sales, retail sales and tips from the sales report so I can work out commission, rent for renters included."

As an API endpoint: Yes. Save the monthly staff table as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier to email it to you.

#### How do I get my Ovatu client list and last month's sales into a sheet for my accountant?

Yes. Ovatu exports sales as CSV or JSON from the Sales page and the customer list as CSV. With Cotlet, ChatGPT or Claude runs the export in your signed-in account, tidies it to date, client, item, payment type and tax, and puts it in a Google Sheet.

Ask your agent: "Put last month's Ovatu sales into a sheet with date, client, item, payment type and tax, ready to send to my accountant."

As an API endpoint: Yes. Do the export once with your agent in Cotlet and save it as an endpoint, then call it on the first of each month from n8n, Make or Zapier to fill the sheet.

#### Can ChatGPT or Claude list the gift vouchers and passes sold in Ovatu that still have a balance?

Yes. With Cotlet, ChatGPT or Claude opens the gift cards and passes under Sales in your signed-in Ovatu Manager account and lists those sold in the last 12 months that still have a balance, with the buyer and the remaining value.

Ask your agent: "List Ovatu gift vouchers and passes sold in the last 12 months that still have a balance, with the buyer and the remaining value."

As an API endpoint: Yes. Save the voucher balance list as an endpoint in Cotlet and call it each month from n8n, Make or Zapier to post it to Slack.

## Questions from Ovatu users

**Does Ovatu have an API?**

Ovatu has an API that Ovatu support switches on when you ask, according to a third party guide, and we found no public documentation; sales export to CSV or JSON from the Sales page (checked 28 Nov 2026). With Cotlet.dev you build your own Ovatu API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/ovatu

**How do I connect Ovatu to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Ovatu once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Ovatu API key.

**Is there a way to use Claude with Ovatu?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Ovatu account.

**Is there a Ovatu MCP server?**

Ovatu has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Ovatu account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Ovatu have an API or MCP server I can use for my salon?**

Ovatu has no official MCP server. It has an API that Ovatu support switches on when you ask, and we found no public documentation (checked 28 Nov 2026). Cotlet.dev works in your Ovatu Manager account in a browser, with no key from Ovatu.

**Can I get my Ovatu sales into a spreadsheet without a developer?**

Ovatu exports the selected sales as a CSV or JSON file from the Sales page. Cotlet.dev can run that export for you on a schedule and put the result in a sheet.

## Find it on

- [Ovatu on Cotlet.dev](https://cotlet.dev/integrations/mcp/ovatu?utm_source=github&utm_medium=readme&utm_campaign=ovatu&utm_content=find)
- [PyPI package ovatu-mcp](https://pypi.org/project/ovatu-mcp/)
- [Odel](https://odel.app/modules/cotlet/ovatu)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/ovatu/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [Zenfolio MCP](https://github.com/cotlet-connect/zenfolio-mcp)
- [Lightfolio MCP](https://github.com/cotlet-connect/lightfolio-mcp)
- [GotPhoto MCP](https://github.com/cotlet-connect/gotphoto-mcp)
- [Client Diary MCP](https://github.com/cotlet-connect/clientdiary-mcp)
- [ShootQ MCP](https://github.com/cotlet-connect/shootq-mcp)
- [Session MCP](https://github.com/cotlet-connect/usesession-mcp)
- [Yocale MCP](https://github.com/cotlet-connect/yocale-mcp)
- [Simple Booth MCP](https://github.com/cotlet-connect/simplebooth-mcp)
- [Aisle Planner MCP](https://github.com/cotlet-connect/aisleplanner-mcp)
- [Floranext MCP](https://github.com/cotlet-connect/floranext-mcp)
- [DJ Intelligence MCP](https://github.com/cotlet-connect/djintelligence-mcp)
- [TimeTap MCP](https://github.com/cotlet-connect/timetap-mcp)
- [Tattoodo Books MCP](https://github.com/cotlet-connect/tattoodo-mcp)
- [SalonUltimate MCP](https://github.com/cotlet-connect/salonultimate-mcp)
- [SalonIQ MCP](https://github.com/cotlet-connect/saloniq-mcp)
- [Noterro MCP](https://github.com/cotlet-connect/noterro-mcp)
- [SimpleSpa MCP](https://github.com/cotlet-connect/simplespa-mcp)
- [Reservio MCP](https://github.com/cotlet-connect/reservio-mcp)
- [Appointedd MCP](https://github.com/cotlet-connect/appointedd-mcp)
- [Shortcuts Software MCP](https://github.com/cotlet-connect/shortcuts-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/ovatu?utm_source=github&utm_medium=readme&utm_campaign=ovatu

Start free: https://cotlet.dev/signup?app=ovatu&utm_source=github&utm_medium=readme&utm_campaign=ovatu
