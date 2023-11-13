# Guias de estilo

## Que es?

Es un conjunto de reglas que definen el formato y la organización del código en un proyecto de software. Estas buscan establecer prácticas consistentes en el código, para que, así, se mejore la colaboración del equipo y la legibilidad del código.

## Cuando usarlo?

Cada vez que terminemos una funcionalidad completa, no con cada commit o cada push, pero cuando estemos listos para mergear o usar la funcionalidad, es decir, que no necesite más cambios nuestra rama fuera del pint.

Sin embargo, cada vez que realicemos un `push` o `pull request` tanto a `main` como `develop` el Pipeline de CI/CD va a aplicar laravel pint automáticamente.

## Como se usa?

 En nuestro caso vamos a dejar que `pint` se encargue del estilo de programación, esto lo hacemos a través de las reglas puestas en un archivo llamado `pint.json`, localizado en el directorio `src/vendor/DRONE-project/pint.json`.

Para correr el archivo de estilos usamos el comando `./vendor/bin/pint --config ./src/vendor/DRONE-project/pint.json`

A continuación explicaremos cada regla puesta en el archivo de configuración:

```json
{
    "preset": "laravel",
    "rules": {
        "align_multiline_comment": true,
        "array_syntax": true,
        "combine_consecutive_issets": true,
        "combine_consecutive_unsets": true,
        "concat_space": true,
        "declare_parentheses": true,
        "declare_strict_types": true,
        "explicit_string_variable": true,
        "global_namespace_import": {
            "import_classes": true,
            "import_constants": true,
            "import_functions": true
        },
        "is_null": true,
        "logical_operators": true,
        "mb_str_functions": true,
        "modernize_strpos": true,
        "new_with_braces": true,
        "no_empty_comment": true,
        "ordered_class_elements": {
            "order": [
                "use_trait",
                "case",
                "constant",
                "constant_public",
                "constant_protected",
                "constant_private",
                "property_public",
                "property_protected",
                "property_private",
                "construct",
                "destruct",
                "magic",
                "phpunit",
                "method_abstract",
                "method_public_static",
                "method_public",
                "method_protected_static",
                "method_protected",
                "method_private_static",
                "method_private"
            ],
            "sort_algorithm": "none"
        },
        "ordered_traits": true,
        "protected_to_private": true,
        "simplified_if_return": true,
        "strict_comparison": true,
        "ternary_to_null_coalescing": true,
        "trailing_comma_in_multiline": {
            "elements": ["arguments", "arrays", "match", "parameters"]
        },
        "use_arrow_functions": true,
        "void_return": true,
        "yoda_style": true
    }
}
```

  - `"align_multiline_comment": true`: Alinea en la altura de tabulacion los comentarios multilinea

  - `"array_syntax": true`: Establece la sintaxis de arrays recomendada.

  - `"combine_consecutive_issets": true`: Combina isset consecutivos

  - `"combine_consecutive_unsets": true`: Combina unset consecutivos

  - `"concat_space": true`: Requiere espacios alrededor de operadores de concatenación.

  - `"declare_parentheses": true`: Requiere paréntesis alrededor de las declaraciones.

  - `"declare_strict_types": true`: Requiere declaraciones de tipos estrictos.

  - `"explicit_string_variable": true`: Requiere variables explícitas en cadenas.

  - `"global_namespace_import"`: Configura la importación del espacio de nombres global.

    - `"import_classes": true`: Importa clases desde el espacio de nombres global.

    - `"import_constants": true`: Importa constantes desde el espacio de nombres global.

    - `"import_functions": true`: Importa funciones desde el espacio de nombres global.

  - `"is_null": true`: `is_null()` en lugar de `== null`.

  - `"logical_operators": true`: Reglas de sintaxis para operadores logicos

  - `"mb_str_functions": true`: Usar manipulacion de strings con multibyte, permitiendo cualquier encoding.

  - `"modernize_strpos": true`: Modernizar `strpos()`.

  - `"new_with_braces": true`: Requerir llaves al crear nuevas instancias.

  - `"no_empty_comment": true`: Evitar comentarios vacíos.

  - `"ordered_class_elements": true`: Ordenar las clases de una manera especifica definida en el arreglo siguiente.

  - `"ordered_traits": true`: Establece un orden para los traits utilizados.

  - `"protected_to_private": true`: Convierte métodos protegidos en privados cuando es posible.

  - `"simplified_if_return": true`: Simplifica las declaraciones `if` cuando sea posible.

  - `"strict_comparison": true`: Requiere comparaciones estrictas (`===` y `!==`).

  - `"ternary_to_null_coalescing": true`: Convierte operadores ternarios en operadores `??`.

  - `"trailing_comma_in_multiline"`: Define dónde se permiten las comas finales en multilíneas.

  - `"use_arrow_functions": true`: Usar funciones anonimas de tipo flecha donde se pueda

  - `"void_return": true`: Requiere que las funciones sin valor de retorno especifiquen `void`.

  - `"yoda_style": true`: Requiere el estilo Yoda en las comparaciones (`'10' === $variable` en vez de `$variable === '10'`).
