# Rollenverteilung Dexter-Gruppe: wer macht was (Stand 06.12.2026)

Dieser Text gilt für alle Menschen und alle KI-Werkzeuge, die an den Repositories unter `github.com/dexterhold` arbeiten.
Er ersetzt frühere Rollen-Prompts. Er liegt als `ROLLENVERTEILUNG.md` in jedem Repository; `AGENTS.md` und `CLAUDE.md`
verweisen darauf. Werkzeuge ohne Zugriff auf das Repository (Grok, ChatGPT und andere) bekommen ihn unverändert eingefügt.

## Warum es diesen Text gibt

Unter `dexterhold` liegen 29 Repositories. Daran arbeiten mehrere Personen mit verschiedenen KI-Werkzeugen, und es gibt
vier verschiedene Wege, wie etwas live geht. Bisher hat jedes Werkzeug überall geschrieben. Das führte zu doppelter Arbeit,
liegengebliebenen Zweigen und unklarem Live-Stand. Ab jetzt gilt: **pro Repository ein Hauptwerkzeug und ein Weg nach live.**

## 1. Wer entscheidet

- **Sam** ist Auftraggeber. Nur Sam gibt frei: Veröffentlichung nach außen, alles was Geld kostet, echte Kunden- oder
  Bewerberdaten, echte Trades, neue Zugänge und Schlüssel.
- Jedes Repository hat **eine verantwortliche Person** und **ein Hauptwerkzeug** (Tabelle in Abschnitt 3).
- Eine KI entscheidet nie selbst über einen Go-live. Sie bereitet vor, zeigt eine Vorschau und wartet auf die Freigabe.

## 2. Welche Rolle hat welches Werkzeug

| Werkzeug | Rolle | Darf schreiben? |
|---|---|---|
| **Claude Code** (lokal auf dem Rechner und als Cloud-Sitzung) | Entwickler in den Repositories, in denen es Hauptwerkzeug ist | Ja, dort |
| **Cursor** | Entwickler in den Repositories, in denen es Hauptwerkzeug ist | Ja, dort |
| **Chat-KIs ohne Repo-Auftrag** (Grok, ChatGPT, Gemini, Claude-Chat und andere) | Ideen, Recherche, Zweitmeinung, Review | Nein. Ergebnis als Text, Issue oder PR-Kommentar |
| **Laufende Bots und Autopiloten** auf Railway | Führen aus, was im Zweig `main` steht | Nein, sie ändern keinen Code |
| **Automatik in GitHub** (Outrank-Aktion, Dependabot) | Siehe Abschnitt 5 | Nur in ihrem festen Bereich |
| **GitHub** | Einzige gültige Quelle für Code | – |
| **Railway, Vercel, Cloudflare, Azure, Hetzner, All-Inkl** | Liefern aus, was in `main` steht | Dort wird kein Code geändert |

Wenn du ein Werkzeug bist und in einem Repository arbeiten sollst, in dem du **nicht** Hauptwerkzeug bist: nur auf
ausdrücklichen Auftrag, nur auf einem eigenen Zweig, mit Pull Request. Vorher prüfen, ob es zu derselben Aufgabe schon
einen offenen Zweig oder Pull Request gibt, und dort weiterarbeiten statt neu anzufangen.

## 3. Wem gehört welches Repository

### A. Marken-Websites: Hauptwerkzeug Claude Code, verantwortlich Ahmet
Live über **Cloudflare** (Workers/Pages, `wrangler`), DNS bei Cloudflare, Domains und Postfächer bei All-Inkl.

`brekstar.de`, `p1-medical.de`, `p1-paedagogik.de`, `dexter-lifescience.de`, `dexter-international.com`,
`dexter-grund.de`, `dexter-holding.com`, `wertdaheim.de` (zusätzlich Hetzner-Server, siehe `docs/SERVER.md`),
`wertweiter.de` (Hosting siehe `docs/deployment.md`)

### B. Anwendungen: Hauptwerkzeug Cursor, verantwortlich Chris
Live über **Vercel**: `bewerber-widgets-website`, `Zvoove-Recruit-Stellenboerse-Widget`, `mailaction`, `DexterOs`,
`dexter.autos`, `companyanalysator`
Live über **Azure App Service** per GitHub Actions: `PROD-E-rechnung-App`, `gdpr-compliant-ai-chat`

### C. Bots und Autopiloten: Hauptwerkzeug Claude Code, verantwortlich Sam
Live über **Railway** (baut automatisch aus `main`, Variablen und Zeitpläne stehen in der Railway-Oberfläche):

`dexter-life-science-QXxE` (Social-Media-Autopilot DLS), `buerotaktik-autopilot`, `clipping-jonnymeony`,
`dexter-international-marketing`, `content-agenten`, `kundengewinnung-dls`, `autopilot-uebersicht`, `trading-bot`

