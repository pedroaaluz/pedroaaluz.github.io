# pedroaaluz.github.io

Minha página: [pedroaaluz.github.io](https://pedroaaluz.github.io).

O começo da página é um mapa que funciona. Cada ilha é um serviço da AWS e cada barco é uma mensagem.
Envie um pedido de açaí, derrube a entrega no caminho e veja o resto continuar. O exemplo é
inventado: não representa o sistema de nenhuma empresa.

## Rodar na sua máquina

Não tem dependência nem etapa de build.

```bash
git clone https://github.com/pedroaaluz/pedroaaluz.github.io
cd pedroaaluz.github.io
python3 -m http.server 4180
```

Abra <http://localhost:4180>.

## Onde fica cada coisa

| Arquivo | O que tem |
|---|---|
| `index.html` | Todo o texto da página |
| `styles.css` | Os tokens de cor, tipo e espaço no topo; depois, uma parte por seção |
| `main.js` | O mapa, as etapas da migração, as abas do código e o botão de copiar |
| `DESIGN.md` | A direção visual: o que cada cor faz, o que se move e o que não entra |
| `fontes/` | Overpass e Overpass Mono, sob a licença OFL |

## Ao mudar `styles.css` ou `main.js`

Troque também o código depois de `?v=` no `index.html`. Sem isso, quem já visitou a página recebe o
texto novo com o estilo antigo, que ficou guardado no navegador.

## Antes de mudar a aparência

Leia o `DESIGN.md`. Cor nova entra lá primeiro, com contraste conferido nos dois temas:

```bash
npx -p @google/design.md@0.4.0 designmd lint DESIGN.md
```

As regras vêm do [guia de UI e UX](https://github.com/joaoaluz/confianca-em-agentes/blob/main/ui-ux.md)
do João Luz.
