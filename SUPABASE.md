# Supabase — Painel de Devoluções

Projeto: `producao-ubs-fagro` · ID `yeburvkopwbmnfcmthtz` · sa-east-1 · https://yeburvkopwbmnfcmthtz.supabase.co
(projeto compartilhado com outros painéis; tudo daqui usa o prefixo `dev_`)

## Como funciona
- O painel (`index.html`) abre **vazio**. A base ativa é lida do Supabase por qualquer usuário (chave `anon`, somente leitura).
- **Atualizar dados** lê as planilhas no navegador, mostra pré-visualização e, com a **senha**, publica uma nova versão. Cada importação **substitui tudo** (versão anterior fica no histórico, até 30).
- **Desfazer última importação** (também com senha) reativa a versão anterior.
- A senha é validada **no servidor** (hash bcrypt em `dev_segredo`); não existe no código do site. Após 5 erros em 10 min o servidor bloqueia novas tentativas.
- A Base Regionais está embutida no `index.html` (`REGIONAIS_BASE`); para alterar, edite lá.

## Objetos
| Objeto | Função |
|---|---|
| `dev_import` | versões importadas (`payload` jsonb, `revertida`). RLS: anon só lê |
| `dev_segredo` | hash da senha. Sem acesso anon |
| `dev_tentativas` | log de tentativas de senha. Sem acesso anon |
| `dev_publicar(p_senha, p_payload, p_arquivos)` | RPC: cria nova versão |
| `dev_reverter(p_senha)` | RPC: desfaz a versão ativa |

## Trocar a senha (SQL, como administrador)
```sql
update public.dev_segredo set senha_hash = extensions.crypt('NOVA-SENHA', extensions.gen_salt('bf')) where id = 1;
```
> Nunca coloque a `service_role key` neste repositório nem em HTML.
