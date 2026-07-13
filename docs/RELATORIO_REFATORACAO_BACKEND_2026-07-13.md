# Relatório da reorganização do backend Django

## 1. Estrutura anterior

- pacote transversal em `backend/core` fora de `backend/apps`;
- configuração Django em `backend/elo_terapeutico`;
- client HTTP do Asaas dentro da camada de services de billing;
- referências ao namespace antigo espalhadas por código, testes, Docker, CI e documentação;
- ausência de uma verificação automatizada para impedir regressões estruturais.

## 2. Estrutura final

- core canônico em `backend/apps/core` com label Django `core` preservado;
- configuração centralizada em `backend/config`;
- settings separados em `base`, `development`, `production` e `test`;
- integração Asaas em `backend/infrastructure/payments/asaas/client.py`;
- logging de acesso sensível no domínio de auditoria;
- notificações técnicas em `backend/infrastructure/messaging`;
- validação arquitetural em `backend/quality/check_backend_architecture.py`.

## 3. Tratamento do core externo

- `audit.py` foi classificado como responsabilidade do domínio de auditoria;
- `integrations/notifications.py` foi classificado como infraestrutura de mensageria;
- `pagination.py` foi movido para `apps/core/api`;
- exceptions, validators, fields, segurança e componentes transversais do admin permaneceram no core canônico;
- testes do core permaneceram próximos ao app;
- `backend/core` foi removido integralmente;
- imports antigos foram atualizados sem aliases permanentes.

## 4. Apps reorganizados

- `core`: pacote canônico e testes arquiteturais;
- `audit`: service transversal de logging de acesso;
- `billing`: porta do gateway mantida no domínio e adapter Asaas movido para infrastructure.

## 5. Services e integrações

A interface e as exceções do gateway continuam no domínio `billing`. A implementação HTTP do Asaas passou para a camada de infraestrutura, mantendo o fluxo `view -> service -> adapter`.

## 6. Views e selectors

Os contratos HTTP existentes foram preservados. A alteração não renomeia endpoints, models, tabelas ou labels de apps. A verificação arquitetural bloqueia chamadas ao adapter antigo e referências aos pacotes removidos.

## 7. Configurações atualizadas

Foram atualizados settings, URLs, ASGI, WSGI, `manage.py`, Docker, scripts, pytest, workflows, exemplos de ambiente e documentação por substituição controlada de namespaces.

## 8. Testes e validação

- teste de unicidade do app `core`;
- teste de ausência dos pacotes legados;
- verificador estático de imports e destinos obrigatórios;
- `python manage.py check`, migrations, pytest, Ruff e mypy permanecem como checks obrigatórios da CI do repositório.

## 9. Compatibilidade

- migrations não foram alteradas ou apagadas;
- app labels e nomes de tabelas foram preservados;
- endpoints e contratos do frontend não foram alterados;
- não foi criado alias permanente para `core` ou `elo_terapeutico`.

## 10. Pendências e riscos

A suíte completa depende das dependências e serviços configurados na CI. Qualquer falha de runtime deve bloquear o merge até ser corrigida; este relatório não substitui os resultados dos workflows do Pull Request.
