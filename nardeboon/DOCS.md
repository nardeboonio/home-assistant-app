# Nardeboon

[Nardeboon](https://nardeboon.io) is a mesh VPN: it puts your devices on one private, encrypted network, wherever they are. With this app, Home Assistant is one of them, so your phone and laptop open it from anywhere. You forward no port on your router, and nothing is open to the internet. It works behind CGNAT too, where your provider gives you no public address of your own.

[راهنمای فارسی](https://github.com/nardeboonio/home-assistant-app/blob/main/nardeboon/DOCS.fa.md)

## Connect it

1. Start the app, and open its page with **Open Web UI**.
2. Choose **Sign in**. You can make an account on the page that opens: it's free for up to 10 devices.
3. The app's page now shows Home Assistant's addresses on your network.

Next, [get Nardeboon](https://nardeboon.io/download) on the devices you want to open Home Assistant from (Windows, macOS, Linux and Android; there's no iPhone app), and sign in to the same network. Then open one of those addresses.

## The Home Assistant app on your phone

In the app's settings, under **Companion app**, open your server and change two things:

1. Put one of those addresses in **Home Assistant URL**, and in **Internal connection URL** too if that isn't empty.
2. Under **Home network**, turn on **VPN connected**. The address starts with http, which the app opens only when it counts you as home. Over Nardeboon the connection is encrypted all the way.

Keep Nardeboon on while you use it, at home too.

## Reach the rest of your home

Your other devices can reach your cameras, a NAS or your router's page through Home Assistant, at their usual addresses and with nothing installed on them.

1. In the **Configuration** tab, turn on **Share your home network**, save, and restart the app.
2. Approve it, once: in Nardeboon's [dashboard](https://app.nardeboon.io), open this device and approve your home's network under **Subnet routes**.
3. On each device that needs it, turn on **Use subnet routes** in Nardeboon's settings.

The app finds your home's network by itself. Add others that Home Assistant can reach, such as a VLAN for cameras, under **More networks to share**. Turn on **Show unused optional configuration options** to see it.

If the place you're in uses the same range as your home, as many do with 192.168.1.0/24, those addresses mean the devices around you, not the ones at home. Home Assistant still opens at its Nardeboon address. [Check two ranges](https://nardeboon.io/tools/subnet-overlap-checker) if you're not sure.

## Use your home's internet from elsewhere

Turn on **Offer as an exit node**, save, restart the app, and approve it in the dashboard, on this device's page. Then choose it as the exit node on the device you have with you. Websites see your home's address, and on public Wi-Fi your traffic is encrypted all the way home.

## Good to know

- **Free plan:** 10 devices, with one that shares networks and one exit node. Home Assistant can be both.
- **Updates** come from Home Assistant, not from Nardeboon's dashboard. Turn on **Auto update** on the app's **Info** tab, or update it there yourself.
- **Backups** of this app hold the keys that make it your device, so keep them private. A restored backup is the same device again: don't run both.
- **Auth key:** to connect without the page, make a key in the dashboard (**Devices → Add device → Generate key**) and put it in **Auth key**. It's needed only the first time.
- **Names:** inside Home Assistant, reach your other devices by their Nardeboon addresses, such as 10.100.0.5. Their names work on your other devices, not here.
- **On this machine,** the app uses the host's network and makes a tunnel of its own. While it shares something, it lets that traffic past Docker's firewall. When it stops, it takes all of that away again.
- **Leaving:** after you uninstall the app, remove the device in the dashboard too.
- **Home Assistant Container** has no apps: run [Nardeboon's Docker image](https://github.com/nardeboonio/docker) on the same machine, with `--network host`. Then open that machine's Nardeboon address with port 8123.

## If something isn't right

- **Waiting for approval:** approve it in Nardeboon's dashboard, on this device's page.
- **Paused: not in your plan:** another device already has that place in your [plan](https://nardeboon.io/pricing).
- **Home Assistant doesn't open:** check that the device you're on is connected to the same network.
- **It opens from some networks and not from others:** when two devices can't reach each other directly, a relay carries the traffic. On the free plan that's one of your own devices; paid plans can also use Nardeboon's Global Relays.
- **Your phone says "Insecure connection blocked":** turn on **VPN connected**. "The Home Assistant app on your phone", above, says where. On Android 9 that doesn't help, because the app doesn't notice Nardeboon there: open the address in the phone's browser instead.
- **Your browser warns about a certificate:** Home Assistant has one of its own, made for another name. Over Nardeboon the connection is encrypted all the same.
- **Anything else:** the **Log** tab says what the app is doing. Write to support@nardeboon.io, or see [the docs](https://nardeboon.io/docs).
