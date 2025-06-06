✅ 1. Problema desde la mirada del desarrollo de software
Muchos usuarios que intentan aprender un nuevo idioma abandonan el proceso debido a la falta de motivación y constancia.
Los métodos tradicionales no fomentan la continuidad ni generan recompensas inmediatas, lo que disminuye el compromiso.

✅ 2. Objetivos y Restricciones de Negocio
🎯 Objetivo General
Desarrollar una app gamificada para el aprendizaje de idiomas que fomente la constancia a través de retos rápidos, niveles y recompensas.

🎯 Objetivos Específicos
Crear juegos tipo quiz que permitan practicar vocabulario y gramática.

Diseñar un sistema de niveles que recompense el progreso del usuario.

Garantizar una experiencia fluida en móviles.

🚫 Restricciones de Negocio
Tiempo de desarrollo limitado al semestre.

La app debe funcionar sin conexión a internet (usando LocalStorage).

No se usará backend inicialmente.

✅ 3. Restricción de Tecnología
Lenguaje: JavaScript

Framework/Librerías: Next.js (React), LocalStorage

Opcional: React Native para una futura versión móvil

✅ 4. Historias de Usuario con Criterios de Aceptación
HU1: Quiz rápido de vocabulario
Como usuario quiero jugar quizzes rápidos para practicar vocabulario, para mantenerme motivado diariamente.

✅ Criterio: El quiz debe tener mínimo 5 preguntas.

✅ Criterio: Mostrar retroalimentación inmediata (correcto/incorrecto).

HU2: Recompensas por completar quizzes
Como usuario quiero ganar recompensas por completar quizzes, para sentir progreso.

✅ Criterio: Al completar un quiz, se actualiza la puntuación y se desbloquea una recompensa visual.

HU3: Ver nivel actual
Como usuario quiero ver mi nivel actual, para saber cuánto he avanzado.

✅ Criterio: El sistema debe mostrar el nivel basado en puntos acumulados.

✅ 5. Atributos de Calidad (ASRs)
⏱ Tiempo de respuesta: Todas las interacciones deben responder en menos de 1 segundo.

📱 Usabilidad móvil: Interfaz optimizada para pantallas pequeñas y uso táctil intuitivo.

✅ 6. Arquitectura de Software (Frontend sin Backend)
Framework: Next.js (modo SPA o PWA)

Componentes principales:

<QuizGame />: Lógica del juego tipo quiz

<RewardSystem />: Sistema de niveles y recompensas

<UserProgress />: Mostrar progreso del usuario

Routing: /quiz, /progreso, /recompensas

Estado y datos: Guardado en LocalStorage

Diseño UI: Enfoque mobile-first con CSS Modules o Tailwind CSS

✅ 7. MVP Funcional (Prototipo Inicial)
Se entregará un prototipo con las siguientes funcionalidades básicas:

Un quiz de ejemplo (mínimo 5 preguntas)

Sistema de puntos acumulados

Recompensa visual simple tras finalizar el quiz

Guardado de progreso en LocalStorage

✅ 8. Tecnologías, Herramientas y Conceptos Aplicados
Lenguaje: JavaScript (ES6+)

Framework: Next.js

Almacenamiento: LocalStorage

UI/UX: Mobile-first design

Conceptos clave:

Componentes reutilizables

Ruteo con Next.js

Hooks: useState, useEffect

Separación de lógica y presentación
