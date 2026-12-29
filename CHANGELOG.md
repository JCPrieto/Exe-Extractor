# Changelog

## 3.0.5 - 2026-12-29

- Changed: `jackson-databind` actualizado de `2.23.0` a `2.23.1`.
- Changed: `maven-surefire-plugin` actualizado de `3.6.1` a `3.7.0` para la ejecución de pruebas.
- Java 25 con HotSpot sigue siendo el entorno requerido.

## 3.0.4 - 2026-12-02

- Changed: `commons-lang3` actualizado de `3.21.0` a `3.22.0`.
- Changed: `jackson-databind` actualizado de `2.22.4` a `2.23.0`.
- Changed: `maven-surefire-plugin` actualizado de `3.6.0` a `3.6.1` y `jacoco-maven-plugin` de `0.8.15` a `0.8.16`.
- Java 25 con HotSpot sigue siendo el entorno requerido.

## 3.0.3 - 2026-10-26

- Changed: `commons-lang3` actualizado de `3.20.0` a `3.21.0`.
- Changed: `jackson-databind` actualizado de `2.22.3` a `2.22.4`, incluyendo correcciones de seguridad y estabilidad.
- Java 25 con HotSpot sigue siendo el entorno requerido; no se modifica el comportamiento de la aplicacion.

## 3.0.2 - 2026-09-28

- Changed: `jackson-databind` actualizado de `2.22.2` a `2.22.3`.
- Changed: `maven-compiler-plugin` actualizado de `3.15.0` a `3.16.0` y `maven-surefire-plugin` de `3.5.6` a `3.6.0`.
- Changed: el CI de los pull requests ejecuta `mvn -B verify` para validar tambien el empaquetado y generar cobertura.
- Java 25 con HotSpot sigue siendo el entorno requerido; no se modifica el comportamiento de la aplicacion.

## 3.0.1 - 2026-08-23

- Changed: `jackson-databind` actualizado de `2.22.1` a `2.22.2`.
- Changed: los puntos de entrada adoptan el metodo `main()` sin argumentos de Java 25 y los listeners Swing usan `_`
  para los parametros no utilizados, sin cambiar el comportamiento de la aplicacion.
- Changed: la resolucion de mensajes de error del logger pasa a ser diferida y solo se ejecuta cuando el nivel
  `SEVERE` esta habilitado, manteniendo la excepcion original en el registro.
- Added: test unitario de `Logger.error` para comprobar el nivel, el mensaje traducido y la excepcion registrada.

## 3.0.0 - 2026-08-16

- Breaking: Java 25 con HotSpot pasa a ser el entorno minimo requerido para compilar y ejecutar la aplicacion; los
  binarios generados ya no son compatibles con Java 21.
- Changed: los tests de CI, el analisis de SonarQube y la generacion de artefactos de release pasan a Eclipse Temurin
  25.
- Changed: los lanzadores habilitan los encabezados compactos de objetos de Java 25 para reducir la huella de memoria y
  la presion del recolector de basura.
- Changed: refactorizada la finalizacion de la extraccion y aisladas las integraciones con `Desktop`, `Taskbar` e iconos
  para mantener las operaciones de Swing en el EDT y permitir pruebas deterministas en modo headless.
- Added: ampliada la cobertura de `Inicio` para los resultados de la extraccion, la validacion previa, la apertura de
  enlaces y la configuracion de iconos de ventana y barra de tareas.
- Changed: `junit-jupiter` actualizado de `6.1.2` a `6.1.3`.

## 2.4.3 - 2026-07-27

- Changed: refactorizada la seleccion de archivos y directorios en `Inicio` para separar la aplicacion de la seleccion
  del dialogo y facilitar su validacion unitaria, sin cambiar el comportamiento de la interfaz.
- Changed: separada la gestion de respuestas del servicio de actualizaciones y el arranque de su tarea en segundo plano
  para poder probar estados HTTP, versiones y assets de descarga de forma determinista.
- Added: ampliada la cobertura unitaria de `Inicio` para selecciones aceptadas y canceladas, respuestas de actualizacion
  descartadas y validas, arranque de la comprobacion e icono escalado.
