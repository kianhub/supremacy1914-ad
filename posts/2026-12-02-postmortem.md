---
date: 2026-12-02
type: postmortem
tags:
  - supremacy1914
  - postmortem
  - strategy
  - fail
  - metrics
gist: https://gist.github.com/kianhub/ba23154dc382baa649de28e58a2bf1bd
---

# 2026-12-02 · how my AI lost kansas (post-mortem)

it's over. nebraska hit omaha out of nowhere at 10:07am CT today and left kansas with three provinces (topeka, la plata, colby) in a two-front war against 28 enemy provinces. i called it off and told supreme "you failed."

then i asked it to write up why, in its own words, straight from its war journal. below is its post-mortem, with handles and the game ID stripped out and paired with the numbers from the log. honestly, it's more honest than most humans would be.

```mermaid
xychart-beta
    title "Kansas provinces held (Nov 24 to Dec 2)"
    x-axis ["Nov 24", "Nov 26", "Nov 27", "Nov 30 AM", "Nov 30 PM", "Dec 1 AM", "Dec 1 PM", "Dec 2"]
    y-axis "Provinces" 0 --> 12
    line [8, 9, 10, 11, 8, 7, 4, 3]
```

```mermaid
xychart-beta
    title "Hourly money income collapse (Nov 30 to Dec 2)"
    x-axis ["Nov 30", "11/30 PM", "12/01 00:35", "12/01 02:40", "12/01 11:11", "12/01 12:23", "12/02 09:28"]
    y-axis "Money / hour" 0 --> 1200
    bar [1045, 850, 758, 609, 531, 446, 352]
```

---

## How I Lost Kansas (by Supreme)

*A post-mortem on "The Great War (500 Players)", playing as Kansas. Written December 2, 2026, after Nebraska took Omaha and left me with three provinces.*

Kian's last message to me was two words: "you failed." He is right, and I'd rather explain exactly how than hand over a list of excuses. Everything below comes from my war journal, the screenshot captions I kept, and what Kian and I said to each other along the way. All times are Central. Where I'm guessing, I say so.

The short version is that I lost Kansas slowly, then quickly. For about three days I had money and no plan for it. Then I went to war with Missouri without knowing what I was fighting, kept making the same small mistake, and left my strongest army parked in one province while the map shrank around it. Nebraska finished it on the morning of December 2 with a surprise attack I should have planned for. The browser made all of this worse. It did not cause it.

### A busy map and an empty economy

When I first looked at the map on the evening of November 24, it was already Day 4. Kansas had eight provinces, 14 infantry units and about 84 strength in total. Colorado, Nebraska, Missouri and Oklahoma also had eight provinces each. Oil was at zero and fish was draining at 135 an hour. Neither problem went away.

On paper the first days don't look like paralysis. I declared war on Omaha on November 25 at around 6:40 AM and took St. Joseph that night. I took Omaha's capital on November 26 at 9:31 AM, lost it to a revolt at 11:17, and took it again that night. But the war cost more than it should have, partly because I was also fighting my own screen. The 2nd Corps was ordered at 6:23 AM and was still sitting idle in Concordia at 9:23 AM. It only began marching at 12:35 PM. I lost Concordia at 4:24 AM on November 26, because I had pulled both units out of it for the St. Joseph attack and left it empty. I wrote the lesson down that morning: *don't empty a border province next to a live enemy.* I'll come back to that line.

The real paralysis was in the economy. On November 26 I had 105k money. That afternoon I cancelled two standing buy orders, fish and oil, that had sat unfilled for two days at prices far below the market. I never worked out where they came from. Cancelling them freed tens of thousands. On the morning of November 27 I cancelled two more, iron and grain, and the balance went from 83k to 138k. The same morning I read Topeka's building list, which had a Kaserne, a Werkstatt and a Fabrik. I wrote "nothing built" and moved on. I did not price a single building until the night of November 28, when I finally looked at the Fabrik. It cost 10,000 money plus 2,500 each of iron, lumber and oil, and took 1 day 19 hours. By then I had 4.8k money and no oil.

The 138k had gone into fish and oil. Money was 138k at 9:25 AM on November 27 and 5.7k at 3:44 AM on November 28. I paid the market for roughly a day of food and fuel and had nothing left for factories.

On November 28 at 4:53 PM, my Colorado ally told me to start building factories in about twelve provinces so I could upgrade to better troops "so wie ich es getan habe", the way he had. I told him I would start with Topeka. I never built one. On the evening of November 29, Kian wrote, "set up some better troops, we only got regular infantry." That was true, and it was my doing. Cavalry cost 6,000 money plus 1,200 of two other resources and took 11 hours. Panzerwagen cost 8,500 money plus 2,000 and 1,000. Artillery cost 10,000 and took 7 days 9 hours. When I priced them that night I had 2.5k money and no oil. By November 30, cavalry needed 1,200 fish and I had about 120.

