Android Studio usa Gradle, un paquete de herramientas de compilación avanzadas, para automatizar y administrar el proceso de compilación, y al mismo tiempo definir configuraciones de compilación personalizadas y flexibles.

### Archivo de compilación a nivel de módulo

El archivo build.gradle de nivel de módulo, ubicado en cada directorio project/module/, te permite configurar ajustes de compilación para el módulo específico en el que se encuentra. La configuración de esos ajustes de compilación te permite proporcionar opciones de empaquetado personalizadas.

Ejemplo: 
``` java
public class BloquesEstaticos {
    static {
        System.out.println("Static block");
    }

     public static void main(String[] args) {
         System.out.println("Hola Mundo");
    }
}
```

### Archivo de compilación a nivel de proyecto.

El archivo build.gradle de nivel superior, ubicado en el directorio raíz del proyecto, define configuraciones de compilación que se aplican a todos los módulos de tu proyecto. De forma predeterminada, el archivo de nivel superior usa el bloque buildscript para definir los repositorios y las dependencies de Gradle comunes a todos los módulos del proyecto.

Ejemplo: 
``` java
public class BloquesEstaticos {
    static {
        System.out.println("Static block");
    }

     public static void main(String[] args) {
         System.out.println("Hola Mundo");
    }
}
```

### Archivo de configuración de Gradle
El archivo settings.gradle, ubicado en el directorio raíz del proyecto, indica a Gradle los módulos que debe incluir al compilar tu app.

Documentación:
https://developer.android.com/studio/build

Compilar tu App desde linea de comandos:
https://developer.android.com/studio/build/building-cmdline.html

Gradle
https://gradle.org/