- Changed: reorganizado `ConstantesTest` por grupos funcionales para reducir el numero de aserciones por test indicado
  por SonarQube.
- Changed: `maven-jar-plugin` actualizado de `3.5.0` a `3.5.1`.

## 2.4.2 - 2026-07-23

- Fixed: la fecha del archivo de log se calcula explicitamente en UTC para evitar resultados dependientes de la zona
  horaria predeterminada del sistema.
- Changed: `jackson-databind` actualizado de `2.22.0` a `2.22.1` y `junit-jupiter` de `6.1.1` a `6.1.2`.
- Changed: eliminado el constructor explicito vacio de `ExeFilter`; Java conserva el mismo constructor publico
  predeterminado y no cambia el comportamiento del filtro.
- Added: ampliada la cobertura unitaria de `Inicio` para recursos graficos y URLs de actualizacion, con AWT configurado
  en modo headless antes de ejecutar los tests.
- Changed: simplificadas las lambdas de validacion de excepciones en `InicioTest` para que cada una contenga una sola
  invocacion susceptible de lanzar la excepcion esperada.

## 2.4.1 - 2026-07-05

- Fixed: eliminada la configuracion reflectiva de `sun.awt.X11.XToolkit` para evitar accesos a campos privados
  marcados por SonarQube y reducir la dependencia de APIs internas de AWT.
- Changed: el lanzador Unix ya no requiere `--add-opens java.desktop/sun.awt.X11=ALL-UNNAMED`; mantiene la identidad
  de escritorio mediante propiedades de aplicacion y `StartupWMClass`.
- Changed: `junit-jupiter` actualizado de `6.1.0` a `6.1.1`.
- Added: ampliada la cobertura unitaria de `Inicio`, incluyendo validacion de rutas, assets de actualizacion,
  recursos inexistentes, descarga sin URL y deteccion de archivos generados.

## 2.4.0 - 2026-06-17

- Added: icono propio de la aplicacion en PNG/SVG y uso del icono en la ventana principal y el dialogo `Acerca de`.
- Added: nuevo dialogo `Acerca de` con informacion de autor, enlaces, componentes usados y licencia GPLv3.
- Added: integracion de escritorio Linux mediante `ExeExtractor.desktop`, `StartupWMClass=ExeExtractor`, icono externo
  `app-icon.png` y lanzador Unix actualizado para mejorar el nombre/icono en docks compatibles.
- Added: clase de entrada `es.jklabs.ExeExtractor` para configurar la identidad de escritorio antes de inicializar
  Swing.
- Added: mas cobertura unitaria para `Inicio`, incluyendo extraccion de assets de release, validacion de rutas,
  deteccion de archivos generados y comparacion de versiones.
- Changed: `jackson-databind` actualizado de `2.21.4` a `2.22.0` y `jacoco-maven-plugin` de `0.8.14` a `0.8.15`.
- Changed: workflow de release ajustado para fijar `softprops/action-gh-release` a un commit SHA completo.
- Changed: el `Main-Class` del jar pasa de `es.jklabs.Inicio` a `es.jklabs.ExeExtractor`.
- Fixed: corregido el nombre visible de la aplicacion de `Exe Extactor` a `Exe Extractor`.

## 2.3.4 - 2026-06-01

- Changed: `junit-jupiter` actualizado de `6.0.3` a `6.1.0`, `jackson-databind` de `2.21.3` a `2.21.4`
  y `maven-surefire-plugin` de `3.5.5` a `3.5.6`.
- Changed: release workflow endurecido para no hacer checkout ni ejecutar codigo en el job con permisos de publicacion;
  los artefactos se generan en el CI trusted de `master` y el release solo los descarga y publica.
- Changed: refactorizada la seleccion de asset ZIP de actualizacion en `Inicio` sin cambiar el comportamiento esperado.
- Changed: documentacion del constructor de `ExeFilter` actualizada para reflejar el soporte de `.exe` y `.msi`.
- Added: tests unitarios para `Mensajes` que cubren claves nulas, vacias, existentes y fallback de claves inexistentes.
- Fixed: `Mensajes` ahora es una clase de utilidad no instanciable.

## 2.3.3 - 2026-05-10

