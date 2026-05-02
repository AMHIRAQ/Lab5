🔓 Lab — OWASP UnCrackable Level 2
Analyse d'une application Android avec bibliothèque native (JNI)


Niveau : Débutant / Intermédiaire
Durée estimée : 2h à 3h
Domaine : Reverse engineering Android, analyse statique
Outils : JADX-GUI · Ghidra · adb · unzip


Aperçu
Dans ce laboratoire, l'objectif est d'apprendre à analyser une application Android qui cache sa logique importante dans une bibliothèque native. L'application semble simple : un champ de texte permet de saisir une valeur, puis un bouton déclenche une vérification. Pourtant, cette vérification n'est pas entièrement visible dans le code Java.
La chaîne saisie dans l'interface est transmise depuis MainActivity à un objet CodeCheck, qui charge une bibliothèque native via System.loadLibrary("foo") puis appelle une méthode JNI nommée bar. Cette fonction native effectue ensuite une comparaison de chaînes avec strncmp, ce qui mène à la récupération du secret.
Ce lab a été enrichi pour être plus simple et plus progressif. Chaque étape explique ce qu'il faut faire, ce qu'il faut observer, pourquoi cela compte, et où placer les captures d'écran dans un compte rendu.

Table des matières

Objectifs pédagogiques
Prérequis
Outils nécessaires
Résultat attendu
Partie 1 — Découverte de l'application
Partie 2 — Trouver où commence la vérification
Partie 3 — Comprendre le rôle de CodeCheck
Partie 4 — Retrouver la bibliothèque native
Partie 5 — Analyser le code natif avec Ghidra
Partie 6 — Comprendre la comparaison avec strncmp
Partie 7 — Décoder le secret
Partie 8 — Valider la solution
Résumé du flux de l'application
Ce qu'il faut retenir
Conclusion
Troubleshooting


Objectifs pédagogiques
À la fin du lab, il sera possible de :

Comprendre le rôle d'un APK dans Android
Observer le comportement d'une application avant de lire son code
Identifier le point de départ d'une vérification dans MainActivity
Reconnaître le chargement d'une bibliothèque native avec System.loadLibrary
Comprendre le principe d'une méthode native en Java
Localiser un fichier .so dans un APK Android
Ouvrir une bibliothèque native dans Ghidra
Retrouver une fonction JNI exportée
Repérer une comparaison de chaînes avec strncmp
Décoder une valeur hexadécimale ASCII
Retrouver le secret final et le valider dans l'application


Prérequis
Ce lab demande seulement des bases simples :

Connaître l'idée générale d'une application Android
Savoir lancer une commande dans un terminal
Savoir installer une application sur un émulateur avec adb
Avoir déjà vu un peu de Java (reconnaître une classe et une méthode suffit)


Outils nécessaires
OutilRôleLienadbInstaller l'APK sur l'émulateurInclus dans Android SDKJADX-GUIDécompiler le code Java de l'APKgithub.com/skylot/jadxGhidraAnalyser la bibliothèque native .soghidra-sre.orgunzipExtraire les fichiers de l'APKDisponible par défaut sous Linux/macOSÉmulateur AndroidExécuter l'applicationAndroid Studio AVD

Note OWASP MASTG : Les applications Android peuvent embarquer du code natif compilé sous forme de bibliothèques ELF .so, chargées au runtime via JNI. C'est exactement le cas dans ce challenge.


Résultat attendu
À la fin du lab, l'analyse doit permettre de retrouver le secret correct, puis de le saisir dans l'application pour valider le challenge.
Thanks for all the fish

Partie 1 — Découverte de l'application
Étape 1 — Installer et lancer l'APK
La première étape consiste à installer l'application et à observer son interface. Il ne faut pas chercher à aller trop vite dans le code. Une bonne analyse commence toujours par le comportement visible.
Action :
bashadb install UnCrackable-Level2.apk
Lancer ensuite l'application sur l'émulateur ou l'appareil.
Ce qu'il faut observer :
L'application affiche une interface simple avec un champ de saisie et un mécanisme de validation. Le challenge repose sur l'idée de saisir la bonne chaîne dans le champ texte.
┌─────────────────────────────────────┐
│  UnCrackable Level 2                │
│  ─────────────────────────────────  │
│                                     │
│  This is not the key.               │
│                                     │
│  ┌─────────────────────────────┐    │
│  │                             │    │
│  └─────────────────────────────┘    │
│                                     │
│         [ VERIFY ]                  │
│                                     │
└─────────────────────────────────────┘

Explication : À ce stade, il ne faut pas encore chercher le secret. L'objectif est uniquement de comprendre ce que l'utilisateur normal voit.

