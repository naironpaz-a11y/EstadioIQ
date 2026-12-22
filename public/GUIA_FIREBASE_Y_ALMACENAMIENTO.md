# Guía rápida — Unificar Estadio IQ con Firebase y Almacenamiento Privado

## 1. Archivos incluidos en este paquete

- `Estadio_IQ_Actualizado.html`: aplicación principal con sincronización multideporte, panel global de 5 deportes, playoffs, suspensión/reprogramación, registro de auditoría, respaldo JSON unificado, traducción ES/EN y PWA.
- `firebase-config.example.js`: plantilla de configuración (renómbrala a `firebase-config.js` con los datos de tu proyecto).
- `firestore.rules`: reglas de seguridad para Firestore (incluye `multisport` y `audit_log`).
- `storage.rules`: reglas de seguridad privadas para actas de nacimiento.
- `manifest.webmanifest`, `sw.js` e iconos PNG: instalación como app y uso sin señal.

## 2. Cómo unificar todos los deportes con Firebase

1. Crea un proyecto en **Firebase Console**.
2. Activa **Authentication** (Google y/o Correo y contraseña) y **Cloud Firestore**.
3. Copia `firebase-config.example.js` como `firebase-config.js` junto a `Estadio_IQ_Actualizado.html` y pega tus claves de Firebase Web.
4. Sube las reglas de `firestore.rules` en **Firestore Database -> Reglas** (o con `firebase deploy --only firestore:rules`).
5. Asigna el rol de superadministrador con **Custom Claims** (`{ role: "admin" }`) desde una Cloud Function o script con Firebase Admin SDK (no dejes el correo fijo como única validación en el cliente).
6. Sube todos los archivos del paquete juntos a un hosting HTTPS (Firebase Hosting, Netlify, Cloudflare Pages o Vercel). El *Service Worker* solo se activa sobre `https://` o `localhost`.

### Estructura unificada en Firestore

- `users/{email}`: perfiles y roles (`admin`, `mana`, `anot`, `narr`), más `msSport` y `msTeamId`.
- `teams/{teamId}`, `tn/{tnId}`, `games/{gameId}`: datos de béisbol y softbol (sin imágenes Base64 de actas).
- `multisport/volleyball`, `multisport/soccer`, `multisport/basketball`, `multisport/coaches`: sincronización en tiempo real para los otros 3 deportes.
- `audit_log/{id}`: historial de acciones (solo lectura para el administrador).

## 3. Almacenamiento privado para actas de nacimiento de menores

En la app actualizada, las actas ya **no** se guardan como imágenes Base64 dentro de `localStorage` ni dentro de los documentos públicos de Firestore; solo se guarda la referencia (`actaMeta`).

### Opciones recomendadas

1. **Firebase Storage (la más simple si ya usas Firebase):**
   - Activa Storage, aplica `storage.rules` y guarda cada acta en `/private/actas/{deporte}/{equipoId}/{jugadorId}.jpg`.
   - Solo el superadministrador y el delegado autorizado de ese equipo pueden leer o subir archivos.
2. **Cloudflare R2 (muy económica, sin costo por descargas):**
   - Bucket privado (sin acceso público).
   - Un pequeño Worker o endpoint en tu servidor valida la sesión de Firebase y entrega una URL firmada temporal (ej. válida 5 minutos).
3. **Backblaze B2 o Amazon S3 (bucket privado):**
   - Recomendado cuando manejes cientos de ligas o quieras control total de retención y respaldos.

### Buenas prácticas

- Comprime cada imagen a máx. 1200 px antes de subirla y acepta solo `image/*` o `application/pdf` (< 5 MB).
- Nunca compartas URLs permanentes de actas; usa URLs firmadas que expiren en pocos minutos.
- Elimina automáticamente las actas al cerrar una temporada si ya no se necesitan.
