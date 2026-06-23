# Evolution API - Botões e Listas Funcionando 🚀

Este repositório contém a configuração completa em Docker Compose para rodar a **Evolution API** com os **botões e listas 100% funcionais** no WhatsApp.

## 📦 O que está incluído?

- `docker-compose.yml` otimizado.
- Versão testada e validada da Evolution API (`v2.3.7`).
- Configurações recomendadas de variáveis de ambiente.

## 🚀 Como instalar

1. **Clone o repositório**
   ```bash
   git clone https://github.com/mariovolochen/evolution-api-buttons.git
   cd evolution-api-buttons
   ```

2. **Configure o arquivo de variáveis**
   Copie o exemplo do `.env` e ajuste com suas senhas e domínios.
   ```bash
   cp .env.example .env
   nano .env
   ```

3. **Suba a aplicação**
   ```bash
   docker-compose up -d
   ```

4. **Acesse**
   Sua API estará rodando na porta `8080` (ou na porta que configurou no `.env`).

## 🛠 Modificações e Correções
Esta versão utiliza a imagem oficial que contém a biblioteca Baileys atualizada, restaurando o suporte nativo ao envio de **Botões (Buttons)** e **Listas (List Messages)** em dispositivos iOS e Android atualizados.

---
⭐ Se esse repositório te ajudou, não esqueça de deixar uma estrela!
