---
section: guides
lang: fr
topics: [browser-processing, privacy, repair]
slug: reparer-un-fichier-pdf-endommage
title: Réparer un fichier PDF endommagé
description: "Votre PDF ne s’ouvre plus ? Diagnostiquez le problème, récupérez les pages encore lisibles et vérifiez la copie réparée, sans envoyer le fichier."
h1: Réparer un fichier PDF endommagé
lead: Une réparation reconstruit la structure encore lisible du PDF. Elle ne peut pas recréer les octets ni les pages qui ont disparu du fichier.
author: Mathias
image: /articles/repair-pdf/holy-pdf-repair-ui-fr-desktop.webp
published: 2026-11-30
---

Pour réparer un fichier PDF endommagé, commencez par récupérer une nouvelle copie depuis sa source. Si elle reste illisible, ouvrez [Réparer un PDF](/fr/reparer-pdf) et choisissez le fichier. Holy PDF reconstruit alors ce qu’il parvient encore à lire. Vérifiez le nombre de pages affiché, puis cliquez sur **Réparer le PDF** pour obtenir la copie.

Gardez l’original. Une réparation peut sauver un téléchargement interrompu ou une structure interne abîmée, mais elle ne remplace pas une sauvegarde : ce qui manque dans le fichier ne peut pas revenir.

<figure class="article-visual article-visual--hero">
  <picture>
    <source media="(max-width: 40rem)" srcset="/articles/repair-pdf/holy-pdf-repair-ui-fr-mobile.webp" width="390" height="450" />
    <img src="/articles/repair-pdf/holy-pdf-repair-ui-fr-desktop.webp" alt="Interface française de Holy PDF après lecture de trois pages d’un PDF synthétique endommagé" width="960" height="521" loading="eager" decoding="async" />
  </picture>
  <figcaption>L’interface actuelle affiche ici les trois pages relues dans la copie reconstruite à partir d’un document de test synthétique.</figcaption>
</figure>

## Diagnostic rapide : faut-il réparer ce PDF ?

Suivez cet arbre de décision avant de modifier le fichier :

1. **Le fichier fait 0 octet ou son téléchargement n’est pas terminé ?** Téléchargez-le de nouveau. Aucun outil ne peut reconstruire des données absentes.
2. **Une nouvelle copie s’ouvre normalement ?** Utilisez-la et laissez le fichier défectueux de côté. Il n’y a rien à réparer.
3. **Le fichier s’ouvre, mais seulement dans un lecteur ?** Enregistrez d’abord une copie avec ce lecteur, puis ouvrez-la ailleurs pour la contrôler. Si le problème persiste, essayez l’outil de réparation.
4. **Aucun lecteur ne l’ouvre, ou tous signalent un PDF endommagé ou corrompu ?** [Réparer un PDF](/fr/reparer-pdf) peut reconstruire sa structure à partir des objets encore lisibles.
5. **Le fichier demande un mot de passe ?** Ce n’est pas forcément une corruption. Saisissez le mot de passe connu quand Holy PDF le demande. L’outil ne le devine pas, et la copie réparée conserve cette protection.
6. **Le PDF porte une signature numérique ?** Ne le réparez pas : Holy PDF le refuse, car toute réécriture invaliderait la signature. Demandez une nouvelle copie à l’émetteur.

Un message « format non pris en charge » peut aussi indiquer qu’un autre type de fichier porte l’extension `.pdf`. Retéléchargez le document dans son format d’origine plutôt que de tenter une réparation.

## Réparer le PDF dans Holy PDF

1. Ouvrez [Réparer un PDF](/fr/reparer-pdf).
2. Cliquez sur **Choisir des PDF**, ou déposez le fichier dans la zone prévue.
3. Si le document est protégé, saisissez le **Mot de passe**, puis cliquez sur **Ouvrir**.
4. Pendant l’ouverture, **Je recouds les pages…** indique que la structure est en cours de reconstruction. La fiche apparaît ensuite avec le nombre de pages relues dans cette copie.
5. Cliquez sur **Réparer le PDF**.
6. Quand **Votre PDF est réparé** apparaît, cliquez sur **Télécharger le PDF**.

Le traitement se déroule dans votre navigateur. Le document n’est pas envoyé à Holy PDF ni stocké sur un serveur. [Le fonctionnement du traitement local est détaillé ici](/fr/blog/vos-pdf-restent-sur-votre-appareil).

## Ce que la réparation fait réellement

Un PDF contient des objets — pages, polices, images, signets — et des structures qui indiquent où les retrouver. Un téléchargement coupé ou un logiciel interrompu pendant l’enregistrement peut laisser certains objets dans le fichier tout en perdant sa table de références ou sa fin.

Holy PDF essaie d’abord de reconstruire le fichier avec qpdf pendant son ouverture. Si cette lecture échoue, ou si ce moteur ne se charge pas, PDFium tente de relire le document puis de l’enregistrer dans une structure neuve. La copie est acceptée uniquement si elle contient au moins une page lisible.

