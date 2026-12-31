# echo

Figures et données utilisées par les documents du dépôt `kouroukanfouga`.

## Organisation

| Dossier          | Contenu                          |
|------------------|----------------------------------|
| `Figures/csv`    | données au format `.csv`         |
| `Figures/eps`    | figures vectorielles `.eps`      |
| `Figures/jpegs`  | images `.jpeg`                   |
| `Figures/jpgs`   | images `.jpg`                    |
| `Figures/logos`  | logos                            |
| `Figures/pdfs`   | figures vectorielles `.pdf`      |
| `Figures/pngs`   | images `.png`                    |
| `Figures/svgs`   | figures vectorielles `.svg`      |

## Emplacement

`echo` doit être placé à côté de `kouroukanfouga` :

```
~/
├── echo/
└── kouroukanfouga/
```

## Utilisation dans LaTeX

Exemple pour un document placé dans `kouroukanfouga/thesis` :

```latex
\graphicspath{
  {../../echo/Figures/pdfs/}
  {../../echo/Figures/pngs/}
  {../../echo/Figures/logos/}
}
```

Ajouter un `../` par niveau de dossier supplémentaire.
