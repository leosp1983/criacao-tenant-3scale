# criacao-tenant-3scale

## Objetivo

Cria e ativa um tenant (account) no 3scale, integra-o com o RHSSO e registra o token de admin gerado.

## Ambientes

- Desenvolvimento
- Homologação
- Produção

## Legenda

- `https://aap.example.com` → Console Ansible.
- `https://master.api.ocpdh.example.com/` → 3scale desenvolvimento e homologação.
- `https://master.api.ocppr.example.com/` → 3scale produção.

## Como funciona

O playbook (`3scale.yml`) roda em `localhost` e executa a role do ambiente correspondente (`desenvolvimento`/`homologacao`/`producao`):

1. Verifica se o tenant `{{ tnt }}` já existe.
2. Se não existir, cria o tenant e o usuário `svc_devops`, e ativa a conta.
3. Cria a integração de autenticação com o realm `3scale-infra` do RHSSO.
4. Grava o token de admin gerado em `tokens/tokens-corp.yaml` (dev/hml) ou `tokens/tokens-prod.yml` (produção), em `jumphost3.example.local`, e faz commit/push desse arquivo no próprio repositório.

## Requisitos

- Acesso à API master do 3scale (corporativo e produção) e ao RHSSO.
- Acesso SSH a `jumphost3.example.local`, com uma cópia deste repositório em `/root/git/criacao-tenant-3scale` e permissão de push configurada.
- `xmllint` disponível no host de execução.

## Uso

```bash
ansible-playbook 3scale.yml --vault-password-file .vault_pass \
  -e ambiente=desenvolvimento -e tnt=nome-do-tenant
```

## Variáveis

- `ambiente`: `desenvolvimento`, `homologacao` ou `producao`.
- `tnt`: nome do tenant (account) a criar no 3scale.
- `token_master_ocpdh` / `token_master_ocppr`: token master da API do 3scale corporativo/produção (vault, `group_vars/all.yml`).
- `tenant_admin_password`: senha do usuário `svc_devops` criado em cada novo tenant (vault, `group_vars/all.yml`).
- `rhsso_client_secret_dev` / `rhsso_client_secret_hml` / `rhsso_client_secret_prd`: client secret da integração com o RHSSO em cada ambiente (vault, `group_vars/all.yml`).
- `user` / `pass`: credencial SSH de `jumphost3.example.local` (vault, `group_vars/all.yml`).

## Segurança

Este projeto tinha o mesmo problema já identificado em `create-tnt-3scale-1`: os arquivos `tokens/tokens-corp.yaml` e `tokens/tokens-prod.yml` continham dezenas de tokens de admin reais (um por tenant já criado), incluindo os nomes reais dos tenants/clientes. Ambos os arquivos foram excluídos do repositório e substituídos por `.example` com um placeholder — os arquivos reais devem ser recriados localmente (vazios) e são ignorados pelo git (`.gitignore`). **Recomenda-se revogar/rotacionar todos os tokens que estavam nesses arquivos.** Além disso, a senha padrão do usuário `svc_devops` (`tenant_admin_password`) e os três client secrets da integração com o RHSSO (um por ambiente) estavam hardcoded em texto puro nas roles — convertidos para variáveis vaultadas, com a mesma recomendação de rotação. Hostnames internos (`jaen04.orizon.local`), o domínio de e-mail da empresa (`orizon.com.br`) e a URL do GitLab interno (`git.orizon.com.br`) foram substituídos por valores genéricos. O `group_vars/all.yml` é um arquivo inteiro criptografado com `ansible-vault` e foi mantido como está.
