# 📋 Onday — Regras de Negócio

> Documentação escrita para pessoas não técnicas.  
> Explica **como a plataforma funciona**, quem faz o quê e o que acontece em cada etapa.

---

## 🏠 O que é a Onday?

A Onday é uma plataforma de **anúncio e reserva de imóveis** — temporada (diárias) ou aluguel mensal.

Ela conecta três tipos de pessoas:

| Quem | O que faz |
|---|---|
| **Administrador** | Gerencia toda a plataforma, aprova imóveis, configura taxas e gateways de pagamento |
| **Proprietário** | Cadastra seus imóveis, confirma ou rejeita reservas, registra pagamentos recebidos |
| **Cliente / Hóspede** | Pesquisa imóveis, solicita reservas, paga online ou diretamente ao proprietário |

---

## 👤 Cadastro e Verificação

1. O cliente **cria uma conta** com nome, e-mail e senha.
2. Um **e-mail de verificação** é enviado automaticamente.
3. O cliente precisa **confirmar o e-mail** antes de fazer qualquer reserva.
4. O proprietário também precisa ser cadastrado — um administrador vincula a conta de usuário a um perfil de proprietário no painel admin.

---

## 🏡 Imóveis

### Como um imóvel entra na plataforma

1. O proprietário solicita o cadastro do imóvel (ou o administrador cadastra diretamente).
2. O imóvel fica com status **"Rascunho"** enquanto é preenchido.
3. Quando enviado para revisão, o administrador analisa e pode **aprovar ou reprovar**.
4. Somente imóveis com status **"Publicado"** aparecem para os clientes.

### Tipos de imóvel

| Tipo | Como funciona |
|---|---|
| **Temporada** | Cobrado por diária. O cliente escolhe check-in e check-out. |
| **Aluguel mensal** | Cobrado por mês. O cliente escolhe a data de início. |
| **Venda** | Apenas anúncio — não tem reserva online. |

### O que define o preço

- **Preço base**: valor por diária (temporada) ou por mês (aluguel).
- **Hóspedes incluídos no preço**: quantas pessoas o preço já cobre (ex.: 2 pessoas).
- **Taxa por hóspede extra**: valor adicional por pessoa acima do limite incluído.
- **Valor para reserva**: valor que o cliente paga para confirmar a reserva (separado do aluguel em si).

> **Exemplo prático — Aluguel:**  
> Imóvel a R$ 1.000/mês, capacidade 4 pessoas, 2 incluídas no preço, R$ 100 por extra.  
> Cliente com 3 pessoas → R$ 1.000 + R$ 100 = **R$ 1.100/mês** (negociado com o proprietário).  
> "Valor para reserva" configurado em R$ 200 → o cliente paga **R$ 200** para garantir a reserva.

---

## 📅 Ciclo Completo de uma Reserva

A plataforma suporta **dois modos de pagamento** que podem coexistir. O modo é determinado automaticamente no momento da criação da reserva, com base na configuração do gateway de pagamento.

### Modo A — Com gateway online (Mercado Pago ativo)

```
CLIENTE                          PLATAFORMA                        PROPRIETÁRIO
   │                                  │                                  │
   │── Solicita reserva ──────────────▶                                  │
   │   (datas + nº de hóspedes)       │                                  │
   │                                  │── Notifica proprietário ────────▶│
   │                                  │                                  │── Confirmar ou Rejeitar
   │                                  │◀─ Proprietário confirma ─────────│
   │◀─── E-mail: "reserva confirmada, │                                  │
   │      pague a entrada online" ────│                                  │
   │                                  │                                  │
   │── Paga entrada online ───────────▶                                  │
   │   (via Mercado Pago)             │── Notifica proprietário ────────▶│
   │                                  │                                  │
   │          [CHECK-IN]              │                                  │
   │                                  │                                  │── Recebe saldo presencial
   │                                  │                                  │   (dinheiro, pix, etc.)
   │                                  │                                  │── Clica "Dar baixa" no sistema
   │◀─── E-mail: "saldo confirmado" ──│◀─ Registra recebimento ──────────│
   │                                  │                                  │
   │          [FIM DA ESTADIA]        │                                  │
   │                              RESERVA CONCLUÍDA                      │
```

