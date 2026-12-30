# JSON

Lê e escreve JSON, para [Paco](https://github.com/pacolang/paco).

**Leia em:** [English](README.md) · **Português** · [Español](README.es.md)

Uma biblioteca oficial do ecossistema da [Paco](https://github.com/pacolang/paco), fora da `stdlib` pela [RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md). Importa a `stdlib` e mais nada.

## Instalação

Liste no seu `paco.mod` e rode `paco get`:

```toml
[dependencies]
"github.com/pacolang/json" = "v0.1.0-rc.1"
```

Uma versão que termina em `-rc.N` é uma release candidate. A versão final sai quando não houver bug conhecido nela.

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

## Regras

- `parse(&text)` devolve um `Value`: `Null`, `Bool`, `Int(i64)`, `Float(f64)`, `String`, `Array` ou `Object`. Um `Error` tem a linha, a coluna e uma mensagem.
- Um número sem fração nem expoente que cabe em `i64` é um `Int`; qualquer outro é um `Float`. Um número grande demais para `f64` é um erro.
- O parser segue a RFC 8259 e é rígido: chave repetida, texto depois do valor, vírgula sobrando, comentário e metade de um par substituto são erros.
- Um `Object` mantém a ordem das chaves. `==` ignora essa ordem.
- Arrays e objetos podem ter 128 níveis.
- `to_string` escreve em uma linha e `to_pretty` recua com dois espaços. Ler o que eles escreveram dá o mesmo valor. Um `Float` infinito ou NaN é escrito como `null`, porque o JSON não tem como escrevê-lo.

## Contribuindo

Rode `paco test` antes de abrir um pull request. Uma mudança no que a biblioteca aceita ou escreve começa como uma issue em [`pacolang/paco`](https://github.com/pacolang/paco/issues).

## Licença

Apache License, versão 2.0. Veja [`LICENSE`](LICENSE).