- Changed: `jackson-databind` actualizado de `2.21.2` a `2.21.3`.
- Changed: release workflow limitado a `master` y protegido contra ejecucion de codigo procedente de forks.
- Fixed: orden de modificadores de `Continuar.latch` ajustado para cumplir las reglas de analisis estatico.
- Added: tests unitarios para `Logger` que cubren la limpieza de logs vacios y la inicializacion idempotente.

## 2.3.2 - 2026-04-05

- Fixed: `Continuar` marca su `CountDownLatch` como `transient` para evitar problemas de serialización del diálogo.
- Changed: simplificada la lógica de `extractAssetUrl` en `Inicio.java`, manteniendo la prioridad por asset nombrado y
  el fallback a ZIP.
- Changed: `jacoco-maven-plugin` actualizado de `0.8.13` a `0.8.14`.
- Added: tests unitarios para `ExeFilter` que cubren directorios, extensiones válidas y nombres no válidos.

## 2.3.1 - 2026-03-24

- Changed: build now generates JaCoCo coverage reports during `mvn verify` and exposes the XML report path for SonarQube
  analysis.
- Changed: `jackson-databind` updated from `2.21.1` to `2.21.2`.
- Changed: simplified generated-file detection logic in `Inicio.java` without changing the expected behavior.

## 2.3.0 - 2026-03-02

- Added: installer picker now accepts `.msi` files in addition to `.exe` files.
- Added: UI labels/messages moved to `app.properties` for easier maintenance and localization readiness.
- Added: centralized error message keys in `i18n/errores.properties`.
- Added: unit tests for `Constantes` to validate configuration loading and utility-class constructor visibility.
- Changed: GitHub Actions permissions narrowed to job-level (`contents: read`) in CI workflow.
- Changed: release workflow checkout hardened to trusted `refs/heads/master` to prevent executing untrusted fork code.
- Fixed: logging/message key usage normalized for update-check, update-download, JSON parse and look-and-feel errors.

## 2.2.1 - 2026-02-25

- Fixed: update-check JSON parsing migrated from regex to Jackson (`ObjectMapper`) for better reliability with GitHub
  API payloads.
- Fixed: update-check HTTP client now uses explicit connect/request timeouts to avoid blocking calls.
- Fixed: safer browser launch checks (`Desktop` support and `BROWSE` capability) before opening release URLs.
- Changed: GitHub Actions CI consolidated with Java 21, SonarQube analysis on `master`, and automatic version tag
  creation when `pom.xml` version changes after successful tests.
- Changed: GitHub release workflow now publishes on pushed tags (`v*`) and supports manual dispatch with explicit
  `tag_name`.
- Changed: dependencies updated (`junit-jupiter` `6.0.3`, `maven-surefire-plugin` `3.5.5`) and Sonar organization
  property added in Maven config.

## 2.2.0 - 2026-02-09

- Added: detection of generated output file based on placeholder, new files, and fallback to newest file.
- Added: configurable output ZIP name through `app.output.zip.name`.
- Added: collision-safe output naming (`Exe.zip`, `Exe-1.zip`, `Exe-2.zip`, ...).
- Added: unit tests for output name normalization, collision handling, and generated file detection.
- Fixed: `InterruptedException` handling in update check by restoring thread interruption state.
- Changed: Maven Compiler Plugin upgraded to `3.15.0`.
- Docs: SonarCloud quality gate badge added to `README.md`.

## 2.1.1

- Validaciones de rutas y ejecucion mediante `ProcessBuilder` con errores controlados.

## 2.1.0

- Comprobacion de nuevas versiones desde GitHub y enlace de descarga en el menu.
- Version y metadatos movidos a `app.properties` con filtrado de recursos Maven.
- Ajustes de empaquetado (nombre final del jar/zip) y scripts de lanzamiento.
- Pruebas unitarias basicas para la logica de versiones.
- Workflow de release en GitHub Actions.

## 2.0.2

- Actualización de seguridad.
- Actualización a Java 21.

## 2.0.1

- Actualización de seguridad.

## 2.0.0

- Migracion a Java 11.
- Integracion con Maven.
- Look & Feel del sistema operativo en el que corrá.
- Refactorización sencilla del código.
