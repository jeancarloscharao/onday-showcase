# 🏠 Onday — Anúncios e reservas de imóveis sem atrito

O Onday é uma plataforma SaaS de **anúncio e reserva de imóveis** (temporada, aluguel e venda), criada para resolver um problema comum no litoral e em mercados de temporada:

👉 imóveis espalhados em WhatsApp e planilhas, falta de disponibilidade confiável e pagamento desorganizado entre hóspede e proprietário.

[![🎥 Assista à demonstração](https://img.youtube.com/vi/W6mzbgk_m6k/maxresdefault.jpg)](https://www.youtube.com/watch?v=W6mzbgk_m6k)

A proposta é simples: **conectar vitrine pública, área do cliente, painel do proprietário e administração** em um único fluxo — com calendário, confirmação, pagamento e repasse financeiro.

---

## 🎯 Problema que resolve

Em muitos anúncios de temporada e aluguel:

* disponibilidade fica no “combinado” (WhatsApp, planilha, agenda pessoal)
* o cliente não sabe se a data está realmente livre
* o proprietário perde o controle de solicitações e pagamentos
* a comissão da plataforma (quando existe) não tem rastreabilidade

O Onday organiza esse cenário com busca filtrada, calendário de disponibilidade, fluxo de reserva e resumo financeiro transparente.

---

## ⚙️ Principais funcionalidades

### 🏡 Vitrine pública

* Listagem de imóveis com filtros (cidade, tipo, preço, quartos, capacidade de hóspedes)
* Filtro por datas (check-in / check-out) com indisponibilidade real
* Detalhe do imóvel com comodidades, preço e valor para reserva
* Favoritos e solicitação de reserva autenticada

### 📅 Disponibilidade e calendário

* **Modo padrão** — qualquer dia livre, exceto bloqueios e reservas ativas
* **Calendário positivo (plataforma)** — o proprietário libera só as janelas negociáveis online
* **Bloqueios** — uso próprio, manutenção ou locação fora do sistema
* API de disponibilidade para o calendário do visitante

### 🔄 Fluxo de reserva

* Cliente solicita com datas e número de hóspedes
* Proprietário confirma ou rejeita (prazo típico de 24h)
* Pagamento online (Mercado Pago) ou pagamento direto ao proprietário
* Expiração automática se o pagamento não ocorrer a tempo
* Cancelamento com reembolso (online ou registro presencial)

### 💰 Financeiro

* Snapshot financeiro travado na criação da reserva
* Entrada online + saldo presencial
* Comissão da plataforma e taxa de gateway configuráveis
* Regras de comissão por proprietário ou por imóvel
* Cobranças de aluguel mensal (aluguel, caução, extras)

### 👥 Perfis e painéis

* **Cliente** — conta, favoritos, minhas reservas e pagamento
* **Proprietário** — imóveis, bloqueios, datas liberadas, confirmação e baixa
* **Admin** — moderação, finanças, gateways, usuários e suporte operacional

---

## 🧠 Diferenciais técnicos

* 🔍 **Disponibilidade confiável**
  * união de reservas ativas, bloqueios e períodos liberados na plataforma

* 💳 **Dois modos de pagamento coexistem**
  * gateway online (Mercado Pago) ou pagamento direto, conforme configuração

* 📊 **Resumo financeiro transparente**
  * entrada, comissão, taxa do gateway e repasse ao proprietário

* 🧩 **Arquitetura multi-painel**
  * site Inertia/Vue + Filament Admin + Filament Owner

---

## 🏗️ Arquitetura

* **Backend:** Laravel 13 / PHP 8.3
* **Frontend público:** Inertia.js + Vue 3 + Vite + Tailwind CSS
* **Painéis:** FilamentPHP (Admin e Proprietário)
* **Permissões:** Spatie Laravel Permission
* **Pagamentos:** Mercado Pago
* **Infra:** Docker / Laravel Sail

📄 Detalhes completos: [Arquitetura do sistema](./docs/arquitetura.md)

📋 Regras de negócio (linguagem acessível): [Regras de negócio](./docs/regras-de-negocio.md)

---

## 🔄 Fluxo de uso

1. Cadastro e verificação de e-mail do cliente
2. Proprietário cadastra imóvel (rascunho → revisão)
3. Admin aprova e publica o anúncio
4. Cliente busca, filtra por datas/capacidade e solicita reserva
5. Proprietário confirma ou rejeita
6. Cliente paga entrada online (ou combina pagamento direto)
7. Check-in com eventual saldo presencial
8. Proprietário dá baixa; reserva é concluída
9. Admin acompanha métricas, comissões e gateways

---

## 📸 Demonstração

![Home](./assets/home.png)

![Busca de imóveis](./assets/busca.png)

![Detalhe do imóvel](./assets/detalhe-imovel.png)

![Minhas reservas](./assets/minhas-reservas.png)

![Resumo financeiro da reserva](./assets/resumo-financeiro.png)

![Painel do proprietário](./assets/painel-proprietario.png)

![Cadastro de imóvel](./assets/cadastro-imovel.png)

![Admin — reservas](./assets/admin-reservas.png)

![Admin — configurações financeiras](./assets/admin-financeiro.png)

---

## 🔗 Acesso

👉 Disponível para testes: https://onday.jeancarlos.com.br/

| Área | Caminho |
|------|---------|
| Site público | `/` |
| Cliente | `/minha-conta`, `/minhas-reservas` |
| Proprietário | `/owner` |
| Admin | `/admin` |

---

## 🧠 Decisões arquiteturais

* Separação clara entre vitrine (Inertia/Vue) e operação (Filament)
* Snapshot financeiro imutável após a criação da reserva
* Comissão zerada automaticamente quando não há gateway ativo
* Calendário positivo para coexistir com aluguel fora da plataforma
* Notificações e e-mails assíncronos via fila

---

## 🚧 Status

Em evolução contínua com foco em confiabilidade do calendário, experiência de reserva e operação financeira.

---

## 👨‍💻 Autor

Jean Carlos Charão Sabino  
🔗 https://jeancarlos.com.br  
🔗 https://www.linkedin.com/in/jeancarloscharaosabino/
