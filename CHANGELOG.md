# Changelog — Monkeepers [DG Fork]

## [87.5] - 2026-11-28
### Corrigido
- **Loop infinito na entrega de bolsas com Restoration Mod (`lua/carrydata.lua`):** Alterado `interrupt_dis = -1` para `interrupt_dis = 0` em `mkp_make_drop_objective` (no Restoration Mod, `-1` fazia o bot abortar a entrega instantaneamente ao detectar inimigos e reiniciar a rota em loop).

## [87.4] - 2026-11-28
### Corrigido
- **Reentrância e perda de objetivos (`lua/carrydata.lua`, `lua/teamaimovement.lua`):**
  - Limpa `mkp_autopicked` antes de `unlink`/`throw_bag` em `mkp_on_carry_SO_completed` e só dispara `objective_failed_clbk` em objetivos Monkeepers (impedindo abortar `revive`/`stay`).
  - Propaga `mkp_route` e `mkp_mimic_pick` no `pickup_objective` para que Keepers não interrompa bots indo buscar bolsas.
  - Adiciona guards em `DelayedModMKP_retryDrop_` (bot vivo, não em Keeper, dropzone pronta) e em `mkp_chk_register_carry_SO` (não registrar bolsa já carregada nem rota obsoleta).
  - Impede que bolsa arremessada por player (`latest_peer_id > 0`) sobrescreva `revive` ativo no bot.

## [87.3] - 2026-11-27
### Melhorado
- **Foco dos bots ao carregar bolsas (`lua/carrydata.lua`):** Adicionados `interrupt_dis = -1`, `interrupt_health = 0`, `haste = 'run'` e `attitude = 'engage'` em `mkp_make_drop_objective` para que os bots não abandonem a rota de entrega quando inimigos se aproximam.
- **Recuperação automática de entrega:** Se o bot for interrompido temporariamente (ex.: reviver um aliado) enquanto carrega uma bolsa, ele retoma automaticamente a entrega em `0.8s` em vez de jogar a bolsa no chão e voltar a seguir.
- **Retomada 4x mais rápida:** Reduzidos os delays de registro/retomada de `2s` para `0.5s` em `DelayedMonkeepers_chkregistercarrySO_` e `DelayedModMKP_triggerload_`.

## [87.2] - 2026-11-27
### Adicionado
- **Suporte Completo para Clientes (Co-op):** Agora o amigo/cliente também pode acionar as hotkeys de **Gravar rota manual**, **Bots: pegar bolsas próximas** (usando a posição do cliente para o raio de 10m) e **Cancelar rotas** via `LuaNetworking` (`MKP_ManualRoute`, `MKP_GrabNearby`, `MKP_CancelAll`, `MKP_Notify`).

## [87.1] - 2026-11-27
### Adicionado
- **Tradução PT-BR (`loc/portuguese.txt`):** Tradução completa dos menus e opções para Português (Brasil), definida como idioma padrão em `lua/playermanager.lua`.
- **Duas Novas Hotkeys Configuráveis:**
  - *Gravar rota manual:* Permite gravar rotas personalizadas de transporte de bolsas ignorando os limites padrão de distância (7m / 14m).
  - *Bots: pegar bolsas próximas:* Ordena os bots a coletarem bolsas em um raio de até 10m (com correção em `mkp_on_pickup_SO_administered`).
- **Auto-Updater:** Configurado com sufixo `[DG Fork]` e suporte ao Download Manager do SuperBLT (`dgmods-pd2/Monkeepers`).

### Corrigido
- Adicionada proteção `or {}` em iterações `pairs` em `lua/elementcarry.lua` para evitar crashes quando tabelas de bolsas retornam `nil`.
