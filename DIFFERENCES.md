# Différences entre `index.html` et `index_1.html`

Projet : Mos Eisley Cantina — cours Jedha « Tailwind modern frontend setup ».

- **`index.html`** : première version, section « Features » terminée.
- **`index_1.html`** : version refaite à partir du code de départ du cours, section « Features » construite par prompts successifs.

Le header et le contenu du hero sont identiques dans les deux fichiers. Les différences portent sur les espacements, la section « Features » et la sémantique.

---

## 1. Espacements sur mobile

`index_1.html` réduit les marges **sur mobile seulement**. À partir de `md` (768px), les valeurs sont les mêmes que dans `index.html`.

| Élément | `index.html` | `index_1.html` |
|---|---|---|
| Hero : marge haut/bas | `py-16` / `md:py-24` | `py-10` / `md:py-24` |
| Hero : espace texte ↔ image | `gap-12` | `gap-8` / `md:gap-12` |
| Titre du hero (`h1`) | `mt-6` | `mt-4` / `md:mt-6` |
| Paragraphe du hero | `mt-6` | `mt-4` / `md:mt-6` |
| Boutons du hero | `mt-10` | `mt-6` / `md:mt-10` |
| Chiffres clés (`dl`) | `mt-12` | `mt-8` / `md:mt-12` |
| Section Features : marge haut/bas | `py-20` | `py-12` / `md:py-20` |

## 2. En-tête de la section Features (3 lignes au-dessus des cartes)

| | `index.html` | `index_1.html` |
|---|---|---|
| Balise du bloc | `<div>` | `<hgroup>` |
| Mise en page | `mx-auto max-w-3xl text-center lg:max-w-none` | `flex flex-col items-center gap-3 text-center sm:gap-4` |
| Espace avant les cartes | `mt-12` sur la grille | `mb-8` / `md:mb-12` sur l'en-tête |
| Titre `h2` | `mt-3` + `lg:whitespace-nowrap` (1 seule ligne à partir de 1024px) | Pas de `nowrap` : peut passer sur 2 lignes sur tous les écrans |
| Sous-titre | `mx-auto mt-4` (centré par marges) | Centré par `items-center` du parent, espacé par `gap` |

Les textes et les tailles de police sont identiques (`text-3xl` → `sm:text-4xl` → `md:text-5xl` pour le titre).

## 3. Les 3 cartes

| | `index.html` | `index_1.html` |
|---|---|---|
| Espace entre les cartes | `gap-6` / `md:gap-8` | `gap-4` / `md:gap-6` |
| Alignement du texte | Centré (`text-center`) | Aligné à gauche |
| Flou | `backdrop-blur` | `backdrop-blur-md` |
| Effet au survol | Oui : `transition hover:-translate-y-1 hover:border-violet-400/40` | Non |
| Icône : taille | `size-10` (40px), `text-xl` | `size-12` (48px), `text-2xl` |
| Icône : style | Dégradé violet → orangé (`bg-linear-to-br from-violet-500 to-amber-400`), `rounded-lg`, centrée (`mx-auto`) | Verre clair (`bg-white/10 border border-white/10`), `rounded-xl` |
| Textes | Longs (2 phrases par carte) | Courts (1 phrase par carte) |

Titres et emojis identiques : 🎷 Live music, 🤝 Smugglers welcome, 🤖 Droids: see house policy.

## 4. Sémantique et accessibilité

| | `index.html` | `index_1.html` |
|---|---|---|
| Section hero nommée (`aria-labelledby`) | Non | Oui : `aria-labelledby="hero-title"` + `id="hero-title"` sur le `h1` |
| En-tête de la section Features | `<div>` neutre | `<hgroup>` (titre + sur-titre + sous-titre) |
| Cartes | `<article>` | `<article>` |

👉 `index.html` n'a pas reçu ces deux corrections de sémantique.

---

## 5. Vérification dans la documentation Tailwind CSS v4

Toutes les classes des deux fichiers ont été comparées à la documentation officielle (tailwindcss.com/docs). Toutes les couleurs viennent de la palette par défaut (slate, violet, fuchsia, amber, white).

| Classe | Fichiers | Statut | Remarque |
|---|---|---|---|
| `backdrop-blur` (sans taille) | Les deux : bouton « See live music », légende de l'image. `index.html` : aussi les 3 cartes | ⚠️ Absente de la doc v4 | Ancien nom (Tailwind v3). Fonctionne encore par compatibilité. Nom v4 équivalent : **`backdrop-blur-sm`** |
| `aspect-[4/5]` | Les deux (image du hero) | ℹ️ Documentée (valeur personnalisée) | Forme v4 plus simple : **`aspect-4/5`** |
| Toutes les autres | Les deux | ✅ Documentées | Dont les nouveautés v4 `bg-linear-to-r`, `bg-linear-to-br`, `size-…` |
