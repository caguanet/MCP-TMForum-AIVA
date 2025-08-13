# TM Forum Assistant MCP Server
MCP server for the TM Forum AIVA AI Assistant - Provides expert knowledge about TM Forum standards, APIs, frameworks, and best practices.

---

## 🇺🇸 English Documentation

### Quick Start

#### Prerequisites
- Python 3.13+
- UV package manager
- TM Forum AIVA API credentials

#### Installation
1. Clone this repository
2. Install dependencies:
   ```bash
   uv sync
   ```

#### Configuration for Cursor IDE

Add this configuration to your Cursor settings (`~/.cursor/mcp.json`):

**Option 1: Copy from example file**
```bash
# Copy the example configuration
cp cursor-mcp-config.json ~/.cursor/mcp.json
```

**Option 2: Manual configuration**

```json
{
  "mcpServers": {
    "tmforum-assistant": {
      "command": "uv",
      "args": [
        "--directory",
        "C:/ETB/MCP-TMForum-AIVA",
        "run",
        "python",
        "aiva_mcp_server.py"
      ]
    }
  }
}
```

**Alternative configuration (using Python directly):**
```json
{
  "mcpServers": {
    "tmforum-assistant": {
      "command": "python",
      "args": [
        "C:/ETB/MCP-TMForum-AIVA/aiva_mcp_server.py"
      ]
    }
  }
}
```

#### Testing the MCP Server

You can test the server using the MCP Inspector:

```bash
npx @modelcontextprotocol/inspector uv --directory C:/ETB/MCP-TMForum-AIVA/ run python aiva_mcp_server.py
```

### Features

This MCP server provides:

#### 🔧 Tools
- **`query_tmforum_ai_assistant`**: Query the TM Forum AIVA AI Assistant for expert knowledge about standards, APIs, frameworks, and best practices

#### 📚 Resources
- **`apis://categories`**: Get information about TM Forum Open API categories
- **`knowledge://frameworks`**: Access information about key TM Forum frameworks (ODA, eTOM, SID, TAM)

#### 💡 Built-in Prompts
- API listing and categorization
- Specific API queries for implementation
- Standards compliance information
- Best practices for implementation

### Example Prompts

This MCP server provides several built-in prompts that you can use:

1. Get a list of all TM Forum Open APIs:
```
List all the TM Forum Open APIs and their main purposes.
```

2. Query APIs for a specific area:
```
What specific TM Forum API are required to implement the TM Forum Wholesale Broadband standard?
```

3. Get detailed information about specific APIs:
```
What are the key features and capabilities of TMF620 Product Catalog Management API?
```

4. Get information about TM Forum standards:
```
What specific TM Forum APIs are required to implement the TM Forum Wholesale Broadband standard?
```

5. Get implementation best practices:
```
What are the best practices for implementing TMF620 Product Catalog Management API?
```

### Usage Examples

#### Using the AI Assistant Tool
```
Use the query_tmforum_ai_assistant tool to ask: "What are the key components of TM Forum's Open Digital Architecture?"
```

#### Accessing Resources
```
Get information about TM Forum API categories using the apis://categories resource
```

### Debugging

For debugging, you can execute using the MCP Inspector with:

```bash
npx @modelcontextprotocol/inspector uv --directory C:/ETB/MCP-TMForum-AIVA/ run python aiva_mcp_server.py
```

---

## 🇪🇸 Documentación en Español

### Inicio Rápido

#### Prerrequisitos
- Python 3.13+
- Gestor de paquetes UV
- Credenciales de la API AIVA de TM Forum

#### Instalación
1. Clona este repositorio
2. Instala las dependencias:
   ```bash
   uv sync
   ```

#### Configuración para Cursor IDE

Agrega esta configuración a tu configuración de Cursor (`~/.cursor/mcp.json`):

**Opción 1: Copiar desde archivo de ejemplo**
```bash
# Copia la configuración de ejemplo
cp cursor-mcp-config.json ~/.cursor/mcp.json
```

**Opción 2: Configuración manual**

```json
{
  "mcpServers": {
    "tmforum-assistant": {
      "command": "uv",
      "args": [
        "--directory",
        "C:/ETB/MCP-TMForum-AIVA",
        "run",
        "python",
        "aiva_mcp_server.py"
      ]
    }
  }
}
```

