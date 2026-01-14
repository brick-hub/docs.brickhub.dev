---
slug: /installing
description: Learn how to install the Mason CLI.
sidebar_position: 1
---

# 🧑‍💻 Installing Mason CLI

:::info
In order to install [Mason CLI][mason_cli_link] you must have the [Dart SDK][dart_installation_link] installed on your machine.
:::

## 🎯 Pub.dev (recommended)

We recommend installing `mason_cli` from [pub.dev][pub_dev_link]

```bash
# 🎯 Activate from https://pub.dev
dart pub global activate mason_cli
```

:::note

To install a specific version of `mason_cli` from pub, use the following command:

```bash
dart pub global activate mason_cli <VERSION>
```

:::

## 🍺 Homebrew

Alternatively, `mason_cli` can be installed via [homebrew][homebrew_link]

```bash
# 🍺 Install from https://brew.sh
brew tap felangel/mason
brew install mason
```

:::note

To install a specific version of `mason_cli` from homebrew, use the following command:

```bash
brew tap-new felangel/mason
brew extract --version <VERSION> mason felangel/mason
brew install felangel/mason/mason@<VERSION>
```

:::

## 📚 Summary

Once you have successfully installed the `mason_cli` you can verify your setup by running the `mason` command in your terminal. If `mason_cli` was installed correctly, you should see something similar to the following output:

```bash
🧱  mason • lay the foundation!
Usage: mason <command> [arguments]
Global options:
-h, --help       Print this usage information.
    --version    Print the current version.
Available commands: ...
```
:::note
🔴 Problème rencontré

Après l’installation de Mason CLI avec Dart, si la commande mason n’est pas reconnue par le terminal, même si l’installation s’est déroulée sans erreur.

```bash
mason: command not found

Ou avertissement indiquant que ~/.pub-cache/bin n’est pas dans le PATH
```
:::

✅ Solution sur Ubuntu / Linux

1️⃣ Ajouter Dart au PATH

Dans le terminal :
```bash
echo 'export PATH="$PATH:$HOME/.pub-cache/bin"' >> ~/.bashrc
```
:::note

(Si tu utilises zsh, remplacer .bashrc par .zshrc)
:::

2️⃣ Recharger la configuration

```bash
source ~/.bashrc
```
3️⃣ Vérification

```bash
mason --version
```
✅ Solution sur Windows

1️⃣ Récupérer le chemin Dart

Chemin par défaut :
```bash
C:\Users\<NomUtilisateur>\AppData\Local\Pub\Cache\bin
```

2️⃣ Ajouter au PATH

```bash
Win + R → sysdm.cpl

Onglet Avancé

Variables d’environnement

Dans Variables utilisateur → sélectionner Path

Modifier → Nouveau

Coller le chemin ci-dessus

OK → OK → OK
```
:::note
3️⃣ Redémarrer le terminal (important)

4️⃣ Vérification
mason --version
:::
[dart_installation_link]: https://dart.dev/get-dart
[homebrew_link]: https://brew.sh
[mason_cli_link]: https://github.com/felangel/mason/tree/master/packages/mason_cli
[pub_dev_link]: https://pub.dev
