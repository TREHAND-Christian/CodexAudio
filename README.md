# CodexAudio

CodexAudio est une extension pour Visual Studio Code sous Windows. Elle affiche la dernière réponse de Codex dans une fenêtre flottante et la lit à voix haute. Tu peux ainsi garder ton code sous les yeux pendant que tu écoutes les explications.

[Télécharger le fichier VSIX sur GitHub](https://github.com/TREHAND-Christian/CodexAudio/releases/latest) · [Mon atelier](https://trehand.fr/atelier/)

## Installer l’extension

Il te faut Windows 10 ou 11, VS Code 1.108 ou plus récent et l’extension Codex d’OpenAI pour VS Code.

1. Télécharge le fichier `codexaudio-*.vsix` dans les fichiers de la version publiée.
2. Dans VS Code, ouvre la palette de commandes avec **Ctrl + Maj + P**.
3. Recherche **VSIX** et lance **Extensions: Install from VSIX...** (installation à partir d’un fichier VSIX).
4. Sélectionne le fichier téléchargé, puis recharge la fenêtre de VS Code.
5. Ouvre le dossier de ton projet et une conversation Codex associée à ce dossier.

## Écouter une réponse

La fenêtre de texte affiche uniquement la dernière réponse. La barre flottante permet de suspendre ou d’arrêter la lecture, de couper le son et de mettre le service en pause. Tu peux choisir une voix Windows (WinRT), régler le volume et la vitesse, et passer les deux fenêtres en thème clair ou sombre.

La traduction facultative utilise `googletrans`. Elle transmet le texte à un service externe. Laisse-la désactivée pour les contenus confidentiels.

## Pourquoi une conversation peut-elle rester muette ?

CodexAudio vérifie que la conversation appartient au dossier ouvert dans VS Code. Si elle vient d’un autre projet, l’extension affiche un avertissement et les titres des conversations du dossier courant. Elle suspend alors le chargement et la lecture de cette conversation. Tu peux toujours l’ouvrir dans Codex.

Pour l’écouter, ouvre le dossier auquel elle appartient et sélectionne à nouveau la conversation.

## Comment fonctionne la détection ?

CodexAudio surveille le fichier `Codex.log` de l’extension OpenAI et repère notamment les lignes suivantes.

```text
Conversation created conversationId=...
maybe_resume_success conversationId=...
```

L’identifiant permet de retrouver la session correspondante sur le PC.

```text
~/.codex/sessions/**/rollout-*<conversationId>.jsonl
```

La détection dépend du format de ces journaux. La fermeture d’une conversation ou la sortie de celle-ci n’y est pas toujours signalée.

## Développer et compiler

Pour travailler sur les sources, installe Node.js et npm. Python 3.12 est recommandé pour le service de lecture. Dans PowerShell, depuis la racine du dépôt, prépare l’environnement.

```powershell
npm install
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Par défaut, la commande `python` est recherchée dans le `PATH` de Windows. Pour choisir un autre interpréteur, renseigne le paramètre VS Code `codexAudio.pythonPath`, par exemple `${workspaceFolder}\.venv\Scripts\python.exe` ou `C:\Python312\python.exe`.

| Commande | Résultat |
| --- | --- |
| `npm run compile` | Vérifie les types et compile l’extension |
| `npm run build:backend` | Construit l’exécutable du service Python |
| `npm run package` | Produit le fichier VSIX à installer dans VS Code |

Git ignore les fichiers `.vsix` générés et les dossiers `dist/`, `build/`, `backend-win/`, `node_modules/` et `.venv/`.

## Licence

Licence ISC. Projet indépendant, sans affiliation avec OpenAI.
