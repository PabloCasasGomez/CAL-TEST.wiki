## Introducción
En esta wiki se documenta los casos de prueba implementados en TestNG para la clase "pruebaInteger". Estos tests validan funcionalidades críticas relacionadas con operaciones de Integer en Java.

## Casos de Prueba
### 1.- testMaxValue
#### Objetivo
Validar que el valor máximo de un Integer en Java corresponde a 2147483647.

#### Pasos
Utilizar Integer.MAX_VALUE para obtener el valor máximo que puede almacenar un Integer.
Comparar este valor con el número 2147483647.
#### Resultado Esperado
El valor obtenido de Integer.MAX_VALUE debe ser exactamente 2147483647.

### 2. testMinValue
#### Objetivo
Confirmar que el valor mínimo de un Integer en Java es -2147483648.

#### Pasos
Obtener el valor mínimo de un Integer usando Integer.MIN_VALUE.
Comparar este valor con -2147483648.
#### Resultado Esperado
El valor de Integer.MIN_VALUE debe coincidir exactamente con -2147483648.

### 3. testParseInt
#### Objetivo
Probar la función Integer.parseInt(String) con una cadena que representa un número entero positivo.

#### Pasos
Pasar la cadena "123" al método Integer.parseInt.
Verificar que el resultado sea el número entero 123.
#### Resultado Esperado
La función Integer.parseInt debe convertir correctamente la cadena "123" al entero 123.

### 4. testParseIntWithException
#### Objetivo
Verificar que Integer.parseInt(String) lanza una excepción NumberFormatException al intentar parsear una cadena no numérica.

#### Pasos
Pasar la cadena "abc" al método Integer.parseInt.
Esperar que se lance una excepción NumberFormatException.
#### Resultado Esperado
Debería lanzarse una NumberFormatException indicando que la cadena "abc" no puede convertirse en un entero.