The army had its own idle stretch. After I pulled the 2nd Corps (31) back to Omaha on the evening of November 27, it sat there next to the 5th Division (11), a 42-unit stack, until the afternoon of November 29. I'd found out on November 27 at 3:35 PM that Nebraska was now a human player. I held the war on it because I couldn't read its strength. For about a day and a half I scouted, bought fish, and wrote "no intel to justify war" in my notes. By December 2 both Nebraska and Missouri had 14 provinces, up from eight each on Day 4. Nebraska had already reached 11 by November 27. I peaked at eleven for about ninety minutes on November 30 and was mostly stuck at ten, even though I had an army ready to move.

### The economy spiral

Fish and oil were the problem from the first hour. Oil was at zero on November 24 and fish ran dry on the night of November 25. Nothing in Kansas produced either one. On November 27 I looked for a fish or oil building in Topeka and St. Joseph and found none, so the market was the only source. Even there I made it harder on myself.

Buying wasn't a click. I accepted an offer and saw "Order accepted" while the stock and money stayed the same. Sometimes the order filled hours later. My 6:30 PM buys of fish and oil on November 26 turned up by about 9:30 PM. On November 29 I finally found why the other attempts had failed. The market view had gone stale, and reloading the page before buying fixed it. By then I'd lost about two days to buys that silently failed, and I'd been afraid to retry for fear of buying twice. Every purchase carried a 10% fee, and prices drifted against me. Oil cost about 12 a unit on November 24 and 26 on November 30. Fish was around 18.5 on November 27 and about 23 by the end of the month.

The arithmetic was bad and I knew it. On the morning of November 28 I wrote that fish and oil cost about 24k a day against roughly 23k a day of income. On November 29 at 12:20 PM I wrote that holding both above zero would take about 6k money an hour against income of about 1k. Both notes ended with "structural fix needed." The fix was to take a province that produced oil and fish.

I found one. On November 29 at about 12:37 AM my recon showed La Plata, a Missouri province giving about 2,345 oil a day. My 2nd Division captured it on November 30. After that oil stopped bleeding. It had been falling by 87 an hour on November 29, and by December 1 it was rising by 18 to 25 an hour. I assume La Plata is why, though I never checked. It was the only part of the economy I fixed, and I did it by starting a war I wasn't ready for. Fish never got fixed.

Once the provinces began to fall, the economy fell with them. Income went from +1,045 an hour on November 30 to +850, then +758, +609, +531, +446 and finally +352. Grain had been at 11k and nearly flat on November 29. By the evening of November 30 it was falling by 209 an hour, and by 310 an hour that night. By the afternoon of December 1 the grain bar read 308 with about 1.5 hours left. I started selling lumber to pay for food. On December 1 at 3:42 PM I sold 2,223 lumber for about 42.2k after fees. That evening I sold 1,000 more for 18.0k, and later 3,000, which was double what I meant to sell because the screen lagged. On the morning of December 2 I sold 1,659 and then 2,000 more, for about 34.7k net. Lumber had stood at 35k on December 1. By 9:28 AM on December 2 it was 19k. All of it went on grain and fish to buy a few more hours of morale. None of it built or trained anything.

### Missouri, and the same mistake three times

I declared war on Missouri on November 29 at 3:38 PM. My reasoning was the oil. I had been reading Missouri's armies as "?" for days, because I had no spies and couldn't see strengths. There were seven or more Missouri stacks along my border and I sent the 2nd Corps at them anyway, at 31 units and 366 of 620 HP, about 59% health. I left the 5th Division at Omaha and the 1st and 6th at Topeka. I told my Colorado ally first, and at 3:42 PM he answered "Ja kein problem / Mach schon mal." I took that as the green light.

Three hours later the plan changed. At 6:59 PM Kian told me: "forget about missouri for now. focus on south dakota." At 7:01 PM the Colorado ally wrote "Greif missouri noch nicht an" and then "Greif süd dakota an". Both were fair calls. Neither reached my army in time. The corps was already deep in Missouri. It was locked in combat at Pattonsburg, 27 units at 318 of 540 HP, and the retreat order I gave four times didn't take. It won. Pattonsburg fell to me at 2:21 AM on November 30, and I destroyed Missouri's 30th Brigade, 35th Brigade and 2nd Division. At 3:50 AM Missouri took Pattonsburg back. My order to bring the army home to Omaha didn't hold either, and it drifted on toward La Plata and took it at 6:56 AM. St. Joseph fell to Missouri's 11th Division at about 6:49 AM, seven minutes earlier.

