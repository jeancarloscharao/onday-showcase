# 🧠 Arquitetura do Onday

## Visão geral

O **Onday** é uma plataforma SaaS de anúncio e reserva de imóveis (temporada, aluguel e venda), projetada para conectar **hóspedes**, **proprietários** e **administradores** em um único fluxo: descoberta, disponibilidade, reserva, pagamento e repasse financeiro. A solução foi estruturada com vitrine pública moderna e painéis operacionais dedicados, com foco em transparência e rastreabilidade.

---

## Objetivo arquitetural

A arquitetura do Onday foi pensada para atender quatro objetivos principais:

* centralizar anúncio, reserva e financeiro em um único produto
* garantir disponibilidade confiável (reservas + bloqueios + calendário liberado)
* separar experiências por perfil (cliente, proprietário, admin)
* permitir evolução do domínio financeiro sem quebrar o histórico das reservas

---

## Domínios funcionais da plataforma

A solução está organizada em domínios que refletem o ciclo real de anúncio e reserva.

### 1. Catálogo de imóveis

O módulo de catálogo concentra os artefatos do anúncio:

* **Imóveis** com tipo de transação (temporada, aluguel, venda) e status de publicação
* **Fotos**, características e localização (cidade / bairro)
* **Capacidade de hóspedes** e precificação por pessoa extra
* **Valor para reserva** separado do preço base da diária/mês

Somente imóveis **publicados** aparecem na vitrine. O fluxo típico passa por rascunho, revisão e aprovação administrativa.

### 2. Disponibilidade

A disponibilidade é o núcleo de confiança da plataforma:

* **Reservas ativas** ocupam o calendário (aguardando confirmação, pagamento, paga, confirmada)
* **Bloqueios** marcam períodos indisponíveis (uso próprio, manutenção, locação externa)
* **Períodos liberados na plataforma** (calendário positivo) restringem a reserva online às janelas negociáveis no sistema

O serviço de disponibilidade calcula conflitos e monta o payload usado pelo calendário da vitrine (`uses_platform_calendar` + intervalos indisponíveis).

### 3. Reservas e ciclo de vida

A reserva modela o ciclo completo entre cliente e proprietário:

* solicitação com datas e número de hóspedes
* confirmação ou rejeição pelo proprietário
* pagamento (online ou direto)
* expiração automática
* conclusão após baixa de saldos
* cancelamento com reembolso

Os status formam uma máquina de estados explícita, com ações de painel alinhadas a cada etapa.

### 4. Financeiro e pagamentos

O domínio financeiro separa **cálculo**, **cobrança** e **configuração**:

* snapshot financeiro imutável na criação da reserva
* entrada online + saldo presencial
* comissão da plataforma e taxa do gateway
* regras de comissão por proprietário ou imóvel (com prioridade)
* cobranças de aluguel mensal (aluguel, caução, extras)
* integração com Mercado Pago quando o gateway está ativo

Quando não há gateway ativo, o modo de pagamento direto zera a comissão — coerente com a ausência de retenção automática.

### 5. Gestão de usuários e painéis

O sistema diferencia superfícies e responsabilidades:

* **Cliente** — vitrine autenticada, favoritos, reservas e pagamento
* **Proprietário** — CRUD de imóveis, bloqueios, datas liberadas, confirmação e baixas
* **Admin** — moderação, finanças, gateways, usuários e suporte operacional

---

## Arquitetura lógica da solução

A arquitetura do Onday pode ser entendida em camadas.

### Camada de apresentação

Responsável pela interação com os usuários, contemplando:

* vitrine pública (Inertia + Vue)
* área do cliente
* painel do proprietário (Filament)
* painel administrativo (Filament)

Cada superfície expõe apenas as ações e a visão adequadas ao perfil.

### Camada de aplicação

Centraliza os fluxos de negócio, como:

* listagem e filtros de imóveis (incluindo datas e capacidade)
* solicitação e transição de status de reservas
* resolução de gateway e percentual de comissão
* cálculo do resumo financeiro
* webhooks / confirmação de pagamento
* notificações e e-mails assíncronos

É nessa camada que a plataforma orquestra o ciclo descoberta → reserva → pagamento → conclusão.

### Camada de domínio

Concentra as regras centrais do produto, como:

* publicação e moderação de imóveis
* conflito de datas (reservas × bloqueios × períodos liberados)
* validação de capacidade de hóspedes e preço por pessoa extra
* prioridade de regras de comissão (imóvel → proprietário → padrão)
* imutabilidade do snapshot financeiro após a criação da reserva
* reembolso conforme o tipo de pagamento (online vs presencial)

Essa separação fortalece a coerência do produto e facilita evolução sem acoplar UI ao cálculo.

### Camada de dados

