# SOF-IA - Agente de Investigación Inteligente

## Descripción
SOF-IA es un agente de investigación inteligente que utiliza LangChain, Google Gemini 2.0 Flash y búsquedas en internet para generar informes detallados.

## Características
- ✅ Búsquedas en tiempo real con Tavily
- ✅ Procesamiento con Gemini 2.0 Flash
- ✅ Interfaz web con Streamlit
- ✅ Generación de informes detallados
- ✅ Multi-agente con LangGraph

## Instalación
1. Clonar el repositorio
2. Crear entorno virtual: `python -m venv venv`
3. Activar entorno: `.\venv\Scripts\activate` (Windows)
4. Instalar dependencias: `pip install -r requirements.txt`
5. Configurar API keys en `.env`
6. Ejecutar: `streamlit run streamlit_app.py`

## API Keys Necesarias
- `GEMINI_API_KEY`: Clave de Google Gemini
- `TAVILY_API_KEY`: Clave de Tavily para búsquedas

## Autor
Desarrollado por: alejandroalzate66
Correo: jhonalejandroalzate4@gmail.com