### Modo B — Pagamento direto (sem gateway configurado)

```
CLIENTE                          PLATAFORMA                        PROPRIETÁRIO
   │                                  │                                  │
   │── Solicita reserva ──────────────▶                                  │
   │   (datas + nº de hóspedes)       │                                  │
   │                                  │── Notifica proprietário ────────▶│
   │                                  │                                  │── Confirmar ou Rejeitar
   │                                  │◀─ Proprietário confirma ─────────│
   │◀─── E-mail: "reserva confirmada, │                                  │
   │      combine o pagamento direto" ─│                                 │
   │                                  │                                  │
   │── Paga diretamente ──────────────────────────────────────────────▶  │
   │   (Pix, dinheiro, transferência) │                                  │
   │                                  │                                  │── Registra recebimento
   │◀─── E-mail: "pagamento registrado"│◀─ Clica "Dar baixa" ───────────│
   │                                  │                                  │
   │          [FIM DA ESTADIA]        │                                  │
   │                              RESERVA CONCLUÍDA                      │
```

> **Atalho:** O proprietário também pode usar **"Confirmar + Dar baixa"** em um único passo, quando o cliente já pagou na hora da confirmação.

---

## 💰 Como o Dinheiro É Dividido

Toda reserva tem um **Resumo Financeiro** calculado automaticamente no momento da criação. Os valores ficam travados e não mudam depois.

### Modo com gateway online (Mercado Pago ativo)

Os percentuais são configuráveis pelo administrador:

| Configuração | O que é | Padrão |
|---|---|---|
| **Comissão da plataforma** | % que a Onday retém sobre o valor bruto | 10% |
| **Percentual da entrada online** | % do valor total que o cliente paga online | 30% |
| **Taxa do gateway de pagamento** | % cobrado pelo Mercado Pago sobre o pagamento online | varia |

**Exemplo com números reais:**

> Reserva: R$ 1.000 · Comissão: 10% · Entrada online: 30% · Gateway: 3%

| Quem recebe / paga | Valor | Explicação |
|---|---|---|
| **Valor total da reserva** | R$ 1.000,00 | Bruto, antes de qualquer taxa |
| **Entrada online (30%)** | R$ 300,00 | Cliente paga via Mercado Pago |
| &nbsp;&nbsp;&nbsp;(-) Comissão da plataforma (10%) | R$ 100,00 | Onday retém |
| &nbsp;&nbsp;&nbsp;(-) Taxa Mercado Pago (3%) | R$ 9,00 | Mercado Pago retém |
| &nbsp;&nbsp;&nbsp;**(=) Repasse ao proprietário (entrada)** | **R$ 191,00** | Proprietário recebe online |
| **Saldo presencial (70%)** | R$ 700,00 | Cliente paga ao proprietário na chegada |
| **(=) Repasse presencial** | **R$ 700,00** | Proprietário recebe direto |
| 🏆 **Líquido total do proprietário** | **R$ 891,00** | R$ 191 + R$ 700 |
| 💼 **Receita da plataforma** | **R$ 100,00** | Comissão retida |

---

### Modo de pagamento direto (sem gateway configurado)

Quando nenhum gateway de pagamento está ativo, **a plataforma não cobra comissão**. O proprietário recebe 100% do valor bruto.

> Reserva: R$ 1.000 · Comissão: 0% · Entrada: 0% · Gateway: 0%

| Quem recebe / paga | Valor | Explicação |
|---|---|---|
| **Valor total da reserva** | R$ 1.000,00 | Bruto |
| (-) Comissão da plataforma | R$ 0,00 | Zerada — sem gateway, sem comissão |
| (-) Taxa do gateway | R$ 0,00 | Sem gateway ativo |
| 🏆 **Líquido total do proprietário** | **R$ 1.000,00** | Proprietário recebe tudo |
| 💼 **Receita da plataforma** | **R$ 0,00** | — |

