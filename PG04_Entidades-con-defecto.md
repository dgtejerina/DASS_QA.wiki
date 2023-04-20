En este apartado se presentan un conjunto de entidades de código con defectos identificadas.

Para la identificación de defectos se utilizan herramientas específicas (SourceMeter y PMD), herramientas de medición y valores umbrales (SourceMeter) e inspecciones de código manual.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:
* C1: Nombre del defecto.
* C2: Tipo de la entidad [subsistema|clase|método].
* C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una. 
* C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  
* C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.
* C6: Otras consultas aplicadas para la detección.

***

### Paquetes con defectos
|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |

### Clases con defectos


**Defectos dentro de clases- Medibles**

Jesús García Armario
|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|  Long Method  |  Método    |  MessagesTest| <a href='https://github.com/FreeCol/freecol/blob/sf-auto-merge/test/src/net/sf/freecol/common/i18n/MergeTableModel.java#L41 '>MergeTableModel</a>         |   |     PMD   |

José Jesús Montoya Ramírez
|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|   Long Method          |     Método      |    NewPanel         |<a href='https://github.com/FreeCol/freecol/blob/6de6f43a9b63efd295362d4234be47bd8dbbadb5/src/net/sf/freecol/client/gui/panel/NewPanel.java#L175'>NewPanel</a>        |    NLOC                     |     PMD                    |

Adrián Cordero Bernal
|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|  Long Method  |  Método    |  ClientOptions | <a href='https://github.com/FreeCol/freecol/blob/sf-auto-merge/src/net/sf/freecol/client/ClientOptions.java#L758 '>ClientOptions</a>         |   NLOC  |     PMD   |

Javier Martín Castro
|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|  Long Method  |  Método    |  BuildingProductionCalculator |   <a href='https://github.com/FreeCol/freecol/blob/d20dedb5920c22788ae94f792929adce14bdaefe/src/net/sf/freecol/common/model/production/BuildingProductionCalculator.java'>BuildingProductionCalculator</a>      |   NLOC  |     PMD   |

