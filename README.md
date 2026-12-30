<h1>Grateful Pets</h1>
<p><i>"Live and drink,"</i> says your chrome-plated hound, who has never once paid for a drink in its life.<br>
<i>"Live, drink, and bring snacks,"</i> you reply — because in Qud, affection is a barter economy and you are holding beetle jerky.</p>

<p>A <b>Caves of Qud</b> mod where real pets appreciate being fed (and cared for) — and pay you back in desalination pellets, treasure, and the slow, deliberate generosity of something that has to <i>digest first</i>.</p>

<h2>What it does</h2>
<p>Talk to a real pet (any creature with the <code>Pet</code>/<code>StartingPet</code> tag, or the <code>Pettable</code> part — base game, <i>Pets of Harvest Dawn</i>, and anything a mod blesses with those tags). The verbs live under chat, so all the usual conversation law applies for free: if your companion is too busy being gloriously perforated in melee, parley waits.</p>

<h3>Let me feed you.</h3>
<ul>
<li>Pick a carried <b>food</b> item. Costs 1 food + 1 turn (stacks eat one, not the whole hoard — Stacker is merciful).</li>
<li><b>Treasure now:</b> 1 random pull from a 50-slot treasure list (nuggets, rough/polished gems, figurines, curios like Chiral Rings or a Portable Beehive). Feed the same food too often and your pet grows weary of it — the treasure downgrades (tiredness decays −1 per in-game day, tracked per pet, per food, shown as <code>[n]</code> in the picker).</li>
<li><b>Desalination pellets:</b> 1 now + 4 more over the course of the day (every 300 turns) as the pet digests. Each is produced locally and the pet approaches to share it. Pellets are never downgraded.</li>
<li>Robotic pets get robot-flavored feeding reactions and a 20% bonus energy-cell roll on each feed/care.</li>
</ul>

<h3>Let me care for you.</h3>
<ul>
<li><b>Organic pets:</b> applies a tonic/syringe's real effect to the pet and gives you 1 healing treasure from a 50-slot healing list. The next time you pet that companion, any active effect that this care action applied is copied to you too.</li>
<li><b>Robotic pets:</b> biological tonics often fail on chrome, so Care takes robot-care items — give a spent energy cell and the robot runs a software update, returning a fresh cell — plus a healing treasure. No tiredness.</li>
<li>Care is hidden if you have nothing suitable (checked at conversation start).</li>
</ul>

<h3>Butcher's bonus.</h3>
<p>Every 5 corpses the pet butchers (pet is the actor) → 2 treasures + 5 pellets, produced and shared.</p>

<h3>Also handy.</h3>
<ul>
<li>Apply a desalination pellet directly to a carried liquid container or an adjacent open liquid pool.</li>
<li>"Feed to pet" on a carried food item feeds it to an adjacent pet (or asks which pet if more than one is nearby).</li>
</ul>

<h2>Install</h2>
<ol>
<li>Options → Modding → Allow scripting mods = on.</li>
<li>Subscribe (or copy <code>mod/</code> → <code>Mods/GratefulPets/</code>).</li>
<li>Restart the game (mods compile at startup).</li>
<li>Chat with a pet → "Let me feed you." / "Let me care for you."</li>
</ol>

<h2>Works on a save already in progress?</h2>
<p>Yes. The mod hooks the player on load and adds per-pet state as you interact. No new game required.</p>

<h2>Notes</h2>
<ul>
<li>Pellets may masquerade as an "odd trinket" until identified — the handoff message still fires. Qud loves a humble disguise.</li>
<li>Real pets only: <code>Pet</code>/<code>StartingPet</code> tag or the <code>Pettable</code> part — not <code>IsPlayerLed()</code>.</li>
</ul>

<p><i>Live and drink. Tip your snapjaw.</i></p>
