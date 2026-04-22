# 🚀 Primeiros Passos com Git e GitHub

Este guia contém os comandos essenciais para configurar, gerenciar e enviar seu código para o GitHub, incluindo o uso de chaves SSH para conexões seguras.

## 🛠️ Passo a Passo para Repositórios Novos

Se você criou uma pasta no PC e quer enviá-la ao GitHub, siga esta sequência:

1. **Inicializar o Git:** `git init`
2. **Preparar os arquivos:** `git add .`
3. **Salvar o progresso:** `git commit -m "primeiro commit"`
4. **Definir a Branch Principal:** `git branch -M main`
5. **Conectar ao GitHub:**  
   `git remote add origin https://github.com`
6. **Enviar para o Servidor:** `git push -u origin main`

---

## 🔑 Configurando Chave SSH

A chave SSH permite que você envie código para o GitHub sem precisar digitar sua senha ou Token toda vez.

### 1. Gerar a chave no terminal
Use o comando abaixo (substitua pelo seu e-mail):
```bash
ssh-keygen -t ed25519 -C "seu-email@exemplo.com"
```
*Aperte **Enter** em todas as perguntas para usar as configurações padrão.*

### 2. Copiar a chave pública
Exiba o código da chave para copiar:
```bash
cat ~/.ssh/id_ed25519.pub
```

### 3. Adicionar ao GitHub
1. Vá em **Settings** > **SSH and GPG keys** > **New SSH Key**.
2. Cole o código que começa com `ssh-ed25519`.

### 4. Testar a conexão
```bash
ssh -T git@github.com
```

---

## ⚠️ Observações Importantes

*   **Redes Restritas (Escolas/Empresas):** Muitas redes bloqueiam a **porta 22** (usada pelo SSH). Se o comando `ssh -T` der erro de conexão, utilize o método **HTTPS** com um **Personal Access Token (PAT)**.
*   **Trocar de HTTPS para SSH:**
    ```bash
    git remote set-url origin git@github.com:USUARIO/REPOSITORIO.git
    ```
*   **Trocar de SSH para HTTPS:**
    ```bash
    git remote set-url origin https://github.com
    ```

---
> Guia prático criado para consulta rápida no terminal do VS Code.
