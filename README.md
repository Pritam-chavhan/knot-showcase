<a href="https://knot-tau.vercel.app"><picture><source media="(max-width: 640px)" srcset="images/banner-phone.svg"><img src="images/banner.svg" width="100%" alt="KNOT, live at IIT Gandhinagar. AI reads the campus inbox, finds the events and shows students who's going."></picture></a>

# KNOT: everything happening on campus, in one app

**[Try the live app](https://knot-tau.vercel.app)**. You can tap through the phone without signing in.

I founded KNOT at IIT Gandhinagar in November 2026, and did the product, the design and the code myself. This page explains what I built and why. The source code is private.

<img src="images/screens.jpg" width="100%" alt="Four KNOT screens: tonight's events with the next bus and dinner, a student-hosted plan with 14 going, a student profile with shared interests, and a chat between two students.">

## The problem

On campus, the open mic is announced in the same inbox as the fee reminder. Students find out about good events a day late. Even when they know in time, many stay in because they don't know who else is going.

## What I built

- **One events feed.** KNOT reads campus mail, finds the events and shows who's going.
- **Plans anyone can start.** Short a player for badminton? Post it, and people ask to join.
- **Student profiles.** Search by interest, connect, then chat.
- **A live campus map.** Share your spot for a short time and see friends who are sharing too.
- **The daily basics.** Next class, next bus and what the mess is serving.

## Decisions I'd defend

**The AI asks when it isn't sure.** It publishes only the events it's confident about. Anything unclear waits for a person, because one wrong venue costs more trust than a short delay.

**Privacy lives in the database, not the screen.** Every table has its own access rules, so what a student hides stays hidden even if the screen has a bug.

**Location sharing goes both ways.** You see others only while you share. It stops by itself, and no history is kept.

**There are no follower counts.** KNOT is for meeting people, not for ranking them.

## How I ran it

I wrote the PRD, launched, and tested with students in rounds. Fixes shipped in days. One example is one-tap Google sign-in, added to cut the number of people leaving at sign-up. A founder dashboard tracks the sign-up funnel, active users and people who get stuck.

## Built with

Next.js, TypeScript, PostgreSQL and Supabase, with a language model that sorts campus mail. It installs to a phone's home screen from the browser.

## Why the code isn't here

KNOT is a live product with real students on it, so the code stays private. If you're hiring or want to bring KNOT to your campus, I'm happy to walk you through it: **[pritam14chavhan@gmail.com](mailto:pritam14chavhan@gmail.com)** or **[LinkedIn](https://www.linkedin.com/in/pritam-chavhan-8581b6421)**.

<sub>People and events in the pictures are examples. © 2026 Pritam Chavhan. All rights reserved. See <a href="LICENSE">LICENSE</a>.</sub>
