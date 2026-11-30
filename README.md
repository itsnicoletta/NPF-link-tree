# NPF link in bio

Open `index.html` to preview the page locally.

## Publish on GitHub Pages

1. Add `assets/avatar.jpg` and `assets/latest-set.jpg`.
2. Set `og:image` in `index.html` to the full HTTPS URL of the thumbnail, such as `https://YOUR-USERNAME.github.io/YOUR-REPO/assets/latest-set.jpg`, so social crawlers can resolve it.
3. Push the files to your GitHub repository. Under **Settings → Pages**, select **Deploy from a branch**, choose your branch and **/(root)**, then click **Save**. Once the site is live, use the URL shown in Pages settings for your Instagram bio. [GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Update the featured set

Edit the `label` and `href` of the `featured` entry at the top of `index.html`. Replace `assets/latest-set.jpg` for the social preview and push the changes to the publishing branch. If you rename the image, update `og:image`.

## Update the booking email

Edit the two parts of `email` in the `booking` entry, keeping the username and domain separate. The page assembles the address in JavaScript to deter simple source scrapers. Bots that render the page can still read the address.

To switch to the CAPTCHA-protected form, create a Formspree form, verify the booking recipient, and confirm that reCAPTCHA is enabled in the form’s spam protection settings. Replace the `email` property of the `booking` entry with `formAction: 'https://formspree.io/f/YOUR_FORM_ID'`. The form posts to Formspree, which handles CAPTCHA and delivery. [Formspree reCAPTCHA settings](https://help.formspree.io/articles/form-and-project-settings/recaptcha-settings)

## Update the sneak peek

Update `href` with the SoundCloud share link and `embed` with the iframe URL from **Share → Embed**. For an excerpt-only listen, upload the trimmed clip as its own SoundCloud track and use that clip’s two URLs. Anyone who can open the published page can use its private track link.
