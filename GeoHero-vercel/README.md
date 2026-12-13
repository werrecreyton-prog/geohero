# GeoHero

A daily geography game (GeoHero) plus GeoHero Ascend, where Claude judges how obscure your tributes are.

## What's here

- `index.html` is the whole game: map, flags and country data are built in.
- `api/judge.js` is a Vercel serverless function that sends each Ascend tribute to Claude. Your API key stays on the server.

## Deploy on Vercel

1. Get an Anthropic API key at https://console.anthropic.com and add a few dollars of credit.
2. Put this folder in a new GitHub repository.
3. On vercel.com, choose **Add New → Project** and import the repository. Leave the framework preset as **Other** and the build settings empty.
4. Before deploying, open **Environment Variables** and add:
   - `ANTHROPIC_API_KEY` = your key
   - optional: `JUDGE_MODEL` to use a different Claude model (default `claude-haiku-5-5`)
5. Click **Deploy**. Your site will be live at `your-project.vercel.app`.
6. Optional: add your own domain under **Settings → Domains**.

Using the terminal instead: install the CLI with `npm install --global vercel`, run `vercel` in this folder, then `vercel env add ANTHROPIC_API_KEY` and `vercel --prod`.

## Notes

- Each tribute is one small Claude request. The function allows 20 tributes per minute per visitor; that limit is best effort. For a hard cap, also set a monthly spend limit in the Anthropic console.
- Opening `index.html` straight from your computer works, but Ascend can only check basic facts there because the judge needs the server.
- Scores and daily results are saved in each player's browser.
- Data credits are in the page footer: world-countries (ODbL), Natural Earth, flag-icons (MIT).
