---
title: "What Else Could I Build? Developing Radiant with ChatGPT and GitHub"
date: 2026-11-24 12:15:00 -0800
description: "How building a real community radio application with ChatGPT got me thinking about what else might be possible."
categories: [radiant]
tags: [chatgpt, ai, github, github-actions, development, automation]
---

One of the most interesting things about working on Radiant has been how quickly my thinking has shifted from figuring out how to build something to wondering what else I could build.

I've been helping modernize the technology behind [KAAD-LP](https://kaad-lp.org), a low-power community FM radio station in Sonora, California. A radio station has a surprising amount of work going on behind the scenes. Someone needs to maintain the programming schedule, keep track of what aired, and make information about the station available to listeners online.

I wanted to bring some of those functions together in one application. That became [Radiant](https://github.com/vwtyler/radiant), an open-source, self-hosted radio operations platform. What's been particularly fun about the project is that I've developed much of it in conversation with ChatGPT.

## From an idea to something I can actually use

I've used ChatGPT to help write scripts before. That's useful, but working directly with a GitHub repository feels like a different experience.

GitHub is where I keep the application code and its history. Through its GitHub integration, ChatGPT can inspect that code, make changes on a separate branch, and open a pull request — a proposed set of changes that I can review before accepting.

Instead of starting with a blank editor or trying to identify which part of the code needs attention, I can start with an idea.

Recently I wanted to reorganize Radiant's user management screen. Rather than having separate lists for users and invitations, I wanted a single list, a little pending label next to invited users, and controls for resending or deleting invitations and resetting passwords.

I could describe the interface I had in mind, discuss it, and have ChatGPT work through the changes to both the interface and the underlying application.

That is pretty cool. It isn't just generating an example of what a screen might look like. It's working on the application I actually use, taking into account the code that's already there.

And once I have something in front of me, I invariably think of something else. What if this information could also appear on the station website? What if the schedule could accommodate shows that only air on certain weekends? What other little administrative tasks could be made easier?

The project becomes a way of exploring ideas rather than just a means of implementing a predetermined list of features.

## The ideas get more interesting as the project grows

Radiant didn't appear out of nowhere. Earlier this year I worked on the station's internet audio stream. I moved the audio processing to [Liquidsoap](https://www.liquidsoap.info/), software that can assemble and route audio streams, and worked with [Icecast](https://icecast.org/), a streaming server that distributes audio to online listeners. I also automated the information that identifies what song is playing.

I've written about both [moving from Winamp to Liquidsoap](/posts/winamp-shoutcast-dsp-to-liquidsoap/) and [automating Icecast song information](/posts/icecast-metadata-systemd-service/).

Each of those projects solved a fairly specific problem. But once the pieces are in place, it becomes easier to imagine connecting them to something bigger. A programming schedule isn't just a calendar. It could also tell the website what's on the air, provide a starting point for reports, or help volunteers understand what is coming up next.

That's the part that gets my imagination going. How many small organizations have a collection of spreadsheets, manual processes, and disconnected systems that exist simply because nobody has had the time or resources to build something more appropriate?

Not every problem needs an application, of course. But the range of ideas worth exploring feels considerably wider than it did before.

## A conversation about how things should work

One of my favorite aspects of this process is that I can question a design while it's being developed.

For example, when I was separating Radiant's application code from the machinery that updates my own server, we initially set up a system that checked for changes at regular intervals. As we worked through how it operated, I wondered why we needed to check at all. GitHub already knows when the code changes. Couldn't it just tell the other system?

It could. We changed the approach, and the result was simpler. I've documented the setup in [this companion tutorial](/posts/radiant-separating-code-and-deployment/).

Another example is the station's programming schedule. A show that airs on the first and third Saturday of every month is not necessarily a show that airs every other Saturday. Think about a month with five Saturdays. The distinction might seem minor until you're the person whose show is scheduled incorrectly.

These are the kinds of details that make developing an application interesting. ChatGPT can help translate an idea into code, but the people who understand how the station works still have a lot to contribute. I can bring that knowledge into the conversation without having to begin every conversation at the level of a particular function or database query.

## Making the ideas real

There is a difference between seeing a promising change in a pull request and knowing it works. I still review the changes, check automated tests where available, and test the application. Radiant is running on a real server, and accepting a change can initiate an actual deployment.

I don't find that particularly discouraging. In fact, being able to work through the entire process — from a vague idea, to a proposed change, to something running on a server — is part of what makes this so interesting.

I've also used ChatGPT and GitHub to work on this blog. The same process of discussing a change, reviewing it, and incorporating it into an existing project works for writing as well as software.

The exciting thing for me isn't that an AI can produce a lot of code quickly. It's that I can spend more time exploring the things I'd like to make and less time getting to the point where I can try them.

Radiant started with a fairly ordinary question about how to make running a small radio station easier. Now I find myself looking at other bits of technology, at work and at home, and asking a slightly different question: what could I make that would work better?

That's a fun question to be able to act on.
