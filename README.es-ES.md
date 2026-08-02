

[![MIT licensed](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/AerisG222/NExifTool/blob/master/LICENSE.md)
[![NuGet](https://buildstats.info/nuget/NExifTool)](https://www.nuget.org/packages/NExifTool/)
[![Travis](https://img.shields.io/travis/AerisG222/NExifTool.svg)](https://travis-ci.org/AerisG222/NExifTool)
[![Coverity Scan](https://img.shields.io/coverity/scan/7994.svg)](https://scan.coverity.com/projects/aerisg222-nexiftool)

# NExifTool
Una biblioteca para .NET que envuelve la funcionalidad de ExifTool.

## Motivación
Crear un wrapper sencillo alrededor de este excelente programa para permitir
que los programas de .NET accedan fácilmente a los datos exif de las imágenes.

## Instalación
- NExifTool depende de ExifTool disponible en https://www.sno.phy.queensu.ca/~phil/exiftool/ para funcionar, por lo tanto, ExifTool debe estar instalado.
- Luego, NExifTool se puede agregar a su proyecto a través del paquete de NuGet.

## Uso

```csharp
using System.Threading.Tasks;
using NExifTool;

namespace Test
{
    public class Example
    {
        public async Task Test(string srcFilename)
        {
            var et = new ExifTool(new ExifToolOptions());
            var list = await et.GetTagsAsync(srcFilename);
            
            // use list...
        }
    }
}
```

- Consulte las pruebas para ver más ejemplos

## Desarrollo
El archivo exiftool.xml se generó utilizando la última versión de ExifTool en mi sistema,
mediante el comando: `exiftool -listx`. Este archivo se procesa luego para generar
una tabla de consulta de etiquetas / descripciones en inglés, que se utiliza después
cuando se analizan los resultados. Este archivo xml es la entrada para la XSLT que 
genera el archivo TagMetadata.cs.

## Contribuir
Estoy encantado de aceptar pull requests. Al enviar un pull request, usted
debe ser el autor original del código y no debe infringir
ninguna ley ni contrato.

De lo contrario, si tiene comentarios, preguntas o quejas, por favor abra
issues para este proyecto en el repositorio de github.

## Por hacer
Espero realizar muchas mejoras en la biblioteca a medida que el tiempo lo permita.
- Capacidad para leer/escribir etiqueta(s) específica(s)
- Agregar pruebas
  
## Licencia
NExifTool está licenciado bajo la licencia MIT. Consulte LICENSE.md para obtener más
información.

## Dependencias
- ExifTool: http://www.sno.phy.queensu.ca/~phil/exiftool/
- MadellionShell: https://github.com/madelson/MedallionShell/