> **Por que zerar?** Sem gateway online não há mecanismo automático para a plataforma reter a comissão. Cobrar e não conseguir receber geraria inconsistência. Quando o proprietário ativar o Mercado Pago, a comissão passa a ser coletada automaticamente em todas as novas reservas.

---

## 🔄 Status de uma Reserva

| Status | Significado | Próximo passo |
|---|---|---|
| **Aguardando confirmação do proprietário** | O cliente solicitou, o proprietário ainda não respondeu | Proprietário confirma ou rejeita |
| **Aguardando pagamento** | Proprietário confirmou, cliente ainda não pagou | Cliente paga online ou direto ao proprietário (até 24h) |
| **Pago (entrada)** | Cliente pagou a entrada online | Proprietário recebe saldo na chegada |
| **Confirmado** | Reserva ativa — pagamento registrado (online ou direto) | Aguardando check-in ou recebimento do saldo |
| **Concluído** | Todos os pagamentos recebidos, estadia finalizada | — |
| **Cancelado** | Proprietário rejeitou ou reserva foi cancelada | — |
| **Expirado** | Cliente não pagou dentro de 24 horas | — |
| **Reembolsado** | Pagamento devolvido ao cliente | — |

---

## 💳 Formas de Pagamento

### 1. Pagamento online (entrada via Mercado Pago)
- Disponível quando o administrador configurou o Mercado Pago no painel.
- O cliente recebe um link de pagamento por e-mail.
- Pode pagar com cartão de crédito, débito ou Pix (conforme configurado no Mercado Pago).
- O sistema registra automaticamente quando o pagamento é confirmado pelo gateway.

### 2. Pagamento direto ao proprietário (sem gateway)
Quando nenhum gateway está configurado, **ou** quando o proprietário prefere receber diretamente, todo o pagamento é feito fora da plataforma (Pix, dinheiro, transferência bancária). O proprietário — ou o administrador — registra o recebimento no sistema.

**Ações disponíveis:**

| Quem | Ação | Quando usar |
|---|---|---|
| Proprietário / Admin | **"Confirmar + Dar baixa"** | Confirma a reserva e registra o pagamento ao mesmo tempo |
| Proprietário / Admin | **"Dar baixa no pagamento"** | Quando a reserva já estava confirmada mas o pagamento foi registrado depois |
| Proprietário / Admin | **"Dar baixa no saldo restante"** | Quando há saldo presencial pendente após a entrada |

> **Admin como suporte:** Se o proprietário tiver dificuldade de acessar o painel ou precisar de ajuda, o administrador pode realizar qualquer uma dessas ações no lugar dele.

### 3. Recebimento do saldo presencial (após entrada online)
Quando o cliente pagou a entrada online e a reserva está ativa:
- O proprietário vê o botão **"Dar baixa no saldo"** no detalhe da reserva.
- Informa a forma de pagamento e confirma.
- O sistema muda o status para **"Concluído"** e notifica o cliente por e-mail.

---

## 🔁 Cancelamento e Reembolso

### Cancelamento pelo proprietário ou admin

O proprietário (ou o administrador) pode cancelar uma reserva confirmada a qualquer momento usando a ação **"Cancelar e reembolsar"**.

**O que acontece:**

| Tipo de pagamento | O que a plataforma faz |
|---|---|
| **Online (Mercado Pago)** | Solicita o estorno automaticamente à API do Mercado Pago (prazo: até 10 dias úteis). O cliente é notificado por e-mail. |
| **Direto (presencial)** | Marca o pagamento como reembolsado no sistema. O proprietário deve devolver o valor manualmente ao cliente. |

> O status da reserva vai imediatamente para **"Reembolsado"**, liberando as datas para novas reservas.

---

## 📊 Cobranças (Controle de Pagamentos do Aluguel)

Para imóveis de **aluguel mensal**, o valor da reserva é apenas uma taxa de confirmação. O aluguel real precisa ser controlado separadamente.

### Como funciona

O proprietário lança as cobranças manualmente no detalhe da reserva:

