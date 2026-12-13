# Android sin Gradle (Java puro)

Ruta usada en Biblioteca Lucas: una sola Activity, cero dependencias.

```text
aapt2 compile -> aapt2 link (manifest + assets) -> javac -source 8 -target 8
-> d8 --min-api 26 -> meter classes.dex -> zipalign -> apksigner sign/verify
```

- Java 8 evita invokedynamic/lambdas problematicas en dex viejos; `d8 --min-api` explicito.
- Icono en 5 densidades (mdpi a xxxhdpi).
- Solo permisos necesarios (Biblioteca: solo INTERNET).
- Firma v2+v3; misma clave para actualizar encima; clave nunca en el script.
- Ojo con adaptadores: `simple_list_item_2` exige `fieldId` (`android.R.id.text1`).