📸 Emplacement capture 1 : Interface de l'application à l'ouverture.

Étape 2 — Tester quelques valeurs incorrectes
Avant d'ouvrir le code, il faut confirmer que l'application compare bien l'entrée utilisateur à une valeur attendue.
Action : Saisir quelques chaînes de test, puis valider à chaque fois :
test
1234
hello
android
Ce qu'il faut observer :
Une mauvaise valeur provoque l'affichage d'un message d'erreur :
┌─────────────────────────────────────┐
│  ╔═══════════════════════════════╗  │
│  ║  Nope... Try again.           ║  │
│  ╚═══════════════════════════════╝  │
└─────────────────────────────────────┘

Explication : Cette étape montre que l'application contient une logique de comparaison. Il existe donc quelque part une donnée de référence ou un secret.


Checkpoint ✅ : Il est clair que l'application attend une chaîne précise.


Partie 2 — Trouver où commence la vérification
Étape 3 — Décompiler l'APK avec JADX
Pour comprendre la logique Java, il faut ouvrir l'APK dans un décompilateur comme JADX.
Action :
bashjadx-gui UnCrackable-Level2.apk
Puis rechercher la classe MainActivity.
Ce que JADX affiche (arborescence) :
📦 Source code
 └── 📂 sg.vantagepoint.uncrackable2
      ├── 📄 MainActivity
      └── 📄 CodeCheck
 └── 📂 sg.vantagepoint.a
      ├── 📄 a
      └── 📄 b

Explication : L'interface ne contient pas toujours toute la logique. Souvent, elle récupère la valeur saisie et l'envoie vers une autre classe. Il faut donc suivre cette valeur.

📸 Emplacement capture 2 : APK ouvert dans JADX, arborescence des classes visible à gauche.

Checkpoint ✅ : MainActivity est identifiée.


Étape 4 — Repérer l'appel de validation dans MainActivity
Une fois dans MainActivity, il faut chercher la méthode qui traite la valeur saisie.
Action : Repérer le code lié au bouton de vérification.
Ce que JADX affiche dans MainActivity :
javapublic class MainActivity extends AppCompatActivity {

    private CodeCheck m;

    static {
        System.loadLibrary("foo");
    }

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        this.m = new CodeCheck();
        // ... détection root/debug ...
        setContentView(R.layout.activity_main);
    }

    public void verify(View view) {
        String str = ((EditText) findViewById(R.id.edit_text)).getText().toString();
        AlertDialog create = new AlertDialog.Builder(this).create();
        if (this.m.a(str)) {
            create.setTitle("Success!");
            create.setMessage("This is the correct secret.");
        } else {
            create.setTitle("Nope...");
            create.setMessage("That's not it. Try again.");
        }
        create.show();
    }
}

Explication : La chaîne tapée par l'utilisateur est envoyée à this.m.a(str). Cela indique qu'un autre objet, CodeCheck, prend en charge la vérification.

📸 Emplacement capture 3 : Méthode verify() ouverte dans JADX.

Checkpoint ✅ : On sait que la vérification n'est pas faite directement dans MainActivity.


Partie 3 — Comprendre le rôle de CodeCheck
Étape 5 — Identifier la classe qui effectue la vérification
La méthode appelée par MainActivity appartient à la classe CodeCheck. C'est cette classe qui fait le lien entre Java et le code natif.
Action : Dans JADX, chercher la classe CodeCheck.
Ce que JADX affiche :
javapublic class CodeCheck {

    private native boolean bar(byte[] bArr);

    public boolean a(String str) {
        return bar(str.getBytes());
    }
}
Points critiques à observer :
ÉlémentSignificationprivate native boolean bar(byte[] bArr)Méthode implémentée en C/C++, pas en Javastr.getBytes()L'entrée utilisateur est convertie en tableau de bytesreturn bar(...)La vérification réelle est déléguée au code natif

Explication : Le mot-clé native signifie que l'implémentation n'est pas en Java. Son code se trouve dans une bibliothèque compilée en C/C++, le fichier libfoo.so. JADX ne peut pas décompiler ce code — il faut utiliser Ghidra.

📸 Emplacement capture 4 : Classe CodeCheck ouverte dans JADX, ligne native visible.

⚠️ Pourquoi cette étape est importante : C'est ici que l'on comprend que le secret ne sera probablement pas visible en clair dans les classes Java.


Checkpoint ✅ : Il est clair que la vérification se fait dans une bibliothèque native.


