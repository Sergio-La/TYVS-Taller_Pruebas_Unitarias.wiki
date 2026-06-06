### 2. Evidencias de Cobertura de Código (JaCoCo)

A través de la suite de pruebas unitarias automatizadas con JUnit 5, el proyecto alcanzó métricas de excelencia en el paquete de lógica de negocio, superando estrictamente el umbral del 75% exigido por la rúbrica:

* **Cobertura General de Instrucciones:** 96%
* **Cobertura de Ramas Lógicas (Branches):** 90%
* **Cobertura de Líneas:** ~94% (33 de 35 líneas cubiertas)

El 90% en la cobertura de ramas (*branches*) demuestra que la gran mayoría de las condiciones perimetrales (votantes fallecidos, menores de edad, edades inválidas superiores a 120 años y documentos duplicados) poseen un camino de prueba asociado que valida su comportamiento de forma aislada. Esto garantiza una alta robustez del dominio frente a fallos de regresión, con tan solo un camino lógico (1 de 10) pendiente por cubrir.

*(AQUÍ ARRASTRA O PEGA TU CAPTURA DE PANTALLA)*

*(AQUÍ ARRASTRA O PEGA TU CAPTURA DE PANTALLA)*
<img width="1359" height="239" alt="image" src="https://github.com/user-attachments/assets/1fd6a499-647e-4f17-acfa-0e309a860f06" />