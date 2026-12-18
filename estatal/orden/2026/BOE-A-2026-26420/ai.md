## ANEXO I

## Estructura informática y contenido del sistema de información

Este anexo contiene la descripción de la estructura de la información referente a las zonas protegidas que se almacenan en el sistema de información.

En el anexo II se puede visualizar el diagrama, a alto nivel, con las relaciones entre los elementos que conforman la información de las zonas protegidas.

A continuación, se detalla tanto la estructura como el contenido necesario para que los organismos de cuenca y las administraciones hidráulicas autonómicas competentes puedan realizar el intercambio de datos con el sistema de información.

La estructura y contenido de la información se recoge en los siguientes apartados:

1. Información sobre cada tipo de zona protegida.

2. Información sobre cada zona protegida: características comunes a todas las zonas protegidas.

3. Información sobre cada zona protegida: características específicas de cada zona protegida dependiendo del tipo al que pertenezcan:

3.1 Zonas en las que se realiza una captación de agua destinada a la producción de agua de consumo humano.

3.2 Zonas que se vayan a destinar en un futuro a la captación de agua destinada a la producción de agua de consumo humano.

3.3 Zonas para la protección de especies acuáticas económicamente significativas.

3.4 Masas de agua declaradas de uso recreativo, incluidas las zonas declaradas aguas de baño.

3.5 Zonas declaradas vulnerables en aplicación de las normas sobre protección de las aguas contra la contaminación producida por nitratos procedentes de fuentes agrarias.

3.6 Zonas declaradas sensibles en aplicación de las normas sobre tratamiento de las aguas residuales urbanas.

3.7 Zonas de protección de hábitats o especies.

3.8 Perímetros de protección de las aguas minerales y termales.

3.9 Reservas hidrológicas.

3.10 Humedales de importancia internacional incluidos en la lista del Convenio de Ramsar así como las zonas húmedas incluidas en el Inventario Español de Zonas Húmedas.

3.11 Zonas de protección especial: Zonas, cuencas o tramos de cuencas, acuíferos o masas de agua protegidos al amparo de otros preceptos de la legislación ambiental y de protección de la naturaleza.

3.12 Áreas alrededor de los lechos de lagos, lagunas y embalses.

3.13 Perímetros para la ordenación de las extracciones en masas de agua subterránea declaradas en riesgo de no alcanzar el buen estado cuantitativo o químico.

3.14 Perímetros de protección para limitación de actuaciones en masas de agua subterránea declaradas en riesgo de no alcanzar el buen estado cuantitativo o químico.

4. Entidades comunes.

1. Información sobre cada tipo de zona protegida

Este bloque contiene toda la información y características de los tipos de zonas protegidas.

En el siguiente diagrama se puede visualizar, a alto nivel, los elementos que conforman la información del bloque «1. Características de los tipos de zonas protegidas» en aplicación de lo descrito en el artículo 5.1:

Ilustración 1: Elementos que conforman los tipos de zonas protegidas según el artículo 5.1

