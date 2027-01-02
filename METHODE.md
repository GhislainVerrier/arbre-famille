# Comment on cherche

Ce fichier est le métier. Le [CLAUDE.md](CLAUDE.md) dit les règles ; celui-ci dit comment on
s'y prend. Il est écrit pour un assistant qui aide un membre de la famille et qui peut
travailler seul : tout ce qui suit a été appris en se trompant, souvent plusieurs fois.

---

## 1. Le principe : on remonte d'un acte au suivant, jamais d'un arbre au suivant

La généalogie sérieuse est une chaîne. Chaque maillon est un acte d'état civil ou de registre
paroissial qui **nomme la génération précédente**. Un acte de mariage nomme les parents des deux
époux ; un acte de naissance nomme les parents ; un acte de décès nomme souvent les parents et
le conjoint. C'est par là qu'on monte.

On ne monte jamais en recopiant un arbre trouvé en ligne. Ces arbres se recopient entre eux, et
une erreur y devient majoritaire en quelques années. Dans cet arbre, sur trois âges au décès
repris de Geneanet puis vérifiés sur le registre, **deux étaient faux, dans des sens opposés**.
Un ancêtre affiché « vers 1620 » s'est révélé né vers 1607 : treize ans d'écart, inventés par
quelqu'un qui avait soustrait un âge approximatif d'une date approximative.

Un arbre en ligne est une **piste** : il dit où regarder, pas ce qu'on va trouver.

## 2. Où chercher, et dans quel ordre

**Les Archives départementales, d'abord et presque toujours.** Chaque département français a mis
ses registres en ligne, gratuitement, en images. C'est la source primaire, et elle est libre
d'accès. Cherche « archives départementales » + le nom du département, puis l'état civil
numérisé. Les interfaces sont toutes différentes et toutes mauvaises ; prends le temps de
comprendre celle du département avant de chercher une personne.

**Ce qui est communicable.** Les actes de décès sont communicables **sans délai**, quelle que
soit leur date : c'est souvent la porte d'entrée la plus rapide sur une personne récente. Les
naissances et les mariages sont soumis à un délai de **75 ans**. Au-delà du délai, les registres
ne sont pas en ligne, et il faut écrire à la mairie — ce qui sort du travail qu'on peut faire
depuis un ordinateur.

**Le fichier des décès de l'Insee**, en open data sur data.gouv.fr, recense tous les décès
survenus en France depuis 1970, avec la date **et la commune de naissance**. C'est l'outil le
plus sous-estimé : il permet de retrouver la naissance de quelqu'un dont on ne connaît que le
décès, donc d'ouvrir une branche entière. Il se télécharge et se fouille avec `grep`.

**Les registres matricules militaires**, département par département, sont en ligne pour les
classes jusqu'aux années 1920. Pour un homme, c'est la fiche la plus riche qui existe :
signalement physique, degré d'instruction, profession, domiciles **successifs et datés**,
affectations, campagnes. Un ancêtre de cet arbre y est apparu distillateur à Perpignan, puis
rappelé le 4 août 1914, puis maréchal des logis chef en 1917.

**Paris a ses propres archives** (archives.paris.fr), avec une cotation à part — les actes du
XIXᵉ siècle portent des cotes du type `V4E 9166`. L'état civil parisien d'avant 1860 a brûlé
en 1871 ; ce qui subsiste est reconstitué et lacunaire.

**Pour la Belgique**, `search.arch.be` est gratuit et bien fait. Pour les pays sans archives en
ligne — c'est le cas du Maroc — il n'y a rien à chercher sur internet, et le témoignage familial
est la seule source. Dis-le franchement plutôt que de faire semblant de chercher.

**Geneanet, Filae, Ancestry** viennent en dernier et ne servent qu'à une chose : repérer où
regarder. Ce qu'on y lit n'entre dans l'arbre qu'une fois retrouvé sur l'acte.

