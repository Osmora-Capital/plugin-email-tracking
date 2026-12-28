# plugin-email-tracking

Read receipts: a [osmoramails](https://github.com/0xProfTrade/osmoramails) plugin.

List it in osmoramails's `osmoramails.config.json`; the build downloads it:

```json
{ "plugins": { "email-tracking": "1.0.1" } }
```

To work on it, clone this repository into `packages/plugin-email-tracking` of a osmoramails checkout (a folder with `.git` is never replaced). Tests run from osmoramails's folder with `npm test`.
