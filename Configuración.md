# Informe Tarea 6.2 - MkDocs con Github Pages y GitHub Wiki

La página actual contiene el informe de realización de la tarea sobre *Integración de MkDocs con GitHub Pages*.

## Paso previo: Instalación de Python

Para instalar Python debe seguir los pasos siguientes:

1. Descargar el `Python installer manager` de la [página web oficial](https://www.python.org/downloads/).

2. Ejecutar el archivo de instalación `python-manager-26.2.msix`. Le aparecerá la siguiente ventana.

<div align="center">
 <img src="img/config_python/python-installer-1.png" alt="python-installer-1"/>
</div>

3. Pulse el botón `Instalar Python` para continuar. Cuando el instalador termine, se abrirá una terminal como la que se muestra a continuación.

<div align="center">
 <img src="img/config_python/python-manager-terminal.png" alt="python-manager-terminal"/>
</div>

4. A continuación, pulse `y` a las dos preguntas que le hará el manager de configuración para instalar Python y configurar automáticamente la variable PATH.

<div align="center">
 <img src="img/config_python/python-manager-installation.png" alt="python-manager-installation"/>
</div>

5. Para finalizar, debe pulsar `Enter` o `n` para rechazar la visualización de la ayuda online.

<div align="center">
 <img src="img/config_python/python-rechazar-ayuda-online.png" alt="python-rechazar-ayuda-online"/>
</div>

Para comprobar que la instalación se ha completado correctamente, puede ejecutar en la consola el siguiente comando:

```bash
python --version
```

Si todo está en orden, se mostrará la siguiente salida:

```console
> python --version
Python 3.14.5
```
