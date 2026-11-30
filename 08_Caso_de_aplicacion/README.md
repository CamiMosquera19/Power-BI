# 08_Caso_de_aplicacion - Modelo Semántico y Tablero Institucional ETITC

## Problemática Resuelta
Centralización y automatización del seguimiento de matrícula, retención estudiantil y rendimiento académico en la ETITC, eliminando latencias superiores a 4 horas manuales y aplicando protección de datos personales (Ley 1581 de 2012).

## Arquitectura Implementada
1. **Pipeline ETL (Power Query / Lenguaje M):** Extracción de fuentes CSV/Excel anonimizadas, deduplicación (`Table.Distinct`), tipado estricto (`Int64.Type`, `type date`), anulación de dinamización (`Unpivot`), combinaciones (`Table.NestedJoin`) y anexados (`Table.Combine`).
2. **Modelo Dimensional (Esquema en Estrella 1:N):**
   - **Tabla de Hechos:** `Fact_RendimientoAcademico` (`ID_Estudiante`, `ID_Programa`, `ID_Fecha`, `ID_Facultad`, `Promedio`, `Monto_Matricula`, `Retencion`).
   - **Tablas de Dimensiones:** `Dim_Calendario`, `Dim_Programa`, `Dim_Estudiante`, `Dim_Facultad`.
3. **Medidas Analíticas en Lenguaje DAX:**

4. Total_Estudiantes = COUNTROWS(Dim_Estudiante)
Total_Matriculas = SUM(Fact_RendimientoAcademico[Monto_Matricula])
Matriculas_YTD = TOTALYTD(SUM(Fact_RendimientoAcademico[Monto_Matricula]), Dim_Calendario[Fecha])
Tasa_Retencion = DIVIDE(CALCULATE(COUNTROWS(Fact_RendimientoAcademico), Fact_RendimientoAcademico[Retencion] = 1), [Total_Estudiantes], 0)

## Gobernanza y Seguridad RLS Dinámica (Rol_Decano_Facultad):

 - Dim_Facultad[Correo_Decano] = USERPRINCIPALNAME()
