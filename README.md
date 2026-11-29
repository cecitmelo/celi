<div align="center">
  <img src="icon-192.png" alt="Ícone do Celi" width="88" />
  <h1>celi.</h1>
  <p>um app pras minhas contas.</p>
</div>

## Por que fiz o Celi?

Queria um aplicativo gratuito para organizar meus gastos de um jeito que fizesse sentido para mim. Não encontrei um que reunisse exatamente o que eu precisava, então resolvi criar o meu, com a ajuda de inteligência artificial.

O Celi nasceu como um projeto de uso exclusivamente pessoal, sem finalidade comercial ou intenção de oferecer um serviço financeiro a outras pessoas. O nome é inspirado no meu próprio nome.

Quando iniciei este projeto, ainda não tinha conhecimento prévio de desenvolvimento de aplicativos. Eu defini as funcionalidades, as regras de orçamento e a identidade que queria para o Celi, enquanto a IA me auxiliou na escrita do código e na documentação. Ainda não compreendo todo o código.

Pretendo aprender programação, entender aos poucos como o aplicativo funciona, revisar o que já foi feito e, futuramente, conseguir modificá-lo e desenvolver novas funcionalidades por conta própria. Este repositório é também um registro desse processo de aprendizado.

## O que queria ter no meu app

- Controle separado do dinheiro no débito e da minha meta de gastos no crédito.
- Orçamento de crédito de R$ 100 por mês: as sobras acumulam, os excessos reduzem o orçamento dos meses seguintes e a meta reinicia em janeiro.
- Categorias de despesas e classificação opcional da necessidade de cada compra.
- Lista de desejos por prioridade e simulação de quando uma compra cabe no orçamento.
- Planejamento de assinaturas e calendário financeiro.
- Registro por conversa local, correção de lançamentos e histórico.
- Exportação para Excel e backup/restauração em JSON.
- Armazenamento local e possibilidade de instalar o aplicativo pela tela inicial do celular (PWA).

## Como funciona a versão atual

O Celi pode ser aberto pelo endereço do GitHub Pages, quando publicado. No Android, pode ser instalado pelo menu do Chrome, quando a opção estiver disponível. O saldo inicial pode ser configurado em Ajustes.

### Arquivos e tecnologias

Esta primeira versão usa HTML, CSS, JavaScript, Web App Manifest, Service Worker e localStorage.

| Arquivo | Função |
| --- | --- |
| `index.html` | Interface, lógica financeira e armazenamento |
| `manifest.webmanifest` | Configuração da instalação |
| `sw.js` | Cache para uso offline |
| `icon-192.png` e `icon-512.png` | Ícones do aplicativo |

### Privacidade e limitações

Os registros ficam no armazenamento local do navegador. O código publicado não inclui meu saldo pessoal nem meu histórico de gastos. Esta versão não possui login, criptografia própria, sincronização entre dispositivos ou servidor de dados. Limpar o armazenamento do navegador pode apagar os registros; por isso, os backups devem ser guardados em local privado, fora deste repositório.

O recurso de conversa é uma simulação local. Ainda não há integração real com o WhatsApp. O aplicativo é experimental e foi pensado para as minhas necessidades, não como um produto pronto para terceiros.

## O que quero aprender e fazer depois

- Estudar Python, SQL e Django e compreender a lógica financeira que já está implementada.
- Aprender JavaScript para entender e modificar a interface atual.
- Revisar o código e criar testes para os cálculos.
- Explorar uma integração oficial com o WhatsApp para registrar gastos por mensagens, avaliando a segurança, a infraestrutura e os custos.

Não há um prazo definido para essas etapas. Quero ir aprendendo e melhorando o Celi conforme conseguir, sem transformar o projeto em uma obrigação.
