---
title: "Hello, and what this site is"
date: 2026-05-29
draft: false
tags: ["meta"]
summary: "What this site is for: digital forensics, Linux, and now firmware and product security."
lastmod: 2026-10-22T21:00:00+05:30
ShowLastMod: true
cover:
  image: "covers/hello.png"
  alt: "Hello, and what this site is"
  hiddenInSingle: true
---

I started this site in May 2026 as a place to write about digital forensics and the low-level Linux work I spend most of my time on. That is still most of it: memory and filesystem forensics, malware analysis, incident investigations, and the tools I build along the way.

Since August 2026 there is a second subject. I work in product security at ABB, on secure boot and signed firmware for industrial equipment, against the IEC 62443 standard. Posts about that work only say what the company has cleared for publication. Posts that teach the ideas behind it use public tools and my own test files.

The two subjects are closer than they look. A forensic examiner asks what really happened, and accepts only what the evidence shows. A secure boot chain asks whether this firmware is really the one the manufacturer signed, and accepts only what the signature shows. Both come down to checking claims against bytes.

What to expect here:

- **Investigations**, written step by step, with the commands, so you can repeat them.
- **Case studies** of real incidents, mostly industrial ones, and what they teach.
- **Firmware and product security**, explained from first principles.

My code is on [GitHub](https://github.com/kartik0025), and there is more about me on the [About](/about/) page.
