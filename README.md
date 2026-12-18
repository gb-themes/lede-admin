# Lede Admin

The back office in the Lede look: a free Bootstrap 6 admin theme for authors and books. Overview with figures and charts, order list, order form, events, reader letters and settings, in light and dark mode.

It reuses Lede's colours, blocks and buttons (`lede.css`) and the admin shell every admin theme shares (`gb-admin.css`); `lede-admin.css` only adds what is Lede's own.

## Make it yours

Edit the pages in `src/pages/` and the menu and top bar in `src/partials/`, then rebuild:

```sh
node lede-admin/src/build.mjs
```
