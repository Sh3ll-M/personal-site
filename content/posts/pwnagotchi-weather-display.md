---
title: "Turning a dead pwnagotchi into an e-ink weather display"
date: "2026-12-30"
tags: ["raspberry-pi", "python", "e-ink"]
excerpt: "My 2021 pwnagotchi never worked, so I rebuilt it and gave it a proper job: a little e-ink screen that tells me the weather in Morpeth and the Newcastle score."
---

Back in 2021 I built a pwnagotchi: a Raspberry Pi Zero W with a Waveshare 2.13"
e-ink HAT and a PiSugar battery pack, running software that is meant to sit there
looking cute while it learns about Wi-Fi networks. Mine never really worked. It
went in a drawer and stayed there for years.

This month I dug it out, and with Claude riding along in the terminal, I got it
booting again. Then I decided I did not actually want a pwnagotchi. What I wanted
was a gadget that does something useful every day. A small, always-on, low-power
screen is perfect for the weather, so that is what it became.

![The finished device: a small e-ink screen on a Pi Zero showing Morpeth, 8 degrees and clear, feels like 4, high 10 low 6, dry for 18 hours](/images/posts/pwnagotchi-weather-display/device.webp)

## What it is made of

**Hardware**

- Raspberry Pi Zero W (the original Rev 1.1, not the Zero 2)
- Waveshare 2.13" e-ink HAT (V2): 250 by 122 pixels, black and white
- PiSugar 2 battery board with a 1200mAh battery
- A microSD card for the operating system
- A micro-USB cable, for setting it up over SSH before it was on Wi-Fi

**Software and data**

- The jayofelony pwnagotchi image (v2.9.5.6, 32-bit), kept as the base system
- Python with Pillow to draw the screens
- [Open-Meteo](https://open-meteo.com/) for the forecast
- ESPN's public scoreboard feed for the football
- systemd to run it all on a timer

## Getting it to boot

The first hurdle was just getting the Pi alive. The original Zero W is old,
32-bit hardware, so I flashed the last 32-bit release of the community
pwnagotchi image. Even then it sat there flashing its LED seven times, which is
the Pi's way of saying "I can't find a kernel I can run". The fix was two lines
in `config.txt` telling it to use the 32-bit kernel. Easy once you know, baffling
until you do.

![The PiSugar 2 battery board next to its 1200mAh battery, wired together on the back of the Pi](/images/posts/pwnagotchi-weather-display/pisugar.webp)

With it booting, I connected over USB with SSH, switched off the pwnagotchi
services (stopped, not deleted, in case I ever want them back), turned the Wi-Fi
radio back on and joined it to the home network. From there it is just a tiny
Linux box I can SSH into from my desk.

## The weather pages

The display is a Python script that pulls the forecast from
[Open-Meteo](https://open-meteo.com/) (free, no API key needed) and draws it with
Pillow. The screen is only 250 by 122 pixels and strictly black and white, so
every pixel has to earn its place.

![The main "now" page as rendered by the preview mode: Morpeth, 8 degrees and mainly clear, high 9 low 6, rain from 3am](/images/posts/pwnagotchi-weather-display/now.png)

The screen is adaptive. On a quiet day it just shows the main "now" page.
When the weather is worth knowing about, extra pages join the rotation:

- an **alert page** for heavy rain, snow, gusts of 40mph or more, or frost
- a **rain page** with a bar chart of the next 12 hours, where bar height is the
  chance of rain and solid bars mean proper rain rather than a drizzle

![The alert page: a warning triangle next to heavy rain at 18:00, snow likely and gusts of 52mph](/images/posts/pwnagotchi-weather-display/alert.png)

![The rain page: a bar chart of rain probability over the next 12 hours, rising steadily towards 5am](/images/posts/pwnagotchi-weather-display/rain.png)

The icons are drawn in code rather than loaded from image files. I tried a few
styles side by side and went with the plain outline look, which reads best on
e-ink.

![Three icon styles compared: solid, outline and bold outline versions of sun, partly cloudy, cloud, rain and storm](/images/posts/pwnagotchi-weather-display/icon-styles.png)

## Newcastle on match day

Once the weather was sorted, I added a football page. When Newcastle are playing
(Premier League, cups or Europe), the screen switches to a scorecard with both
club crests, the score and the minute, and keeps it there until full time. The
scores come from ESPN's public scoreboard feed, and the crests are downloaded
once and converted to hard black and white, which looked much crisper on e-ink
than a dithered version.

The football code is wrapped so that if anything goes wrong with it, the weather
carries on regardless. The weather is the main job; football is a bonus.

## Keeping it running

The script runs from a systemd timer every 10 minutes. E-ink flashes when it
redraws, so on a quiet day it only redraws when something has actually changed,
or every half hour at most. When there are several pages to show, it moves on
to the next one each run.

The most stubborn bug was one of those classics: it worked perfectly when I ran
it by hand and crashed every time systemd ran it. The GPIO library quietly needs
to write a small file into the folder it is run from. By hand that was my home
folder; under systemd it was `/`, which it cannot write to, so it silently fell
back to an older method that does not work on this kernel. Setting the working
directory in the service file fixed it. A good lesson in "works on my machine"
even when it is literally the same machine.

## What I got out of it

Beyond a screen I actually look at every morning, this was a good little crash
course in the bits I want to get better at: Python, calling APIs, SSH, systemd
and debugging on a box with no monitor. It also has a neat workflow: a preview
mode renders each page to a PNG on the Pi, so I could tweak the layouts without
staring at the panel waiting for it to refresh. That is where the images in this
post came from.

Next up might be showing my next calendar event, and there is a bigger plan
brewing for a 7.5" e-ink desk calendar on its own board. Not bad for something
that spent four years in a drawer.