**Configuración alternativa (usando Python directamente):**
```json
{
  "mcpServers": {
    "tmforum-assistant": {
      "command": "python",
      "args": [
        "C:/ETB/MCP-TMForum-AIVA/aiva_mcp_server.py"
      ]
    }
  }
}
```

#### Prueba del Servidor MCP

Puedes probar el servidor usando el MCP Inspector:

```bash
npx @modelcontextprotocol/inspector uv --directory C:/ETB/MCP-TMForum-AIVA/ run python aiva_mcp_server.py
```

### Características

Este servidor MCP proporciona:

#### 🔧 Herramientas
- **`query_tmforum_ai_assistant`**: Consulta al Asistente de IA AIVA de TM Forum para obtener conocimiento experto sobre estándares, APIs, frameworks y mejores prácticas

#### 📚 Recursos
- **`apis://categories`**: Obtén información sobre las categorías de APIs abiertas de TM Forum
- **`knowledge://frameworks`**: Accede a información sobre frameworks clave de TM Forum (ODA, eTOM, SID, TAM)

#### 💡 Prompts Integrados
- Listado y categorización de APIs
- Consultas específicas de APIs para implementación
- Información de cumplimiento de estándares
- Mejores prácticas para implementación

### Ejemplos de Prompts

Este servidor MCP proporciona varios prompts integrados que puedes usar:

1. Obtener una lista de todas las APIs abiertas de TM Forum:
```
Lista todas las APIs abiertas de TM Forum y sus propósitos principales.
```

2. Consultar APIs para un área específica:
```
¿Qué APIs específicas de TM Forum se requieren para implementar el estándar TM Forum Wholesale Broadband?
```

3. Obtener información detallada sobre APIs específicas:
```
¿Cuáles son las características y capacidades principales de la API TMF620 de Gestión de Catálogo de Productos?
```

4. Obtener información sobre estándares de TM Forum:
```
¿Qué APIs específicas de TM Forum se requieren para implementar el estándar TM Forum Wholesale Broadband?
```

5. Obtener mejores prácticas de implementación:
```
¿Cuáles son las mejores prácticas para implementar la API TMF620 de Gestión de Catálogo de Productos?
```

### Ejemplos de Uso

#### Usando la Herramienta de Asistente de IA
```
Usa la herramienta query_tmforum_ai_assistant para preguntar: "¿Cuáles son los componentes clave de la Arquitectura Digital Abierta de TM Forum?"
```

#### Accediendo a Recursos
```
Obtén información sobre las categorías de APIs de TM Forum usando el recurso apis://categories
```

### Depuración

Para depurar, puedes ejecutar usando el MCP Inspector con:

```bash
npx @modelcontextprotocol/inspector uv --directory C:/ETB/MCP-TMForum-AIVA/ run python aiva_mcp_server.py
```

---

## 📋 Common Information / Información Común

### Logs

The server logs are stored in the `logs/` directory:
- `aiva-mcp-server.log`: Main server logs

Los logs del servidor se almacenan en el directorio `logs/`:
- `aiva-mcp-server.log`: Logs principales del servidor

### Example Outputs

Here are example outputs in both Claude desktop and VSCode:

Aquí hay ejemplos de salidas tanto en Claude desktop como en VSCode:

![Claude](images/Claude.png)

![VSCode](images/VSCode-1.png)

![VSCode](images/VSCode-2.png)

### Architecture

The MCP server is built using:
- **FastMCP**: For rapid MCP server development
- **AIVA API**: TM Forum's AI Assistant for knowledge retrieval
- **UV**: Python package management
- **STDIO transport**: For communication with Cursor IDE

El servidor MCP está construido usando:
- **FastMCP**: Para desarrollo rápido de servidores MCP
- **AIVA API**: Asistente de IA de TM Forum para recuperación de conocimiento
- **UV**: Gestión de paquetes de Python
- **Transporte STDIO**: Para comunicación con Cursor IDE

### Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test with the MCP Inspector
5. Submit a pull request

Contribuir

1. Haz fork del repositorio
2. Crea una rama de características
3. Realiza tus cambios
4. Prueba con el MCP Inspector
5. Envía una pull request