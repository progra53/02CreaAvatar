## $\color{#0969DA}{\textsf{\textbf{Audiencia: Todo público (seguidores del canal y autodidactas)}}}$ $\color{#0969DA}{\textsf{\textbf{ e instructores programadores que busquen material didáctico de apoyo.}}}$
# Licencia Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)

Copyright (c) 2026 CreaAvatar

Este repositorio (incluyendo guías PDF, archivos editables de LibreOffice, modelos y avatares) se distribuye bajo la licencia Creative Commons Atribución-CompartirIgual 4.0 Internacional.

Usted es libre de:
- **Compartir:** copiar y redistribuir el material en cualquier medio o formato.
- **Adaptar:** remezclar, transformar y construir a partir del material para cualquier propósito.

Bajo los siguientes términos:
- **Atribución:** Debe dar crédito de manera adecuada al proyecto CreaAvatar, brindar un enlace a la licencia e indicar si se han realizado cambios.
- **CompartirIgual:** Si remezcla, transforma o crea a partir del material, debe distribuir su contribución bajo la misma licencia del original.

Texto legal completo: https://creativecommons.org
---

##  Crea Avatar:  Mixamo -> Riggle -> Shapeweld -> XR Animator
## Flujo Análisis paso a paso de tu flujo
1. **(a) Descargar el modelo de Mixamo en T-Pose**
   - **Configuración de descarga:** En Mixamo, descarga el personaje sin animación (o en T-Pose) eligiendo el formato FBX Binary (.fbx) y la opción With Skin.
   - **Nota técnica:** Los personajes de Mixamo tienen el cuerpo articulado (rigged), pero carecen de blendshapes faciales (formas para hablar o parpadear), problema que resuelve el siguiente paso.
     
2. **(b) Generar el VRM en Riggle**
   - ***Qué hace:** Al subir el .fbx de Mixamo a Riggle, la herramienta genera automáticamente las expresiones faciales básicas de VRM (vocales para sincronización labial, parpadeo y emociones) tras pedirte marcar dónde están los ojos y la boca.
   - **Resultado:** Riggle exporta únicamente en formato VRM 1.0 (su primer modelo es gratuito).

3. **(c) Convertir a VRM 0.x con Shapeweld**
   -  **Qué conserva:** El conversor de Shapeweld mantiene intacta la geometría, las texturas, el esqueleto y los blendshapes de expresiones generados por Riggle, además de rotar el modelo para que mire hacia el frente según el estándar 0.x.
   -  **Qué se pierde:** Se aplanan los ajustes avanzados de físicas (spring bones por hueso) y se omiten reglas de bloqueo entre expresiones (por ejemplo, que una sonrisa bloquee el parpadeo), lo cual es normal al bajar de versión.

4. **(d) Usar en XR Animator**
   - **Compatibilidad de versiones:** XR Animator soporta tanto VRM 0.x como VRM 1.0.
   - **Recomendación práctica:** Prueba primero cargar el archivo VRM 1.0 directo de Riggle en XR Animator. Si notas algún error en las articulaciones o expresiones, utiliza entonces el archivo convertido a VRM 0.x de Shapeweld (que suele tener mayor estabilidad en programas de seguimiento facial).

## Mixamo
Mixamo es una plataforma web gratuita de *Adobe* que automatiza la creación de esqueletos (rigging) y la animación de personajes en 3D. Está diseñada para que desarrolladores, creadores de contenido y artistas puedan animar modelos rápidamente desde el navegador sin tener que construir huesos ni animar fotograma por fotograma desde cero.