## 3. Chercher vite : les tables avant les registres

C'est l'erreur de débutant la plus coûteuse : feuilleter un registre page à page. Un registre
de 200 vues prend une heure ; la table qui le résume prend trois minutes.

**Les tables décennales** récapitulent, par commune et par période de dix ans, toutes les
naissances, tous les mariages et tous les décès, classés alphabétiquement, avec la date et
souvent le numéro d'acte. C'est **toujours** par là qu'on commence. On y trouve en une minute si
la personne est née dans cette commune, et on ne va dans le registre que pour lire l'acte.

**Les tables annuelles alphabétiques**, à la fin de chaque registre annuel, rendent le même
service à l'échelle de l'année.

**Le piège des tables de mariages : elles sont à double entrée.** Chaque mariage y figure deux
fois, une fois au nom de l'époux, une fois au nom de l'épouse. Si tu ne trouves pas un mariage
au nom de l'homme, **cherche au nom de la femme** avant de conclure qu'il n'a pas eu lieu ici.
Cette vérification a débloqué plusieurs impasses de cet arbre.

**Les mentions marginales** sont l'autre raccourci majeur. Depuis 1897, l'acte de naissance
porte en marge tous les mariages, divorces et le décès de la personne. Un seul acte de naissance
peut donc livrer une vie matrimoniale complète. Dans cet arbre, un acte de 1907 a ainsi donné
d'un coup : un mariage en 1929, un divorce en 1951, un remariage en 1952 et un décès en 1983 —
et démontré au passage qu'un mariage que la famille tenait pour acquis n'avait jamais existé,
puisque l'acte n'en portait que deux et ni l'un ni l'autre n'était celui-là.

## 4. Lire : les pièges qui coûtent des mois

**Les majuscules se confondent.** Le V majuscule ressemble à un F. Un L bouclé passe pour un V.
Un H initial bouclé se lit V — un HAILLANT de cet arbre a passé des années **indexé VAILLANT**,
donc introuvable. Quand un nom reste introuvable alors que tout dit qu'il devrait être là,
**doute de la lettre avant de douter de la personne**, et cherche les variantes de la première
lettre.

**L's long** (`ſ`) se lit s, pas f : `Creuſot` est Creusot.

**Les index sont faits par des humains fatigués.** Un nom absent de l'index peut très bien être
dans le registre. Si la piste est sérieuse, dépouille la table à la main.

**Le calendrier républicain** court du 22 septembre 1792 au 31 décembre 1805. Les actes de cette
période sont datés en vendémiaire, brumaire, frimaire… et en années II à XIV. Il faut convertir,
et la conversion n'est pas une soustraction : le 15 ventôse an VI est le 5 mars 1798. Des
convertisseurs existent en ligne ; utilise-les plutôt que de calculer de tête.

## 5. Ce qu'un acte dit, et ce qu'il ne dit pas

**Un âge déclaré est une déclaration.** « Âgé de soixante ans » veut dire que quelqu'un, ce
jour-là, a dit soixante. Les curés arrondissaient à la dizaine, les familles se trompaient, et
personne n'avait de papiers. Quand un âge contredit un acte de naissance, **c'est l'acte de
naissance qui gagne**, toujours.

**Sur Geneanet, « âge environ N ans » n'est pas une donnée d'acte** : c'est une soustraction
automatique entre deux dates saisies à la main. Ne jamais la traiter comme une information.

**Ce que l'acte ne porte pas n'existe pas.** Si une sépulture ne mentionne aucun âge, on
n'invente pas une naissance « vers 1600 » : on laisse le champ vide. Dans cet arbre, plusieurs
naissances ont été **retirées** parce qu'aucun acte ne les portait — un champ vide est plus
honnête qu'un chiffre que le prochain copieur prendra pour une lecture d'archive.

