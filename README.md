# Auto Mess Feedback Bot (Kota VPRP)

This bot automatically logs into your VPRP portal and submits your daily mess ratings (Breakfast, Lunch, Snacks, Dinner) every night at **8:30 PM**—even when your phone or laptop is switched off.

* **100% Free** (no coding required)
* **Safe & Private** (your ID and password stay hidden inside your own private account)
* **One-time setup** (takes about 5 minutes)

---

## Before You Start
Create free accounts on these two websites if you don't already have them:
1. [GitHub](https://github.com) *(runs the bot)*
2. [cron-job.org](https://cron-job.org) *(acts as the 8:30 PM alarm clock)*

---

## Step 1: Make Your Own Private Copy
1. At the top of this page, click the green **`Use this template`** button → **`Create a new repository`**.
2. Type any **Repository name** (example: `mess-bot`). Remember this name!
3. Under visibility, choose **`Private`** *(important so only you can see your bot's activity)*.
4. Click **`Create repository`**.

*(Optional: If you want to change the star ratings for each day, open the `bot.js` file in your new repo and edit the numbers.)*

---

## Step 2: Save Your VPRP Login Details Safely
Do **not** type your password into any code file. Save it inside GitHub's encrypted locker instead:

1. In your new repository, open **`Settings`** (top menu).
2. Click **`Secrets and variables`** → **`Actions`**.
   *(On a phone, scroll down past the menu list to see the page.)*
3. Click **`New repository secret`** and add your Student ID:
   * **Name:** `PORTAL_STUDENT_ID`
   * **Secret:** *(type your VPRP Student ID)*
   * Click **`Add secret`**.
4. Click **`New repository secret`** again and add your password:
   * **Name:** `PORTAL_PASSWORD`
   * **Secret:** *(type your VPRP password)*
   * Click **`Add secret`**.

---

## Step 3: Test the Bot Once
Let's make sure your login works before setting the daily timer:

1. Click the **`Actions`** tab at the top of your repository.
2. Click **`Daily Mess Feedback`** on the left.
3. Click **`Run workflow`** → click the green **`Run workflow`** button.
4. Wait 1–2 minutes and refresh the page.
   * **Green tick (✅):** It worked! Move to Step 4.
   * **Red cross (❌):** Go back to Step 2 and re-check your Student ID and Password.

---

## Step 4: Make a Secret Key (So the Alarm Clock Can Start Your Bot)
1. Click your **profile photo** (top right on GitHub) → **`Settings`**.
2. Scroll all the way down the left menu and click **`Developer settings`**.
3. Click **`Personal access tokens`** → **`Fine-grained tokens`** → **`Generate new token`**.
4. Fill in these details:
   * **Token name:** `mess-timer`
   * **Expiration:** Choose **`Custom`** and select the furthest date possible (1 year from today).
   * **Repository access:** Select **`Only select repositories`** → pick your new repo (`mess-bot`).
5. Scroll down to the **`Permissions`** box:
   * Make sure the **`Repositories`** tab is selected.
   * Click **`+ Add permissions`** (on the right side of the box).
   * Find and select **`Actions`**.
   * Change its dropdown from *Read-only* to **`Read and write`**. *(Ignore Metadata if GitHub adds it automatically.)*
6. Click the green **`Generate token`** button at the bottom.
7. **Copy the long code** starting with `github_pat_...` and keep it somewhere safe until Step 5 is done. *(You won't be able to view it again once you leave the page.)*

---

## Step 5: Set the 8:30 PM Daily Alarm (`cron-job.org`)
1. Log in to [cron-job.org](https://cron-job.org).
2. Click **`Cronjobs`** → **`CREATE CRONJOB`**.
3. Look at the bottom left and click **`IMPORT FROM CURL`**.
4. Copy the text below, replace the **3 CAPITAL WORDS** with your own details, and paste it into the popup box:

```bash
curl -X POST "[https://api.github.com/repos/YOUR_USERNAME/YOUR_REPO_NAME/actions/workflows/mess-feedback.yml/dispatches](https://api.github.com/repos/YOUR_USERNAME/YOUR_REPO_NAME/actions/workflows/mess-feedback.yml/dispatches)" -H "Accept: application/vnd.github+json" -H "Authorization: Bearer YOUR_TOKEN" -H "Content-Type: application/json" -H "User-Agent: mess-bot" -H "X-GitHub-Api-Version: 2026-03-10" -d '{"ref":"main"}'
```

   * Replace `YOUR_USERNAME` with your GitHub username.
   * Replace `YOUR_REPO_NAME` with the repo name from Step 1 (example: `mess-feedback-cron`).
   * Replace `YOUR_TOKEN` with the `github_pat_...` key you copied in Step 4 *(keep one space after `Bearer`)*.
5. Click **Import**—this fills in all the technical settings automatically.
6. Now on the **`COMMON`** tab, set:
   * **Title:** `Daily Mess Feedback`
   * **Enable job:** Turn **ON**
   * **Execution schedule:** Select **`Every day at`** → set **`20`** `:` **`30`** *(this is 8:30 PM)*
7. Open the **`ADVANCED`** tab just to check two things:
   * **Requires HTTP authentication:** Must be **OFF**.
   * **Time zone:** Must be **`Asia/Kolkata`**.
8. Click **`TEST RUN`** at the bottom right.
   * If you see green **`200 OK`** or **`204 No Content`**, it worked!
9. Click the orange **`CREATE`** button to save.

**You're done!** Your bot will now run automatically every night at 8:30 PM.

---

## Quick Fixes (If `TEST RUN` Shows an Error)
* **`401 Unauthorized`:** Your token wasn't pasted cleanly. Check the **`ADVANCED`** tab → **`Headers`** → **`Authorization`** and make sure it says `Bearer github_pat_...` with no extra spaces or quotes, and that **Requires HTTP authentication** is **OFF**.
* **`403 Forbidden`:** Go back to Step 4 on GitHub, open your token, and make sure **`Actions`** is set to **`Read and write`** (not *Read-only*).
* **`404 Not Found`:** Double-check the spelling of your GitHub username and repo name in the URL.
* **Stopped working after 1 year?** Your GitHub token expired. Open that token in GitHub Settings, click **`Regenerate token`**, and paste the new key into `cron-job.org`.
