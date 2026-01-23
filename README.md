# Telecom X Latam - Análisis de Deserción de Clientes

Análisis exploratorio de datos (EDA) sobre **deserción de clientes en Telecom X Latam**. Este proyecto busca comprender los factores que impulsan la deserción y generar insights accionables para:

- Reducir la tasa de abandono
- Priorizar segmentos de alto riesgo
- Sentar las bases para modelos predictivos de deserción

---------------------

## Descripción

**Telecom X **  es una empresa de telecomunicaciones y está enfrentando un alto índice de evasión de clientes y aún no han identificado el problema de esta evasión. Para ello, te han proporcionado algunos datos en los que se debe buscar, tratar y realizar un análisis exploratorio para, una vez limpiados estos datos, poder proporcionárselos al equipo de ciencia de datos. De esta manera, podrán realizar un análisis predictivo y determinar de dónde proviene esta evasión de clientes.

Derivado de lo anterior, el análisis identifica patrones claros de deserción relacionados con:

- Experiencia temprana del cliente (primeros 6 meses críticos)
- Tipo de contrato y método de pago
- Servicios contratados (especialmente fibra óptica)
- Perfil demográfico y comportamiento de uso

A partir de estos hallazgos, el equipo de Data Science puede desarrollar **modelos predictivos** y **estrategias de retención** basadas en evidencia.

---

## Objetivo

 **Identificar los factores clave** que impulsan la deserción de clientes  
 **Cuantificar el impacto** de cada variable en la tasa de deserción  
 **Segmentar clientes** de alto riesgo para acciones preventivas  
 **Proponer recomendaciones estratégicas** fundamentadas en datos  
 **Establecer bases sólidas** para modelos predictivos de machine learning

---

## Principales hallazgos

### Tasa de deserción global: **26.6%**

### Momento crítico
- **53% de la deserción** ocurre en los primeros **6 meses**
- La antigüedad muestra correlación negativa moderada con el abandono
- Superar los 6 meses aumenta en mayor medida la probabilidad de permanencia

### Perfil de alto riesgo
| Factor | Tasa de Deserción |
|--------|-------------------|
| Contrato mensual | 42.7% |
| Fibra óptica | 41.9% |
| Adultos mayores | 41.7% |
| Cheque electrónico | 45.3% |
| Sin soporte técnico | 2.7x mayor |

### Impacto financiero
- La deserción afecta **desproporcionadamente** a clientes de alto cargo mensual
- Mediana de cargo: **$80** (desertores) vs **$63** (no desertores)
- El abandono temprano de clientes premium representa el **mayor riesgo** para ingresos

### Insight clave
> La deserción **no es aleatoria**: responde a patrones claros de experiencia temprana, tipo de contrato y composición del servicio.

---

## Estructura del proyecto

```
challenge-telecom-x/
│
├── TelecomX_LATAM.ipynb       # Notebook principal con el análisis completo
├── data/
│   └── TelecomX_Data.json     # Dataset original (7,267 registros → 7,032 después de ETL)
├── Gráficos/                  # Visualizaciones generadas durante el análisis
│   ├── Distribución_desercion.png
│   ├── Antiguedad_Deserción.png
│   ├── TipoContrato_Deserción.png
│   ├── ServicioInternet_Deserción.png
│   └── MétodoPago_Deserción.png
├── README.md                  # Documentación del proyecto
└── requirements.txt           # Dependencias de Python
```

### Ejecución en Colab
- Debes cargar el archivo .json para que corran todos los códigos ya que google Colab solo almacena temporalmente el archivo "TelecomX_Data.json"
  (disponible en este repositorio)

#### Requisitos previos
- Python 3.8 o superior
- pip (gestor de paquetes de Python)
- Git (opcional, para clonar el repositorio)

---

