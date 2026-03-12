# BackupPro - Backup de Workflows e Credenciais do n8n no GitHub

Sistema completo de backup automatizado para o n8n que salva seus workflows e credenciais diretamente no GitHub.

## Workflows Inclusos

| Arquivo | Descricao |
|---------|-----------|
| `workflows/BackupPro-GitHub.json` | Workflow principal de backup automatico |
| `workflows/restauradorCredenciais.json` | Workflow para restaurar credenciais do backup |

---

## BackupPro - GitHub

Workflow principal que faz backup automatico dos seus workflows e credenciais do n8n para um repositorio no GitHub.

### Funcionalidades

- **Backup automatico** - Roda diariamente as 2h da manha (configuravel)
- **Workflows + Credenciais** - Faz backup de ambos (configuravel)
- **Deteccao de mudancas** - Atualiza apenas arquivos que mudaram
- **Criacao automatica** - Cria arquivos novos se nao existirem no GitHub
- **Sanitizacao de nomes** - Remove acentos e caracteres especiais dos nomes dos arquivos
- **Filtra arquivados** - Ignora workflows arquivados automaticamente
- **Notificacoes** - Envia resumo via webhook (opcional)

### Estrutura de Pastas no GitHub

```
backups/
├── workflows/
│   ├── Meu-Workflow.json
│   └── Outro-Workflow.json
└── credentials/
    ├── Minha-Credencial.json
    └── Outra-Credencial.json
```

### Configuracao

Apos importar o workflow, abra o no **"configuracoes"** e preencha:

| Campo | Descricao | Exemplo |
|-------|-----------|---------|
| `github.owner` | Seu usuario do GitHub | `meuusuario` |
| `github.repo` | Nome do repositorio | `backup-n8n` |
| `github.branch` | Branch do repositorio | `main` |
| `github.basePath` | Pasta base dos backups | `backups/` |
| `backup.workflows` | Ativar backup de workflows | `true` |
| `backup.credentials` | Ativar backup de credenciais | `true` |
| `notifications.enabled` | Ativar notificacoes | `false` |
| `notifications.webhookUrl` | URL do webhook para notificacoes | `https://...` |

### Credenciais Necessarias

1. **GitHub Account** - Token de acesso pessoal do GitHub com permissao de leitura/escrita em repositorios
2. **n8n API** - Credencial da API do n8n (para buscar os workflows)

---

## Restaurador de Credenciais

Workflow auxiliar que restaura as credenciais salvas no backup do GitHub de volta para o n8n.

### Como Funciona

1. Lista todos os arquivos na pasta `backups/credentials` do seu repositorio GitHub
2. Baixa cada arquivo JSON
3. Salva como arquivo temporario no servidor do n8n

### Configuracao

Apos importar, edite o no **"listarCredenciais"** e preencha:

| Campo | Descricao |
|-------|-----------|
| `Owner` | Seu usuario do GitHub |
| `Repository` | Nome do repositorio de backup |
| `File Path` | Caminho das credenciais (ex: `backups/credentials`) |

### Credenciais Necessarias

1. **GitHub Account** - Mesmo token usado no workflow de backup

---

## Como Usar

### 1. Pre-requisitos

- n8n instalado e rodando
- Conta no GitHub
- Token de acesso pessoal do GitHub ([como criar](https://docs.github.com/pt/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens))
- Repositorio no GitHub para armazenar os backups

### 2. Importar os Workflows

1. No n8n, va em **Workflows** > **Importar de arquivo**
2. Selecione `workflows/BackupPro-GitHub.json`
3. Repita para `workflows/restauradorCredenciais.json`

### 3. Configurar Credenciais

1. No n8n, va em **Credenciais** e crie:
   - **GitHub API**: com seu token de acesso pessoal
   - **n8n API**: com a URL da sua instancia e API key

### 4. Configurar e Ativar

1. Abra o workflow **BackupPro - GitHub**
2. Edite o no **"configuracoes"** com seus dados
3. Conecte as credenciais nos nos que precisam
4. Ative o workflow

O backup vai rodar automaticamente todos os dias as 2h. Voce pode alterar o horario no no **"Schedule Trigger"**.

---

## Perguntas Frequentes

**O backup salva as senhas das credenciais?**
Sim, o comando `npx n8n export:credentials --all` exporta as credenciais com os dados encriptados. Elas sao salvas de forma segura.

**Posso fazer backup apenas de workflows, sem credenciais?**
Sim! No no de configuracoes, mude `backup.credentials` para `false`.

**Como restaurar um workflow do backup?**
Basta ir no GitHub, copiar o conteudo do arquivo JSON e importar no n8n.

**O workflow ignora workflows arquivados?**
Sim, workflows com `isArchived: true` sao automaticamente filtrados.

---

## Licenca

Este projeto e de uso livre. Sinta-se a vontade para usar, modificar e compartilhar.
