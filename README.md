<div align="center">

<a href="https://buoy.gg"><img src="assets/banner.jpg" alt="Buoy. One toolkit, every team. Switch environments, sign in as a customer, force an error or rewind state, right inside the running app." width="100%" /></a>

### Buoy Desktop: your app's devtools, on your computer.

<a href="https://github.com/Buoy-gg/Buoy-Desktop/releases/latest"><b>Download</b></a> &nbsp;·&nbsp; <a href="https://buoy.gg/buoy/latest/docs/desktop">Desktop guide</a> &nbsp;·&nbsp; <a href="https://buoy.gg">buoy.gg</a> &nbsp;·&nbsp; <a href="https://buoy.gg/pricing">Pricing</a>

[![Latest release](https://img.shields.io/github/v/release/Buoy-gg/Buoy-Desktop?style=flat-square&labelColor=10302a&color=2a9d78&label=release)](https://github.com/Buoy-gg/Buoy-Desktop/releases/latest) [![Platforms](https://img.shields.io/badge/platform-macOS%20·%20Windows%20·%20Linux-e8a33d?style=flat-square&labelColor=10302a)](https://github.com/Buoy-gg/Buoy-Desktop/releases/latest)

</div>

<br />

Buoy Desktop shows the [Buoy devtools](https://github.com/Buoy-gg/buoy) running inside your React Native app, and your [Flutter app](https://github.com/Buoy-gg/Buoy-Flutter) in beta, as panels on your computer. It's the same live session as the floating menu on the phone, and you can act on the app from here: edit storage, refetch queries, navigate, and switch between connected devices.

<p align="center">
  <img src="assets/desktop-print.png" alt="Buoy Desktop with the Network panel inspecting a live device" width="760" />
</p>

## Get started

1. [Download the latest release](https://github.com/Buoy-gg/Buoy-Desktop/releases/latest). On a Mac, open the `.dmg` and drag Buoy into Applications. Then open Buoy and sign in to your Free or Pro Buoy account.
2. Add `@buoy-gg/external-sync` to your React Native app (the [Quick start](https://buoy.gg/buoy/latest/docs/quick-start) covers the rest of the setup), then restart Metro and open the app.
3. Pick the device in Desktop and trigger a request in your app to check that it shows up.

Sign in once on your computer. The CLI, the MCP and Buoy Web use the same sign-in. Sign out in one, and all of them sign out. Then your apps get Buoy from Desktop by themselves. That means apps in sims, Android phones on USB and web pages on `localhost`. You don't need a key in the app. An iPhone on USB, or a phone on Wi-Fi, still signs in with a code or a key. Desktop lists the apps it gave Buoy. You can stop any of them. Your test apps follow Desktop's sign-in. Sign out, and they sign out within about 15 seconds. Sign in as someone else, and they switch. See [Sign in with Buoy](https://buoy.gg/buoy/latest/docs/sign-in). Physical devices, Android over USB, Expo tunnels and Flutter all need a little extra connection setup; the [Desktop guide](https://buoy.gg/buoy/latest/docs/desktop) covers each one, along with troubleshooting.

## What's inside

Panels for Network, Storage, Events, Console, Notifications, Images, Scene, Assets, Sentry, React Query, Redux, Zustand, Jotai, Time Machine, Routes, Clock, Permissions, OTA Updates, Lifecycle, Location, Scenarios, Env, Impersonate, Renders, Bench, JS Top, Memory Leaks, Ask Buoy, Bug Links, TV Remote and Focus Inspector. [Native Profiler](https://buoy.gg/buoy/latest/docs/tools/native-profiler) traces native CPU work on an iOS Simulator or Android phone. It needs a Buoy Pro app. [Lighthouse](https://buoy.gg/buoy/latest/docs/tools/lighthouse) scores each page of a web app or each screen of a phone app. There's also a live performance HUD, a simulator screenshot tool, [Camera](https://buoy.gg/buoy/latest/docs/tools/camera) for the iOS Simulator, and a diagnostics console for connection problems. The **Sims** panel shows your AI agent at work on the [Sim Farm](https://buoy.gg/buoy/latest/docs/tools/sim-farm). You see each run, with a live picture of every iOS sim and Android phone.

Which panels you see depends on the connected app, the tools it has installed, the platform and your plan. See [pricing](https://buoy.gg/pricing) for what each plan includes.

## Three.js (Beta)

Scene shows the tree of your 3D app.
Pick a node to hide, move, turn, or tint it.
Use the [three.js guide](https://buoy.gg/buoy/latest/docs/web/three) for setup.
It covers R3F and plain apps with `mountBuoy`.
Add Scene and the `/web` external-sync module.
A live Desktop check is still open for this beta.

## Feedback

Found a bug, or want a panel that doesn't exist yet? [Open an issue](https://github.com/Buoy-gg/Buoy-Desktop/issues). Feature requests shape what gets built next.

## License

Proprietary software. © Buoy LLC. All rights reserved. See the [Terms of Service](https://buoy.gg/terms).

<sub>Looking for the old open-source React Query desktop tool that used to live here? Buoy Desktop replaced it and supports the full Buoy toolset.</sub>
