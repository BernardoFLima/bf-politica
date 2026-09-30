# Política de privacidade pública — como publicar

> Existe por uma razão só: o app `bf-sistema` (ID `1112110608014888`) não sai do
> modo **desenvolvimento** sem uma URL de política de privacidade válida, e sem
> sair do desenvolvimento a API de Marketing devolve `API access blocked`.
>
> ⚠️ **Não apontar para a política de um cliente.** O app é da agência e lê
> dados de vários clientes; apontar para a página da clínica de um deles seria
> declaração falsa sobre quem trata o quê.

---

## O que este arquivo descreve

Foi escrito a partir do que o sistema **realmente** faz, não de um modelo
genérico — o esquema em `_SISTEMA/crm/sql/schema.sql` foi lido para isso:

| Tabela | O que guarda de pessoa |
|---|---|
| `leads` | nome, whatsapp, cidade, serviço |
| `clientes` | nome, empresa, whatsapp, instagram, site |
| `metricas_dia` | nada de pessoa — números por campanha e por dia |

O enquadramento na LGPD está declarado: a **empresa anunciante é controladora**
(ela decide coletar e é ela quem fala com o lead) e a **agência é operadora**
(trata por conta e ordem dela). É a leitura correta do art. 5º, VI e VII, e é o
que protege a agência de responder sozinha por dado que não é dela.

---

## Publicar no GitHub Pages

O repositório precisa ser **público** — Pages em repositório privado exige plano
pago, e a página é para ser lida por qualquer um mesmo.

⚠️ **Nada de `git init` aqui dentro.** O `_SISTEMA` já é um repositório, e um
`init` nesta pasta criaria repositório aninhado — o git passa a ignorar a pasta
no repositório de fora e o conteúdo some do histórico do sistema.

A fonte fica versionada no `_SISTEMA`, e só esta pasta é publicada, com
`subtree`. Fonte única, sem cópia para manter em dia.

### Uma vez

1. Crie o repositório **`bf-politica`** em github.com/new — **Público**, e
   **sem** README, .gitignore ou licença. Qualquer arquivo inicial faz o
   primeiro envio ser recusado.

2. Ligue o repositório e publique a pasta:

```bash
cd "_SISTEMA"
git remote add politica https://github.com/BernardoFLima/bf-politica.git
git subtree push --prefix=politica-publica politica main
```

3. **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save.**

Em 1 a 2 minutos a página fica em:

```
https://bernardoflima.github.io/bf-politica/
```

Abra para confirmar que carregou antes de colar no Meta.

### Nas próximas vezes

Edite o `index.html`, atualize a data no topo, e:

```bash
cd "_SISTEMA"
git add politica-publica && git commit -m "Atualizar a politica"
git subtree push --prefix=politica-publica politica main
```

## Colar no app do Meta

**developers.facebook.com** → app `bf-sistema` → **Configurações do app → Básico**:

| Campo | Valor |
|---|---|
| URL da Política de Privacidade | `https://bernardoflima.github.io/bf-politica/` |
| URL dos Termos de Serviço | a mesma URL |
| URL de instruções de exclusão de dados | `https://bernardoflima.github.io/bf-politica/#exclusao` |

Os dois últimos estão hoje com `https://www.facebook.com/`, que é marcador de
quem criou o app às pressas. Não bloqueiam, mas são declaração errada.

Salve, e então vire a chave **Modo do aplicativo: desenvolvimento → Ao vivo**.

⚠️ Se depois de ir ao vivo a API continuar devolvendo `API access blocked`, o
problema é outro: falta a permissão **`ads_read`** no token, ou o usuário do
token não tem acesso à conta de anúncios. São checagens diferentes, em
**Ferramentas → Explorador da Graph API**.

---

## Manutenção

O arquivo é HTML puro, sem dependência. Para mudar o texto, edite
`index.html`, atualize a data no topo e faça `git push` — o Pages republica
sozinho.

Se um dia a agência tiver domínio próprio, aponte um CNAME e troque a URL no
app; o conteúdo continua o mesmo.
