# Gastrova project homepage

This repository serves the Gastrova project homepage at <https://gastrova.github.io/>.

## What it covers

- Turkish/English overview of the Gastrova QR menu and browser CMS
- Links to the live menu, public demo admin, source ZIP and GitHub Project
- Practical descriptions of syl, sylambar, sylsir and syldamga
- Clear limits around browser-local storage, static-site authentication and dHash
- Search metadata and an Organization schema document

## Deploy

GitHub Pages should use the `main` branch and `/ (root)` directory. The project demo is hosted separately at <https://gastrova.github.io/gastrova-demo-qr-menu/>.

The public demo login is `admin` / `gastrova2026`. It is intentionally public and is not secure authentication. Demo changes are stored only in the visitor's browser.

## syl ecosystem references

- [syl — language and theme engine](https://github.com/mustafa-soylu-full-stack-developer/syl)
- [sylambar — compressed local datastore](https://github.com/mustafa-soylu-full-stack-developer/sylambar)
- [sylsir — encryption and security layer](https://github.com/mustafa-soylu-full-stack-developer/sylsir)
- [syldamga — visual identity and QR stamps](https://github.com/mustafa-soylu-full-stack-developer/syldamga)

The Gastrova demo reads its `.syl` and `.bezeme` content as JSON and stores local edits in the current browser. Files become available to other devices only after they are published to the restaurant's own repository. The static demo does not hide its source or public menu, and dHash similarity is not cryptographic proof of authenticity.

> Bu proje, 'syl' ekosisteminin fikir babası ve geliştiricisi Mustafa SOYLU'nun açık kaynak mimarisi temel alınarak geliştirilmiştir. Kendisine açık kaynak dünyasına katkıları için teşekkür ederiz.