| Tipo de cobrança | Quando usar |
|---|---|
| **Aluguel mensal** | Para registrar cada mês de aluguel (ex.: Junho/2026) |
| **Caução / Depósito** | Valor de garantia cobrado na entrada |
| **Cobrança extra** | Reparos, taxas de condomínio, etc. |
| **Outro** | Qualquer outro valor acordado |

### Campos de cada cobrança

- **Descrição**: o que é (ex.: "Aluguel – Julho/2026")
- **Valor**: quanto é
- **Data de vencimento**: quando deve ser pago
- **Dar baixa**: quando receber, o proprietário informa como foi pago e a data

### O que o cliente vê

Na página "Minhas reservas", o cliente vê **todas as cobranças** com status visual:
- ✅ **Verde**: pago (mostra data e forma de pagamento)
- ⏳ **Laranja**: pendente (mostra data de vencimento)
- Total pago e total pendente em destaque

---

## 👨‍💼 Painel do Proprietário

### Dashboard (Painel de Controle)
- **Solicitações pendentes**: reservas aguardando sua confirmação (com botões de ação direto).
- **Aguardando pagamento**: clientes com link de pagamento enviado ou aguardando confirmação de recebimento direto.
- **Próximas estadias**: reservas confirmadas com check-in próximo.
- **Botão "Dar baixa no saldo"**: aparece automaticamente quando há saldo presencial pendente.
- **Receita líquida total**: soma do que você receberá de todas as reservas confirmadas.

### Ações disponíveis em uma reserva

| Status atual | Ação | Resultado |
|---|---|---|
| Aguardando confirmação | **Confirmar** | Envia link de pagamento ao cliente (modo online) |
| Aguardando confirmação | **Confirmar + Dar baixa** | Registra pagamento direto e confirma de uma vez |
| Aguardando confirmação | **Rejeitar** | Cancela com notificação ao cliente |
| Aguardando pagamento | **Dar baixa no pagamento** | Registra recebimento direto, reserva vai para Confirmado |
| Confirmado / Concluído | **Dar baixa no saldo restante** | Registra saldo presencial, reserva vai para Concluído |
| Confirmado / Concluído | **Cancelar e reembolsar** | Inicia processo de reembolso |

### Detalhes de uma Reserva
Ao clicar em uma reserva, o proprietário vê:
1. **Dados**: imóvel, hóspede, datas, contato do cliente.
2. **Resumo financeiro**: breakdown completo com entrada, taxas, seu repasse e líquido total.
3. **Ciclo da reserva**: linha do tempo mostrando cada etapa.
4. **Cobranças**: lista de todas as cobranças com opção de dar baixa.
5. **Pagamento da entrada**: detalhes do pagamento (online ou direto).

---

## 🛡️ Painel do Administrador

### O que o admin controla

| Área | O que gerencia |
|---|---|
| **Imóveis** | Aprova, reprova, edita qualquer imóvel |
| **Reservas** | Visualiza todas as reservas com breakdown financeiro completo; pode realizar qualquer ação de dar baixa no lugar do proprietário |
| **Cobranças** | Lista global de todas as cobranças com filtros (vencidas, pendentes, pagas) |
| **Gateway de Pagamento** | Configura Mercado Pago (chaves de API, percentual de taxa) |
| **Configurações Financeiras** | Define comissão da plataforma, percentual da entrada online, gateway ativo |
| **Regras de Comissão** | Comissões personalizadas por proprietário ou por imóvel específico |
| **Proprietários** | Gerencia perfis de proprietários |
| **Usuários** | Gerencia contas de clientes e administradores |

### Ações de dar baixa (admin como suporte ao proprietário)

O admin tem as **mesmas ações de dar baixa** que o proprietário, úteis quando:
- O proprietário não consegue acessar o painel.
- Há necessidade de corrigir um status manualmente.
- O cliente entrou em contato com o suporte da plataforma.

### Configurações financeiras

Acessadas em **Admin → Financeiro → Configurações Financeiras**:

