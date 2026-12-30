# JSON

Lee y escribe JSON, para [Paco](https://github.com/pacolang/paco).

**Léelo en:** [English](README.md) · [Português](README.pt-BR.md) · **Español**

Una biblioteca oficial del ecosistema de [Paco](https://github.com/pacolang/paco), fuera de `stdlib` por la [RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md). Importa `stdlib` y nada más.

## Instalación

Añádela a tu `paco.mod` y ejecuta `paco get`:

```toml
[dependencies]
"github.com/pacolang/json" = "v0.1.0-rc.1"
```

Una versión que termina en `-rc.N` es una release candidate. La versión final sale cuando no haya errores conocidos en ella.

## Uso

```paco
use github.com/pacolang/json;

fn main() {
    let text = "{\"name\": \"paco\", \"tags\": [1, 2.5]}";
    match json::parse(&text) {
        Ok(value) => {
            match value.get(&"name") {
                Some(name) => print(name.as_string().unwrap_or(&"no name")),
                None => print("no name"),
            }
            print(value.to_pretty());
        }
        Err(error) => print(error.display()), // 1:9: expected a value, found `x`
    }
}
```

## Reglas

- `parse(&text)` devuelve un `Value`: `Null`, `Bool`, `Int(i64)`, `Float(f64)`, `String`, `Array` u `Object`. Un `Error` tiene la línea, la columna y un mensaje.
- Un número sin fracción ni exponente que cabe en `i64` es un `Int`; cualquier otro es un `Float`. Un número demasiado grande para `f64` es un error.
- El parser sigue la RFC 8259 y es estricto: una clave repetida, texto después del valor, una coma sobrante, un comentario y la mitad de un par sustituto son errores.
- Un `Object` conserva el orden de sus claves. `==` ignora ese orden.
- Los arrays y objetos pueden tener 128 niveles.
- `to_string` escribe en una línea y `to_pretty` sangra con dos espacios. Leer lo que escribieron da el mismo valor. Un `Float` infinito o NaN se escribe como `null`, porque JSON no tiene cómo escribirlo.

## Contribuir

Ejecuta `paco test` antes de abrir un pull request. Un cambio en lo que la biblioteca acepta o escribe empieza como una issue en [`pacolang/paco`](https://github.com/pacolang/paco/issues).

## Licencia

Apache License, versión 2.0. Consulta [`LICENSE`](LICENSE).
