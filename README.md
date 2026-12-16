# Dictionnaire chinois-français de Ci Mei

Dictionnaire libre chinois-français utilisé par l'application iOS [Ci Mei](https://github.com/Ci-Mei), publié sous licence **CC BY-SA 4.0**.

## Fichiers

| Fichier | Contenu |
|---|---|
| `dictionnaire-zh-fr.tsv` | 134 327 entrées (CC-CEDICT + entrées propres à CFDICT), dont 57 164 avec un sens français. Colonnes : `id`, `simplifie`, `traditionnel`, `pinyin`, `pinyin_num`, `sens_fr`, `sens_en`, `niveau_hsk` (1 à 3 pour les mots du HSK 3.0, vide sinon). Sens séparés par ` / `. |
| `sens-courts-hsk1-3.tsv` | Pour chacun des 1 000 mots du HSK 3.0 niveaux 1 à 3, un sens court en français, dans l'acception du programme officiel, rédigé par Ci Mei. L'`id` reprend le numéro du programme (`L1-0001`). |
| `complements-fr.tsv` | Traductions françaises ajoutées à la main par Ci Mei pour des mots absents de CFDICT. |

Encodage UTF-8, séparateur tabulation, fins de ligne LF.

## Sources et crédits

- **CFDICT**, © Chine Informations (David Houstin), https://chine.in/mandarin/dictionnaire/CFDICT/, version du 14/12/2024, licence [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Sens français.
- **CC-CEDICT**, © MDBG, https://www.mdbg.net/chinese/dictionary?page=cc-cedict, version du 12/09/2026, licence [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Entrées, pinyin et sens anglais.
- Ajouts et sens courts : Ci Mei, 2026.

Les entrées ont été fusionnées et rapprochées par Ci Mei (même simplifié, traditionnel et pinyin) ; les sens n'ont pas été modifiés, sauf dans `complements-fr.tsv` et `sens-courts-hsk1-3.tsv`. La CC BY-SA 3.0 de CFDICT permet de diffuser une adaptation sous une version ultérieure de la même licence : l'ensemble est donc publié sous CC BY-SA 4.0.

## Licence

[Creative Commons Attribution - Partage dans les mêmes conditions 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/deed.fr) (voir `LICENSE`). Tu peux réutiliser, modifier et redistribuer ces données, y compris à des fins commerciales, à condition de créditer les sources ci-dessus et de publier tes modifications sous la même licence.

Seules ces données sont sous cette licence. Le code, l'audio, les leçons et les illustrations de l'application Ci Mei n'en font pas partie.