Partie 4 — Retrouver la bibliothèque native
Étape 6 — Extraire le contenu de l'APK
L'appel System.loadLibrary("foo") indique qu'un fichier nommé libfoo.so doit exister dans l'APK. Un fichier APK n'est qu'une archive ZIP.
Action :
bashunzip UnCrackable-Level2.apk -d uncrackable_l2
ls -R uncrackable_l2/lib
Ce que la commande affiche :
uncrackable_l2/lib:
arm64-v8a  armeabi-v7a  x86  x86_64

uncrackable_l2/lib/arm64-v8a:
libfoo.so

uncrackable_l2/lib/armeabi-v7a:
libfoo.so

uncrackable_l2/lib/x86:
libfoo.so

uncrackable_l2/lib/x86_64:
libfoo.so
Quelle version choisir ?
ArchitectureUsageRecommandé pour l'analysearm64-v8aTéléphones récentsPossiblearmeabi-v7aTéléphones anciensPossiblex86Émulateur 32-bit✅ Recommandéx86_64Émulateur 64-bit✅ Recommandé

Explication : Android peut embarquer plusieurs versions d'une même bibliothèque pour fonctionner sur différents types de processeurs. Une seule version suffit pour l'analyse statique. On choisit x86_64 pour l'analyse avec Ghidra.

📸 Emplacement capture 5 : Dossier lib/ avec les 4 architectures. Fichier libfoo.so sélectionné dans x86_64.

Checkpoint ✅ : La bibliothèque libfoo.so est localisée.


Partie 5 — Analyser le code natif avec Ghidra
Étape 7 — Importer libfoo.so dans Ghidra
Ghidra est un logiciel libre d'ingénierie inverse développé par la NSA. Il permet de décompiler des binaires natifs et de générer un pseudo-code C lisible.
Action :
bash# Windows
C:\ghidra_12.0.4_PUBLIC> ghidraRun.bat

# Linux / macOS
./ghidraRun
Puis dans l'interface Ghidra :

File → New Project → Non-Shared Project → nommer le projet
File → Import File → sélectionner uncrackable_l2/lib/x86_64/libfoo.so
Cliquer OK sur la boîte de dialogue d'import
Double-cliquer sur le fichier importé pour l'ouvrir dans CodeBrowser
Lancer l'analyse automatique : Analyze → Auto Analyze 'libfoo.so' → Analyze

Ce que Ghidra affiche après import :
┌─────────────────────────────────────────────────────┐
│  Import Results Summary                             │
│  ─────────────────────────────────────────────────  │
│  File: libfoo.so                                    │
│  Format: ELF (Executable and Linking Format)        │
│  Language: x86:LE:64:default (gcc)                  │
│  Compiler: gcc                                      │
│                                                     │
│  Blocks: 6    Symbols: 42    Functions: 12          │
└─────────────────────────────────────────────────────┘

Explication : Ghidra charge les fonctions, les symboles, les chaînes et produit un pseudo-code décompilé. L'analyse automatique est obligatoire — sans elle, Ghidra n'identifie pas les fonctions.

📸 Emplacement capture 6 : Fenêtre d'import Ghidra avec les informations de libfoo.so.
📸 Emplacement capture 7 : Progression de l'analyse automatique (barre de progression).

Checkpoint ✅ : La bibliothèque est chargée dans Ghidra.


Étape 8 — Chercher la fonction JNI liée à bar
Les fonctions JNI suivent un schéma de nommage particulier. OWASP MASTG explique qu'elles sont exportées avec un nom dérivé du package, de la classe et de la méthode Java.
Schéma de nommage JNI :
Java_<package>_<Classe>_<méthode>
     ↓
Java_sg_vantagepoint_uncrackable2_CodeCheck_bar
Action : Dans Ghidra, utiliser la recherche de symbole :
Window → Symbol Table → filtrer avec : Java_
ou utiliser le raccourci Ctrl+Shift+E → taper CodeCheck_bar.
Ce que Ghidra affiche dans la Symbol Table :
┌─────────────────────────────────────────────────────────────────┐
│  Symbol Table                                          Filter: Java_  │
│  ─────────────────────────────────────────────────────────────  │
│  Name                                          Address    Type  │
│  ──────────────────────────────────────────────────────────     │
│  Java_sg_vantagepoint_uncrackable2_CodeCheck_bar  00010560  Function │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
Double-cliquer sur Java_sg_vantagepoint_uncrackable2_CodeCheck_bar pour naviguer vers la fonction.

Explication : Même si le nom paraît intimidant, il s'agit juste de la version native de la méthode Java CodeCheck.bar. Le JNI transforme le nom de la méthode Java en un nom de symbole C exporté selon cette convention.

