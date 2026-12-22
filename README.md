# Nardeboon for Home Assistant

[Nardeboon](https://nardeboon.io) is a mesh VPN: it puts your devices on one private, encrypted network, wherever they are. This app (once called an add-on) puts Home Assistant on it, so you open it from anywhere, with no port forwarded on your router and nothing open to the internet. It works behind CGNAT too.

- **Home Assistant from anywhere,** at the same address, on your phone and your laptop.
- **The rest of your home:** cameras, a NAS, your router's page, with nothing installed on them.
- **Your home's internet** when you're away, as an exit node.
- **Free** for up to 10 devices.

![The app's page in Home Assistant: connected, with the addresses that open Home Assistant from anywhere](.github/page.png)

## Install

[![Add this repository to your Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fnardeboonio%2Fhome-assistant-app)

1. Press the button above. Or, in Home Assistant, add `https://github.com/nardeboonio/home-assistant-app` under **Settings → Apps → Install app → ⋮ → Repositories**.
2. Install **Nardeboon** from the store, and start it.
3. Open its page with **Open Web UI**, and sign in. You can make an account there.

[The guide](nardeboon/DOCS.md) has the rest: your phone, the other devices in your home, and the exit node.

It needs Home Assistant with apps, such as Home Assistant OS, on a 64-bit machine: a Raspberry Pi 3 or later, a PC or a virtual machine (`aarch64`, `amd64`). For Home Assistant Container, run [Nardeboon's Docker image](https://github.com/nardeboonio/docker) on the same machine, with `--network host`.

## How it's made

The app is Nardeboon's own signed release for Linux with [a start script](nardeboon/rootfs/usr/bin/nardeboon-app) and [a page](nardeboon/rootfs/usr/share/nardeboon/page/index.html) for Home Assistant. New releases arrive here within a few hours. Nardeboon itself isn't open source: this repository holds only what makes it a Home Assistant app.

Something wrong, or missing? [Open an issue](https://github.com/nardeboonio/home-assistant-app/issues), or write to support@nardeboon.io.

---

## نردبون برای Home Assistant

با این اپ (که قبلاً add-on نام داشت)، Home Assistant وارد شبکه‌ی خصوصی نردبونتان می‌شود و از هر جا بازش می‌کنید: بدون باز کردن پورت روی مودم، و پشت CGNAT هم کار می‌کند. دستگاه‌های دیگر خانه، مثل دوربین‌ها و NAS، هم از طریق همین اپ در دسترس‌اند. تا ۱۰ دستگاه رایگان است.

راهنمای نصب و استفاده: [راهنمای فارسی](nardeboon/DOCS.fa.md)
