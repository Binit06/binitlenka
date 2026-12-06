---
title: From NixOS to Gentoo
description: This is a full breakdown of my Linux journey, and now that I have decided to stop hopping, I thought of writing it all down.
date: 2026-12-06
tags:
  - linux
  - gentoo
  - nixos
---
## Intro

Before I go over to my long rant over my reasons for leaving NixOS for Gentoo, I would like to tell a bit about how I started my Linux journey.

I had known about Linux as an operating system from back when I was still in high school, but never got that interested in it because I just used my laptop for two things:
 - Gaming
 - Opening PDFs

Now then, toward the end of my high school years, I started to dip my toes into development a bit and more or less just stayed on Windows. It was good (I am saying that because at that point I had not experienced Linux).

It stayed the same until fucking Microsoft pushed a dumpster of an update that suddenly started filling up all of my C drive (it was a 256 GB drive). How the heck can such a huge amount of space be filled? Like any normal guy, I went ahead and dug through each folder to find stuff I might have created or installed, moving it onto D: while also re-linking everything.

Even then it did not work. That's when I thought, let's give Linux a try, since I was now in my second year of undergrad and gaming on Linux had also become significantly better.

### Distro Hopping

It was ofc Ubuntu, bcs my University PCs had the same. I was fine with it, snaps were not that aggressive at that time, and it worked in general.

```
But every new journey comes with its own set of problems
```

At this point I had a major problem:

**I was using a Hybrid GPU Laptop and it was having problems with suspend and resume cycle**

I looked through the forums. Many said driver issues, many told me to move back to previous versions, and many told me to ditch `proprietary` and go to `nouveau`.

And after reading through all that, I thought, that is, my puny little brain thought, maybe it's an **UBUNTU PROBLEM** (which ofc it was not).

I then jumped ship and switched to **Fedora**. Nothing got resolved, but one thing I got out of it was that I liked Fedora and its minimalism.

Then I jumped between a lot of distros that claimed to have good **NVIDIA** support like `CachyOS`, `Nobara`, and even tried out `Linux Mint` (it had an in-session way to switch GPUs without rebooting, which was cool, though it felt more like a hacky solution).

#### What worked out?

Again, my puny little brain had this mighty thought of trying to replicate what Windows does with GPU driver communication links to see if I could patch it.

I grabbed a Windows Lite ISO, created another partition, and installed:
- Drivers
- Lenovo Vantage

And then repeated the same thing that caused the GPU to disappear after the suspend/resume cycle.

Well, you know what.....
```
nvidia-smi showed that No GPU was found on windows as well
```

That means I was using Windows with the same problem and did not know about it. Later I read a bit more and understood that Windows uses Nvidia through the kernel in a way where even if it fails, it can still start back up, while that is not the case with Linux.

The problem was with an **AUTO-HYBRID MODE** that I had set up on Windows, which dropped the external GPU when not in use and brought it back when needed. That did not work properly on Linux (it was never able to bring it back, just able to drop it).

I switched back to **HYBRID MODE**, rebooted to Fedora, and done, one of the biggest issues resolved.

I stayed on Fedora KDE for around a year. It was stable, nothing broke, things were updated frequently, and I got good performance on games. I would recommend it to anyone new to Linux.

## Window Manager Hopping

Midway through that year, I had gotten myself a good monitor and read a lot about Window Managers, how they make life easier and do not come with anything extra, just pure `minimalism`. I loved the idea.

I tried **Hyprland**. I hated the idea.

Not because it was inherently bad, but because I generally did not use workspaces much and tried to tile everything in one workspace the first time around. I also probably hadn't given configuring it a proper try, and I did not like too much animation.

At the end of this long year with KDE, I heard about niri, a completely new paradigm with scrolling. I tried it out and it was absolutely amazing, nothing like I had seen before.

I had packed my bags and was ready for the first WM switch, but damn, KDE app theming is shit. 

Specifically, Dolphin, whose text color in Dark Mode was `grey` rather than `white`.

I knew I wanted to go into window managers, so I switched to **CachyOS**. This time around I had already tried it and basically knew what I was getting into:
- It had a taste of Arch, so that's cool
- Was fast (plus point)
- Had niri in its installer

Win, Win, Win, everything was perfect. I installed `noctalia-shell` and then something felt off.

### wl-roots vs Smithay

