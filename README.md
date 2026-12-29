# skills

Skills para agentes de código, usadas nos meus projetos.

## store-approved

Audita o seu app antes do envio para a **App Store** e o **Google Play**. Quatro
revisores só de leitura procuram, em paralelo, o que faria a loja rejeitar o app.
Cada achado vem com prova e é conferido antes de chegar em você.

- Todos os itens numerados das App Store Review Guidelines e todas as áreas da
  política do Google Play, com link e data de leitura.
- Só entram as regras que valem para o seu tipo de app.
- Modelo das notas para o revisor e roteiro da gravação de tela.
- Um script que avisa quando a Apple muda as diretrizes.

```sh
npx skills add wilmacedo/skills --skill store-approved
```

Depois, no seu projeto: "Rode a skill store-approved neste app".

Ela não garante aprovação e não substitui um advogado.

### De onde veio

Junta as duas skills que eu usei para publicar o [Eletrip](https://eletrip.com.br)
no iPhone e no Android, com o que aprendi nas revisões.
[A história está no meu blog](https://wilmacedo.com/blog/aprovado-na-app-store-em-24-horas).

A pesquisa das regras do Google Play começou por duas skills abertas, que valem a visita:
[sunvali/play-store-review-skill](https://github.com/sunvali/play-store-review-skill) e
[devsemih/appstore-review-skill](https://github.com/devsemih/appstore-review-skill).
As regras daqui foram escritas a partir das páginas oficiais.

## Licença

[MIT](LICENSE)
