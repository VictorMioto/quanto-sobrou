# Quanto Sobrou

App pessoal de um motorista de aplicativo em São Paulo. Ele lança cada dia de trabalho (horas, km, odômetro, bruto) e cada abastecimento. O app mostra quanto sobrou depois do combustível e do aluguel do carro, a meta do dia, o tanque e onde ficar em cada horário.

O dono do repositório está **aprendendo programação** com este projeto. Ele escreve pouco e lê quase tudo no iPhone.

## Idioma

- Converse, comente o código e escreva commits e PRs em **português do Brasil**.
- Os textos do app também são em português.

## Como ensinar (obrigatório)

Em toda mudança de código:

1. Crie uma **branch** com nome claro: `fix/...`, `feat/...`, `refactor/...`, `test/...`, `docs/...`.
2. Faça **commits pequenos**. A mensagem diz o que mudou e **por quê**.
3. Abra um **pull request** com três partes: o que muda, por que muda e como testar. Ele aprova e faz o merge, não você.
4. Explique o conceito por trás da mudança em linguagem simples, com um exemplo tirado deste código. Termos técnicos vêm com uma frase de explicação na primeira vez.
5. Antes de dar como pronto, mostre como você conferiu: teste, navegador, acessibilidade.

Uma mudança por PR. Se aparecer outro problema no caminho, anote e sugira um PR separado.

## Estrutura

- `index.html`: o app inteiro num arquivo só (HTML + CSS em `<style id="app-style">` + JS em `<script id="app-script">`). Não tem build nem dependências.
- `<script id="app-data" type="application/json">`: os dados (`cfg`, `dias`, `abast`, `folgas`, `apagados`). **No repositório são sempre dados de demonstração.** Os ids da demo começam com `demo`: é assim que o app reconhece a demo e faz as datas dela acompanharem o calendário ao abrir (`demoNoCalendario()`). Quem trocar os dados de demonstração mantém esse prefixo.

Para testar, abra o `index.html` no navegador. Fora do Claude o app salva só no `localStorage` daquele navegador.

## Como o app roda de verdade

O app real é um artefato publicado no Claude. Ele salva a si mesmo:

- `persist()` grava no `localStorage` e, quando `window.claude.use("artifact")` existe, republica a página inteira (`buildPage()`) com os dados novos dentro de `app-data`. É assim que os dois iPhones do dono veem os mesmos dados.
- `juntar()` mistura o que está publicado com o que o aparelho guardou: união por `id`, um registro por data, e o `cfg` vem do lado com o `updatedAt` mais novo. Quem mudar o `cfg` tem que atualizar o `updatedAt`.
- Nunca quebre esse fluxo sem um plano de migração.

## Regras de dados (importantes)

- `dias[].uber` já é o **bruto cheio do dia, com as promoções**. `dias[].promo` é só a parte do bruto que veio de promoção, um valor informativo. **Nunca some `promo` ao `uber`.**
- Abastecimento: `valor` é o total pago na bomba. `odo` é o km no painel na hora; sem ele, o app usa `odoIni` (se foi "antes") ou `odoFim` (se foi "depois") do dia.

## Privacidade: nenhum dado pessoal real no repositório

- Nunca faça commit de dados reais: dias, valores, odômetro, nomes, endereços, coordenadas, links de artefatos privados, e-mails.
- Os trechos entre `/* @dados-pessoais:inicio ... */` e `/* @dados-pessoais:fim ... */` (zonas e perfil de horários) têm **valores de demonstração** aqui. No app real eles são trocados pelos dados do dono.
- **Não coloque lógica nova dentro desses blocos.** Se precisar mudar algo ali dentro, primeiro mova a lógica para fora num PR próprio. Assim a troca dos dados na publicação não apaga o seu código.
- Se encontrar algo que pareça dado real, pare e avise.

## Publicar no app real

Você **não** publica no app real. Depois do merge, o dono pede no Cowork para publicar. O Cowork junta o `index.html` da `main` com o `app-data` e os blocos `@dados-pessoais` do app real, e publica sem sobrescrever nada que ele tenha salvo.

## Roteiro de PRs

1. **Acessibilidade rápida.** Contraste de `--ink-3` (#66777E) sobre `--sunken` (#DCE4E6) dá 3,61:1 e precisa de 4,5:1. A página não tem `h1`. O `input#arqbackup` não tem `label`.
2. **Erros que não ficam em silêncio.** Em `persist()`, `if(code === "conflict") return;` some calado. O `toast()` não tem `aria-live`.
3. **Extrair os cálculos** (sobra, tanque, custo por km, metas) para funções puras, preparando os testes.
4. **Testes automáticos** com Vitest e GitHub Actions.
5. **JavaScript moderno**: `let`/`const` e template literals, aos poucos.
6. **Testes de ponta a ponta** com Playwright.

Outros pontos do raio-X: o `render()` refaz a tela com `innerHTML` e perde o foco do campo. Os cards que dobram são `div role=button`; funcionam, mas um `<button>` seria mais simples.

## Ideias de funções (depois do roteiro)

- **Tanque com mistura**: hoje "O tanque agora" trata o tanque como 100% do último combustível. Com gasolina por cima de álcool, ele superestima a autonomia. Calcular a mistura litro a litro.
- Guardar no app o resumo semanal da Uber.
- Campo de hora de saída.
- Dados num lugar comum (Drive ou banco com login), para um dia publicar fora do Claude como PWA.