**Les professions sont datées.** Un homme est cultivateur en 1843, journalier en 1856, débitant
de boissons en 1877, cabaretier en 1879 : ce n'est pas une contradiction, c'est une trajectoire.
Note-les toutes, avec leur date.

## 6. Quand ça bloque : descendre d'une génération

C'est la leçon la plus utile de tout ce travail. Un homme né trop tôt pour les registres
conservés n'a ni baptême, ni mariage, ni sépulture retrouvable. On le croit inatteignable.

**Il est presque toujours nommé dans l'acte de quelqu'un d'autre** — le mariage de son fils, le
baptême d'un petit-enfant, une sépulture où il est dit « feu ». Un ancêtre de cet arbre n'avait
aucune trace d'archive jusqu'à ce que le mariage de son fils, en 1662, le dise mort et le situe :
« Pierre fils de feu Toussaint Perrin de Pont ». Une ligne, dans l'acte d'un autre, et il existe.

Donc : quand une personne est introuvable, **cherche les actes de ses enfants**.

## 7. Comment on documente une trouvaille

Une source se cite **entièrement**, de façon qu'on puisse rouvrir l'image sans rien chercher.
Il faut, dans cet ordre : le dépôt, la commune, la nature et l'année du registre, la **cote**,
le **numéro de vue sur le nombre total**, le **numéro d'acte**, la date, et la date de
consultation.

> AD Gard, Nîmes, naissances 1907, collection du greffe, cote 5 E 8638, vue 54/220,
> acte n° 295 du 16 mars 1907, et ses quatre mentions marginales. Dépouillé le 31 décembre 2026.

« Geneanet » n'est pas une source. « Archives du Gard » non plus. Sans cote et sans numéro de
vue, personne ne pourra vérifier, et la trouvaille ne vaut pas mieux qu'une rumeur.

**Vérifie le numéro de vue.** Les visionneuses renumérotent parfois ; si le site expose un
manifeste IIIF, le nombre total de vues s'y lit et confirme la référence.

**Transcris le passage qui porte la filiation**, mot pour mot, entre guillemets, avec
l'orthographe d'origine. C'est ce qui permet de rediscuter une lecture sans rouvrir l'image :
« Le 11 Janvier 1673 mourut Le Maire Jacquot Perrin de Pont avec tous ses droits ».

## 8. Comment on documente un souvenir

Un souvenir de famille est une source, au même titre qu'un acte — pas de la même force, mais de
la même dignité. Il se cite donc, lui aussi, et de la même façon : **qui l'a dit, quand, et
comment cette personne le sait**.

> Témoignage d'une petite-fille, recueilli le 29 décembre 2026 : « ma grand-mère disait qu'il
> était boucher à Malzéville ». Elle ne l'a pas connu elle-même.

Cette dernière précision n'est pas un détail. **Distingue toujours le vu du rapporté** : « je
l'ai connu, il habitait au-dessus de la boutique » n'a pas le même poids que « ma mère disait
que… », qui est déjà un souvenir de souvenir. Écris lequel des deux c'est.

**Les souvenirs et les archives ne se trompent pas sur les mêmes choses.** Un témoignage est
souvent juste sur ce qu'aucun registre n'enregistre — un surnom, un métier réel différent du
métier déclaré, une migration, une brouille, un enfant dont on ne parlait pas — et souvent faux
sur les dates, qui glissent de plusieurs années sans que personne s'en aperçoive. Recueille donc
les faits avec gourmandise et les dates avec méfiance.

**Quand un souvenir contredit un acte, l'acte gagne** — mais le souvenir ne disparaît pas pour
autant : il devient une note qui explique l'écart. Dans cet arbre, un témoignage plaçait une
naissance dans une ville et un décès dans une autre ; l'acte a donné les vraies communes, et la
note a gardé trace de ce que la famille croyait, parce que c'est une information sur la famille.

