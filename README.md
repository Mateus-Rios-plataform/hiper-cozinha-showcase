# Hiper Cozinha

**Sistema de gestão de cozinha e de inscrições para eventos de clubes e igrejas.**
Quem organiza o evento se inscreve e escolhe o pacote de alimentação; quem cozinha sabe, dia a dia, quantas refeições preparar, de que tipo e com que insumos.

> **Sobre este repositório.** É uma **vitrine**: explica o que o sistema faz, como foi desenhado e como foi construído. O código-fonte é privado, porque o produto poderá ser vendido.

![Go](https://img.shields.io/badge/Go-backend-00ADD8?logo=go&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)

## O problema

Cozinhas que atendem **grandes clubes, igrejas e eventos** lidam com centenas de pessoas ao mesmo tempo. Sem sistema, a conta não fecha: não se sabe ao certo quantas refeições sairão em cada dia, quantas são inteiras, quantas são meias porções e quantas são isentas, e a compra de insumos vira palpite. Cada grupo e cada pessoa tem necessidades próprias durante o evento, e a cozinha precisa enxergar tudo isso em um só lugar.

## O que o sistema faz

- **Eventos e inscrições.** Cada evento tem um link público. Clubes e igrejas fazem inscrições institucionais e escolhem pacotes (refeição inteira, meia e isenta).
- **Painel da cozinha.** Refeições por dia, por tipo e por grupo, e relatório para a equipe.
- **Planejamento da cozinha.** Cardápio, fichas técnicas, receitas, insumos, produção, lista de compras e simulador de quantidades.
- **Financeiro por evento.**
- **Check-in e conferência** no dia do evento.
- **Usuários por papel:** administração, secretaria, departamental, check-in e cozinha, cada um vendo só o que precisa.
- **Notificações** para os participantes.

## Como é construído

```mermaid
flowchart LR
  Navegador --> App[Aplicação em Go]
  Publico[Link público do evento] --> App
  App --> DB[(PostgreSQL)]
```

| Camada | Tecnologia |
|---|---|
| Backend | Go, biblioteca padrão (sem framework) |
| Banco | PostgreSQL 16 com migrations versionadas |
| Frontend | HTML, CSS e JavaScript puros |
| Infraestrutura | Docker e Docker Compose |

## Decisões de engenharia que valem destaque

- **Sem framework, de propósito.** Menos dependências para manter e auditar, e o comportamento fica explícito.
- **Autorização por papel em cada rota,** com sessão em cookie `HttpOnly` e política de segurança de conteúdo (CSP) bloqueante.
- **Banco com usuário de execução sem permissão de alterar o schema.** Mudanças de estrutura passam só pelas migrations.
- **Cadastro público fechado:** quem cria contas é a administração.
- **Banco limpo na entrega:** a base sai sem dados de exemplo e sem contas de teste.

## Qualidade e segurança

- Testes unitários e **mais de 130 cenários de ponta a ponta** passando na última rodada completa.
- Revisão de segurança por etapa: configurações inseguras e APIs com risco de uso indevido. Os achados foram corrigidos antes de avançar.
- Verificação visual das telas a cada mudança de interface.

## Como foi construído com IA

Cada etapa seguiu o mesmo processo: pedido reescrito e confirmado, **plano aprovado antes do código**, testes primeiro, implementação por partes, revisão independente de código e de segurança e verificação real. A IA escreve e revisa, mas nada é dado como pronto sem prova (teste rodando, tela conferida, relatório de segurança).

## Roadmap

- [x] Eventos, inscrições institucionais, papéis e check-in
- [x] Painel e relatório da cozinha
- [x] Cardápio, fichas técnicas, produção, compras e financeiro
- [x] Banco limpo para entrega
- [ ] Verificação final e varredura estática de segurança
- [ ] Pagamentos online
- [ ] Estoque

---

## English summary

**Hiper Cozinha** is a kitchen-management and registration system for large events run by clubs and churches. Groups register and pick meal packages (full, half, exempt); the kitchen sees daily meal counts, recipes, purchasing and event finances. Built in Go (standard library) with PostgreSQL and Docker, with per-role authorization and over 130 end-to-end test scenarios. This repository is a showcase; the source code is private.

## Direitos

© 2026 Mateus Rios. Todos os direitos reservados. Este repositório é uma apresentação do projeto; não concede licença de uso do código.
