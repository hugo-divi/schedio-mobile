<div align="center">

# Schedio

**Todo tu curso académico en una sola pantalla.**

App de productividad académica para estudiantes de 16 a 22 años. No enseña contenido: organiza el estudio, decide qué toca hoy y se encarga de que llegues al examen con el temario repartido.

[**Descargar en Google Play**](https://play.google.com/store/apps/details?id=com.schedio.mobile) · [**schedio.es**](https://schedio.es) · [**Instalar en iPhone**](https://schedio.es/iphone)

_En producción desde el 9 de septiembre de 2026 · Android, iOS (PWA) y web_

📄 [Read this README in English](README.md)

</div>

> Este repositorio es un **escaparate** del proyecto. El código fuente es privado.

---

## El problema

Un estudiante de Bachillerato lleva entre 8 y 11 asignaturas a la vez. Sabe qué exámenes tiene y sabe que no le da tiempo, pero no sabe **qué estudiar hoy**. Las apps de tareas le piden que planifique él, que es justo lo que no sabe hacer; los calendarios le enseñan el problema sin resolverlo.

Schedio invierte la carga: tú metes las asignaturas y las fechas de examen, y la app reparte el temario en sesiones concretas, día a día, recalculando cuando algo cambia.

## Cómo se ve

|                                            El plan, por día                                             |                                              El plan, por examen                                               |
| :-----------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------: |
| <img src="assets/plan-by-day.png" width="260" alt="Pantalla de Plan con las sesiones de hoy" />         |        <img src="assets/plan-by-exam.png" width="260" alt="Pantalla de Plan con el avance de cada examen" />   |
|                                         **La sesión de estudio**                                        |                                       **Materias, notas y objetivos**                                          |
| <img src="assets/study-session.png" width="260" alt="Temporizador de la sesión con sus objetivos" />    |          <img src="assets/profile.png" width="260" alt="Perfil con la media del curso y cada materia" />       |

## Qué hace

- **Plan de estudio automático.** Reparte cada examen en sesiones según la nota objetivo, la dificultad percibida, el tiempo que queda y los días libres. Se rehace solo cuando cambian los exámenes.
- **Sesiones de estudio con ritmo a elegir.** Pomodoro, _Schedio Study_ o continuo, con descansos ajustables.
- **Modo enfoque (Android).** Silencia el ruido del móvil durante la sesión.
- **Mochila.** Apuntes y archivos de cada asignatura.
- **Gamificación con reglas honestas.** Racha con días libres y comodines explícitos, rangos, XP e insignias, pensada para no castigar el descanso.
- **Widgets de Android.** Próximo examen, resumen del día y plan completo.
- **PAU.** Cuenta atrás y calculadora de la nota de acceso.
- **Avisos** de exámenes cercanos y resumen semanal.
- **Español e inglés.**

## Cómo está hecha

- **Un solo código para tres destinos:** app nativa en Android, PWA instalable en iPhone y web.
- **Expo y React Native**, con un módulo nativo propio para Android escrito en Kotlin.
- **Firebase** para cuentas, datos, archivos y funciones de servidor.
- **El plan de estudio es determinista.** No lo genera un modelo de lenguaje: un estudiante no puede permitirse que su plan cambie porque un modelo haya tenido un mal día, ni depender de la red para saber qué estudiar. Sus reglas se comprueban de forma automática.

## Privacidad

[Política de privacidad](https://schedio.es/privacidad) · [Términos de servicio](https://schedio.es/terminos) · La cuenta y todos sus datos se pueden borrar desde la propia app.

## Contacto

schedio.contacto@gmail.com

## Derechos

© 2026 Schedio. Todos los derechos reservados. Ver [LICENSE](LICENSE).
