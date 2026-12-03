# Tesis · Captura lista de espera DME (UMAE HE1 CMN del Bajío)

App de una sola página para capturar los datos de la tesis "Mortalidad en lista de espera de trasplante renal de donador fallecido". Solo contiene código: **ningún dato de pacientes** se guarda en este repositorio. Los datos viven en Firestore (proyecto de Firebase propio) y solo con folio, sin nombre, NSS ni CURP.

- `index.html`: la app (Firebase Auth con Google + Firestore con caché sin conexión).
- `firestore.rules`: reglas de seguridad del proyecto.
