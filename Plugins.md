# Plugins

Un plugin, ou complément, est un petit programme distinct, généralement créé par un tiers ou un groupe de bénévoles, qui se rajoute au logiciel principal afin d'étendre ses fonctionnalités. Il en existe plus d'une centaine pour Notepad++, directement gérés au sein du logiciel par le [[Plugin manager]], listés sur la page [Plugin Central](http://sourceforge.net/apps/mediawiki/notepad-plus/index.php?title=Plugin_Central) du wiki anglophone et souvent disponibles par le projet Sourceforge [npp-plugins](http://sourceforge.net/projects/npp-plugins/files).

Quelques plugins particulièrement utiles sont disponibles par défaut dans Notepad++ si l'option plugins a été laissée cochée lors de l' [[Installation]]. S'ils sont absents il faudra procéder à l'installation manuelle du Plugin Manager. La liste change régulièrement, version après version, au gré des besoins et des compatibilités.

- [[Plugin manager]] : Gestionnaire de plugins
- [[dspellcheck]] : Correcteur orthographique
- [[nppftp]] : Client FTP
- [[nppexport]] : Export ou copie WYSIWYG
- [[Converter]] :

- [[autosave]] : Sauvegarde automatique
- [[compare]] : Comparaison de fichiers
- [[explorer]] : Explorateur de fichiers
- [[Regex Helper]] : Aide à la recherche par expressions régulières
- [[Source Cookifier]] : Liste des éléments du code
- [[Zen Coding]] : Création rapide de structure html/css

Un plugin en particulier a été intégré directement au logiciel, après des années de loyaux services :

- [[TextFX]] : Outils d'édition

##  Installation manuelle

L'installation de plugins supplémentaires se fait directement dans Notepad++, par le biais du [[Plugin manager]], mais dans des cas très particuliers il est possible de procéder à une installation manuelle. Se référer en priorité - si elles existent - aux instructions du plugin.

Décompresser l'archive du plugin.

Elle contiens au minimum un ou plusieurs fichiers `.dll` qui doivent être placé dans le répertoire `plugins` de votre installation de Notepad++. Par exemple à l'adresse :

    C:\Program Files\Notepad++\plugins

Elle contiens parfois un dossier `Config` dont le contenu doit être placé à l'adresse :
- Pour Windows 7 : `Users\username\AppData\Roaming\Notepad++\plugins\config`
- Pour Windows XP : `document and setting\username\application data\Notepad++\plugins\config`

Pour finir, relancer Notepad++.