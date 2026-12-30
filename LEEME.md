# Publicar Mi piano

## GitHub Pages

1. Creá un repositorio público y subí `index.html`, `manifest.json` y los tres íconos `.png`.
2. Settings → Pages → Deploy from a branch → `main`, carpeta `/ (root)`.

## Firebase (para sincronizar celu y compu)

1. En console.firebase.google.com creá un proyecto y agregá una app web.
2. Copiá el objeto de configuración y reemplazá `const firebaseConfig = null;` en `index.html`.
3. Authentication → activá Google. En Settings → Authorized domains agregá `TUUSUARIO.github.io`.
4. Firestore Database → crear, y en Rules pegá:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
    match /perfiles/{uid} {
      allow read: if request.auth != null && (request.auth.uid == uid || request.auth.uid in resource.data.amigos);
      allow write: if request.auth != null && request.auth.uid == uid;
      match /audios/{dia} {
        allow read: if request.auth != null && (request.auth.uid == uid || request.auth.uid in get(/databases/$(database)/documents/perfiles/$(uid)).data.amigos);
        allow write: if request.auth != null && request.auth.uid == uid;
      }
    }
  }
}
```

## Conectar el teclado

Si tiene salida USB-MIDI, conectalo y tocá "Conectar teclado" en la pestaña Notas. Funciona en Chrome (compu y Android, con adaptador OTG). En iPhone usá las teclas de la pantalla.

## Instalar en el celu

- Android (Chrome): menú de tres puntos → Agregar a la pantalla principal (o Instalar app).
- iPhone (Safari): botón Compartir → Agregar a inicio.
