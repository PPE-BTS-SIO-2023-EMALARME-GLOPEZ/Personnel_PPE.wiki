# Guide utilisateur

## Arborescence des menus en ligne de commande
``` mermaid
flowchart TD
    A[Authentification] 
    A --> B{Menu principal}
    B --> C[C : Gérer le compte root]
    B --> D[L : Gérer les ligues]
    B --> E[Q : Quitter]

    E --> F{Menu Quitter}
    F --> G[R : Retour en arrière]
    F --> H[A: Quitter sans enregistrer]
    F --> I[Q : Quitter et enregistrer]

    D --> K{Menu Ligue}
    K --> L[L : Afficher les ligues]
    K --> M[A : Ajouter une ligue]
    K --> N[E : Sélectionner une ligue]
    K --> O[Q : Retourner en arrière]

    N --> P{Selection de la ligue}

    P --> Q[l : Afficher la ligue]
    P --> R[e : Gérer les employés]
    P --> S[r : Renommer]
    P --> T[d : Supprimer]
    P --> U[q : Retour]

    R --> V{Gestion des employés}
    V --> W[l : Afficher les employés]
    V --> X[a : ajouter un employé]
    V --> Y[e : Modifier un employé]
    V --> Z[s : Supprimer un employé]
    V --> 1[q : Retour]
```
