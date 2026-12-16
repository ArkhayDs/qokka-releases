# qokka-releases

Versions publiées de Qokka : les installables et le manifeste de mise à jour. Le code n'est pas ici.

Qokka pilote des modèles locaux (Ollama) et Claude Code sur ses propres postes, depuis un ordinateur ou un téléphone, par [Tailscale](https://tailscale.com) uniquement.

## Installer

Fichiers sur la page [Releases](https://github.com/ArkhayDs/qokka-releases/releases), dans la dernière version :

- **Mac** (Apple Silicon) : `Qokka_<version>_aarch64.dmg`. App non signée : macOS bloque la première ouverture, puis Réglages Système > Confidentialité et sécurité > « Ouvrir quand même ».
- **Windows** : `Qokka_<version>_x64-setup.exe`. La station tourne dans WSL2.
- **Android** : `app-arm64-v8a-release.apk`.

## Mises à jour

- **Mac et Windows** : l'app lit `latest.json` de la dernière version. Un lien « Qokka <version> disponible » apparaît dans sa barre du haut et ouvre Réglages, où « Mettre à jour » installe la version. Les fichiers `.app.tar.gz` servent à cette mise à jour.
- **Android** : [Obtainium](https://github.com/ImranR98/Obtainium) avec l'adresse `https://github.com/ArkhayDs/qokka-releases`.

Les mises à jour Mac et Windows sont signées : l'app refuse une version dont la signature ne correspond pas. L'APK est signé par la même clé Android à chaque version : Android refuse une mise à jour signée par une autre clé.
