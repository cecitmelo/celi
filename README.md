<div align="center">
  <img src="icon-192.png" alt="Ícone do Celi" width="88" />
  <h1>celi.</h1>
  <p>um app pras minhas contas.</p>
  <p><a href="https://cecitmelo.github.io/celi/">Abrir o Celi</a></p>
  <p><sub>projeto pessoal · versão 1.2</sub></p>
</div>

## Por que fiz o Celi?

Queria um aplicativo gratuito para organizar meus gastos de um jeito que fizesse sentido para mim. Não encontrei um que reunisse exatamente o que eu precisava, então resolvi criar o meu, com a ajuda de inteligência artificial. A ideia sempre foi tornar o registro de gastos e recebimentos o mais simples, rápido e fácil possível, sem etapas desnecessárias ou informações que atrapalhem o uso no dia a dia.

O Celi nasceu como um projeto de uso exclusivamente pessoal, sem finalidade comercial ou intenção de oferecer um serviço financeiro a outras pessoas. O nome é inspirado no meu próprio nome.

Quando iniciei este projeto, ainda não tinha conhecimento prévio de desenvolvimento de aplicativos. Eu defini as funcionalidades, as regras de orçamento e a identidade que queria para o Celi, enquanto a IA me auxiliou na escrita do código e na documentação. Ainda não compreendo todo o código.

Pretendo aprender programação, entender aos poucos como o aplicativo funciona, revisar o que já foi feito e, futuramente, conseguir modificá-lo e desenvolver novas funcionalidades por conta própria. Este repositório é também um registro desse processo de aprendizado.

## Um pouco do aplicativo

<p align="center">
  <img src="celi-inicio.png" alt="Visão geral" width="30%" />
  <img src="celi-registro.png" alt="Registro rápido" width="30%" />
  <img src="celi-poupancas.png" alt="Poupanças" width="30%" />
</p>
<p align="center"><sub>Visão geral · Registro rápido · Poupanças — capturas com dados fictícios.</sub></p>

## O que tem no Celi

- Controle independente de débito e crédito, com orçamento de R$ 100 por mês no crédito. Sobras e excessos passam para os meses seguintes, e a meta reinicia em janeiro.
- Registro rápido de gastos e recebimentos, com categorias, classificação opcional da necessidade e extrato editável.
- Lista de desejos por prioridade, simulador de compras e planejamento de assinaturas.
- Poupanças independentes, com objetivos personalizados, metas opcionais e controle do dinheiro ainda não distribuído.
- Relatórios, exportação para Excel e backup em JSON.

## Como funciona

O Celi é uma aplicação web instalável (PWA), publicada pelo GitHub Pages. Pode ser instalada pela tela inicial do celular, quando o navegador oferecer essa opção.

Foi desenvolvido em HTML, CSS e JavaScript, com Web App Manifest, Service Worker e localStorage.

Os registros ficam no próprio navegador, sem integração bancária, login, servidor de dados, criptografia própria ou sincronização entre dispositivos. Limpar os dados do navegador pode apagar o histórico. Por isso, guardo os backups em um local privado, fora deste repositório. As poupanças são apenas uma forma de organizar valores, sem transferências reais.

## O que quero aprender e fazer depois

- Estudar Python, SQL e Django e compreender a lógica financeira que já está implementada.
- Aprender JavaScript para entender e modificar a interface atual.
- Revisar o código e criar testes para os cálculos.

Não há um prazo definido para essas etapas. Quero ir aprendendo e melhorando o Celi conforme conseguir, sem transformar o projeto em uma obrigação.

## Histórico de versões

**Versão atual: 1.2.** As mudanças de cada atualização estão no [CHANGELOG.md](CHANGELOG.md).