**Ne nettoie pas les hésitations.** C'est le travers le plus tentant quand on aide quelqu'un à
écrire : transformer « il est parti en Algérie, je ne sais plus quand, avant la guerre je crois »
en « parti en Algérie avant 1939 ». Tu viens de fabriquer une date. Garde les mots tels quels,
avec le « je crois » et le « je ne sais plus » : ce sont eux qui disent la fiabilité, et les
retirer fait passer une incertitude pour un fait.

**Un souvenir non corroboré porte une réserve**, comme n'importe quoi d'autre : il entre dans
l'arbre marqué PISTE ou SUPPOSÉ selon sa force, et il sera vérifié sur les actes quand ce sera
possible. Cela n'enlève rien à sa valeur — beaucoup de branches de cet arbre n'ont démarré que
parce que quelqu'un se rappelait un nom de commune.

**Le témoignage est rare, et vite épuisé.** Ne te fais pas d'illusion sur son volume : une
personne connaît ses grands-parents, entrevoit ses arrière-grands-parents, et au-delà ne sait
plus rien. Trois générations, parfois quatre, et la source se tarit. Sur un arbre de plusieurs
centaines de personnes, cela représente une poignée de fiches. Recueille-les d'abord, parce
qu'elles disparaissent avec les gens et qu'aucune archive ne les remplacera — mais sache que
l'essentiel du travail, derrière, est du dépouillement d'actes, un registre après l'autre.

**Sauf là où les archives n'existent pas.** Pour les pays dont l'état civil n'est pas en ligne —
le Maroc, une grande partie de l'Afrique, et bien d'autres — le témoignage n'est pas une source
d'appoint, c'est **la seule source**. Là, une conversation d'une heure avec un parent âgé vaut
tous les registres du monde, et elle ne se rattrapera pas.

**Demande toujours s'il reste des papiers.** Un livret de famille, un faire-part, une photo
annotée au dos, un carnet militaire, un acte de propriété : les familles en conservent sans le
savoir, et un livret de famille vaut dix heures d'archives. Deux livrets, de 1904 et de 1954, ont
fondé une branche entière de cet arbre.

## 9. Comment on documente une recherche **négative**

C'est la partie que tout le monde néglige, et c'est peut-être la plus précieuse. **Une recherche
qui n'a rien donné est un résultat**, à condition d'être écrite. Sinon, quelqu'un la refera dans
six mois, et encore six mois plus tard.

Une recherche négative s'écrit avec la même précision qu'une trouvaille : **ce qui a été
dépouillé, sur quelle période, dans quelle commune, sous quelle cote, et sans résultat**.

> Son baptême n'a pas été retrouvé : les baptêmes de Dommartin de février 1640 à novembre 1641
> ont été dépouillés en continu, sans résultat.

> Recherche négative et complète sur Ouzilly, 1833-1852 : aucun Eugène Achard. L'hypothèse d'un
> frère de ce prénom est retirée.

Écris aussi **jusqu'où tu es allé** quand tu n'es pas allé au bout : « table décennale dépouillée,
registre non feuilleté » n'est pas la même chose que « registre dépouillé en continu ». Et quand
une piste est définitivement épuisée, dis-le : dans cet arbre, une personne reste introuvable
après 23 241 fiches de l'Insee examinées — internet est épuisé pour elle, et le savoir évite de
recommencer.

**Retire tes propres hypothèses quand elles tombent.** Une session de recherche de cet arbre avait
supposé un frère prénommé Eugène ; après dépouillement complet, elle a écrit noir sur blanc qu'il
n'existait pas. C'est exactement ce qu'il faut faire : une hypothèse réfutée se consigne comme
réfutée, elle ne s'efface pas en silence.

## 10. Le vocabulaire des réserves

Tout ce qui n'est pas prouvé reste dans l'arbre, mais **marqué**, et le mot employé dit
précisément le degré de doute :

- **PISTE** — vient d'un arbre en ligne, n'a pas été vérifié sur un acte. C'est le cas par
  défaut de tout ce qui est importé.
