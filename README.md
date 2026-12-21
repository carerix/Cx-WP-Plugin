Carerix WordPress Plugin
----------------
## Table of Contents
<a name="table-of-contents"></a>
- **[Getting started](#getting-started)**
  - [Introduction](#introduction)
  - [Your first vacancy on your site (5 steps)](#your-first-vacancy-on-your-site-5-steps)
- **[Installation and connection](#installation-and-connection)**
  - [System Requirements](#system-requirements)
  - [Install the Plugin](#install-the-plugin)
  - [Authorisation of the Plugin](#authorisation-of-the-plugin-for-the-specified-carerix-application)
  - [Email templates](#email-templates)
  - [Configure ApplyURL](#configure-applyurl)
  - [Sync the vacancies](#sync-the-vacancies)
- **[Setting up](#setting-up)**
  - [Sources](#sources)
  - [Medium](#medium)
  - [Extra Mediums](#extra-mediums)
  - [Layout of the vacancy page](#layout-of-the-vacancy-page)
  - [Application Forms](#application-forms)
  - [Job Alert Subscription](#job-alert-subscription)
  - [Newsletter Subscription](#newsletter-subscription)
  - [The page after the activation link](#the-page-after-the-activation-link)
  - [Recruiter photo](#recruiter-photo)
  - [Company logo](#company-logo)
  - [Taxonomies](#taxonomies)
  - [Vacancy overview with search and filters](#vacancy-overview-with-search-and-filters)
  - [Featured vacancies](#featured-vacancies)
- **[Multiple languages](#multiple-languages)**
  - [Multilingual Websites](#multilingual-websites)
  - [Several languages without WPML](#several-languages-without-wpml)
- **[Search engines and tracking](#search-engines-and-tracking)**
  - [Google for Jobs](#google-for-jobs)
  - [Web Analytics](#web-analytics)
  - [Applicant Source Tracking](#applicant-source-tracking)
  - [JavaScript `cx` object for tracking scripts](#javascript-cx-object-for-tracking-scripts)
  - [Create RSS feeds per category](#create-rss-feeds-per-category)
- **[Reference](#reference)**
  - [Shortcodes Reference](#shortcodes-reference)
  - [How to change titles/labels?](#how-to-change-titleslabels)
  - [How to use the 'cxwordpress_post_updated' hook?](#how-to-use-the-cxwordpress_post_updated-hook)
- **[Problems and FAQ](#problems-and-faq)**
  - [Diagnostics](#diagnostics)
  - [FAQ (Frequently Asked Questions)](#faq-frequently-asked-questions)
- **[Support](#support)**
  - [Updating the Plugin](#updating-the-plugin)
  - [Downgrading the Plugin](#downgrading-the-plugin)
  - [Uninstall the Plugin](#uninstall-the-plugin)
  - [Disclaimer](#disclaimer)

# Getting started
## Introduction
<a name="1-introduction"></a>
The Carerix WordPress Plugin shows your Carerix vacancies on your WordPress website. Recruiters publish a vacancy in Carerix, and the plugin puts it on the site and keeps it up to date. When someone applies on your site, the application arrives in Carerix.

Each vacancy is a normal WordPress post. So it follows the design of your theme, works with other plugins and page builders, and can be found by search engines.

### Features
* Your own layout for the vacancy page
* Vacancy overviews with search and filters
* Your own application forms, also for open applications
* Job alert and newsletter signup
* Recruiter photo and company logo from Carerix
* Google for Jobs
* Multilingual websites
* Captcha against spam
* Tracking of where applicants come from
* Diagnostic tools

### Roles & rights
The Carerix WordPress plugin is the connection between the Carerix application and the WordPress website. Therefore there are certain roles/rights for different tasks:
* **Carerix administrator**: Has the administrator user role and is able to manage the Carerix data-tables (e.g. Country table), mediums and email templates.
* **WordPress administrator**: Web builder with rights to manage the settings of WordPress, can install/configure plugins and knows how to create/edit pages (with sidebars). HTML skills are useful.

## Your first vacancy on your site (5 steps)
Two people do this: an administrator of the Carerix application and an administrator of the WordPress website. After step 5 a vacancy from Carerix is on your site, and an application from your site has arrived in Carerix.

### 1. Carerix administrator: create the connection
In Carerix, create a Confidential client under **Identity Access → Clients → New → Confidential**. Step by step: [Confidential client](#confidential-client-recommended).

Then give the WordPress administrator 3 values: the **Client ID**, the **Client Secret** and the **OpenID Configuration URL**. Send the Client Secret safely: it gives access to your Carerix data.

Also set the **ApplyURL**, so links in Carerix emails open your site: `https://yoursite.com/?pub_id=<cx:write value="$publication.publicationID"/>`. More: [Configure ApplyURL](#configure-applyurl).

### 2. Carerix administrator: publish a vacancy
Publish a job to the medium with code `web`:
* the start date of the publication is today or earlier;
* the end date (Publication Basic tab: Last publication date) and the closing date (Publication Admin tab: Closing date) are empty or still in the future.

The job marked as open application doesn't count: it never shows as a vacancy.

### 3. WordPress administrator: install and connect
1. [Install the plugin](#install-the-plugin). Check the [system requirements](#system-requirements) first.
2. Go to **Carerix → Settings**. At **Connection method**, choose **Confidential client (recommended)**.
3. Fill in **Client Secret**, **Client ID** and **OpenID Configuration URL**, and click **Save changes**.

### 4. WordPress administrator: check that the vacancy arrives
After you save, the plugin starts a full sync by itself. Then the vacancy shows:
* under **Posts**, and
* under **Carerix → Help & Diagnostics → Diagnostics**, in **Active job publications in your live Carerix system**.

No vacancy? See [Why don't I see any vacancies?](#why-dont-i-see-any-vacancies)

### 5. WordPress administrator: send a test application
Open the vacancy on your site, click the apply button, fill in the form and send it. The application arrives in Carerix as a match on the publication.

The candidate only gets a confirmation email when the email template `web-confirm` is set up, see [Email templates](#email-templates).

### What's next
That's the whole round trip. Most websites continue with:
* **Application form:** [add or remove fields](#application-forms), change the order of fields and sections, or move a field to another section
* **Open application:** a form for people who want to apply without a specific vacancy, see [`[cx_open_application]`](#cx_open_application)
* **Vacancy page:** change the layout, in the source or in your theme, see [Layout of the vacancy page](#layout-of-the-vacancy-page)
* **Recruiter:** show the [name, contact details, social media links](#recruiter) and [photo](#recruiter-photo) on the vacancy page
* **Vacancy overview:** let visitors search and filter, see [Vacancy overview with search and filters](#vacancy-overview-with-search-and-filters)
* **Job alert:** add a [signup form](#job-alert-subscription) for new vacancies by email
* **Google:** turn on [Google for Jobs](#google-for-jobs) and submit the [vacancy sitemap](#can-i-submit-a-sitemap-to-google-search-console) in Google Search Console

More options:
* [Captcha](#reducing-spam-with-captcha) against spam
* The [URL (slug)](#vacancy-url-slug) of your vacancies
* [Form appearance](#settings-of-a-custom-application-form): Classic or Flexbox layout, labels and address format
* [Additional fields](#featured-vacancies) from Carerix on your vacancies
* Conversion tracking with the [JavaScript `cx` object](#javascript-cx-object-for-tracking-scripts)
* Vacancies in more languages with WPML, see [Multilingual Websites](#multilingual-websites)
* More [medium channels](#extra-mediums), for example for a second flow of vacancies

# Installation and connection
<a name="installation--configuration"></a>

## System Requirements

**Mandatory**:
* Linux with Apache 2.x, NGINX or (Open)LiteSpeed
* WordPress 5.8 or higher
* PHP 8.2 or higher
   * Curl
   * OpenSSL
   * JSON
* MySQL 5+ / MariaDB
* PHP Memory: 256MB recommended (128MB min, 512MB+ for complex sites)

## Install the Plugin
* Make sure the hosting environment meets the technical requirements
* Download the plugin zip from [Releases](https://github.com/carerix/Cx-WP-Plugin/releases)
* Go to **Plugins** → **Add New** → **Upload**
    * Upload the archive you have just saved
    * Click **Install**
* When the upload is completed, click on the **Activate Plugin** link
* Go to the **Settings** → **Permalinks** panel and choose any structure except **Plain**.
* Do NOT put your site URL in the permalinks field. You must use one of the structure tags, or a combination of tags only.
    * Most caching plugins clear a vacancy page by themselves after each sync. If yours keeps showing old vacancy content, exclude the vacancy posts from caching, or try a different caching plugin.
* Check your Administration Panels or WordPress blog to see if the Plugin is working.
* Then [connect the plugin to Carerix](#authorisation-of-the-plugin-for-the-specified-carerix-application).


> [!IMPORTANT]
> ## Authorisation of the Plugin for the specified Carerix application
>
> The plugin needs a connection to your Carerix application. You set it up in WordPress under **Carerix → Settings**, at **Connection method**. There are two ways.
>
> ### Confidential client (recommended)
> Since version 3.4 an admin of the Carerix application can make this connection without help from Carerix support.
>
> 1. In Carerix, go to **Identity Access → Clients → New → Confidential** and fill in:
>    * **Name**: a name you will recognise later, for example your website's address
>    * **Code**: in the format `urn:{vendor}/{unique name}`. The plugin's settings screen suggests one for your website.
>    * **Default scopes**: `urn:cx/xmlapi:data:manage`
>    * **Active**: Yes
>    * **Permission matrix**: leave it empty
> 2. Click **Save**. Carerix shows the **Client Secret** and the **Client ID**. Copy the Client Secret right away: you can't see it again later.
> 3. Back in **Identity Access → Clients**, click the **OpenID Configuration** button. It opens a new tab. Copy the address of that tab, or the `issuer` value on the page.
> 4. In WordPress, fill in **Client Secret**, **Client ID** and **OpenID Configuration URL**, and click **Save changes**.
>
> A new install starts with this method. A site that already uses a token keeps it until you switch.
>
> ### Application name + token (classic)
> Still fully supported, but Carerix is phasing it out. You need the Application name, which is the first part of **applicationname**.carerix.net, and an Application Token. You always get the Application Token from the Carerix helpdesk: [support@carerix.com](mailto:support@carerix.com).


## Email templates
<a name="set-up-carerix"></a>
A Carerix administrator sets up the email templates the plugin uses:

| Email template | Description |
|----------|---------|
| web-confirm  | Confirmation mail to Candidate |
| web-notify | Internal notification email |
| web-dupwarn | Internal notification about a possible duplicate Candidate |
| JobAlert | Job alert emails |
| web-subscribe | Job alert signup confirmation |
| web-subscribe-nl | Newsletter signup confirmation |

## Configure ApplyURL
The ApplyURL is a setting in Carerix, not in the plugin. Carerix uses it to build the link to a vacancy, for example in its email templates. The plugin doesn't read it.

A Carerix administrator sets it under **Maintenance → Settings**, block **Attributes and fields**, field **applyUrl**. It is empty by default. For the plugin, fill in:
```
https://yoursite.com/?pub_id=<cx:write value="$publication.publicationID"/>
```
This results in links like `https://yoursite.com/?pub_id=123`.

In a template, fetch the link with this CxScript:
```
<cx:write value="$activity.toPublication.applyUrl" />
```

What the plugin does with that link:
* It sends the visitor on to the vacancy page.
* It keeps the rest of the link, like UTM codes or [`cx_applysource`](#applicant-source-tracking).
* Add `&apply=true` to open the application form right away: `https://yoursite.com/?pub_id=123&apply=true`
* An unknown or ended publication shows a "nothing found" page.

Vacancies on another medium can get another link, for example to a job board. You do that in the ApplyURL itself, with a condition on the medium code. See [ApplyURL](https://help.carerix.com/en/articles/10357776-applyurl) in the Carerix help center.

### Custom URL in Email Templates
If you don't want to make use of the ApplyURL (for specific variations or additional flexibility for particular cases) and want to create custom links to Publications or Application Forms in your Carerix templates, use this CxScript:
```
<a target="_blank" href="https://yoursite.com/pubid/<cx:write value='$publication.publicationID'/>">View vacancy</a>
```
or
```
<a target="_blank" href="https://yoursite.com/?pub_id=<cx:write value='$publication.publicationID'/>">View vacancy</a>
```
This generates URLs like: `https://yoursite.com/pubid/123` or `https://yoursite.com/?pub_id=123` which will both show the Publication with ID 123 on the website.


Common use cases:
- Job alert emails
- Application confirmation emails
- Newsletters
- Social media posts

## Sync the vacancies
The plugin fetches new and changed vacancies from Carerix every 10 minutes. To fetch them right away, go to **Carerix → Settings** and click **Synchronize new/changed items from Carerix**.

Don't see any vacancies? See [Why don't I see any vacancies?](#why-dont-i-see-any-vacancies) and [Diagnostics](#diagnostics).

# Setting up
<a name="3-settings--usage"></a>

## Sources

A source decides which vacancies come from Carerix and how they look on your site: which Carerix medium channels to fetch, which application form to use, and the title, URL and layout of the vacancy pages. Most sites need one source, which is ready after installation. You find them under **Carerix → Sources**.

> [!TIP]
> Use different medium channels (`web`, `web2`, etc.) to separate vacancy flows, see [Extra Mediums](#extra-mediums)

### Adding New Source
1. Go to **Carerix → Sources**, tab **Jobs**, and click **Add new**
2. Fill in the settings below
3. Click **Save Changes**. The plugin saves the source and syncs its vacancies right away. Keep the page open until it is done.

> [!note]
> When you delete a source, the plugin asks whether to delete its vacancy posts too.

### Source Settings
| Setting | Description |
|-------|-------------|
| Source Name | Name of the source, for yourself |
| Choose Medium Channels for fetching Job Publications | The Carerix medium channels to fetch vacancies from, see [Medium](#medium) |
| Application form to use | The application form for vacancies of this source |
| Create Job Post Title as | `Title` or `Title - Location` |
| Job Post Slug structure | How the URL of a vacancy is built, see [Vacancy URL (slug)](#vacancy-url-slug) |
| Publication Excerpt | Short summary for lists and previews |
| Publication Details Header, Body and Footer | The layout of the vacancy page, see [Layout of the vacancy page](#layout-of-the-vacancy-page) |

Use the [shortcodes](#shortcodes-reference) in combination with HTML to create your own template.

### Vacancy URL (slug)
Choose how the URL of a vacancy is built under **Job Post Slug structure** in the source. Pick a ready-made structure, or choose **Custom Slug Structure** and combine these tags:

| Tag | Value |
|---|---|
| `%jobtitle%` | Job title |
| `%worklocation%` | Work location |
| `%region%` | Region |
| `%country%` | Country |
| `%vacancy_code%` | Vacancy code/number |
| `%vacancy_id%` | Vacancy ID |
| `%publication_id%` | Publication ID |

For example, `%jobtitle%-%worklocation%` gives `junior-business-consultant-london`.

* The WordPress permalink structure (**Settings → Permalinks**) must contain `%postname%`.
* After **Save Changes** the sync also changes the URLs of vacancies that are already on your site. So choose the structure before you share links.

## Medium
Under "Choose Medium Channels for fetching Job Publications" you tick the medium channels this source fetches. The list is read live from your Carerix app:
* Only channels that are **Active** in Carerix are listed.
* A code may only contain letters, digits, underscores and hyphens. A channel with other characters is shown, but you can't tick it.
* The default channel is **.Own website** with code `web`. If you tick nothing, `web` is used.
* Missing a channel? Check in Carerix (**Maintenance → Media**) that it exists and is Active.
* Tick **Publish as HTML** on the medium in Carerix to keep the formatting of the vacancy texts.

The **Medium channel** column on the Sources page shows which channels each source fetches. On a multilingual site it also shows the language of each channel. A channel in red, marked "not active in Carerix", doesn't exist in Carerix or isn't active. Its vacancies won't sync until you set it up in Carerix.

> [!NOTE]
> Use a hyphen in a medium code only for a language, like `web-en`. The plugin reads every hyphen followed by two letters as a language.
> - Correct: `webagency2`
> - Incorrect: `web-agency2`

## Extra Mediums
You can show an extra 'vacancy flow' on the website. For example, a list of ZZP projects or vacancies per establishment, all published to medium 'web2'.

### In Carerix
1. Create a new medium (e.g. `web2`) and set it to Active
2. Publish a test job to the new medium

### In WordPress
1. Go to **Carerix → Sources** and click **Add new**
2. Tick the new channel (e.g. `web2`)
3. Click **Save Changes**

### What Happens
- Plugin creates a new vacancy category named after the medium code (e.g. `web2`)
- Vacancies appear under a new category
- Use WordPress tags/categories to display vacancies


## Layout of the vacancy page
There are two ways to build the vacancy page. Both use the [shortcodes](#shortcodes-reference).

### In the source
Go to **Carerix → Sources**, open the source and edit **Publication Details Header**, **Body** and **Footer** with HTML and shortcodes. Your theme shows the result as the text of the post. This is the easiest way, and each source can have its own layout.

The texts are built during the sync. Click **Save Changes** and wait for the sync to finish to see your change.

### In your theme
Use this when you want full control over the design. Make a template for single posts in your (child) theme, or in a page builder like Elementor or Divi, and place the shortcodes in it. Let the template apply only to posts in the vacancy category, so your news posts keep their own layout.

Changes show right away, without a sync. If your template doesn't show the post content, the layout in the source isn't used. Then also add:
* [`[cx_apply_form]`](#cx_apply_form), for the application form. The form behind `[cx_apply_button]` needs the post content to show.
* [`[cx_google_for_jobs]`](#cx_google_for_jobs), if you use Google for Jobs.

## Application Forms

By default a form named **Default Form** is ready for use. You can edit it, but not delete it. Create a new form if you want a different application form:
1. Each apply form can also be used for different kinds of publications (see the setting **Application form to use** under [Sources](#sources))
2. The **Check and synchronize system tables with Carerix** button checks if fields that use values from the Carerix System are available. For example, if it cannot find any values for the Nationality field, that field will be disabled.
3. Set each field to Visible or Required
4. Change the order with drag and drop, then save the form:
   * **Fields:** drag a field up or down, or to another section. Fields that belong to another field move along with it.
   * **Sections:** drag whole sections in the **Section Order** box on the right.
   * **Start over:** click **Reset Ordering to Plugin Defaults**.
5. Copy and paste the shortcode of the form to the page where you want to use it as an 'Open Application form', for example:
```
[cx_open_application openformid="2"]
```
(Make sure the Open Application in the Carerix system meets all requirements (see [Open Application](https://help.carerix.com/en/articles/2349466-open-application)). By default this is vacancy 1, with a publication marked as Open Application.)

All options: [`[cx_apply_form]`](#cx_apply_form), [`[cx_open_application]`](#cx_open_application) and [`[cx_apply_button]`](#cx_apply_button) in the Shortcodes Reference.


### Settings of a (custom) Application Form
You can create a new form and link it to the desired Job feed source. For each form you can synchronize the fields from Carerix.
Note that you must first save the title of the form before you can synchronize. You can compose each form yourself by (un)checking the appropriate (and/or required) fields.

These settings are for all forms together, under **Carerix → Application Forms → General Forms Settings**:

* CSS layout: **Classic** or **Flexbox**. Flexbox is the recommended one. With Flexbox you can also set the width of each field in the application form.
* Form fields labels style: labels outside the fields, or as placeholders inside them.
* Address format: International / Dutch. For Dutch each field is split into its own form field, while for International the entire address can be inserted in one textarea.
* Agreement link (No agreement link by default):
    * Insert desired text in the “Agreement Label” and “Agreement Text” fields to display the link.
    * Insert a URL to be associated with the agreement text. If the Agreement URL field is filled, it takes precedence over the Agreement text.
* Captcha: see [Reducing spam with Captcha](#reducing-spam-with-captcha)
* Advanced: **Refresh datanodes cache**. If you made a change in the Carerix System to one of the DataNodes used here, you should clean the cache.


### Reducing spam with Captcha
A captcha checks whether a form was filled in by a person and not by a bot. You set it up once for all forms under **Carerix → Application Forms → General Forms Settings**, section **Captcha**.

**1. Choose the forms.** Under "Where to use captcha", tick the forms you want to protect:
* Display Captcha on all (Open) Application Forms
* Display Captcha on all Job Alert Subscribe Forms
* Display Captcha on all Newsletter Subscribe Forms

The first box covers every application form: the one behind the apply button, `[cx_apply_form]` and `[cx_open_application]`. A form without a ticked box has no protection, so check this first when spam comes in.

**2. Choose the engine.** Under "Captcha engine":
* **Internal engine (retype from image)**: the visitor retypes the characters from an image. No account needed. It stops simple bots.
* **Google reCAPTCHA v3 (invisible)**: Google scores each visitor in the background. The visitor sees nothing extra.

Still getting spam with the internal engine? Switch to Google reCAPTCHA v3. It stops more bots, and real applicants don't have to do anything.

**3. Set up Google reCAPTCHA v3.**
1. In Google, create a score-based (v3) key for your website's domain: [Create reCAPTCHA keys for websites](https://cloud.google.com/recaptcha/docs/create-key-website).
2. Copy the keys into **reCAPTCHA Site Key** and **reCAPTCHA Secret Key**.
3. Click **Test reCAPTCHA connection**. It checks the Secret Key with Google. It does not check whether the key belongs to your domain.
4. Click **Save changes**.

**4. Set the threshold.** Google gives every visitor a score from 0.0 (bot) to 1.0 (human). A submission with a score below "Minimum treshold value to consider a user as human" is refused.
* Fill in a value yourself. 0.5 is a good start. When the field is empty, no submission is refused.
* Spam still gets through? Raise it in small steps, for example to 0.7.
* Real applicants get refused? Lower it, for example to 0.4.

> [!NOTE]
> When Google can't be reached or the keys are wrong, the form shows an error and nothing is sent. The reason is in the plugin log when logging is on, see [How to enable logging](#how-to-enable-logging-and-where-is-the-logfile).


### Extension fields: additional fields for the application form
A web builder can add extension fields to the application form in the theme's code. The answers go straight to the candidate or the match in Carerix.

**Beta**: tested and ready to use, but details may still change in a later release. Changes are always in the changelog.

```php
add_filter( 'cxwordpress/v1/applicationform/extension_fields', function ( array $fields ): array {
    $fields['region'] = [
        'type'     => 'select',
        'label'    => [ 'nl' => 'In welke regio wil je werken?', 'en' => 'Which region do you want to work in?' ],
        'options'  => 'carerix',
        'required' => true,
        'after'    => 'lastName',
        'targets'  => [ [ 'to' => 'candidate', 'field' => 'attribute:regio' ] ],
    ];
    return $fields;
} );
```

| Key | What it does |
|---|---|
| `type` | `text`, `email`, `number`, `tel`, `textarea`, `date`, `select`, `radio`, `checkbox` or `checkboxes` (tick any number). |
| `label` | One text, or a text per language: `[ 'nl' => .., 'en' => .. ]`. |
| `options` | For `select`, `radio` and `checkboxes`: your own list `[ value => label ]`, or `'carerix'` for the values of the Carerix list the answer goes to. |
| `required` | `true` or `false` (default). |
| `forms` | `'vacancy'`, `'open'` or `'both'` (default). |
| `after` / `section` | Right after a standard field (`lastName`, `cv`, ...), or at the end of a section. Default: the end of the form. |
| `width` | With the **Flexbox** layout: `full` (1/1, default), `half` (1/2), `third` (1/3) or `twothird` (2/3). Fields that fit together share a row; in a narrow form they get wider by themselves. With the **Classic** layout it does nothing: every field has its own row. |
| `targets` | Where the answer goes: `'to' => 'candidate'` or `'match'`, and `'field'` = a field, or `attribute:<Code>` for an additional field in Carerix. `'write'`: `set` (default), `set_if_empty`, or `prepend_line` for the notes. |

**Notes**
The answers are written after Carerix has accepted the application. When Carerix is busy, the plugin tries again later; after a day the answer goes to the notes instead.
The extension fields are listed, read only, under **Carerix → Application Forms**, when you edit a form.
A field with a mistake is skipped and written to the plugin log. The form keeps working.

**One answer to both the candidate and the match**
Use `'to' => [ 'candidate', 'match' ]`. The additional field needs the same Code on both in Carerix.
- A text field works right away.
- For a list, use the names of the values in your `options`, such as `'Yes' => 'Yes, I do'`, not their ids. Use the name in the default language of your Carerix. When the candidate and the match each have their own list, the ids are different.
- `'options' => 'carerix'` works for one of the two only. Need both? Make two extension fields.

Give every additional field of the candidate its own Code, and do the same for the match. When a Code is used twice, only the last field is used, and the plugin log says so.

## Job Alert Subscription
In WordPress you can show a form for job alerts (vacancy subscription). When candidates sign up they will receive emails in the future containing vacancies that fit their selected criteria: daily by default, or as set with `frequency`.

For the following instructions you need to have Admin rights in Carerix and be familiar with [Carerix Table](https://help.carerix.com/en/articles/1810726) editing.

1. Setup in Carerix: [See Job Alert guide](https://help.carerix.com/en/articles/1954170)
2. Required email templates: `web-subscribe`, `JobAlert`. Without an active `web-subscribe` the form is not shown: the page shows a short instruction instead.
3. Fill in the template part `activateSubscriptionDoneMessage`, otherwise people see a blank page after clicking the activation link. See [The page after the activation link](#the-page-after-the-activation-link).
4. Create a standalone Job Alert Subscription page, use this shortcode on a regular WordPress page (don't forget to edit the parameters). All options: [`[cx_job_alert_subscription]`](#cx_job_alert_subscription).

```
[cx_job_alert_subscription
  confirmation_message="Thank you!"
  confirmation_url="/thank_you/"
  frequency="twiceweekly"
  layout="firstname,lastnameprefix,lastname;
          email:1/1;
          gender:1/3;
          functions:1/2,regions:1/2;"]
```
> [!TIP]
> The layout attribute allows developers to control the visual layout of fields in the [cx_job_alert_subscription] shortcode with widths 1/1, 1/2 or 1/3, or the regular full width.
> Maximum of 3 elements per row. More than 3 elements will fall back to full-width rendering.<BR>
> <BR>
> You need to **enable the Flexbox layout**: <BR>
> `Carerix` → `Application Forms` → `General Forms Settings` → `CSS layout` → `Flexbox layout`

### Form Fields
- Email address
- First/Last name (with prefix)
- Gender
- Country preferences (if multiple available)
- Three region preferences (provinces/counties/departments)
- Two function group preferences with optional business-line selector
- GDPR agreement checkbox
- Captcha, see [Reducing spam with Captcha](#reducing-spam-with-captcha)


### Subscription Process
1. Candidate submits form with job preferences
2. Receives opt-in activation email
3. Clicks activation link to confirm subscription
4. Starts receiving job alerts matching their criteria
5. Can unsubscribe via link in alert emails

### Customizing Job Alert Selection Options
Access Carerix Tables to customize dropdown options for the Job Alert:
1. **Countries** (table: 'Land')
   - Uncheck "not for web" to hide unwanted countries
   - Single enabled country removes dropdown entirely

2. **Business Lines** (table: 'Vakgebied/Business line') 
   - Enable "not for web" for unused business lines
   - Keep "Standard" business line with "not for web" disabled
   
3. **Function Groups** (table: 'functie 0 / function 0')
   - Enable desired groups and connect to business lines
   - Disable "not for web" for groups to display

After modifying tables, clear cache: **Carerix → Application Forms → General Forms Settings → Refresh datanodes cache**


## Newsletter Subscription
In WordPress you can show a signup form for a newsletter in Carerix. Someone who signs up first gets an email, and only becomes a subscriber after clicking the link in it.

For the following instructions you need Admin rights in Carerix.

1. Create the newsletter in Carerix and note its ID.
2. Required email template: `web-subscribe-nl`. Install it via **Maintenance → Templates → Library** and set it to active. Without it the form is not shown: the page shows a short instruction instead, so nobody signs up for an email that can't be sent.
3. Fill in the template part `activateNewsletterDoneMessage`, otherwise people see a blank page after clicking the activation link. See [The page after the activation link](#the-page-after-the-activation-link).
4. Put the shortcode on a regular WordPress page:

```
[cx_newsletter_subscription newsletterID="1"]

[cx_newsletter_subscription newsletterID="1" form-language="en"]
```

All options, including the form language: [`[cx_newsletter_subscription]`](#cx_newsletter_subscription).

The newsletter box on the application form sends the same confirmation email with `web-subscribe-nl`.

### Form Fields
- Email address (required)
- First name
- Last name (required)
- Captcha, see [Reducing spam with Captcha](#reducing-spam-with-captcha)

### Subscription Process
1. Visitor submits the form
2. Receives a confirmation email
3. Clicks the activation link in that email
4. Is now a subscriber of the newsletter

## The page after the activation link
The activation link in both confirmation emails opens a page in Carerix. What that page shows comes from a template part, which you set in **Maintenance → Settings → Template parts**:

| Signup form | When it worked | When it failed |
|---|---|---|
| Job alert | `activateSubscriptionDoneMessage` | `activateSubscriptionFailedMessage` |
| Newsletter | `activateNewsletterDoneMessage` | `activateNewsletterFailedMessage` |

An empty template part gives a blank page, which looks like the signup failed. Fill it in one of two ways.

**Show a message on that page:**
```
Thank you, your subscription is confirmed.
```

**Send the visitor to a page on your own website:**
```
<cx:header name="Refresh" value="0; URL=https://yoursite.com/thank-you/"/>Thank you, your subscription is confirmed.
```


## Recruiter photo
The recruiter who owns a vacancy can have their photo on it. The photo comes from their own profile in Carerix, so they upload it once, in one place. Nobody needs to log into WordPress.

### Switching it on
Go to **Carerix → Settings**, section **Job post settings**, tick **Recruiter photo** and save. It is off by default. It is marked **Beta**: new in 3.4, and it may still change based on feedback.

### Showing the photo
* **Automatically:** if your theme shows the author's picture on a post, it now shows the recruiter's photo there.
* **With a shortcode:** place `[cx_owner_photo]` where you want it in the vacancy template. All options: [`[cx_owner_photo]`](#cx_owner_photo).

Without a photo in Carerix the shortcode shows nothing: no placeholder and no broken image.

### How it stays up to date
The plugin checks for new photos after each sync and once an hour. A new or changed photo shows up shortly after a sync, at the latest within a few hours. A replaced photo replaces the old file, and a photo removed in Carerix is removed from the site.

Photos are copied into your WordPress media library, so they load from your own site. Each photo is made to fit 400 by 400 pixels and saved as JPEG.

### Good to know
* File types: JPEG, PNG, GIF and WebP. An iPhone photo in HEIC format doesn't show; ask the recruiter to upload a JPEG or PNG.
* Files over 8 MB are skipped.
* A transparent background becomes white.
* Only recruiters who own at least one vacancy are checked.
* Switching it off stops new photos. Photos already on the site stay.
* Not supported on a WordPress multisite network.


## Company logo
The logo of the client a vacancy is for can be shown on the vacancy page and sent to Google for Jobs. Recruiters manage it in Carerix. Nobody needs to log into WordPress.

### Switching it on
Go to **Carerix → Settings**, section **Job post settings**, tick **Company logo** and save. It is off by default and marked **Beta**. The first sync after switching it on checks all vacancies, so it takes longer than usual.

### Where the logo comes from in Carerix
The plugin looks for an attachment whose type has the tag **LogoTag**. The name of that type differs per Carerix app, for example "Logo" or "Bedrijfs-logo".
1. **On the job first.** Use this when one vacancy needs another logo than the company, for example for a department or a brand.
2. **Otherwise on the company.** Add the logo once to the company, and every vacancy for that company uses it.

### When a vacancy gets no logo
A logo is only shown when all of these are true:
* the logo was fetched while **Company logo** was on;
* the job is not anonymous in Carerix;
* **Always publish jobs anonymously** (**Carerix → Settings → Google for jobs**) is off.

Otherwise the vacancy shows no logo, on your site and in Google, and the plugin removes the stored file.

The company name `[cx_organization]` only follows the Carerix anonymous setting. The logo is stricter, because a file in the media library can be found even when no page shows it. Want the name hidden too when you publish anonymously? Leave `[cx_organization]` out of your vacancy template.

### Showing the logo
Place `[cx_company_logo]` where you want it in the vacancy template, for example `[cx_company_logo size="medium" class="client-logo"]`. All options: [`[cx_company_logo]`](#cx_company_logo).

Without a logo the shortcode shows nothing.

### In Google for Jobs
With **Enable Google For Jobs support** on, a public vacancy also sends the client's logo to Google. An anonymous vacancy keeps using the replacement name and logo you set under **Carerix → Settings → Google for jobs**. Those never show through `[cx_company_logo]`.

### The image
The logo is copied into your media library and made to fit 600 by 600 pixels. A transparent background stays transparent. For Google the plugin makes a separate copy on white that meets Google's size rules. Your pages keep the original shape.

### Good to know
* File types: Carerix shows JPG, PNG and GIF; the plugin also accepts WebP. Use a transparent or white background.
* At least 112 pixels on the short side looks best in Google.
* The plugin checks for logo changes after each sync and once an hour. A replaced logo replaces the old file, and a removed logo is removed from the site.
* Switching it off stops new logos. Logos already on the site stay.


## Taxonomies

The plugin automatically creates these vacancy taxonomies in WordPress:

| System name | Display name |
|---|---|
| `functiongroups` | Function group |
| `functions` | Function |
| `job-group` | Group job |
| `sector` | Sector |
| `industry` | Industry |
| `worklocation` | Work location |
| `region` | Region |
| `country` | Country |
| `education` | Education |
| `worklevels` | Professional level |
| `procedure` | Procedure |
| `business-line` | Field |
| `employment-contract` | Employment contract |
| `hours-per-week` | Hours per week |
| `min-salary` | Minimum salary |
| `max-salary` | Maximum salary |


Default resources are used to generate the names of the taxonomies. The language applied will follow the language of the plugin.

You can rename the taxonomies. Create a new value for each language to replace the default.

### Empty terms

Since version 3.4, the checkbox **Clean categories at sync** (Carerix → Settings, under *Job post settings*) decides whether the plugin removes terms that no vacancy uses any more.

- **Off:** the plugin removes no categories, locations, functions or other vacancy terms. Their IDs stay the same, so menus and filters that point at them keep working.
- **On:** empty categories are removed at each sync, and other empty vacancy terms every hour. A term with a description, a subcategory or a draft vacancy is kept.

To keep a term the plugin would otherwise remove, use the filter `cxwordpress_clear_taxonomies_delete_term`:

```php
add_filter('cxwordpress_clear_taxonomies_delete_term', function (bool $delete, WP_Term $term) : bool {
    if (get_term_meta($term->term_id, 'image', true)) {
        return false; // keep terms that have an image
    }
    return $delete;
}, 10, 2);
```


## Vacancy overview with search and filters
Vacancies are normal WordPress posts. So you can build an overview with the post list of your theme or page builder, and add filters with a search/filter plugin, like Search & Filter or JetSmartFilters.

1. Make a page with a list of posts, and limit it to the vacancy category. Otherwise your news posts show up too.
2. Add filters on the [taxonomies](#taxonomies), for example `functions`, `region` or `education`. They suit checkboxes and dropdowns.
3. Need a range, like a salary slider? Filter on a custom field (meta key), for example `minSalary` or `maxSalary`. They are only filled when the salary is public in Carerix.
4. Fields you added in Carerix yourself can be used too, see [Additional fields](#featured-vacancies).

The text in the list comes from **Publication Excerpt** in the [source](#source-settings).

## Featured vacancies

You can find the feature in **WordPress Dashboard → Carerix → Settings → Extra vacancy fields**

In the Carerix system extra/additional fields can be added to Jobs and Publications. Tick **"Enable extra vacancy fields"** on the **Extra vacancy fields** tab and save. The information from these custom fields can then be displayed in your vacancies with the [`[cx_extra]`](#vacancy-details) shortcode. You can also use it as options in a "vacancy-listing search & filter" widget.

**Use case:** a "featured/highlighted" vacancy widget to highlight some vacancies. For this, create in Carerix an additional field called "featured on website" (type single checkbox) and attach it to the “Publications entity”.
In Carerix, recruiters can tag preferred publications as “Featured on website”.

The WordPress developer can create a "Featured vacancies section" based on a “vacancy post loop” restricted to the custom-field "featured on website".


# Multiple languages

## Multilingual Websites

### WPML Plugin Multi-Language Setup

#### Prerequisites
- **Required**: WPML plugin (most popular WordPress multilingual plugin)
- Other multi-language plugins like Polylang are not supported
- WPML is a premium plugin but worth the investment

#### WPML Installation & Configuration
1. Install and activate WPML plugin
2. Go to **wp-admin → WPML → Languages**
3. Set your default language (any language works; the example below uses Dutch)
4. Configure as desired for your site needs
5. Go to **WPML → Languages → Edit languages** and verify these languages exist:

| Language | Code | Dutch Translation | English Translation | Locale | hreflang |
|----------|------|-------------------|---------------------|--------|----------|
| Dutch    | nl   | Nederlands        | Dutch               | nl_NL  | nl       |
| English  | en   | Engels            | English             | en_US  | en       |

<img src="https://github.com/user-attachments/assets/cd9604df-2c3c-49e1-a687-c5ba4937cbc1" width="600" height="" />

#### WordPress Cleanup
- Delete all existing vacancy posts and empty trash (important!)

#### Carerix Setup
The default WPML language uses the base medium (usually `web`). Every other language uses the base code plus `-` and the WPML language code, e.g. `web-en` for English or `web-de` for German.
1. Find your base medium code via **Maintenance → Media** (usually "web")
2. For each language other than the default, create a medium `web-XX`, where XX is the WPML language code, and set it to **Active**
3. Copy settings from the base medium but give it a clear name for recruiters


#### Publishing vacancies
<a name="publishing-jobs"></a>
1. **First publication (Dutch)**: Use original medium (e.g., "web")
2. **Additional publication (English)**: 
   - Create extra publication of the same job
   - Use new medium (e.g., "web-en") 
   - **Important**: Ensure publication contains texts in the 2nd language

#### WordPress Sync
1. Go to **Carerix → Sources**, open the source and tick only the base channel (e.g. `web`). The language channels (`web-en`, ...) are fetched automatically for every WPML language.
2. Click **Save Changes**, or go to **Carerix → Settings** and click **"Enforce full sync of all items from Carerix"**
3. In the WordPress posts list, you can see which posts are published in which language

The **Medium channel** column on the Sources page flags a language medium that is missing or not active in Carerix, for example a forgotten `web-en`.

> **Note**: After initial setup, sync happens automatically every 10 minutes.

## Several languages without WPML
Without WPML you can still show vacancies in more than one language, for example a Dutch site with some English vacancies.

1. In Carerix, create a medium per language (e.g. `web-en`), set it to Active, and publish the vacancies in that language to it.
2. In WordPress, tick the channels in a source: `web` and `web-en` together in one source, or one source per language.

Without WPML the vacancy headings (Introduction, Offer, etc.) use the site language, also for a vacancy from `web-en`. The application form follows the site language too. To set the language of a form yourself, use `form-language` (see [Forms](#forms)).


# Search engines and tracking
<a name="4-advanced-features"></a>

## Google for Jobs
Google for Jobs is an enhanced search functionality from Google. It aggregates listings from job boards and vacancy sites and displays them prominently in Google search.

You need to add "structured job posting data" to have your vacancies included in these listings. This information is invisible, so your vacancy pages still look the same. When Google is indexing your site, the structured data is recognized and added to Google for Jobs.

### Overview
Adds structured vacancy data to your pages for Google for Jobs.

### Setup
1. Enable Integration
   - Navigate: `Carerix → Settings → Google for jobs`
   - Check "Enable Google For Jobs support"
   - Save changes

2. Test Implementation
   - Open any vacancy page
   - Use [Google Rich Results Test](https://search.google.com/test/rich-results)
   - Verify "JobPosting" entity appears

### Hiring Organization Config
- Public vacancies: Google gets the client's name, and its logo when [Company logo](#company-logo) is on.
- Anonymous vacancies: Google gets the replacement you set here.
- Navigate: `Carerix → Settings → Google for jobs`, section "Replacement settings for anonymous vacancies/job orders"
- Configure:
  - Hiring organization
  - Hiring organization logo (optional)
- "Always publish jobs anonymously" treats every vacancy as anonymous. It also hides the client logo on your own pages.

### Google for Jobs Shortcode
[`[cx_google_for_jobs]`](#cx_google_for_jobs)

> [!Important]
> Web developers should use the shortcode [cx_google_for_jobs] only if the "Custom Vacancy template" from the Sources is not used in the theme. This happens when theme engines like Divi and Elementor fully render the vacancy pages using cx-shortcodes.


## Web Analytics

Carerix supports advanced web analytics integration and applicant tracking through custom code snippets and URL parameters. This enables precise measurement of candidate sources and the effectiveness of job boards.

### Custom Web Analytics Integration

The Carerix WordPress plugin allows you to embed custom JavaScript code (e.g., Facebook Pixel, Google Analytics) into key sections of your recruitment site:

- **General trackingcode** (applies to all pages)
- **Trackingcode vacancy detail page**
- **Trackingcode vacancy apply page**
- **Trackingcode vacancy thank you page**

### How to Configure
1. Go to: **WordPress Dashboard → Carerix → Settings → Conversion tracking**
2. Add your tracking code snippets into the designated script boxes.

> [!Tip]
> You can test the `cx` object by typing `console.log(cx);` in your browser's developer console on a vacancy page.
> All its functions: [JavaScript `cx` object for tracking scripts](#javascript-cx-object-for-tracking-scripts).

## Applicant Source Tracking

Track and enrich candidate data using URL parameters. It's an addition to URL parameters like Google UTM codes.
When a candidate applies via a custom link, source information is captured and stored in the **Candidate Match file**.

### Supported URL Parameters
When building a tracking URL (for example `?utm_source=LinkedIn&utm_medium=social&utm_campaign=Recruiting+via+LinkedIn&utm_content=first+contact`) you can add these parameters:
- `cx_applysource`
- `cx_applytags`

### Usage Example
```
https://yoursite.com/pubid/123?cx_applysource=Google&cx_applytags=jobboard.nl,region&utm_source=LinkedIn&utm_medium=social&utm_campaign=Recruiting+via+LinkedIn&utm_content=first+contact
```

> [!Note]
> - These values are stored in a 30-day cookie.
> - They are cleared after a successful application.

### Set the source with JavaScript
Go to **WP Admin → Carerix → Settings → Conversion tracking**. You can copy the code examples from that page. `cx` is loaded at the bottom of the page, so use it after the page has loaded. All its functions: [JavaScript `cx` object](#javascript-cx-object-for-tracking-scripts).

- `cx.setApplySource("linkedin")` and `cx.setApplyTags("paid,regionA")` set the source and the tags. An empty value keeps what is stored, except a Google Analytics Client ID: that one is removed.
- `cx.getGaClientIDWithTimestamp()` gives the visitor's own Google Analytics Client ID. It is empty when the visitor refused analytics cookies.

To store the Client ID in the match, put this in "Trackingcode vacancy apply page":
```html
<script>
document.addEventListener("click", function (e) {
  if (e.target.closest("#apply_button")) {
    cx.setApplySource(cx.getGaClientIDWithTimestamp());
  }
}, true);
</script>
```
It replaces a source that came from a link. If the visitor refused analytics cookies, a Client ID stored earlier is removed, and a source from a link stays.

### Match Details in Carerix

Once candidates apply using a tracked URL, their source and tags are visible in the **Match** details within Carerix:

![Match Details - Applicant tracking-oTg](https://github.com/user-attachments/assets/98de8870-55f9-400f-a2a8-114a5f773d9c)

- Fields: `applySource` and `applyTags`
- Location: Within the Match tab (as shown above)
- **Read-only** fields that appear **only when values are present**
---

### Why Use Applicant Source Tracking?
Use `applySource` and `applyTags` to enrich your Matches and take control of your recruitment insights. With this data you can:

- Identify your most effective job boards
- Pinpoint which channels your top candidates come from
- Fine-tune your sourcing strategy for better results

## JavaScript `cx` object for tracking scripts
<a name="cx-module--developer-documentation"></a>
On vacancy pages the plugin loads a small JavaScript object, `cx`. Tracking scripts, like Google Tag Manager, GA4 or a Meta Pixel, can use it to:
* read the vacancy data: publication ID, vacancy ID and title, and the visitor's Google Analytics Client ID;
* read and set the apply source and tags that end up in the Carerix match, see [Applicant Source Tracking](#applicant-source-tracking).

Type `cx.` in the browser console on a vacancy page to see what's there. All functions and examples: [Cx Module – Developer Documentation](https://github.com/carerix/Cx-WP-Plugin/blob/main/Cx%20Module%20%E2%80%93%20Developer%20Documentation.md).

## Create RSS feeds per category
Build an RSS feed for all your vacancies in WordPress or build a Feed for each Category or any tag. Use the built-in feature of WordPress for generating feeds.

Example: Build the feed for **category = marketing** on website:

```
https://yoursite.com/category/marketing/feed
```

This will result in a standard RSS page containing all posts from category "marketing" as generated by the Carerix plugin.


# Reference

## Shortcodes Reference

This list comes from the plugin itself.

You can use the vacancy shortcodes in the Excerpt, Header, Body or Footer of a Source, to build your vacancy template.

### Forms

Forms for applying and signing up. Put them in any page or post.

Click a shortcode to see its options and an example.

<details>
<summary><a name="cx_apply_button"></a><code>[cx_apply_button]</code> &nbsp; Apply button which links to the application form on a separate URL.</summary>

Displays the apply button which links to the application form on a separate URL. Typically, this shortcode is used under the vacancy information.  
To display the application form and avoid a separate application form page, use `[cx_apply_form]` instead.

**Example**

```
[cx_apply_button]
```

</details>

<details>
<summary><a name="cx_apply_form"></a><code>[cx_apply_form]</code> &nbsp; Application form for the current vacancy post.</summary>

Displays the application form for the current vacancy post. Typically use this to display both the vacancy information and application form at the same page.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `form-language` | `default`, `wpml`, `nl`, `fr` | `default` | The language of the form, see **Form language** below. Any other language code works too. |

**Example**

```
[cx_apply_form]
[cx_apply_form form-language="wpml"]
[cx_apply_form form-language="fr"]
```

**Form language**

Add `form-language` to choose the language the form speaks.

| You write | The form speaks |
|---|---|
| nothing, or `default` | The language of the page. With WPML: the language of that vacancy or page. Without WPML: the site language (**Settings → General → Site Language**). |
| `wpml` | The language the visitor is browsing in. Without WPML: the site language. |
| a language code, like `nl` or `fr` | That language, always. |

What changes:

- Labels, hints and error messages of the form.
- Not the choice lists that come from Carerix, like gender and country. Those stay in the language of your Carerix app.

The plugin has texts for `en`, `nl`, `de`, `fr`, `es` and `pl`. Any other code shows English, unless you add your own texts for that language in your child theme.

**Notes**

The form behind the apply button on a vacancy page has no `form-language`. It always speaks the language of the page.

</details>

<details>
<summary><a name="cx_job_alert_subscription"></a><code>[cx_job_alert_subscription]</code> &nbsp; Job alert signup form.</summary>

Displays the job alert signup form.  
After filling in, the subscriber will first receive an email (sent from the Carerix system) with a mandatory confirmation link before the subscription becomes active.

How often each `frequency` value sends the job alert:

| Value | Meaning |
|---|---|
| `daily` | Every day |
| `bidaily` | Every 2 days (Sunday, Tuesday, Thursday, Saturday, Monday, Wednesday, Friday, Sunday...) |
| `tridaily` | Every 3 days (Sunday, Wednesday, Saturday, Tuesday, Friday, Monday, Thursday, Sunday...) |
| `twiceweekly` | Twice a week (Sunday, Wednesday, Sunday...) |
| `weekly` | Once a week (Sunday, Sunday...) |
| `biweekly` | Every 2 weeks (Every Sunday every other week) |
| `monthly` | Once a month (Every first day of the month) |

**Requirements**

Requires an active email template with code `web-subscribe` in the Carerix system ("Confirmation subscription job orders"). Without it, the form is not displayed.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `confirmation_message` | any text | – | A suitable UI message which appears after a successful signup |
| `confirmation_url` | any text | – | Optionally redirect to a specific (relative) URL after a successful signup |
| `frequency` | `daily`, `bidaily`, `tridaily`, `twiceweekly`, `weekly`, `biweekly`, `monthly` | `daily` | Optionally specify a different default time schedule for the subscriber |
| `layout` | any text | – | The order and width of the form fields, like `email:1/1;firstname:1/2,lastname:1/2;functions:1/2,regions:1/2;`. A row ends with `;`, fields in a row are split by `,`. A width is 1/1, 1/2, 1/3 or 2/3; without one, 2 or 3 fields share the row and more than 3 each take the full width. It must hold `email`, `lastname` and `functions`. The widths need the Flexbox layout (*Carerix → Application Forms → General Forms Settings → CSS layout*); the order also works without it. |
| `groupid` | any text | – | Advanced: the ID of a job alert group in Carerix (an item in the Group candidate table). Use it when you have more than one, for example one per language. The plugin sends it along as `nid`. It only works when your `web-subscribe` template puts `nid` in the confirm link, with `<cx:parameter name="nid" value="$activity.toEmployee.transient.nid"/>`. Without `groupid`, Carerix picks the group by its frequency tag. |

**Example**

```
[cx_job_alert_subscription]
[cx_job_alert_subscription confirmation_url="/thank_you/" frequency="weekly"]
```

**Notes**

This form has no `form-language` option.

</details>

<details>
<summary><a name="cx_newsletter_subscription"></a><code>[cx_newsletter_subscription]</code> &nbsp; Newsletter signup form for existing newsletters in the Carerix system.</summary>

Displays a newsletter signup form for existing newsletters in the Carerix system.  
After filling in, the subscriber will first receive an email (sent from the Carerix system) with a mandatory confirmation link before the subscription becomes active.

**Requirements**

Requirements in the Carerix system: a newsletter to subscribe to, and an active email template with code `web-subscribe-nl`. Install it via *Maintenance → Templates → Library*. Without it, the form is not displayed.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `newsletterID` | `x` | required | Set x to the corresponding newsletter ID listed in the Carerix system. |
| `form-language` | `default`, `wpml`, `nl`, `fr` | `default` | The language of the form, see **Form language** below. Any other language code works too. |

**Example**

```
[cx_newsletter_subscription newsletterID="1"]
[cx_newsletter_subscription newsletterID="1" form-language="en"]
```

**Form language**

Add `form-language` to choose the language the form speaks.

| You write | The form speaks |
|---|---|
| nothing, or `default` | The language of the page. With WPML: the language of that vacancy or page. Without WPML: the site language (**Settings → General → Site Language**). |
| `wpml` | The language the visitor is browsing in. Without WPML: the site language. |
| a language code, like `nl` or `fr` | That language, always. |

What changes:

- Labels, hints and error messages of the form.
- Also the confirmation email, but only for people Carerix doesn't know yet. Someone already in Carerix keeps the language on their own record.
- Not the choice lists that come from Carerix, like gender and country. Those stay in the language of your Carerix app.

The plugin has texts for `en`, `nl`, `de`, `fr`, `es` and `pl`. Any other code shows English, unless you add your own texts for that language in your child theme.

</details>

<details>
<summary><a name="cx_open_application"></a><code>[cx_open_application]</code> &nbsp; Application form for an open application.</summary>

Displays the application form for an open application. In *Dashboard->Carerix->Application Forms* you can find the form ID.

**Requirements**

For this functionality to work, in the Carerix system, a published job marked as an "open application" must be present.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `openformid` | `x` | required | Replace x with the application form ID |
| `openpubid` | `y` | – | Optionally force to use a different Carerix publication-ID |
| `form-language` | `default`, `wpml`, `nl`, `fr` | `default` | The language of the form, see **Form language** below. Any other language code works too. |

**Example**

```
[cx_open_application openformid="1"]
[cx_open_application openformid="1" form-language="fr"]
```

**Form language**

Add `form-language` to choose the language the form speaks.

| You write | The form speaks |
|---|---|
| nothing, or `default` | The language of the page. With WPML: the language of that vacancy or page. Without WPML: the site language (**Settings → General → Site Language**). |
| `wpml` | The language the visitor is browsing in. Without WPML: the site language. |
| a language code, like `nl` or `fr` | That language, always. |

What changes:

- Labels, hints and error messages of the form.
- Not the choice lists that come from Carerix, like gender and country. Those stay in the language of your Carerix app.

The plugin has texts for `en`, `nl`, `de`, `fr`, `es` and `pl`. Any other code shows English, unless you add your own texts for that language in your child theme.

</details>

### Vacancy texts

The text sections of the vacancy, as written in Carerix.

Click a shortcode to see its options and an example.

<details>
<summary><a name="cx_application_contact_information"></a><code>[cx_application_contact_information]</code> &nbsp; Person at the client who serves as the first point of contact.</summary>

Displays the person at the client who serves as the first point of contact.  
This is part of the vacancy publication text.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `h4` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `no` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | `yes` | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_application_contact_information heading="h2"]
```

</details>

<details>
<summary><a name="cx_company_information"></a><code>[cx_company_information]</code> &nbsp; Description of the organization and/or department where the vacancy is located.</summary>

Displays the description of the organization and/or department where the vacancy is located.  
This is part of the vacancy publication text.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `h4` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `no` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | `yes` | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_company_information heading="h2"]
```

</details>

<details>
<summary><a name="cx_function_contact_information"></a><code>[cx_function_contact_information]</code> &nbsp; Contact details for the applicant to obtain more information about the position and the organization.</summary>

Displays the contact details for the applicant to obtain more information about the position and the organization.  
This is part of the vacancy publication text.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `h4` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `no` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | `yes` | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_function_contact_information]
```

</details>

<details>
<summary><a name="cx_intro_information"></a><code>[cx_intro_information]</code> &nbsp; Vacancy introduction information.</summary>

Displays the vacancy introduction information.  
This is part of the vacancy publication text.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `h4` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `no` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | `yes` | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_intro_information heading="no"]
```

</details>

<details>
<summary><a name="cx_offer_information"></a><code>[cx_offer_information]</code> &nbsp; What the client or intermediary offers the applicant (e.g. salary, bonus, training opportunities).</summary>

Displays what the client or intermediary offers the applicant (e.g. salary, bonus, training opportunities).  
This is part of the vacancy publication text.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `h4` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `no` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | `yes` | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_offer_information]
```

</details>

<details>
<summary><a name="cx_requirements_information"></a><code>[cx_requirements_information]</code> &nbsp; Description of the requirements for the position.</summary>

Displays the description of the requirements for the position.  
This is part of the vacancy publication text.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `h4` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `no` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | `yes` | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_requirements_information]
```

</details>

<details>
<summary><a name="cx_vacancy_information"></a><code>[cx_vacancy_information]</code> &nbsp; Description of the position.</summary>

Displays the description of the position.  
This is part of the vacancy publication text.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `h4` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `no` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | `yes` | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_vacancy_information]
```

</details>

### Vacancy details

Single facts about the vacancy.

Click a shortcode to see its options and an example.

<details>
<summary><a name="cx_apply_until"></a><code>[cx_apply_until]</code> &nbsp; Final application date in the general WordPress format setting or a custom format.</summary>

Displays the final application date in the general WordPress format setting or a custom format.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `dateformat` | `d,j,S,l,D,m,n,F,M,Y,y` ([formats](https://wordpress.org/documentation/article/customize-date-and-time-format/)) | – | Shows the date in a specific format instead of the default WordPress setting |

**Example**

```
[cx_apply_until]
```

</details>

<details>
<summary><a name="cx_company_logo"></a><code>[cx_company_logo]</code> &nbsp; Logo of the client the vacancy is for, from Carerix.</summary>

Displays the client's logo for the vacancy, taken from the attachment in Carerix whose type has the tag "LogoTag" (its name differs per Carerix app, for example "Logo" or "Bedrijfs-logo"): the vacancy's own logo, or its company's when the vacancy has none.  
The logo is copied into your media library, so it is served from your own site.  
Outputs nothing on an anonymous vacancy, when "Always publish jobs anonymously" is on, or when there is no logo.

**Requirements**

This requires "Company logo" to be switched on under Carerix → Settings.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `size` | `thumbnail`, `medium`, `large`, `full` | `medium` | Any registered WordPress image size |
| `class` | any text | – | Extra CSS class on the &lt;img&gt; |
| `alt` | any text | – | Alt text; defaults to the company name |
| `raw` | `yes`, `no` | `no` | Use `yes` to output only the URL, for placing inside your own &lt;img src=""&gt; |

**Example**

```
[cx_company_logo size="medium" class="client-logo"]
<img src="[cx_company_logo raw='yes']" alt="Our client">
```

</details>

<details>
<summary><a name="cx_country"></a><code>[cx_country]</code> &nbsp; Country or countries of the vacancy.</summary>

Displays the country or countries of the vacancy.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `separator` | any text | `, ` | Separate each country by a comma or another character. |
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_country]
```

</details>

<details>
<summary><a name="cx_education"></a><code>[cx_education]</code> &nbsp; Educational requirements of the vacancy.</summary>

Displays the educational requirements of the vacancy.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `separator` | any text | `, ` | Separate each education by a comma or another character. |
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_education]
```

</details>

<details>
<summary><a name="cx_employment"></a><code>[cx_employment]</code> &nbsp; Contract type of employment, e.g. Temporary contract.</summary>

Displays the contract type of employment, e.g. Temporary contract.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_employment]
```

</details>

<details>
<summary><a name="cx_end_date"></a><code>[cx_end_date]</code> &nbsp; Publication end date.</summary>

Displays the publication end date. Please consider using `[cx_apply_until]` if you want to show the date of the final day applicants can apply.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `h4` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `no` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| `dateformat` | `d,j,S,l,D,m,n,F,M,Y,y` ([formats](https://wordpress.org/documentation/article/customize-date-and-time-format/)) | – | Shows the date in a specific format instead of the default WordPress setting |
| ~~`label`~~ | `yes`, `no` | `yes` | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_end_date label="no" raw="no" container="span"]
[cx_end_date raw="yes"]
```

`[cx_end_date label="no" raw="no" container="span"]`: nicely date formatted  
`[cx_end_date raw="yes"]`: raw ODBC date

</details>

<details>
<summary><a name="cx_extra"></a><code>[cx_extra]</code> &nbsp; Extra/additional field that is activated in jobs or publications in the Carerix system.</summary>

Displays an extra/additional field that is activated in jobs or publications in the Carerix system.

**Requirements**

This is an advanced feature. Prepared configuration in the Carerix system is required. In the settings of this plugin extra/additional field support must be enabled.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `field` | `yourcarerixfieldcode` | required | The configured code (ID) of the field to identify it in the Carerix system |
| `separator` | any text | `, ` | Separate each item by a comma or another character. Useful for outputting multiple entries like checkboxes |
| `type` | `string`, `date` | `string` | Formats a date field as configured in the general WordPress settings |
| `dateformat` | `d,j,S,l,D,m,n,F,M,Y,y` ([formats](https://wordpress.org/documentation/article/customize-date-and-time-format/)) | – | Shows the date in a specific format instead of the default WordPress setting |

**Example**

```
[cx_extra field="coffee_preference"]
[cx_extra field="coffee_purchase_date" type="date"]
```

</details>

<details>
<summary><a name="cx_field"></a><code>[cx_field]</code> &nbsp; Field (area of expertise) of the vacancy.</summary>

Displays the field (area of expertise) of the vacancy.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_field]
```

</details>

<details>
<summary><a name="cx_function_group"></a><code>[cx_function_group]</code> &nbsp; Function group of the vacancy, for example "ICT professionals."</summary>

Function group of the vacancy, for example "ICT professionals."

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_function_group]
```

</details>

<details>
<summary><a name="cx_function_position"></a><code>[cx_function_position]</code> &nbsp; The position within the function group to which the vacancy belongs, for example "Network administrator" from the group "ICT professionals".</summary>

The position within the function group to which the vacancy belongs, for example "Network administrator" from the group "ICT professionals".

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_function_position]
```

</details>

<details>
<summary><a name="cx_hours_per_week"></a><code>[cx_hours_per_week]</code> &nbsp; Working hours per week.</summary>

Displays the working hours per week.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_hours_per_week]
```

</details>

<details>
<summary><a name="cx_industry"></a><code>[cx_industry]</code> &nbsp; Industry of the vacancy, e.g. <i>Accountancy</i> (as part of the sector <i>Business services</i>).</summary>

Displays the industry of the vacancy, e.g. *Accountancy* (as part of the sector *Business services*).

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_industry]
```

</details>

<details>
<summary><a name="cx_job_end_date"></a><code>[cx_job_end_date]</code> &nbsp; Date of the last working day of the employee.</summary>

Displays the date of the last working day of the employee. Field in Carerix: Job -> Administration -> End Date.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `h4` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `no` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| `dateformat` | `d,j,S,l,D,m,n,F,M,Y,y` ([formats](https://wordpress.org/documentation/article/customize-date-and-time-format/)) | – | Shows the date in a specific format instead of the default WordPress setting |
| ~~`label`~~ | `yes`, `no` | `yes` | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_job_end_date label="no" container="span"]
[cx_job_end_date dateformat="F Y"]
[cx_job_end_date raw="yes"]
```

`[cx_job_end_date label="no" container="span"]`: nicely date formatted  
`[cx_job_end_date dateformat="F Y"]`: date formatted as month and year  
`[cx_job_end_date raw="yes"]`: raw ODBC date

</details>

<details>
<summary><a name="cx_job_group"></a><code>[cx_job_group]</code> &nbsp; Group(s) the vacancy is assigned to.</summary>

Displays the group(s) the vacancy is assigned to. Don't confuse this one with [cx_function_group]. Groups are free to be defined in the Carerix system. A useful group for website purposes is *top vacancies* to use for a vacancy carousel.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `separator` | any text | `, ` | Separate each group by a comma or another character. |
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_job_group]
```

</details>

<details>
<summary><a name="cx_job_start_date"></a><code>[cx_job_start_date]</code> &nbsp; Date of the first working day of the employee.</summary>

Displays the date of the first working day of the employee. Field in Carerix: Job -> Administration -> Start Date.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `h4` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `no` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| `dateformat` | `d,j,S,l,D,m,n,F,M,Y,y` ([formats](https://wordpress.org/documentation/article/customize-date-and-time-format/)) | – | Shows the date in a specific format instead of the default WordPress setting |
| ~~`label`~~ | `yes`, `no` | `yes` | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_job_start_date label="no" container="span"]
[cx_job_start_date dateformat="F Y"]
[cx_job_start_date raw="yes"]
```

`[cx_job_start_date label="no" container="span"]`: nicely date formatted  
`[cx_job_start_date dateformat="F Y"]`: date formatted as month and year  
`[cx_job_start_date raw="yes"]`: raw ODBC date

</details>

<details>
<summary><a name="cx_job_title"></a><code>[cx_job_title]</code> &nbsp; Job title of the vacancy.</summary>

Displays the job title of the vacancy.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_job_title]
```

</details>

<details>
<summary><a name="cx_medium"></a><code>[cx_medium]</code> &nbsp; Medium code of the Carerix publication of the vacancy post.</summary>

Displays medium code of the Carerix publication of the vacancy post.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `type` | `code` | `code` | Uses the medium code, other options reserved for future changes |

**Example**

```
[cx_medium]
```

</details>

<details>
<summary><a name="cx_office_name"></a><code>[cx_office_name]</code> &nbsp; Office name (agency) which is connected to the vacancy.</summary>

Displays the office name (agency) which is connected to the vacancy.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_office_name]
```

</details>

<details>
<summary><a name="cx_organization"></a><code>[cx_organization]</code> &nbsp; Organization/company name of the vacancy.</summary>

Displays the organization/company name of the vacancy.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_organization]
```

</details>

<details>
<summary><a name="cx_procedure"></a><code>[cx_procedure]</code> &nbsp; Hiring procedure of the vacancy, e.g. Recruitment &amp; Selection or Secondment.</summary>

Displays the hiring procedure of the vacancy, e.g. Recruitment &amp; Selection or Secondment.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_procedure]
```

</details>

<details>
<summary><a name="cx_procedure_category"></a><code>[cx_procedure_category]</code> &nbsp; Category of the hiring procedure of the vacancy, e.g. Temporary work for procedure Secondment.</summary>

Displays the category of the hiring procedure of the vacancy, e.g. Temporary work for procedure Secondment.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_procedure_category]
```

</details>

<details>
<summary><a name="cx_professional_level"></a><code>[cx_professional_level]</code> &nbsp; Required professional level.</summary>

Displays the required professional level.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_professional_level]
```

</details>

<details>
<summary><a name="cx_publication_id"></a><code>[cx_publication_id]</code> &nbsp; Carerix publication ID of the current vacancy post.</summary>

Displays the Carerix publication ID of the current vacancy post.

**Example**

```
[cx_publication_id]
```

</details>

<details>
<summary><a name="cx_region"></a><code>[cx_region]</code> &nbsp; Region or regions of the vacancy.</summary>

Displays the region or regions of the vacancy.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `separator` | any text | `, ` | Separate each region by a comma or another character. |
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_region]
```

</details>

<details>
<summary><a name="cx_required_drivinglicense"></a><code>[cx_required_drivinglicense]</code> &nbsp; Driving license requirement</summary>

Displays the driving license requirement.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_required_drivinglicense]
```

</details>

<details>
<summary><a name="cx_required_experience"></a><code>[cx_required_experience]</code> &nbsp; Required experience (expressed in time).</summary>

Displays the required experience (expressed in time).

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_required_experience]
```

</details>

<details>
<summary><a name="cx_salary"></a><code>[cx_salary]</code> &nbsp; Salary range.</summary>

Displays the salary range.

**Requirements**

In the Carerix system the "publish salary" checkbox must be checked.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `show` | `c`, `s`, `u`, `cs`, `csu` | `cs` | Include these elements, c=currency, s=salary (range), u=(period) unit |
| `raw` | `yes`, `no` | `no` | Render as (un)formatted text |

**Example**

```
[cx_salary]
[cx_salary show="csu"]
[cx_salary show="s"]
[cx_salary show="c" raw="yes"]
```

`[cx_salary]`: e.g. € 2000-2500  
`[cx_salary show="csu"]`: e.g. € 2000-2500 per month  
`[cx_salary show="s"]`: e.g. 2000-2500  
`[cx_salary show="c" raw="yes"]`: e.g. EUR

</details>

<details>
<summary><a name="cx_sector"></a><code>[cx_sector]</code> &nbsp; Sector of the vacancy, e.g. Health care.</summary>

Displays the sector of the vacancy, e.g. Health care.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_sector]
```

</details>

<details>
<summary><a name="cx_vacancy_code"></a><code>[cx_vacancy_code]</code> &nbsp; Either the vacancy reference code or the vacancy ID.</summary>

Displays either the vacancy reference code or the vacancy ID. The reference code can be manually set in the Carerix system, but defaults to the (autogenerated) vacancy ID aka "vacancy number".

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `type` | `code`, `id` | `code` | Use the reference code or the ID |

**Example**

```
[cx_vacancy_code]
```

</details>

<details>
<summary><a name="cx_vacancy_status"></a><code>[cx_vacancy_status]</code> &nbsp; Vacancy status like Lead, New, Active, Filled, On hold, Filled by others, Cancelled, Returned</summary>

Displays the vacancy status like Lead, New, Active, Filled, On hold, Filled by others, Cancelled, Returned

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `type` | `label`, `classification` | `label` | Use label or technical classification tag |

**Example**

```
[cx_vacancy_status]
[cx_vacancy_status type="classification"]
```

</details>

<details>
<summary><a name="cx_work_location"></a><code>[cx_work_location]</code> &nbsp; Work location of the vacancy.</summary>

Displays the work location of the vacancy.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_work_location]
```

</details>

<details>
<summary><a name="cx_work_postal_code"></a><code>[cx_work_postal_code]</code> &nbsp; Postal code of the work location.</summary>

Displays the postal code of the work location. It's empty if the job is set to anonymous in the Carerix system.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `heading` | `h1` to `h6`, `div`, `span`, `no` | `no` | Use particular heading tag or hide it |
| `content` | `yes`, `no` | `yes` | Display the paragraph content |
| `container` | `div`, `span` | `div` | Wrap output in a div or span tag |
| `class` | any text | – | Use specific css class for the heading and the content |
| `raw` | `yes`, `no` | `yes` | Set to yes to render only the content. The heading still shows, unless you add `heading="no"` |
| ~~`label`~~ | `yes`, `no` | – | (deprecated) show heading tag above the content |
| ~~`quotes`~~ | `double`, `single` | `double` | (deprecated) how to embed the heading tag attributes |

**Example**

```
[cx_work_postal_code]
```

</details>

<details>
<summary><a name="cx_workplace_type"></a><code>[cx_workplace_type]</code> &nbsp; Workplace type, e.g. <i>Remote</i>, <i>On site</i> or <i>Hybrid</i></summary>

Displays the workplace type, e.g. *Remote*, *On site* or *Hybrid*

**Example**

```
[cx_workplace_type]
```

</details>

### Recruiter

The recruiter who owns the publication in Carerix.

Click a shortcode to see its options and an example.

<details>
<summary><a name="cx_owner_emailaddressbusiness"></a><code>[cx_owner_emailaddressbusiness]</code> &nbsp; Business email address of the owner/recruiter of the vacancy post.</summary>

Displays the business email address of the owner/recruiter of the vacancy post (i.e., the Carerix publication).

**Example**

```
[cx_owner_emailaddressbusiness]
```

</details>

<details>
<summary><a name="cx_owner_jobtitle"></a><code>[cx_owner_jobtitle]</code> &nbsp; Job title of the owner/recruiter of the vacancy post.</summary>

Displays the job title of the owner/recruiter of the vacancy post (i.e., the Carerix publication).

**Example**

```
[cx_owner_jobtitle]
```

</details>

<details>
<summary><a name="cx_owner_mobilenumberbusiness"></a><code>[cx_owner_mobilenumberbusiness]</code> &nbsp; Business mobile phone number of the owner/recruiter of the vacancy post.</summary>

Displays the business mobile phone number of the owner/recruiter of the vacancy post (i.e., the Carerix publication).

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `type` | `label`, `link` | `label` | Use `link` for a cleaned-up, digits-only tel: link URL |

**Example**

```
<a href="[cx_owner_mobilenumberbusiness type='link']">[cx_owner_mobilenumberbusiness]</a>
```

`<a href="[cx_owner_mobilenumberbusiness type='link']">[cx_owner_mobilenumberbusiness]</a>`: This will display something like: &lt;a href="tel:+31612345678"&gt;+31 6123 45 678&lt;/a&gt;

</details>

<details>
<summary><a name="cx_owner_name"></a><code>[cx_owner_name]</code> &nbsp; "less formal name" of the owner/recruiter of the vacancy post.</summary>

Displays the "less formal name" of the owner/recruiter of the vacancy post (i.e., the Carerix publication).

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `type` | `name`, `id` | `name` | Use `id` for the Carerix user ID |

**Example**

```
[cx_owner_name]
```

</details>

<details>
<summary><a name="cx_owner_phonenumberbusiness"></a><code>[cx_owner_phonenumberbusiness]</code> &nbsp; Business phone number of the owner/recruiter of the vacancy post.</summary>

Displays the business phone number of the owner/recruiter of the vacancy post (i.e., the Carerix publication).

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `type` | `label`, `link` | `label` | Use `link` for a cleaned-up, digits-only tel: link URL |

**Example**

```
<a href="[cx_owner_phonenumberbusiness type='link']">[cx_owner_phonenumberbusiness]</a>
```

`<a href="[cx_owner_phonenumberbusiness type='link']">[cx_owner_phonenumberbusiness]</a>`: This will display something like: &lt;a href="tel:+31612345678"&gt;+31 6123 45 678&lt;/a&gt;

</details>

<details>
<summary><a name="cx_owner_photo"></a><code>[cx_owner_photo]</code> &nbsp; Photo of the owner/recruiter of the vacancy post, taken from their Carerix profile.</summary>

Displays the photo of the owner/recruiter of the vacancy post, taken from their Carerix profile.  
The photo is copied into your media library, so it is served from your own site.  
If the recruiter has no photo in Carerix, this shortcode outputs nothing at all.

**Requirements**

This requires "Recruiter photo" to be switched on under Carerix → Settings.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `size` | `thumbnail`, `medium`, `large`, `full` | `thumbnail` | Any registered WordPress image size |
| `class` | any text | – | Extra CSS class on the &lt;img&gt; |
| `alt` | any text | – | Alt text; defaults to the recruiter's name |
| `raw` | `yes`, `no` | `no` | Use `yes` to output only the URL, for placing inside your own &lt;img src=""&gt; |

**Example**

```
[cx_owner_photo size="medium" class="recruiter-portrait"]
<img src="[cx_owner_photo raw='yes']" alt="Your recruiter">
```

</details>

<details>
<summary><a name="cx_owner_promotext"></a><code>[cx_owner_promotext]</code> &nbsp; Promotional text of the owner/recruiter of the vacancy post.</summary>

Displays the promotional text of the owner/recruiter of the vacancy post (i.e., the Carerix publication).

**Example**

```
[cx_owner_promotext]
```

</details>

<details>
<summary><a name="cx_owner_url"></a><code>[cx_owner_url]</code> &nbsp; Personal (social media) URL of the owner/recruiter of the vacancy post.</summary>

Displays a personal (social media) URL of the owner/recruiter of the vacancy post (i.e., the Carerix publication).  
To ensure this works, make sure that in your Carerix system, the URL types (such as `UrlLinkedInTag`) are assigned in the "Label URL" table. Additionally, all recruiters publishing vacancies to this site should verify that their account profiles in Carerix are up to date with their (social) URLs.  
If you do not have sufficient privileges to make these changes, ask your Carerix administrator for assistance.

**Options**

| Option | Values | Default | What it does |
|---|---|---|---|
| `ref` | `UrlLinkedInTag`, `UrlXTag`, `UrlFacebookTag`, `UrlYouTubeTag`, `UrlWebsiteTag`, `UrlTiktokTag`, `UrlInstagramTag`, `UrlXingTag`, `UrlPinterestTag` | required | Option 1 (preferred): choice of URL type |
| `ref` | `code-field` | required | Option 2: based on the code-field of the "Label URL" table. **Note that if you fill in the code field in your Carerix system, options 1 and 3 are ignored!** |
| `ref` | `label-field` | required | Option 3: based on the label-field entry in the "Label URL" table. However, this option is discouraged because it may lead to unexpected outcomes when labels are changed. |

**Example**

```
[cx_owner_url ref="UrlLinkedInTag"]
```

</details>

### Other

Click a shortcode to see its options and an example.

<details>
<summary><a name="cx_google_for_jobs"></a><code>[cx_google_for_jobs]</code> &nbsp; Forcefully generates JobPosting structured data as application/ld+json script.</summary>

Forcefully generates JobPosting structured data as application/ld+json script. Only use this shortcode if you are *completely* overriding WordPress single-post templates. This may be the case when using page builders like Elementor or Divi to display the vacancy information pages.

**Example**

```
[cx_google_for_jobs]
```

</details>

### Deprecated shortcodes

These still work for now, but will be removed. Don't use them in new pages.

- `[cx_print_link]`
- `[cx_rss_for_all]`
- `[cx_rss_for_category]`
- `[cx_social_icons]`
- `[cx_vacancy_number]`

### Removed shortcodes

These no longer work. Remove them from your pages.

- `[cx_brief_section]`
- `[cx_campaign]`
- `[cx_job_alert_subscription_link]`
- `[cx_login_form]`

## How to change titles/labels?

The idea is to override portions of the plugin's language file within your own child theme. That way you are sure the language modifications aren't reverted when a new plugin version is released. You need web developer skills to do this. 

In this example we will change the heading text “Introductie” (introduction) which appears in the vacancy texts. We assume you've set the WordPress site language to Dutch and have the site running in a child theme.

**1. Create a blank PHP-file called**

`nl-NL.resources.php`

in `{WORDPRESS-ROOT}/wp-content/themes/your-child-theme/CxWordpress/assets/resources/` Change your-child-theme to your child theme directory name and create the subdirectories (CxWordpress/assets/resources) if needed.

**2. Edit the new file**

`nl-NL.resources.php` as follows:
```
;<?php die()?>

[CxPortal.message.field]
introduction = "Intro (formerly Introductie)"
requirements = "Wat neem jij mee? (formerly Functie-eisen)"
offer = "Wat bieden wij? (formerly Aanbod)"
organization = "Over deze werkgever (formerly Organisatie)"
function = "Wat ga je doen? (formerly Functie)"
information = "Meer informatie (formerly Inlichtingen)"
application = "Solliciteren bij (formerly Sollicitatie)"
closingDate = "Sluitingsdatum (formerly Sluitdatum)"

[general.button]
apply = "Versturen (formerly Solliciteren)"
```
**3. Do a full sync from Carerix to regenerate the vacancy posts**

**WordPress Dashboard** → **Carerix** → **Settings** → **Button** “Enforce full sync of all items from Carerix”

> [!Note]
> Our new file nl-NL.resources.php is based on {WORDPRESS-ROOT}/wp-content/plugins/CxWordpress/assets/resources/nl-NL.resources.php. You can copy all desired elements from there to your own resource file.
> Each section of language elements starts with a section heading [xxxxxxx] (recognized by the brackets).

## How to use the 'cxwordpress_post_updated' hook?
<!-- waar hoort dit thuis? Wanneer of voor wie is dit nuttig? -->

With this hook you can apply changes to a vacancy post when it is created or updated, so it fits your site/theme better. It's useful to apply changes in text formatting or post-statuses.

```
function my_cx_post_preparation(array $postids, array $data, array $cxfields ) {
  $post_id = (int) $postids[0]; // First item is the WP post ID
  $post_data_v1 = $data[0]; // The original data that the CX WP plugin has saved/updated
  $_post = get_post( $post_id ); // Another way to access the post data
  $post_cxfields = $cxfields[0]; // First item holds an associative array of retrieved (raw) CX fields
  $pub_id = get_post_meta($post_id, 'guid', true); // CX publication ID
  
  
  // Example to retrieve some specific CX fields
  $cx_requirements = get_post_meta($post_id, 'requirementsInformation', true);
  $cx_function_group = get_the_terms($post_id, "functiongroups")[0]->name ?? "";
  $cx_function_name = get_the_terms($post_id, "functions")[0]->name ?? "";
  $cx_min_salary = $post_cxfields['minSalary'] + 0;
  $cx_max_salary = $post_cxfields['maxSalary'] + 0;
  $cx_period_salary = $post_cxfields['salaryPeriodClassification']; // HourTag = per hour, MonthTag = per month, etc.
 

  // Example to update the post content
  $_post ->post_content = "<h1>Hook `cxwordpress_post_updated` altered this post contents!</h1>" . $_post ->post_content;
  wp_update_post( $_post ); // Update post

  
  // Example to set post meta info. This is specifically for posts in the Divi theme. Note "_et" is an abbreviation for Elegant Themes.
  update_post_meta( $post_id, '_et_pb_page_layout', 'et_full_width_page'); // force Divi post as a full width page
  update_post_meta( $post_id, '_et_pb_show_title', 'off'); // turn Divi post titles off
 

  // Clean cache  
  wp_cache_delete( $post_id, 'posts' );
}

// Add the hook with priority 10 and accepting 3 arguments
add_action( 'cxwordpress_post_updated', 'my_cx_post_preparation', 10, 3);

```
<!--
## 🔴 Checken: 
-->
# Problems and FAQ

## Diagnostics

The vacancy sync runs over the REST API. The diagnostics tool (**WordPress Dashboard** → **Carerix** → **Help & Diagnostics** → **Diagnostics**) will help you find possible inconsistencies between published vacancies in your Carerix system and the vacancies that are retrieved by your WordPress site.

You can review the 'active job publications' but also the available 'medium codes'.
* General plugin (version) information (Active mediums, Open application found, etc)
* Active job publications (live in Carerix and should be on your site, with Pub ID, Title, start date, Visibility sensitive data)
* Available mediums (in Carerix)

<a name="5-faq-frequently-asked-questions"></a>
## FAQ (Frequently Asked Questions)

### How do I get the Application Name and Token?
You only need these for the classic connection. The recommended Confidential client doesn't use them, see [Authorisation of the Plugin](#authorisation-of-the-plugin-for-the-specified-carerix-application).
* Application name is the first part of the customer's application: `applicationname.carerix.net`
* For the Application Token see: [Application name + token](#application-name--token-classic)

### Why don't I see any vacancies?
Vacancies are shown under these conditions (check them as Carerix administrator):
* The medium code of the publication is `web`, or a code that a source in the plugin uses.
* The start date of the publication is today or earlier.
* The end date (Publication Basic tab: Last publication date) and the closing date (Publication Admin tab: Closing date) are empty or still in the future.
* The job is not deleted and is not the open application.

The job's own start and end date don't matter.

Check which publications should be on your site in the diagnostics tool (**WordPress Dashboard** → **Carerix** → **Help & Diagnostics** → **Diagnostics**), and compare that list with **Posts**.


### Can I edit the vacancy posts?
<a name="can-i-edit-the-job-posts"></a>
Yes and No: You can manually add a Featured Image (open the vacancy post and add Featured image). Be aware that manual changes in the vacancy post texts are overwritten by the next vacancy sync. The featured image is not part of the sync, so it won't be removed.
You can check by forcing a manual sync: Located in **WordPress → Dashboard → Carerix → Settings → Tab Settings → Button** '**Synchronize new/changed items from Carerix**'.

### Can I show a featured image in a vacancy post?
Yes, you can manually add a Featured Image. Simply open the vacancy post and add Featured image. You need editing rights in WordPress. 
Be aware that manual changes in the vacancy post texts are overwritten by the next vacancy sync, but as the featured image is not part of vacancy syncs it won't be removed.

### Can I show the application form below the vacancy texts?
Yes, go to **WordPress Dashboard** → **Carerix** → **Sources**
In the 'Publication Details Header/Body/Footer' (or in the Header or Body) of a source, you can use HTML and Shortcodes to build your own template. 
For example use the shortcode `[cx_apply_form]` (instead of `[cx_apply_button]` which generates a button) in the Publication Details Footer.

### Can I add an image within the paragraphs of the vacancy texts?
Yes, you can add HTML or a shortcode in the publication text in the Carerix application. 
Be aware that the Carerix user would need a little bit of HTML experience to add this to the publication text.
1. In the Carerix application open the publication text where you want to add the image
2. Switch the editor to HTML mode
3. Insert the HTML-image-tag in the HTML source code. For example:
``<img src="https://carerix.com/.../carerix-logo.png" alt="ALT Text" />``
4. Save the changes
5. Sync the WordPress plugin on the website

### Can I add a YouTube video in the vacancy text?
Yes, you can add HTML or a shortcode in the publication text in the Carerix application:
use for example: 
* ``https://www.youtube.com/watch?v=4bUS0k5L6v8`` 
* or a shortcode like `[embed width="600px"]https://www.youtube.com/watch?v=4bUS0k5L6v8[/embed]`

### It seems as if one or more vacancies do not sync?
<a name="it-seems-as-if-one-or-more-jobs-do-not-sync"></a>
Perhaps you have moved vacancy posts to the trash. Remove them permanently from the trash. After synchronization, they are recreated again and will be visible.

Make sure to do a full sync by clicking on the “**Enforce full sync of all items from Carerix**” button.

### A Carerix notice says that vacancies are still on this website
The plugin removes vacancies that are no longer live in Carerix. To be safe, it stops in two situations and shows a notice:
* **Many vacancies at once** (more than 10, or 10% when that is more): check if the number is right. Then click “**Enforce full sync of all items from Carerix**” to remove them.
* **No live vacancies in Carerix for a medium channel:** nothing is removed, also not by a full sync. Check the publications in Carerix. Is it right that there are none? Then delete the posts yourself under **Posts**.

Vacancies that ended or were deleted in Carerix are always removed at the next sync.

### Can I create a custom text confirmation or confirmation page?
Yes, follow these steps:
1. Go to **WordPress Dashboard** → **Carerix** → **Application Forms** and open the desired form
2. Under **Successfully Applied Message** choose one of:
   * **Notification message in top of screen (Default)**
   * **WordPress Page**: pick a page, or enter a URL
   * **Custom confirmation message**: your own text

### Can I monitor conversions with Google Analytics?
Yes, absolutely:
* Make sure the Google Analytics (page) tracker code is already present for all site pages
* Create a specific WordPress page as confirmation page
* In Google Analytics you can track the statistics of this page
* You could also add this confirmation page as one of your Goals

<!-- 🔴 CHECKEN:-->
Also see [Applicant Source Tracking](#applicant-source-tracking) for tracking candidates in Carerix throughout their application process.

### How to search / filter by taxonomy?
Vacancies have taxonomies like Country, Region, Function and Education, see [Taxonomies](#taxonomies). Use them in the search and filter widgets of other plugins, see [Vacancy overview with search and filters](#vacancy-overview-with-search-and-filters).

<!-- 
### 🔴 CHECKEN: Can I use a search radius from a postal code area?
Opmerking: de search widget is verder een beperkte widget in functionaliteit. Aangeraden wordt om zoek & filter mogelijkheden met 3rd party plugins te bouwen. Helaas kun je dan niet gebruik maken van post code radius, tenzij ontwikkelaars zelf iets bouwen.
-->
With the 'Carerix Search widget' it is possible to search by radius. It can be found under WordPress → Dashboard → Appearance → Widgets. You need WordPress editing rights. However, if you use a third party search-plugin (like Search & Filter or Jet SmartFilters) you cannot use this radius function because of technical limitations.
See the example in https://demo.carerix.com/plugin/zoeken-filteren/

### Can I change the Layout or styling of the vacancies?
Yes, the plugin has minimal styling so it basically follows the theme used. Additionally, you can build your own template layout of the vacancies with HTML and Shortcodes in 'Publication Details Header/Body/Footer' within the source.

Or you can build your own Vacancy templates with themes/builders like Divi Builders / Elementor and the Carerix Vacancy Shortcodes.

### Can I change the text of the headings, labels, buttons for vacancy texts and application forms?
Yes, with a language file in your child theme, see [How to change titles/labels?](#how-to-change-titleslabels).

### Can I offer an RSS feed of all vacancies or by function?
<a name="can-i-offer-an-rss-feed-of-all-job-vacancies-or-by-function"></a>
Yes, you can use standard WordPress RSS feeds. The URLs for this example:
* /category/publications/feed/
* /tag/utrecht/feed/

For example https://plugin.carerix.com/category/vacatures/techniek-engineering/feed/

### Can I submit a sitemap to Google Search Console?
Yes, use the following URL:
https://yoursite.com/?carerix_sitemap

### When I enable 'Google for Jobs' why do I get warnings from a (structured data) testing tool?
These are warnings and not blocking errors.

Google recommends you to provide detailed information about the vacancies. At the moment it's not possible to fully map the Carerix vacancy information to the Google for Jobs structure. But the most important data is covered.

Also, Google for Jobs wants to know the address location of the vacancies. Not all customers want to reveal this because it's sensitive business information. Therefore this level of detail is left out.

### Can I customize the labels in the URL (such as ../category/, ../publications/ etc)?
Partly. Under **Carerix → Taxonomies → Slugs** you set the URL part of each vacancy taxonomy, and under **Carerix → Taxonomies → Translations** the name of the main category (publications). The `/category/` part itself belongs to WordPress: **Settings → Permalinks**.

### How to enable logging and where is the logfile?
You can enable the logging in WordPress → Dashboard → Carerix → Settings → Tab Settings. The logfile is created in
{WORDPRESS-ROOT}/wp-content/plugins/CxWordpress/tmp/logs/
> [!WARNING] 
> The logfile directory can grow fast in size which may lead to your site running out of disk space. So make sure you **only** enable it if you experience problems.

### Where are the uploaded documents?
Candidate documents (e.g. a CV sent with an application) are submitted to the Carerix system, but temporarily uploaded to the following folder to process it:
{WORDPRESS-ROOT}/wp-content/uploads/cxwp-applications-{random}/uploads/ (the folder name ends in a random code)
After a few hours the files are automatically removed by the plugin and will only reside in the Carerix system.
> [!WARNING]
> Make sure you have disabled “developers logging” (see above), because candidate details (needed for debugging) are stored in the logfile too.


### Why does the plugin not use Custom Post Types instead of regular posts for Vacancies?
**Pros**
* Templates: Web builder can use a custom template specifically for vacancy posts.
* Filters: 3rd Party filters specifically for Custom post types are set
* Consistency: Difference between news and vacancies is clear in the admin area.

**Cons**
* Blog post listings: It is not possible to show vacancies in the main blog listing.
* Compatibility: Switching between regular posts and custom post types can cause synchronization problems.

Currently we have chosen not to offer vacancies as Custom Post Types because many of our customers use the standard features like blog listing.

### How do I show the vacancies in other languages on a multilingual website?
See [Multilingual Websites](#multilingual-websites)

# Support
<a name="6-support"></a>

* If you run into issues regarding the Carerix WordPress Plugin, please create an issue under [Plugin issues](https://github.com/carerix/Cx-WP-Plugin/issues).
* Give a clear description of the issue 
* Use screenshots and visuals to enhance clarity.
* Include clear code snippets if necessary.
* Make sure not to send confidential information!

These issues are publicly visible, so that other web builders can benefit from the answers or solutions.

## Updating the Plugin
1. Back up your website before updating, as with any plugin. Also check your Website after updating.
2. In WordPress dashboard → Plugins, locate the Carerix WordPress Plugin
3. If there's an update available you can click on the 'Update now' link


## Downgrading the Plugin
If an update is not satisfactory:
* Download an old version from [Releases](https://github.com/carerix/Cx-WP-Plugin/releases)
* Go to the Dashboard → Plugins → Add new plugin
* Upload the older version plugin
* Confirm that you want to overwrite the current and newer version

## Uninstall the Plugin
* Deactivate
    * Go to Plugins section
    * Find the plugin,
    * Click on **Deactivate**
* Remove the plugin
    * Go to Plugins section
    * Find the plugin,
    * Click on **Deactivate** (if the plugin is active)
    * Click on **Delete**

## Disclaimer
**Altering the plugin**
If someone alters (the code of) the plugin this will invalidate any form of support. Carerix cannot support customizations. Also customizations will be lost at each update of the plugin!

<a name="required-and-recommended-specifications"></a>
<a name="latest-release"></a>
_____________
<!--
> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.
-->
