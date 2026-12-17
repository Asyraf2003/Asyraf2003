<div align="center">

# Hi, I'm Asyraf Mubarak <img src="./img/Hi.gif" width="32" alt="">

**Software engineering student · Backend systems · Linux infrastructure · Defensive security**

[Arch Blueprint](https://github.com/Asyraf2003/arch-blueprint) · [GlassPos](https://github.com/Asyraf2003/GlassPos) · [SchoolAI](https://github.com/Asyraf2003/schoolai) · [AI Thinking](https://github.com/Asyraf2003/ai-thinking) · [Email me](mailto:asyrafmubarak738@gmail.com)

</div>

I build software for a repair workshop and a school, and I write Rust tools for the Arch Linux laptop I use every day. I like turning questions from daily use into regression tests. What happens to stock when a sale is corrected? Should my laptop switch networks after a single strong Wi-Fi reading?

## Featured work

### [Arch Blueprint](https://github.com/Asyraf2003/arch-blueprint) · Linux workstation automation

**Rust · Arch Linux · Wayland · labwc · systemd · PipeWire · NetworkManager**

I wrote a Rust CLI and background services for my Zenbook. They start a Wayland session with labwc, manage live wallpapers with mpvpaper and route audio between devices. I can test how the laptop chooses a Wi-Fi access point by replaying scans without touching the network.

[Try the CLI](https://github.com/Asyraf2003/arch-blueprint#try-the-cli-without-installing) · [Follow a Wi-Fi decision](https://github.com/Asyraf2003/arch-blueprint#how-blueprint-chooses-wi-fi)

### [GlassPos](https://github.com/Asyraf2003/GlassPos) · Workshop point of sale

**Laravel 12 · PHP · MySQL · Pest · PHPStan**

GlassPos replaced paper records at a repair workshop. A single sale can combine labor, parts from stock and outside purchases. The system tracks how corrections and refunds affect payments, inventory and reports so staff can reconcile them later.

[September 2026 checks](https://github.com/Asyraf2003/GlassPos#engineering-evidence) · 1,849 passing tests · 14,308 assertions · 0 PHPStan errors

### [SchoolAI](https://github.com/Asyraf2003/schoolai) · Multilingual school platform

**Laravel 13 · PHP · Tailwind CSS · S3-compatible storage**

School staff manage admissions content and media in Indonesian, English and Arabic. The public site supports right-to-left layouts, and separate portals give administrators, teachers and students access to the tools for their roles.

[Live site](https://almustaqbal.sch.id) · [October 2026 checks](https://github.com/Asyraf2003/schoolai#verification-snapshot) · 304 passing tests · 3,487 assertions

### [AI Thinking](https://github.com/Asyraf2003/ai-thinking) · Portable AI skills and workflows

**Markdown · Rust · Git · Cross-vendor AI tooling**

A long-term home for my curated AI skills, operating principles and handoff protocols. The goal is to tune how AI assistants work once, use the same rules across different tools and models, and restore the entire setup from Git on a new machine. Instructions stay readable in Markdown, measurable tooling moves to Rust when deterministic execution matters, and decisions stay tracked so any new session can pick up without prior chat history.

[Blueprint](https://github.com/Asyraf2003/ai-thinking/blob/main/control/BLUEPRINT.md) · [Working principles](https://github.com/Asyraf2003/ai-thinking/blob/main/PERSONALITY.md)

## Projects in development

- **MiawPOS** · [Go API](https://github.com/Asyraf2003/meawpos-api) and [React client](https://github.com/Asyraf2003/miawpos-ui). What if a cashier loses the connection just after a sale goes through? The client reuses the same key on retry so the server can return the original sale.
- **[AsCloud](https://github.com/Asyraf2003/ascloud-api)** · A Go API and worker for static sites. A ZIP upload becomes a versioned release on S3, so a site owner can switch back to an earlier version without uploading it again.

## Tools I work with

- **Backend** — PHP, Laravel, Go, REST APIs and SQL
- **Frontend** — TypeScript, React, Vite and Tailwind CSS
- **Systems** — Rust, Arch Linux, Wayland, labwc, systemd and Docker
- **Quality and security** — regression testing, static analysis, CI, OAuth, role-based access control and encrypted backups

Reach me at [asyrafmubarak738@gmail.com](mailto:asyrafmubarak738@gmail.com).