📸 Emplacement capture 8 : Symbol Table Ghidra avec la fonction JNI visible et sélectionnée.

Checkpoint ✅ : La fonction native de vérification est identifiée.


Partie 6 — Comprendre la comparaison avec strncmp
Étape 9 — Lire le pseudo-code de la fonction native
Une fois la fonction JNI ouverte, Ghidra affiche le pseudo-code dans le panneau Decompiler (à droite).
Ce que Ghidra affiche dans le Decompiler :
cundefined4 Java_sg_vantagepoint_uncrackable2_CodeCheck_bar
          (JNIEnv *param_1, jobject param_2, jbyteArray param_3)
{
  int iVar1;
  undefined4 uVar2;
  int in_GS_OFFSET;
  undefined local_30 [23];
  int local_15;

  local_15 = *(int *)(in_GS_OFFSET + 0x14);    // Stack canary

  if (DAT_00014008 == '\x01') {                 // Vérification flag intégrité
    builtin_strncpy(local_30, "Thanks for all the fish", 0x18);  // 🔑 LE SECRET
    iVar1 = (*(*param_1)->GetArrayLength)(param_1, param_3);
    if (iVar1 == 0x17) {                        // Vérification longueur == 23
      jbyte *pbVar3 = (*(*param_1)->GetByteArrayElements)(param_1, param_3, 0);
      iVar1 = strncmp((char *)pbVar3, (char *)local_30, 0x17);  // Comparaison
      if (iVar1 == 0) {
        uVar2 = 1;                              // ✅ Succès
      } else {
        uVar2 = 0;                              // ❌ Échec
      }
    }
  }
  // Stack canary check...
  return uVar2;
}
Analyse ligne par ligne :
#CodeSignification1*(int *)(in_GS_OFFSET + 0x14)Stack canary — protection anti-buffer overflow2DAT_00014008 == '\x01'Vérification d'un flag d'intégrité global (anti-tamper)3builtin_strncpy(local_30, "Thanks for all the fish", 0x18)🔑 Copie du secret en clair dans un buffer local (24 octets)4GetByteArrayElements(param_1, param_3, 0)Récupération de l'input utilisateur via JNI5iVar1 == 0x17 (= 23 en décimal)Vérification de la longueur : exactement 23 caractères6strncmp(__s1, local_30, 0x17)Comparaison byte-à-byte de l'input avec le secret7uVar2 = 1 → return uVar2✅ Retourne true si strncmp == 0 → Succès !
📸 Emplacement capture 9 : Fenêtre Decompiler de Ghidra avec le pseudo-code de la fonction. La ligne builtin_strncpy avec la chaîne en clair est visible.

Ce qu'il faut retenir : Il n'est pas nécessaire de comprendre tout le pseudo-code. Il suffit de repérer la comparaison et la donnée utilisée comme référence. Ici, la chaîne est en clair : Thanks for all the fish.


Checkpoint ✅ : La chaîne secrète est directement visible dans le code décompilé.


Étape 10 — Cas alternatif : si la chaîne est en hexadécimal
Dans certains cas, la chaîne peut être stockée sous forme hexadécimale. Si Ghidra affiche quelque chose comme :
6873696620656874206c6c6120726f6620736b6e616854
Il faut passer à l'étape suivante pour la décoder. Si la chaîne est directement lisible comme ci-dessus, passer directement à la Partie 8.

Checkpoint ✅ : La chaîne encodée (ou en clair) a été identifiée.


Partie 7 — Décoder le secret (si nécessaire)
Étape 11 — Convertir l'hexadécimal en ASCII
Si la valeur trouvée dans Ghidra est en hexadécimal, la décoder avec Python :
Action :
pythonhex_data = "6873696620656874206c6c6120726f6620736b6e616854"
print(bytes.fromhex(hex_data).decode("ascii"))
Résultat :
hsif eht lla rof sknahT

Explication : Chaque paire hexadécimale correspond à un caractère ASCII. La chaîne obtenue ressemble à une phrase, mais elle est inversée.

📸 Emplacement capture 10 : Terminal Python avec le décodage hexadécimal.

Étape 12 — Inverser la chaîne pour obtenir la phrase finale
La chaîne ASCII est stockée à l'envers. Il faut la lire de droite à gauche.
Action :
pythons = "hsif eht lla rof sknahT"
print(s[::-1])
Résultat :
Thanks for all the fish

Explication : Le secret n'était pas stocké directement sous sa forme lisible. Une inversion simple a été utilisée pour rendre la découverte moins immédiate.

📸 Emplacement capture 11 : Terminal Python avec l'inversion de la chaîne et le résultat final.

