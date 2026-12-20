# hello-deno

Página "Hello World!" em Deno: um único arquivo, `test.jsx`, que sobe um servidor HTTP com `serve` da biblioteca
padrão do Deno (std 0.177.0) e devolve uma página feita com JSX pelo [htm](https://deno.land/x/htm@0.0.10) e
estilizada com UnoCSS. O texto e o rodapé ("Powered by Deno Deploy") são os do exemplo inicial do Deno Deploy.

## Recap (2023)

O repositório tem um único commit, de 03/05/2023, com o `test.jsx`. **Estado:** parado, sem commits desde
03/05/2023. Histórico em [CHANGELOG.md](CHANGELOG.md).

## Stack

Deno · `std/http/server.ts` 0.177.0 · `htm` 0.0.10 (JSX e plugin UnoCSS). As dependências vêm por URL, sem
arquivo de manifesto.

## Rodar

```bash
deno run --allow-net test.jsx
```

O `serve` sem opções escuta na porta 8000. Comando não testado nesta revisão da documentação.