After installing Noctalia Shell, I noticed a very minute problem with it, the animations were kinda laggy, like minutely noticeable, but yeah, noticeable.

It was a common issue, so I did not need to search a lot:

> [External monitor lag on Intel+Nvidia hybrid laptops (`render-drm-device` workaround not documented)](https://github.com/niri-wm/niri/issues/3674)

It was a problem with how Smithay is implemented, I believe, it renders everything on the CPU and then copies the frames onto the GPU, and this cross-GPU copy causes the lag.

I did not like it that much and thought to give tiling a try for once, because, well, I had not given it a proper chance before this.

**I still did not choose Hyprland**, don't know why, just had built up an aversion towards it. I then heard that it had switched to `aquamarine`, maintained by [vaxryy](https://x.com/vaxryy), and I had doubts about whether I would prefer something already established or something still being built.

Well, at the end of the day I went to sway. I liked it a lot, it was amazing, did what it did perfectly fine, and was based on wl-roots (which later on confirmed for me that every window manager based on it works fine).

## The NixOS Switch

Well, this is post-sway. At this point I had tried a lot of packages, experimented a lot, and downloaded a lot of utter garbage onto a good device.

I was reading about Nix on some forum and how it can be used to declaratively manage projects and all that. It was perfect, because that would allow me to work on a random project I generally pick up, install a lot of things alongside it (`Android Studio, I am looking at you`), and then just leave it there or clean it up manually.

**I switched to NixOS**

It took like a week or so before I understood how most things work. I started using flakes, set up home-manager for my [dotfiles](https://github.com/Binit06/nixos_config), and yeah, `nix develop is goated btw`, I still believe it's the best.

### What drove me away from NixOS

Everything that is great comes at a cost, and for NixOS it was its non-FHS-compliant file system. It's inevitable, since it uses `/nix/store` and symlinks into `/run/current-system`.

I had figured some ways around it, like enabling `nix-ld`, or `appimage-run` for AppImages, but what I did not like was that for everything, I had to use Nix.

Need to install `pnpm`? Well, you can't just `npm install -g pnpm`, that does not work. You have to go around, add `pnpm` to your config, and then install.

I wanted to do some Common Lisp development, Quicklisp, the package manager used for Common Lisp, does not work well.

Once you get hooked on NixOS, you tend to want everything to be managed by Nix, which means every time you configure some software you need to write that configuration to the nix store and wrap your binary to use it. That means every time you want to change a config, you need to rebuild your OS. This may not be a problem if you rarely change stuff, but I ended up finding it annoying.

NixOS abstracting everything away can be amazing, but ultimately I realized it's not what I want.

## The Gentoo Switch

### Why Gentoo?

Gentoo was more of an endgame distro for me. With NixOS, I thought I had reached my final location with Linux distro hopping, but with the problems mentioned above, I knew the journey wasn't over.

Well then, what's the best way to end a long journey? Just end it with something you know you would not wish to install from scratch again.

### The Gentoo Installation

I tried out Gentoo on a Virtual Machine twice, that is, I successfully installed it twice before I tried it on my main laptop.

Both times it was a success. I followed the handbook, googled a few things, and there you go.

I did this because I wanted to go the full `minimal-iso` path, that is, no DE in the live environment.

Well, on my first installation on my main laptop, I kept the handbook open on a phone and started working on the installation.

What I did as a mistake was start following a YouTube video midway because reading from the phone was straining my eyes. The installation went haywire somewhere and I had to start from scratch. This time around, I followed the handbook like a godsend and just did what was required.

I also installed MangoWM, it was nice, based on wl-roots + dwl, had scrolling and tiling + master-stack layouts, and was light as well, so I just chose it.

Well, it was a success, took me a total of 6 hours (`VM + Main`).

### Do I miss something?

Of course. I jumped ship to NixOS earlier because of `nix develop`, and I miss it a lot.

I have read that Nix does work independently on any distro, though it is heavily tied to systemd and I have chosen OpenRC, so I am not so sure if I can port some of its features over here.

There is something called **Gentoo Prefix** as well that I feel is similar, though I have not given it a try.

### Will I stay here?

Absolutely.

I like **USE** flags, I like **Portage**, and I have invested so much time into it that I am not interested in moving away from it in any way.

This was my endgame distro...
That's it full stop.


## A Screenshot of Gentoo

![[assets/from-nixos-to-gentoo/desktop.png]]