Checkpoint ✅ : Le secret correct est connu : Thanks for all the fish.


Partie 8 — Valider la solution
Étape 13 — Tester le secret dans l'application
Il faut maintenant revenir à l'application et saisir la chaîne trouvée.
Action : Entrer la valeur suivante dans le champ texte, puis appuyer sur VERIFY :
Thanks for all the fish
Ce qu'il faut observer :
┌─────────────────────────────────────┐
│  ╔═══════════════════════════════╗  │
│  ║  Success!                     ║  │
│  ║  This is the correct secret.  ║  │
│  ╚═══════════════════════════════╝  │
│              [ OK ]                 │
└─────────────────────────────────────┘

Explication : Cette validation finale confirme que l'analyse statique a bien permis de retrouver le secret attendu.

📸 Emplacement capture 12 : Application affichant le message "Success!" après saisie de la bonne chaîne.

Checkpoint final ✅ : Le challenge est résolu.


Résumé du flux de l'application
Le chemin logique complet suivi par l'entrée utilisateur :
Utilisateur saisit une chaîne
           │
           ▼
    MainActivity.verify()
    récupère le texte du champ EditText
           │
           ▼
    CodeCheck.a(String str)
    convertit la String en byte[]
           │
           ▼
    CodeCheck.bar(byte[] bArr)      ← méthode native (JNI)
           │
           ▼
    libfoo.so
    Java_sg_vantagepoint_uncrackable2_CodeCheck_bar()
           │
           ├── Vérifie le flag d'intégrité (DAT_00014008)
           ├── Charge le secret : "Thanks for all the fish"
           ├── Vérifie que len(input) == 23
           └── strncmp(input, secret, 23)
                        │
              ┌─────────┴─────────┐
              ▼                   ▼
          == 0                  != 0
       "Success!"          "Nope... Try again."

Ce qu'il faut retenir
Ce lab montre une idée importante en sécurité mobile : une logique sensible peut être déplacée du code Java vers le code natif. Cela rend l'analyse plus difficile, mais pas impossible.
OWASP MASTG rappelle que ces bibliothèques natives sont chargées via JNI et nécessitent souvent un désassembleur ou un décompilateur natif pour être étudiées.
Pour un débutant, la bonne méthode est simple :

Observer le comportement de l'application
Suivre la donnée entrée par l'utilisateur dans le code
Identifier la classe Java qui traite cette donnée
Repérer l'appel à une bibliothèque native (System.loadLibrary)
Extraire et ouvrir la bibliothèque .so dans Ghidra
Chercher la fonction JNI correspondante
Chercher une comparaison de chaînes (strncmp)
Extraire et décoder la valeur cachée si nécessaire


Conclusion
Ce lab est excellent pour débuter en reverse engineering Android, car il montre une transition très pédagogique entre le code Java et le code natif. L'application paraît simple, mais la logique utile se trouve dans une bibliothèque .so, chargée via JNI.
En suivant l'analyse, on remonte depuis l'interface utilisateur jusqu'à CodeCheck, puis jusqu'à la fonction bar, ensuite à strncmp, et enfin à la chaîne secrète "Thanks for all the fish".
La sécurité par obscurité (code natif) ne constitue pas une protection suffisante. Les chaînes sensibles stockées en clair dans un binaire .so sont trivialement récupérables via Ghidra. L'analyse statique pure suffit ici — aucun débogueur ni Frida n'est nécessaire pour ce niveau.

Pour sécuriser correctement une telle application, il faudrait : dériver la clé dynamiquement, utiliser un algorithme de vérification sans stocker la référence en clair, et implémenter une attestation d'intégrité du binaire native.


Troubleshooting
ProblèmeSolutionjadx-gui ne montre pas la bonne classe rapidementUtiliser la recherche globale (Ctrl+F) sur MainActivity, CodeCheck ou loadLibraryGhidra affiche trop de fonctions dans le Symbol TreeFiltrer avec Java_ ou directement CodeCheck_barLa valeur trouvée dans Ghidra semble illisibleVérifier si elle est en hexadécimal ASCII et utiliser le script Python de l'étape 11La chaîne décodée reste étrangeEssayer de la lire à l'envers (étape 12)L'application refuse encore la réponseVérifier les majuscules, les espaces et l'orthographe exacte : Thanks for all the fishadb install échoueVérifier que l'émulateur est démarré avec adb devicesGhidra ne reconnaît pas le formatVérifier que le fichier .so sélectionné est bien x86_64 et non ARM

Lab basé sur OWASP UnCrackable-Level2.apk — OWASP Mobile Security Testing Guide (MASTG)
