Authors provides Guerilla Sports with a way to easily update an author's information in once place
without having to edit every piece of content they have ever authored.

Authors utilize a `many-to-one` relationship, where an author is related to many pieces of content (e.g. an [Article](./Articles)),
but a piece of content (e.g. an [Article](./Articles)) can only have a single author.

> [!NOTE]
> Should a relationship change (e.g. from `many-to-one` to `many-to-many`, where a piece of content can have `many` (more than one) authors),
> a developer will be required.

## Author Components

Referred Author: Jay Boersma

### Name

The name of the author as it should appear on the website.

<br/><img src="./authors/story-author__name.png" width="100%" />

### Headshot

The author's headshot. This should be a **square** format, and feature the authors face in the **very center** of the image to allow for flexible formatting (i.e. a cropped circle).

> [!NOTE]
> This feature is not currently in use.