Cette opération préserve ce que les moteurs peuvent encore interpréter. Elle ne reconstitue pas les octets absents. Un fichier tronqué peut donc ressortir avec moins de pages, une image manquante ou un élément incomplet. Si rien n’est lisible, l’interface affiche exactement : **Ce PDF est trop abîmé : rien ne s'y relit.**

L’outil réécrit aussi un PDF sain. Il ne fournit donc pas un diagnostic certifiant que le fichier était corrompu : le résultat est dans tous les cas une nouvelle copie.

## Vérifier la copie réparée

Ne concluez pas que tout est revenu parce que le fichier s’ouvre. Contrôlez la copie téléchargée :

1. ouvrez-la dans un autre lecteur PDF que celui utilisé auparavant ;
2. comparez le nombre de pages avec l’original attendu ;
3. regardez la première, une page du milieu et la dernière page ;
4. recherchez puis copiez une phrase importante ;
5. contrôlez les images, tableaux, formulaires, liens et signets dont vous avez besoin ;
6. si le fichier est protégé, fermez-le puis rouvrez-le avec le mot de passe d’origine ;
7. vérifiez les totaux, références et annexes avant d’envoyer le document.

Si des pages manquent, repartez de la source : pièce jointe d’origine, espace client, export du logiciel ou sauvegarde. Relancer la réparation sur la copie ne peut pas faire apparaître des données qui n’étaient plus dans le fichier reçu.

Conservez séparément le fichier d’origine et la copie réparée jusqu’à la fin de ces vérifications.

## Limites à connaître

- **Aucune réparation n’est garantie.** Un fichier trop endommagé, vide ou dépourvu de page lisible est refusé.
- **Les données absentes restent absentes.** Des octets, pages ou objets supprimés ne peuvent pas être recréés.
- **Les PDF protégés exigent le mot de passe connu.** La copie réparée conserve cette protection et doit se rouvrir avec le même mot de passe.
- **Un PDF protégé dont la fin a disparu peut être impossible à réparer.** Sans les informations de chiffrement de cette fin, l’outil refuse de produire des pages illisibles ou blanches.
- **Les PDF signés sont refusés.** Le message est : **Ce PDF contient déjà une signature numérique et ne peut pas être modifié ici.**
- **Un PDF sain est lui aussi réécrit.** L’outil ne dit pas si une anomalie était réellement présente.
- **Le nombre de pages retrouvées n’atteste pas que chaque contenu est intact.** Vérifiez les pages et les éléments importants dans la copie.

## Questions fréquentes

### Peut-on réparer un PDF corrompu gratuitement ?

Oui, vous pouvez essayer avec [Réparer un PDF](/fr/reparer-pdf), sans compte. Le traitement est local. Cela ne signifie pas que tous les fichiers sont récupérables : le résultat dépend des données encore présentes.

### Pourquoi mon PDF est-il endommagé ?

Les causes fréquentes sont un téléchargement ou une pièce jointe tronqués, un transfert interrompu, ou un logiciel fermé avant la fin de l’enregistrement. Une extension `.pdf` ajoutée à un autre type de fichier peut produire un message similaire sans qu’il s’agisse d’un PDF réparable.

### Peut-on récupérer toutes les pages d’un PDF tronqué ?

Seulement si leurs données sont encore dans le fichier. Holy PDF affiche le nombre de pages retrouvées avant la réparation. Si les dernières pages ont disparu avec la fin du fichier, elles ne peuvent pas être recréées.

### Pourquoi la copie réparée a-t-elle moins de pages ?

Le moteur n’a trouvé que ces pages dans les données restantes. Cherchez une autre copie du fichier d’origine ; relancer l’outil sur le résultat n’ajoutera pas les pages manquantes.

### La réparation conserve-t-elle le mot de passe ?

Oui. Vous devez fournir le mot de passe connu pour ouvrir le PDF protégé, et la copie réparée reste protégée par ce même mot de passe.

### Puis-je réparer un PDF signé numériquement ?

Pas avec Holy PDF. L’outil refuse les PDF signés, car une réécriture rendrait leur signature invalide. Demandez une nouvelle copie non endommagée à la personne ou à l’organisme qui l’a signée.

### Mon fichier est-il envoyé sur un serveur ?

Non. Le navigateur charge les moteurs nécessaires puis lit et réécrit le fichier sur votre appareil. Aucun PDF n’est envoyé ni stocké par Holy PDF.

## Sources officielles

- [Spécification publique de l’outil Réparer un PDF de Holy PDF](https://github.com/Snouzy/holy-pdf/blob/main/wiki/specs/2026-10-03-web-repair-design.md)
- [Code source public du moteur de réparation de Holy PDF](https://github.com/Snouzy/holy-pdf/blob/main/apps/web/src/engine/repair.ts)
- [Manuel officiel de qpdf](https://qpdf.readthedocs.io/en/stable/cli.html)
- [Présentation officielle de qpdf](https://qpdf.readthedocs.io/en/stable/overview.html)
