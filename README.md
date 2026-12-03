# angrycat-paginas

As páginas públicas da AngryCat, servidas pelo GitHub Pages em `paginas.angrycat.com.br` (o arquivo `CNAME`). Nasceu
na obra 034, em 03/12/2026, para a política de privacidade da extensão Ponte Aérea, que a loja do Chrome exige
(decisão do Carlos: *"podemos ficar com o github por hora"*).

| Página | Endereço |
|---|---|
| Ponte Aérea · Política de privacidade | `https://paginas.angrycat.com.br/ponte-aerea/privacidade/` |

## Cuidados

- O repositório é **público**: aqui entra só página pública. Nada de código, dado de cliente ou segredo.
- O gitleaks roda no commit (`.git/hooks/pre-commit`, com as regras da casa em `.gitleaks.toml`) e no GitHub
  (`.github/workflows/gitleaks.yml`), em todo envio.
- Mudar o texto da privacidade pede o OK do Carlos, e a data no topo da página muda junto.
