# Changelog — Monkeepers [DG Fork]

## [87.1] - 2026-11-27
### Adicionado
- **Tradução PT-BR (`loc/portuguese.txt`):** Tradução completa dos menus e opções para Português (Brasil), definida como idioma padrão em `lua/playermanager.lua`.
- **Duas Novas Hotkeys Configuráveis:**
  - *Gravar rota manual:* Permite gravar rotas personalizadas de transporte de bolsas ignorando os limites padrão de distância (7m / 14m).
  - *Bots: pegar bolsas próximas:* Ordena os bots a coletarem bolsas em um raio de até 10m (com correção em `mkp_on_pickup_SO_administered`).
- **Auto-Updater:** Configurado com sufixo `[DG Fork]` e suporte ao Download Manager do SuperBLT (`dgmods-pd2/Monkeepers`).

### Corrigido
- Adicionada proteção `or {}` em iterações `pairs` em `lua/elementcarry.lua` para evitar crashes quando tabelas de bolsas retornam `nil`.
