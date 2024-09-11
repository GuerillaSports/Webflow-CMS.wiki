<img src="./home/gs-full-wordmark.svg" width="100%" />

1. [What is the Guerilla Sports CMS?](#what-is-the-guerilla-sports-cms)
2. [What content on the website is editable?](#what-content-on-the-website-is-editable)
3. [How do I edit CMS content?](#how-do-i-edit-cms-content)

## What is the Guerilla Sports CMS?

A CMS, or a *Content Management System*, allows users or admins to add, edit, and/or delete content on a website
without needing to touch the underlying code. The Guerilla Sports (GS) website and content management system is powered
by [Webflow](https://webflow.com/?r=0).

## What content on the website is editable?

While a CMS allows no-code solutions to edit a website's content, it does not automatically allow
users to edit *all* content. For example, the GS CMS only allows users to add, edit, and/or delete
[Stories](), [Articles](), and [Podcast Edpisodes](), along with additional [architectural content*](#architectural-content).

**Non-editable Content**
<br/>
If content outside of what is supported by the CMS requires updates, you will need to access the
[Guerilla Sports Webflow Workspace](https://webflow.com/dashboard?workspace=blakes-workspace-1aed21), open the *website designer*,
and update the content manually. While this still likely offers a no-code solution to updating content,
this is considered a <span style="color: #ed4337;">dangerous and destructive action.</span> The best solution
for this issue is to contact a trusted developer to carryout the changes.

### Editable CMS content

The following list lays out the content which you, as a content-editor, have access to edit.

1. [Stories and Story Types](./Stories)
2. [Podcasts and Podcast Episodes](./Podcasts)
3. [Articles](./Articles)
4. [Home Teams and Opposing Teams](./Teams)
5. [Authors](./Authors)

## How do I edit CMS content?

To edit content, you first need access to a content-editor account. You can either gain access either via the

1. *<contact@guerillasports.net>* content-editor account
2. or, you can request an invite from an admin to become a content-editor
via your own account.

Once you have access as a content-editor, utilize the following link to log in: [Edit the Guerilla Sports Website](https://www.guerillasports.net?edit).
> [!Note] How the edit link works
> Should you run into issues using the above link, use the following steps to open the editor login:
>
> 1. Navigate to the Guerilla Sports website
> 2. Edit the URL by doing the following:
>     1. If the url has a trailing '/', delete it
>     2. Append `?edit` to the end of the URL and hit enter.

Once authenticated as a content-editor,
you will see additional content at the bottom of the screen
allowing you access to edit
CMS content in the various collections** which power the website.

---
\* **<span id="architectural-content">Architectural Content</span>** is data which something like an article relies upon.
For example, If you write an article which discusses the *Colorado Avalanche*,
and you select the Avs as the home-team when publishing that article,
the data for the Avs (including, but not limited to, the team logo and main color)
is considered **Architectural Content**
because it pulls in additional data to provide a more rich experience for users.

\** **Collections** are tables or databases which store
related information (or data of the same shape).
For example, the Articles Collection stores all articles
(because every article shares the same data shape),
but does not store any Authors (because an Author is a very different data shape.)
