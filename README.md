# LAB-18-FireStorm-R-solution-d-taill-e-tape-par-tape
<img width="1161" height="677" alt="image" src="https://github.com/user-attachments/assets/a2ee8642-beca-4a67-9173-ad7ee96828ab" />
<?xml version="1.0" encoding="utf-8"?>
<img width="1250" height="460" alt="image" src="https://github.com/user-attachments/assets/dcbe5759-cb93-48c8-af98-842072b4d07b" />
<img width="929" height="902" alt="image" src="https://github.com/user-attachments/assets/2424fcb1-1ef4-4d46-8f55-6ee3aa8c6a41" />
<img width="542" height="899" alt="image" src="https://github.com/user-attachments/assets/37f4a163-b0c1-4bbc-8a2a-6f466e451fe7" />
Rapport d'Intervention 
📱 Android Security Audit: FireStorm Challenge
> **Audit de sécurité mobile : Exploitation du "Dead Code" par Instrumentation Dynamique (Frida)**
> Stack Technique
| Catégorie | Outils utilisés |
| :--- | :--- |
| **Analyse Statique** | `Jadx-GUI`, `AndroidManifest.xml` |
| **Instrumentation** | `Frida (v17.9.1)`, `JavaScript` |
| **Communication** | `ADB (Android Debug Bridge)` |
| **Exploitation Cloud** | `Python 3`, `Pyrebase4 (Firebase API)` |
| **Cible** | `Émulateur Android (x86_64)`, `FireStorm.apk` |

Déroulement de l'Audit

1️ Analyse Statique (Reversing)
L'exploration du code source via **Jadx-GUI** a révélé une méthode isolée dans la classe `MainActivity` :
* **Package :** `com.pwnsec.firestorm`
* **Méthode :** `public String Password()`
* **Observation :** Cette fonction n'est appelée par aucun composant de l'application (Boutons, Listeners, onCreate). Elle combine des ressources locales (`strings.xml`) et un appel à une bibliothèque native (`libfirestorm.so`).

2️ Instrumentation Dynamique (Hooking)
Pour activer cette logique "morte", j'ai injecté un script Frida personnalisé. 
**Objectif :** Rechercher l'instance active de `MainActivity` en mémoire et forcer l'exécution de la méthode `Password()`.

```javascript
// Extrait du script d'instrumentation
Java.choose('com.pwnsec.firestorm.MainActivity', {
    onMatch: function(instance) {
        var secret = instance.Password();
        console.log("[+] Secret intercepté : " + secret);
    }
});
