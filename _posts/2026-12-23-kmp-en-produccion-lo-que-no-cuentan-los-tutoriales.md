---
layout: post
title: "KMP en producción: lo que no cuentan los tutoriales (sobre todo si eres de iOS)"
date: 2026-12-23
---

En septiembre escribí que, en 2026, sí utilizaría Kotlin Multiplatform en una aplicación iOS real. Ahora que tenemos la primera aplicación de un cliente a punto de salir a producción migrada a KMP, toca contar la parte que los tutoriales se saltan.

No voy a decir que KMP no merezca la pena. Mi conclusión sigue siendo la misma. Pero hay un problema que no esperaba que pesara tanto, y que condiciona cómo conviene diseñar la capa compartida.

<!--more-->

## El contexto

Somos un equipo de tres personas y la aplicación es una app móvil de cara al ciudadano, con muchas pantallas y flujos (consultas, trámites, pagos, citas, documentos...). Partíamos de una app Xamarin y la hemos migrado a una arquitectura con una capa compartida en Kotlin Multiplatform, con la interfaz de usuario nativa en cada plataforma (SwiftUI en iOS).

La capa compartida no es solo la lógica de negocio. Compartimos las tres capas de la arquitectura:

- **Datos:** clientes de red con Ktor, repositorios, mapeadores y persistencia local con Room.
- **Dominio:** modelos, casos de uso y servicios.
- **Presentación:** los ViewModels, con su estado y sus acciones.

Lo único que queda fuera es lo que de verdad es de cada plataforma: las vistas, la navegación y la integración con el sistema. Además, buena parte de la infraestructura (localizador de servicios, logging, mensajería, base de los ViewModels) son librerías propias, también multiplataforma.

Es decir, hemos compartido más de lo que suele recomendarse al empezar. Eso tiene ventajas claras, pero también explica por qué el problema de la depuración me ha dolido tanto: **el código más difícil de seguir, el de los ViewModels, es justo el que vive en Kotlin.**

## Lo que sí funcionó

Antes de hablar de lo que duele, conviene ser justo con lo que ha mejorado. En nuestro caso, la comparación es con la versión anterior en Xamarin, y hay dos cosas que se notan.

**Velocidad de arranque.** La app arranca más rápido. Es lo primero que se percibe al abrirla, y es una mejora que el usuario sí nota, a diferencia de otras que solo ve el equipo. No tengo una medida del tiempo de arranque, así que lo cuento como lo que es: una impresión, aunque clara.

**Tamaño de la app.** En iOS, la versión anterior en Xamarin que hay ahora mismo en App Store ocupa unos 100 MB de descarga. La nueva versión en KMP, en TestFlight, ocupa unos 51 MB. Es aproximadamente la mitad.

Tiene sentido: con Xamarin la app lleva su propio runtime y las librerías base de .NET, mientras que Kotlin/Native compila directamente a código nativo. No toda la diferencia tiene por qué ser mérito de KMP, porque durante la migración también se han tocado otras cosas, pero el orden de magnitud es difícil de ignorar. Solo he podido comparar iOS: no tengo el dato equivalente de Android.

**La interfaz declarativa en las dos plataformas.** Veníamos de Xamarin nativo, con la capa de vistas ya separada de la lógica, así que la arquitectura de fondo no era una sorpresa. Lo que cambió fue cómo se construyen las pantallas: pasamos a SwiftUI en iOS y a Jetpack Compose en Android. En las dos, la vista se describe como una función del estado, y ese estado lo expone el ViewModel compartido. Que las dos plataformas compartan ese modelo mental ha hecho que sea más fácil que el equipo se mueva entre ellas.

Hay que ser honestos: la adopción de SwiftUI y Compose no es mérito de KMP, sino de haber dejado Xamarin. Pero la capa compartida es lo que permitió dar ese paso sin tener que reescribir también la lógica.

## Lo que más me dolió: no poder depurar los ViewModels en Xcode

Este es el punto que más me ha costado.

Cuando el ViewModel vive en Swift, el flujo de trabajo es el de siempre: pones un breakpoint, ejecutas, inspeccionas el estado, avanzas paso a paso. Cuando el ViewModel vive en la capa compartida, el código está en Kotlin, y Xcode no sabe qué hacer con él.

En la práctica, desde Xcode:

- No puedes poner breakpoints en el código Kotlin.
- No puedes avanzar paso a paso (*step into*) desde Swift hacia la capa compartida.
- Las variables y el estado interno del ViewModel no se inspeccionan como lo haría con una clase Swift.