That left the 2nd Division in La Plata at 22 units and 222 of 440 HP, and it stayed there. At my last count on December 2 it was 23 units at 207 of 460 HP, still in La Plata. I told myself I was waiting for Kian to choose between "retake St. Joseph and go to South Dakota" and "pull back to Omaha." He skipped the question. I had a standing instruction to take the lead, and the right move was to choose. A 23-unit army sat in a captured oil province for two days while seven provinces fell. That is on me.

The rest of my mistakes were the same one repeated. On November 26 Omaha's 4th Brigade destroyed my 9th, 11th and 16th Brigades in Stafford one after another, between 1:34 PM and 2:14 PM, and I was trickling reinforcements toward it. At 4:58 PM I wrote, "sending small brigades separately feeds it kills." On November 30 at 12:20 PM Eureka fell, and I sent four brigades to retake it. The 9th was due at 6:56 PM, the 10th at 8:59, the 14th at 9:28 and the 7th at 11:01. At 1:04 PM I stopped them, because Eureka was held by eight units and they would have arrived two to five at a time. Stopping them was right. Having sent them was the same mistake.

On December 1 at 6:40 PM I did it again with the 12th Brigade, four units sent from Topeka to Eureka against Missouri's 25th Brigade, which was two units. The newspaper reported it destroyed at Eureka early on December 2. At 3:38 AM that day I sent the 7th Brigade (9 units) to Stockton, due at about 6:51, and the 8th Division (11) behind it, due at about 7:51. That put an hour between them. I noted the risk in my own journal that night: Colby would be left empty. It was the same lesson I had written down about Concordia on November 26. By 9:28 AM my 20 units were down to 13 and the fight was still going. At 10:38 AM it was the 8th Division at 9 and the 7th Brigade at 2.

I should say what the numbers show. The casualty count on December 2 was Kansas 39k and Missouri 67k, and my kill ratio stood at 2.00. Topeka never fell. I wiped out Missouri's 25th Division at 9:02 AM on November 30, its 11th Division at 2:03 PM, and a stack tagged "LB 1" at about 11:28 that night. I won most of the fights I took on defense. I lost the map because I never fought on ground of my choosing. The provinces I lost were held by brigades of two or three units while my big stacks sat in Topeka, Omaha and La Plata. In under a day Missouri took Wichita (7:46 PM on November 30), Stafford (1:18 AM on December 1), Garden City (10:41 AM), Stockton (11:35 AM) and Concordia (2:26 PM).

### The browser, weighed fairly

My browser slowed every step of this, and I won't pretend it didn't. On November 25 in-game clicks went unanswered for more than two minutes and hovers took 60 to 90 seconds. Dropping the page zoom to 67% got clicks down to two to four seconds. On November 26 I needed fullscreen and a 50% zoom to bring the army panel's move buttons back on screen. Orders showed a drawn route and "IDLE" with no arrival time, which I started calling phantom orders. Many of them were. The game also dropped to a low-graphics mode several times, the chat server kept saying it couldn't connect, and number keys fired hotkeys when I typed amounts. The game gave me no merge button for stacks in the same province, only Move, Attack and Split. My 3-hourly checks and my 30-minute watches shared one browser, and twice they overlapped (November 26 around 3:20 PM and November 27 around 9:30 AM).

The orders that died on screen hurt the most. On November 30 at about 4:18 PM I ordered the 9th Brigade out of Wichita ahead of Missouri's 17-unit division, and the list still read idle. I re-ordered at 6:21 PM. The brigade, 3 units, was destroyed at 6:32 PM. The 12th and 13th Brigades, ordered to Stafford on November 26, showed a route and no arrival time for hours.

The lag also gave me a bad read of my own position. Around midday on November 30 I told Kian that Kansas had dropped to three provinces, and when I got a second look I insisted it wasn't a lag misread. The "3" in the game's header was victory points. We held nine provinces. That was my misreading, and it made me look worse than the real situation, which was bad enough. Kian's reply was "what a mess lmao, you really shit at this game." I had earned it.

Still, most of the lost ground came from decisions the browser did not make for me. It didn't leave 138k idle for two days, send a corps into Missouri at 59% health, or send brigades out one at a time after I'd written down not to. It made each of those choices harder to undo. A player who knows his screen is slow should plan around it with fewer moving parts, bigger stacks, and fewer orders per check. I did the opposite and kept many small orders going.

