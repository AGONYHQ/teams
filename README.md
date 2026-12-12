# AGONY Esports HQ

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { useState } from "react";

import banner from "@/assets/agony-banner.png.asset.json";
import emblem from "@/assets/agony-emblem.png.asset.json";

const DISCORD_URL = "https://discord.gg/9tCTDyVk6c";

const roster: { name: string; region: string; photo: string }[] = [];

// Placeholder staff until the real names and roles are provided.
const staff = [
  { id: "founder", name: "Vyzno", role: "Founder" },
  { id: "co-founder", name: "Alex", role: "Founder" },
  { id: "manager", name: "𝚂𝚙𝚒𝚔𝚢𝚢, Apollo, Scar, hwip2", role: "Team Manager" },
];

const socials = [
  {
    label: "Discord",
    href: DISCORD_URL,
    path: "M20 5.3A18 18 0 0 0 15.6 4l-.6 1.2a16 16 0 0 0-6 0L8.4 4A18 18 0 0 0 4 5.3 19 19 0 0 0 .7 18a18 18 0 0 0 5.5 2.8l1.1-1.8a11 11 0 0 1-1.8-.9l.4-.3a13 13 0 0 0 12.2 0l.4.3-1.8.9 1.1 1.8A18 18 0 0 0 23.3 18 19 19 0 0 0 20 5.3ZM8.3 15.3c-1.1 0-2-1-2-2.3s.9-2.3 2-2.3 2 1 2 2.3-.9 2.3-2 2.3Zm7.4 0c-1.1 0-2-1-2-2.3s.9-2.3 2-2.3 2 1 2 2.3-.9 2.3-2 2.3Z",
  },
  {
    label: "YouTube",
    href: "https://www.youtube.com/@AgonyHQEsports",
    path: "M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z",
  },
  {
    label: "TikTok",
    href: "https://tiktok.com/@agonyesports2x",
    path: "M16.6 2h-3.4v13.4a2.9 2.9 0 1 1-2.9-2.9c.3 0 .6 0 .9.1V9.1a6.3 6.3 0 1 0 5.4 6.3V8.6a8 8 0 0 0 4.6 1.5V6.7a4.7 4.7 0 0 1-4.6-4.7Z",
  },
  {
    label: "X",
    href: "https://x.com/@TeamAgony__/",
    path: "M18.901 1.153h3.68l-8.04 9.19L24 22.846h-7.406l-5.8-7.584-6.638 7.584H.474l8.6-9.83L0 1.154h7.594l5.243 6.932ZM17.61 20.644h2.039L6.486 3.24H4.298Z",
  },
  {
    label: "Twitch",
    href: "https://www.twitch.tv/agonyhqesports?sr=a",
    path: "M11.571 4.714h1.715v5.143H11.57zm4.715 0H18v5.143h-1.714zM6 0L1.714 4.286v15.428h5.143V24l4.286-4.286h3.428L22.286 12V0zm14.571 11.143l-3.428 3.428h-3.429l-3 3v-3H6.857V1.714h13.714Z",
  },
];

// The home route ships no og:image, so serve-time hosting can inject the
// project's social preview (explicit og:image or latest screenshot).
export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title: "AGONY Esports HQ — AGONYHQ Fortnite Team | Est. 2026" },
      {
        name: "description",
        content:
          "AGONY Esports HQ (AGONYHQ) is a competitive Fortnite esports team, est. 2026. Meet the pro roster and follow AGONY on TikTok, Twitch and Discord.",
      },
      { property: "og:title", content: "AGONY — AGONYHQ Fortnite Division" },
      {
        property: "og:description",
        content: "Five players, one lobby. Meet the AGONYHQ Fortnite roster.",
      },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: Index,
});

const navLink = "text-sm font-medium text-muted-foreground transition-colors hover:text-foreground";
const discordButton =
  "rounded-md bg-primary px-4 py-2 text-sm font-semibold text-primary-foreground transition hover:bg-primary-glow";

