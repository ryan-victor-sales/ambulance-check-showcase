# Ambulance Check

![Ambulance Check](prints/banner.png)

Sistema que desenvolvi para substituir os formulários em papel de uma empresa de ambulâncias: conferência de materiais e equipamentos das viaturas, requisições, abastecimento e oficina, com um app Android para a equipe de plantão e um painel web para a chefia de enfermagem e para a gerência.

> Este repositório é uma **vitrine do projeto**. O sistema está em uso real, então o código-fonte não é publicado aqui — o que você encontra é a descrição do que foi construído, como funciona e as decisões por trás dele.

## O problema

A conferência das ambulâncias era feita em papel, a cada plantão, por função e por área de atuação. Papel se perde, chega tarde, não avisa quem ainda não conferiu e não gera histórico consultável. Faltas e danos em materiais só apareciam quando alguém lia a folha — se lesse.

Ao mesmo tempo, a operação não pode parar por falta de internet: viatura em área externa, base com conexão instável e aparelhos compartilhados entre profissionais que se revezam a cada turno.

## A solução

Um sistema em três partes, pensado para essa realidade:

- **App Android (Flutter/Dart), offline-first** — a equipe preenche o checklist sem internet; os dados ficam salvos no aparelho e sincronizam sozinhos quando a conexão volta.
- **Painel web (Flutter Web), por perfil de acesso** — chefia de enfermagem acompanha equipe e materiais; gerência acompanha abastecimento e oficina; administração cuida de usuários, aparelhos e manutenção do sistema. Cada perfil enxerga só o que é da sua área.
- **Backend no Supabase (PostgreSQL)** — regras de acesso validadas no servidor, armazenamento das fotos de evidência e histórico completo dos registros.

## Funcionalidades

- **Checklists por função e área** — técnico de enfermagem, socorrista e enfermeiro conferem o que é da sua responsabilidade, em viaturas básicas e de UTI, com itens, quantidades e estado do lacre (íntegro, violado ou sem lacre).
- **Cobertura do plantão** — o painel mostra, por turno, quem já conferiu e quem ainda falta, considerando escala, fins de semana e feriados.
- **Requisições de materiais com foto** — pedido de reposição com evidência fotográfica do item faltante ou danificado.
- **Abastecimento e oficina para a gerência** — registro com comprovante, fila de verificação, correções com justificativa (o original é preservado) e relatórios visuais com exportação em PDF.
- **Modelos editáveis pela chefia** — itens, quantidades e lotes dos checklists são ajustados no painel e valem para os próximos preenchimentos, sem precisar de nova versão do app.
- **Frota como fonte única** — viaturas cadastradas no servidor aparecem no app; offline, o app usa a última frota conhecida.
- **Atualização assistida** — o app avisa quando há versão nova e leva direto ao download; há builds para aparelhos 64-bit e 32-bit, porque parte da frota de celulares é antiga.
- **Aparelhos compartilhados** — dados pessoais do profissional não ficam salvos no celular: cada uso é identificado na hora, e só dados do aparelho (viatura, base, telefone) ficam pré-preenchidos.

## Telas

*Telas ilustrativas, geradas para esta vitrine com dados fictícios — nenhum dado real de operação aparece aqui.*

| App — checklist | Painel — cobertura do plantão |
| --- | --- |
| ![Checklist no app](prints/app-checklist.png) | ![Cobertura do plantão no painel](prints/painel-cobertura.png) |

## Arquitetura

![Arquitetura em alto nível](prints/arquitetura.png)

- O app grava tudo localmente (SQLite) e mantém uma fila de envio: nada se perde se a conexão cair no meio do plantão, e a sincronização acontece em segundo plano.
- O servidor valida cada envio e cada leitura por perfil (RLS e funções RPC no PostgreSQL): mesmo que alguém tente acessar fora do painel, a regra de quem vê o quê está no banco, não só na tela.
- Fotos de evidência e comprovantes ficam em armazenamento de arquivos, com limpeza assistida e backup antes de qualquer exclusão de dados antigos.

## Segurança e privacidade

- Acesso por perfil com separação real de áreas: quem cuida de equipe e materiais não vê abastecimentos, e vice-versa.
- Sessão com expiração e proteções contra uso indevido do painel.
- Nenhum dado pessoal do profissional fica gravado no aparelho compartilhado.
- Aparelhos podem ser identificados, nomeados e bloqueados pela administração.
- Cadastros novos no servidor são fechados: só entra quem a administração cria.

## Qualidade

- **669 testes automatizados** (334 no app, 335 no painel) cobrindo as regras que não podem quebrar: cobertura por função, separação de perfis, lacre que nunca bloqueia o envio, fila offline, entre outras.
- **Integração contínua** rodando a suíte a cada envio de código.
- Desenvolvimento em fatias pequenas e validadas, com a operação real guiando as decisões — inclusive simplificações pedidas por quem usa.

## Estado atual

A demonstração do sistema foi aprovada pela chefia de enfermagem e ele está em **período de teste de uso na base**, com a equipe registrando observações que viram ajustes em lotes. A distribuição do app é feita com APK assinado e aviso de atualização dentro do próprio app.

## Stack

Flutter/Dart (Android + Web) · SQLite local · Supabase (PostgreSQL, Auth, Storage) · Cloudflare Pages · GitHub Actions

## Direitos

© Ryan Victor Lima Sales. Todos os direitos reservados.

Este repositório contém apenas material de apresentação. O código-fonte, as regras de negócio detalhadas e a infraestrutura do sistema **não são públicos** e nenhuma licença de uso, cópia ou modificação é concedida por esta página.

Quer conversar sobre o projeto? Me encontra no [LinkedIn](https://www.linkedin.com/in/ryanvictorsales) ou pelo GitHub.
