 How I solved Obsidian's $4/mo sync problem with $0 and one GitHub repo.

I was building a complex OTA channel manager (pulling availability + pricing across Airbnb, VRBO, and Booking, keeping calendars in sync across hundreds of listings) and ended up with 100+ scattered markdown files of project context, scraped data, and decision logs.

I needed a real second brain or I was going to lose track of everything.

Here's the setup that actually works ↓

━━━━━━━━━━━━━━

The stack:

→ Obsidian (free forever for personal use)
→ A private GitHub repo (free)
→ The obsidian-git community plugin

Total cost: $0/mo.

━━━━━━━━━━━━━━

How it works:

✅ Your vault is just a folder of .md files
✅ obsidian-git auto-commits every N minutes
✅ Auto-pulls on startup
✅ Different computer → git clone → open vault → already synced
✅ Bonus over Obsidian Sync: full version history. You can see exactly what you changed last Tuesday.

The reason most people warn "sync is messy" is because they tried Google Drive — which eats files mid-write and creates "conflicted copy" duplicates. Git doesn't have that problem because it treats each file as one atomic unit.

━━━━━━━━━━━━━━

⚡ The upgrade nobody talks about

If you use Claude Code (Anthropic's CLI), check out AgriciDaniel/claude-obsidian:
https://github.com/AgriciDaniel/claude-obsidian

It's an MIT-licensed Claude Code skill that turns your vault into a self-organizing wiki. Drop a source — Claude reads it, extracts entities and concepts, cross-links everything, and maintains a hot cache between sessions so it remembers what you were working on.

~5.8k stars. Based on Andrej Karpathy's LLM Wiki pattern.

For research-heavy work (linking companies, products, concepts, decisions), Obsidian's graph view + this skill is a step change above Notion's relational DB approach.

━━━━━━━━━━━━━━

🎁 Bonus — full step-by-step setup guide below ↓

━━━━━━━━━━━━━━

⚙️ The setup (~10 minutes):

1️⃣ Install Obsidian
Download from obsidian.md for your OS (Linux, Mac, Windows, iOS, Android).

2️⃣ Create a private GitHub repo
Any name. Set visibility to Private. Skip the auto-README.

3️⃣ Clone it locally
git clone https://github.com/{your-user}/{repo}.git ~/Documents/second-brain

4️⃣ Open as an Obsidian vault
Obsidian → Open folder as vault → select the cloned folder.

5️⃣ Install the obsidian-git plugin
Settings → Community plugins → Browse → search "Git" → Install + Enable.

6️⃣ Configure auto-sync
Plugin settings:
• Auto-commit interval: 10 minutes
• Pull on startup: ON
• Push on auto-commit: ON

7️⃣ (Optional) Add the Claude Code skill
git clone https://github.com/AgriciDaniel/claude-obsidian
cd claude-obsidian
bash bin/setup-vault.sh
Open Claude Code in the same folder → type /wiki

8️⃣ On any other computer
Install Obsidian → git clone the same repo → open as vault → install obsidian-git → done. Synced.

━━━━━━━━━━━━━━

That's the whole thing. ~10 minutes of work. $0/mo forever. Full version history. Synced across every device you own.

If you build with Claude Code, the AgriciDaniel skill is what turns this into a true second brain — not just synced notes.

━━━━━━━━━━━━━━

🧪 Cloud Potions - Jesse Ellis Director of Corporate Development at BPO Seats
We run the largest seat-leasing and office provider in the Philippines (have offices in Kenya and Uganda as well) and help companies set up their own offshore teams at raw cost.
🔗 https://partners.bposeats.com/

━━━━━━━━━━━━━━

📚 Sources I've saved

- [[Obsidian Git setup - Fleeting Notes video]]: step-by-step Git plugin setup from YouTube, with the updates and fixes the video leaves out ([video](https://www.youtube.com/watch?v=5YZz38U20ws))
