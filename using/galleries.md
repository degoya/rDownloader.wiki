# Image galleries

rDownloader can download a whole image gallery with one link. It uses the program `gallery-dl`. The Docker image
contains it. For other installations see [External tools](external-tools).

## Adding a gallery

1. Paste the address of the gallery into the [LinkGrabber](linkgrabber).
2. Queue it. The gallery is one row, not one row per picture.

The pictures are in a folder of their own inside the package folder.

These sites are set up already: **Pixiv, DeviantArt, ArtStation, Flickr, Danbooru, Gelbooru, e621, Rule34,
Kemono, Fanbox, Redgifs and Imgbox**. `gallery-dl` knows many more. Add a site under **Settings → Media →
Galleries → Gallery hosts**.

<a id="how-it-behaves"></a>

If you load a gallery again, pictures you already have are skipped.

## Authenticated galleries

If a site needs a sign-in, set up a [site login](media-downloads#private-and-age-restricted-pages) with the
cookies of your browser. With **Authentication** on **Automatic (by domain)** it is used by itself. You can also
choose a certain one, or **None**. `gallery-dl` gets only the cookies of this site, in a private file that is
deleted afterwards.

For a user name and password or other options, use the configuration file of `gallery-dl`. Its own
documentation describes it.

If a gallery is loaded through a proxy that needs a sign-in, or may not reach your own network, a `$` in its
name becomes `_`. A `path-restrict` in your own configuration of `gallery-dl` does not count there. If a message
says that `gallery-dl` cannot use the package folder, give the package another folder.

## Galleries on a schedule

You can [subscribe](subscriptions) to a gallery. New items then come into the LinkGrabber by themselves, and your
rules and categories apply.

## Settings

Under **Settings → Media → Galleries**:

| Setting | Default |
| --- | --- |
| **Gallery hosts** | The 12 sites above. **Add default hosts** brings them back |
| **Concurrent galleries** | 2 (1–8) |

The path to `gallery-dl` is under **Settings → Tools → Paths**. If it is empty, rDownloader looks in the [usual
places](external-tools#where-a-tool-is-looked-up).

## Which version of the tool you have matters

**Settings → Tools → Status** shows whether your version of `gallery-dl` fits. More under [The four
verdicts](external-tools#the-four-verdicts) and [Managed
tools](external-tools#managed-tools).

## Switching galleries off

Use **Settings → Services → Galleries**. See [Switching whole services
off](download-queue#switching-whole-services-off).

## Related pages

- [The LinkGrabber](linkgrabber)
- [Video and audio downloads](media-downloads)
- [Subscriptions](subscriptions)
- [External tools](external-tools)
