# Documentação de CI para o Projeto Back-End (Spring Boot)

Este documento explica a estratégia de pipelines de integração contínua (CI) configurada para o projeto back-end em Spring Boot. O CI é dividido por arquivos YAML específicos para cada branch, permitindo controle e otimização nas diferentes etapas de testes e builds de acordo com o propósito de cada branch.

---

## Estrutura de Arquivos de CI

Cada branch possui seu próprio arquivo YAML na pasta `.github/workflows/`, configurado para rodar apenas os testes e processos necessários para aquela etapa do fluxo de desenvolvimento. A divisão de arquivos facilita a manutenção e evita execuções desnecessárias.

### Arquivos YAML

- `ci-teste.yml` – Pipeline para a branch `teste`.
- `ci-byte.yml` – Pipeline para branches `byte-*`.
- `ci-dev.yml` – Pipeline para a branch `dev`.
- `ci-hotfix.yml` – Pipeline para branches `hotfix-*`.
- `ci-main.yml` – Pipeline para a branch `main`.

---

## Descrição dos Pipelines para Cada Branch

### `ci-teste.yml`
Executa na branch `teste`:
- Compilação do projeto.
- Testes unitários.
- Testes de integração para validação antes de promover o código para `dev`.

### `ci-byte.yml`
Executa nas branches `byte-*`:
- Compilação do projeto.
- Testes unitários.

### `ci-dev.yml`
Executa na branch `dev`:
- Compilação do projeto.
- Testes unitários.
- Testes de integração completos para validação de novas features e fixes.

### `ci-hotfix.yml`
Executa nas branches `hotfix-*`:
- Compilação do projeto.
- Testes unitários e de integração para assegurar que correções não afetem funcionalidades.

### `ci-main.yml`
Executa na branch `main`:
- Compilação final do projeto.
- Deploy automatizado.
- Testes unitários e de integração completos, garantindo que o código esteja pronto para produção.

---

## Motivo para a Divisão dos Arquivos

Cada arquivo YAML é configurado para rodar em uma branch específica, evitando que etapas de CI desnecessárias sejam executadas em branches que não precisam de determinadas verificações. Esta abordagem aumenta a eficiência do pipeline e facilita a manutenção e leitura dos workflows para cada etapa do ciclo de desenvolvimento.
