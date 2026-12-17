# Atelier Durand — guide pour les assistants de code

Démo d'un assistant documentaire (Next.js, TypeScript) pour une PME fictive,
un bureau d'études thermique. Le chat ne doit répondre qu'à partir de notes
internes et citer sa source. Le détail (passerelle IA, mode secours sans clé)
est dans `README.md` ; ne le lire que si la tâche le demande.

## Où est quoi

| Chemin | Rôle |
|---|---|
| `app/layout.tsx`, `app/page.tsx` | mise en page et page d'accueil (App Router) |
| `content/docs/` | notes internes en Markdown, la seule base de réponse de l'assistant |
| `lib/ratelimit.ts` | plafond de questions par adresse IP |
| `lib/types.ts` | types partagés |
| `next.config.ts`, `eslint.config.mjs`, `tsconfig.json` | configuration |

## Vérifier un changement

Scripts de `package.json` :

```bash
npm test        # tsx --test lib/retrieve.test.ts
npm run lint    # eslint
npm run build   # next build
```

Attention : `npm test` vise `lib/retrieve.test.ts`, qui n'est pas dans le dépôt
à ce jour, et le README annonce huit notes alors que `content/docs/` n'en
contient qu'une ; `app/page.tsx` importe aussi `components/` et `lib/documents`,
absents. Le dépôt est donc incomplet : ne pas supposer que le test ou
le build passent, le dire si on ne les a pas lancés. Aucune CI.

## Règles du projet

- L'entreprise, les tarifs et les procédures sont fictifs : ne pas y mettre de
  données réelles.
- L'assistant ne répond qu'à partir de `content/docs/`, cite le document
  source et dit quand la question sort de la base. Sans clé ou si la passerelle
  échoue, le mode secours (recherche par mots-clés) doit rester utilisable.
- Les questions sont limitées à 500 caractères, avec un plafond par adresse IP.
- Aucune clé dans le dépôt : la clé de passerelle se pose en variable
  d'environnement.
- Le serveur de développement écoute sur le port 43123 (`npm run dev`).
- Textes, contenus et README en français.