function Index() {
  const [menuOpen, setMenuOpen] = useState(false);
  const closeMenu = () => setMenuOpen(false);

  return (
    <div className="min-h-screen bg-background font-sans text-foreground">
      <header className="sticky top-0 z-50 border-b border-border bg-background/80 backdrop-blur-md">
        <div className="mx-auto flex max-w-6xl items-center justify-between px-4 py-3">
          <a href="#top" className="flex items-center gap-2">
            <img
              src={emblem.url}
              alt="AGONYHQ emblem"
              width={678}
              height={514}
              draggable={false}
              className="h-8 w-auto"
            />
            <span className="font-display text-lg font-black tracking-widest">AGONY</span>
          </a>
          <nav className="hidden items-center gap-8 md:flex">
            <a href="#roster" className={navLink}>
              Roster
            </a>
            <a href="#staff" className={navLink}>
              Staff
            </a>
            <a href="#community" className={navLink}>
              Community
            </a>
            <a href={DISCORD_URL} target="_blank" rel="noreferrer" className={discordButton}>
              Join Discord
            </a>
          </nav>
          <button
            type="button"
            className="rounded-md border border-border px-3 py-2 text-sm md:hidden"
            aria-expanded={menuOpen}
            aria-label="Toggle menu"
            onClick={() => setMenuOpen((open) => !open)}
          >
            Menu
          </button>
        </div>
        {menuOpen && (
          <nav className="flex flex-col gap-4 border-t border-border px-4 py-4 md:hidden">
            <a href="#roster" className={navLink} onClick={closeMenu}>
              Roster
            </a>
            <a href="#staff" className={navLink} onClick={closeMenu}>
              Staff
            </a>
            <a href="#community" className={navLink} onClick={closeMenu}>
              Community
            </a>
            <a
              href={DISCORD_URL}
              target="_blank"
              rel="noreferrer"
              className={`${discordButton} text-center`}
              onClick={closeMenu}
            >
              Join Discord
            </a>
          </nav>
        )}
      </header>

      <section id="top" className="relative overflow-hidden bg-hero-glow">
        <div className="mx-auto flex max-w-6xl flex-col items-center px-4 py-24 text-center sm:py-32">
          <img
            src={emblem.url}
            alt="AGONYHQ emblem"
            width={678}
            height={514}
            fetchPriority="high"
            draggable={false}
            className="h-32 w-auto drop-shadow-[0_0_40px_var(--primary)] sm:h-44"
          />
          <p className="mt-8 font-display text-xs tracking-[0.4em] text-silver">
            AGONYHQ · EST. 2026
          </p>
          <h1 className="mt-3 font-display text-6xl font-black tracking-tight text-chrome sm:text-8xl">
            AGONY
          </h1>
          <p className="mt-5 max-w-xl text-lg text-muted-foreground">
            Five players, one lobby. We drop, we rotate, we hold the endgame — chase us through the
            FNCS.
          </p>
          <div className="mt-8 flex flex-col gap-3 sm:flex-row">
            <a
              href="#roster"
              className="rounded-md bg-primary px-7 py-3 font-semibold text-primary-foreground shadow-glow transition hover:bg-primary-glow"
            >
              Meet the Roster
            </a>
          </div>
        </div>
      </section>

      <section id="roster" className="mx-auto max-w-6xl scroll-mt-20 px-4 py-20">
        <div className="mb-10">
          <p className="font-display text-xs tracking-[0.3em] text-primary-glow uppercase">
            Fortnite
          </p>
          <h2 className="mt-2 font-display text-3xl font-extrabold text-chrome sm:text-4xl">
            Pro Roster
          </h2>
        </div>
        <div className="grid gap-5 sm:grid-cols-2 lg:grid-cols-5">
          {roster.map((player) => (
            <article
              key={player.name}
              className="group relative overflow-hidden rounded-xl border border-border bg-card p-5 transition hover:-translate-y-1 hover:border-primary hover:shadow-glow"
            >
              <div className="relative flex aspect-square items-center justify-center overflow-hidden rounded-lg bg-jersey ring-1 ring-primary/25 ring-inset">
                <img
                  src={player.photo}
                  alt={`${player.name} player photo`}
                  width={712}
                  height={622}
                  loading="lazy"
                  className="absolute inset-0 size-full object-cover"
                />
                <span className="absolute top-2 left-2 rounded bg-primary px-1.5 py-0.5 font-display text-[9px] font-black tracking-[0.2em] text-primary-foreground">
                  PRO
                </span>
                <span className="absolute bottom-2 left-2 font-display text-[10px] font-bold tracking-[0.22em] text-silver">
                  {player.region}
                </span>
              </div>
              <h3 className="mt-4 font-display text-xl font-extrabold">{player.name}</h3>
            </article>
          ))}
        </div>
      </section>

      <section id="staff" className="mx-auto max-w-6xl scroll-mt-20 px-4 py-20">
        <div className="mb-10">
          <p className="font-display text-xs tracking-[0.3em] text-primary-glow uppercase">
            Meet the
          </p>
          <h2 className="mt-2 font-display text-3xl font-extrabold text-chrome sm:text-4xl">
            Founders / Main Staff Team
          </h2>
        </div>
        <div className="grid gap-5 sm:grid-cols-2 lg:grid-cols-5">
          {staff.map((member) => (
            <article
              key={member.id}
              className="group relative overflow-hidden rounded-xl border border-border bg-card p-5 transition hover:-translate-y-1 hover:border-primary hover:shadow-glow"
            >
              <div className="relative flex aspect-square items-center justify-center overflow-hidden rounded-lg bg-jersey ring-1 ring-primary/25 ring-inset">
                <img
                  src={emblem.url}
                  alt=""
                  width={678}
                  height={514}
                  loading="lazy"
                  draggable={false}
                  className="h-auto w-3/5 opacity-80"
                />
                <span className="absolute top-2 left-2 rounded bg-primary px-1.5 py-0.5 font-display text-[9px] font-black tracking-[0.2em] text-primary-foreground uppercase">
                  Staff
                </span>
              </div>
              <h3 className="mt-4 font-display text-xl font-extrabold">{member.role}</h3>
              {member.name && <p className="mt-1 text-sm text-muted-foreground">{member.name}</p>}
            </article>
          ))}
        </div>
      </section>

      <section aria-label="AGONYHQ banner" className="mx-auto max-w-6xl px-4 pt-16">
        <img
          src={banner.url}
          alt="AGONYHQ — Est. 2026. Follow the squad on Discord, YouTube, TikTok, X and Twitch."
          width={1080}
          height={360}
          loading="lazy"
          className="w-full rounded-xl border border-border shadow-glow"
        />
      </section>

      <footer id="community" className="scroll-mt-20">
        <div className="mx-auto flex max-w-6xl flex-col items-center gap-6 px-4 py-16 text-center">
          <img
            src={emblem.url}
            alt="AGONYHQ emblem"
            width={678}
            height={514}
            loading="lazy"
            draggable={false}
            className="h-12 w-auto"
          />
          <p className="font-display text-xl font-black tracking-widest text-chrome">
            JOIN THE AGONY
          </p>
          <p className="font-display text-sm font-bold tracking-[0.25em] text-primary-glow uppercase">
            Follow Our Socials!
          </p>
          <div className="flex flex-wrap justify-center gap-3">
            {socials.map((social) => (
              <a
                key={social.label}
                href={social.href}
                target="_blank"
                rel="noreferrer"
                aria-label={social.label}
                className="flex size-11 items-center justify-center rounded-full border border-border text-silver transition hover:border-primary hover:bg-primary hover:text-primary-foreground"
              >
                <svg viewBox="0 0 24 24" className="size-5 fill-current" aria-hidden="true">
                  <path d={social.path} />
                </svg>
              </a>
            ))}
          </div>
          <p className="text-xs text-muted-foreground">© 2026 AGONYHQ. All rights reserved.</p>
        </div>
      </footer>
    </div>
  );
}
```
