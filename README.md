# Enzo Neault

Développeur depuis 2016, je construis des applications de bout en bout : le back avec Laravel, Symfony, NestJS et FastAPI, le front avec React et Vue, le natif avec React Native et Tauri, les agents IA avec LangGraph, le déploiement sur Kubernetes.

[CV et parcours](https://www.enzoneault.dev) · [LinkedIn](https://www.linkedin.com/in/enzoneault)

## En ce moment : Farsight

**[Farsight](https://askfarsight.com)** est un agent de recherche en langage naturel sur l’esport League of Legends. On lui pose une question comme « Résultats de Chovy à tous les Worlds » ou « Qui prend le plus souvent le premier dragon au MSI 2023 ? », et il répond avec un tableau triable, une synthèse et des liens vers ses sources.

- Les questions courantes passent par des outils SQL typés. Le modèle n’écrit du SQL que lorsque ces outils ne suffisent pas, et ce SQL est contrôlé puis exécuté en lecture seule.
- Les données viennent de Leaguepedia et sont mises à jour chaque jour, sans redéploiement.
- En bêta : un mode conversation avec des comptes et des fils enregistrés, et une authentification gérée par Clerk.
- Next.js, TypeScript, AI SDK, Postgres (Neon), Clerk, Vercel.

**[Essayer Farsight](https://askfarsight.com)** · [Code source](https://github.com/AzaWoodyy/farsight)

## Autres projets

- **[homelab-ai](https://github.com/AzaWoodyy/homelab-ai)** — Un serveur IA auto-hébergé : LLM locaux, voix hors ligne et dashboard de gestion accessible via Tailscale. PowerShell, React, Ollama.
- **[WorkBridge](https://github.com/AzaWoodyy/WorkBridge)** — Une application desktop locale qui réunit GitLab, ClickUp et Rocket.Chat dans une boîte de réception et un agenda personnel. Electron, TypeScript.
- **[x-karakeep-sync](https://github.com/AzaWoodyy/x-karakeep-sync)** — Archivage automatique des favoris X dans Karakeep, avec déduplication et conservation des archives. JavaScript, API X, OAuth 2.0 PKCE.
- **[enzoneault.dev](https://github.com/AzaWoodyy/enzoneault.dev)** — Mon site CV, avec une interface épurée et un fond ASCII interactif. Next.js, Bun, Tailwind CSS.