- **Comissão padrão da plataforma**: percentual cobrado de todos os proprietários (pode ser sobrescrito por regra específica). **Só é cobrada quando há gateway online ativo.**
- **Percentual da entrada online**: quanto do valor total o cliente paga via gateway (ex.: 30% online, 70% presencial).
- **Gateway ativo**: qual processador de pagamento está sendo usado. Se nenhum estiver configurado, todas as reservas operam em modo de pagamento direto com comissão zero.

### Regras de comissão personalizadas

Permite definir percentuais diferentes para:
- Um **proprietário específico** (ex.: parceiro com comissão de 7%)
- Um **imóvel específico** (ex.: imóvel premium com comissão de 12%)
- Com **validade**: datas de início e fim (ex.: promoção de 3 meses)

**Prioridade da comissão** (do mais específico para o mais geral):
1. Regra do **imóvel** (mais prioritária)
2. Regra do **proprietário**
3. Configuração **padrão da plataforma** (fallback)

> ⚠️ As regras de comissão só têm efeito quando há um gateway de pagamento ativo. Em modo de pagamento direto, a comissão é sempre zero independentemente das regras configuradas.

---

## 📧 E-mails Automáticos

A plataforma envia e-mails automáticos em cada etapa importante:

| Evento | Quem recebe | Conteúdo |
|---|---|---|
| Nova reserva solicitada | Proprietário | Dados da reserva, link para confirmar/rejeitar |
| Reserva confirmada (modo online) | Cliente | Link para pagar a entrada via Mercado Pago |
| Reserva confirmada (modo direto) | Cliente | Instrução para pagar diretamente ao proprietário |
| Reserva rejeitada | Cliente | Informação da rejeição com motivo (se informado) |
| Pagamento online confirmado | Proprietário | Confirmação do recebimento da entrada |
| Pagamento direto registrado | Cliente | Confirmação de que o proprietário registrou o recebimento |
| Saldo presencial recebido | Cliente | Confirmação de recebimento do saldo — reserva concluída |
| Reembolso iniciado | Cliente | Confirmação do cancelamento, prazo e motivo |
| Verificação de e-mail | Cliente | Link para confirmar o endereço de e-mail |

> Todos os e-mails são enviados de forma assíncrona (fila) para não atrasar a resposta ao usuário. Em caso de falha, são reenviados automaticamente até 3 vezes.

---

## ❓ Perguntas Frequentes

**O cliente pode cancelar uma reserva?**  
Atualmente o cancelamento é feito pelo proprietário ou pelo administrador. A lógica de reembolso é aplicada automaticamente conforme o tipo de pagamento.

**O proprietário pode ter mais de um imóvel?**  
Sim, cada proprietário pode gerenciar quantos imóveis quiser.

**O que acontece se o cliente não pagar em 24 horas?**  
A reserva vai para o status **"Expirado"** automaticamente e o imóvel fica disponível novamente.

**O proprietário pode ver os dados do cliente?**  
Sim. No detalhe da reserva, o proprietário vê nome, e-mail, telefone e data de cadastro do hóspede.

**O que é o "Valor para reserva" diferente do preço do imóvel?**  
O preço do imóvel (ex.: R$ 1.000/mês) é o aluguel real, combinado diretamente com o proprietário.  
O "Valor para reserva" (ex.: R$ 200) é o valor pago para **confirmar e garantir** a reserva. Faz parte do aluguel total e é descontado no acerto final.

**O administrador pode alterar uma reserva já criada?**  
Sim. O admin pode alterar o status, dar baixa em pagamentos e adicionar observações. Os valores financeiros (snapshot) ficam travados para garantir transparência.

**A plataforma funciona sem gateway de pagamento configurado?**  
Sim. Sem gateway, todas as reservas operam em modo de **pagamento direto**: o cliente combina e paga o proprietário por Pix, dinheiro ou transferência, e o proprietário registra o recebimento no painel. Nesse modo, **a plataforma não cobra comissão**.

**Quando devo ativar o Mercado Pago?**  
Quando quiser que os clientes paguem online de forma automática e que a comissão da plataforma seja coletada automaticamente. Recomendado para quando o volume de reservas crescer e o processo manual se tornar trabalhoso.
