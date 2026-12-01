# Diana · marcador automático de dardos

App Android (Capacitor) que puntúa los dardos con la cámara del móvil. Tiene los modos X01 (301, 501 y 701, con cierre a doble opcional), Cricket y Reloj.

## Cómo conseguir el APK sin instalar nada (GitHub)

1. Crea un repositorio nuevo en GitHub, por ejemplo `diana-dardos`. Puede ser privado.
2. Sube **todo el contenido de esta carpeta**, incluida la carpeta oculta `.github`. La forma más fácil es con la terminal:
   ```bash
   cd diana-app
   git init -b main
   git add .
   git commit -m "Diana v1"
   git remote add origin https://github.com/TU_USUARIO/diana-dardos.git
   git push -u origin main
   ```
3. En GitHub, abre la pestaña **Actions**. La compilación «Compilar APK y publicar web» tarda unos 5 minutos.
4. Cuando termine, el APK está en **Releases → «Diana · última compilación» → Diana.apk**.
   Desde el S26 Ultra puedes usar directamente este enlace:
   `https://github.com/TU_USUARIO/diana-dardos/releases/download/ultima/Diana.apk`
   - Si el repositorio es privado, tienes que haber iniciado sesión en GitHub en el navegador del móvil.
5. Instálalo. Android pedirá permitir «instalar apps desconocidas» desde Chrome o Mis archivos. La primera vez que abras la cámara, acepta el permiso.

Cada vez que hagas `git push` se compila un APK nuevo. Está firmado siempre con la misma clave (`android/app/diana.keystore`), así que se instala encima del anterior sin desinstalar y conservas la calibración.

### Versión web (opcional)
El mismo workflow publica la app en GitHub Pages. Para activarlo, ve a **Settings → Pages → Source: GitHub Actions** y vuelve a lanzar el workflow. Desde Chrome en el móvil puedes usar «Añadir a pantalla de inicio». La cámara funciona igual, porque la web va por https.

## Compilar en tu PC (alternativa)
Necesitas Node 24, JDK 21 y Android Studio con el SDK 37.
```bash
npm ci
npx cap sync android
npx cap open android      # y en Android Studio: Run ▶ con el móvil conectado por USB
# o por terminal:
cd android && ./gradlew assembleDebug   # → android/app/build/outputs/apk/debug/app-debug.apk
```

## Montaje recomendado con el S26 Ultra
- **Posición:** móvil en trípode a 0,8–1,2 m, a un lado de la diana o ligeramente por debajo. Ángulo de 30–45° respecto al frente, para que los dardos no se tapen entre sí. Tiene que verse la diana entera y nada más.
- **Lente:** en Ajustes → Lente prueba la principal. Si estás muy cerca, la gran angular. Usa el zoom para que la diana ocupe la mayor parte de la imagen. Ajusta el zoom **antes** de calibrar.
- **Resolución:** 1080p va bien. Con 4K y análisis «Máxima precisión» se ven mejor las puntas finas, a cambio de más batería y calor.
- **Luz:** uniforme, sin sombras duras sobre la diana. Un aro de luz LED es ideal.
- **Calibración:** toca el borde exterior del doble 20, 6, 3 y 11. Luego afina arrastrando con la lupa hasta que la rejilla coincida con los alambres. Al pulsar «Listo» la app bloquea el enfoque, la exposición y el balance de blancos. Así los cambios automáticos de luz de la cámara no se confunden con dardos.
- **Ajustes de detección:** activa «Mostrar máscara de detección» para ver en rojo lo que detecta.
  - Si no detecta algunos dardos, baja la sensibilidad.
  - Si detecta dardos que no existen, súbela.
  - Si la punta sale en el extremo equivocado, elige cómo localizarla según dónde esté la cámara.

## Grabar la partida
El botón **● Grabar** de la imagen graba un vídeo. En Ajustes eliges qué se graba:
- **Partida con rejilla y marcador:** el vídeo para ver o compartir.
- **Cámara limpia a resolución completa:** sirve para volver a analizarlo después con la fuente «Vídeo grabado», por ejemplo para ajustar la sensibilidad.

En la APK los vídeos se guardan en **Mis archivos → Documentos → Diana**.

## Estructura
- `www/index.html`: toda la app (interfaz, juegos, calibración, detección y grabación).
- `android/`: proyecto nativo de Capacitor, con los permisos de cámara y los iconos.
- `.github/workflows/build.yml`: compila el APK y publica la web.
