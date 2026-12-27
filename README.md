# Summit Portal

The front end of a copy trading hub: find traders and automated strategies, see how they performed, and follow or copy them.

Built by **Nemanja Maslaković** (team lead and software architect) and a small team.

**The source code is private.** I am glad to walk you through it on a call: [nemanja-maslakovic.vercel.app](https://nemanja-maslakovic.vercel.app)

<p>
  <img src="images/hub-desktop.jpg" alt="The Summit Portal dashboard: a chart comparing the portfolio with the S&P 500, in sample data" width="74%">
  <img src="images/hub-phone.jpg" alt="The same page on a phone" width="21%">
</p>

**Stack:** Next.js 14 · React 18 · TypeScript · Tailwind CSS · Recharts

## What is in it

- **Dashboard.** Balance, profit and loss, performance and active copies.
- **Hub.** Traders, strategies and a leaderboard, each with a performance chart, monthly returns and trade history.
- **Copying.** One provider holds every active copy, so the dashboard, the dialogs and the follow buttons always agree.
- **Sample data.** Everything on the screen is typed sample data, ready to be swapped for a real API.