![imagen](https://www.boe.es/datos/imagenes/disp/2026/312/26420_17792995_1.png)

En la siguiente tabla se describen los elementos que conforman la información del bloque «Características de los tipos de zonas protegidas». Se incorpora el elemento «Compartible» que es necesario para la gestión de la base de datos.

Tabla 1: Descripción de los elementos que conforman la información del bloque «Características de los tipos de zonas protegidas»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| RPH 24 | Tipo de zona protegida. | Tipo de zona protegida de acuerdo al artículo 24 del RPH. | 1 | CharacterString (50). | TipoZonaProtegida. Tipo de zona protegida | Anexo III.11.3.1 zoneType, specialisedZoneType Anexo I. 9.1.1 DesignationType |
| N/A | Definición. | Definición del tipo de zona protegida. | 1 | Ent. específica 1.1 Definición. | N/A | N/A |
| N/A | Marco legal. | Marco legal del tipo de zona protegida. | 1 | CharacterString (4000). | N/A | N/A |
| RPH 24 bis.3 | Legislación específica aplicable al tipo de zona. | Instrumento legislativo que regula la definición del tipo de zona protegida. | 1:N | Ent. Comun 1: Legislación. | N/A | Anexo I.2.5 LegislationCitation |
| N/A | Compartible. | Identifica si las zonas de esta tipología pueden extenderse por más de una demarcación hidrográfica y por tanto ser compartidas. | 1 | Boolean. | N/A | N/A |
| RPH 24 bis.3 | Procedimiento de designación. | Procedimiento administrativo para la designación. | 1:N | Ent. específica 1.2 Procedimiento designación. | N/A | N/A |
| RPH 24 bis.3 | Objetivos adicionales comunes al tipo de zona. | Objetivos adicionales comunes al tipo de zona. | 0:N | Ent. específica 1.3 Objetivos adicionales. | N/A | N/A |
| RPH 24 bis.3 | Tipos de medidas de protección adicional comunes al tipo de zona. | Tipos de medidas de protección adicional comunes al tipo de zona. | 0:N | Ent. específica 1.4 Medidas de protección adicional. | N/A | N/A |

Los elementos clasificados en el campo «Tipo» como «Entidad específica» (Ent. específica) son elementos complejos que requieren ser desarrollados. Estos elementos se desarrollan en los siguientes apartados.

Definición

A continuación, se detallan los atributos de la entidad específica «Definición»:

Tabla 2: Descripción de la entidad específica «Definición»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Código de la definición. | Identificador de la definición. | 1 | CharacterString (50). | N/A | N/A |
| N/A | Descripción de la definición. | Descripción de la definición. | 1 | CharacterString (1000). | N/A | N/A |
| N/A | Normativa. | Norma legal donde aparece la definición. | 0:1 | Ent. Comun 1: Legislación. | N/A | N/A |

Procedimiento designación

A continuación, se detallan los atributos de la entidad específica «Procedimiento Designación»:

Tabla 3: Descripción de la entidad específica «Procedimiento Designación»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Código del procedimiento. | Identificador del procedimiento. | 1 | CharacterString (50). | N/A | N/A |
| N/A | Descripción del procedimiento. | Descripción del procedimiento. | 1 | CharacterString (1500). | N/A | N/A |
| N/A | Periodo actualización. | Periodo entre actualizaciones de designación. | 1 | CharacterString (255). | N/A | N/A |
| RPH 24 bis.3 | Administración competente. | Administración competente para la declaración del tipo de zona protegida. | 1 | CharacterString (255). | Adm. Competentes | Anexo III.2.1 competentAuthority |
| N/A | Normativa. | Norma legal donde aparece el procedimiento de designación. | 0:1 | Ent. Comun 1: Legislación. | N/A | N/A |

Objetivos adicionales

A continuación, se detallan los atributos de la entidad específica «Objetivos adicionales»:

Tabla 4: Descripción de la entidad específica «Objetivos adicionales»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Código del objetivo adicional. | Identificador del objetivo adicional. | 1 | CharacterString (50). | N/A | N/A |
| N/A | Elemento de calidad o sustancia. | Elemento de calidad o sustancia para la que se establece el objetivo adicional. | 0:1 | CharacterString (255). | N/A | N/A |
| N/A | Cumplimiento. | Requisitos de cumplimiento del objetivo adicional. | 0:1 | CharacterString (1500). | N/A | N/A |
| N/A | Frecuencia muestreo. | Frecuencia mínima de muestreo y medición. | 0:1 | CharacterString (255). | N/A | N/A |
| N/A | Método análisis. | Método de análisis de referencia o de inspección. | 0:1 | CharacterString (255). | N/A | N/A |
| N/A | Normativa. | Norma legal donde aparece el objetivo adicional. | 0:1 | Ent. Comun 1: Legislación. | N/A | N/A |

Medidas de protección adicional

A continuación, se detallan los atributos de la entidad específica «Medidas de protección adicional»:

Tabla 5: Descripción de la entidad específica «Medidas de protección adicional»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Código de la medida. | Identificador de la medida. | 1 | CharacterString (50). | N/A | N/A |
| N/A | Descripción de la medida. | Descripción de la medida. | 1 | CharacterString (1500). | N/A | N/A |
| N/A | Normativa. | Norma legal donde aparece la medida de protección adicional. | 0:1 | Ent. Comun 1: Legislación. | N/A | N/A |

2. Información sobre cada zona protegida: Características comunes a todas las zonas protegidas

En este bloque se incluye la descripción de los atributos mínimos comunes para la definición de cada zona protegida independientemente del tipo de zona al que se refiere.

En el siguiente diagrama se puede visualizar, a alto nivel, los elementos que conforman la información del bloque «2. Características comunes de las zonas protegidas» conforme a los descrito en el artículo 5.2.

Ilustración 2. Elementos que conforman las características comunes a todas las zonas protegidas según el artículo 5.2

![imagen](https://www.boe.es/datos/imagenes/disp/2026/312/26420_17792995_2.png)

En la siguiente tabla se describen los elementos que conforman la información del bloque «Características comunes de las zonas protegidas»:

Tabla 6: Descripción de los elementos que conforman la información del bloque «Características comunes de las zonas protegidas»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Distribución por Demarcación Hidrográfica. | Información sobre el porcentaje de superficie de la zona protegida presente en cada demarcación hidrográfica. | 1:N | Ent. específica 2.1. Distribución de la zona protegida por demarcación. | N/A | N/A |
| RPH 24 bis.4 | Código único de la zona protegida. | Código único europeo de la zona protegida. Si la ZP ha sido reportada bajo una directiva propia (ej. RN2000, Directiva de Baños, etc.) el código europeo debe ser el mismo que se haya utilizado en dicho reporte. En el caso de zonas nacionales o no reportadas en otras directivas el código debe comenzar por ES, seguido por el código oficial designado en la declaración (si existe). | 1 | CharacterString (50). | Debe comenzar por ES | Anexo III.11.y anexo I.9 thematicId |
| RPH 24 bis.4 | Nombre de la zona protegida. | Nombre de la zona protegida en una de las lenguas oficiales del Estado. | 1 | CharacterString (250). | N/A | N/A |
| RPH 24 bis.4 | Tipo de la zona protegida. | Tipo de zona protegida de acuerdo al artículo 24 del RPH. | 1 | CharacterString (50). | TipoZonaProtegida. Tipo de zona protegida | Anexo III.11.3.1 zoneType, specialisedZoneType Anexo I. 9.1.1 DesignationType |
| RPH 24 bis.4 | Geometría Zona Protegida. | Información sobre la localización geográfica y geometría de la zona protegida. | 1 | Ent. común 2: Localización Geográfica. | N/A | Anexo III.11.2.1 y anexo I.9.1.1 geometry |
| N/A | Fecha declaración. | Fecha de inicio de vigencia. | 1 | DateTime. | N/A | N/A |
| N/A | Fecha actualización. | Fecha última actualización realizada en el registro. | 1 | DateTime. | N/A | N/A |
| N/A | Fecha derogación. | Fecha de fin de vigencia. | 1 | DateTime. | N/A | N/A |
| RPH 24 bis.4 | Masas de agua DMA asociadas. | Información sobre la relación con las masas de agua según el reporte en aplicación de la Directiva Marco del Agua (DMA). | 1:N | Ent. específica 2.2 Asociación de la zona protegida con masa de agua. | N/A | N/A |
| N/A | Características de la protección. | Requisitos u objetivos adicionales de protección específicos de esa zona que se deben cumplir. | 0:N | Ent. específica 2.3 Características de la protección y objetivos adicionales. | N/A | N/A |
| N/A | Estado de conservación. | Información ambiental relevante y estado de conservación o diagnóstico del cumplimiento de los objetivos adicionales de la zona. | 0:1 | Ent. específica 2.4 Estado de conservación. | N/A | N/A |
| N/A | Longitud Zona. | Longitud declarada oficialmente para la zona protegida completa (km). | 0:1 | Double. | N/A | N/A |
| N/A | Superficie Zona. | Superficie declarada oficialmente para la zona protegida completa (Km2). | 0:1 | Double. | N/A | N/A |
| N/A | Administración responsable. | Administración responsable de actualización de los datos de la zona para el registro. | 1 | CharacterString (255). | AUX_ADM_COMPETENTES: Adm. Competentes | Anexo III.2.1 competentAuthority |
| N/A | Administración competente. | Administración competente encargada de la declaración de la zona protegida a nivel legal. Será la informadora sobre los datos de la zona para el registro. | 1 | CharacterString (255). | AUX_ADM_COMPETENTES: Adm. Competentes | Anexo III.2.1 competentAuthority |
| N/A | Estación de control de calidad asociada. | Estación de control de la calidad asociada a la captación. | 1:N | Ent. común 3: Estación de control. | N/A | N/A |
| RPH 24 bis.4 | Ciclo de vida y trazabilidad. | Información del ciclo de vida de la zona y trazabilidad. | 1 | Ent. específica 2.5 Información sobre ciclo de vida y trazabilidad. | N/A | Artículo 10 life-cycle information |
| RDPH 243 sexies | Perímetro de protección. | Perímetro de protección para cualquiera de los tipos de zonas protegidas que específicamente no lo lleve asociado, en virtud del artículo 243 sexies del Reglamento del Dominio Público Hidráulico (RDPH). | 0:1 | Ent. específica 2.6 Perímetro de protección. | N/A | N/A |
| N/A | Municipios. | Código del municipio o municipios en los que se encuentra la ZP. | 1:N | Ent. específica 2.7 Municipios. | AUX_MUNICIPIOS: Términos Municipales | N/A |

Los elementos clasificados en el tipo «Entidad específica» (Ent. específica) y «Entidad común» (Ent. común) son elementos complejos que requieren ser desarrollados. Las entidades específicas se desarrollan en los siguientes apartados y las entidades comunes en el apartado 4.

Distribución de la zona protegida por demarcación

A continuación, se detallan los atributos de la entidad específica «Distribución por demarcación hidrográfica»:

Tabla 7: Descripción de la entidad específica «Distribución por demarcación hidrográfica»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Reglamento Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Demarcación Hidrográfica. | Código europeo de la demarcación hidrográfica en la que se encuentra la zona protegida. | 1 | CharacterString (5). | AUX_DEMAR_HIDRO: Demarcaciones Hidrográficas | N/A |
| N/A | Código local de la zona protegida DH. | Código local de la zona protegida utilizado en cada demarcación. | 0:1 | CharacterString (50). | N/A | N/A |
| N/A | Porcentaje de distribución de la zona protegida en la DH. | Porcentaje de la zona protegida incluido en la demarcación hidrográfica. | 0:1 | Double. | La suma de todos los atributos de porcentaje de distribución asignados a cada DH será igual a 100. | N/A |

Asociación de la zona protegida con masas de agua

A continuación, se detallan los atributos de la entidad específica «Masas de agua DMA asociadas»:

Tabla 8: Descripción de la entidad específica «Masas de agua DMA asociadas»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| RPH 24.4 | Masas de agua DMA asociadas. | Código europeo de la masa de agua según reporte DMA. | 1 | CharacterString (42). | AUX_MASAS_DE_AGUA: Catálogo de masas de agua | N/A |
| N/A | Tipo de asociación. | Tipo de asociación entre la masa y la zona protegida. | 0:1 | CharacterString (255). | ProtAreaAssociationType_Enum: Tipos de asociación de masas de agua con la zona protegida | N/A |

Características de la protección y objetivos adicionales

A continuación, se detallan los atributos de la entidad específica «Características de la protección»:

Tabla 9: Descripción de la entidad específica «Características de la protección»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Plan de gestión o acción. | Referencia o cita de un plan (de gestión o de acción) que describe los objetivos medioambientales y las medidas que deben emprenderse en la zona para proteger el medio ambiente. | 1 | CharacterString (50). | N/A | Anexo III.2.1 Plan |
| RPH 24.4 | Objetivos adicionales. | Requisitos u objetivos adicionales a cumplir en la zona. | 1:N | Ent. específica 2.3.1 Requisitos adicionales. | N/A | N/A |

Requisitos adicionales

A continuación, se detallan los atributos de la entidad específica «Requisitos adicionales»:

Tabla 10: Descripción de la entidad específica «Requisitos adicionales»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Objetivo. | Definición del objetivo adicional requerido. | 1 | CharacterString (255). | N/A | Anexo III.2.1 Plan |
| N/A | Elementos/Sustancias asociadas. | Elemento de calidad o sustancias sobre los que se define el objetivo. | 1:N | CharacterString (255). | ChemicalSubstances_Union_Enum + QualityElement_Enum: Lista de elementos y sustancias químicas |  |
| N/A | Cumplimiento. | Cumplimiento del objetivo. | 1 | CharacterString (255). | N/A | N/A |
| N/A | Fecha de definición. | Fecha de definición del objetivo. | 1 | DateTime. | N/A | N/A |

Estado de conservación

A continuación, se detallan los atributos de la entidad específica «Estado de conservación»:

Tabla 11: Descripción de la entidad específica «Estado de conservación»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Fecha diagnóstico. | Fecha de diagnóstico. | 0:1 | DateTime. | N/A | N/A |
| N/A | Cumplimiento objetivo. | Cumplimiento de los objetivos adicionales de la zona protegida. | 0:1 | CharacterString (15). | SiNoSinInformacion_Enum: Lista Sí, No, Sin información | N/A |

Información sobre el ciclo de vida y trazabilidad

A continuación, se detallan los atributos de la entidad específica «Ciclo de vida y trazabilidad»:

Tabla 12: Descripción de la entidad específica «Ciclo de vida y trazabilidad»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Sucesor. | Para las zonas protegidas dadas de baja por sustitución se identificarán la zona o zonas que la sustituyen. | 0:N | CharacterString (255). | Debe ser una zona protegida registrada. | Artículo 10 life-cycle information |
| RPH 24 bis.4 | Fecha Modificación. | Fecha de última modificación o revisión de la zona protegida. | 1 | DateTime. | N/A | Artículo 10 life-cycle information |
| N/A | Motivo de cambio. | Descripción del motivo de cambio referido a la fecha en la que se realiza una modificación. | 1 | CharacterString (255). | MotivoCambioZP_Enum: Motivo de cambio | Artículo 10 life-cycle information. Evolution. |

Para los tipos de zonas protegidas reportadas bajo la Directiva 2000/60/CE del Parlamento Europeo y del Consejo, de 23 de octubre de 2000, por la que se establece un marco comunitario de actuación en el ámbito de la política de aguas, se deben cumplir los requisitos de trazabilidad establecidos en la Guidance on the reporting of spatial data to the Water Information System for Europe (WISE) (WISE GIS Guidance).y las que la sustituyan.

Para las zonas sensibles reportadas bajo la Directiva del Consejo, de 21 de mayo de 1991, sobre el tratamiento de las aguas residuales urbanas, se deben cumplir los requisitos de trazabilidad establecidos en el Data Dictionary Dataset specification for Urban Waste Water Treatment Directive reporting under Article 15 y las que la sustituyan.

Perímetro de protección

A continuación, se detallan los atributos de la entidad específica «Perímetro de protección»:

Tabla 13: Descripción de la entidad específica «Perímetro de protección»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Restricciones. | Restricciones establecidas en el perímetro de protección. | 0:1 | CharacterString (1000). | N/A | N/A |

Municipios

A continuación, se detallan los atributos de la entidad específica «Municipios»:

Tabla 14: Descripción de la entidad específica «Municipios»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Municipio. | Municipio o municipios en los que se encuentra la zona protegida. | 1:N | CharacterString (255). | N/A | N/A |

3. Información sobre cada zona protegida: Características específicas de cada zona protegida dependiendo del tipo al que pertenezcan

Este bloque contiene toda la información y características específicas de cada zona protegida según el tipo de zona.

En el siguiente diagrama se puede visualizar, a alto nivel, los elementos que conforman la información del bloque «3. Características específicas de cada zona protegida en función del tipo de zona protegida» según lo descrito en los artículos 6 a 19.

Ilustración 3: Elementos que conforman las características específicas de las zonas protegidas en función del tipo de zona según los artículos 6 a 19

![imagen](https://www.boe.es/datos/imagenes/disp/2026/312/26420_17792995_3.png)

En los siguientes apartados se describen los elementos que conforman la información del bloque «Características específicas de las zonas protegidas en función del tipo».

3.1 Zonas en las que se realiza una captación de agua destinada a la producción de agua de consumo humano.

En la siguiente tabla se describen los elementos que conforman la información específica de las zonas del tipo «Zonas en las que se realiza una captación de agua destinada a la producción de agua de consumo humano»:

Tabla 15: Descripción de los elementos que conforman la información específica de las zonas del tipo «Zonas en las que se realiza una captación de agua destinada a la producción de agua de consumo humano»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Punto de extracción. | Información sobre los puntos de extracción. | 1:N | Ent. específica 3.1.1 Punto de extracción. | N/A | N/A |
| RD 3/2023 artículo 53 | Zona de captación. | Zona de captación, definida según el artículo 2, apartado 1.y del Real Decreto 3/2023, de 10 de enero. | 0:N | Ent. específica 3.1.1.1 Zona de captación. | N/A | N/A |
| RPH 57 | Perímetro de protección (ACH). | Información sobre el perímetro de protección establecido en el plan hidrológico. | 0:N | Ent. específica 3.1.1.2 Perímetro de protección. | N/A | N/A |

Los elementos clasificados en el tipo «Entidad específica» (Ent. específica) son elementos complejos que requieren ser desarrollados. Estos elementos se desarrollan en los siguientes apartados.

Punto de extracción

A continuación, se detallan los atributos de la entidad específica «Punto de extracción»:

Tabla 16: Descripción de la entidad específica «Punto de extracción»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| RPH 24 bis.4 | Geometría del punto de extracción. | Geometría que representa la localización del punto de extracción. | 1 | Ent. común 2: Localización Geográfica | Dado que dichos datos podrían ser de carácter sensible, en particular en el marco de la protección de la salud y la seguridad públicas, se garantizará que estén protegidos y se comuniquen exclusivamente a las autoridades correspondientes y a los operadores de agua pertinentes. | Anexo III.11.2.1 geometry |
| N/A | Masa de agua de donde se extrae el agua. | Código europeo de la masa de agua reportado en aplicación de la DMA de la que se extrae agua en la captación. | 1 | CharacterString (42) | AUX_MASAS_DE_AGUA: Catálogo de masas de agua | N/A |
| N/A | Código SINAC. | Código identificador de la captación en SINAC. | 0:1 | CharacterString (255) | N/A | N/A |
| N/A | Zonas abastecimiento. | Las zonas de abastecimiento vinculadas a esa captación en SINAC indicando el volumen y los habitantes abastecidos. | 0:N | Ent. específica 3.1.1.3 Zonas abastecimiento | N/A | N/A |
| N/A | Núcleos de población. | Núcleos de población servidos. | 0:N | Ent. específica 3.1.1.4 Núcleos de población | N/A | N/A |
| N/A | Identificador de la captación en la Base Central del Agua, el Registro de Aguas y/o el catálogo de aguas privadas. | Código identificador de la captación en el Registro de Aguas y de la Base Central del Agua. | 0:N | CharacterString (255) | N/A | N/A |
| N/A | Volumen máximo anual con derecho. | Volumen máximo anual con derecho de extracción. | 0:1 | Double | N/A | N/A |
| N/A | Número de habitantes abastecidos. | Número de habitantes abastecidos desde ese punto de extracción. | 1 | Integer | N/A | N/A |
| N/A | Número medio de habitantes abastecidos. | Número medio anual de habitantes abastecidos por el punto de extracción. | 1 | Integer | N/A | N/A |
| N/A | Número máximo de habitantes abastecidos. | Número máximo anual de habitantes abastecidos por el punto de extracción. | 1 | Integer | N/A | N/A |
| N/A | Titular del derecho. | Titular del derecho de extracción. | 1:N | CharacterString (255) | N/A | N/A |
| N/A | Presión de extracción. | Referencia a la presión de extracción que supone esa captación en el inventario de presiones significativas a la que hace referencia los artículos 15 y 16 del Reglamento de la Planificación Hidrológica. | 0:1 | CharacterString (255) | TBL_EXTR_Captaciones: Listado de presiones de extracción | N/A |
| N/A | Código Local. | Código del punto de captación utilizado en el Plan Hidrológico. | 0:1 | CharacterString (255) | N/A | N/A |

Zona de captación del punto de extracción

A continuación, se detallan los atributos de la entidad específica «Zona de captación del punto de extracción»:

Tabla 17: Descripción de la entidad específica «Zona de captación del punto de extracción»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Código de la zona de captación. | Código identificador de la zona de captación definida conforme al artículo 2, apartado 1.y del Real Decreto 3/2023. | 1 | Integer. | N/A | N/A |
| RPH 24.4 | Geometría de la zona de captación. | Geometría que representa la localización y extensión espacial del objeto espacial de la zona de captación. | 1 | Ent. común 2: Localización Geográfica. | N/A | Anexo III.11.2.1 geometry |
| N/A | Masas de agua incluidas en la zona de captación. | Código europeo de la masa de agua reportado en aplicación de la DMA incluidas en la zona de captación. | 1:N | CharacterString (20). | AUX_MASAS_DE_AGUA: Catálogo de masas de agua | N/A |

Perímetro de protección

A continuación, se detallan los atributos de la entidad específica «Perímetro de protección»:

Tabla 18: Descripción de la entidad específica «Perímetro de protección»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Código del perímetro de protección. | Código identificador del perímetro de protección asociado a la zona protegida. | 1 | CharacterString (25). | N/A | N/A |
| RD 3/2023 artículo 243 ter | Restricciones. | Descripción de las restricciones impuestas sobre el perímetro de protección definidas de acuerdo al artículo 243 ter del Reglamento de Dominio Público Hidráulico. | 1 | CharacterString (1000). | N/A | N/A |
| RPH 24 bis.4 | Geometría del perímetro de protección. | Geometría que representa la localización y extensión espacial del objeto espacial. | 1 | Ent. común 2: Localización Geográfica. | N/A | Anexo III.11.2.1 geometry |
| N/A | Masas de agua incluidas en el perímetro de protección. | Código europeo de las masas de agua reportado en aplicación de la DMA incluidas en el perímetro de protección. | 1:N | CharacterString (20). | AUX_MASAS_DE_AGUA: Catálogo de masas de agua | N/A |

Zonas de abastecimiento

A continuación, se detallan los atributos de la entidad específica «Zona de abastecimiento»:

Tabla 19: Descripción de la entidad específica «Zona de abastecimiento»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Código de la zona de abastecimiento. | Código identificador de la zona de abastecimiento. | 1 | Integer. | N/A | N/A |
| N/A | Volumen. | Volumen de agua distribuido al año. | 1 | Double. | N/A | N/A |
| N/A | Habitantes abastecidos. | Habitantes abastecidos. | 1 | Integer. | N/A | N/A |

Núcleos de población

A continuación, se detallan los atributos de la entidad específica «Núcleos de población»:

Tabla 20: Descripción de la entidad específica «Núcleos de población»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Código del núcleo de población. | Código identificador del núcleo de población. | 1 | Integer. | N/A | N/A |
| N/A | Población censada. | Población censada. | 1 | Integer. | N/A | N/A |

Estado de conservación

Adicionalmente a lo descrito en el punto 2.4, para este tipo de zonas protegidas se requieren los elementos relativos al estado de conservación descritos en la siguiente tabla:

Tabla 21: Descripción de los elementos adicionales del estado de conservación de las «Zonas protegidas de captación de agua destinada a la producción de agua de consumo humano»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Evaluación del riesgo. | Evaluación del riesgo de las zonas de captación del punto de extracción de agua destinada a consumo humano. | 1 | Por definir. | N/A | N/A |
| N/A | Resultados analíticos. | Resultados analíticos del agua destinada a la producción de agua de consumo. | 1 | Por definir. | N/A | N/A |

3.2 Zonas que se vayan a destinar en un futuro a la captación de agua destinada a la producción de agua de consumo humano.

En la siguiente tabla se describen los elementos que conforman la información específica de las zonas del tipo «Zonas que se vayan a destinar en un futuro a la captación de agua destinada a la producción de agua de consumo humano»:

Tabla 22: Descripción de los elementos que conforman la información específica de las zonas del tipo «Zonas que se vayan a destinar en un futuro a la captación de agua destinada a la producción de agua de consumo humano»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Número de habitantes abastecidos. | Número de habitantes abastecidos por el futuro punto de extracción. | 1 | Integer. | N/A | N/A |

3.3 Zonas para la protección de especies acuáticas económicamente significativas.

En los siguientes apartados se describen las zonas para la protección de especies acuáticas significativas desde el punto de vista económico, que se dividen en zonas de protección de peces y moluscos.

Vida piscícola (peces)

En la siguiente tabla se describen los elementos que conforman la información específica de las zonas de protección de especies acuáticas significativas desde el punto de vista económico del tipo «Peces»:

Tabla 23: Descripción de los elementos que conforman la información específica de las zonas del tipo «Zonas de protección de especies acuáticas significativas desde el punto de vista económico, peces»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Subtipo de zona protegida (peces). | Indica el subtipo de la zona de protección para peces. | 1 | CharacterString (50). | SubtipoPeces_Enum: Subtipos de zonas para la protección de peces | N/A |
| N/A | Descripción. | Descripción de la zona de protección de peces. | 0:1 | CharacterString (1000). | N/A | N/A |
| N/A | Especie de peces. | Información de la especie de peces asociada a cada zona. | 1:N | Integer. | AUX_ESPECIES: Listado de especies | N/A |
| N/A | Instalación Acuícola. | Información específica sobre instalaciones acuícolas. | 0:1 | Ent. específica 3.2.1 Instalación acuícola. | Opcional si Subtipo es «Instalación acuícola» | N/A |
| N/A | Tramo histórico. | Información específica sobre tramo histórico. | 0:1 | Ent. específica 3.2.2 Tramos históricos. | Opcional si Subtipo es «Tramos históricos» | N/A |
| N/A | Coto de pesca. | Información específica sobre el coto de pesca. | 0:1 | Ent. específica 3.2.3 Cotos de pesca. | Opcional si Subtipo es «Coto de pesca» | N/A |

Instalación acuícola (opcional)

Este bloque de información específica se refiere a las zonas de peces clasificadas con subtipo «Instalación acuícola», que son aquellas zonas con captaciones para instalaciones de acuicultura (zonas o puntos de captación de piscifactorías o similares).

A continuación, se detallan los atributos de la entidad específica «Instalación acuícola»:

Tabla 24: Descripción de la entidad específica «Instalación acuícola»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Código identificador de la instalación de acuicultura. | Código identificador de la instalación de acuicultura. | 1 | Integer. | N/A | N/A |
| N/A | Código Acuivisor. | Identificador en ACUIVISOR. | 0:1 | CharacterString (50). | N/A | N/A |
| N/A | Punto de vertido. | Punto de vertido al DPH de la instalación. | 0:1 | CharacterString (50). | N/A | N/A |
| N/A | Punto de captación. | Punto de captación o derivación de agua. | 0:1 | CharacterString (50). | N/A | N/A |

Tramos históricos (opcional)

Este bloque de información se refiere a las zonas de peces clasificadas con subtipo «Tramos históricos», que son aquellas declaradas para dar cumplimiento a la Directiva 78/659/CEE del Consejo, de 18 de julio de 1978, relativa a la calidad de las aguas continentales que requieren protección o mejora para ser aptas para la vida de los peces se completará la siguiente información.

La fuente de información es el Documento «Aguas declaradas a la Unión Europea como de interés para la protección de la vida piscícola en el Reino de España» o modificaciones posteriores.

A continuación, se detallan los atributos de la entidad específica «Tramos históricos»:

Tabla 25: Descripción de la entidad específica «Tramos históricos»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Código identificador del tramo. | Código identificador del tramo de protección de peces histórico. | 1 | CharacterString (50). | N/A | N/A |
| N/A | Cuenca. | Denominación de la cuenca en la que se localiza el tramo histórico. | 0:1 | CharacterString (50). | N/A | N/A |
| N/A | Río. | Denominación del río en el que se localiza el tramo histórico. | 0:1 | CharacterString (50). | N/A | N/A |
| N/A | Denominación. | Denominación del tramo histórico. | 1 | CharacterString (50). | N/A | N/A |
| N/A | Limites. | Descripción de los límites del tramo histórico de protección definido según su declaración. | 1 | CharacterString (255). | N/A | N/A |
| N/A | Clasificación. | Clasificación del tramo histórico de protección de peces. | 1 | CharacterString (50). | TipoTramoHistorico_Enum: Clasificación de tramos históricos de protección de peces | N/A |

Cotos de pesca (opcional)

Este bloque de información específica se refiere a las zonas de peces clasificadas con subtipo «Coto de pesca», que son aquellas zonas identificadas como cotos de pesca o vedados de pesca u otras figuras similares.

A continuación, se detallan los atributos de la entidad específica «Cotos de pesca»:

Tabla 26: Descripción de la entidad específica «Cotos de pesca»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Código identificador coto de pesca. | Código identificador del coto de pesca. | 1 | CharacterString (50). | N/A | N/A |
| N/A | Información comunidad Autónoma. | Acceso a la información sobre cada zona que la comunidad autónoma tenga publicada por medios telemáticos. | 0:1 | URL. | N/A | N/A |

Moluscos

En la siguiente tabla se describen los elementos que conforman la información específica de las zonas de protección de especies acuáticas significativas desde el punto de vista económico del tipo «Moluscos»:

Tabla 27: Descripción de los elementos que conforman la información específica de las zonas del tipo «Zonas de protección de especies acuáticas significativas desde el punto de vista económico, moluscos»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Clasificación de la zona. | Clasificación de la zona de protección de especies acuáticas económicamente significativas de moluscos. | 1 | CharacterString (50). | ClasificacionMoluscos_Enum: Clasificación de moluscos | N/A |
| N/A | Tipo de zona de protección de moluscos. | Tipo de zona de protección de especies acuáticas económicamente significativas de moluscos. | 1 | CharacterString (50). | TipoZonaMoluscos_Enum: Tipos de zonas de moluscos | N/A |
| N/A | Código Acuivisor. | Identificador en ACUIVISOR. | 0:1 | CharacterString (50). | N/A | N/A |

Estado de conservación

Adicionalmente a lo descrito en el punto 2.4, para este tipo de zonas protegidas se requieren los elementos relativos al estado de conservación descritos en la siguiente tabla:

Tabla 28: Descripción de los elementos adicionales del estado de conservación de las «Zonas de protección de especies acuáticas significativas desde el punto de vista económico, moluscos»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Especies producidas. | Información sobre las especies producidas. | 0:N | CharacterString (250). | N/A | N/A |
| N/A | Grado cumplimiento. | Grado de cumplimiento de los valores exigibles. | 0:N | CharacterString (250). | N/A | N/A |

3.4 Masas de agua declaradas de uso recreativo, incluidas las zonas declaradas aguas de baño.

En la siguiente tabla se describen los elementos que conforman la información específica de las zonas del tipo «Masas de agua declaradas de uso recreativo, incluidas las zonas declaradas aguas de baño»:

Tabla 29: Descripción de los elementos que conforman la información específica de las zonas del tipo «Masas de agua declaradas de uso recreativo, incluidas las zonas declaradas aguas de baño»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Tipo de zona de baño. | Tipo de zona aguas de baño: continental o marina (según NÁYADE-Tipo ZB). | 1 | CharacterString (50). | TipoZonaBaño_Enum: Tipos de zonas de baño | N/A |
| N/A | Puntos de muestreo. | Código de los puntos de muestreo localizados en el interior de las zonas protegidas de uso recreativo de baño. | 1:N | Ent. común 3: Estación de control. | N/A | N/A |

Estado de conservación

Adicionalmente a lo descrito en el punto 2.4, para este tipo de zonas protegidas se requieren los elementos relativos al estado de conservación descritos en la siguiente tabla:

Tabla 30: Descripción de los elementos adicionales del estado de conservación de las «Masas de agua declaradas de uso recreativo, incluidas las zonas declaradas aguas de baño»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Perfil. | Perfil de las zonas declaradas como aguas de baño según lo establecido en el artículo 99 bis del texto refundido de la Ley de Aguas. Enlace a perfiles ambientales de NÁYADE. | 1 | URL. | N/A | N/A |
| N/A | Link NAYADE. | Información pública al ciudadano asociada a la zona ofrecida en Nayade. | 1 | URL. | N/A | N/A |
| RD 1341/2007 An. II | Clasificación. | Clasificación anual de las zonas de baño como excelente, buena, suficiente, insuficiente o no clasificada. | 1:N | Integer. | ClasificacionZonaBaño_Enum: Clasificación de zonas de baño | N/A |

3.5 Zonas declaradas vulnerables en aplicación de las normas sobre protección de las aguas contra la contaminación producida por nitratos procedentes de fuentes agrarias.

En la siguiente tabla se describen los elementos que conforman la información específica de las zonas del tipo «Zonas declaradas vulnerables en aplicación de las normas sobre protección de las aguas contra la contaminación producida por nitratos procedentes de fuentes agrarias»:

Tabla 31: Descripción de los elementos que conforman la información específica de las zonas del tipo «Zonas declaradas vulnerables en aplicación de las normas sobre protección de las aguas contra la contaminación producida por nitratos procedentes de fuentes agrarias»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Aguas afectadas. | Aguas afectadas por la contaminación por nitratos de origen agrario. | 1:N | Ent. específica 3.5.1 Aguas afectadas. | N/A | N/A |
| N/A | Estaciones de control. | Código de las estaciones de control asociadas a la zona vulnerable (NID). | 1:N | Ent. común 3: Estación de control. | N/A | N/A |

Aguas afectadas

A continuación, se detallan los atributos de la entidad específica «Aguas afectadas»:

Tabla 32: Descripción de la entidad específica «Aguas afectadas»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Tipo agua afectada. | Tipo de agua afectada según el artículo 3.2 del RD 47/2022. | 1 | CharacterString (255). | N/A | N/A |

Estado de conservación

Adicionalmente a lo descrito en el punto 2.4, para este tipo de zonas protegidas se requieren los elementos relativos al estado de conservación descritos en la siguiente tabla:

Tabla 33: Descripción de los elementos adicionales del estado de conservación de las «Zonas vulnerables en aplicación de las normas sobre protección de las aguas contra la contaminación producida por nitratos procedentes de fuentes agrarias»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Concentración media anual. | Concentración media anual de nitratos. | 1 | Double. | N/A | N/A |
| N/A | Concentración media de invierno. | Concentración media de invierno de nitratos. | 1 | Double. | N/A | N/A |
| N/A | Concentración máxima registrada. | Concentración máxima registrada durante cada periodo cuatrienal de notificación a la Comisión europea. | 1 | Double. | N/A | N/A |
| N/A | Estado trófico. | Estado trófico según la clasificación del último periodo cuatrienal de notificación para el caso de aguas costeras, de transición, lagos, lagunas y embalses. | 1 | CharacterString (20). | N/A | N/A |

3.6 Zonas declaradas sensibles en aplicación de las normas sobre tratamiento de las aguas residuales urbanas.

En la siguiente tabla se describen los elementos que conforman la información específica de las zonas del tipo «Zonas declaradas sensibles en aplicación de las normas sobre tratamiento de las aguas residuales urbanas»:

Tabla 34: Descripción de los elementos que conforman la información específica de las zonas del tipo «Zonas declaradas sensibles en aplicación de las normas sobre tratamiento de las aguas residuales urbanas»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Criterio designación. | Identificación del criterio o criterios que justifican la declaración de la zona sensible y su información asociada. | 1:N | Ent. específica 3.6.1 Criterios de designación de zonas sensibles. | N/A | N/A |
| N/A | Aglomeraciones urbanas. | Aglomeraciones urbanas relacionadas con la zona sensible. | 1:N | CharacterString (50). | AUX_AAUU: Listado Aglomeraciones Urbanas | N/A |
| N/A | Nutriente. | Nutriente que debe ser reducido con un tratamiento adicional. | 1:N | CharacterString (50). | N/A | N/A |
| N/A | Fecha designación. | Fecha inicial de designación de la zona sensible. | 1 | DateTime. | N/A | N/A |
| N/A | Área de captación. | Área de captación de la zona sensible, siendo esta la subcuenca vertiente a la zona sensible hasta donde esta contribuye a la contaminación de la zona sensible y por tanto en la que se encuentran las aglomeraciones urbanas afectadas. | 1 | Ent. específica 3.7.2 Área de captación. | N/A | N/A |

Criterios de designación de zonas sensibles

A continuación, se detallan los atributos de la entidad específica «Criterios de designación de zonas sensibles»:

Tabla 35: Descripción de la entidad específica «Criterios de designación de zonas sensibles»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Criterio designación. | Identificación del criterio o criterios que justifican la declaración conforme a la definición que figura en el anexo II del Real Decreto 509/1996, de 15 de marzo. | 1 | CharacterString (255). | CriterioDesignacion_Enum: Criterios designación | N/A |
| N/A | Fecha inicio periodo carencia para el parámetro en la ZS. | Fecha del inicio del periodo de carencia para el parámetro señalado en «Criterio_designación». | 1 | DateTime. | N/A | N/A |
| N/A | Fecha fin periodo carencia para el parámetro en la ZS. | Fecha fin del periodo de carencia para el parámetro señalado en «Criterio_designación». Normalmente corresponde con la «Fecha_inicio_Periodo_Carencia» más 7 años. | 1 | DateTime. | N/A | N/A |

Área de captación de la zona sensible

A continuación, se detallan los atributos de la entidad específica «Área de captación de la zona sensible»:

Tabla 36: Descripción de la entidad específica «Área de captación de la zona sensible»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Código del área de captación. | Código identificador del área de captación de la zona sensible. | 1 | CharacterString (50). | N/A | N/A |
| N/A | Masas de agua incluidas en el área de captación. | Código europeo de la masa de agua reportado en aplicación de la DMA incluidas en el área de captación. | 1:N | CharacterString (42). | AUX_MASAS_DE_AGUA: Catálogo de masas de agua | N/A |

Estado de conservación

Adicionalmente a lo descrito en el punto 2.4, para este tipo de zonas protegidas se requieren los elementos relativos al estado de conservación descritos en la siguiente tabla:

Tabla 37: Descripción de los elementos adicionales del estado de conservación de las «Zonas declaradas sensibles en aplicación de las normas sobre tratamiento de las aguas residuales urbanas»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Concentración media anual. | Concentración media anual de nitratos. | 1 | Double. | N/A | N/A |
| N/A | Concentración media de invierno. | Concentración media de invierno de nitratos. | 1 | Double. | N/A | N/A |
| N/A | Concentración máxima registrada. | Concentración máxima registrada durante cada periodo cuatrienal de notificación a la Comisión europea. | 1 | Double. | N/A | N/A |
| N/A | Estado trófico. | Estado trófico según la clasificación del último periodo cuatrienal de notificación para el caso de aguas costeras, de transición, lagos, lagunas y embalses. | 1 | CharacterString (20). | N/A | N/A |

3.7 Zonas de protección de hábitats o especies.

En la siguiente tabla se describen los elementos que conforman la información específica de las zonas del tipo «Zonas de protección de hábitats o especies»:

Tabla 38: Descripción de los elementos que conforman la información específica de las zonas del tipo «Zonas de protección de hábitats o especies»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Subtipo. | Subtipo de la zona de Red Natura 2000. Indica si la zona protegida es un lugar de importancia comunitaria (LIC) o zona de especial conservación (ZEC) y/o zonas de especial protección para las aves (ZEPA). | 1 | CharacterString (20). | SubtipoRN2000_Enum: Subtipo RN2000 | N/A |
| N/A | Fecha primera designación. | Fecha de la primera designación de la zona como LIC o ZEPA. | 1 | DateTime. | N/A | N/A |
| N/A | Fecha propuesta LIC. | Fecha inicial de propuesta de la zona como LIC. | 0:1 | DateTime. | N/A | N/A |
| N/A | Fecha designación LIC. | Fecha de designación de la zona como LIC. | 0:1 | DateTime. | N/A | N/A |
| N/A | Fecha designación ZEC. | Fecha de designación de la zona como ZEC. | 0:1 | DateTime. | N/A | N/A |
| N/A | Fecha clasificación ZEPA. | Fecha de designación de la zona como ZEPA. | 0:1 | DateTime. | N/A | N/A |
| N/A | Hábitats. | Tipos de hábitat presentes en la zona vinculados con medio hídrico. | 1:N | CharacterString (4). | AUX_HABITATS_RN2000: Listado de hábitats | N/A |
| N/A | Especies. | Especies referidas en el artículo 4 de la Dir. 2009/147/EC y listado en el anexo II de la Dir. 92/43/EEC vinculadas con medio hídrico. | 1:N | CharacterString (255). | AUX_ESPECIESRN2000: Listado de especies | N/A |
| N/A | Enlace RN2000. | Enlace URL a la ficha de la Red Natura 2000 (http://natura2000.eea.europa.eu/Natura2000/SDF.aspx?site=CODE). | 1 | URL. | N/A | N/A |

Estado de conservación

Adicionalmente a lo descrito en el punto 2.4, para este tipo de zonas protegidas se requieren los elementos relativos al estado de conservación descritos en la siguiente tabla:

Tabla 39: Descripción de los elementos adicionales del estado de conservación de las «Zonas de protección de hábitats o especies»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Estado de conservación. | Información sobre el estado de conservación de cada espacio. Cuando esté disponible se presentará también de forma desagregada el estado de conservación de cada uno de los hábitats y especies ligadas al agua presentes en el espacio. | 1:N | CharacterString (255). | N/A | N/A |

3.8 Perímetros de protección de las aguas minerales y termales.

En la siguiente tabla se describen los elementos que conforman la información específica de las zonas del tipo «Perímetros de protección de las aguas minerales y termales»:

Tabla 40: Descripción de los elementos que conforman la información específica de las zonas del tipo «Perímetros de protección de las aguas minerales y termales»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Subtipo de zona. | Subtipo de la zona de protección de aguas minerales y termales según su declaración. | 1 | CharacterString (20). | SubtipoMineralTermal_Enum: Subtipos de zonas de protección en aguas minerales y termales | N/A |

3.9 Reservas hidrológicas.

En la siguiente tabla se describen los elementos que conforman la información específica de las zonas del tipo «Reservas hidrológicas»:

Tabla 41: Descripción de los elementos que conforman la información específica de las zonas del tipo «Reservas hidrológicas»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Grupo de reserva hidrológica. | Indica el grupo de reserva hidrológica según lo establecido en el Real Decreto 638/2016, de 9 de diciembre, que modifica el Reglamento del Dominio Público Hidráulico. | 1 | CharacterString (20). | GrupoReservaHidro_Enum: Grupos de reservas hidrológicas | N/A |
| N/A | Código Catálogo Nacional Reservas Hidrológicas. | Código de la zona en el Catálogo Nacional de Reservas Hidrológicas para el acceso a los datos del sistema. | 1 | CharacterString (20). | RNH_Enum: Listado de RNH del Catálogo Nacional de Reservas Naturales Hidrológicas | N/A |
| N/A | Link Catálogo Nacional Reservas Hidrológicas. | Link en el Catálogo Nacional Reservas Hidrológicas. | 1 | CharacterString (255). | N/A | N/A |

3.10 Humedales de importancia internacional incluidos en la lista del Convenio de Ramsar Así como las zonas húmedas incluidas en el Inventario Español de Zonas Húmedas.

Estado de conservación

Adicionalmente a lo descrito en el punto 2.4, para este tipo de zonas protegidas se requieren los elementos relativos al estado de conservación descritos en la siguiente tabla:

Tabla 42: Descripción de los elementos adicionales del estado de conservación de los «Humedales de importancia internacional incluidos en la lista del Convenio de Ramsar así como las zonas húmedas incluidas en el Inventario Español de Zonas Húmedas»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores o restricciones | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Superficie inundada. | Superficie inundada tanto máxima, como media y mínima en un periodo de tiempo que debe especificarse en cada caso. | 0:N | Double. | N/A | N/A |
| N/A | Superficie inundable. | Superficie inundable tanto máxima, como media y mínima en un periodo de tiempo que debe especificarse en cada caso. | 0:N | Double. | N/A | N/A |

3.11 Zonas de protección especial. Zonas, cuencas o tramos de cuencas, acuíferos o masas de agua protegidos al amparo de otros preceptos de la legislación ambiental y de protección de la naturaleza facilitados por las Administraciones Ambientales competentes.

En este bloque, la denominación «zonas de protección especial» que figura en la base de datos hace referencia al conjunto de las zonas definidas por el artículo 15: Zonas, cuencas o tramos de cuencas, acuíferos o masas de agua protegidos al amparo de otros preceptos de la legislación ambiental y de protección de la naturaleza facilitados por las administraciones ambientales competentes.

En la siguiente tabla se describen los elementos que conforman la información específica de las zonas del tipo «Zonas de protección especial: Zonas, cuencas o tramos de cuencas, acuíferos o masas de agua protegidos al amparo de otros preceptos de la legislación ambiental y de protección de la naturaleza»:

Tabla 43: Descripción de los elementos que conforman la información específica de las zonas del tipo «Zonas de protección especial: Zonas, cuencas o tramos de cuencas, acuíferos o masas de agua protegidos al amparo de otros preceptos de la legislación ambiental y de protección de la naturaleza»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Subtipo de zona. | El Real Decreto 1159/2021, de 28 de diciembre, por el que se modifica el Real Decreto 907/2007, de 6 de julio, por el que se aprueba el Reglamento de la Planificación Hidrológica, establece en su artículo 24.3.b que se incluirán en los registros de zonas protegidas, entre otras: Las zonas, cuencas o tramos de cuencas, acuíferos o masas de agua protegidos al amparo de otros preceptos de la legislación ambiental y de protección de la naturaleza facilitados por las administraciones ambientales competentes. En este campo se recoge la tipología de estas zonas. | 1 | CharacterString (255). | SubtipoProteccionEspecial_Enum: Lista de otros tipos de zonas protegidas de protección especial | N/A |

3.12 Áreas alrededor de los lechos de lagos, lagunas y embalses.

En la siguiente tabla se describen los elementos que conforman la información específica de las zonas del tipo «Áreas alrededor de los lechos de lagos, lagunas y embalses»:

Tabla 44: Descripción de los elementos que conforman la información específica de las zonas del tipo «Áreas alrededor de los lechos de lagos, lagunas y embalses»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Limitaciones de uso de suelo. | Información sobre las limitaciones de uso de suelo impuestas en cada zona. | 1:N | CharacterString (255). | N/A | N/A |
| Ley 43/2003 art. 13 | Monte de utilidad pública. | Montes incluidos en el Catálogo de Montes de Utilidad Pública. | 0:N | Ent. específica 3.12.1 Monte de utilidad pública. | N/A | N/A |

Montes de utilidad pública

A continuación, se detallan los atributos de la entidad específica «Montes de utilidad pública»:

Tabla 45: Descripción de la entidad específica «Montes de utilidad pública»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Código. | Código del monte en el Catálogo de Montes de Utilidad Pública. | 1 | CharacterString (100). | N/A | N/A |
| N/A | Nombre. | Nombre del monte en el Catálogo de Montes de Utilidad Pública. | 1 | CharacterString (255). | N/A | N/A |

3.13 Perímetros para la ordenación de las extracciones en masas de agua subterránea declaradas en riesgo de no alcanzar el buen estado cuantitativo o químico.

En la siguiente tabla se describen los elementos que conforman la información específica de las zonas del tipo «Perímetros para la ordenación de las extracciones en masas de agua subterránea declaradas en riesgo de no alcanzar el buen estado cuantitativo o químico»:

Tabla 46: Descripción de los elementos que conforman la información específica de las zonas del tipo «Perímetros para la ordenación de las extracciones en masas de agua subterránea declaradas en riesgo de no alcanzar el buen estado cuantitativo o químico»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Régimen de extracciones. | Información sobre el régimen de extracciones impuesto, Especificando al menos el volumen anual máximo a extraer, en su caso la modulación mensual. | 1 | Double. | N/A | N/A |
| N/A | Limitaciones de extracción. | Limitaciones de extracción desglosadas por tipo de uso. | 1:N | CharacterString (255). | AUX_Usos_Agua: Tipos de uso de agua | N/A |

3.14 Perímetros de protección para limitación de actuaciones en masas de agua subterránea declaradas en riesgo de no alcanzar el buen estado cuantitativo o químico.

En la siguiente tabla se describen los elementos que conforman la información específica de las zonas del tipo «Perímetros de protección para limitación de actuaciones en masas de agua subterránea declaradas en riesgo de no alcanzar el buen estado cuantitativo o químico»:

Tabla 47: Descripción de los elementos que conforman la información específica de las zonas del tipo «Perímetros de protección para limitación de actuaciones en masas de agua subterránea declaradas en riesgo de no alcanzar el buen estado cuantitativo o químico»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Limitaciones de actividades. | Información sobre limitaciones, al menos especificando las actividades que quedan sometidas a autorización y aquellas otras prohibidas. | 1:N | CharacterString (255). | TipoActuacionesMSBTRiesgo_Enum: Tipos de actuaciones | N/A |

4. Entidades comunes

En este bloque se recogen aquellas entidades, junto con la descripción de sus atributos, que se utilizan de forma común en diversos elementos del registro.

Entidad común 1. Legislación (Ec1)

A continuación, se detallan los atributos de la entidad común «Legislación»:

Tabla 48: Descripción de la entidad común «Legislación»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| RPH 24.2 | Identificador norma. | Código utilizado para identificar el instrumento legislativo. | 1 | Integer. | N/A | Anexo I.2.5 LegislationCitation |
| N/A N/A | Referencia. | Número del documento oficial utilizado para identificar inequívocamente el instrumento legislativo. | 1 | CharacterString (50). | N/A | Anexo I.2.5 LegislationCitation |
| RPH 24.2 | Abreviatura. | Nombre abreviado del instrumento legislativo. Número del documento oficial utilizado para identificar inequívocamente el instrumento legislativo. Ejemplo: 2000/60/EC para la Directiva Marco del Agua. | 1 | CharacterString (50). | N/A | Anexo I.2.5 LegislationCitation |
| N/A | Alias. | Alias del instrumento legislativo. | 1 | CharacterString (255). | N/A | N/A |
| RPH 24.2 | Título. | Título completo del instrumento legislativo. | 1 | CharacterString (1000). | N/A | Anexo I.2.6 OfficialJournalInformation |
| RPH 24.2 | Entrada vigor. | Fecha de entrada en vigor del instrumento legislativo. | 1 | DateTime. | N/A | Anexo I.2.5 LegislationCitation |
| RPH 24.2 | Derogación. | Fecha de derogación del instrumento legislativo. | 1 | DateTime. | N/A | Anexo I.2.5 LegislationCitation |
| RPH 24.2 | Nivel. | Nivel al que se ha adoptado el instrumento legislativo. | 1 | CharacterString (50). | NivelNormativo_Enum: Nivel Normativo | Anexo I.2.5 LegislationCitation |
| N/A | Cita del diario oficial. | Cita del diario oficial en el que se ha publicado el instrumento legislativo. | 1 | Ent. Comun 1.1: Información del diario oficial. | N/A | Anexo I.2.5 LegislationCitation |

Entidad común 1.1 Información del diario oficial

Tabla 49: Descripción de la entidad común «Información del diario oficial»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| RPH 24.2 | Referencia al diario oficial. | Referencia a la ubicación dentro del diario oficial en la que se ha publicado el instrumento legislativo. Comprende tres partes: –título del diario oficial– volumen y/o número de serie – número(s) de página. | 1 | CharacterString (1000). | N/A | Anexo I.2.6 OfficialJournalInformation |
| N/A | ISSN. | El número internacional normalizado de publicaciones seriadas (ISSN) es un número de ocho dígitos que identifica la publicación periódica en la que se ha publicado el instrumento legislativo. | 1 | CharacterString (10). | N/A | Anexo I.2.6 OfficialJournalInformation |
| N/A | ISBN. | El número internacional normalizado de libros (ISBN) es un número de nueve dígitos que identifica el libro en el que se ha publicado el instrumento legislativo. | 1 | CharacterString (10). | N/A | Anexo I.2.6 OfficialJournalInformation |
| RPH 24.2 | Boletín. | Enlace a una versión en línea del diario oficial. | 1 | CharacterString (255). | N/A | Anexo I.2.6 OfficialJournalInformation |

Entidad común 2. Localización geográfica

A continuación, se muestran los atributos que contiene la entidad común Localización Geográfica asociada a cualquier entidad del modelo con representación geográfica.

La entidad Localización Geográfica permite definir de forma completa la localización de cualquier objeto del modelo de datos del Registro de Zonas Protegidas. Para definir una localización es obligatorio establecer el SRID y la geometría, que podrá ser de tipo puntual, lineal o poligonal. Una entidad geográfica no podrá ser multitipo.

Tabla 50: Descripción de la entidad común «Localización geográfica»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Identificador Cartográfico. | Identificador cartográfico de cada elemento. | 0:1 | CharacterString (50). | N/A | N/A |
| N/A | Carácter Cartografía. | Carácter de la Cartografía. | 1 | CharacterString (50). | C: ECL03. Carácter de la Cartografía | N/A |
| N/A | Tipo Representación. | Tipo de representación de la entidad geográfica. | 1 | CharacterString (50). | C: ECL04. Representaciones | N/A |
| N/A | Sistema Referencia. | Sistema de referencia según EPSG. Sólo se admitirán entidades geográficas codificadas según las proyecciones determinadas por el Real Decreto 1071/2007. Esto es ETRS89 para la península y REGCAN95 para Canarias. | 1 | CharacterString (50). | C: ECL05. Sistemas de Referencia | N/A |
| N/A | Geometría. | Geometría que representa la localización y extensión espacial del objeto espacial. | 1 | GML. | N/A | Anexo III.11.2.1 y anexo I.9.1.1 geometry |

Entidad común 3. Estación de control

Tabla 51: Descripción de la entidad común «Estación de control»

| Fundamento jurídico | Elemento | Descripción | Cardinalidad | Tipo | Lista de valores | Inspire |
| --- | --- | --- | --- | --- | --- | --- |
| N/A | Código estación. | Identificador único de la estación en el registro. | 1 | CharacterString. | N/A | N/A |
| N/A | Código único europeo. | Código único europeo utilizado en los reportes oficiales a la Comisión Europea y AEMA. | 1 | CharacterString. | N/A | N/A |
| N/A | Código NABIA. | Código del punto de control en el sistema nacional de intercambio de información sobre el estado y calidad de las aguas continentales (NABIA). | 0:1 | CharacterString. | N/A | N/A |
| N/A | Código Local. | Código local del punto en los sistemas de información de la administración competente. | 0:1 | CharacterString. | N/A | N/A |
| N/A | Localización. | Información sobre la localización geográfica de la estación. | 1 | Ent. común 2: Localización Geográfica. |  | Anexo III.11.2.1 geometry |
| N/A | Masa de agua. | Masa de agua donde se localiza la estación de control. | 0:1 | CharacterString (20). | ECC04: Catálogo de masas de agua | N/A |

Tipos definidos en las normas europeas e internacionales

Los tipos comunes que se indican a continuación, utilizados en atributos o roles de asociación de tipos de objeto espacial o tipos de datos, se definen como sigue:

(1) Para los tipos Any, Angle, Area, Boolean, CharacterString, Date, DateTime, Decimal, Distance, Integer, Length, Measure, Number, Probability, Real, RecordType, Sign, UnitOfMeasure, Velocity y Volume, se aplicarán las definiciones que figuran en ISO/TS 19103:2005.

(2) Para los tipos DirectPosition, GM_Boundary, GM_Curve, GM_MultiCurve, GM_MultiSurface, GM_Object, GM_Point, GM_Primitive, GM_Solid, GM_Surface y GM_Tin, se aplicarán las definiciones que figuran en EN ISO 19107:2005.

(3) Para los tipos TM_Duration, TM_GeometricPrimitive, TM_Instant, TM_Object, TM_Period y TM_Position, se aplicarán las definiciones que figuran en EN ISO 19108:2005/AC:2008.

(4) Para el tipo GF_PropertyType, se aplicarán las definiciones que figuran en EN ISO 19109:2006.

(5) Para los tipos CI_Citation, CI_Date, CI_RoleCode, EX_Extent, EX_VerticalExtent, MD_Distributor, MD_Resolution y URL, se aplicarán las definiciones que figuran en EN ISO 19115:2005/AC:2008.

(6) Para el tipo CV_SequenceRule, se aplicarán las definiciones que figuran en EN ISO 19123:2007.

(7) Para los tipos AbstractFeature, Quantity y Sign, se aplicarán las definiciones que figuran en EN ISO 19136:2009.

(8) Para los tipos LocalisedCharacterString, PT_FreeText y URI, se aplicarán las definiciones que figuran en UNE-CEN ISO/TS 19139-1:2019.

(9) Para el tipo LC_LandCoverClassificationSystem, se aplicarán las definiciones que figuran en ISO 19144-2:2023.

(10) Para los tipos GFI_Feature, Location, NamedValue, OM_Observation, OM_Process, SamplingCoverageObservation, SF_SamplingCurve, SF_SamplingPoint, SF_SamplingSolid, SF_SamplingSurface y SF_SpatialSamplingFeature, se aplicarán las definiciones que figuran en ISO 19156:2011.

(11) Para los tipos Category, Quantity, QuantityRange y Time, se aplicarán las definiciones que figuran en Robin, Alexandre (ed.), OGC®SWE Common Data Model Encoding Standard, version 2.0.0, Open Geospatial Consortium, 2011.

(12) Para los tipos TimeValuePair y Timeseries, se aplicarán las definiciones que figuran en Taylor, Peter (ed.), OGC® WaterML 2.0: Part 1 – Timeseries, v2.0.0, Open Geospatial Consortium, 2012.

(13) Para los tipos CGI_LinearOrientation y CGI_PlanarOrientation, se aplicarán las definiciones que figuran en CGI Interoperability Working Group, Geoscience Markup Language (GeoSciML), version 3.0.0, Commission for the Management and Application of Geoscience Information (CGI) of the International Union of Geological Sciences, 2011.
