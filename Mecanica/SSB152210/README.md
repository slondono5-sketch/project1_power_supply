# Ensamble de la fuente con la Takachi SSB152210

Descarga [Fuente_SSB152210_STEP.zip](Fuente_SSB152210_STEP.zip), extrae el STEP e impórtalo en Autodesk Fusion. Oculta la tapa para inspeccionar la placa y sus soportes. El modelo usa milímetros.

| Comprobación | Resultado nominal |
|---|---|
| Caja | SSB152210, 150 × 220 × 100 mm. Abertura de 110,5 × 200,5 mm |
| Contorno de la PCB | 109,66 × 198,51 mm. Centrada, quedan 0,42 mm por lado y 1,00 mm por extremo al introducirla |
| Fijación | Diez centros coincidentes. Cinco centros por fila, a intervalos de 24 mm y con 186 mm entre filas |
| Montaje propuesto | Cuatro separadores de 30 mm en los centros exteriores. Cara inferior de la PCB a 40 mm de la base exterior |
| Margen inferior | 15,31 mm entre el punto más bajo de RV100 y el fondo interior modelado |
| Margen superior | 16,09 mm según la altura útil de catálogo: 87,6 mm menos 30 mm de separador, 1,51 mm de placa y 40 mm de condensador |

El chequeo geométrico no detectó solapamientos de volumen entre la PCB equipada y la carcasa, los soportes Z, los separadores o la tapa y sus tornillos. Los agujeros de aproximadamente Ø4,13 mm en la PCB requieren adaptar la fijación M5 de la caja. Los cuatro separadores representan una propuesta M5–M3 cuyo largo de rosca y disponibilidad deben verificarse.

La caja se reconstruyó a partir del plano oficial. Los pliegues y la tornillería son simplificados. Los seis condensadores C100–C105 se representan por cilindros nominales de Ø25 × 40 mm. La comprobación cubre la geometría incluida. El cableado, los disipadores externos y el transformador requieren una revisión adicional si se instalan en el gabinete.

- [Plano de Takachi SSB152210](https://www.takachi-enclosure.com/assets/attachments/images/SSB152210.pdf)
- [PCB V1R0 en Altium](../../PCB/Trunk/Main_PCB_V1R0_XXXXXX.PcbDoc)
- [Ficha Vishay de C100–C105, referencia MAL225638472E3](https://www.vishay.com/docs/28410/256pmg-si.pdf)