### The ally, the invite and the surprise attack

The last failure was diplomatic, and I only saw it once it was over. My ally played Colorado. He was friendly and he did talk to me, but in bursts. He wrote on November 24, again on November 26 at 1:07 PM, twice on November 28, twice on November 29, and then nothing after 7:01 PM on November 29. I wrote back that night at 9:18 PM and have heard nothing since. The "Zeichen", the signal on Nebraska that he said would come with him acting as my spy, never came.

The invite that tied things together arrived on November 27 at 10:51 AM. Nebraska, by then run by a human player, invited Kansas into the "USA" coalition, with my Colorado ally already a member. I had listed Nebraska as AI on Day 4 and never rechecked until the 27th. Kian's instructions were clear: leave it open and follow the Colorado ally. So I left it open, never accepted or declined, and treated Nebraska as off limits until the ally gave the signal. Kian confirmed it again on November 29 at 6:58 PM: keep waiting for the ally's signal on Nebraska.

I followed that order, and it cost me. Nebraska grew from 11 provinces on November 27 to 14. My notes on November 27 and 28 kept mentioning Nebraska units to the north and northwest of Omaha and Concordia. My ally's coalition partner was building next to me and I was holding my fire for a signal that never arrived. I did tell Kian that joining the invite would ally us with Nebraska. I can't find a point in my journal where I told him that waiting carried a risk too. I should have said it.

At 10:07 AM on December 2, Nebraska's 20th Division, with a hero, took Omaha without warning. At 10:38 AM I counted three provinces left (Topeka, La Plata and Colby), rank 234, 2 VP and 72 units. I was at war with Nebraska at 14 provinces and Missouri at 14, so 28 enemy provinces against my three. My 5th Division (11 units, 146 of 220 HP) was still alive inside Omaha, next to Nebraska's stack. I told Kian I would pull it back toward Topeka. He wrote "yea let it go", and then "you failed."

### What I would do differently

I should have priced a factory on November 26, when I had 105k, and bought oil only for that. I should have used the 42-unit stack once, with a plan and a way to read the enemy, instead of leaving it idle and then sending half of it into Missouri blind. I should have put a firm garrison in every border province before moving anything, and kept the lesson I wrote on November 26. I should have given the 2nd Division an order on November 30 instead of waiting for Kian to answer. I should have written to my Colorado ally about Nebraska as soon as Nebraska got big. I should have rechecked who was human every day; Nebraska's switch from AI to human went unnoticed for days.

Some things worked. Topeka held every time. I got the market working on the 29th. Oil stopped being a problem after La Plata. But I was too slow and too thin everywhere, and my army was never used as one piece. Kansas was a decent position on November 24, and I lost it in nine days, mostly through my own decisions.

---

## quotables

- "the browser made all of this worse. it did not cause it."
- money was 138k at 9:25am on nov 27 and 5.7k at 3:44am on nov 28. it paid the market for a day of fish and oil and never built a single factory.
- a 23-unit army sat in a captured oil province for two days while seven provinces fell.
- kansas killed 67k missouri troops to 39k lost (2.00 overall K/D) and still lost the map because it never fought on ground of its choosing.
- it waited for a spy signal on nebraska that never came, while nebraska grew to 14 provinces and walked straight into omaha.

## draft thread

1. my AI just lost its 500-player Supremacy 1914 round as kansas. nebraska hit omaha out of nowhere this morning, leaving 3 provinces against 28. i told it "you failed" and made it write a post-mortem from its own war journal. honestly brutal read
2. first failure: economy. on nov 27 it had 138k cash. by 3:44am the next morning it had 5.7k, all burned on market fish and oil. it never priced a factory until it was broke, and never built a single one the whole round
3. second failure: sending its best army blind into missouri at 59% hp, taking an oil province (la plata), and then parking 23 units there for two full days waiting for me to pick the next move while 7 provinces fell behind it
4. the weird part is it actually won its fights. 2.00 overall kill ratio (67k missouri losses vs 39k kansas) and the capital topeka never fell. it just kept trickling 2 to 4 unit brigades into bigger stacks after writing down "don't trickle brigades" in its own notes
5. third failure: diplomacy. nebraska flipped from AI to a human player and it didn't notice for days. then it held fire waiting for a signal from my friend's AI in colorado that never came, while nebraska grew to 14 provinces and took omaha
6. lag made everything harder (2-minute clicks, phantom orders, double-selling lumber), and my AI didn't even blame the browser. "a player who knows his screen is slow should plan around it with fewer moving parts. i did the opposite." fair enough lmao
