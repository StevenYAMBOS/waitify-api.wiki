# Base de données Feedverse

**Mise à jour :** 27-12-2025

[![Postgres](https://img.shields.io/badge/Postgres-%23316192.svg?logo=postgresql&logoColor=white)](#)

## Bonnes pratiques

- Les tables sont au pluriel et en minuscule (exemple : `users`)
- Les champs avec des références ont une majuscule et se terminent par `Id`
- Utilisation des UUID comme clés primaires pour éviter les collisions
- Contraintes de clés étrangères avec CASCADE pour maintenir l'intégrité
- Tous les timestamps incluent la timezone (TIMESTAMP WITH TIME ZONE)
- Utilisation de JSONB pour les données structurées variables
- Index optimisés pour les requêtes fréquentes
- Convention de nommage cohérente pour tous les objets
- Architecture multi-scénarios supportée nativement
- Gestion des handles unique par scénario pour éviter les conflits

## Configuration PostgreSQL requise

### Extensions nécessaires

```sql
-- Extension UUID pour génération d'identifiants
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Extension pour expressions régulières avancées (si nécessaire pour recherche)
CREATE EXTENSION IF NOT EXISTS "pg_trgm";
```

## Architecture multi-scénarios

L'architecture permet à un utilisateur de créer et gérer plusieurs scénarios narratifs. Chaque scénario est un univers indépendant avec ses propres profils et posts. La séparation entre `users` (compte utilisateur) et `profiles` (personnages dans les scénarios) garantit une flexibilité maximale pour la création narrative.

### Relation utilisateur-scénario

- **1 utilisateur → N scénarios** (création et participation)
- **1 scénario → N profils** (personnages dans l'univers)
- **1 utilisateur → N profils par scénario** (incarnation de plusieurs personnages)

## Tables principales

### Table `users`

**Description :** Représente les comptes utilisateurs de la plateforme Feedverse. Cette table stocke les informations personnelles et d'authentification. Les utilisateurs peuvent créer des scénarios et incarner plusieurs profils narratifs dans chaque scénario.

```sql
CREATE TABLE IF NOT EXISTS users (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  username      text NOT NULL,
  name          text,
  email         text,
  password_hash text,
  avatar_url    text NOT NULL,
  settings      jsonb NOT NULL DEFAULT '{}'::jsonb,
  created_at    timestamptz NOT NULL DEFAULT now(),
  updated_at    timestamptz
);

-- Index pour les performances
CREATE UNIQUE INDEX IF NOT EXISTS users_username_uidx ON users (lower(username));
CREATE UNIQUE INDEX IF NOT EXISTS users_email_uidx ON users (lower(email)) WHERE email IS NOT NULL;
```

**Explications des colonnes :**

- `id` : Identifiant unique UUID généré automatiquement
- `username` : Nom d'utilisateur unique (insensible à la casse)
- `name` : Nom d'affichage public de l'utilisateur
- `email` : Adresse email, nullable car certains providers OAuth peuvent masquer l'email
- `password_hash` : Hash bcrypt du mot de passe, nullable pour les comptes OAuth uniquement
- `avatar_url` : URL de l'image de profil de l'utilisateur
- `settings` : Configuration personnalisée de l'utilisateur au format JSONB (darkMode, showTimestamps)
- `created_at` : Timestamp de création du compte
- `updated_at` : Timestamp de dernière modification

**Structure du champ `settings` (JSONB) :**

```json
{
  "showTimestamps": true,
  "darkMode": "system"
}
```

- `showTimestamps` : Affichage ou non des timestamps dans l'interface
- `darkMode` : Mode d'affichage (`"light"`, `"dark"`, `"system"`)

### Table `auth_identities`

**Description :** Stocke les identités OAuth multiples associées à un compte utilisateur. Permet la connexion via plusieurs providers (Google, Apple, GitHub) pour un même utilisateur.

```sql
CREATE TABLE IF NOT EXISTS auth_identities (
  id               uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id          uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  provider         text NOT NULL,
  provider_user_id text NOT NULL,
  email            text,
  display_name     text,
  avatar_url       text,
  created_at       timestamptz NOT NULL DEFAULT now(),
  updated_at       timestamptz
);

-- Index pour les performances
CREATE UNIQUE INDEX IF NOT EXISTS auth_identities_provider_uidx ON auth_identities (provider, provider_user_id);
CREATE INDEX IF NOT EXISTS auth_identities_user_idx ON auth_identities (user_id);
CREATE UNIQUE INDEX IF NOT EXISTS auth_identities_user_provider_uidx ON auth_identities (user_id, provider);
```

**Explications des colonnes :**

- `id` : Identifiant unique UUID de l'identité OAuth
- `user_id` : Référence vers le compte utilisateur parent
- `provider` : Nom du provider OAuth (google, apple, github, etc.)
- `provider_user_id` : Identifiant unique fourni par le provider (OIDC "sub")
- `email` : Email retourné par le provider si disponible
- `display_name` : Nom d'affichage retourné par le provider
- `avatar_url` : URL de l'avatar fournie par le provider
- `created_at` : Timestamp de création de l'identité
- `updated_at` : Timestamp de dernière modification

### Table `scenarios`

**Description :** Représente les univers narratifs créés par les utilisateurs. Chaque scénario est un espace indépendant où se déroulent des histoires, fanfictions ou campagnes de jeu de rôle.

```sql
CREATE TABLE IF NOT EXISTS scenarios (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name        text NOT NULL,
  cover       text NOT NULL,
  created_at  timestamptz NOT NULL DEFAULT now(),
  updated_at  timestamptz
);
```

**Explications des colonnes :**

- `id` : Identifiant unique UUID du scénario
- `name` : Nom du scénario (exemple : "K-Pop Universe", "Fantasy Campaign")
- `cover` : URL de l'image de couverture du scénario
- `created_at` : Timestamp de création du scénario
- `updated_at` : Timestamp de dernière modification

### Table `scenario_players`

**Description :** Table de liaison many-to-many entre les scénarios et les utilisateurs. Définit quels utilisateurs ont accès à un scénario donné (créateur et participants invités).

```sql
CREATE TABLE IF NOT EXISTS scenario_players (
  scenario_id uuid NOT NULL REFERENCES scenarios(id) ON DELETE CASCADE,
  user_id     uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  PRIMARY KEY (scenario_id, user_id)
);

-- Index pour les performances
CREATE INDEX IF NOT EXISTS scenario_players_scenario_idx ON scenario_players (scenario_id);
CREATE INDEX IF NOT EXISTS scenario_players_user_idx ON scenario_players (user_id);
```

**Explications des colonnes :**

- `scenario_id` : Référence vers le scénario
- `user_id` : Référence vers l'utilisateur participant

**Cas d'usage :**

- Lister tous les participants d'un scénario
- Lister tous les scénarios auxquels un utilisateur a accès
- Contrôler les permissions d'accès aux contenus d'un scénario

### Table `profiles`

**Description :** Représente les profils de personnages créés par les utilisateurs dans chaque scénario. Un utilisateur peut incarner plusieurs personnages dans un même univers narratif. Ces profils sont l'identité narrative utilisée pour publier des posts.

```sql
CREATE TABLE IF NOT EXISTS profiles (
  id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  scenario_id     uuid NOT NULL REFERENCES scenarios(id) ON DELETE CASCADE,
  owner_user_id   uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  display_name    text NOT NULL,
  handle          text NOT NULL,
  avatar_url      text NOT NULL,
  header_url      text,
  bio             text,
  is_public       boolean NOT NULL DEFAULT false,
  is_private      boolean NOT NULL DEFAULT false,
  joined_date     timestamptz,
  location        text,
  link            text,
  follower_count  integer NOT NULL DEFAULT 0,
  following_count integer NOT NULL DEFAULT 0,
  created_at      timestamptz NOT NULL DEFAULT now(),
  updated_at      timestamptz
);

-- Index pour les performances
CREATE UNIQUE INDEX IF NOT EXISTS profiles_scenario_handle_uidx ON profiles (scenario_id, lower(handle));
CREATE INDEX IF NOT EXISTS profiles_scenario_idx ON profiles (scenario_id);
CREATE INDEX IF NOT EXISTS profiles_owner_idx ON profiles (owner_user_id);
```

**Explications des colonnes :**

- `id` : Identifiant unique UUID du profil
- `scenario_id` : Référence vers le scénario auquel appartient ce profil
- `owner_user_id` : Référence vers l'utilisateur qui contrôle ce personnage
- `display_name` : Nom d'affichage du personnage (exemple : "Hyunjin")
- `handle` : Identifiant unique du profil dans le scénario (exemple : "jiniret" pour @jiniret)
- `avatar_url` : URL de l'image de profil du personnage
- `header_url` : URL de l'image de bannière du profil
- `bio` : Description ou biographie du personnage
- `is_public` : Indique si le profil est public dans le scénario
- `is_private` : Indique si le profil est privé (narrativement)
- `joined_date` : Date narrative d'entrée du personnage dans l'univers
- `location` : Localisation narrative du personnage
- `link` : Lien externe associé au personnage
- `follower_count` : Nombre de followers narratifs (compteur dénormalisé)
- `following_count` : Nombre de comptes suivis narratifs (compteur dénormalisé)
- `created_at` : Timestamp de création du profil
- `updated_at` : Timestamp de dernière modification

**Contraintes :**

- Le `handle` doit être unique par scénario (insensible à la casse)
- Un utilisateur peut créer plusieurs profils dans un même scénario

### Table `posts`

**Description :** Représente les publications narratives créées par les profils dans les scénarios. Les posts peuvent être des messages simples, des réponses (replies) ou des citations (quotes). Ils forment le fil narratif de l'histoire.

```sql
CREATE TABLE IF NOT EXISTS posts (
  id                uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  scenario_id        uuid NOT NULL REFERENCES scenarios(id) ON DELETE CASCADE,
  author_profile_id  uuid NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  text              text NOT NULL,
  image_urls         text[],
  reply_count        integer NOT NULL DEFAULT 0,
  repost_count       integer NOT NULL DEFAULT 0,
  like_count         integer NOT NULL DEFAULT 0,
  parent_post_id     uuid REFERENCES posts(id) ON DELETE SET NULL,
  quoted_post_id     uuid REFERENCES posts(id) ON DELETE SET NULL,
  created_at         timestamptz NOT NULL DEFAULT now(),
  updated_at         timestamptz
);

-- Index pour les performances
CREATE INDEX IF NOT EXISTS posts_scenario_created_idx ON posts (scenario_id, created_at DESC);
CREATE INDEX IF NOT EXISTS posts_author_created_idx ON posts (author_profile_id, created_at DESC);
CREATE INDEX IF NOT EXISTS posts_parent_idx ON posts (parent_post_id);
CREATE INDEX IF NOT EXISTS posts_quoted_idx ON posts (quoted_post_id);
```

**Explications des colonnes :**

- `id` : Identifiant unique UUID du post
- `scenario_id` : Référence vers le scénario dans lequel le post est publié
- `author_profile_id` : Référence vers le profil auteur du post
- `text` : Contenu textuel du post (dialogue, narration, description)
- `image_urls` : Tableau d'URLs des images attachées au post
- `reply_count` : Nombre de réponses au post (compteur dénormalisé)
- `repost_count` : Nombre de reposts (compteur dénormalisé)
- `like_count` : Nombre de likes (compteur dénormalisé)
- `parent_post_id` : Référence vers le post parent si c'est une réponse (reply)
- `quoted_post_id` : Référence vers le post cité si c'est une citation (quote)
- `created_at` : Timestamp narratif du post (peut être modifié pour retcon)
- `updated_at` : Timestamp de dernière modification du post

**Types de posts :**

- **Post simple** : `parent_post_id` et `quoted_post_id` sont NULL
- **Reply** : `parent_post_id` est défini, c'est une réponse à un autre post
- **Quote** : `quoted_post_id` est défini, le post cite un autre post

**Comportements :**

- La suppression d'un post met `parent_post_id` et `quoted_post_id` à NULL (ON DELETE SET NULL)
- Les compteurs sont dénormalisés pour optimiser les performances
- Le `created_at` est modifiable pour permettre des retcons narratifs

### Table `selected_profile_by_scenario`

**Description :** Stocke le profil actuellement sélectionné par utilisateur pour chaque scénario. Détermine quel personnage est actif lors de la navigation et de la création de posts.

```sql
CREATE TABLE IF NOT EXISTS selected_profile_by_scenario (
  scenario_id   uuid PRIMARY KEY REFERENCES scenarios(id) ON DELETE CASCADE,
  profile_id    uuid NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  updated_at    timestamptz NOT NULL DEFAULT now()
);
```

**Explications des colonnes :**

- `scenario_id` : Référence vers le scénario (clé primaire)
- `profile_id` : Référence vers le profil sélectionné
- `updated_at` : Timestamp de dernière sélection

**Cas d'usage :**

- Déterminer quel profil utiliser pour publier un nouveau post
- Mémoriser le dernier personnage incarné dans chaque scénario
- Faciliter la navigation entre personnages

### Table `app_meta`

**Description :** Table de métadonnées applicatives pour stocker des informations système comme la version de la base de données, les configurations globales ou les états de migration.

```sql
CREATE TABLE IF NOT EXISTS app_meta (
  key        text PRIMARY KEY,
  value      jsonb NOT NULL,
  updated_at timestamptz NOT NULL DEFAULT now()
);
```

**Explications des colonnes :**

- `key` : Clé unique identifiant la métadonnée
- `value` : Valeur au format JSONB pour une flexibilité maximale
- `updated_at` : Timestamp de dernière mise à jour

**Exemples d'utilisation :**

- `db_version` : Version du schéma de base de données
- `seeded_at` : Timestamp du dernier seed de données
- `feature_flags` : Configuration des fonctionnalités activées

## Schéma relationnel complet

```mermaid
erDiagram
  USERS {
    uuid id PK
    text username
    text name
    text email
    text password_hash
    text avatar_url
    jsonb settings
    timestamptz created_at
    timestamptz updated_at
  }

  AUTH_IDENTITIES {
    uuid id PK
    uuid user_id FK
    text provider
    text provider_user_id
    text email
    text display_name
    text avatar_url
    timestamptz created_at
    timestamptz updated_at
  }

  SCENARIOS {
    uuid id PK
    text name
    text cover
    timestamptz created_at
    timestamptz updated_at
  }

  SCENARIO_PLAYERS {
    uuid scenario_id PK
    uuid user_id PK
  }

  PROFILES {
    uuid id PK
    uuid scenario_id FK
    uuid owner_user_id FK
    text display_name
    text handle
    text avatar_url
    text header_url
    text bio
    boolean is_public
    boolean is_private
    timestamptz joined_date
    text location
    text link
    integer follower_count
    integer following_count
    timestamptz created_at
    timestamptz updated_at
  }

  POSTS {
    uuid id PK
    uuid scenario_id FK
    uuid author_profile_id FK
    text text
    text[] image_urls
    integer reply_count
    integer repost_count
    integer like_count
    uuid parent_post_id FK
    uuid quoted_post_id FK
    timestamptz created_at
    timestamptz updated_at
  }

  SELECTED_PROFILE_BY_SCENARIO {
    uuid scenario_id PK
    uuid profile_id FK
    timestamptz updated_at
  }

  APP_META {
    text key PK
    jsonb value
    timestamptz updated_at
  }

  USERS ||--o{ AUTH_IDENTITIES : "a plusieurs identités OAuth"
  USERS ||--o{ SCENARIO_PLAYERS : "participe à"
  SCENARIOS ||--o{ SCENARIO_PLAYERS : "a des participants"
  USERS ||--o{ PROFILES : "possède"
  SCENARIOS ||--o{ PROFILES : "contient"
  SCENARIOS ||--o{ POSTS : "contient"
  PROFILES ||--o{ POSTS : "publie"
  POSTS ||--o{ POSTS : "répond à"
  POSTS ||--o{ POSTS : "cite"
  SCENARIOS ||--|| SELECTED_PROFILE_BY_SCENARIO : "a profil sélectionné"
  PROFILES ||--o{ SELECTED_PROFILE_BY_SCENARIO : "peut être sélectionné"
```

## Index et optimisations

### Stratégie d'indexation

Les index sont créés pour optimiser les requêtes les plus fréquentes :

1. **Unicité et recherche utilisateurs**
   - `users_username_uidx` : Recherche insensible à la casse sur username
   - `users_email_uidx` : Recherche et unicité email (partiel pour gérer les NULL)

2. **Identités OAuth**
   - `auth_identities_provider_uidx` : Unicité par provider et provider_user_id
   - `auth_identities_user_idx` : Lister les identités d'un utilisateur
   - `auth_identities_user_provider_uidx` : Un seul provider par utilisateur

3. **Relations scénarios**
   - `scenario_players_scenario_idx` : Lister les participants d'un scénario
   - `scenario_players_user_idx` : Lister les scénarios d'un utilisateur

4. **Profils**
   - `profiles_scenario_handle_uidx` : Unicité handle par scénario
   - `profiles_scenario_idx` : Lister les profils d'un scénario
   - `profiles_owner_idx` : Lister les profils d'un utilisateur

5. **Posts et pagination**
   - `posts_scenario_created_idx` : Feed principal du scénario
   - `posts_author_created_idx` : Posts d'un profil spécifique
   - `posts_parent_idx` : Récupération des replies
   - `posts_quoted_idx` : Récupération des citations

### Compteurs dénormalisés

Les champs suivants sont maintenus par des triggers ou des transactions applicatives :

- `profiles.follower_count`
- `profiles.following_count`
- `posts.reply_count`
- `posts.repost_count`
- `posts.like_count`

Cette dénormalisation évite des COUNT coûteux à chaque affichage.

## Contraintes et validations

### Contraintes de clés étrangères

Toutes les relations utilisent `ON DELETE CASCADE` pour maintenir l'intégrité référentielle automatiquement :

- Suppression d'un utilisateur → supprime ses identités OAuth, ses profils, sa participation aux scénarios
- Suppression d'un scénario → supprime ses profils, ses posts, ses relations de participation
- Suppression d'un profil → supprime ses posts

Exception : les relations entre posts utilisent `ON DELETE SET NULL` pour éviter la perte de contexte narratif.

### Règles métier

1. **Handles uniques par scénario** : Un handle ne peut être utilisé qu'une seule fois dans un scénario donné
2. **Un provider OAuth par utilisateur** : Un utilisateur ne peut lier qu'un seul compte par provider
3. **Timestamps timezone** : Tous les timestamps incluent la timezone pour une gestion internationale
4. **UUID comme clés primaires** : Évite les collisions en cas de réplication ou migration

## Évolutions futures recommandées

### Fonctionnalités additionnelles

1. **Système de likes et reposts**
   - Tables `likes` et `reposts` avec relations vers `posts` et `profiles`
   
2. **Système de followers**
   - Table `follows` (follower_profile_id, followed_profile_id)
   
3. **Mentions et hashtags**
   - Extraction et indexation des @mentions et #hashtags
   
4. **Notifications**
   - Table `notifications` pour les événements (reply, like, mention)
   
5. **Modération**
   - Champs `is_deleted`, `deleted_at`, `deleted_by` pour soft delete
   - Table `reports` pour signalements

### Optimisations avancées

1. **Partitionnement des posts**
   - Partition par `scenario_id` pour les gros scénarios
   
2. **Full-text search**
   - Index GIN sur `posts.text` avec `pg_trgm` ou `tsvector`
   
3. **Cache matérialisé**
   - Vues matérialisées pour les feeds les plus consultés
   
4. **Archivage**
   - Déplacement des scénarios inactifs vers tables d'archive