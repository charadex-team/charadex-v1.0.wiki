# I. Choosing a Host

I'll only be explaining how to host on [Github](https://github.com/) and [Netlify](https://www.netlify.com/) for now.

**Neocities is no longer a viable free option for anyone who made an account after mid-2023.** They've updated their CORS policy to block any 3rd party sites from being imported, so you can no longer import via google sheets.

And remember, **you will need a Github repository**! If you haven't created one, please go back to the [Getting Started](https://github.com/cheeriko/charadex/wiki/Getting-Started) page and follow those steps.

&nbsp;

---

&nbsp;

# II. Github

You can host on Github for free, but your repository **must be public**! If you'd like it to be private, it'll be about $4 a month.

Also keep in mind that Github's changes to your site are not instaneous - it takes a bit for it update the site.

**To host:**
- Go to you repository's `Settings`.
- If you plan on hosting for free, scroll all the way down the page to `Danger Zone`.
- Select `Change Visibility` and `Change to Public` - follow the steps given.
- After that, in the right-hand sidebar, select `Pages`.
- In the options, select the `Main` and `/(root)` branch to deploy from.
- Hit save, your site will take a moment to deploy.
- In the `Code` menu, your repo's homepage, there will be a yellow dot loading under `Deployments` - once it turns green, your site will be up and ready.
- Once it's ready, you can click the link to the deployment and find the link to your website under 'Latest Deployments'.

You should be good to go from there!

&nbsp;

---

&nbsp;

# III. Netlify

This tutorial will be based off of [Avistella's forum post on Toyhou.se](https://toyhou.se/~forums/14421.help-questions/483533.netlify-charadex-tutorial-solved?page=0#post-7480675). Huge thanks to them for helping others out with hosting while I was away <3 

First, you'll need a [Netlify account](https://app.netlify.com/). Skip the getting to know you screen and deployment screen.

- Find the **Sites** page and select **Add New Site** then **Import Existing Project**
<details><summary>:framed_picture: Example Image</summary>

![image](https://img-l.ink/img/1ZZlSlF1O-Tssq_481H_FBYM40YsW1PVr.png)

</details>
- Select **Deploy with Github** and authorize Netlify
- Select your account to install
- Select **Only Select Repositories** and choose your site
- Select that repository after the window closes out
- Fill out the configuration with your **Site Name** and make sure it deploys from the **Main** branch, click **Deploy**
- From there it will take a moment to deploy
- Go to the **Deploys** menu to get the link to your site

&nbsp;

---

&nbsp;

# IV. Other viable options

- [Neocities](https://neocities.org/) is still viable if you pay for the pro version. It's much faster to update and edit from there as it's made to be user friendly.
- [Nekoweb](https://nekoweb.org/) is similar to Neocities and promises a non-strict CORS Policy for free.
- [DigitalOcean](https://www.digitalocean.com/) apparently has a free tier? But I'm not familiar at hosting on it.
- [AWS](https://aws.amazon.com/) has a free tier but again, I'm not familiar at hosting on it.

If you know of any other sites, particularly user friendly ones, please let me know in the [discord server](https://discord.gg/3ghSjBug6a)!