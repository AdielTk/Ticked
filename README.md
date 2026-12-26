<p align="center">
  <img src="icon-192.png" width="96" alt="Ticked app icon">
</p>

<h1 align="center">Ticked</h1>

<p align="center">
  <b>Pack everything. Forget nothing.</b><br>
  The night-before-a-trip checklist. Write what to take, cross it out as you pack,<br>
  then check the house before you lock the door.
</p>

<p align="center">
  <a href="https://adieltk.github.io/Ticked/"><b>Open the app →</b></a>
</p>

<p align="center">
  <img src="screenshots/list.png" width="260" alt="Packing list with a weather forecast">
  <img src="screenshots/packed.png" width="260" alt="Confetti when everything is packed">
  <img src="screenshots/door.png" width="260" alt="Before you lock the door checklist">
</p>

## Features

- **Cross things out.** Tap an item and a red marker line goes through it. A big counter shows how many items are packed and how many are left.
- **Voice add.** Tap the mic and say "towel, slippers and charger". Each one is added as its own item and sorted into a group.
- **Real weather forecast.** Enter where you're going and the date to see the forecast (rain chance and temperature) with suggested items like an umbrella or sunscreen. Trips more than 16 days away get typical Ghana weather for that month.
- **Bag view.** Choose which bag each item goes in (backpack, suitcase, handbag, carry-on, or whether you'd be  wearing it), then view the list by group or by bag.
- **Before you lock the door.** A second checklist for the way out: lights, gas cylinder, windows, iron, taps, fridge, door.
- **Return-trip list.** One tap copies your list for the journey back, with checks for the place you stayed (under the bed, charger in the wall, clothes on the line).
- **Little celebration.** Confetti when everything is packed, and again when the door check is done.
- **Many lists.** One tab per trip. Copy any list as text to paste into WhatsApp or notes.
- **Works offline and installs like an app.** On your phone, open the site and choose *Add to Home Screen*.

Lists are saved in your browser on that device. Nothing is sent to a server.

## Run it

It is a single `index.html` with no build step and no dependencies.

- **Online:** open **https://adieltk.github.io/Ticked/** (served by GitHub Pages from the `main` branch).
- **On your computer:** open `index.html` in a browser. To install it or use it offline, serve it over HTTPS (GitHub Pages does this) or from `localhost`, for example with `python -m http.server 8000`.

## Built with

- Plain HTML, CSS and JavaScript
- [Open-Meteo](https://open-meteo.com/) for the free weather forecast and place search (no API key)
- The browser's Web Speech API for voice (Chrome, Edge and Safari; the mic button is hidden where it isn't supported)
- Fonts: Caveat and DM Sans from Google Fonts

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `manifest.json` | App name, colours and icons for *Add to Home Screen* |
| `sw.js` | Keeps the app working offline. Change `VERSION` after editing files |
| `icon.svg`, `icon-192.png`, `icon-512.png` | App icons |
| `screenshots/` | Pictures used in this README |
