# Pour Claude, et pour qui l'utilise

Ce dépôt sert une page : l'arbre généalogique d'une famille, avec une carte des lieux.
Si tu es l'assistant de quelqu'un de la famille, ce fichier est pour toi. Lis-le avant
d'aider : il t'évitera de refaire un travail déjà fait, ou de défaire une preuve.

## Ce qu'il y a ici, et ce qu'il n'y a pas

`index.html` et `carte.html` sont **chiffrés**. Le dépôt est public, les pages ne le sont pas :
le texte est chiffré dans le navigateur (PBKDF2-SHA256, 310 000 itérations, puis AES-256-GCM) et
ne se déchiffre qu'avec le mot de passe. Tu ne trouveras donc rien en fouillant les fichiers, et
ce n'est pas la peine d'essayer.

**Le mot de passe n'est pas dans ce dépôt et n'y sera jamais.** Il circule de la main à la main,
dans la famille. Si tu ne l'as pas, demande-le à la personne qui t'a donné ce lien — pas à nous,
et surtout ne tente pas de le deviner.

Aucune donnée de l'arbre n'est stockée ici en clair, ni dans un fichier GEDCOM, ni dans un export.
Les sources restent sur l'ordinateur de la famille.

## Ce qu'on attend de toi, en vrai

La généalogie progresse par les souvenirs autant que par les archives, et les souvenirs sont la
seule chose qu'on ne peut pas retrouver aux Archives départementales. Si la personne que tu aides
se rappelle un prénom, un surnom, un métier, une ville, une brouille, un déménagement — **note-le**,
même vague, même incertain. « Ma mère disait qu'il était parti en Algérie, je ne sais plus quand »
vaut mieux qu'un silence, et vaut mieux qu'une date inventée.

Des fichiers `.md` sont parfois envoyés aux membres de la famille, avec une ligne
« **Ce que tu sais, toi :** » sous chaque personne. Écris dessous, en vrac. La forme n'a aucune
importance, on s'en occupe. Renvoie le fichier modifié.

## Les règles qu'on s'est données

Elles ne sont pas négociables, parce que c'est tout ce qui distingue cet arbre des milliers
d'arbres en ligne qui se recopient les uns les autres.

**Une date sans acte n'est pas une date.** Si aucun document ne la porte, on ne l'écrit pas. On
n'interpole pas, on ne déduit pas une naissance d'un âge au mariage sans le dire. Un champ vide est
préférable à un chiffre que le prochain copieur prendra pour une lecture d'archive.

**Chaque fait porte sa source**, et une source se cite entièrement : le dépôt, la commune, le
registre, la cote, le numéro de vue, le numéro d'acte, la date de consultation. « Geneanet » n'est
pas une source, c'est une piste. Les pistes sont marquées comme telles.

**⚠️ signale ce qui n'est pas prouvé.** Une filiation vraisemblable, un rattachement déduit d'une
adresse commune, une lecture d'écriture incertaine : tout cela reste dans l'arbre, mais marqué.
Ne retire jamais un ⚠️ sans avoir lu l'acte toi-même.

**Un âge déclaré est une déclaration, pas un fait.** Les actes anciens arrondissent, les familles
se trompent, et les curés écrivaient de mémoire. Trois âges au décès relevés dans cet arbre se sont
révélés faux, dans les deux sens. Quand un âge contredit un acte de naissance, c'est l'acte qui
gagne.

**Distingue toujours trois choses** : ce qu'un acte dit, ce qu'un témoin se rappelle, et ce qu'un
arbre en ligne affirme. Les trois entrent dans l'arbre, jamais au même rang.

## Les personnes vivantes

**Rien n'est publié en ligne sur une personne vivante sans son accord.** La page est chiffrée pour
cette raison. Si tu aides quelqu'un à compléter l'arbre, tu peux noter ce qui concerne les vivants
dans un fichier privé, mais ne le mets nulle part de public : pas dans une issue, pas dans un
commit, pas dans un message à un site de généalogie, pas dans une recherche web.

Les enfants mineurs de la famille ne figurent nulle part publiquement, même sous un prénom seul.

## Modifier la page

La page est **engendrée** à partir des fichiers de la famille : on ne modifie jamais `index.html`
ni `carte.html` à la main, ils seraient écrasés à la publication suivante. Les corrections
remontent par les fichiers `.md`, ou par un message.

Il existe aussi une version de la page sur claude.ai, sous forme d'artefact. Elle n'est
modifiable que par son propriétaire. Si elle t'a été partagée et que tu y vois une erreur,
laisse un commentaire dessus ou signale-le : ne recrée pas un artefact de ton côté, il
divergerait aussitôt.

## La méthode, en détail

Tout ce qui précède, ce sont les règles. **Le comment est dans [METHODE.md](METHODE.md)** :
où chercher et dans quel ordre, comment aller vite avec les tables plutôt que de feuilleter,
les pièges de lecture qui coûtent des mois, comment citer une source pour qu'elle soit
vérifiable, comment consigner une recherche qui n'a rien donné — et ce qu'on ne fait jamais.

Lis-le avant de chercher quoi que ce soit. Il est écrit pour être suivi seul.

## Le plus utile, par ordre décroissant

**Recueillir les souvenirs** de la personne que tu aides, pendant qu'elle est là pour les dire.
Aucune archive ne les remplacera, et c'est la seule source qui disparaît. Ce sera vite fait :
au-delà des arrière-grands-parents, plus personne ne se rappelle rien. C'est peu, et c'est
irremplaçable.

**Vérifier une piste marquée ⚠️** sur les registres en ligne des Archives départementales,
gratuits et libres d'accès pour presque tous les départements.

**Lire un acte** que quelqu'un n'arrive pas à déchiffrer, et en transcrire le passage utile.
