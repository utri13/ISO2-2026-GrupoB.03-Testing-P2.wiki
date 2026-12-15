# Informe de testing · Problema 2 (Paso 3)

|---|---|
| **Problema 2:** | Asignación de becas universitarias |
| **Pareja 1 (Paso 3):** | Pareja 1 - Carlos y Ana |
| **Diseño de casos (Paso 2):** | Pareja 3 – Roberto y Alejandro · `Informe_Testing_Problema2.md` (versión del Paso 2 en el historial del repositorio / documento de diseño entregado) |
| **Código probado (Paso 1):** | Pareja 2 David y Lucas · rama `develop` |
| **Rama de las pruebas:** | `hotfix/Testing` |
| **Herramientas:** | JUnit 5.10.2 (`@Nested`, `@ParameterizedTest` con `@CsvSource` y `@MethodSource`), Maven Surefire 3.2.5, JaCoCo 0.8.12 |

## Cómo se ejecutan

```bash
mvn clean test
```

- Resultados de Surefire: `target/surefire-reports/`
- Informe de JaCoCo: `target/site/jacoco/index.html`

**Aviso para Windows:** el proyecto está en una ruta con `º` y acentos. En la primera ejecución (`mvn clean test`) JaCoCo no generó el informe (`Skipping JaCoCo execution due to missing execution data file`) porque la ruta del `jacoco.exec` quedó mal resuelta. Para generar la cobertura se usó:

```bash
mvn clean test "-Djacoco.destFile=C:/temp/jacoco.exec" "-Djacoco.dataFile=C:/temp/jacoco.exec"
```

## Organización de las pruebas

Cada técnica del Paso 2 está en una clase de test independiente. Cada caso lleva el identificador del documento de diseño en el `@DisplayName` o en el nombre del caso parametrizado que muestra JUnit. Los casos inválidos (`INV1`-`INV12`) se centralizan en `DatosPrueba#invalidos()` y se reutilizan desde los conjuntos que los necesitan (mismo dato de prueba del Paso 2).

| Paquete / unidad | Clase de prueba | Técnica / apartado del Paso 2 | Casos / IDs | Tests |
|---|---|---|---:|---:|
| `es.uclm.iso2.becas.dominio` (U2 `AsignadorBecas`) | `AsignadorBecasEachUseTest` | Each use (apartado 6) | `EU1`-`EU9`, `INV1`-`INV12`, `NUL` | 22 |
| `es.uclm.iso2.becas.dominio` (U2 `AsignadorBecas`) | `AsignadorBecasPairwiseTest` | Pairwise (apartado 7) | `PW1`-`PW63`, `INV1`-`INV12`, `NUL` | 76 |
| `es.uclm.iso2.becas.dominio` (U2 `AsignadorBecas` + U1 constructor) | `AsignadorBecasDecisionesTest` | Cobertura de decisiones (apartado 8) | `DC1`-`DC6`, `INV1`/`INV4`/`INV7`/`INV10`/`INV12` (S1-S5 a T), constructor válido (S1-S5 a F) | 12 |
| `es.uclm.iso2.becas.dominio` (U2 `AsignadorBecas` + U1 constructor) | `AsignadorBecasMCDCTest` | Cobertura MC/DC (apartado 9), clases `@Nested` `D0`-`D4` y `Constructor` | `D1` (3), `D2` (5), `D3` (4), `D4` (3), `D0` (1), constructor válido (1) + `INV1`-`INV12` (12) | 29 |
| `es.uclm.iso2.becas.dominio` (U1 `Estudiante`, `TipoBeca`) | `EstudianteTest` | Valores límite válidos del apartado 4 / comprobación de getters y enum (complementario) | Límites válidos (nota 0/10, renta 0, distancia 0, discapacidad 0/100, hermanos 0) + 5 valores de `TipoBeca` | 13 |
| `es.uclm.iso2.becas.ui` | `ConsolaTest` | Pruebas de interfaz de consola (complementario, no en Paso 2) | Lectura/escritura, reintentos, formato decimal, `leerSiNo`, fin de entrada | 15 |
| `es.uclm.iso2.becas.ui` | `MainTest` | Integración del flujo completo (complementario, no en Paso 2) | Flujo válido + dato inválido + salida | 1 |
| | **Total** | | | **168** |