**Funciones principales**
   - **Biblioteca de personajes listos para usar.** Ofrece decenas de modelos 3D gratuitos (humanoides, estilizados, de fantasía o ciencia ficción) que ya vienen estructurados y listos para descargar.
   - **Auto-Rigging (Esqueleto automático).** Permite subir tus propios modelos 3D estáticos (en formatos .fbx, .obj o .zip). Solo tienes que marcar dónde están la barbilla, muñecas, codos, rodillas e ingle, y su algoritmo genera un esqueleto humanoide completo con pesos asignados en segundos.
   - **Catálogo de animaciones de captura de movimiento (Mocap).** Cuenta con miles de movimientos grabados por actores reales (caminar, saltar, bailar, pelear, gestos cotidianos) que se adaptan automáticamente a cualquier personaje de la plataforma.
   - **Ajustes y exportación estándar.** Permite modificar parámetros de cada animación —como la velocidad (Overdrive) o la separación de los brazos (Character Arm Space)— antes de descargar el archivo en formatos como .fbx o .dae para usarlo en Blender, Unity, Unreal Engine o conversores a VRM.

**Lo que debes saber antes de usarlo**
   - **Costo y acceso.** Es completamente gratis; solo necesitas iniciar sesión con una cuenta gratuita de Adobe (Adobe ID), sin requerir suscripción de pago a Creative Cloud.
   - **Limitación facial.** Mixamo articula únicamente el cuerpo y los dedos de las manos. Sus personajes y su sistema de auto-rigging no incluyen huesos faciales ni expresiones (blendshapes) para hablar o parpadear, por lo que para usarlos como avatares de streaming (como en XR Animator) es necesario añadirles las expresiones en otra herramienta.

## Riggle
Riggle es una plataforma web automatizada diseñada para convertir modelos 3D estándar (como personajes de Mixamo) en avatares VRM funcionales con expresiones faciales, sin necesidad de usar programas complejos como Blender o Unity Riggle.

**Funciones principales**
   - **Generación automática de expresiones (Blendshapes)**. Si subes un modelo 3D que solo tiene esqueleto corporal pero no mueve la cara (como ocurre al exportar desde Mixamo), Riggle crea automáticamente las deformaciones faciales necesarias para sincronizar los labios al hablar (vocales A, E, I, O, U), parpadear y mostrar emociones básicas.
   - **Configuración guiada sin código.** Solo te pide colocar marcadores visuales sobre los ojos y la boca de tu personaje en el navegador para calcular cómo debe deformarse la malla del rostro.
   - **Conversión directa a VRM 1.0.** Empaqueta la geometría, las texturas, el esqueleto y las expresiones nuevas en un archivo vrm listo para usarse en aplicaciones de VTubing, metaversos o seguimiento por cámara.

**Lo que debes saber antes de usarlo**
   - **Modelo de precios (Freemium).** Permite generar y descargar tu primer modelo de forma gratuita, mientras que los avatares adicionales requieren créditos o un plan de pago.
   - **1 descarga gratuita al mes.** Cada cuenta gratuita recibe 10 tokens al mes y descargar un archivo .vrm terminado cuesta exactamente 10 tokens. Los tokens mensuales no se acumulan si no los usas.
   - **Pruebas y reintentos ilimitados.** Subir modelos, colocar los marcadores faciales, generar los videos de vista previa con las expresiones y volver a intentarlo si algo salió mal es **completamente gratis.** Solo gastas tus 10 tokens en el momento en que decides descargar el archivo final.
   - **Re-descargas sin costo.** Si ya descargaste un modelo usando tus tokens del mes, puedes volver a descargarlo más adelante las veces que quieras sin gastar tokens adicionales.
   - **Generación desde imagen (solo de pago).** Si en lugar de subir un modelo 3D (como el .fbx de Mixamo) subes una imagen PNG/JPG para que Riggle cree el cuerpo 3D desde cero, el proceso cuesta **15 tokens**, por lo que no alcanza con la cuota gratuita mensual.
   - **Formato de salida.** Exporta únicamente en la especificación VRM 1.0. Si el programa donde vas a usar el avatar solo admite la versión anterior (VRM 0.x), necesitarás pasar el archivo resultante por un conversor externo como Shapeweld.

