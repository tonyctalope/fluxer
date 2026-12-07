# fluxer-fx

Personal fork of [fluxerapp/fluxer](https://github.com/fluxerapp/fluxer) for one self-hosted
instance that runs in one container (rexctl 2026.1206 and later). Not intended for upstream.

## Patches

Link previews use Fluxer's own `FLUXER_UNFURL_HOST_REWRITES` setting to fetch X, TikTok,
Instagram, Facebook and Reddit links from embed fixers. On top of that:

- Rewritten links are fetched with a user agent that ends in `Discordbot/2.0`. oginstagram and
  facebed only serve their embed page to crawlers they recognise, and redirect or refuse
  Fluxer's own user agent.
- Unfurl requests may take 11 s instead of 5 s. A fixer page plus the media proxy probe of its
  video takes longer than 5 s the first time a TikTok or Facebook link is seen; the API waits
  12 s.

The setting this instance uses (the workflow tests the image with it):

```sh
rexctl config set FLUXER_UNFURL_HOST_REWRITES=x.com=fxtwitter.com,twitter.com=fxtwitter.com,tiktok.com=tnktok.com,vm.tiktok.com=vm.tnktok.com,vt.tiktok.com=vt.tnktok.com,instagram.com=oginstagram.com,facebook.com=facebed.com,m.facebook.com=facebed.com,web.facebook.com=facebed.com,reddit.com=vxreddit.com,old.reddit.com=vxreddit.com,new.reddit.com=vxreddit.com,np.reddit.com=vxreddit.com
```

## Image

`.github/workflows/fluxer-fx.yaml` builds `ghcr.io/tonyctalope/fluxer:<release>` with
`make image BASE=ghcr.io/fluxerapp/fluxer:<release>`: the official image with only the Rust
services built again from this branch's changes. Every two hours it builds the latest release
if it isn't built yet; *Run workflow* with a `version` builds a given one. Each image is also
tagged `<release>-fx-<branch sha7>`. The run tests the unfurl service of the new image against
one link per site before it pushes.

The instance uses it with:

```sh
rexctl config set image.repository=ghcr.io/tonyctalope/fluxer
```

rexctl adds the release as the tag, so build the image of a release before upgrading to it.

The workflow applies the net diff of `fluxer-fx` against its merge base with upstream `main`
onto the release. If a release conflicts with it, the run fails: merge that release into
`fluxer-fx`, resolve, and run it again.
