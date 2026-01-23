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

✔️ **Identificar los factores clave** que impulsan la deserción de clientes  
✔️ **Cuantificar el impacto** de cada variable en la tasa de deserción  
✔️ **Segmentar clientes** de alto riesgo para acciones preventivas  
✔️ **Proponer recomendaciones estratégicas** fundamentadas en datos  
✔️ **Establecer bases sólidas** para modelos predictivos de machine learning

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

### Descripción de archivos principales

- **TelecomX_LATAM.ipynb**: Contiene todo el análisis exploratorio, desde la carga de datos hasta las conclusiones finales
- **data/**: Carpeta con el dataset original en formato JSON (7,267 registros antes de ETL, 7,032 registros limpios)
- **Gráficos/**: Visualizaciones clave generadas durante el análisis
- **requirements.txt**: Lista de librerías necesarias con sus versiones específicas

---

## Ejemplos de visualizaciones

### 1. Distribución de Deserción
![Churn Distribution](https://github.com/EddersonPR/challenge-telecom-x/blob/main/Gr%C3%A1ficos/Distribuci%C3%B3n_desercion.png)
*Tasa general de deserción: 26.6% de los clientes abandonan el servicio*

### 2. Análisis de Antigüedad vs Deserción
![Tenure Analysis](https://github.com/EddersonPR/challenge-telecom-x/blob/main/Gr%C3%A1ficos/Antiguedad_Deserci%C3%B3n.png)
*El 53% de la deserción ocurre en los primeros 6 meses de servicio*

### 3. Impacto del Tipo de Contrato
![Contract Type](https://github.com/EddersonPR/challenge-telecom-x/blob/main/Gr%C3%A1ficos/TipoContrato_Deserci%C3%B3n.png)
*Contratos mensuales presentan 42.7% de deserción vs 11% en contratos anuales*

### 4. Servicio de Internet y Deserción
![Internet Service](https://github.com/EddersonPR/challenge-telecom-x/blob/main/Gr%C3%A1ficos/ServicioInternet_Deserci%C3%B3n.png)
*Clientes con fibra óptica tienen 41.9% de deserción*

### 5. Método de Pago
![Payment Method](https://github.com/EddersonPR/challenge-telecom-x/blob/main/Gr%C3%A1ficos/M%C3%A9todoPago_Deserci%C3%B3n.png)
*El cheque electrónico es el método con mayor tasa de abandono (45.3%)*

---

## Cómo ejecutar el proyecto

### Opción 1: Google Colab (Recomendado - No requiere instalación)

1. Haz clic en el siguiente enlace:  
   🔗 [Abrir Notebook en Google Colab](https://colab.research.google.com/github/EddersonPR/challenge-telecom-x/blob/main/TelecomX_LATAM.ipynb)

2. El notebook se abrirá directamente en tu navegador

3. Haz clic en **"Ejecutar todo"** en el menú `Runtime > Run all`

4. Todos los gráficos y análisis se generarán automáticamente

**Ventajas:**
- ✅ No necesitas instalar nada en tu computadora
- ✅ Funciona desde cualquier dispositivo con navegador
- ✅ Incluye GPU gratuita si necesitas procesamiento adicional

---

### Opción 2: Ejecución Local

#### Requisitos previos
- Python 3.8 o superior
- pip (gestor de paquetes de Python)
- Git (opcional, para clonar el repositorio)

#### Pasos de instalación

**1. Clona el repositorio**
```bash
git clone https://github.com/EddersonPR/challenge-telecom-x.git
cd challenge-telecom-x
```

**2. Crea un entorno virtual (recomendado)**
```bash
# En Windows
python -m venv venv
venv\Scripts\activate

# En Mac/Linux
python3 -m venv venv
source venv/bin/activate
```

**3. Instala las dependencias**
```bash
pip install -r requirements.txt
```

**4. Inicia Jupyter Notebook**
```bash
jupyter notebook TelecomX_LATAM.ipynb
```

**5. Ejecuta el análisis**
- El notebook se abrirá en tu navegador predeterminado
- Ejecuta las celdas secuencialmente con `Shift + Enter`
- O ejecuta todo el notebook con `Cell > Run All`

---

### Dependencias principales

```txt
pandas==2.0.3
numpy==1.24.3
matplotlib==3.7.2
seaborn==0.12.2
jupyter==1.0.0
requests==2.31.0
chardet==5.2.0
scipy==1.11.0
```

**Instalación manual de dependencias:**
```bash
pip install pandas numpy matplotlib seaborn jupyter requests chardet scipy
```

**Nota:** Los módulos `json` y `datetime` vienen incluidos con Python y no requieren instalación adicional.

---

### Solución de problemas comunes

**Problema:** `ModuleNotFoundError: No module named 'pandas'`  
**Solución:** Ejecuta `pip install pandas numpy matplotlib seaborn`

**Problema:** Jupyter no se inicia  
**Solución:** Verifica que el entorno virtual esté activado y ejecuta `pip install jupyter`

**Problema:** Error al cargar el dataset  
**Solución:** Verifica que el archivo `data/TelecomX_Data.json` exista en la ruta correcta

**Problema:** Error con `scipy.stats`  
**Solución:** Instala scipy con `pip install scipy==1.11.0`

---

## Tecnologías utilizadas

-  **Python 3.8+** – Lenguaje principal de análisis
-  **Pandas** – Manipulación y análisis de datos estructurados
-  **Matplotlib / Seaborn** – Visualización de datos y gráficos estadísticos
-  **NumPy** – Operaciones numéricas y estadísticas
-  **Jupyter Notebook** – Desarrollo interactivo del análisis
-  **Google Colab** – Ejecución en la nube sin instalación local
-  **Visual Studio Code** – Desarrollo y edición de código
-  **Git / GitHub** – Control de versiones y colaboración
-  **Requests** – Obtención de datos desde APIs
-  **Chardet** – Detección de codificación de archivos
-  **Scipy** – Análisis estadístico avanzado (correlación point-biserial)

---

## Recomendaciones estratégicas

### Acciones de corto plazo (operativas)

1. **Programa de onboarding intensivo** en los primeros 90 días
   - Llamadas proactivas de bienvenida
   - Tutoriales personalizados de servicios contratados
   - Verificación de satisfacción en días 7, 30 y 90

2. **Seguimiento proactivo** a clientes de fibra óptica
   - Monitoreo de calidad de servicio
   - Soporte técnico prioritario
   - Encuestas de satisfacción trimestrales

3. **Incentivos para migrar** de contrato mensual a anual
   - Descuentos del 15-20% en contratos anuales
   - Meses gratis por adelantado
   - Servicios premium sin costo adicional

4. **Promover métodos de pago automáticos**
   - Descuentos por pago con tarjeta o transferencia
   - Facilitar el cambio desde cheque electrónico
   - Recordatorios automáticos de vencimiento

---

###  Acciones de retención (mediano plazo)

**Sistema de alertas tempranas para clientes con:**
- Antigüedad < 6 meses
- Cargo mensual > $70
- Sin soporte técnico contratado
- Contrato próximo a vencer
- Historial de quejas o reclamos

**Programa de retención personalizado:**
- Ofertas exclusivas 30 días antes del vencimiento contractual
- Upgrades gratuitos de servicios
- Atención por ejecutivo dedicado para clientes de alto valor

---

