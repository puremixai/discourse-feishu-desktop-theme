# feishu-desktop

A desktop-first Feishu-inspired three-column theme for Discourse. It turns the forum home and topic views into an information-dense workspace while keeping Discourse's native navigation and composer available as fallbacks.

Preview: [xai.run](https://xai.run)

## Highlights

- Desktop-oriented rail, navigation strip, topic list, and topic detail panels.
- Topic search and route-aware loading for home, category, tag, and topic pages.
- Dark mode, compact notifications, category navigation, and responsive degradation.
- Native Discourse controls remain available when the custom layout is disabled or unsupported.
- Independent theme package: it does not modify the existing `feishu` theme.

## Installation

Install the theme from the Discourse admin panel, or add this directory as a Git-based theme repository after publishing it to your own Git remote. The package root is this directory and can be uploaded as a theme archive.

For a local archive:

```text
feishu-desktop-theme-v0.1.1.tar.gz
```

After installation, select `feishu-desktop` in the site's theme settings and preview it with an administrator account before making it the default theme.

## Project layout

- `about.json` — Discourse theme metadata.
- `common/common.scss` — shared layout tokens and structural fallbacks.
- `desktop/desktop.scss` — desktop-specific theme hooks.
- `mobile/mobile.scss` — narrow-screen degradation rules.
- `javascripts/discourse/api-initializers/init-theme.gjs` — route-aware layout and interaction layer.

## Reference and attribution

The desktop information-architecture and interaction direction are adapted from [`linuxdo-feishu.user.js`](https://github.com/czm15053/linuxdo-idea-ui/blob/main/linuxdo-feishu.user.js) in [`czm15053/linuxdo-idea-ui`](https://github.com/czm15053/linuxdo-idea-ui). The reference project is the primary source of the rail/list/detail layout, topic conversation presentation, compact navigation, and related interaction ideas.

This project is an independent Discourse theme adaptation. It is not affiliated with or endorsed by the reference project, Linux DO, Feishu, or Discourse. See `LICENSE-REFERENCES` for the license notice that applies to the adapted reference material.

## License

This project is released under the [MIT License](LICENSE). Reference-derived portions retain the attribution and MIT notice from the upstream project; see [LICENSE-REFERENCES](LICENSE-REFERENCES).

## Status

Version `0.1.1` is the first compatibility patch for current Discourse theme APIs. Validate the theme against your Discourse version and browser matrix before production rollout.