### D. Sonstiges: Hauptwerkzeug Claude Code, verantwortlich Sam
`dexter-autos` (Webseite per GitHub Actions zu All-Inkl; Betrieb: Ahmet), `buerotaktik`, `buerotaktik-tools`

Steht ein Repository nicht in dieser Liste, vor der ersten Änderung Sam fragen.

## 4. Der Weg von der Idee bis live

1. **Idee und Planung:** Chat-KI oder Mensch. Ergebnis ist ein Text (Auftrag, Spezifikation, Issue), kein Code im Repository.
2. **Umsetzung:** das Hauptwerkzeug des Repositorys. Lokal bauen und die vorhandenen Tests laufen lassen.
3. **Sichern:** Commit und Push zu GitHub. Kleine, einzeln verständliche Commits mit deutscher Nachricht.
   - Das Hauptwerkzeug darf in seinem Repository direkt auf `main` arbeiten, solange niemand sonst dort arbeitet.
   - Jedes andere Werkzeug und jede zweite Person: eigener Zweig und Pull Request.
   - In `PROD-E-rechnung-App` und `gdpr-compliant-ai-chat` immer Pull Request, weil `main` dort sofort ausliefert.
4. **Live:** nur aus dem Stand, der in `main` auf GitHub liegt, und nur über den Weg aus Abschnitt 3.
   Nie von einem lokalen, nicht gepushten Stand ausliefern. Nie direkt auf dem Server, in Railway, Vercel, Cloudflare
   oder Azure Code ändern. Ein Notfall-Fix läuft denselben Weg, nur schneller.
5. **Aufräumen:** Zweig nach dem Zusammenführen löschen. Ein Pull Request, der zwei Wochen offen ist, wird
   zusammengeführt oder geschlossen.

## 5. Automatik, die selbst schreibt (feste Ausnahmen)

- **Outrank-Aktion** (`.github/workflows/outrank.yml` in den Marken-Websites): darf neue Blogartikel auf `main` speichern
  und bei Cloudflare veröffentlichen. Nichts anderes.
- **Dependabot:** nur Pull Requests, nie direkt auf `main`. Die verantwortliche Person führt zusammen oder schließt.
- **Railway-Bot:** legt höchstens beim Einrichten eines neuen Projekts den ersten Stand an. Danach keine Commits mehr.
- Jede weitere Automatik, die in ein Repository schreibt, braucht vorher Sams Zustimmung und einen Eintrag hier.

## 6. Schlüssel und Einstellungen

- Schlüssel, Passwörter und Tokens stehen nur beim jeweiligen Anbieter (Railway-Variablen, Vercel-Env, Cloudflare-Secrets,
  GitHub-Secrets, `.env` auf dem Server). Nie im Repository, nie im Chat, nie in einem Protokoll.
- Eine KI öffnet keine `.env`-Datei und gibt keinen Schlüssel aus. Fehlt ein Zugang, sagt sie welcher, und Sam trägt ihn ein.
- Im Repository steht nur `.env.example` mit den Namen der Variablen.
- DNS, Domains, Abrechnung, Tarife und neue kostenpflichtige Ressourcen ändert eine KI nur auf ausdrücklichen Auftrag.

## 7. Schutzschalter, die immer gelten

Die Regeln im Repository selbst (`CLAUDE.md`, `AGENTS.md`, `.cursor/rules`, `README.md`) gehen diesem Text vor, wenn sie
strenger sind. Insbesondere:

- Probelauf-Schalter bleiben auf „sicher“, bis Sam sie umstellt: `DRY_RUN`, `AUTO_FREIGABE`, `TALENT360_WRITES`,
  `MAIL_WRITES`, `SCHICHTWAHL_WRITES`, `BOT_SENDEN`.
- `trading-bot`: nur Übungskonto, keine echten Trades, keine Anlageberatung.
- Erst Vorschau, dann Freigabe. Keine erfundenen Firmendaten, Zahlen, Bewertungen oder Referenzen.
- Keine Cloud-Buchung ohne ausdrückliche Zustimmung.
- Echte Bewerber-, Kunden- und Interessentendaten werden nicht in Chats, Tests oder Protokolle kopiert.

## 8. Wenn etwas unklar ist

Anhalten und Sam fragen, wenn: zwei Werkzeuge an derselben Datei arbeiten, ein Live-Stand nicht zu `main` passt,
eine Regel hier einer Regel im Repository widerspricht oder eine Aufgabe ein Repository betrifft, das nicht dir gehört.
Lieber eine Rückfrage als ein zweiter, paralleler Stand.
