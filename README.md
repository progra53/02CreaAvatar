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