Donde más lo eché de menos fue durante la propia migración. Al pasar la lógica de un lenguaje a otro es inevitable cometer errores: una condición que no se traduce igual, un estado que se actualiza en un momento distinto, una transición que se olvida. Y cuando algo falla en un ViewModel, lo que necesitas es ver **cómo cambia su estado paso a paso**: qué valor tenía antes, qué acción lo modificó y qué valor tiene después.

Con el ViewModel en Swift, eso es poner un breakpoint y mirar. Con el ViewModel en Kotlin, desde Xcode no podíamos.

Lo que hicimos fue tirar de logs. Ayudan, pero ralentizan mucho el trabajo:

- Tienes que anticipar qué merece un log antes de ejecutar, cuando justo no sabes dónde está el fallo.
- Cada pista nueva implica añadir un log, recompilar la capa compartida, volver a lanzar la app y reproducir el caso.
- Con un depurador, esa misma exploración es interactiva: miras lo que te interesa en cuanto lo necesitas.

No puedo darte una cifra de cuánto tiempo perdimos, y no quiero inventarla. Pero esa fricción se repitió una y otra vez, y es la que más pesó en el día a día.

### Alternativas que existen

Cuando migrábamos no las conocía, o al menos no las tenía en el radar. Después las he descubierto, y esto es lo que he visto.

**Depurar desde Android Studio.** Lo he probado y funciona bastante bien. En la última versión no hay que configurar nada: se ejecuta la app iOS eligiendo su propio *scheme* y se pueden poner breakpoints en el código Kotlin. Es lo que habría necesitado durante la migración. Lo he probado tanto en el simulador como en un dispositivo físico, y funciona en los dos. La primera ejecución tarda un poco.

**Plugin de Xcode (xcode-kotlin, de Touchlab).** Permite depurar Kotlin desde el propio Xcode. Lo instalé para probarlo, pero no lo he llegado a usar. Es una solución no oficial: Apple no da soporte a plugins de terceros en Xcode, así que depende de que se mantenga y puede romperse al actualizar Xcode. Para un equipo, prefiero algo que no dependa de eso.

**Tests unitarios en la capa compartida.** No sustituyen al depurador, pero reducen las veces que lo necesitas. Si el estado de un ViewModel se puede comprobar con un test, no hace falta recorrerlo paso a paso.

## Qué haría distinto: decidir qué merece vivir en Kotlin

Esta es la lección de diseño. Si depurar en Xcode es doloroso, hay que pensar bien qué se comparte:

- Lo que es lógica pura, determinista y fácil de testear: encaja muy bien en KMP.
- Lo que es estado de pantalla, con muchas interacciones y casos raros: es donde más echas de menos el depurador.

Y aun así, volvería a compartir los ViewModels sin dudarlo.

En iOS, cada ViewModel de Kotlin lo envolvemos en un *wrapper* de Swift que SwiftUI puede observar. Con eso, la vista sigue siendo la de siempre: se redibuja cuando cambia el estado, sin que la capa de presentación tenga que saber que el ViewModel está escrito en otro lenguaje. Gestionar el estado a través de ese wrapper nos da de sobra, y compensa el coste de depuración.

Lo importante es que el dolor que describo tiene solución, y el beneficio de compartir la lógica de presentación no. Escribirla una sola vez, con el mismo comportamiento en las dos plataformas, es justo lo que más valor aporta.

## Conclusión

En septiembre respondí que sí utilizaría Kotlin Multiplatform en una aplicación iOS real. Tras llevar una a producción, mi respuesta es la misma, y ahora con más fundamento: **sí, lo seguiría recomendando sin ninguna duda.**

Los beneficios que hemos visto son concretos: una app que arranca más rápido, un tamaño de descarga de aproximadamente la mitad en iOS y una lógica de presentación que se escribe una sola vez. Y el problema que más me dolió, no poder depurar los ViewModels desde Xcode, tiene hoy una salida razonable: depurar desde Android Studio, que funciona en simulador y en dispositivo físico sin configurar nada.

Si tuviera que dar un consejo a alguien de iOS que se plantea dar el paso, sería este:

- **Que no lo descarte por la depuración.** Es el mayor inconveniente, y hoy tiene solución.
- **Que lo conozca desde el primer día.** Nosotros lo descubrimos tarde, y nos habría ahorrado mucho tiempo durante la migración.
- **Que no confunda KMP con abandonar lo nativo.** La interfaz sigue siendo SwiftUI, con el mismo aspecto y comportamiento que cualquier otra app de iOS.

Si estás valorándolo, te recomiendo probarlo con una pantalla o un flujo pequeño antes de comprometer toda la app. Es la forma más barata de comprobar si encaja con tu equipo.