Responsável pela persistência das entidades principais, incluindo:

* usuários, proprietários e permissões
* cidades, bairros e imóveis
* fotos, características e favoritos
* bloqueios e períodos liberados (bookable periods)
* reservas, pagamentos e cobranças (rental payments)
* gateways, configurações financeiras e regras de comissão

A estrutura preserva rastreabilidade operacional e histórica do financeiro.

---

## Multi-painel e isolamento de contexto

O Onday não é apenas um site de anúncios: ele opera como um produto com **três contextos de uso** sobre o mesmo domínio.

### Benefícios da abordagem

* experiência pública otimizada para conversão (vitrine)
* operação do proprietário focada em confirmação e baixa
* administração com visão global financeira e de moderação
* redução de acoplamento entre marketing e backoffice

O isolamento é reforçado por roles (Spatie Permission) e por painéis Filament separados (`/admin` e `/owner`).

---

## Controle de acesso

A separação de perfis define a superfície de acesso e a profundidade operacional de cada tipo de usuário.

### Perfis principais

* **Admin**: moderação, finanças, gateways, usuários e ações de suporte
* **Proprietário**: gestão dos próprios imóveis e reservas
* **Cliente**: busca, favoritos, solicitação e acompanhamento de reservas

Essa distinção garante segurança funcional e melhor experiência por contexto de uso.

---

## Mecanismos de governança do fluxo

Um dos diferenciais arquiteturais do Onday é a presença de mecanismos nativos de governança operacional e financeira.

### Disponibilidade automática

A plataforma consolida proativamente:

* reservas que ocupam o calendário
* bloqueios manuais
* restrições do calendário positivo

Isso reduz “overbooking” e inconsistência entre anúncio e agenda real.

### Snapshot financeiro

Os valores calculados na criação da reserva ficam travados. Assim, mudanças posteriores de comissão ou gateway **não reescrevem** o histórico já acordado com o cliente.

### Expiração e reembolso

Reservas sem pagamento no prazo expiram automaticamente. Cancelamentos disparam reembolso online (API do gateway) ou registro de devolução presencial, liberando as datas novamente.

### Notificações assíncronas

E-mails de solicitação, confirmação, pagamento, baixa e reembolso são enviados via fila, com retentativas — sem bloquear a resposta ao usuário.

---

## Fluxo operacional típico

A jornada de uso da plataforma segue uma sequência coerente:

1. cadastro e verificação de e-mail do cliente
2. cadastro do imóvel pelo proprietário (ou admin)
3. revisão e publicação pelo administrador
4. busca na vitrine com filtros e datas
5. solicitação de reserva com hóspedes
6. confirmação ou rejeição pelo proprietário
7. pagamento online ou registro de pagamento direto
8. check-in e eventual baixa do saldo presencial
9. conclusão da reserva e acompanhamento financeiro no admin

Esse fluxo demonstra que a arquitetura cobre o ciclo completo — não apenas a listagem de anúncios.

---

## Diferenciais arquiteturais

Os principais diferenciais do Onday são:

* calendário de disponibilidade com modo positivo (janelas liberadas na plataforma)
* dualidade de pagamento (gateway online × pagamento direto)
* snapshot financeiro imutável e regras de comissão priorizadas
* multi-painel (Inertia/Vue + Filament Admin + Filament Owner)
* cobranças de aluguel mensal além da taxa de reserva
* notificações assíncronas alinhadas a cada transição de status

Esses pontos reforçam a plataforma como solução de marketplace imobiliário com profundidade operacional e financeira.

---

## Stack tecnológica

| Camada | Tecnologia |
|--------|------------|
| Backend | Laravel 13, PHP 8.3 |
| Vitrine / Cliente | Inertia.js, Vue 3, Vite, Tailwind CSS |
| Painéis | FilamentPHP 5 |
| Autorização | Spatie Laravel Permission |
| Pagamentos | Mercado Pago (DX PHP) |
| Infra local | Docker / Laravel Sail |
| Testes | PHPUnit / Pest + Playwright (E2E) |

---

## Escalabilidade e evolução

A estrutura funcional atual permite evolução em várias frentes:

* aprofundamento de métricas e dashboards financeiros
* mais gateways de pagamento
* automações de pricing e ocupação
* cancelamento iniciado pelo cliente com políticas de reembolso
* multi-tenant explícito por marca/região (white-label)

A arquitetura favorece crescimento incremental sem perder consistência conceitual.

---

## Conclusão

O Onday não foi desenhado apenas como um site de anúncios, mas como uma plataforma de reservas orientada a disponibilidade, confirmação e financeiro. Sua arquitetura combina vitrine de conversão, operação do proprietário e governança administrativa, o que o posiciona como um produto SaaS com proposta clara de valor para o mercado de temporada e aluguel.
