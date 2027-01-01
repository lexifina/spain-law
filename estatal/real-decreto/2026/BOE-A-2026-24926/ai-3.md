## ANEXO III

## Requisitos mínimos de diseño, equipamiento, funcionamiento y seguridad para la conexión a la red exigibles a las instalaciones de demanda

1. Requisitos para el Sistema Eléctrico Peninsular Español

Los titulares de las instalaciones de demanda, con independencia de si se conectan a la red de transporte o a la red de distribución; de las instalaciones de distribución conectadas a la red de transporte, de las redes de distribución y de las instalaciones de demanda que ofrezcan servicios de respuesta de demanda en el SEPE a los que, conforme a lo establecido en el artículo 7 del presente real decreto, les resulte de aplicación lo dispuesto en este anexo, deberán cumplir con todos los requisitos técnicos exigidos en Reglamento (UE) 2016/1388 de la Comisión, de 17 de agosto de 2016, y sus desarrollos nacionales en el Real Decreto 647/2020, de 7 de julio, y en la Orden TED/749/2020, de 16 de julio, para el SEPE. No obstante, se considerarán las salvedades siguientes:

– Las instalaciones deberán cumplir con los requisitos indicados en los subapartados siguientes. Estos requisitos, según corresponda:

● Sustituyen o modifican requisitos semejantes establecidos en la citada normativa europea y desarrollos nacionales.

● Resultan adicionales a los mismos al quedarse fuera del ámbito del Reglamento (UE) 2016/1388 de la Comisión, de 17 de agosto de 2016, y revisten de un carácter esencial para asegurar el funcionamiento y la seguridad del SEPE.

Adicionalmente, las instalaciones de demanda estarán sujeta a la supervisión de la conformidad en la Norma Técnica de Supervisión correspondiente.

1.1 Requisitos de frecuencia.

1.1.1 Control de la potencia.

Este requisito será de aplicación a todas las categorías de las instalaciones de demanda.

En el caso de que la instalación disponga de algún control de la potencia absorbida de la red –de establecimiento, de limitación o de anti vertido si dispone de generación en autoconsumo sin excedentes para impedir que la instalación de demanda pueda inyectar potencia activa a la red–, dichos controles se diseñarán de forma que no impidan:

– Las inyecciones transitorias naturales –respuestas inerciales, electromagnéticas, etc.– de las máquinas eléctricas; y los incrementos de potencia de la emulación de inercia del módulo de parque eléctrico que, en su caso, pudiesen llegar a verter potencia a la red, independientemente del valor de las mismas.

– Los incrementos/decrementos de potencia acumulados derivados de la regulación potencia frecuencia –MRPF, MRPFL-O y MRPFL-U– mientras no se vierta potencia a la red. En tal caso, se debe saturar la respuesta de dicha regulación potencia frecuencia.

– El amortiguamiento de oscilaciones u otros controles incrementales de la potencia; y del módulo de generación de electricidad mientras no se vierta potencia a la red. En tal caso, se debe saturar la respuesta de dichos controles.

Para lograr el cometido anterior, las velocidades de respuesta de los controles de potencia de consumo deberán ser, en caso necesario, suficientemente lentas para no interferir con las respuestas rápidas del resto de controles, tanto de los servicios de respuesta de demanda en función de la frecuencia como de los controles dependientes de la frecuencia del módulo de generación de electricidad en autoconsumo.

1.1.2 Rangos de frecuencia.

Las instalaciones de demanda tipo NTD I, NTD II, RTD I y RTD II deberán disponer de una protección de desconexión por subfrecuencia. Los umbrales de frecuencia y temporizaciones de estas protecciones deberán ser ajustables y será el gestor de la red pertinente quien establezca los ajustes correspondientes en coordinación con el esquema de deslastres de cargas por subfrecuencia.

1.1.3 Modo regulación potencia frecuencia limitado en subfrecuencia en consumo (MRPFL-UC).

El presente requisito de conexión resultará de aplicación únicamente a las instalaciones de demanda NTD-II cuya conexión y puesta en servicio tengan lugar una vez transcurridos dos años desde la entrada en vigor del presente real decreto.

Las instalaciones de demanda tipo NTD-II regularán la potencia activa mediante uno de los dos métodos siguientes, debiendo ser la alternativa seleccionada comunicada al operador del sistema:

1. Si la demanda tiene capacidad de reducir o incrementar la potencia activa P mediante un control continuo, cumplirá los siguientes requisitos:

– Tener la capacidad de disminuir de forma automática la potencia activa –consumo– desde el valor de potencia activa inicial –Pref– hasta su nivel mínimo técnico de operación –Pmin-C– conforme a la Figura 17:

Figura 17: Reducción del consumo desde Pref a Pmin. La denominación –Pmax-C– corresponde a la capacidad máxima de importación

![imagen](https://www.boe.es/datos/imagenes/disp/2026/295/24926_17724409_17.png)

– La pendiente o estatismo –s– será parametrizable en el rango de 2% a 12%, y su valor por defecto será del 5%, salvo que el operador del sistema indique otro valor específico.

– Será posible seleccionar el umbral de frecuencia –fu– dentro del rango de 49,5 - 49,8 Hz –ambos valores incluidos–. Por defecto se ajustará en 49,8 Hz.

– Estas instalaciones deberán permanecer en este modo MPRFL-UC mientras la frecuencia permanezca por debajo del umbral de frecuencia establecido. Si la frecuencia se recupera, la instalación de demanda deberá seguir la misma característica de potencia-frecuencia hasta que vuelva a su valor inicial de potencia activa –Pref–.

– La instalación de demanda deberá desconectarse al alcanzar el nivel mínimo técnico de operación en consumo –Pmin-C– salvo indicación en contra del operador del sistema. En este caso, cuando la frecuencia supere el umbral de frecuencia establecido, se reanudará su operación normal con un retraso de menos de 5 minutos, salvo otra indicación del operador del sistema.

– La respuesta de la instalación de demanda durante la operación en modo MRPFL-UC debe ser estable, siendo no admisible una respuesta no amortiguada. El tiempo de respuesta(2) para el modo MRPFL-UC será menor o igual a 500 ms, incluyendo el tiempo de retraso inicial.

(2) Tiempo en el que se alcanza el 90% de la respuesta esperada.

Alternativamente, la reducción e incremento de potencia activa siguiendo la rampa establecida a través del estatismo propuesto podrá realizarse mediante desconexiones o reconexiones en escalones discretos. Los escalones, así como los tiempos de deslastre asociados a estos escalones, serán establecidos considerando las restricciones técnicas de la instalación de demanda y serán comunicados y acordados con el operador del sistema.

1.1.4 Capacidad de soportar derivadas temporales de la frecuencia.

Las instalaciones de demanda tipo NTD I, NTD II, RTD I y RTD II deberán ser capaces de permanecer conectadas a la red y de funcionar con las derivadas de frecuencia de hasta ±2,0 Hz/s, medidas en una ventana móvil máxima de 500 ms.

Sin perjuicio de lo indicado en el párrafo anterior, las instalaciones de demanda deberán ser capaces de permanecer conectadas a la red y continuar operando de manera estable a menos que hayan sido desconectadas por la actuación del esquema de deslastre de cargas por mínima frecuencia. La reconexión de la instalación de demanda se llevará a cabo según el procedimiento de operación correspondiente.

Las instalaciones de demanda deberán ser capaces de permanecer conectadas a la red y continuar operando de manera estable cuando la frecuencia del sistema permanezca dentro del rango de frecuencias especificado en la tabla correspondiente al artículo 1 del anexo II de la Orden TED/749/2020, de 16 de julio. Los esquemas de protección de la instalación de demanda serán compatibles con el requisito establecido en el primer párrafo.

1.2 Requisitos de tensión.

1.2.1 Capacidad de amortiguamiento de las oscilaciones de potencia.

Las instalaciones de demanda tipo NTD I, NTD II, RTD I y RTD II deberán disponer de un diseño de sus controles de forma que no contribuyan a desamortiguar las oscilaciones de potencia del sistema existentes en el punto de conexión entre 0,1 Hz y 1,5 Hz.

Voluntariamente, podrán tener la capacidad de contribuir al amortiguamiento de las oscilaciones de potencia del sistema. En tal caso, el principio de funcionamiento y los ajustes y parámetros de control serán acordados entre el operador del sistema y el propietario de la instalación de demanda.

1.2.2 No producción de oscilaciones adversas.

Las instalaciones de demanda tipo NTD I, NTD II, RTD I y RTD II no producirán oscilaciones adversas de la potencia activa y reactiva en el rango de frecuencia entre 0,1 Hz y 20 Hz, cuya amplitud supere:

– Para la potencia activa: el valor máximo entre el ± 0,5% de la Pmax-C y ± 500 kW.

– Para la potencia reactiva: el valor máximo entre el ± 0,5% de su capacidad reactiva máxima y ± 150 kVAr.

El operador del sistema podrá modificar los valores de amplitud antes mencionados si con los valores citados se producen situaciones de inestabilidad en el sistema que afecten a su seguridad.

1.3 Requisitos de robustez.

1.3.1 Capacidad fundamental para soportar huecos de tensión en caso de faltas equilibradas para cargas tipo NTD.

El perfil de tensión mínimo en el punto de conexión en función del tiempo que deberán ser capaces de soportar sin desconexión las instalaciones de demanda tipo NTD I y NTD II es el indicado en la Figura 18. Este perfil representa el límite inferior de la tensión en el punto de conexión, expresando su valor real respecto a su valor de referencia 1 pu, antes, durante y después de una falta.

Figura 18: Perfil fundamental de la capacidad para soportar huecos de tensión de las instalaciones de demanda tipo NTD-I y NTD-II para faltas equilibradas. El diagrama representa el límite inferior de un perfil de tensión frente a tiempo en el punto de conexión, expresando su valor real respecto a su valor de referencia 1 pu antes, durante y después de una falta

![imagen](https://www.boe.es/datos/imagenes/disp/2026/295/24926_17724409_18.png)

Se entenderá como no desconexión de la instalación de demanda durante el hueco de tensión que la instalación siga consumiendo potencia activa de la red, sin considerar las pérdidas de la instalación.

La instalación de demanda deberá continuar consumiendo potencia activa de la red; no obstante, si conforme a sus necesidades técnicas necesita reducir temporalmente el consumo de potencia activa, podrá hacerlo en función de la tensión en el punto de conexión (U) de la siguiente manera:

– Si 0,9 pu ≥ U ≥ Uumbral: podrá reducir el consumo de potencia activa de la red de manera que la variación del consumo en pu sea, como máximo, igual a la variación de tensión en pu, asegurando que la instalación continúe operando de forma estable.

– Si U < Uumbral: podrá reducir el consumo de potencia activa conforme a sus necesidades técnicas (permitiéndose el bloqueo de electrónica de potencia o técnica similar, en caso necesario), de forma que la instalación pueda seguir su operación estable durante el hueco.

La tensión umbral se establece en Uumbral = 0,7 pu.

1.3.2 Capacidad fundamental para soportar huecos de tensión en caso de faltas equilibradas para cargas tipo RTD.

El perfil de tensión mínimo en el punto de conexión en función del tiempo que deberán ser capaces de soportar sin desconexión las instalaciones de demanda tipo RTD II es el indicado en la Figura 19. Este perfil representa el límite inferior de la tensión en el punto de conexión, expresando su valor real respecto a su valor de referencia 1 pu, antes, durante y después de una falta.

Figura 19: Perfil fundamental de la capacidad para soportar huecos de tensión de las instalaciones de demanda tipo RTD-II para faltas equilibradas

![imagen](https://www.boe.es/datos/imagenes/disp/2026/295/24926_17724409_19.png)

Se entenderá como no desconexión durante el hueco de tensión el que la instalación de demanda siga consumiendo potencia activa de la red, sin considerar las pérdidas de la instalación.

La instalación de demanda deberá continuar consumiendo potencia activa de la red; no obstante, si conforme a sus necesidades técnicas necesita reducir temporalmente el consumo de potencia activa, podrá hacerlo en función de la tensión en el punto de conexión (U) de la manera siguiente:

– Si 0,9 pu ≥ U ≥ 0,5 pu: podrá reducir el consumo de potencia activa conforme a sus necesidades técnicas, de forma que la instalación pueda seguir su operación estable durante el hueco.

1.3.3 Capacidad avanzada para soportar huecos de tensión en caso de faltas equilibradas para cargas tipo NTD.

El presente requisito de conexión resultará de aplicación únicamente a las instalaciones de demanda NTD-I y NTD-II cuya conexión y puesta en servicio tengan lugar una vez transcurridos dos años desde la entrada en vigor del presente real decreto.

El perfil de tensión mínimo en el punto de conexión en función del tiempo que deberán ser capaces de soportar sin desconexión las instalaciones de demanda tipo NTD I y NTD II es el indicado en la Figura 18. Este perfil representa el límite inferior de la tensión en el punto de conexión, expresando su valor real respecto a su valor de referencia 1 pu, antes, durante y después de una falta.

Se entenderá como no desconexión de la instalación de demanda durante el hueco de tensión que la instalación siga consumiendo potencia activa de la red, sin considerar las pérdidas de la instalación.

La instalación de demanda deberá continuar consumiendo potencia activa de la red; no obstante, si conforme a sus necesidades técnicas necesita reducir temporalmente el consumo de potencia activa de la red, podrá hacerlo de manera análoga a la establecida en el capítulo 1.3.1 del presente anexo pero considerando como tensión umbral Uumbral = 0,3 pu como valor de referencia. En el caso de que existan limitaciones técnicas que no permitan alcanzar Uumbral = 0,3 pu, se acordará un valor de referencia con el gestor de la red pertinente, en coordinación con el OS.

1.3.4 Capacidad avanzada para soportar huecos de tensión en caso de faltas equilibradas para cargas tipo RTD.

El presente requisito de conexión resultará de aplicación únicamente a las instalaciones de demanda RTD-II cuya conexión y puesta en servicio tengan lugar una vez transcurridos dos años desde la entrada en vigor del presente real decreto.

El perfil de tensión mínimo en el punto de conexión en función del tiempo que deberán ser capaces de soportar sin desconexión las instalaciones de demanda tipo RTD II es el indicado en la Figura 20. Este perfil representa el límite inferior de la tensión en el punto de conexión, expresando su valor real respecto a su valor de referencia 1 pu, antes, durante y después de una falta.

Figura 20: Perfil avanzado de la capacidad para soportar huecos de tensión de las instalaciones de demanda tipo RTD II para faltas equilibradas

![imagen](https://www.boe.es/datos/imagenes/disp/2026/295/24926_17724409_20.png)

Se entenderá como no desconexión durante el hueco de tensión el que la instalación de demanda siga consumiendo potencia activa de la red, sin considerar las pérdidas de la instalación.

La instalación de demanda deberá continuar consumiendo potencia activa de la red; no obstante, si conforme a sus necesidades técnicas necesita reducir temporalmente el consumo de potencia activa, podrá hacerlo en función de la tensión en el punto de conexión (U) de la manera siguiente:

– Si 0,9 pu ≥ U ≥ 0,15 pu: podrá reducir el consumo de potencia activa de la red. El procedimiento para llevar a cabo dicha reducción será acordada con el gestor de la red pertinente, en coordinación con el operador del sistema.

1.3.5 Capacidad para soportar huecos de tensión en caso de faltas desequilibradas.

En el caso de faltas desequilibradas, el perfil de tensión mínimo en función del tiempo que deben ser capaces de soportar sin desconexión las instalaciones de demanda será el siguiente:

– En el caso de cortocircuitos bifásicos a tierra o monofásicos, aplicará el perfil correspondiente de la capacidad de soportar huecos de tensión sin desconexión para faltas equilibradas a la menor de las tensiones fase-fase o fase-tierra.

– En el caso de cortocircuitos bifásicos aislados de tierra, aplicará el perfil correspondiente de la capacidad para soportar huecos de tensión sin desconexión para faltas equilibradas a la menor de las tensiones fase-fase.

– En el caso de que la red a la que se conecta la instalación de demanda disponga de neutro, se podrá utilizar como referencia dicho neutro en lugar de la tierra a efectos del presente requisito.

1.3.6 Capacidad para contribuir a la recuperación de la potencia activa consumida después de una falta.

Las instalaciones de demanda tipo NTD I y NTD II deberán recuperar la potencia activa consumida previa a una perturbación tan pronto como sea posible, al objeto de mantener la estabilidad del sistema. En este sentido, no aplicarán ninguna lógica de control o estrategia de comportamiento que conlleve una disminución o retraso de la respuesta en potencia de la instalación de demanda durante la perturbación, sino que:

– Cuando la tensión residual en el punto de conexión supere 0,9 pu, la instalación de demanda deberá alcanzar, en un tiempo inferior a 500 ms. un valor comprendido entre el 85% y el 110% de la potencia activa consumida previa a la perturbación.

– En el caso de que la respuesta en potencia activa sea oscilante, se considerará la línea de tendencia de la componente no oscilatoria de la potencia activa con posterioridad al despeje de la falta. La oscilación deberá presentar un amortiguamiento mayor del 10%.

1.3.7 Capacidad para sobretensiones temporales.

El presente requisito de conexión resultará de aplicación únicamente a las instalaciones de demanda NTD I, NTD II y RDT II cuya conexión y puesta en servicio tengan lugar una vez transcurridos dos años desde la entrada en vigor del presente real decreto.

Las instalaciones de demanda tipo NTD I, NTD II y RTD II deberán ser capaces de permanecer conectadas a la red y seguir funcionando de forma estable ante sobretensiones –tensión eficaz a tierra en el punto de conexión–, en una o en todas las fases, de acuerdo con la Figura 21. A este respecto, y a los efectos de la pertinente protección de las instalaciones, se deberá tener en cuenta que en el sistema eléctrico podrían aparecer sobretensiones superiores a 1,20 pu.

Figura 21: Perfil de la capacidad para soportar sobretensiones temporales de las instalaciones de demanda

![imagen](https://www.boe.es/datos/imagenes/disp/2026/295/24926_17724409_21.png)

Vmax: Mayor tensión admisible considerada en los rangos de tensión y tiempos mínimos que deben soportar las instalaciones sin desconectarse.

De acuerdo con lo establecido en la Orden TED/749/2020, de 16 de julio, los valores Vmax para los diferentes rangos de tensión serán los siguientes:

– Para tensiones base mayores o iguales a 110 kV y menores de 300 kV, 1,15 pu.

– Para tensiones base mayores o iguales a 300 kV y menores o iguales a 400 kV, 1,1 pu.

1.4 Requisitos de gestión del sistema.

1.4.1 Limitación a las rampas de subida y bajada de la potencia activa.

El presente requisito de conexión resultará de aplicación únicamente a las instalaciones de demanda tipo NTD II y RTD II cuya conexión y puesta en servicio tengan lugar una vez transcurridos dos años desde la entrada en vigor del presente real decreto.

La limitación de las rampas de subida y bajada de potencia activa se establecerá mediante resolución de la persona titular de la Dirección General de Política Energética y Minas. Hasta que la resolución produzca efectos, la rampa máxima de potencia activa estará limitada a 100 MW/min.

No obstante, las instalaciones de demanda podrán solicitar la aplicación de un valor superior al establecido con carácter general cuando sus características técnicas así lo justifiquen, mediante la presentación ante el operador del sistema de la correspondiente documentación justificativa elaborada conforme a las directrices que este determine. La aplicación de dicho valor requerirá la aprobación previa del operador del sistema.

Asimismo, una vez establecido el valor máximo admisible de la rampa de potencia activa, este podrá ser reducido mediante resolución de la persona titular de la Dirección General de Política Energética y Minas. El valor resultante será de aplicación a las instalaciones que se conecten y pongan en servicio transcurridos doce meses desde la publicación de dicha resolución.

En la medida de lo posible, las variaciones de potencia en régimen permanente deberán desarrollarse de forma continua, progresiva y sostenida, de conformidad con la limitación establecida, y verificarse en los intervalos máximos que determine el operador del sistema, evitando transiciones bruscas que puedan comprometer la estabilidad del sistema.

Las limitaciones de rampa previstas en este apartado no serán de aplicación a las variaciones de potencia activa derivadas de la actuación del modo MRPFL-UC en respuesta a desviaciones de frecuencia, ni a las actuaciones de las instalaciones habilitadas para la prestación de servicios de gestión activa de la demanda o de reducción automática de potencia, de conformidad con los procedimientos de operación que resulten de aplicación.

2. Requisitos para las instalaciones del Sistema Eléctrico No Peninsular

Los titulares de las instalaciones de demanda, con independencia de si se conectan a la red de transporte o a la red de distribución; de las instalaciones de distribución conectadas a la red de transporte, de las redes de distribución y de las instalaciones de demanda que ofrezcan servicios de respuesta de demanda en el SENP a los que, conforme a lo establecido en el artículo 7 del presente real decreto, les resulte de aplicación lo dispuesto en este anexo, deberán cumplir con todos los requisitos técnicos exigidos en Reglamento (UE) 2016/1388 de la Comisión, de 17 de agosto de 2016, y sus desarrollos nacionales en el Real Decreto 647/2020, de 7 de julio, y en la Orden TED/749/2020, de 16 de julio, para el SEPE. No obstante, se considerarán las salvedades siguientes:

– Las referencias a procedimientos de operación se entenderán sustituidas por referencias a los procedimientos de operación equivalentes del SENP en su caso.

– Con carácter general, se tendrá en cuenta que toda referencia al nivel de tensión nominal de 110 kV del Reglamento (UE) 2016/1388 de la Comisión, de 17 de agosto de 2016, y sus desarrollos en el Real Decreto 647/2020, de 7 de julio, y en la Orden TED/749/2020, de 16 de julio, será considerada como referida a 66 kV a los efectos de la aplicación de cualquier requisito a las instalaciones del SENP.

– Las instalaciones deberán cumplir con los requisitos indicados en los subapartados siguientes. Estos requisitos, según corresponda:

● Sustituyen o modifican requisitos semejantes establecidos en la citada normativa europea y desarrollos nacionales.

● Resultan adicionales a los mismos al quedarse fuera del ámbito del Reglamento (UE) 2016/1388 de la Comisión, de 17 de agosto de 2016, y revisten de un carácter esencial para asegurar el funcionamiento y la seguridad del SENP.

Adicionalmente, las instalaciones de demanda estarán sujetas a la supervisión de la conformidad en la Norma Técnica de Supervisión correspondiente.

A aquellos sistemas eléctricos que, de conformidad con el procedimiento de operación SENP 15, tengan la consideración de sistemas de tamaño reducido, podrá requerírseles que las instalaciones demanda con capacidad máxima de importación Pmax-C igual o superior a 1 MW cumplan, total o parcialmente, los requisitos mínimos de diseño y las capacidades técnicas establecidos en el presente capítulo, con independencia de su tipología.

En tal caso, la Dirección General de Política Energética y Minas, a propuesta del operador del sistema, determinará mediante resolución la aplicación de los requisitos y su alcance específico, atendiendo a las características de la instalación y a su incidencia sobre la seguridad, estabilidad y operación del correspondiente sistema eléctrico.

2.1 Requisitos de frecuencia.

2.1.1 Control de frecuencia.

En el caso de que la instalación disponga de algún control de la potencia activa absorbida de la red –de establecimiento, de limitación o de anti vertido si dispone de generación en autoconsumo sin excedentes para impedir que la instalación de demanda pueda inyectar potencia activa a la red–, cumplirán los mismos requisitos de diseño establecidos a estos efectos en el apartado 1.1.1 del presente anexo para las instalaciones correspondientes del SEPE.

2.1.2 Rangos de frecuencia.

Los rangos de frecuencia y periodos de tiempo dentro de los cuales los titulares de las instalaciones de demanda, de las instalaciones de distribución conectadas a la red de transporte y de las redes de distribución en el SENP a los que, de acuerdo con lo establecido en el artículo 2 del presente real decreto, les resulte de aplicación lo dispuesto en el presente anexo, deberán ser capaces de permanecer conectadas a la red y funcionar sin daños se establecen en la Tabla 8:

Tabla 8: Rangos de frecuencia y periodos de tiempo dentro de los cuales las instalaciones de demanda conectadas a la red de transporte, las instalaciones de distribución conectadas a la red de transporte y las redes de distribución deben ser capaces de permanecer conectadas a la red y funcionar sin daños

| Zona | Rango de frecuencias | Periodo de tiempo de funcionamiento |
| --- | --- | --- |
| Sistemas Eléctricos No Peninsulares –SENP– | 47,0 Hz – 47,5 Hz | 3 segundos |
| 47,5 Hz – 48,0 Hz | 1 hora |
| 48,0 Hz – 51,0 Hz | Ilimitado |
| 51,0 Hz – 52,0 Hz | 1 hora |

Asimismo, los valores combinados de tensión-frecuencia que deberán ser capaces de soportar las instalaciones de demanda y las de distribución conectadas a la red de transporte, en el caso de que la tensión nominal del punto de conexión sea igual o mayor a 66 kV, serán los indicados en la Figura 22.

Figura 22: Valores combinados de tensión-frecuencia que deberán ser capaces de soportar las instalaciones de distribución conectadas a la red de transporte, en el caso de que la tensión nominal del punto de conexión sea igual o mayor a 66 kV

![imagen](https://www.boe.es/datos/imagenes/disp/2026/295/24926_17724409_22.png)

Las instalaciones de demanda tipo NTD I, NTD II, RTD I y RTD II, deberán disponer de una protección de desconexión por subfrecuencia. Los umbrales de frecuencia y temporizaciones de estas protecciones deberán ser ajustables y será el operador del sistema quien establezca los ajustes correspondientes coordinando con los deslastres de cargas por subfrecuencia.

2.1.3 Modo regulación potencia frecuencia limitado en subfrecuencia en consumo –MRPFL-UC–.

El presente requisito de conexión resultará de aplicación únicamente a las instalaciones de demanda NTD II cuya conexión y puesta en servicio tengan lugar una vez transcurridos dos años desde la entrada en vigor del presente real decreto.

Las instalaciones de tipo NTD II deberán cumplir los mismos requisitos de diseño para el modo regulación potencia frecuencia limitado en subfrecuencia en consumo establecidos a estos efectos en el apartado 1.1.3 del presente anexo para las instalaciones de demanda correspondientes del SEPE, con la salvedad de que el valor por defecto de la pendiente o estatismo –s– será del 4%, salvo que el operador del sistema indique otro valor específico.

2.1.4 Capacidad de soportar derivadas temporales de la frecuencia.

Las instalaciones de demanda tipo NTD I, NTD II, RTD I y RTD II serán capaces de permanecer conectadas a la red y de funcionar con las derivadas de frecuencia de hasta ±2,0 Hz/s, medidas en una ventana móvil máxima de 750 ms.

Sin perjuicio del párrafo anterior, las instalaciones de demanda deberán ser capaces de permanecer conectadas a la red y continuar operando de manera estable a menos que hayan sido desconectadas por la actuación del esquema de deslastre de cargas por mínima frecuencia. La reconexión de la instalación de demanda se llevará a cabo según el procedimiento de operación correspondiente.

2.1.5 Calidad de suministro.

Se considerará que las instalaciones de demanda con conexión a la red de distribución tienen afección significativa a efectos de calidad de onda si están conectadas a un nivel de tensión con transformación directa a la red de transporte y cuya potencia asociada a los derechos de extensión sea igual o superior a 5 MW.

2.2 Requisitos de tensión.

2.2.1 Capacidad de amortiguación de las oscilaciones de potencia.

Las instalaciones de demanda tipo NTD I, NTD II, RTD I y RTD II deberán disponer de un diseño de todos sus controles tal que no contribuyan a desamortiguar las oscilaciones de potencia del sistema existentes en el punto de conexión entre los valores de frecuencia que se determinen mediante resolución de la persona titular de la Dirección General de Política Energética y Minas. Hasta que dicha resolución produzca efectos, el diseño de los controles deberá garantizar que las citadas instalaciones de demanda no contribuirán a desamortiguar las oscilaciones de potencia del sistema entre 0,1 Hz y 2,5 Hz.

Voluntariamente, podrán tener la capacidad de contribuir al amortiguamiento de las oscilaciones de potencia del sistema. En su caso, el principio de funcionamiento y los ajustes y parámetros de control serán acordados entre el operador del sistema y el propietario de la instalación de demanda.

No obstante lo dispuesto en el presente apartado, la Dirección General de Política Energética y Minas, a propuesta del operador del sistema, podrá establecer mediante resolución valores diferentes por subsistema eléctrico.

2.2.2 No producción de oscilaciones adversas.

Las instalaciones de demanda tipo NTD I, NTD II, RTD I y RTD II deberán cumplir los mismos requisitos relativos a oscilaciones adversas establecidos a estos efectos en el apartado 1.2.2 del presente anexo para las instalaciones de demanda correspondientes del SEPE.

2.3 Requisitos de robustez.

2.3.1 Capacidad para soportar huecos de tensión en caso de faltas equilibradas.

Las instalaciones de demanda del SENP que se encuentren conectadas y puestas en servicio a la entrada en vigor del presente real decreto o que se conecten y pongan en servicio en los dos años siguientes:

– Si son tipo NTD-I o NTD-II, deberán cumplir el requisito sobre la capacidad fundamental para soportar huecos de tensión en caso de faltas equilibradas para cargas tipo NTD establecido en el apartado 1.3.1 del presente anexo.

– Si son tipo RTD-II, deberán cumplir el requisito sobre la capacidad fundamental para soportar huecos de tensión en caso de faltas equilibradas para cargas tipo RTD establecido en el apartado 1.3.2 del presente anexo.

Por su parte, las instalaciones de demanda del SENP cuya conexión y puesta en servicio tengan lugar una vez transcurridos dos años desde la entrada en vigor del presente real decreto:

– Si son tipo NTD-I o NTD-II, deberán cumplir el requisito sobre la capacidad avanzada para soportar huecos de tensión en caso de faltas equilibradas para cargas tipo NTD establecido en el apartado 1.3.3 del presente anexo.

– Si son tipo RTD-II, deberán cumplir el requisito sobre la capacidad avanzada para soportar huecos de tensión en caso de faltas equilibradas para cargas tipo RTD establecido en el apartado 1.3.4 del presente anexo.

2.3.2 Capacidad para soportar huecos de tensión en caso de faltas desequilibradas.

Las instalaciones de demanda a las que resulten de aplicación los requisitos establecidos en el apartado 2.3.1, deberán cumplir las especificidades relativas a la capacidad para soportar huecos de tensión en caso de faltas desequilibradas establecidos a estos efectos en el apartado 1.3.5 del presente anexo para las instalaciones de demanda correspondientes del SEPE.

2.3.3 Capacidad para contribuir a la recuperación de la potencia activa consumida después de una falta.

Las instalaciones de demanda tipo NTD I y NTD II deberán cumplir los mismos requisitos de diseño establecidos a estos efectos en el apartado 1.3.6 del presente anexo para las instalaciones de demanda correspondientes del SEPE.

2.3.4 Capacidad para sobretensiones temporales.

El presente requisito de conexión resultará de aplicación únicamente a las instalaciones de demanda NTD I, NTD II y RTD II cuya conexión y puesta en servicio tengan lugar una vez transcurridos dos años desde la entrada en vigor del presente real decreto.

Las instalaciones de demanda tipo NTD I, NTD II y RDT II deberán ser capaces de permanecer conectadas a la red y seguir funcionando de forma estable ante sobretensiones –tensión eficaz a tierra en el punto de conexión–, en una o en todas las fases, de acuerdo con la Figura 23. A este respecto, y a los efectos de la pertinente protección de las instalaciones, se deberá tener en cuenta que en el sistema eléctrico podrían aparecer sobretensiones superiores a 1,25 pu.

Figura 23: Perfil de la capacidad para soportar sobretensiones temporales de las instalaciones de demanda

![imagen](https://www.boe.es/datos/imagenes/disp/2026/295/24926_17724409_23.png)

Vmax: Mayor tensión admisible considerada en los rangos de tensión y tiempos mínimos que debe soportar sin desconectar –1,15 pu para una tensión base mayor o igual a 66kV–.

2.4 Requisitos de gestión del sistema.

2.4.1 Limitación a las rampas de subida y bajada de la potencia activa.

El presente requisito de conexión resultará de aplicación únicamente a las instalaciones de demanda tipo NTD II y RTD II cuya conexión y puesta en servicio tengan lugar una vez transcurridos dos años desde la entrada en vigor del presente real decreto.

En relación con la limitación a las rampas de subida y bajada de la potencia activa las instalaciones de demanda tipo NTD II y RTD II, éstas deberán cumplir los mismos requisitos de diseño establecidos a estos efectos en el apartado 1.4.1 del presente anexo para las instalaciones de demanda correspondientes del SEPE, con las siguientes salvedades:

– La rampa máxima de potencia activa estará limitada al valor establecido por el operador del sistema en rangos de 1 minuto. Las variaciones de potencia, en régimen permanente, deberán desarrollarse de forma progresiva y sostenida, conforme a la limitación establecida y deberán ser verificadas en intervalos máximos de 1 minuto, evitando transiciones abruptas que puedan comprometer la estabilidad del sistema.
