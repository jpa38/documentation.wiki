# Rédaction type en markdown

Ce que doit contenir une page markdown en général :

```md
---
Title:    Le titre du document
Author:   Jérome PALANCA
Date:     La date
Comment:  Les commentaires
Copyright:  © JPA 2020
---

<!-- Ci dessus pour inserer les metadonnées dans le documents. Doit être au tout début. -->

<!-- Pour empecher le référencement par google -->
<meta name="robots" content="none" />


<!-- Le sommaire pour MkDocs -->
[TOC]
<!-- FIN sommaire pour MkDocs -->

<!-- Les liens de référence -->
[le_txt]: https://www.google.de/ "Google"
<!-- FIN liens de référence -->



ICI LE CONTENU DU DOCUMENT



<!-- Le sommaire pour MkDocs -->
<!--Le sommaire peu également être ré-inserer la fin du document pour l'ergonomie -->
[TOC]

```