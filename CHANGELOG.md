# Histórico de versões

Registro das mudanças do Celi, um projeto de uso pessoal desenvolvido com assistência de IA como parte de um processo de aprendizado.

## 1.2 — 29/11/2026

### Adicionado
- Área Poupanças: total personalizável, objetivos ilimitados, metas opcionais, saldo reservado e saldo ainda não distribuído.
- Criar, editar e excluir objetivos; guardar e retirar valores virtualmente. Excluir devolve a reserva ao valor não distribuído; retiradas não alteram o total.
- Validação para impedir que o valor distribuído exceda o total ou que uma retirada exceda o valor de um objetivo.
- Registro rápido acessível pelo menu e pela página inicial: débito/Pix, crédito e recebimento. Descrição e necessidade opcionais; data preenchida automaticamente, editável no Extrato.
- Filtros no Extrato e por prioridade na lista de desejos, resumo das últimas movimentações e gráfico de gastos por categoria.
- Poupanças e seu resumo incluídos no Excel e no backup JSON.

### Alterado
- Navegação inferior fixa: Início, Registrar, Extrato, Planejar, Poupanças. Ajustes acessíveis pela engrenagem.
- Ações compactas na visão geral; cartões de necessidades com dimensões iguais (2 × 2); 12 categorias (3 × 4).
- Taxas e inscrições incorporada à categoria Estudos, inclusive para registros antigos e backups importados.
- Cobranças de assinaturas podem ser consultadas e confirmadas dentro de Planejar, sem calendário separado.
- Cache atualizado para que a versão nova seja disponibilizada no mesmo endereço.

### Removido
- Conversa simulada: substituída pelo formulário rápido.
- Calendário financeiro separado: substituído pela área Poupanças. As datas das assinaturas continuam disponíveis.

### Preservado
- Ícone, nome, cores e proposta pessoal do Celi.
- Registros existentes, saldo inicial, desejos, assinaturas, chave de armazenamento local e compatibilidade com backups anteriores.
- Controle independente de débito e crédito; meta mensal de R$ 100 a partir de janeiro de 2027, acumulativa no ano e reiniciada em janeiro. Faturas não são descontadas do débito.
- Lista de desejos, simulador, relatórios, exportação XLSX, backup e restauração JSON.
- Dados locais: sem login, servidor, integração com WhatsApp ou transferências bancárias.

### Verificações de desenvolvimento
Testes automatizados em Chromium com viewport móvel, relógio simulado e dados de teste: registros de débito, crédito e recebimentos; migração de categorias; dimensões dos cartões de necessidades; acúmulo e reinício anual; operações e validações das poupanças; extrato; lista de desejos; confirmação de assinatura; exportação XLSX e backup/restauração JSON. A atualização instalada no Android real ainda deve ser conferida após publicação.

## 1.1 — versão inicial publicada
- Identidade Celi, armazenamento local e instalação como PWA.
- Controle de débito e crédito, categorias, necessidades, planejamento, conversa simulada, calendário, Excel e backups.

