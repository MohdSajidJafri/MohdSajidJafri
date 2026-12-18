[![Mohd Sajid Jafri — Full-stack developer](https://raw.githubusercontent.com/MohdSajidJafri/MohdSajidJafri_Portfolio_Website/main/public/share.png)](https://mohdsajidjafriportfoliowebsite.vercel.app/)

<p align="center">
  <strong>Final-year CSE student at Integral University · Lucknow, India</strong><br>
  <a href="https://mohdsajidjafriportfoliowebsite.vercel.app/">Portfolio</a> ·
  <a href="https://mohdsajidjafriportfoliowebsite.vercel.app/resume/public-cv.pdf">Résumé</a> ·
  <a href="https://www.linkedin.com/in/mohdsajidjafri/">LinkedIn</a> ·
  <a href="mailto:sajidjafri86@gmail.com">Email</a>
</p>

# Three ways to read 323

I’m Sajid. My favourite part of building software is when someone asks, *“Wait, what happens if…?”*

## `Line 323` · [WatchSync](https://github.com/MohdSajidJafri/Web3Task)

**You hit pause once. Why does the server hear it twice?**

We’re watching YouTube together. We can both control playback, but only you click pause. Here’s what happens if I delete line 323.

```text
You ─ pause ─▶ Server
Me  ◀─ sync ── Server
Me  ─ pause ─▶ Server  ← why?
```

<details>
<summary><strong>Restore line 323</strong></summary>

When my browser applies your pause, YouTube fires the same event it would if I’d clicked the button myself. Without this check, my browser sends your pause straight back.

```diff
+ if (isProgrammaticUpdateRef.current) return;
```

I set the flag before updating the player and clear it 600 ms later. During that window, the player still pauses, but the callback stays quiet.

[See line 323](https://github.com/MohdSajidJafri/Web3Task/blob/b7207d33c5faf06a2b6ed779c98bd39868d4176a/client/src/components/YouTubePlayer.tsx#L323) · [See the timer](https://github.com/MohdSajidJafri/Web3Task/blob/b7207d33c5faf06a2b6ed779c98bd39868d4176a/client/src/components/YouTubePlayer.tsx#L251-L269)

![WatchSync’s shared player, queue and live chat](https://raw.githubusercontent.com/MohdSajidJafri/MohdSajidJafri_Portfolio_Website/main/public/projects/watchsync/showcase-600.webp)

</details>

[Live app](https://web3-task-mu.vercel.app/) · `TypeScript` `Node.js` `Socket.IO`

## `Room 323` · [Hostel Connect](https://github.com/MohdSajidJafri/Hostel-Connect)

**“The senior who helped me with React lives in 323. What was his name?”**

<details>
<summary><strong>Search without a name</strong></summary>

Type `323` into the resident directory. If you remember the skill better than the room, try `React` and filter by year. Open a matching profile and send a message.

I put names, skills and room numbers in the same search box because sometimes you remember the door better than the name.

[Read the search logic](https://github.com/MohdSajidJafri/Hostel-Connect/blob/79944998f171e838060b6c6c0187856670ec4516/src/pages/Search.tsx#L98-L120)

![Hostel Connect’s directory and resident profiles](https://raw.githubusercontent.com/MohdSajidJafri/MohdSajidJafri_Portfolio_Website/main/public/projects/hostel-connect/showcase-600.webp)

</details>

[Live app](https://hostel-connect-mauve.vercel.app/) · `React` `Supabase` `PostgreSQL`

## `₹323` · [FinSight](https://github.com/MohdSajidJafri/FinSight)

**You budget ₹323 for coffee and haven’t logged a single cup. What does FinSight predict?**

<details>
<summary><strong>₹0, ₹323 or no forecast at all?</strong></summary>

**₹323.** An empty transaction history could just mean you signed up this morning. FinSight uses your budget as a first estimate and assigns it a fixed 35% confidence score.

If you have neither a budget nor past purchases, it leaves coffee out of the forecast.

[Follow the fallback in code](https://github.com/MohdSajidJafri/FinSight/blob/92f93de84609d05e86c208637c455b8735f787f6/server/services/predictionService.js#L88-L110)

![FinSight’s spending dashboard with sample data](https://raw.githubusercontent.com/MohdSajidJafri/MohdSajidJafri_Portfolio_Website/main/public/projects/finsight-ai/showcase-600.webp)

</details>

[Live app](https://fin-sight-kappa.vercel.app/login) · `React` `Express` `MongoDB` `Python`

---

**Back to line 323.** I ignore player events for 600 ms after a sync. How would you let a genuine click through in that window?

[Send me your take](mailto:sajidjafri86@gmail.com?subject=About%20line%20323) · [More projects](https://github.com/MohdSajidJafri?tab=repositories)