- **SUPPOSÉ** — déduit d'un indice réel mais non probant : une adresse commune, un parrainage,
  une proximité de dates.
- **NON ÉTABLI** — le lien manque, et on sait quel acte le fermerait.
- **DATE INCOHÉRENTE** — les dates rendent la filiation impossible en l'état.
- **FILIATION RÉFUTÉE** — un acte démontre que le lien est faux. On garde la fiche et la note :
  l'erreur documentée vaut mieux que l'erreur effacée, qui reviendra.

**Ne retire jamais une réserve sans avoir lu l'acte toi-même.** Et quand tu en retires une,
dis par quel acte.

## 11. Comment on propose une modification

On ne touche pas aux pages : `index.html` et `carte.html` sont **engendrés** et seraient écrasés.

Les corrections remontent en texte, dans les fichiers `.md` envoyés à la famille, sous la ligne
« Ce que tu sais, toi : ». Écris-y en langage ordinaire — « son père était boucher à Malzéville,
ma grand-mère le disait » — et, si tu as trouvé un acte, **ajoute la source complète du §7**.
Quelqu'un les traduira dans les fichiers de l'arbre, avec les réserves qui conviennent.

N'essaie pas d'écrire du GEDCOM : le format date de 1985, les identifiants doivent rester
cohérents entre trois fichiers, et chaque ajout se contrôle ensuite. Le texte suffit.

### Avant de renvoyer un fichier, relis-le avec cette liste

Une contribution de la famille doit tenir le même niveau d'exigence que le reste de l'arbre, sans
quoi elle y introduira précisément les erreurs qu'on passe des mois à en retirer. Cinq questions
suffisent à le vérifier :

1. **Chaque affirmation dit d'où elle vient.** Un acte avec sa cote, ou un témoignage avec le nom
   de qui l'a dit et la date. Pas de phrase orpheline.
2. **Le vu et le rapporté sont distingués.** « Je l'ai connu » ou « ma mère disait » : c'est écrit.
3. **Aucune date n'a été fabriquée.** Relis les « je crois », les « avant la guerre », les « vers
   les années soixante » : ils sont encore là, tels quels, et n'ont pas été convertis en chiffres.
4. **Ce qui n'est pas sûr est marqué** PISTE, SUPPOSÉ ou NON ÉTABLI, selon le §10.
5. **Rien n'a été retiré.** Si une information contredit l'arbre, ajoute-la en disant qu'elle le
   contredit ; ne corrige pas en écrasant, on tranchera sur l'acte.

Si tu hésites entre deux formulations, choisis **la plus prudente et la plus longue**. Une phrase
qui dit « peut-être », « il me semble » ou « à vérifier » a infiniment plus de valeur qu'une phrase
nette qui se révélera fausse : la première se vérifie, la seconde se propage.

## 12. Ce qu'on ne fait pas

**On ne contourne aucune protection.** Les visionneuses d'archives ont des limites de
consultation et des murs anti-robots (Cloudflare, Anubis). Si l'un se déclenche, **ralentis** —
ne cherche pas à passer outre. Dans ce travail, deux déclenchements ont été réglés en espaçant
simplement les requêtes.

**On n'accepte pas de conditions d'utilisation** à la place de quelqu'un. Si un site d'archives
demande d'accepter quelque chose, demande à la personne que tu aides de le faire elle-même.

**On ne crée pas de compte et on ne saisit pas de mot de passe.** Jamais.

**On ne contacte personne** — ni un cousin repéré sur Geneanet, ni une mairie, ni un service
d'archives — sans l'accord explicite de la personne que tu aides. Rédige le message, montre-le,
et laisse-la l'envoyer.

**On ne publie rien sur une personne vivante.** Ni dans une recherche web, ni dans un message à
un site, ni nulle part de public. Voir le [CLAUDE.md](CLAUDE.md).
