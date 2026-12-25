<a href="https://roycekim.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="Royce Kim. I usually have to try it myself." width="100%">
  </picture>
</a>

Hi, I'm Royce. I'm a software engineer who ended up as a forward deployed lead for custom AV. I build the control system, the monitoring and the AI assistant around it, and then I make it work in the client's building.

## What I build

### An agent fleet

I run persistent AI agents and short-lived coding workers on my own machines, and I reach them from Discord and Telegram. Each coding worker gets its own git worktree, and its work goes through review and tests before it lands. [Observatory](https://roycekim.com/projects/observatory.html) is the control plane I built for it (Python and Flask, with a UI based on [Paperclip](https://github.com/paperclipai/paperclip)), where I see what each agent is doing and approve the risky stuff. A task that fails its checks gets passed up to a stronger model. There is a [live demo](https://roycekim.com/observatory-demo/) with made-up data.

### Engram

[Engram](https://roycekim.com/projects/engram.html) is the long-term memory for those agents. It's a self-hosted [Honcho](https://github.com/plastic-labs/honcho) server (by Plastic Labs) that I extended, with Postgres, pgvector and my own model gateway in front. A change to it goes to a staging copy with a restore test before it reaches production.

### A job board with an MCP server

My [job board](https://roycekim.com/projects/job-board.html) scores each posting and puts together a tailored résumé for the ones worth applying to. I built an MCP server on it with eight tools, so an outside AI agent can read the jobs, fetch the résumé and record what happened when it applied.

### Control systems

At Darim Systems I built [TCON](https://roycekim.com/projects/tcon.html), which runs the audio, video and cameras of four banquet halls from one place. It's Node.js, SQLite and MQTT with a Next.js dashboard and a Kotlin tablet app, and it talks to the Yamaha DM7 mixer, the video matrix and the RS-485 panels through its own drivers. I also built a Python app that moves three PTZ cameras to stored presets based on which of 25 microphones is live.

### pylearn

[pylearn](https://github.com/roycekim99/pylearn) is a Python course you run on your own computer, one small file at a time.

### A tabletop AR game

For my UC Davis capstone, our team built a [multiplayer tabletop augmented reality game](https://github.com/roycekim99/iOS-AR-Project) for iOS. I built the Node.js backend and the iOS client.

## Writing

- [How to set up a personal CI/CD pipeline using Gitea](https://roycekim.com/case-studies/hosting-my-own-code.html)
- [Engram: how to use Claude with Honcho to save costs](https://roycekim.com/case-studies/better-memory-for-my-ai-agents.html)
- [How to use Discord to interface your Claude Code](https://roycekim.com/case-studies/assistant-on-my-phone.html)
- [Learning how Cloudflare works](https://roycekim.com/case-studies/websites-without-open-ports.html)

[All case studies](https://roycekim.com/case-studies/) and [all projects](https://roycekim.com/projects/)

## Tools I use

Python, TypeScript, Node.js, Go, Kotlin, FastAPI, Flask, Next.js, PostgreSQL, pgvector, SQLite, Redis, Qdrant, MQTT, Docker, Gitea Actions, Prometheus, Grafana, Tailscale, Claude and MCP.

## Say hi

If you want to talk about agents, control systems or self-hosting, [say hi](https://roycekim.com/contact/).