Luis Sáez López
| c1                  | c2    | c3   | c4                                                                                                           | c5                                                        | c6                |
| ------------------- | ----- | ---- | ------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------- | ----------------- |
| Long parameter list | Clase | Unit | [Unit](https://github.com/FreeCol/freecol/blob/sf-auto-merge/src/net/sf/freecol/common/model/Unit.java#L71)  | NLA - 70                                                  | PMD Y SourceMeter |
| Large class         | Clase | Unit | [Unit](https://github.com/FreeCol/freecol/blob/sf-auto-merge/src/net/sf/freecol/common/model/Unit.java#L71)  | NLOC/LOC – 4702 LCOM/LCOM5 – 10 NOA/NA – 11  NOM/NM - 458 | PMD Y SM          |
| Comments            | Clase | Unit | [Unit](https://github.com/FreeCol/freecol/blob/sf-auto-merge/src/net/sf/freecol/common/model/Unit.java#L405) | CLOC - 1955                                               | SM                |

**Defectos dentro de clases- Complejidad innecesaria**

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |

**Defectos dentro de clases -  Duplicación**

Jesús García Armario
|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|  Duplicated Code  |  Método    |  GoodsType / UnitsType| <a href='https://github.com/FreeCol/freecol/blob/sf-auto-merge/src/net/sf/freecol/common/model/GoodsType.java#L558 '>copyIn</a>     <a href='https://github.com/FreeCol/freecol/blob/sf-auto-merge/src/net/sf/freecol/common/model/UnitType.java#L707 '>copyIn</a>      | LC,VG  |     PMD, CodeClimate, SourceMeter  |


**Defectos dentro de clases -  Lógica condicional**

Adrián Cordero Bernal
|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|  Switch Statements  |  Clase |  NativeAIPlayer| <a href='https://github.com/FreeCol/freecol/blob/sf-auto-merge/src/net/sf/freecol/server/ai/NativeAIPlayer.java#L860 '>NativeAIPlayer</a>         |   NLOC VG  |     PMD y SourceMeter  |

Luis Sáez López
| c1               | c2     | c3   | c4                                                                                                           | c5 | c6  |
| ---------------- | ------ | ---- | ------------------------------------------------------------------------------------------------------------ | -- | --- |
| Switch Statement | Método | Unit | [Unit](https://github.com/FreeCol/freecol/blob/sf-auto-merge/src/net/sf/freecol/common/model/Unit.java#L426) |    | PMD |

**Defectos entre clases - Datos**

Jesús García Armario
|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|   Data Class |   Clase | MarketData| <a href='https://github.com/FreeCol/freecol/blob/sf-auto-merge/src/net/sf/freecol/common/model/MarketData.java#L34'>MarketData</a> | LC, VG | CodeClimate, PMD, SourceMeter|   

José Jesús Montoya Ramírez

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|   Data Class |   Clase | UnitWrapper | <a href='https://github.com/FreeCol/freecol/blob/6de6f43a9b63efd295362d4234be47bd8dbbadb5/src/net/sf/freecol/client/gui/dialog/EndTurnDialog.java#L73'>UnitWrapper</a> |   WMC |                         |

Adrián Cordero Bernal

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|   Data Class |   Clase | LoadingSavegameInfo | <a href='https://github.com/FreeCol/freecol/blob/sf-auto-merge/src/net/sf/freecol/client/gui/LoadingSavegameInfo.java#L27'>LoadingSavegameInfo</a> |   WOC=0.000%, NOPA=0, NOAM=5, WMC=6  |                        PMD|

Javier Martín Castro

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|   Data Class |   Clase | MonarchSession |   <a href='https://github.com/FreeCol/freecol/blob/6de6f43a9b63efd295362d4234be47bd8dbbadb5/src/net/sf/freecol/server/model/MonarchSession.java'>MonarchSession</a> |   WOC=28.571%, NOPA=0, NOAM=5, WMC=19  | PMD |

Luis Sáez López
| c1         | c2    | c3        | c4                                                                                                                                       | c5                                       | c6       |
| ---------- | ----- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- | -------- |
| Data Class | Clase | MapViewer | [TileClippingBounds](https://github.com/FreeCol/freecol/blob/sf-auto-merge/src/net/sf/freecol/client/gui/mapviewer/MapViewer.java#L1391) | NG – 14 NS - 0 NA - 10 WMC - 172 LCOM -1 | PMD Y SM |


**Defectos entre clases – Herencia**

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |

**Defectos entre clases – Responsabilidad**

Jesús García Armario
|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|  GodClass  | Clase|  InGameControllerTest    | <a href='https://github.com/FreeCol/freecol/blob/3291a5fb23f400cc19238a4cc0a63065ea30d232/test/src/net/sf/freecol/server/control/InGameControllerTest.java#L74 '>InGameControllerTest</a>         |   WMC=48, ATFD=475, TCC=25.000%  |     PMD, SourceMeter   |
|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|  Message Chains| Clase|  MergeTableModel | <a href='https://github.com/FreeCol/freecol/blob/sf-auto-merge/test/src/net/sf/freecol/common/i18n/MergeTableModel.java#L41 '>MergeTableModel</a>         |     |     PMD   |
José Jesús Montoya Ramírez
|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|  GodClass  | Método    |  InGameControllerTest    | <a href='https://github.com/FreeCol/freecol/blob/3291a5fb23f400cc19238a4cc0a63065ea30d232/test/src/net/sf/freecol/server/control/InGameControllerTest.java#L74 '>InGameControllerTest</a>         |   WMC=48, ATFD=475, TCC=25.000%  |     PMD   |
|            |           |             |          |                         |                         |

Adrián Cordero Bernal
|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|  GodClass  | Método    |  InGameController    | <a href='https://github.com/FreeCol/freecol/blob/sf-auto-merge/src/net/sf/freecol/server/control/InGameController.java#L150 '>InGameController</a>         |   WMC=63, ATFD=45, TCC=25.641%  |     PMD   |


Javier Martín Castro
|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|  GodClass  |    Clase  |  Canvas     |   <a href='https://github.com/FreeCol/freecol/blob/d20be439b8af2c4e11e77cfab1da4c381cb006a2/src/net/sf/freecol/client/gui/Canvas.java'>Canvas</a>     |   WMC=211, ATFD=226, TCC=10.276%  |     PMD y SourceMeter   |

Luis Sáez López
| c1             | c2    | c3   | c4                                                                                                            | c5                         | c6       |
| -------------- | ----- | ---- | ------------------------------------------------------------------------------------------------------------- | -------------------------- | -------- |
| Message Chains | Clase | Unit | [Unit](https://github.com/FreeCol/freecol/blob/sf-auto-merge/src/net/sf/freecol/common/model/Unit.java#L1626) | Grado 2 Cbo – 71 RFC - 534 | PMD Y SM |

**Defectos entre clases- Adecuación al cambio**

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |

**Defectos entre clases- Biblioteca de clases**

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |


### Métodos con defectos

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|                       
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |