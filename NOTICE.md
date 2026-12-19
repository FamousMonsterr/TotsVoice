# NOTICE

Project: https://github.com/FamousMonsterr/TotsVoice

TotsVoice is an unofficial fan mod. *Tales of the Shire* and all related names belong to their
respective owners. The mod is not connected with the makers or the publisher of the game and
does not contain any file of the game.

## Licence of the parts of the project

© 2026 FamousMonsterr. Unless a file says otherwise, everything in this repository is licensed
under the **Creative Commons Attribution-NonCommercial 4.0 International Licence (CC BY-NC 4.0)** —
see [LICENSE](LICENSE): non-commercial use with attribution to the author.

In plain words: the material may be shared and adapted for non-commercial use with a credit to
the author (FamousMonsterr, with a link to the project), a link to the licence and a note about
the changes made; commercial use is forbidden; no additional restrictions may be added.
По-русски (кратко): свободное некоммерческое использование с указанием автора (FamousMonsterr и
ссылка на проект) и с отметкой о внесённых изменениях; коммерческое использование запрещено.
[LICENSE](LICENSE) holds the legal code of the licence as Creative Commons publishes it.

| Part | Licence |
|---|---|
| source code of the plugin and of the patcher (`plugin/src`), installer script, tools | CC BY-NC 4.0 |
| voice recordings (`voice/<lang>/*.ogg`) — created by neural networks from descriptions of the characters; no actor's voice was used | CC BY-NC 4.0 |
| translations of the project (`text/<lang>/`) | CC BY-NC 4.0 |
| data files (`data/`) — identifiers and descriptions | CC BY-NC 4.0 |

The tables of the official languages of the game (`text/<lang>/script_<lang>.tsv` for the twelve
official languages) are the texts of the game in the form in which they are spoken. They are
kept only so that the language can be voiced, are not sold, and are removed at the request of
the rights holder — see [docs/LEGAL.md](docs/LEGAL.md).

## Third-party components

| Component | Used for | Licence | Source |
|---|---|---|---|
| Mono.Cecil | the patcher that adds the mod's calls to the game's assembly on the player's computer | MIT | https://github.com/jbevain/cecil |
| NVorbis | reading Ogg Vorbis in the game plugin (re-linked to the libraries of the game by the build) | MIT | https://github.com/NVorbis/NVorbis |
| PT Serif | font with Cyrillic letters shipped with the text of a language | SIL Open Font License 1.1 | https://github.com/paratype/ptserif |
| faster-whisper | checking recordings against their text in the tools (a tool, not distributed) | MIT | https://github.com/SYSTRAN/faster-whisper |
| FFmpeg | converting and checking audio in the tools (a tool, not distributed) | LGPL/GPL depending on the build | https://ffmpeg.org |
| Inno Setup | building the installer (a tool; its runtime is part of the installer) | Inno Setup licence | https://jrsoftware.org/isinfo.php |
| Inno Setup language files | the installer speaks every planned language; the Chinese files are kept in `installer/lang/` | Inno Setup licence; the translations are credited inside the files | https://github.com/jrsoftware/issrc/tree/main/Files/Languages |

The licence texts of the components that are shipped with the mod are stored next to them:
`plugin/vendor/` and `installer/vendor/`.

The speech models are services and programs of their makers and are not part of this project.

Project: https://github.com/FamousMonsterr/TotsVoice
