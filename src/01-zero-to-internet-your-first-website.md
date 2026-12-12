---
title: 'Zero to internet: your first website'
summary: 'Build an extremely simple webpage from scratch using Notepad and put it on the web with Neocities.'
permalink: 'zero-to-internet-your-first-website/'
tags: chapter
layout: 'chapter.njk'
---

# Zero to internet: your first website

You, my friend, are about to go from zero to internet by putting your very first homemade page on the web.

I will let you in on a little secret—websites are just files with text. They don’t require fancy, expensive software to create. You can make a website with the free text-editing tools that come with your computer. In fact, that’s what we'll do right now.

{% aside 'Note' %}
While making a website on a phone or tablet is possible, it’s much more common to do it on a computer. So, that’s what we’ll do in this book. That said, what you’ll learn will still apply to other contexts. One beautiful thing about the web is that there are so many ways to create on it.
{% endaside %}

## Step 1. Create a folder on your computer

Pick a location on your computer and create a folder. Call it `my-site` or something similar. It’s best to name your website folders and files with lowercase letters, numbers, dashes, and underscores. Avoid spaces in filenames. This ensures your files will be compatible with many different computers and servers.

{% aside 'Note' %}
Need help creating a folder? Here’s how to do it in a few of the common operating systems.

- [Create a folder in Windows](https://perma.cc/H5YD-7W8S)
- [Create a folder in macOS](https://perma.cc/X9RD-T6RH)
- [Create a folder in Ubuntu Linux](https://perma.cc/B7LV-XXD5)

You will probably end up creating multiple websites as time passes, so you can go ahead and create a `sites` folder and put `my-site` inside of it if you'd like.
{% endaside %}

![Screenshot of a file explorer window showing a folder named "Websites" selected in the left pane and a folder named "my-site" displayed inside the "Websites" folder on the right pane.](/assets/img/zero-to-internet-01.webp)

## Step 2. Create index.html

By convention, a website's homepage is `index.html`. You may have other pages (like `about-me.html` or anything else you want), but we’ll get there later.

To create `index.html`, open TextEdit on a Mac or Notepad on Windows.

{% aside 'Mac users' %}
Websites should be _plain text_, so we’ll need to tell TextEdit to use plain text. Click _Format_ in the menu bar then choose _Make Plain Text_. Then open TextEdit Settings, click the Open and Save tab, then check the box next to _Display HTML files as HTML code instead of formatted text_. While you’re here, if you would like TextEdit to always use plain text by default, choose _Plain text_ under the New Document tab, Format section.
{% endaside %}

Write a sentence or two about yourself. Here’s mine, for example:

```html
My name is Blake. I enjoy making websites and teaching others to do the same.
```

Now save this file. Name it `index.html` and put it in the `my-site` folder you created in step 1.

![A text editor window displaying the content of a file named "index.html." The text reads: "My name is Blake. I enjoy making websites and teaching others to do the same.](/assets/img/zero-to-internet-02.webp)

{% aside 'Note' %}
When making websites it’s essential to see file extensions—the part of the filename that comes after the period. If you don’t see them, here’s how you can get [Windows](https://perma.cc/3LAG-L6YW) or [Mac](https://perma.cc/KYR3-6H3L) to show them.
{% endaside %}

## Step 3. Preview your website

You can open your website by double-clicking `index.html`. It should open in your default browser. Alternatively, you can launch your browser first, click _File_ > _Open File…_, then navigate to your `index.html` file.

You should see your (admittedly plain) website in your browser! Feel free to adjust your text and fix any typos because we’re about to publish this page to the _world_.

Don’t worry about how it looks. We’ll fix that later.

![A browser window displays a simple webpage with black text on a white background. The text reads: "My name is Blake. I enjoy making websites and teaching others to do the same." The webpage URL shown in the address bar is a local file path.](/assets/img/zero-to-internet-03.webp)

## Step 4. Publish your website

There are many options for publishing your website. For our purposes, we need something free, easy, and geared toward individuals instead of businesses. Fortunately, we get just that with [Neocities](https://neocities.org).

{% aside 'Alternate webhosts' %}
Throughout this book, I will use Neocities as an example. But I'd like to mention a handful of alternatives in case one strikes your fancy. Most of these offer an option to drag your website folder onto their webpage to get started with there service.

- **[Netlify Drop](https://app.netlify.com/drop):** More sophisticated than Neocites, but has a drag-and-drop-folder-to-publish feature and gives you more developer-centric features.
- **[static.app](https://static.app/):** I don't have personal experience with this one, but it looks like a straightforward service similar to Netlify Drop. The free tier gives you a subdomain and 1 free website.
- **[Tiiny](https://tiiny.host/):** Offers a similar process as the above services, with support for more formats than just a website. I also don't have personal experience with this service.
- **[CodePen](https://codepen.io/):** CodePen lets you create a website directly from your web browser. It's similar to using a code editor on your computer, but instead, the files live on CodePen. Work on it until you're ready, then publish it to the internet. You get three files/pages for free. And they offer a subscription to bump that limit up much higher.
- ~~**[Yay.boo](https://yay.boo/):** Silly name, effortless website publishing. You just drag and drop a folder, pick a name, and your website is online.~~ Yay.boo is currently not accepting signups. They may be coming back soon.
{% endaside %}

Head over to Neocities and create an account. It’s free. You’ll also need to choose a username/sitename. Your website will ultimately be on a _subdomain_ at `YOURNAME.neocities.org`. I suggest using your real name or an online username if you have one. Or, if you know what you want your page to be about, you could choose something befitting the topic (for example, `dndfanpage`).

Once you’ve created your account, go to your [site’s dashboard](https://neocities.org/dashboard). You’ll see that you have some starting files there. You can ignore them for now. To publish the page you just made on your computer, drag `index.html` from your computer onto your Neocities dashboard. That will replace the `index.html` that’s already there.

![Screenshot of the Neocities dashboard showcasing a website named "My Cool Website" belonging to user blakewatson. The interface shows options for creating a new file, new folder, or uploading files, as well as information about storage usage and site activity.](/assets/img/zero-to-internet-04.webp)

Once you’ve done that, click the link to your site at the top of the dashboard.

Before sharing, copy the address of the page that opens (it should look like `https://YOURNAME.neocities.org/`). Open that address in a private browser window and look for the sentence you wrote in step 2. If you still see the starter page, double-check that you uploaded `index.html` and replaced the starter file. Share the address that shows your new page.

**Congratulations, you just made a website!** 🎉

## Up next

In the next chapter, we’ll add more content to our website and learn about a handful of HTML tags.
