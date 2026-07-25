# EBOK Forum 🗣️🏀

> **L'espace d'échange de la communauté basket de la galaxie EBOK.**
> Repo réservé — le développement n'a pas encore commencé.

## Le futur contenu

EBOK Forum sera le lieu où les membres de la galaxie (joueurs, coachs,
dirigeants, parents, passionnés) échangent entre eux :

- **Catégories de discussion** : entraînement, tactique, arbitrage, vie de
  club, matériel, mercato amateur, coin des coachs, coin des parents…
- **Fils de discussion** : questions/réponses, conseils, débats, retours
  d'expérience.
- **Profils communautaires** : chaque message est signé du compte unique EBOK
  (« 1 compte, 10 outils ») — pseudo, avatar et badges partagés avec le reste
  de la galaxie.
- **Modération** : signalement, chartes par catégorie, rôle modérateur confié
  à des membres de confiance.
- **Passerelles avec les autres outils** : partager un événement EBOK Event,
  une annonce EBOK Mercato ou une vidéo EBOK Video directement dans un fil.

## Principes

- Bienveillance et respect d'abord : le forum est un vestiaire, pas un ring.
- Français d'abord, ouvert à toute la communauté francophone.
- Gratuit pour les membres.

## Stack prévue (standard de la galaxie)

- **Next.js** (App Router) déployé sur **Vercel** — sous-domaine
  `forum.ebok.fr`
- **Clerk** pour le compte unique EBOK (voir `docs/AUTH.md` du repo
  [EBOK-BASKETBALL](https://github.com/marleyebok/EBOK-BASKETBALL))
- **Neon Postgres**, schéma `forum` + référence à la table partagée
  `shared.users`
- Barre commune `ebok-galaxy.js` en haut de page, comme sur toutes les apps

## ⚠️ Compte unique EBOK (Clerk) — à faire dès la création de l'app

Ne pas repartir sur un système d'auth maison : cette app doit se connecter
dès le départ à l'instance Clerk **partagée** de la galaxie (compte unique
« 1 compte, 10 outils », domaine `clerk.ebok.fr`). Reprendre le schéma déjà
en place sur **EBOK-WORKOUT** et **EBOK-MEDIAS** :

- `@clerk/nextjs`, `<ClerkProvider>` avec la clé publiable de la galaxie en
  repli (`pk_live_Y2xlcmsuZWJvay5mciQ`, publique — pas de risque à la coder en dur).
- Middleware `clerkMiddleware` en repli silencieux (fail-open) tant que
  `CLERK_SECRET_KEY` n'est pas configurée, pour ne jamais casser le site public.
- Admin = allowlist d'e-mails Clerk (`ADMIN_EMAILS`), `marley.ebok@gmail.com`
  admin d'office — voir `lib/admin.ts` sur EBOK-WORKOUT / EBOK-MEDIAS.
- Détail complet du plan : `docs/AUTH.md` du repo
  [EBOK-BASKETBALL](https://github.com/marleyebok/EBOK-BASKETBALL).

## Statut

🟡 **Bientôt** — repo créé pour réserver la place dans la galaxie.
Le développement démarrera après la mise en place du compte unique
(Phases 2–3 de la roadmap).
