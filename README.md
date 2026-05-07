# LAB 17 — Maîtriser les BroadcastReceiver en Android

## Objectif du LAB

Ce laboratoire a pour objectif d’apprendre à utiliser les **BroadcastReceiver** en Android avec Java.

Le projet permet de :

- Créer un **Receiver Dynamique** pour détecter le mode avion
- Créer un **Receiver Statique** avec `BOOT_COMPLETED`
- Envoyer et recevoir un **Custom Broadcast**
- Comprendre les différences entre Receiver dynamique et statique
- Manipuler les permissions Android et le `AndroidManifest.xml`

---

# Technologies utilisées

- Android Studio
- Java
- Android SDK API 24+
- BroadcastReceiver
- Intent & IntentFilter

---

# Fonctionnalités réalisées

## Receiver Dynamique

Le receiver détecte automatiquement :

- Activation du mode avion
- Désactivation du mode avion

Un Toast s’affiche immédiatement.

---

## Receiver Statique

Le receiver écoute :

```text
BOOT_COMPLETED
```

Après redémarrage du téléphone ou de l’émulateur, un message apparaît automatiquement.

---

## Custom Broadcast

L’application envoie un broadcast personnalisé :

```java
com.example.receiverdemo.CUSTOM_EVENT
```

Le receiver récupère ensuite le message et affiche un Toast.

---

# Structure du projet

```text
ReceiverDemo/
│
├── MainActivity.java
├── AirplaneModeReceiver.java
├── BootReceiver.java
├── CustomEventReceiver.java
├── AndroidManifest.xml
└── activity_main.xml
```

---

# Capture d’écran

<img width="408" height="591" alt="35" src="https://github.com/user-attachments/assets/fa8a7a29-f9cd-44aa-aa5b-b585d9718d07" />

---

# Code principal

## Receiver Dynamique

```java
registerReceiver(airplaneReceiver, filter);
```

---

## Envoi du Custom Broadcast

```java
Intent intent = new Intent("com.example.receiverdemo.CUSTOM_EVENT");
sendBroadcast(intent);
```

---

## Receiver Statique

```xml
<receiver
    android:name=".BootReceiver"
    android:exported="false">

    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED"/>
    </intent-filter>

</receiver>
```

---

# Résultat obtenu

- Détection du mode avion réussie
- Réception des broadcasts personnalisés réussie
- Boot Receiver fonctionnel
- Toasts affichés correctement

---


---