- Las excepciones se comprueban con `assertThrows(DatosEstudianteInvalidosException.class, ...)` y `assertThrows(IllegalArgumentException.class, ...)` (clase concreta), de modo que el test falla si aparece una excepción de tipo distinto.
- Los casos `INV1`-`INV12` y `NUL` aparecen repetidos en varios conjuntos (each use, pairwise y MC/DC/decisiones) porque el Paso 2 los incluye en cada técnica; se han mantenido para conservar la trazabilidad con el documento.
- La clase MC/DC ejecuta 29 tests: el documento del Paso 2 indica 28; la diferencia es que el caso válido del constructor (todas las condiciones a F) se cuenta como test separado además de los 12 inválidos, lo cual es coherente con la tabla del apartado 9.
- `ConsolaTest`, `MainTest` y `EstudianteTest` son complementarios (no forman parte de los casos del Paso 2) y se añadieron para cubrir la UI y los límites válidos del constructor.

## Resultados (Surefire)

Fecha de ejecución: `2026-12-15 16:13:59 +01:00` (ejecución con workaround de JaCoCo)

```text
Tests run: 168, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

| Tests | Errores | Fallos | Omitidos | Éxito |
|---:|---:|---:|---:|---:|
| 168 | 0 | 0 | 0 | 100% |

| Paquete / clase | Tests | Errores | Fallos | Omitidos | Éxito |
|---|---:|---:|---:|---:|---:|
| `es.uclm.iso2.becas.dominio.AsignadorBecasDecisionesTest` | 12 | 0 | 0 | 0 | 100% |
| `es.uclm.iso2.becas.dominio.AsignadorBecasEachUseTest` | 22 | 0 | 0 | 0 | 100% |
| `es.uclm.iso2.becas.dominio.AsignadorBecasMCDCTest` (anidada: `Constructor`) | 13 | 0 | 0 | 0 | 100% |
| `es.uclm.iso2.becas.dominio.AsignadorBecasMCDCTest` (anidada: `D0`) | 1 | 0 | 0 | 0 | 100% |
| `es.uclm.iso2.becas.dominio.AsignadorBecasMCDCTest` (anidada: `D4`) | 3 | 0 | 0 | 0 | 100% |
| `es.uclm.iso2.becas.dominio.AsignadorBecasMCDCTest` (anidada: `D3`) | 4 | 0 | 0 | 0 | 100% |
| `es.uclm.iso2.becas.dominio.AsignadorBecasMCDCTest` (anidada: `D2`) | 5 | 0 | 0 | 0 | 100% |
| `es.uclm.iso2.becas.dominio.AsignadorBecasMCDCTest` (anidada: `D1`) | 3 | 0 | 0 | 0 | 100% |
| `es.uclm.iso2.becas.dominio.AsignadorBecasPairwiseTest` | 76 | 0 | 0 | 0 | 100% |
| `es.uclm.iso2.becas.dominio.EstudianteTest` | 13 | 0 | 0 | 0 | 100% |
| `es.uclm.iso2.becas.ui.ConsolaTest` | 15 | 0 | 0 | 0 | 100% |
| `es.uclm.iso2.becas.ui.MainTest` | 1 | 0 | 0 | 0 | 100% |

## Cobertura (JaCoCo)

| Paquete | Instrucciones | Ramas | Líneas | Métodos | Clases |
|---|---|---|---:|---:|---:|
| `es.uclm.iso2.becas.dominio` | 100% (257/257) | 100% (48/48) | 63/63 | 18/18 | 4/4 |
| `es.uclm.iso2.becas.ui` | 98% (153/156) | 100% (4/4) | 44/45 | 7/8 | 2/2 |
| **Total** | **99% (410/413)** | **100% (52/52)** | **107/108** | **25/26** | **6/6** |

Detalle por clase (JaCoCo `jacoco.csv`):

| Clase | Instrucciones cubiertas | Ramas cubiertas | Líneas cubiertas | Métodos cubiertos |
|---|---:|---:|---:|---:|
| `dominio.AsignadorBecas` | 77/77 (100%) | 24/24 (100%) | 17/17 | 2/2 |
| `dominio.Estudiante` | 116/116 (100%) | 24/24 (100%) | 32/32 | 11/11 |
| `dominio.TipoBeca` | 60/60 (100%) | n/a | 12/12 | 4/4 |
| `dominio.DatosEstudianteInvalidosException` | 4/4 (100%) | n/a | 2/2 | 1/1 |
| `ui.Consola` | 80/80 (100%) | 2/2 (100%) | 24/24 | 6/6 |
| `ui.Main` | 73/76 (96%) | 2/2 (100%) | 20/21 | 1/2 |

Se supera ampliamente el 80% pedido (99% instrucciones, 100% ramas).

- **Ramas sin cubrir:** ninguna (100% en todos los paquetes).
- **Métodos/instrucciones sin cubrir:** `Main` tiene 3 instrucciones, 1 línea y 1 método sin cubrir (1/2 métodos). Corresponde al constructor implícito por defecto de `Main`, que no se invoca ni es necesario para el flujo probado.
- **¿Es alcanzable con otro caso?** No tiene sentido práctico cubrir el constructor implícito de la clase de entrada; no afecta a la lógica del problema. La lógica de negocio (`AsignadorBecas` y `Estudiante`) queda al 100% en instrucciones y ramas.

## Fallos encontrados al implementar el diseño

| Id | Dónde | Descripción | Qué se ha hecho |
|---|---|---|---|
| Ninguno | — | No se han detectado fallos en el código al ejecutar los casos del Paso 2. | No se ha modificado el código de producción. |

> **No se ha encontrado ningún fallo en el código:** todos los resultados esperados del Paso 2 coinciden con la implementación.

## Observaciones

- **Fallos o discrepancias con el Paso 2:** no se han encontrado discrepancias funcionales entre los resultados esperados del Paso 2 y la implementación. Los 63 casos pairwise (`PW1`-`PW63`), los 9 each-use (`EU1`-`EU9`), los casos de decisiones (`DC1`-`DC6`) y MC/DC (`D0`-`D4`, constructor) producen el resultado esperado.
- **Hallazgos del Paso 2 confirmados:** se confirma el hueco entre 8.4 y 8.5 (casos `EU7`/`PW43`-`PW49` con nota 8.45 no obtienen Excelencia ni Residencia); se confirma la prioridad por orden `if/else if` (p. ej. `PW22` cumple Familia Numerosa antes que Inclusión, `PW52` cumple Excelencia antes que Inclusión/Residencia).
- **Casos añadidos para cobertura o flujo:** `EstudianteTest` (límites válidos y getters del constructor, y comprobación de `TipoBeca`), `ConsolaTest` y `MainTest` (cobertura del paquete `ui`, fuera del alcance del Paso 2).
- **Limitaciones del diseño:** `Each use` no genera casos que produzcan `RESIDENCIA` ni `FAMILIA_NUMEROSA` (tal como indica el Paso 2). El conjunto pairwise cubre los 256 pares pero no garantiza MC/DC completo (el propio Paso 2 lo señala).
- **Discrepancia menor de conteo (documentada en código):** `AsignadorBecasMCDCTest` contiene 29 tests ejecutables; el Paso 2 menciona 28 para MC/DC. La diferencia es el test explícito del constructor con datos válidos (todas las condiciones a F), que el documento ya contempla como caso pero cuyo recuento total queda ambiguo.
- **Comprobación de que las pruebas detectan errores (mutación):** se cambió a propósito la condición de Excelencia en `AsignadorBecas` de `nota >= 8.5` a `nota > 8.5`. Al ejecutar `mvn test` fallaron 7 casos: `EU8` (each use), `PW50`, `PW51`, `PW52`, `PW53`, `PW54`, `PW55` (pairwise), todos con nota 8.5 y expectativa `EXCELENCIA`. Al deshacer el cambio, `mvn clean test` vuelve a pasar con 168 tests y `BUILD SUCCESS`.